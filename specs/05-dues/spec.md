# Dues

Depends on: 02-sms-ingestion, 06-accounts (balances)

**REQ-049** | EXPLICIT
Bills and card statements in SMS become dues.
- Acceptance criteria:
  - From "Total due Rs 18,240, min due Rs 920, due by 09-Dec-26 on card XX4821", a due is created for ₹18,240, due 9 December 2026, with a minimum of ₹920, for card 4821.
  - A card due is titled "Credit card ••4821". Any other bill is titled "Bill from" followed by the sender's name (for example "Bill from POWERC").
  - A message without both an amount and a due date creates no due.

**REQ-050** | EXPLICIT
Due dates are read in the common formats used in Indian SMS.
- Acceptance criteria:
  - "09-12-2026", "09/12/26", "09-Dec-26", "09 Dec 2026" and "9th Dec" are all read as 9 December.
  - A date with no year takes the year of the message, except that a January date in a December message means next January.
  - An impossible date such as "31-02-2026" creates no due.

**REQ-051** | EXPLICIT
Several reminders for one bill become one due.
- Acceptance criteria:
  - Two dues are the same bill if they fall on the same day and share an account. If either has no account, they are the same bill if their titles match, ignoring letter case.
  - A later reminder for the same bill updates its amount and minimum, and does not create a second due.
  - A reminder never changes whether the due is marked paid.

**REQ-052** | EXPLICIT
The user can add a due by hand.
- Acceptance criteria:
  - The form asks "What is it?", the amount (₹) and the due date. The date is 7 days from today by default.
  - A due with an empty title or an amount of 0 or less is not saved.

**REQ-053** | EXPLICIT
The user can mark a due as paid, and undo it.
- Acceptance criteria:
  - After marking a due paid, "<title> marked as paid" is shown with an Undo button.
  - Undo makes the due unpaid again.
  - Marking a due paid also marks any duplicate reminders of the same bill as paid.

**REQ-054** | EXPLICIT
Upcoming dues are the unpaid dues from today onward, soonest first.
- Acceptance criteria:
  - A paid due is not listed.
  - A due dated before today is not listed.
  - Each due shows its amount, its due date and "In N days".
  - Dues are grouped, with "This week" first.

**REQ-055** | EXPLICIT
The dues screen compares what is left to pay this month with the money in the accounts.
- Acceptance criteria:
  - "Left to pay" is the total of this month's unpaid dues.
  - The balance is the sum of the newest reported balance of each account.
  - If the balance covers the dues, "All covered" is shown. Otherwise, "Short by ₹X" is shown, where X is the difference.
  - If no account has a known balance, no comparison is shown.

**REQ-056** | EXPLICIT
Each due says where it came from.
- Acceptance criteria:
  - A due from an SMS shows "Found in an SMS".
  - A due added by hand shows "You added this".

**REQ-057** | EXPLICIT
When there are no upcoming dues, the app says so.
- Acceptance criteria:
  - The dues screen shows "Nothing due." with a note that card statements and bills found in SMS show up here.
  - The home screen shows "Nothing due. Bills found in your SMS will show up here."

**REQ-058** | INFERRED
Dues update straight away after any change.
- Acceptance criteria:
  - Adding, merging or marking a due paid (by hand, or by a card payment message as in REQ-029) changes the dues screen, the home screen and the insights without a restart.
