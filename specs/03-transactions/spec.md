# Transactions and Categories

Depends on: 00-shared, 02-sms-ingestion

**REQ-031** | EXPLICIT
Every transaction has exactly one category, chosen from a fixed list: Groceries, Eating out, Shopping, Bills, Rent, Fuel, Travel, Health, Investments, Cash, Transfers, Income, Other.
- Acceptance criteria:
  - The category picker shows exactly these 13 categories, in this order.
  - A transaction always has one of them. When nothing else applies, it is "Other".

**REQ-032** | EXPLICIT
New transactions are given a category automatically.
- Acceptance criteria:
  - Money in is "Income".
  - An ATM withdrawal is "Cash".
  - Otherwise, the merchant name is matched against keywords (for example "mart" or "kirana" gives Groceries, "petrol" gives Fuel, "pharma" gives Health).
  - With no merchant, or no keyword match, the category is "Other".

**REQ-033** | EXPLICIT
A category the user chose for a merchant is used for that merchant's new transactions, ahead of the keyword rules.
- Acceptance criteria:
  - After the user sets "Corner Bakery" to Eating out and chooses to remember it, the next Corner Bakery transaction is Eating out.

**REQ-034** | EXPLICIT
The user can change a transaction's category and merchant name.
- Acceptance criteria:
  - The "What was this?" sheet lets the user pick a category and edit the merchant name.
  - After saving, the transaction shows the new category and name, and is no longer marked for review.

**REQ-035** | EXPLICIT
The user can choose to always use a category for a merchant. This applies to past and future transactions.
- Acceptance criteria:
  - "Always use this for this merchant" is on by default.
  - With it on, every other transaction from the same merchant gets the new category. Merchant names are matched ignoring letter case and punctuation.
  - The app then shows "Also updated N other transactions".
  - With it off, only the one transaction changes.

**REQ-036** | EXPLICIT
The activity list shows transactions newest first, grouped by day.
- Acceptance criteria:
  - Days are headed "Today", "Yesterday", or a date like "Mon, 7 Dec".
  - Each row shows the merchant, category, payment method, account and signed amount.
  - The latest 500 transactions are listed.

**REQ-037** | EXPLICIT
Transactions marked for review are listed together at the top of the activity list.
- Acceptance criteria:
  - A "To review" section shows the number of such transactions with the note "Vault couldn't tell who these were paid to".
  - When none need review, the section is not shown.

**REQ-038** | EXPLICIT
The user can search transactions by merchant, category, account digits or amount. Results update while typing.
- Acceptance criteria:
  - Matching is partial and ignores letter case ("groc" finds "Grocery Mart" and the Groceries category).
  - Typing "4821" finds transactions on account ••4821.
  - Typing "1240" finds a transaction of ₹1,240.50.
  - Results change after each keystroke, with no search button.

**REQ-039** | EXPLICIT
When there are no transactions, the app says so.
- Acceptance criteria:
  - The activity list shows "Nothing here yet".
  - The home screen shows "No transactions yet. Allow SMS access, or add one by hand."

**REQ-040** | EXPLICIT
A transaction with no merchant has a clear label and invites the user to categorise it.
- Acceptance criteria:
  - It is labelled as an unrecognised payment or unrecognised credit, with "Tap to categorise".
  - Tapping it opens the "What was this?" sheet.

**REQ-041** | INFERRED
The user can add a transaction by hand.
- Acceptance criteria:
  - The form has money in or out, an amount, a date (today by default), an optional merchant and a category.
  - The amount must be greater than 0 and have at most 2 decimal places. Otherwise the transaction is not saved.
  - A transaction added by hand is included everywhere an SMS transaction is (activity, totals, accounts, insights).
