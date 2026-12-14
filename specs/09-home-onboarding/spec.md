# Onboarding, Home and Navigation

Depends on: all other modules

**REQ-091** | EXPLICIT
On first use, the app walks the user through a short setup, shown only once.
- Acceptance criteria:
  - The steps are, in order: welcome, fingerprint lock, SMS access, investments and "You're set up". Progress is shown as "1 / 4" to "4 / 4" after the welcome.
  - The user can go back to the previous step.
  - After finishing, the setup is not shown again, unless all data is erased (REQ-009).

**REQ-092** | EXPLICIT
The welcome step explains the privacy promise.
- Acceptance criteria:
  - It states "Your money, tracked on your phone. Only your phone." and points out: encrypted on this phone, no account or sign-up, nothing uploaded, ever.

**REQ-093** | EXPLICIT
The lock step turns on the fingerprint lock.
- Acceptance criteria:
  - "Turn on fingerprint lock" runs a fingerprint or PIN check. When it passes, the setup moves on.
  - When it fails, "That didn't work. Try again, or check a screen lock is set on this phone." is shown.
  - The step says the phone PIN works as a backup, and that the app locks 30 seconds after the user leaves it.

**REQ-094** | EXPLICIT
The SMS step asks for SMS access and lets the user skip it.
- Acceptance criteria:
  - It shows a sample bank SMS and the transaction it becomes, read on the phone.
  - "Allow SMS access" asks for access. "Skip, I'll add things myself" moves on without it.
  - When skipped, the step says transactions can be added by hand, or SMS access allowed later in Settings.

**REQ-095** | EXPLICIT
The final step summarises what was found.
- Acceptance criteria:
  - If SMS access was given, it says the app read the last 90 days of bank SMS and shows the counts of transactions and dues found.
  - "Open Vault" goes to the home screen.

**REQ-096** | EXPLICIT
The home screen shows this month's net, money in and money out.
- Acceptance criteria:
  - Net is this month's money in minus money out, labelled with the month (for example "NET · DECEMBER").
  - The three amounts follow the hidden amounts setting (REQ-016).
  - The header says "ENCRYPTED · OFFLINE".

**REQ-097** | EXPLICIT
The home screen shows the upcoming dues and the latest OTP.
- Acceptance criteria:
  - The upcoming dues section shows their total and the soonest dues with "In N days", and links to "All dues".
  - When an OTP is active, its card (REQ-045) is shown at the top.

**REQ-098** | EXPLICIT
The home screen shows recent transactions, and links to the full activity and accounts.
- Acceptance criteria:
  - The most recent transactions are listed, with "All activity" leading to the activity list.
  - The accounts screen can be opened from the home screen.

**REQ-099** | EXPLICIT
The main sections are reached from a bottom bar: Home, Activity, Invest, Insights and Settings.
- Acceptance criteria:
  - Each of the five tabs opens its section, and the chosen tab is highlighted.
  - The app opens on Home after unlocking.
