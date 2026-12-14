# Shared Rules

Depends on: None

**REQ-001** | EXPLICIT
All of the user's data is stored only on their phone. There is no account, no sign-up and no server that holds user data.
- Acceptance criteria:
  - Every feature can be used without creating an account or signing in.
  - No transaction, due, holding, setting or OTP is ever sent off the phone.

**REQ-002** | EXPLICIT
The stored data is encrypted, with a key that is created on the phone and never leaves it.
- Acceptance criteria:
  - The data file cannot be read without the key, even if copied off the phone.
  - The key is created on first launch and is never shown to the user or exported.

**REQ-003** | EXPLICIT
All amounts are in Indian rupees, exact to the paisa, with no currency choice or conversion.
- Acceptance criteria:
  - No screen offers a currency choice.
  - Sums of amounts with paise are exact (for example ₹0.10 + ₹0.20 equals ₹0.30).

**REQ-004** | EXPLICIT
Amounts are shown in the Indian style.
- Acceptance criteria:
  - ₹124000 is shown as "₹1,24,000".
  - Amounts are rounded to whole rupees, except where exact paise are needed (for example a balance of ₹72,970.50).
  - In tight spaces a short form is used: ₹1.2Cr for crores, ₹6.82L for lakhs, ₹85.6k for thousands.
  - A signed amount shows "+₹499" for money in and "−₹1,240" for money out, using a real minus sign.

**REQ-005** | EXPLICIT
Data persists between visits, and every change appears on every screen straight away.
- Acceptance criteria:
  - Data added in one visit is present when the app is opened again.
  - A change made on one screen (for example a new category) shows on all other screens without restarting the app.

**REQ-006** | EXPLICIT
The app goes online only to download public data, and every request is the same for every user.
- Acceptance criteria:
  - Requests go only to an approved list of public data sites, over a secure connection.
  - A request to any other site is refused, including when an approved site redirects to it.
  - No request carries anything about the user: no search terms, no fund names, no account details, no cookies.

**REQ-007** | EXPLICIT
The user can see every network request the app has made since it was opened.
- Acceptance criteria:
  - Each entry shows the time, the full address, the result and the size downloaded.
  - When there have been no requests, "No requests yet." is shown.

**REQ-008** | EXPLICIT
The app has no analytics, crash reporting or advertising.
- Acceptance criteria:
  - No usage, crash or advertising data is collected or sent.

**REQ-009** | EXPLICIT
The user can erase all data from the phone.
- Acceptance criteria:
  - Erasing asks the user to type ERASE to confirm. Nothing is erased until they do.
  - After erasing, every transaction, due, holding and setting is gone, and the app starts again as on first use.
  - Erased data cannot be recovered.
