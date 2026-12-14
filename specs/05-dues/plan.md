# Plan: Dues

## Data

```
dues(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  title TEXT NOT NULL,
  amount_paise INTEGER NOT NULL,
  due_date INTEGER NOT NULL,      -- epoch ms, local midnight
  source TEXT NOT NULL,           -- sms | recurring | manual
  account TEXT,
  minimum_paise INTEGER,
  paid INTEGER NOT NULL DEFAULT 0,
  dedupe_key TEXT UNIQUE)
INDEX idx_due_date ON dues(due_date)
```

`recurring` is reserved. Detecting repeating bills is out of scope for this release.

## Components

- `FinanceRepository`:
  - `sameBill(a, b)`: a static, pure function.
  - `addDue(d)`: queries the dues on that day, merges or inserts, and returns `true` only when a new row was inserted.
  - `markDuePaid(due, paid)`: updates the due and its same-bill duplicates in one database transaction.
  - `markCardDuesPaidFrom(payment)`: `UPDATE ... WHERE paid=0 AND account=? AND due_date BETWEEN payment±45d`.
  - `upcomingDues(now)`: unpaid dues with `due_date >= start of today`, ascending. Same-bill rows are collapsed in memory, to cover data saved before merging existed.
- `SmsParser.parseDate(text, ref)`: tries the numeric pattern first, then the named-month pattern. Two-digit years get 2000 added. If `month < ref.month - 6`, the year rolls over to next year. Results whose month does not match the input are rejected (31-Feb).
- UI: `DuesScreen`, with an `_AddDueSheet` bottom sheet and a `SnackBar` with an Undo action.

## Testing

- `parseDate` table tests, including year rollover and invalid dates.
- Repository: merge rules, paid flag kept after a merge, card payment window edges (45 days in, 46 days out).
