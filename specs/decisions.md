# Decisions

## Approved

| # | Decision | Reason |
|---|---|---|
| D-1 | All data stays on the phone, in one encrypted file. No backend and no account. | Privacy is the product's core promise: financial data must never leave the phone. |
| D-2 | Android first. | Android is the only platform that lets an app read SMS, which automatic tracking and OTPs depend on. |
| D-3 | India scope: rupees, UPI, SIPs, CAMS/KFintech statements, AMFI fund prices. | Matches the target users. |
| D-4 | Flutter for the UI, with a small amount of native Android code for reading SMS and picking files. | One codebase if iOS is added later, and native code only where Flutter has no safe option. |
| D-5 | Prices are fetched by downloading the whole public list, never by asking for one fund. | A request for one fund would tell the server what the user owns. A full download is identical for every user. |
| D-6 | Insights describe the user's own data and never recommend a specific product. | Personalised investment advice needs SEBI Investment Adviser registration. |
| D-7 | OTPs are kept in memory only and expire after 10 minutes. | OTPs are the most sensitive data the app sees. |
| D-8 | Visual style: the "Vault" design (dark, IBM Plex Sans with Plex Mono for numbers, accent #7C9CFF, mint #6EE7B7 for money in, orange #FFB08A for money out). | Chosen from the design options. |

## Open

| # | Question | Recommended option |
|---|---|---|
| O-1 | When should iOS ship? | Later, as a version with manual entry and statement import only. |
| O-2 | When should the encrypted backup file ship? | In the next release: without it, a lost phone means lost data. |
| O-3 | Which source should stock prices come from? | The exchange's daily price file (bhavcopy), downloaded in full like fund prices. |
| O-4 | Google Play needs a permissions declaration for reading SMS. Who owns it? | Prepare it before the first store release and allow time for review. |
