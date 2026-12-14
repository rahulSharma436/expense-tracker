# Plan: OTPs

## Components

- `Otp` model: `code`, `receivedAt` and `issuer`. It has no `toRow()`, on purpose: there is no database table for OTPs.
- `OtpStore` (`ChangeNotifier`):
  - `ttl` is 10 minutes by default. It takes a clock function for tests.
  - `active` purges expired OTPs and returns the rest, newest first.
  - `add(otp)` ignores an existing (code, receivedAt), inserts, sorts, purges, then starts a 1-second `Timer.periodic` if none is running.
  - The ticker cancels itself when the list is empty.
  - `remaining(otp)` returns the time left, never less than zero.
- `SmsParser._findOtpCode`: removes amounts and accounts from the text, matches `(?<![0-9x*.,])\b([0-9]{4,8})\b(?![.,][0-9])`, and sorts candidates by distance to the keyword.
- `OtpCard` widget: keeps its own `_revealed` flag, which resets when the card is rebuilt for a new OTP.

## Privacy notes

- OTPs are never logged with `debugPrint`.
- Android backup rules exclude the app's data (`android:allowBackup="false"`), which also covers the encrypted database.

## Testing

- `OtpStore` with a fake clock: expiry at exactly 10 minutes, duplicate ignored, ordering.
- Parser: "Your OTP is 482913 for txn of Rs 1,500 on card XX4821" gives 482913.
