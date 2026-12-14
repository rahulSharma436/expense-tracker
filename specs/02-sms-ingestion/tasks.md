# Tasks: Reading Bank and UPI SMS

## T-02-1 SMS access and reader
- Covers: REQ-018, REQ-030
- Depends on: none
- Description: Ask for SMS access only when the user chooses it (in onboarding or Settings). Provide a way to read inbox messages since a given time and to receive new messages as they arrive. Without access, return nothing and show the "SMS access is off" notice. Show the access status in Settings.
- Done when: no message is read without access, and the notice and Settings status match the access state.

## T-02-2 Sender filter
- Covers: REQ-019
- Depends on: none
- Description: Accept only business sender IDs (two letters, a dash, 3 to 9 letters or digits, and an optional one-letter suffix). Ignore everything else.
- Done when: "VM-ABCBNK" and "AD-XYZBNK-S" are accepted, and personal numbers are ignored.

## T-02-3 Message classifier
- Covers: REQ-021, REQ-023
- Depends on: T-02-2
- Description: Check for an OTP first, then a bill (only if no debit or credit word appears), then a transaction. Ignore messages with no amount or a zero amount, and promotional messages that name no account. When unsure, ignore the message rather than invent a transaction.
- Done when: each example in REQ-021 and REQ-023 is classified as stated.

## T-02-4 Transaction extraction
- Covers: REQ-022, REQ-024, REQ-025
- Depends on: T-02-3, T-00-2
- Description: Extract the amount (skipping the balance amount), direction (earliest debit or credit word), account digits, merchant or payer, payment method and balance. Tidy the merchant to title case unless it is a UPI handle. Use the message's received time as the date. Mark the transaction for review when no merchant was found.
- Done when: each example in REQ-022 and REQ-025 gives the stated result, and the date equals the received time.

## T-02-5 Inbox scan without duplicates
- Covers: REQ-020, REQ-026, REQ-028
- Depends on: T-02-1, T-02-4, T-03-1, T-05-1
- Description: Scan the last 90 days on first run, then from the last scan time minus 2 days. Give each message a one-way fingerprint (from its sender, time and text) and store only that fingerprint with the extracted details, never the text. Skip messages whose fingerprint is already stored. Save the scan time after each scan. Offer Resync and Full resync, and report how many new items were added. Never run two scans at once.
- Done when: rescanning the same messages adds nothing, no SMS text is in the stored data, and both resync options report correctly.

## T-02-6 Live messages
- Covers: REQ-027
- Depends on: T-02-5
- Description: While the app is running, process each new message as it arrives, using the same steps as the scan.
- Done when: a new bank SMS shows as a transaction with no refresh.

## T-02-7 Card bill payment clears dues
- Covers: REQ-029
- Depends on: T-02-4, T-05-3
- Description: Treat a money-in message as a card bill payment when it mentions "card" and "payment" and has no refund, reversal, cashback or reward words. When such a transaction is added, mark that card's unpaid dues, due within 45 days either side of it, as paid.
- Done when: the payment clears only that card's dues in the window, and a refund message clears nothing.
