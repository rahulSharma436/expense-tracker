# Tasks: Dues

## T-05-1 Due store with bill merging
- Covers: REQ-051, REQ-058
- Depends on: T-00-1, T-00-2
- Description: Store dues with title, amount, due date, source (SMS, manual or recurring), account, minimum, paid flag and de-duplication key. When adding, look for the same bill on the same day (same account, or same title ignoring case when there is no account). If found, update its amount and minimum and keep its paid flag. Otherwise insert it. Notify screens after every change.
- Done when: a second reminder updates the first due instead of adding one, and its paid flag is unchanged.

## T-05-2 Due detection from SMS
- Covers: REQ-049, REQ-050
- Depends on: T-02-3, T-05-1
- Description: From a bill message, take the total amount (skipping the minimum amount), the due date, the minimum and the account. Read dates in the formats listed in REQ-050, choosing the year as described, and reject impossible dates. Title the due "Credit card ••digits" or "Bill from <sender name>".
- Done when: each example in REQ-049 and REQ-050 gives the stated due, or no due.

## T-05-3 Mark paid and undo
- Covers: REQ-053, supports REQ-029
- Depends on: T-05-1
- Description: Mark a due and all its same-bill duplicates paid in one step. Show the confirmation with Undo, which marks them unpaid again. Provide a "mark this card's dues paid" step for card payments: it covers unpaid dues for that account, due within 45 days either side of the payment.
- Done when: paid and undo work for a due and its duplicates, and the card step changes only that card's dues in the window.

## T-05-4 Add a due by hand
- Covers: REQ-052, REQ-056
- Depends on: T-05-1
- Description: Add a form with a title, an amount and a date (7 days from today by default). Refuse an empty title or an amount of 0 or less. Save it with source "manual".
- Done when: a valid due appears with "You added this", and invalid input is refused.

## T-05-5 Dues screen
- Covers: REQ-054, REQ-055, REQ-056, REQ-057
- Depends on: T-05-1, T-06-1
- Description: List unpaid dues from today onward, soonest first, grouped with "This week" first. Show each due's amount, date, "In N days" and source label. Above the list, show "Left to pay" for this month, the account balance, and "All covered" or "Short by ₹X". Hide the comparison when no balance is known. Show the empty state when there are no dues.
- Done when: the list, the comparison and the empty state match REQ-054 to REQ-057.
