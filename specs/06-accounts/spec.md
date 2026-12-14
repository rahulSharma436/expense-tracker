# Accounts and Balances

Depends on: 03-transactions, 05-dues

**REQ-059** | EXPLICIT
Accounts and cards are found from transactions. The user never adds them by hand.
- Acceptance criteria:
  - Each distinct set of account digits (for example ••4821) in the transactions is one account.
  - Transactions with no account digits belong to no account.

**REQ-060** | EXPLICIT
Each account is shown as a bank account or a card.
- Acceptance criteria:
  - An account is a card when more than half of its transactions were card payments. Otherwise it is a bank account.
  - A card is labelled "Card ••4821" and a bank account "A/c ••4821", unless the user has named it.

**REQ-061** | EXPLICIT
An account's balance is worked out from the balances its bank reports in SMS.
- Acceptance criteria:
  - The balance is the last balance reported, plus or minus every transaction on that account after it.
  - When transactions were added to the last reported balance, the balance is marked as estimated.
  - The balance for a past date uses only what was reported before that date. If nothing was reported before it, it is worked back from the first report after it.

**REQ-062** | EXPLICIT
An account whose bank never reports a balance says so.
- Acceptance criteria:
  - It shows "This bank's SMS don't include a balance", and still shows its money in and out.

**REQ-063** | EXPLICIT
The user can look at accounts for this month, last month or a chosen date range.
- Acceptance criteria:
  - For the chosen period, each account shows money in, money out, number of transactions, the balance at the start, the balance at the end and the change.
  - A trend line shows the balances reported during the period.
  - "Compare balances between" lets the user pick any start and end date.

**REQ-064** | EXPLICIT
The total balance covers bank accounts only. Cards are left out, because a card's balance is credit, not money.
- Acceptance criteria:
  - The total is the sum of the bank accounts with a known balance.
  - The header shows how many accounts are included, for example "AVAILABLE NOW · 3 ACCOUNTS".
  - Bank accounts with no known balance are counted separately and not added to the total.

**REQ-065** | EXPLICIT
The user can name an account.
- Acceptance criteria:
  - A name such as "Salary account" replaces the "A/c ••4821" label everywhere.
  - Saving an empty name removes the name and brings back the default label.

**REQ-066** | EXPLICIT
Bank accounts are listed before cards, and the most recently used come first.
- Acceptance criteria:
  - All bank accounts appear before any card.
  - Within each group, the account with the latest transaction comes first.

**REQ-067** | EXPLICIT
Accounts with nothing to show for the period are hidden.
- Acceptance criteria:
  - An account with no known balance and no transactions up to the end of the period is not listed.

**REQ-068** | EXPLICIT
The accounts screen shows what will be left after this month's dues.
- Acceptance criteria:
  - "Left after this month's dues (₹X)" shows the total balance minus this month's unpaid dues.
