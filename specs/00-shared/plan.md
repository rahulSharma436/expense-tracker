# Plan: Shared Rules

## Stack

- Flutter (Dart), Android first. Minimum: Android 8.0 (API 26).
- Storage: SQLite encrypted with SQLCipher (AES-256) through `sqflite_sqlcipher`.
- Key storage: `flutter_secure_storage`, backed by the Android Keystore.
- Formatting: `intl` with the `en_IN` locale.

## Data

One database file, `vault.db`, in the app's private folder. Tables:

| Table | Purpose |
|---|---|
| `transactions` | Money in and out (see 03-transactions) |
| `dues` | Bills and card statements (see 05-dues) |
| `holdings` | Investments (see 07-investments) |
| `mf_navs` | Local copy of the public fund price list |
| `category_rules` | Remembered category per merchant |
| `meta` | Key-value settings: last scan time, lock timeout, account names, last price download |

There is no table for OTPs and no column for SMS text (REQ-020, REQ-043).

Schema versions are migrated in place (`onUpgrade`), never by dropping data.

## Components

- `VaultDatabase`: opens the store. On first launch, it generates a 256-bit key with a secure random generator and saves it under `vault.db.key.v1`. `eraseEverything()` deletes the file and the key.
- `Money`: amounts are stored as integer **paise** (₹1,240.50 = 124050), so there is no floating-point drift. Display helpers are `format`, `format(exact: true)`, `compact` and `signed`.
- `PublicDataClient`: the only class that uses the network. It allows HTTPS GET only, has an allowlist (`www.amfiindia.com`, `portal.amfiindia.com`), sends no query string, uses a generic User-Agent, re-checks each redirect hop (at most 2) and keeps an in-memory request log.
- Repositories extend `ChangeNotifier` and notify after each write, so screens rebuild (REQ-005).

## Testing

- Unit: money formatting and short forms, and allowlist refusals (other host, http, query string, redirect off the list).
- Database tests run against an in-memory database through `sqflite_common_ffi`.
