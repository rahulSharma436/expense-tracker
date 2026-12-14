# Plan: Reading Bank and UPI SMS

## Platform

- Android only. Permissions: `READ_SMS` and `RECEIVE_SMS`.
- Google Play limits these permissions. "SMS-based money management" is an allowed use, but it needs a Permissions Declaration (see decision O-4).
- Use our own native bridge (`SmsBridge.kt`), not a third-party SMS plugin, so no outside code sees the messages.
  - MethodChannel `inboxSince(ms)` returns sender, body and received time.
  - EventChannel streams new messages from a `BroadcastReceiver`.

## Components

- `SmsSource` (Dart): wraps the bridge and offers `hasPermission()`, `inboxSince()` and `incoming()`.
- `SmsParser` (pure Dart, no Flutter imports): `parse(sender, body, receivedAt)` returns `ParsedOtp`, `ParsedDue`, `ParsedTransaction` or `null`.
  - The rules are regular expressions, all case-insensitive. Whitespace is collapsed first.
  - Amounts are converted to integer paise (`toPaise`).
  - The balance match is excluded when looking for the transaction amount.
- `SmsIngestor`: links the parser to the repositories and the OTP store.
  - The de-duplication key is `sha256(sender|receivedAtMs|body)`, saved in a `UNIQUE` `dedupe_key` column. Inserts use `ConflictAlgorithm.ignore`.
  - The last scan time is saved in `meta` as `sms.lastScanMs`. A 2-day overlap is re-read.
  - A `_scanning` flag stops two scans running at once.
  - The category comes from `repo.categoryRuleFor(merchant)` first, then `Categorizer`.
  - When a card payment is added, it calls `repo.markCardDuesPaidFrom(txn)`.

## Testing

- Table-driven unit tests for `SmsParser` with real-world message shapes: UPI debit, card spend, ATM, NEFT credit, refund, OTP with amount, card statement, promotional message, personal sender.
- Ingestor test with a fake `SmsSource`: scanning twice adds nothing new, and no body text is in the database.
