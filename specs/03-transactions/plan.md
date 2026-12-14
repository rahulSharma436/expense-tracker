# Plan: Transactions and Categories

## Data

```
transactions(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  amount_paise INTEGER NOT NULL,        -- always positive
  direction TEXT NOT NULL,              -- credit | debit
  occurred_at INTEGER NOT NULL,         -- epoch ms
  source TEXT NOT NULL,                 -- sms | manual | statement
  account TEXT,                         -- last 3-4 digits
  merchant TEXT,
  channel TEXT NOT NULL,                -- upi | card | netBanking | atm | other
  balance_paise INTEGER,
  category TEXT NOT NULL,
  needs_review INTEGER NOT NULL DEFAULT 0,
  dedupe_key TEXT UNIQUE)
INDEX idx_txn_time ON transactions(occurred_at DESC)

category_rules(merchant_key TEXT PRIMARY KEY, category TEXT NOT NULL)
```

## Components

- `Txn` model with `toRow()` and `fromRow()`. `signedPaise` is positive for credits and negative for debits.
- `Categorizer` (pure Dart): `all` holds the 13 categories in order, `merchantKey()` normalises names, and `categorize(merchant, direction, channel)` applies the rules.
- `FinanceRepository`:
  - `addTransaction(txn)`: inserts with conflict ignore and returns whether a row was added.
  - `transactions({from, to, direction, limit})`
  - `recategorize(txn, category, merchant, remember)`: runs as one database transaction. It updates the row, upserts the rule and updates matching rows, then returns the count of other rows changed.
  - `needsReviewCount()`
- UI: `ActivityScreen` (grouped list with in-memory search over the 500 loaded rows) and `CategorizeSheet` (bottom sheet).

## Testing

- Unit: categorizer rules and `merchantKey` (case, punctuation, UPI handles).
- Repository: `recategorize` with `remember` on and off, using an in-memory database.
- Widget: search filtering and the "To review" section.
