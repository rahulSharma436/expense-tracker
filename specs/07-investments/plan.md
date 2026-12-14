# Plan: Investments

## Data

```
holdings(
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  kind TEXT NOT NULL,               -- mutualFund | stock | gold | other
  name TEXT NOT NULL,
  scheme_code TEXT,                 -- AMFI code, when matched
  units REAL NOT NULL,
  invested_paise INTEGER NOT NULL,
  manual_price_paise INTEGER,
  sip_paise INTEGER, sip_day INTEGER,
  isin TEXT, folio TEXT)

mf_navs(
  scheme_code TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  nav_e4 INTEGER NOT NULL,          -- NAV in 1/10,000 rupee
  nav_date INTEGER NOT NULL,
  isin_growth TEXT, isin_reinvest TEXT)
INDEX on name, isin_growth, isin_reinvest
```

The last price download time is stored in `meta` under `prices.lastDownloadMs`.

## Components

- Source: `https://www.amfiindia.com/spages/NAVAll.txt` (semicolon-separated, about 14k funds).
- `AmfiNav.parseAll(text)` runs in a background isolate (`compute`). `AmfiColumns.fromHeader` finds the column positions from the header row, with a fallback to the original 6-column layout.
- `PortfolioRepository`:
  - `refreshPrices(force)` replaces `mf_navs` in one database transaction with a batch insert. It is guarded by `_refreshing` and the 12-hour check.
  - `searchFunds(query)` builds one `name LIKE %word%` condition per word.
  - `summary()` returns a `PortfolioSummary`. Funds with a code use `mf_navs`. Other holdings use `manual_price_paise`.
  - `importCas(items)` runs as one database transaction: match by ISIN, then upsert by (isin, folio), keeping `sip_*`.
- PDF: `pdfrx` opens password-protected PDFs and extracts text on the phone. `FileBridge.kt` opens the system document picker and copies the file to a private temporary file, which is deleted after reading.
- `CasParser`: label-based regular expressions for `ISIN:`, `Folio No`, `Closing Unit Balance`, `NAV on <date>: INR`, `Total Cost Value` and `Market Value`.

## Testing

- `AmfiNav` parsing, both the legacy layout and a layout with added columns.
- `CasParser` with a sample CAS text, including line breaks in the middle of a label.
- Valuation and allocation unit tests.
- Repository: re-import keeps SIPs and does not duplicate.
