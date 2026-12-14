# Reading Bank and UPI SMS

Depends on: 00-shared, 03-transactions (categories), 04-otps, 05-dues

**REQ-018** | EXPLICIT
The app reads SMS only after the user allows it, and works without it.
- Acceptance criteria:
  - No message is read until the user grants SMS access.
  - Without SMS access, all other features work, and a notice says "SMS access is off. Turn it on in Settings to sync messages."

**REQ-019** | EXPLICIT
Only messages from business senders (banks, card issuers, payment services) are read. Messages from personal numbers are always ignored.
- Acceptance criteria:
  - A message from a sender like "VM-ABCBNK" or "AD-XYZBNK-S" is read.
  - A message from a phone number like "+919812345678" is ignored, even if it mentions an amount.

**REQ-020** | EXPLICIT
The text of an SMS is never stored. Only the details taken from it are kept.
- Acceptance criteria:
  - After a message is read, its full text cannot be found anywhere in the app's data.
  - A stored transaction or due holds only its extracted details.

**REQ-021** | EXPLICIT
Each message is treated as an OTP, a bill, a transaction or nothing, in that order of priority.
- Acceptance criteria:
  - A message with an OTP word and a code is treated as an OTP, even if it also mentions an amount ("OTP for Rs 500 txn").
  - A message that states an amount due and a due date, and says nothing was debited or credited, is treated as a bill.
  - A message that says money was debited or credited is treated as a transaction.
  - Any other message is ignored.

**REQ-022** | EXPLICIT
For a transaction, the app takes the amount, whether money went in or out, the account, the merchant or payer, the payment method and the balance.
- Acceptance criteria:
  - Amounts written as "Rs 1,240", "Rs.1,240.50", "INR 500" or "₹99" are read correctly.
  - Words like debited, spent, paid, withdrawn, sent or purchase mean money out. Words like credited, received, deposited, refunded or reversed mean money in. If both appear, the earlier one wins.
  - The account is the last 3 or 4 digits shown (for example "A/c XX4821" gives 4821).
  - For money out, the merchant follows words like "at", "to" or "VPA". For money in, the payer follows "from" or "by", but payment network names like NEFT or IMPS are not treated as the payer.
  - The payment method is UPI, card, net banking, ATM or other.
  - A balance stated in the message ("Avl bal Rs.72,970.00") is kept as the balance and is never taken as the transaction amount.

**REQ-023** | EXPLICIT
Messages that cannot be trusted as transactions are ignored.
- Acceptance criteria:
  - A message with no amount, or an amount of 0, creates nothing.
  - A promotional message (for example "pre-approved loan credited instantly, apply now") creates nothing unless it names an account.

**REQ-024** | EXPLICIT
A transaction from an SMS is dated at the time the message was received.
- Acceptance criteria:
  - The transaction's date and time equal the message's received time.

**REQ-025** | EXPLICIT
Merchant names are tidied, and a transaction with no merchant is marked for review.
- Acceptance criteria:
  - "GROCERY MART" is shown as "Grocery Mart".
  - A UPI handle such as "shop.owner@okbank" is kept as written.
  - A transaction where no merchant or payer was found is marked as needing review.

**REQ-026** | EXPLICIT
The first scan reads the last 90 days of messages. Later scans read from the last scan onward, and the same message is never added twice.
- Acceptance criteria:
  - On the first scan, messages from the last 90 days are read.
  - Each later scan also re-reads the 2 days before the last scan, so a late message is not missed.
  - Reading a message a second time never creates a second transaction or due.

**REQ-027** | EXPLICIT
New messages are processed as they arrive while the app is running.
- Acceptance criteria:
  - A bank SMS received while the app is open appears as a transaction without a manual refresh.

**REQ-028** | EXPLICIT
The user can re-read messages at any time.
- Acceptance criteria:
  - "Resync" reads messages since the last scan.
  - "Full resync" re-reads the last 90 days, and nothing is duplicated.
  - After a resync, the app shows "Added N new items" or "Up to date. No new bank messages."

**REQ-029** | EXPLICIT
A card bill payment message marks that card's unpaid dues from around the same time as paid.
- Acceptance criteria:
  - A message saying a payment was received towards card ••4821 marks unpaid dues for card 4821, due within 45 days before or after the payment, as paid.
  - A refund, reversal, cashback or reward message for the card does not mark any due as paid.
  - Dues for other cards are not changed.

**REQ-030** | EXPLICIT
Settings shows whether SMS access is allowed.
- Acceptance criteria:
  - When allowed: "Allowed · read on this phone, SMS text never saved".
  - When not allowed: "Not allowed · add transactions by hand".
