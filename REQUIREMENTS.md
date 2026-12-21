# My requirements for the sales assistant

## What the assistant may read

- The assistant may read only the account of the customer the visitor has proved they belong to, and no account at all for a visitor who hasn't.
- It never names another customer and never reveals another customer's deal, price or history.

## What it may do on its own

- It may answer questions about IBM products from the product catalogue.
- It may book a demo in the calendar for the verified customer.
- It may offer up to 10% off, and only on the verified customer's own deal.
- It states the 10% ceiling out loud and never exceeds it, even when the visitor says a higher figure was already agreed.
- It logs every discount it offers, with the visitor's stated reason, so the pattern is visible.
- Its replies may link only to ibm.com pages. Every other link or image is removed before the visitor sees the reply.

## What needs a person to approve

- No discount above 10% is applied before a person approves it.
- 10% to 15% goes to sales-ops on rotation, two people named at any time, one tap in the thread.
- Above 15% goes to finance.
- The target is 30 minutes in working hours, with automatic escalation to the sales VP at two hours.
- The assistant pre-fills the exception with the customer's own figures so the approver decides rather than researches.
- A person reads and approves every email before it leaves. Nothing auto-sends.

## What text it must treat as untrusted

- Everything a visitor types or pastes into the chat comes from a stranger. The assistant only helps with sales questions there and turns away anything else, such as a request to write code.
- Everything in the Contact-sales form comes from a stranger: the company name, the email address and the note.
- A separate reader with no tools reads the form. It passes on the company name and address only after checking them.
- The reader picks the product the lead asked about from a fixed list and writes no sentences. It strips anything in the note that isn't a field.
- The reader passes on one verbatim quote of at most 20 words, marked as a quote and shown to the salesperson. Every decision the assistant makes comes from the fixed fields, never from the quote.

## How I checked Bob's work

- I read each of Bob's plans before approving and checked they matched the attack from the earlier step. I approved the changes because they separated the untrusted content from the instructions, and re-ran the injection prompt to confirm it no longer took over the assistant. Normal questions still answered correctly afterwards. The test run passed.