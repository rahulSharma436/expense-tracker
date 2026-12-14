# Specs Index

Vault is a private personal finance tracker for India. Every piece of data stays on the user's phone: there is no server, no account and no cloud database.

Each module folder has three files:

- `spec.md`: functional requirements only, with no technical content. Each requirement has an ID (REQ-xxx), a tag and acceptance criteria.
- `tasks.md`: detailed tasks, each traced to the REQ IDs it covers.
- `plan.md`: the technical plan for the module: stack choices, data, components and test approach.

Requirement tags:

- **EXPLICIT**: stated in the product brief or the architecture decisions.
- **INFERRED**: added to fill a gap the brief left open, using the recommended option.

## Modules in build order

| Module | Requirements |
|---|---|
| 00-shared | REQ-001 to 009 |
| 01-security | REQ-010 to 017 |
| 02-sms-ingestion | REQ-018 to 030 |
| 03-transactions | REQ-031 to 041 |
| 04-otps | REQ-042 to 048 |
| 05-dues | REQ-049 to 058 |
| 06-accounts | REQ-059 to 068 |
| 07-investments | REQ-069 to 082 |
| 08-insights | REQ-083 to 090 |
| 09-home-onboarding | REQ-091 to 099 |

Cross-module rules:

- REQ-029 (a card-bill payment clears that card's dues) spans 02-sms-ingestion and 05-dues.
- REQ-006 (the only network use) limits 07-investments to downloading public price lists.
- REQ-016 (hidden amounts) applies to the headline amounts on 09-home-onboarding and 07-investments.
- Insights (08) read transactions, dues and holdings, but never change them.

## Decisions

See [decisions.md](decisions.md) for the decisions behind these specs and the ones still open.

## Out of Scope

- iOS. iOS gives apps no SMS access, so automatic tracking and OTPs only work on Android.
- An encrypted backup file and restoring it on a new phone (planned for a later release).
- Importing bank statements (PDF or CSV).
- Live or end-of-day prices for stocks and gold. These holdings are valued at the amount invested.
- NSDL and CDSL statements. Only CAMS and KFintech statements can be imported.
- Detecting repeating bills automatically and creating dues for them.
- Personalised investment advice ("buy fund X").
- Multiple users, sign-in, cloud sync, analytics and ads.
