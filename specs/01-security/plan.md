# Plan: App Lock and Privacy Screen

## Libraries

- `local_auth` for the fingerprint or phone PIN check (`biometricOnly: false`, so the PIN is the backup; `stickyAuth: true`).

## Components

- `AppLock` (`ChangeNotifier` + `WidgetsBindingObserver`)
  - `isLocked` starts as `true`.
  - `authenticate(reason)` is shared by unlocking and revealing amounts. It returns `true` when `isDeviceSupported()` is false (REQ-014), and refuses to run twice at once.
  - On `paused`/`hidden`, it records `_backgroundedAt`, unless an unlock check is running or `withoutAutoLock()` is in use. On `resumed`, it locks if the time away is at least `timeout`.
  - `withoutAutoLock(action)` wraps the file picker (REQ-013).
  - The timeout is saved in `meta` as `lock.timeoutSec`.
- `RevealController`: listens to `AppLock` and to the app lifecycle. It hides on `paused` and on lock. It does not hide on `inactive`, because the fingerprint prompt causes that state.
- `HiddenAmount` widget: shows "₹ ••••••" with an accessibility label ("Amount hidden. Tap and authenticate to show.").
- Android `MainActivity`: sets `WindowManager.LayoutParams.FLAG_SECURE` in `onCreate` (REQ-015).

## Testing

- Unit test `AppLock` with a fake `LocalAuthentication` and a fake clock: the lock times out, the prompt doesn't cause a lock, and a phone without a screen lock is let in.
- Widget test: the lock screen hides all content, and a hidden amount shows dots.
- Manual check on a device: screenshots are blocked and the recent-apps view is blank.
