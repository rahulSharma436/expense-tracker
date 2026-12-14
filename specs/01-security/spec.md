# App Lock and Privacy Screen

Depends on: 00-shared

**REQ-010** | EXPLICIT
The app is locked whenever it is opened, and unlocks with the user's fingerprint or phone PIN.
- Acceptance criteria:
  - On opening, a "Vault is locked" screen is shown and no financial data is visible.
  - A successful fingerprint or phone PIN check unlocks the app.
  - The phone PIN works as a backup when the fingerprint is not recognised.

**REQ-011** | EXPLICIT
A failed unlock keeps the app locked and lets the user try again.
- Acceptance criteria:
  - After a failed or cancelled check, "Not recognised. Tap to try again." is shown and the app stays locked.

**REQ-012** | EXPLICIT
The app locks again after it has been in the background for the chosen time.
- Acceptance criteria:
  - The choices are "Right away", "30 sec" and "2 min". The default is 30 sec.
  - Returning after at least the chosen time shows the lock screen.
  - Returning sooner does not lock the app.
  - The choice is kept between visits.

**REQ-013** | EXPLICIT
Leaving the app for the system unlock prompt or the system file picker does not count as leaving.
- Acceptance criteria:
  - The fingerprint prompt itself never triggers the auto-lock.
  - Choosing a statement file in the system file picker and returning does not lock the app.

**REQ-014** | INFERRED
On a phone with no fingerprint and no screen lock, the app does not block the user.
- Acceptance criteria:
  - With no fingerprint and no screen lock set on the phone, the app opens without a check.

**REQ-015** | EXPLICIT
Screenshots and screen recordings of the app are blocked, and its content is hidden in the recent-apps view.
- Acceptance criteria:
  - A screenshot taken inside the app shows no app content.
  - The recent-apps view does not show the app's content.
  - This cannot be turned off.

**REQ-016** | EXPLICIT
Headline amounts stay hidden until the user taps one and passes the fingerprint or PIN check.
- Acceptance criteria:
  - Net, money in, money out and portfolio value are shown as "₹ ••••••" while hidden.
  - Tapping a hidden amount asks for the fingerprint or PIN. After a successful check, all headline amounts are shown.
  - The amounts are hidden again when the app goes to the background or locks.

**REQ-017** | EXPLICIT
The user can turn hidden amounts on or off in Settings. It is on by default.
- Acceptance criteria:
  - With the setting off, headline amounts are always shown.
  - Turning the setting on again hides them straight away.
