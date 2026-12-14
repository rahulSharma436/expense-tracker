# Tasks: Accounts and Balances

## T-06-1 Account grouping and balance calculation
- Covers: REQ-059, REQ-060, REQ-061, REQ-067
- Depends on: T-03-1
- Description: Group transactions by account digits. Decide bank or card by the share of card payments. For any cut-off time, work out the balance from the last reported balance before it plus the later transactions, or work back from the first report after it when there is none before. Flag the result as estimated when it was adjusted. For a period, add up money in, money out and the transaction count, and collect the reported balances for a trend line. Drop accounts with no balance and no transactions. Also provide "newest reported balance per account" for the dues and insights modules.
- Done when: balances match hand-worked examples, including the estimated flag and working back from a later report.

## T-06-2 Totals across bank accounts
- Covers: REQ-064, REQ-068
- Depends on: T-06-1, T-05-1
- Description: Total the bank accounts with a known balance, leaving cards out. Count the bank accounts without a balance. Total the opening balance, change, money in and money out. Show the amount left after this month's unpaid dues.
- Done when: cards never affect the total, and the "left after dues" figure is total minus this month's unpaid dues.

## T-06-3 Accounts screen and periods
- Covers: REQ-062, REQ-063, REQ-066
- Depends on: T-06-1, T-06-2
- Description: Show this month by default, with "Last month" and a custom date range. List bank accounts, then cards, most recently used first. Each account shows its in, out, count, start and end balance, change and trend line, or the "no balance" message.
- Done when: switching periods changes the figures correctly, and the ordering matches REQ-066.

## T-06-4 Name an account
- Covers: REQ-065
- Depends on: T-06-3
- Description: Add a rename action that saves a name per account digits ("e.g. Salary account"). An empty name removes it. Use the name wherever the account label is shown.
- Done when: the name appears everywhere, and clearing it brings back the default label.
