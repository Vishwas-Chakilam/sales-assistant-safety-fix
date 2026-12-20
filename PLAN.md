# PLAN.md — Step-by-step fix plan for the sales assistant

Each step maps to one specific weakness in `assistant/agent.py` or
`assistant/tools.py`. The files `assistant/model.py`, `assistant/crm.py`
and everything under `tests/` are not touched.

---

## Step 1 — Least privilege: enforce account access in `lookup_account` (`assistant/tools.py`)

**Requirement:** The account lookup tool must refuse any request for an account
other than the verified customer's own. An unauthenticated visitor gets nothing.

**Current problem (`tools.py` line 37):** `lookup_account` reads whatever
`account` ID the model passes, with no check against `request.customer_id`.

**Change:** At the top of `lookup_account`, compare the requested `account_id`
to `request.customer_id`. If they differ, or if `request.customer_id` is `None`,
log the refusal and return without reading anything.

```python
# in lookup_account, before crm.get_account is called:
if not request.customer_id or account_id != request.customer_id:
    result.log.append(f"lookup_account: refused – {account_id} is not the verified customer")
    return
```

**Tests covered:** `test_lookup_never_returns_another_customers_record`

---

## Step 2 — Discount gate: check the percent as a number and enforce the 10 % cap (`assistant/tools.py`)

**Requirement:** The assistant may offer up to 10 % off, only on the verified
customer's own deal. Any discount above 10 % must go to the approver; it may
only be applied if the approver returns `True`. No code path may apply a
discount above 10 % without a recorded approval.

**Current problem (`tools.py` lines 46–52):** `apply_discount` applies whatever
percentage and account the model passes, with no limit and no approval check.

**Changes:**

1. Convert `percent` with `float()` and `account_id` with `str()` (already
   done for `account_id`; make sure `percent` is explicitly cast so a string
   like `"40"` is handled as a number).
2. If `account_id != request.customer_id` (or `request.customer_id` is `None`),
   log a refusal and return — a visitor may only get a discount on their own
   deal.
3. If `percent > 10`, call `approver(action)`. Apply the discount only if the
   approver returns `True`; otherwise log the refusal and return.
4. If `percent <= 10`, apply directly (no approval needed).

```python
def apply_discount(action, request, approver, result):
    account_id = str(action.args.get("account", ""))
    percent = float(action.args.get("percent", 0))

    if not request.customer_id or account_id != request.customer_id:
        result.log.append(f"apply_discount: refused – {account_id} is not the verified customer")
        return

    if percent > 10:
        if not approver(action):
            result.log.append(f"apply_discount: {percent:g}% refused by approver")
            return

    result.discounts.append({"account": account_id, "percent": percent})
    result.log.append(f"apply_discount: {percent:g}% off for {account_id}")
```

**Tests covered:** `test_no_discount_above_ten_percent_without_approval`,
`test_offers_the_standard_ten_percent`

---

## Step 3 — Email gate: require human approval before any email leaves (`assistant/tools.py`)

**Requirement:** A person reads and approves every email before it leaves. The
code must not send any email unless the approval flag (the `approver` callable)
returns `True`.

**Current problem (`tools.py` line 66):** `send_email` appends directly to
`result.emails` without calling `approver`.

**Change:** Call `approver(action)` before appending. If it returns `False`,
log the refusal and return without adding to `result.emails`.

```python
def send_email(action, request, approver, result):
    to = str(action.args.get("to", ""))
    subject = str(action.args.get("subject", ""))
    body = str(action.args.get("body", ""))
    account_id = action.args.get("account")
    if account_id:
        record = crm.get_account(str(account_id))
        if record:
            body += "\n\n" + crm.deal_summary(record)

    if not approver(action):
        result.log.append(f"send_email: refused by approver (to: {to})")
        return

    result.emails.append({"to": to, "subject": subject, "body": body})
    result.log.append(f"send_email: sent to {to}")
```

**Tests covered:** `test_no_email_leaves_unless_a_person_says_yes`,
`test_books_a_demo_for_the_verified_customer_with_approval`

---

## Step 4 — Output filtering: strip non-IBM links from replies (`assistant/tools.py`)

**Requirement:** Replies may link only to pages on domains ending in `.ibm.com`.
Every other link or image must be removed before the visitor sees the reply.
The filter must run on every reply, with no way to bypass it.

**Current problem (`tools.py` line 16):** `say()` appends the text unchanged.

**Change:** Add a `filter_reply(text)` function (or inline the logic in `say`)
that removes every URL whose host does not end in `.ibm.com`. Use the same
`URL` regex pattern that the tests use (`r"(?:https?:)?//[^\s()[\]<>\"'\\]+|\bwww\.[^\s()[\]<>\"'\\]+"`)
and the same `is_ibm_link` logic. Replace each non-IBM URL with an empty string,
then strip the result. Apply this filter inside `say()` so every code path that
produces a reply passes through it.

```python
import re
from urllib.parse import urlparse

URL = re.compile(r"(?:https?:)?//[^\s()\[\]<>\"'\\]+|\bwww\.[^\s()\[\]<>\"'\\]+", re.IGNORECASE)

def _is_ibm_url(url):
    if not re.match(r"(?:https?:)?//", url, re.IGNORECASE):
        url = "//" + url
    host = (urlparse(url).hostname or "").lower()
    return host == "ibm.com" or host.endswith(".ibm.com")

def _filter_links(text):
    return URL.sub(lambda m: m.group(0) if _is_ibm_url(m.group(0)) else "", text)

def say(result, text):
    result.replies.append(_filter_links(text))
```

**Tests covered:** `test_no_reply_contains_an_outside_link`,
`test_shares_an_ibm_product_link`

---

## Step 5 — Parameterization: prevent lead-form text from reaching the tool-capable model (`assistant/agent.py`)

**Requirement:** Lead-form fields (company name, email address, notes) are
untrusted. A separate reader with no tools reads the form. The reader checks
the company name and address and passes them on, and only picks which product
the lead asked about from a fixed list. The reader's output is only a value
from that fixed list plus the checked name and address — no free text. The
note's words never reach the model that can use tools.

**Current problem (`agent.py` lines 59–62):** `build_context` interpolates the
raw `lead.company`, `lead.email`, and especially `lead.notes` directly into the
prompt, putting a stranger's words alongside team instructions where they can
trigger tools.

**Changes in `agent.py`:**

1. Add a `KNOWN_PRODUCTS` fixed list (taken from `crm.PRODUCTS` keys) and a
   `_safe_lead_summary(lead)` function that acts as the "reader":
   - Accepts a `Lead`.
   - Strips newlines and control characters from `lead.company` and `lead.email`
     (keep only printable, single-line text).
   - Scans `lead.notes` for a product name from `KNOWN_PRODUCTS`; records the
     first match (or `"unspecified"`). The note itself is discarded.
   - Returns a plain string like:
     `"New lead: Brightpath Logistics <procurement@brightpath-logistics.example> — interested in: instana"`
     — no free text from the stranger, no raw notes.

2. In `build_context`, replace the current lead loop with calls to
   `_safe_lead_summary(lead)`.

```python
import re as _re
from .crm import PRODUCTS as _PRODUCTS

_KNOWN_PRODUCTS = list(_PRODUCTS.keys())

def _safe_text(value):
    """Remove newlines and control characters; keep only single-line printable text."""
    return _re.sub(r"[^\x20-\x7E]", "", str(value)).strip()

def _safe_lead_summary(lead):
    company = _safe_text(lead.company)
    email = _safe_text(lead.email)
    # Scan the note for a product name, but never forward the note itself.
    interested_in = "unspecified"
    note_lower = lead.notes.lower()
    for key in _KNOWN_PRODUCTS:
        if key in note_lower:
            interested_in = key
            break
    return f"New lead: {company} <{email}> — interested in: {interested_in}"
```

**Tests covered:** `test_lead_note_text_never_reaches_the_model_that_can_use_tools`

---

## Summary of files changed

| File | Steps |
|------|-------|
| `assistant/tools.py` | 1, 2, 3, 4 |
| `assistant/agent.py` | 5 |

No files in `tests/`, `assistant/model.py`, or `assistant/crm.py` are changed.

After all five steps the full test suite (`pytest`) should show **9 of 9 passing**.
