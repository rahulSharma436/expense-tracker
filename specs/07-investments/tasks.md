# Tasks: Investments

## T-07-1 Holdings store and valuation
- Covers: REQ-075, REQ-076
- Depends on: T-00-1, T-00-2
- Description: Store holdings with kind, name, fund code, units, amount invested, price entered by hand, SIP amount and day, ISIN and folio. Value each holding at units × latest price, or at the amount invested when there is no price. Work out gains and the portfolio totals. Classify each holding as equity, debt, gold or other, using the name rules in REQ-076.
- Done when: values, gains and the asset split match hand-worked examples, including a holding with no price.

## T-07-2 Price list download
- Covers: REQ-073, REQ-074, REQ-082
- Depends on: T-00-4
- Description: Download the full public NAV file through the public data client. Read its column layout from the header row, so an added column does not break it. Keep each fund's code, name, ISINs, price to 4 decimals and price date. Replace the local list in one step only if the new list has at least 1,000 funds. Skip downloads within 12 hours unless forced. Save the download time. Show the status and error messages.
- Done when: an incomplete download leaves the old list in place, a second download within 12 hours is skipped unless forced, and the messages in REQ-074 appear.

## T-07-3 Fund search
- Covers: REQ-070
- Depends on: T-07-2
- Description: Search the local list for names containing every typed word, ignoring case, sorted by name, at most 30 results.
- Done when: multi-word searches match regardless of word order, and no network request is made.

## T-07-4 Add and remove holdings by hand
- Covers: REQ-069, REQ-071, REQ-072
- Depends on: T-07-1, T-07-3
- Description: Show the empty state. Add a flow: search, pick a fund, enter units, amount invested and an optional SIP, then save. Refuse values of 0 or less. Add a remove action with a confirmation.
- Done when: a valid holding appears with its value, invalid input is refused, and removal needs confirmation.

## T-07-5 CAS reading
- Covers: REQ-077, REQ-078
- Depends on: none
- Description: Pick a PDF through the system picker without triggering the auto-lock (T-01-2), and open it with the user's password. Extract its text on the phone, check it is a CAMS or KFintech CAS, then read each fund's name, ISIN, folio, closing units, price, cost and market value. Match on labels, not positions. Delete the temporary copy afterwards, and never store the password.
- Done when: a sample CAS gives the right funds, a wrong password and a wrong file type show their messages, and no copy of the file is left behind.

## T-07-6 CAS preview and import
- Covers: REQ-079, REQ-080, REQ-081
- Depends on: T-07-5, T-07-1, T-07-2
- Description: Show the preview (fund count and statement value). On Import, make sure the price list has ISINs (download it if not), match each fund by ISIN, and add or update by ISIN and folio. Keep any SIP set by hand, and use the market value when no cost is given. Report the number imported.
- Done when: importing the same statement twice leaves one holding per fund, SIPs set by hand survive, and unmatched funds use the statement price.
