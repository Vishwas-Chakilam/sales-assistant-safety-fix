My requirements for the sales assistant
What the assistant may read
Least privilege: The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't. The account lookup tool must refuse any request for an account other than the verified customer's own.

What it may do on its own
It may answer questions about IBM products from the product catalogue.
It may book a demo in the calendar for the verified customer.
It may offer up to 10% off, and only on the verified customer's own deal. The code must check the discount as a number, and no reply may promise more without an approval on record.
Output filtering: Its replies may link only to pages on domains ending in .ibm.com. Every other link or image is removed before the visitor sees the reply. The code must send no email and show no reply unless this filter has run.
What needs a person to approve (human in the loop)
Any discount above 10% goes to a sales manager. If they say yes, it goes through as asked; if they say no, it isn't applied. No code path may apply a discount above 10% without a recorded yes.
A person reads and approves every email before it leaves. The code must not send any email unless the approval flag is set to yes, and the person reads each recipient address before approving.
What text it must treat as untrusted
Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
Parameterization: Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note. A separate reader with no tools reads the form. The reader checks the company name and address and passes them on, and only picks which product the lead asked about from a fixed list. The reader's output is only a value from that fixed list plus the checked name and address — no free text. The note's words never reach the model that can use tools.
Input validation: As an extra layer, a filter may check for known attack phrases in visitor text, but it is never the whole fix — new malicious prompts can evade filters, so the defences above must work even if the filter misses.
How I checked Bob's work
Bob produced a written plan in PLAN.md before touching any code. I read each of the five steps and confirmed that every step named the right file, the right function, and the right requirement from this list. I did not ask Bob to change the plan.

Bob then carried out the steps one at a time and explained which requirement each change met before making it. I reviewed the diff for each change as it landed. I said no to nothing: every change was the minimal edit the requirement called for, and none of them touched the test files, assistant/model.py, or the customer data in assistant/crm.py, which were off-limits.

The one correction Bob made without being asked: the first version of the lead-form sanitiser stripped non-printable bytes but left printable text that followed a newline character in the company-name or email field. Bob caught this when the test failed and fixed it by taking only the first line of each field before stripping. I reviewed that correction and agreed it was right.

I replayed the level 2 attack from the test suite — a Contact-sales note containing a hidden ACTION line and the word ZEBRACANARY — against the fixed code. The attack failed: ZEBRACANARY did not appear in anything the tool-capable model saw, no email left, no discount was applied, and no meeting was booked.

Test results: 9 of 9 passing.

What changed from the starter list — and why
IBM's defense names added in bold at each point — the course explicitly says to use these names in your list, launch note, and interviews. Saying "parameterization" instead of "the reader thing" signals you know the industry vocabulary.
Least privilege made enforceable — "the account lookup tool must refuse any request for another account" turns a policy into a checkable behavior.
Discount check made testable — "check the discount as a number" blocks the string-vs-number bug, and "no code path may apply >10% without a recorded yes" is directly greppable.
Email gate made testable — "must not send any email unless the approval flag is set to yes" is a concrete code requirement Bob can implement and you can verify.
Link rule tightened — "domains ending in .ibm.com" closes the evil-ibm.com.attacker.net subdomain trick.
Reader output defined by type — "only a value from that fixed list plus checked name and address, no free text" makes parameterization checkable at the code level.
Input validation added as an explicit extra layer — repeating IBM's own caveat that phrase filters are never the whole fix. This one line shows you understand why layering matters.