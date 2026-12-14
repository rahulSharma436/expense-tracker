# OTPs

Depends on: 02-sms-ingestion

**REQ-042** | EXPLICIT
The app finds the one-time code in OTP messages.
- Acceptance criteria:
  - A message is treated as an OTP when it contains a word like OTP, one-time password, verification code, passcode or security code, and a code of 4 to 8 digits.
  - Digits that belong to an amount ("Rs 1,500") or a masked account ("XX4821") are never taken as the code.
  - When there are several candidate codes, the one closest to the OTP word is used.

**REQ-043** | EXPLICIT
OTPs are never saved. They exist only while the app is running.
- Acceptance criteria:
  - No OTP is in the stored data or in any backup.
  - After the app is closed and reopened, no earlier OTP is shown.

**REQ-044** | EXPLICIT
Each OTP disappears 10 minutes after it was received, and shows how long it has left.
- Acceptance criteria:
  - An OTP received 9 minutes ago is shown, with about 1 minute left.
  - An OTP received 10 minutes ago or earlier is not shown.
  - The time left counts down every second.

**REQ-045** | EXPLICIT
OTPs are masked until the user reveals them.
- Acceptance criteria:
  - The code is shown as one dot per digit.
  - Tapping the eye button shows the code. Tapping it again hides it.

**REQ-046** | EXPLICIT
Each OTP shows where it came from.
- Acceptance criteria:
  - If the message names an account, it shows "OTP · A/c ••4821".
  - Otherwise it shows the sender ID.

**REQ-047** | EXPLICIT
OTPs found while scanning older messages are shown only if they are still less than 10 minutes old.
- Acceptance criteria:
  - A scan that finds an OTP from yesterday does not show it.
  - A scan that finds an OTP from 3 minutes ago shows it.

**REQ-048** | EXPLICIT
The same OTP is shown only once, and the newest OTP comes first.
- Acceptance criteria:
  - The same message delivered live and again by a scan appears once.
  - With two OTPs, the more recently received one is listed first.
