# Tasks: Transactions and Categories

## T-03-1 Transaction store
- Covers: REQ-031 (stored category), supports REQ-026
- Depends on: T-00-1, T-00-2
- Description: Store transactions with amount, direction, date and time, source (SMS, manual or statement), account digits, merchant, payment method, balance, category, needs-review flag and de-duplication key. Refuse a second transaction with the same de-duplication key. Return transactions newest first, with optional date range, direction and limit.
- Done when: transactions can be added and listed, and a duplicate key is refused without an error.

## T-03-2 Automatic categories
- Covers: REQ-031, REQ-032
- Depends on: T-03-1
- Description: Define the 13 categories in display order and the keyword list for each. Assign Income to money in, Cash to ATM withdrawals, the first keyword match otherwise, and Other when nothing matches.
- Done when: every example in REQ-032 gives the stated category.

## T-03-3 Remembered merchant categories
- Covers: REQ-033, REQ-035
- Depends on: T-03-2
- Description: Save a category per merchant, keyed by the merchant name in lower case with punctuation removed. Use a saved choice before the keyword rules. When the user saves with "Always use this for this merchant" on, update every other transaction with the same key, and report how many changed.
- Done when: a remembered choice applies to new and existing transactions from that merchant, and the count shown is correct.

## T-03-4 "What was this?" sheet
- Covers: REQ-034, REQ-035, REQ-040
- Depends on: T-03-3
- Description: Open a sheet from any transaction row. It shows the amount and account, a merchant name field, the category choices, and the "Always use this for this merchant" switch (on by default). On save, update the transaction, clear its review flag and show "Also updated N other transactions" when N is above 0.
- Done when: saving changes the category and name, clears the review flag, and the switch controls whether other transactions change.

## T-03-5 Activity list and search
- Covers: REQ-036, REQ-037, REQ-038, REQ-039, REQ-040
- Depends on: T-03-1
- Description: List the latest 500 transactions grouped by day (Today, Yesterday, then dates). Show the "To review" section at the top when needed. Filter while typing by merchant, category, account digits or whole-rupee amount, ignoring letter case. Show the empty-state messages. Label rows without a merchant as unrecognised, with "Tap to categorise".
- Done when: the grouping, review section, search examples and empty states in REQ-036 to REQ-040 all behave as stated.

## T-03-6 Add a transaction by hand
- Covers: REQ-041
- Depends on: T-03-1, T-03-2
- Description: Add a form for money in or out, amount, date (today by default), optional merchant and category, with the category suggested by T-03-2. Reject an amount that is 0 or less or has more than 2 decimals. Save it with source "manual".
- Done when: a valid manual transaction appears in activity, totals and accounts, and invalid amounts are refused.
