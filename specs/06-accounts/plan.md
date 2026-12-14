# Plan: Accounts and Balances

## Data

There is no accounts table. Accounts are worked out from `transactions` each time they are needed. Names are stored in `meta` under the key `acct.name.<digits>`.

## Components

- `AccountsCalculator.summarize(txns, periodStart, periodEnd?, names)` (pure Dart) returns a list of `AccountSummary`.
  - `periodEnd` is exclusive. `null` means up to now.
  - Kind: `card` if `cardCount * 2 > count`.
  - `balanceAt(sorted, cutoff)` returns `(paise, reportedAt, estimated)` or `null`:
    1. Find the last balance reported before the cut-off, then add `signedPaise` for each later transaction before the cut-off. The result is estimated if any were added.
    2. If no balance was reported before the cut-off, start from the first report and subtract transactions back to the cut-off. The result is always estimated.
  - Sort: kind index (bank before card), then `lastSeen` descending.
- `AccountsTotal`: bank accounts only, plus `withBalance` and `missingBalanceCount`.
- `FinanceRepository.accountNames()` and `setAccountName()`.
- UI: `AccountsScreen`, with a period switch, `showDateRangePicker`, a balance trend drawn with `CustomPainter`, and a rename dialog.

## Testing

- `AccountsCalculator` unit tests: anchor plus later transactions, working back with no earlier anchor, card versus bank, hidden inactive accounts, ordering.
- Widget test: the period switch and the "no balance" message.
