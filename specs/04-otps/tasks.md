# Tasks: OTPs

## T-04-1 OTP code extraction
- Covers: REQ-042
- Depends on: T-02-3
- Description: Detect OTP words. Remove amounts and masked or labelled account numbers from the text, then find 4 to 8 digit codes and pick the one nearest the OTP word. Return the account digits too, if present.
- Done when: the examples in REQ-042 give the right code, and amounts and account digits are never returned as the code.

## T-04-2 In-memory OTP list
- Covers: REQ-043, REQ-044, REQ-048
- Depends on: none
- Description: Keep OTPs in memory only, newest first. Drop any OTP 10 minutes after it was received. While OTPs exist, tick once a second so the countdowns update, and stop ticking when the list is empty. Ignore an OTP with the same code and received time as one already listed.
- Done when: nothing about OTPs is written to storage, they expire at 10 minutes, duplicates appear once, and the newest is first.

## T-04-3 Route OTPs from SMS
- Covers: REQ-046, REQ-047
- Depends on: T-04-1, T-04-2, T-02-5, T-02-6
- Description: Add every live OTP message to the list. For OTPs found by an inbox scan, add only those received less than 10 minutes ago. Label each one with "A/c ••digits", or the sender ID when there is no account.
- Done when: old OTPs from a scan are skipped, fresh ones are shown, and each shows the right source.

## T-04-4 OTP card
- Covers: REQ-044, REQ-045, REQ-046
- Depends on: T-04-2
- Description: Show the latest OTP on the home screen as a card with its source, the code masked as dots, an eye button to reveal or hide it, and the time left.
- Done when: the code is masked by default, the eye toggles it, and the countdown reaches zero as the card disappears.
