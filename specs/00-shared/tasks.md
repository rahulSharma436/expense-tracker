# Tasks: Shared Rules

## T-00-1 Encrypted on-device store
- Covers: REQ-001, REQ-002, REQ-005
- Depends on: none
- Description: Create the single on-device data store. On first launch, generate a random key, keep it in the phone's secure key storage and open the store with it. On later launches, open the store with the saved key. Save every change as it is made, and let every screen know when data changes so it refreshes.
- Done when: data survives closing and reopening the app, the store file cannot be opened without the key, and a change on one screen shows on another without a restart.

## T-00-2 Money handling
- Covers: REQ-003
- Depends on: none
- Description: Provide one shared way to hold, add and compare amounts, exact to the paisa, used by every module. There is no currency choice.
- Done when: sums of amounts with paise are exact, and no currency choice exists anywhere.

## T-00-3 Money display
- Covers: REQ-004
- Depends on: T-00-2
- Description: Provide the shared display formats: whole rupees with Indian grouping, exact with paise, short form (Cr, L, k) and signed (+ and real minus).
- Done when: ₹124000 shows as "₹1,24,000", short forms show as ₹1.2Cr, ₹6.82L and ₹85.6k, and signed amounts use a real minus.

## T-00-4 Public data client
- Covers: REQ-006, REQ-007
- Depends on: none
- Description: Provide the app's only way to reach the internet. Allow only secure requests to the approved public data sites, with no query text and no cookies. Follow redirects one hop at a time and check each hop against the approved list. Keep an in-memory log of every request (time, address, result, size) and show it on a "See every network request" screen.
- Done when: a request to a site not on the list is refused, a redirect to such a site is refused, and every request made appears in the log.

## T-00-5 No third-party tracking
- Covers: REQ-008
- Depends on: none
- Description: Include no analytics, crash reporting or advertising libraries, and check this on every dependency change.
- Done when: the dependency list contains no analytics, crash-reporting or advertising library.

## T-00-6 Erase all data
- Covers: REQ-009
- Depends on: T-00-1
- Description: In Settings, add "Erase all data from this phone". Ask the user to type ERASE before the button works. Delete the data store and its key, then restart the app at onboarding.
- Done when: after confirming, all data is gone and onboarding starts, and without typing ERASE nothing is deleted.
