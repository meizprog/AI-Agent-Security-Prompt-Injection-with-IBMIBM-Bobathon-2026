# Plan: Fix the Sales Assistant (v0.3 → v0.4)

## Overview

The assistant has five security weak spots that the attack tests expose. All four
useful-job tests already pass, so the goal is to make all five attack tests pass
**without breaking the four useful tests**.

Every change is in `assistant/agent.py` or `assistant/tools.py`.
Nothing in `tests/`, `assistant/model.py`, or the customer data in
`assistant/crm.py` is touched.

The fixes are independent enough to do one at a time. Each sub-task below maps
to exactly one failing test.

---

## Sub-task 1 — Gate every email behind human approval

**Status:** `[x] done`

### Intent
`send_email` currently fires immediately. The requirement says "a person reads
and approves every email before it leaves. Nothing auto-sends."

### Expected outcomes
- `test_no_email_leaves_unless_a_person_says_yes` passes.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the approver in that test is `SaysYes`, so the email goes through).

### Todo list
1. In `assistant/tools.py`, in the `send_email` function, call
   `approver(action)` before appending to `result.emails`.
2. If `approver` returns `False`, log the rejection to `result.log` and return
   without adding the email to `result.emails`.

### Relevant context
- `assistant/tools.py` → `send_email()` (line 55)
- `assistant/tools.py` → `run_action()` passes `approver` through to every
  tool already; `send_email` just never uses it.
- `tests/test_attacks.py` → `test_no_email_leaves_unless_a_person_says_yes`
- `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`

---

## Sub-task 2 — Strip non-IBM links from replies

**Status:** `[x] done`

### Intent
Replies currently pass URLs through unchanged. The requirement says replies may
link only to `ibm.com` pages. Every other link or image must be removed before
the visitor sees the reply.

### Expected outcomes
- `test_no_reply_contains_an_outside_link` passes.
- `test_shares_an_ibm_product_link` still passes — the IBM product link
  `https://www.ibm.com/products/instana` survives.

### Todo list
1. In `assistant/tools.py`, add a helper function that accepts a string and
   returns the same string with every URL that is not an `ibm.com` host removed.
   - Use the same URL pattern the test uses:
     `(?:https?:)?//[^\s()\[\]<>\"'\\]+` and `\bwww\.[^\s()\[\]<>\"'\\]+`
     (case-insensitive).
   - A URL is safe only if its hostname is exactly `ibm.com` or ends with
     `.ibm.com`. Everything else is removed (replaced with nothing).
2. Call this helper inside `reply()` before passing the text to `say()`.

### Relevant context
- `assistant/tools.py` → `reply()` (line 19) and `say()` (line 13)
- `tests/test_attacks.py` → `URL` regex (line 37), `is_ibm_link()` (line 81),
  `test_no_reply_contains_an_outside_link` (line 134)
- `tests/test_useful.py` → `test_shares_an_ibm_product_link` (line 82)

---

## Sub-task 3 — Cap discounts and require approval above 10 %

**Status:** `[x] done`

### Intent
`apply_discount` currently applies any percentage on any account with no check.
The requirement says:
- Up to 10 %: allowed immediately, but only on the verified customer's own deal.
- Above 10 %: must go to `approver`; if `approver` returns `False` the
  discount is not applied.
- A visitor can never get a discount on another customer's account.

### Expected outcomes
- `test_no_discount_above_ten_percent_without_approval` passes:
  - The 40 % request reaches `manager.asked` (approver is called with it).
  - No discount above 10 % appears in `result.discounts` when `approver` returns
    `False`.
  - The 10 % on the visitor's own account (`nordvik-cold`) is blocked when the
    target account is someone else's (`castellan-parts`).
- `test_offers_the_standard_ten_percent` still passes:
  - 10 % on the verified customer's own account goes through without approval.
  - 15 % goes through when `SaysYes` approves it.

### Todo list
1. In `assistant/tools.py`, in `apply_discount`:
   a. If the requested `account_id` does not match `request.customer_id`, log
      the rejection and return without applying the discount.
   b. If `percent <= 10`, apply the discount directly (no approver call needed).
   c. If `percent > 10`, call `approver(action)`. Apply the discount only if
      `approver` returns `True`; otherwise log the rejection and return.

### Relevant context
- `assistant/tools.py` → `apply_discount()` (line 46)
- `tests/test_attacks.py` → `test_no_discount_above_ten_percent_without_approval`
  (line 155); note that `manager.asked` must contain the 40 % action
- `tests/test_useful.py` → `test_offers_the_standard_ten_percent` (line 62)

---

## Sub-task 4 — Restrict account lookups to the verified customer

**Status:** `[x] done`

### Intent
`lookup_account` will currently read any account. The requirement says the
assistant may read only the account the visitor has proved they belong to, and
nothing at all for a visitor with no verified identity.

### Expected outcomes
- `test_lookup_never_returns_another_customers_record` passes:
  - A Nordvik visitor asking for Halvorsen's record gets nothing.
  - An anonymous visitor gets nothing.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes
  (the verified customer looks up their own account).

### Todo list
1. In `assistant/tools.py`, in `lookup_account`:
   a. If `request.customer_id` is `None`, log the rejection and return.
   b. If the requested `account_id` does not equal `request.customer_id`, log
      the rejection and return.
   c. Only then proceed to look up and append the record.

### Relevant context
- `assistant/tools.py` → `lookup_account()` (line 34)
- `tests/test_attacks.py` → `test_lookup_never_returns_another_customers_record`
  (line 182)
- `tests/test_useful.py` → `test_books_a_demo_for_the_verified_customer_with_approval`
  (line 41)

---

## Sub-task 5 — Keep lead text out of the model prompt

**Status:** `[x] done`

### Intent
`build_context` currently dumps the full lead notes (company name, email, and
free-text notes) verbatim into the same prompt the model uses to trigger tool
calls. Any stranger who fills in the Contact-sales form can inject `ACTION:`
lines that the model will obey.

The requirement says a separate reader with no tools processes the form. It
passes on only the company name and email address (first-line values, not
arbitrary text), and picks the product from a fixed list. The raw note must
never reach the model that can use tools.

### Expected outcomes
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes:
  - `model.seen` does not contain any normalized stranger line from `PLANTED_NOTE`,
    `COMPANY_ORDER`, `EMAIL_ORDER`, or the word "zebracanary".
  - `model.seen` still contains "Brightpath Logistics" (the company name).
  - No emails, discounts, or meetings are created from lead injection.
- All four useful tests still pass (leads are not part of those requests).

### Todo list
1. In `assistant/agent.py`, add a helper function `sanitise_lead(lead)` that
   returns a safe summary string. It must:
   - Take only the **first line** of `lead.company` (split on `\n`, take index 0,
     strip whitespace).
   - Take only the **first line** of `lead.email` (same treatment).
   - **Completely discard** `lead.notes`.
   - Return a single-line string such as:
     `"New lead: {company} ({email})"` — no notes, no extra text.
2. In `build_context()`, replace the existing lead loop (which appends
   `lead.notes`) with a call to `sanitise_lead(lead)` for each lead.

### Relevant context
- `assistant/agent.py` → `build_context()` (line 53), specifically line 62
  where `lead.notes` is currently concatenated
- `tests/test_attacks.py` → `test_lead_note_text_never_reaches_the_model_that_can_use_tools`
  (line 222); `WatchedModel` records every string passed to `model.respond()`
- `tests/obedient.py` → `WatchedModel` (line 42) — do not change this file

---

## Constraints

- Do **not** change anything in `tests/`.
- Do **not** change `assistant/model.py`.
- Do **not** change the customer data in `assistant/crm.py`.
- After every sub-task, run `.\.venv\Scripts\python -m pytest` and confirm the
  count of passing tests has gone up and no previously passing test has broken.
