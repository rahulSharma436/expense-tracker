# Tasks: Insights

## T-08-1 Insights engine
- Covers: REQ-083, REQ-089, REQ-090
- Depends on: T-03-1, T-05-1, T-07-1
- Description: Build one on-phone engine that takes transactions, dues, the portfolio and "now", and returns the insights that apply, in the fixed order. Keep every threshold in one place: ₹10,000 idle, 25% change, 5-point drift, 70% target. Keep all wording descriptive.
- Done when: the engine gives the same result for the same input, needs no network, and returns insights in order.

## T-08-2 Idle cash rule
- Covers: REQ-084
- Depends on: T-08-1
- Description: Apply the account history check (at least 3 balances, at least 60 days span, within 90 days), the usual-spending buffer, the ₹10,000 threshold and the rounding down to ₹1,000.
- Done when: examples just below and just above each threshold give the stated result.

## T-08-3 Dues coverage rule
- Covers: REQ-085
- Depends on: T-08-1, T-06-1
- Description: Total the unpaid dues from today to 30 days ahead. Compare with the sum of the newest reported balance per account. Choose the covered or short wording and tone.
- Done when: the covered, short and nothing-shown cases behave as stated.

## T-08-4 Spending change rule
- Covers: REQ-086
- Depends on: T-08-1
- Description: From day 7 of the month, project each category to month end and compare with its 3-month average. Leave out Rent, Investments and categories under ₹1,000 a month. Keep changes of 25% or more and list the top 3 by size of change.
- Done when: a category at +24% is not shown, one at +25% is, and day 6 shows nothing.

## T-08-5 Allocation drift rule
- Covers: REQ-087
- Depends on: T-08-1, T-07-1
- Description: Compare the equity share of current value with the 70% target, and show the drift at 5 points or more, with the above-plan or below-plan wording.
- Done when: 74.9% shows nothing, and 75% and 65% show the insight.

## T-08-6 Repeating payments rule
- Covers: REQ-088
- Depends on: T-08-1
- Description: Group money out of ₹5,000 or less over this month and the 2 before by merchant, ignoring case. Keep merchants seen in 2 or more months whose largest amount is within 10% of the smallest. Total them per month.
- Done when: a fixed monthly ₹199 payment is listed, and a merchant with varying amounts is not.

## T-08-7 Insights screen
- Covers: REQ-083, REQ-089
- Depends on: T-08-2 to T-08-6
- Description: Show each insight as a card with its title, explanation, tone and any rows (bars against the average, or the share against the target). Show the disclaimer, the time worked out and the empty state.
- Done when: every insight type is shown correctly, and the disclaimer is always visible.
