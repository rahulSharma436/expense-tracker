# Insights

Depends on: 03-transactions, 05-dues, 06-accounts, 07-investments

**REQ-083** | EXPLICIT
Insights are worked out on the phone. They describe the user's own data and never recommend a specific product.
- Acceptance criteria:
  - No data is sent anywhere to produce an insight.
  - No insight tells the user to buy or sell a named fund, stock or product.
  - The screen shows "For learning only, not investment advice. Nothing here leaves your phone." and the time the insights were worked out.

**REQ-084** | EXPLICIT
Idle cash: the app points out money that has sat in savings for 90 days or more, beyond a month of usual spending.
- Acceptance criteria:
  - Only accounts with at least 3 reported balances spread over at least 60 of the last 90 days are considered.
  - Usual monthly spending is the average of money out over the last 3 full months.
  - For each account, idle money is its lowest reported balance in the last 90 days minus usual monthly spending, and never below 0.
  - The insight is shown only when the total idle money is ₹10,000 or more. The amount is rounded down to the nearest ₹1,000.
  - The wording mentions emergency funds, liquid funds and fixed deposits only as options people use.

**REQ-085** | EXPLICIT
Dues coverage: the app compares unpaid dues in the next 30 days with the money in the accounts.
- Acceptance criteria:
  - With no unpaid dues in the next 30 days, or no known balance, nothing is shown.
  - If the balance covers the dues, "Next 30 days of dues are covered" is shown as good news.
  - Otherwise, "Dues are ₹X more than your balance" is shown as a warning.

**REQ-086** | EXPLICIT
Spending change: the app points out categories where this month's spending is heading well above or below the usual.
- Acceptance criteria:
  - It is shown only from the 7th day of the month.
  - This month's spending in a category is projected to month end: spent so far × days in month ÷ days elapsed.
  - The projection is compared with the category's average over the last 3 full months.
  - Rent and Investments are left out, as are categories averaging under ₹1,000 a month.
  - Only changes of 25% or more are shown. Up to 3 categories are listed, the largest change first.
  - The headline reads, for example, "Eating out is up 40% this month".

**REQ-087** | EXPLICIT
Allocation drift: the app points out when the equity share of investments is away from the 70% target.
- Acceptance criteria:
  - It is shown only when equity differs from the target by 5 percentage points or more.
  - The headline reads, for example, "Equity is 78% — your target is 70%".
  - The wording mentions that some people rebalance once a year, without telling the user to.

**REQ-088** | EXPLICIT
Repeating payments: the app lists payments that look like subscriptions.
- Acceptance criteria:
  - A repeating payment is money out to the same merchant (ignoring letter case), of ₹5,000 or less, in at least 2 different months out of this month and the 2 before.
  - The largest amount must be no more than 10% above the smallest. Otherwise it is not a subscription.
  - The headline gives the number found and their total per month, for example "3 repeating payments · ₹1,297 / month".

**REQ-089** | EXPLICIT
Insights appear in a fixed order, and only when they apply.
- Acceptance criteria:
  - The order is idle cash, dues coverage, spending change, allocation drift, repeating payments.
  - An insight whose conditions are not met is not shown.
  - When none apply, the screen says there is nothing to point out yet, and that insights appear once the app has a few weeks of data.

**REQ-090** | INFERRED
Insights reflect the current data.
- Acceptance criteria:
  - After transactions, dues or holdings change, opening the insights screen shows results based on the changed data.
