# Plan: Onboarding, Home and Navigation

## Startup sequence (`main.dart`)

1. `VaultDatabase.open()` creates the key on first launch.
2. Build the services: `FinanceRepository`, `PortfolioRepository(PublicDataClient)`, `OtpStore`, `SmsIngestor`, `AppLock` (with the timeout from `meta`) and `RevealController`.
3. Pass them to every screen through `AppScope` (an `InheritedWidget`).
4. `App` shows `Onboarding` if `meta['onboarded']` is not `'1'`, otherwise the lock gate followed by `Shell`. Before onboarding there is no data yet, so `AppLock` starts unlocked and the lock is set up in onboarding's first step.
5. When `Shell` opens: `scanInbox()`, then `ingestor.listen()`. It scans again when the app comes back to the foreground. Prices are refreshed from the Invest tab, which respects the 12-hour rule.

## UI

- Theme: `VaultTheme`, the dark "Vault" palette and type from decision D-8. Numbers use IBM Plex Mono with tabular figures. Fonts are bundled, not fetched.
- `Shell`: a `NavigationBar` with 5 destinations inside an `IndexedStack`, so each tab keeps its state.
- `HomeScreen`: a `FutureBuilder` keyed on repository notifications. Its sections are net/in/out (`HiddenAmount`), `OtpCard`, dues and recent activity.
- `Onboarding`: a `_step` index over 5 page builders, with `AnimatedSwitcher` between them.

## Testing

- Widget tests: onboarding shows once, the skip path works, the shell has 5 tabs, and the home empty states show.
- Manual run on an Android phone with real bank SMS before each release.
