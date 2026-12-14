# Tasks: Onboarding, Home and Navigation

## T-09-1 Onboarding flow
- Covers: REQ-091, REQ-092, REQ-093, REQ-094, REQ-095
- Depends on: T-01-1, T-02-1, T-02-5
- Description: Build the five steps with back navigation and the "n / 4" progress. The lock step runs the unlock check and shows the failure message. The SMS step asks for access or skips. If access was given, run the first 90-day scan before the final step and show the counts found. Save that onboarding is done, so it is shown only once.
- Done when: a new install shows the flow once, skipping SMS still finishes, and the final step shows the right counts.

## T-09-2 App shell and navigation
- Covers: REQ-099
- Depends on: T-01-1
- Description: After unlocking, show the bottom bar with Home, Activity, Invest, Insights and Settings, starting on Home. Keep each tab's scroll position when switching.
- Done when: every tab opens its screen, and the app opens on Home.

## T-09-3 Home screen
- Covers: REQ-096, REQ-097, REQ-098
- Depends on: T-01-4, T-03-5, T-04-4, T-05-5, T-06-3
- Description: Show the header, this month's net, in and out (using hidden amounts), the active OTP card, the upcoming dues with their total and "All dues", recent transactions with "All activity", and a way into accounts. Show the empty states from REQ-039 and REQ-057. Refresh when data changes.
- Done when: each section shows the right data and empty state, and amounts follow the hidden setting.

## T-09-4 Settings screen
- Covers: supports REQ-007, REQ-009, REQ-012, REQ-015, REQ-017, REQ-028, REQ-030
- Depends on: T-00-4, T-00-6, T-01-2, T-01-3, T-01-4, T-02-5
- Description: Group the settings controls in one "Privacy & settings" screen: SMS access status, Resync and Full resync, the OTP note ("Hidden, cleared after 10 min, never saved"), the lock timing, hidden amounts, the screenshots note, network requests, the encrypted backup ("Coming soon") and Erase all data.
- Done when: every control works as specified in its own module.
