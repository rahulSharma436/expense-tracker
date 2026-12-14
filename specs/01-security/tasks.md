# Tasks: App Lock and Privacy Screen

## T-01-1 Lock screen and unlock
- Covers: REQ-010, REQ-011, REQ-014
- Depends on: T-00-1
- Description: Start the app locked and show the lock screen in place of all content. Unlock with the fingerprint, with the phone PIN as a backup. On failure or cancel, show "Not recognised. Tap to try again." and stay locked. If the phone has no fingerprint and no screen lock, let the user in. Ignore a second unlock request while one is in progress.
- Done when: a correct check unlocks, a failed check stays locked with the message, and a phone without a screen lock opens without a check.

## T-01-2 Auto-lock after time away
- Covers: REQ-012, REQ-013
- Depends on: T-01-1
- Description: Record when the app goes to the background and, on return, lock it if the chosen time has passed. Offer Right away, 30 sec (default) and 2 min in Settings, and save the choice. Do not start the timer while the unlock prompt is showing or while the file picker is open.
- Done when: each choice locks after its time and not before, the choice survives a restart, and using the unlock prompt or file picker never locks the app.

## T-01-3 Block screenshots
- Covers: REQ-015
- Depends on: none
- Description: Mark the app window as secure, so screenshots and screen recordings show nothing and the recent-apps view hides its content. Show "Screenshots blocked · Always on. Also hides Vault in recent apps." in Settings.
- Done when: a screenshot shows no app content, and the recent-apps thumbnail is blank.

## T-01-4 Hidden amounts
- Covers: REQ-016, REQ-017
- Depends on: T-01-1
- Description: Provide a shared way to show a headline amount. While hidden, show "₹ ••••••". On tap, ask for the fingerprint or PIN, and on success show all headline amounts. Hide them again when the app goes to the background or locks. Add a Settings switch, on by default, that turns hiding on or off.
- Done when: amounts start hidden, one successful check shows all of them, they hide again after going to the background, and the switch works both ways.
