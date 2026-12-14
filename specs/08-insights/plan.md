# Plan: Insights

## Regulation

Personalised investment recommendations can fall under SEBI's Investment Adviser rules. Every insight therefore describes the user's data and mentions general options people use. Insights never name a product to buy or sell (decision D-6).

## Components

- `InsightsEngine` (pure Dart, no Flutter or database imports):
  - The constructor holds the thresholds: `idleThresholdPaise = 1000000`, `spendChangeThreshold = 0.25` and `driftThreshold = 0.05`.
  - `run(txns, dues, portfolio, targetEquity = 0.70, now)` calls each rule in order and drops the ones that return `null`.
  - Each rule is a public method returning `Insight?`, so it can be tested on its own.
- `Insight`: `kind`, `title`, `body`, `tone` (neutral, good or warn), `rows`, and `share`/`target` for drift.
- `InsightRow`: `label`, `valuePaise`, `changePct`, and `share`/`markerShare` for bars against the average.
- All money maths uses integer paise. Percentages are only for display.
- UI: `InsightsScreen` loads the transactions, dues and portfolio, runs the engine, and shows a card for each insight.

## Testing

- One test group per rule, with a fixed `now` and hand-built transactions at the edge of each threshold.
- `run()` ordering, and an empty result for a new user.
