# Investments

Depends on: 00-shared (public data client)

**REQ-069** | EXPLICIT
With no investments, the screen explains how to add them.
- Acceptance criteria:
  - "No investments yet" is shown, with a note that the app can't see investments by itself without a statement or the user's input.
  - It offers "Import CAS statement" and "Or add a fund by hand".

**REQ-070** | EXPLICIT
The user can find a mutual fund by typing part of its name. The search runs on the phone.
- Acceptance criteria:
  - Typing "axis elss" lists funds whose names contain both words, ignoring letter case and word order.
  - Each result shows the fund name and its latest price (NAV) with the price date.
  - The search text is never sent off the phone.
  - At most 30 results are shown.

**REQ-071** | EXPLICIT
The user can add a mutual fund holding by hand.
- Acceptance criteria:
  - After picking a fund, the user enters the units held and the total amount invested, plus an optional monthly SIP amount.
  - Units and amount invested must be greater than 0. Otherwise the holding is not saved.
  - "Pick a different fund" goes back to the search.

**REQ-072** | EXPLICIT
The user can remove a holding after confirming.
- Acceptance criteria:
  - Removing asks "Remove this holding?". Only confirming removes it.

**REQ-073** | EXPLICIT
Fund prices come from the full public daily price list, which is downloaded whole.
- Acceptance criteria:
  - The download is the same file for every user and holds every fund, not just the user's.
  - The list is downloaded at most once every 12 hours, unless the user pulls down to refresh.
  - The screen says when prices were last downloaded, and explains: "Prices: public end-of-day list, downloaded in full".

**REQ-074** | EXPLICIT
A failed or incomplete price download keeps the previous prices.
- Acceptance criteria:
  - A download with fewer than 1,000 funds is treated as incomplete and not used.
  - On failure, "Couldn't download today's prices (reason). Pull down to retry." is shown.
  - Before any download has succeeded, "Prices not downloaded yet. Pull down to download." is shown.

**REQ-075** | EXPLICIT
Each holding shows its current value and gain.
- Acceptance criteria:
  - Current value is units × latest price.
  - When no price is known, the current value equals the amount invested.
  - Gain is current value minus amount invested, also shown as a percentage of the amount invested.

**REQ-076** | EXPLICIT
The portfolio shows its totals and how it is split across asset types.
- Acceptance criteria:
  - The totals are amount invested, current value and gain, in rupees and as a percentage.
  - The split shows the shares of equity, debt, gold and other, by current value.
  - A fund whose name mentions gold is gold. A fund whose name mentions debt, liquid, gilt, bond, money market, overnight, corporate, treasury or similar is debt. Other funds are equity.

**REQ-077** | EXPLICIT
The user can import a CAS (Consolidated Account Statement) PDF. It is read on the phone.
- Acceptance criteria:
  - The user picks the PDF and enters its password. The note explains that CAS files are locked with the password set when requesting them.
  - A wrong password shows "Wrong password, try again".
  - A file that can't be read shows "Couldn't read that file. Is it a CAS PDF?".
  - The PDF and its password are never stored.

**REQ-078** | EXPLICIT
Only CAMS and KFintech (including MF Central) statements are supported.
- Acceptance criteria:
  - Any other PDF shows "This doesn't look like a CAMS / KFintech CAS. NSDL/CDSL statements aren't supported yet."

**REQ-079** | EXPLICIT
Before importing, the user sees what was found.
- Acceptance criteria:
  - The preview shows "Found N funds" and "Statement value ₹X · read on this phone".
  - A statement with no current holdings shows "No current holdings found in this statement." and imports nothing.
  - Nothing is saved until the user taps Import.

**REQ-080** | EXPLICIT
Imported funds are linked to the daily price list so their value keeps updating.
- Acceptance criteria:
  - Each fund is matched to the price list by its ISIN code.
  - A fund that can't be matched is valued at the price in the statement.
  - If the statement gives no cost for a fund, its market value is used as the amount invested.
  - After import, "Imported N funds" is shown.

**REQ-081** | EXPLICIT
Importing a newer statement updates funds instead of duplicating them.
- Acceptance criteria:
  - A fund with the same ISIN and folio as an earlier import is updated, not added again.
  - A SIP amount the user set by hand on that fund is kept.

**REQ-082** | EXPLICIT
The screen explains how prices stay private.
- Acceptance criteria:
  - The screen states that the full public list is downloaded, the same file for every user, so no one learns which funds the user holds.
