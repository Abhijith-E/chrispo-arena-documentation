<div align="center">

# Cue Hub (Snooker Club) - Membership & Online Payment Guide

**Official User & Technical Reference · CHRISPO Arena Platform**  
*Department of Physical Education & Sports · CHRIST (Deemed to be University), Central Campus, Bengaluru*

[![Platform](https://img.shields.io/badge/Platform-CHRISPO%20Arena-0B1C33?style=for-the-badge)](../../README.md)
[![Facility](https://img.shields.io/badge/Club-Cue%20Hub%20Snooker-f59e0b?style=for-the-badge)](#overview)
[![Payments](https://img.shields.io/badge/Gateway-Razorpay%20Checkout-3395FF?style=for-the-badge)](#step-7-complete-payment-via-razorpay-and-receive-your-receipt)
[![Fee](https://img.shields.io/badge/Monthly%20Fee-%E2%82%B9250%20%2F%20month-10b981?style=for-the-badge)](#plan-summary-and-benefits)

[← Documentation Home](../../README.md) · [Overview](#overview) · [Prerequisites](#before-you-begin) · [Step-by-Step Walkthrough](#step-by-step-walkthrough) · [End-to-End Workflow](#end-to-end-user-and-payment-workflow) · [System Architecture](#system-and-payment-architecture) · [Renewals & Receipts](#after-payment-receipts-history-and-renewals) · [Troubleshooting](#troubleshooting-and-faq)

> **Offline / Printable User Guide (Steps 1-7):** Download as **[Word (.docx)](../../exports/word/cue-hub-membership-payment-guide.docx)** or **[PDF (.pdf)](../../exports/pdf/cue-hub-membership-payment-guide.pdf)**

</div>

---

## Overview

**Cue Hub** is the official snooker club inside **CHRISPO Arena** (located on Levels 8 & 9 of the R&D Block, CHRIST (Deemed to be University), Central Campus, Bengaluru). Unlike regular court bookings (Badminton, Squash, and Table Tennis, which are 100% free for university members), Cue Hub operates on a dedicated **monthly paid membership** managed end-to-end through the CHRISPO Arena web platform.

This guide is written so that **anyone (even a first-time user with no technical background)** can successfully register and pay for a Cue Hub membership in under 3 minutes, while also providing **production-grade workflow charts and technical architecture** for developers, university administrators, and auditors.

### Plan Summary and Benefits

| Attribute | Details |
| :--- | :--- |
| **Club Name** | Cue Hub (Snooker Club Membership) |
| **Eligibility** | Active students, teaching faculty, non-teaching staff, and research scholars of CHRIST (Deemed to be University) |
| **Plan & Fee** | **₹250 / month** *(Monthly plan, inclusive of 1 calendar month validity from activation)* |
| **Facility Highlights** | Professional **Riley snooker table**, club cues & chalk provided, climate-controlled games lounge with dedicated table lighting, and entry to Cue Hub club events & tournaments |
| **Authentication** | Passwordless **6-digit One-Time Passcode (OTP)** sent to your official `@christuniversity.in` email |
| **Payment Gateway** | **Razorpay** (UPI, Debit/Credit Cards, Netbanking, Wallets, EMI, Pay Later) |
| **Proof of Purchase** | Instant on-screen confirmation, QR-verifiable digital receipt (`/membership/receipt/CH-…`), and automated receipt email |

---

## Before You Begin

Make sure you have the following ready before starting:

1. **Official University Email Address:** You must use an email ending in `@christuniversity.in` (or an approved departmental subdomain such as `@*.christuniversity.in`). Personal Gmail/Outlook/Yahoo addresses are not accepted.
2. **Access to Your University Inbox:** A 6-digit verification code (valid for **10 minutes**) will be emailed to you.
3. **University Registration Details:** Your full name, Register Number / Employee ID, Department, Year of Study (or Staff / Research Scholar status), and active 10-digit mobile number. *(If you are already in the university roster, most of these fields are pre-filled automatically.)*
4. **Payment Method:** Any UPI app, Debit/Credit Card, Netbanking account, or supported digital wallet for the **₹250** membership fee.

> [!IMPORTANT]
> **Non-Refundable & Non-Transferable Policy:** Cue Hub membership fees are strictly non-refundable and non-transferable once paid. Memberships are personal to the registered university ID holder.

---

## Step-by-Step Walkthrough

Follow these **8 visual steps** from the CHRISPO Arena home page all the way to payment and receipt delivery.

### Quick Navigation Map

| Step | Screen | Route / Location | Key Action |
| :---: | :--- | :--- | :--- |
| **1** | Home Page | `/` | Click **Membership** in the top navigation bar |
| **2** | Membership Directory | `/membership` | Select the **Cue Hub** card |
| **3** | Cue Hub Sign-In | `/membership/cue-hub` | Enter your `@christuniversity.in` email and click **Send code** |
| **4** | OTP Verification | `/membership/cue-hub` | Enter the 6-digit code from your email and click **Verify and continue** |
| **5.1** | Registration Details (Part 1) | `/membership/cue-hub` | Review/fill personal & academic information |
| **5.2** | Registration Details (Part 2) | `/membership/cue-hub` | Choose snooker level, tournament preference, accept Declaration & Policies, click **Continue to payment** |
| **6** | Payment Confirmation | `/membership/cue-hub` | Review the **₹250** summary and click **Pay ₹250** |
| **7** | Razorpay Checkout & Receipt | Razorpay Modal → `/membership/receipt/…` | Complete payment in Razorpay; receive instant receipt on screen & via email |

---

### Step 1: Open the Membership Portal from the Home Page

1. Open the official **CHRISPO Arena** website in your browser.
2. Look at the top navigation bar across the header (`Home`, `Facilities`, `Live`, `Tournaments`, `Booking`, `About`, **`Membership`**).
3. Click the blue **`Membership`** button on the right side of the navigation bar.

![Step 1: CHRISPO Arena Home Page with the Membership button highlighted in the top navigation bar](../../assets/images/cue-hub/step-01-home-navigation.png)

> [!TIP]
> You can access the **`Membership`** button from any page on the website using the floating navigation bar at the top.

---

### Step 2: Choose "Cue Hub" on the Membership Page

Clicking **Membership** takes you to `/membership`, where CHRISPO Arena presents its two exclusive university memberships side by side:

- **Cue Hub** (*Snooker Club Membership*): **₹250 / month**
- **Gym** (*Fitness Centre Membership*): *Starts from ₹1,000 / month*

Click anywhere on the **Cue Hub** card (or its **`→`** arrow button) on the left to open the Cue Hub registration and payment flow.

![Step 2: Membership selection page showing Cue Hub Snooker Club Membership and Gym Membership](../../assets/images/cue-hub/step-02-membership-directory.png)

---

### Step 3: Sign In with Your University Email Address

You are now on `/membership/cue-hub`. Notice the clean two-column layout:

- **Left Panel (Cue Hub Overview):** Displays the monthly fee (**₹250 / month**) and everything included in your membership (Riley snooker table access, club cues & chalk, climate-controlled lounge, and tournament entry).
- **Right Panel (3-Step Progress Wizard):** Guides you through **1. Verify email → 2. Your details → 3. Payment**.

To begin **Step 1 (Verify email)**:

1. Enter your official university email address (for example, `yourname@christuniversity.in`) into the **University email** field.
2. Click the gold **`→ Send code`** button.

![Step 3: Cue Hub sign-in page prompting for an official university email address](../../assets/images/cue-hub/step-03-email-signin.png)

> [!NOTE]
> **No Password Required:** CHRISPO Arena uses passwordless email verification. Your email is checked against the university's `@christuniversity.in` domain rules and existing university records before a code is dispatched.

---

### Step 4: Enter the 6-Digit One-Time Passcode (OTP)

Within a few seconds, an official security email titled **`XXXXXX is your Chrispo Arena verification code`** arrives in your university inbox.

1. Open the email and copy the **6-digit numeric verification code**.
2. Return to the Cue Hub page (which shows a masked confirmation such as `We sent a 6-digit code to ch•••••••••@christuniversity.in. It expires in 10 minutes.`).
3. Type the 6-digit code into the **Verification code** box (`000000`).
4. Click **`Verify and continue`**.

![Step 4: OTP verification screen with 6-digit code input, 60-second resend timer, and email change link](../../assets/images/cue-hub/step-04-otp-verification.png)

#### Helpful Controls on This Screen

- **10-Minute Expiry:** Each OTP remains valid for **10 minutes** and can only be used once.
- **Resend Timer:** If you do not see the email (check your Spam/Junk folder too), wait for the **60-second** countdown (`Resend code in 54s`) to finish and click **`Resend code`**.
- **Wrong Email?** Click **`Use a different email`** to go back and re-enter your address.
- **Security Protection:** A code allows up to **5 incorrect attempts** before requiring a fresh code.

---

### Step 5.1: Fill & Verify Your Registration Details (Part 1)

Once your OTP is verified, the progress bar advances to **Step 2 (`Your details`)** and shows a green confirmation pill (`Signed in as <your-email>`).

Review and complete your personal and academic details:

| Field | What to Enter / Check | Editable? |
| :--- | :--- | :--- |
| **Name** | Your full name as per university records (2-80 characters) | Yes |
| **Register number** | Your university Register Number / Staff ID (4-15 letters/digits) | Locked if already on university records |
| **Department** | Select your department from the dropdown list | Yes |
| **Year** | Choose `1st year` to `5th year`, or `Staff / Research scholar` | Yes |
| **Mobile number** | Your active 10-digit mobile number | Locked if already on university records |
| **University email** | Your OTP-verified `@christuniversity.in` email | Read-only (verified) |

![Step 5.1: Registration details form showing Name, Register number, Department, Year, Mobile number, and verified University email](../../assets/images/cue-hub/step-05-1-registration-details.png)

> [!NOTE]
> If your **Register number** or **Mobile number** is pre-filled from university records and locked, contact the CHRISPO Arena office (`sports.arena@christuniversity.in`) if a correction is needed.

---

### Step 5.2: Complete Club Preferences & Accept Policies (Part 2)

Scroll down on the same **Your details** card to finish the Cue Hub-specific section:

1. **Snooker Knowledge Rating:** Select the option that best matches your current experience:
   - **Basic knowledge:** "I know the rules or I'm just starting out"
   - **Intermediate:** "I play regularly and can build small breaks"
   - **Advanced:** "I play competitively"
2. **Tournament Interest:** Answer *"Are you interested in participating in future tournaments and competitions?"* by selecting **`Yes`** or **`No`**.
3. **Read the Declaration:** Carefully review all five declaration statements regarding accurate identity, equipment care, damage liability, non-refundable fees, and adherence to Arena rules.
4. **Accept the Policies:** Tick the checkbox confirming that you have read and agree to the declaration along with the linked legal documents:
   - **Terms of Service** (`/terms`)
   - **Privacy Policy** (`/privacy`)
   - **Cancellation & Refund Policy** (`/refund`)
5. Click the gold **`→ Continue to payment`** button.

![Step 5.2: Cue Hub preferences, Declaration rules, policy agreement checkbox, and Continue to payment button](../../assets/images/cue-hub/step-05-2-preferences-declaration.png)

> [!IMPORTANT]
> The **`→ Continue to payment`** button remains disabled until all required fields are completed and the Declaration & Policies checkbox is ticked. On the server, your agreement timestamp is recorded before any payment order can be created.

---

### Step 6: Review the Amount & Press the Payment Confirmation Button

The wizard now moves to **Step 3 (`Payment`)**. Your profile has been securely saved to the database.

1. Confirm the **Amount to pay** box displays **`Cue Hub Monthly membership, 1 month`** for **`₹250`**.
2. Need to fix a typo in your Name, Department, Year, or Snooker level? Scroll slightly to the **`Your details`** card below and click **`Edit`** before paying.
3. Read the final policy reminder and click the gold **`Pay ₹250`** button to launch the secure payment gateway.

![Step 6: Payment confirmation screen with ₹250 amount summary, policy reminder, Pay ₹250 button, and editable details summary](../../assets/images/cue-hub/step-06-payment-confirmation.png)

---

### Step 7: Complete Payment via Razorpay and Receive Your Receipt

Pressing **`Pay ₹250`** opens the **Razorpay Checkout** overlay directly on top of the page.

1. **Choose a Payment Method** from the left menu (Cards, UPI, Netbanking, Wallet, EMI, or Pay Later).
   - *For Cards:* Enter your **Card Number**, **MM / YY**, and **CVV**, optionally choose whether to save the card per RBI guidelines, and click **`Continue`**.
   - *For UPI / Netbanking / Wallet:* Follow your bank or UPI app prompt to authorize **₹250** (plus any applicable gateway convenience fee shown in the Price Summary).
2. **Complete Authorization:** Approve the OTP or UPI PIN on your phone/bank screen.
3. **Automatic Activation & Receipt Delivery:** Once payment succeeds, the Razorpay modal closes and CHRISPO Arena verifies the transaction, activates your Cue Hub membership immediately, and delivers your receipt in **two places**:
   - **On-Screen Confirmation & Web Receipt:** A green banner appears (`Payment received. Your membership is active.`) with a **`View Receipt`** button and an entry under **Payment history**. Clicking it opens your official printable/PDF-ready university receipt (`/membership/receipt/CH-XXXXXXXXXX`) featuring a **verification QR code**.
   - **Official Email Receipt:** A formatted receipt email is automatically dispatched to your verified `@christuniversity.in` inbox containing your Receipt Number (`CH-…`), Razorpay Payment ID, Membership Validity Dates, Amount Paid, and a direct **`View / Download Official Receipt (PDF)`** button.

![Step 7: Razorpay Checkout gateway interface showing CHRISPO Arena ₹250 price summary and payment options](../../assets/images/cue-hub/step-07-razorpay-checkout.png)

> [!TIP]
> **What if my browser closes or internet drops right after paying?**  
> Do **not** pay twice. CHRISPO Arena uses both a signed Razorpay **webhook** and automatic **reconciliation** when you reopen `/membership/cue-hub`. Your membership will still activate automatically and your receipt email will still be sent.

---

## End-to-End User and Payment Workflow

The flowchart below summarizes the complete decision path from opening the website to receiving your active Cue Hub pass and receipt.

```mermaid
flowchart TD
    A["1. Visit CHRISPO Arena Home Page (/)"] --> B["Click 'Membership' in Top Navbar"]
    B --> C["2. Membership Directory (/membership)"]
    C --> D["Select 'Cue Hub' Card (₹250 / month)"]
    D --> E["3. Cue Hub Portal (/membership/cue-hub) - Step 1"]
    E --> F["Enter @christuniversity.in Email & Click 'Send code'"]
    F --> G{"Valid University Email & Roster Record?"}
    G -- "No" --> H["Show Validation Error (Correct Email / Contact Office)"]
    H --> F
    G -- "Yes" --> I["4. Receive 6-Digit OTP (10-min TTL) & Enter Code"]
    I --> J{"OTP Valid?"}
    J -- "No (up to 5 tries)" --> K["Retry Code or Resend after 60s"]
    K --> I
    J -- "Yes" --> L["Issue 12-Hour Signed Member Cookie Session"]
    L --> M["5.1 & 5.2 Step 2: Review/Fill Details, Preferences & Declaration"]
    M --> N{"All Fields & Policy Checkbox Accepted?"}
    N -- "No" --> M
    N -- "Yes" --> O["Save Profile to PostgreSQL & Advance to Step 3"]
    O --> P["6. Step 3: Review ₹250 Summary & Click 'Pay ₹250'"]
    P --> Q["Server Creates / Reuses Razorpay Order (Server-Side Price)"]
    Q --> R["7. Razorpay Checkout Modal Opens (UPI / Card / Netbanking / Wallet)"]
    R --> S{"Payment Succeeded?"}
    S -- "Cancelled / Failed" --> T["Show Safe Retry Message (No Charge Recorded)"]
    T --> P
    S -- "Captured" --> U["Verify HMAC Signature + Fetch Razorpay Payment API"]
    U --> V["Activate Term in DB (starts_on to ends_on) & Write Audit Log"]
    V --> W["Show Active Banner + View Receipt (/membership/receipt/CH-...)"]
    V --> X["Send Official HTML + PDF-Link Receipt to University Email"]
```

---

## System and Payment Architecture

Behind the scenes, the Cue Hub payment system is engineered with **bank-grade idempotency, zero client-side price trust, and multi-channel verification** so no member is ever double-charged or left unactivated after paying.

### Technical Sequence Diagram

```mermaid
sequenceDiagram
    autonumber
    actor Member as University Member (Browser)
    participant UI as MembershipFlow (/membership/cue-hub)
    participant Auth as Server Actions (membership.ts)
    participant DB as PostgreSQL (Drizzle ORM)
    participant Mail as University SMTP Mailer
    participant RZP as Razorpay REST & Checkout
    participant WH as Webhook (/api/razorpay/webhook)

    Note over Member,Mail: Phase 1 - Passwordless University Verification
    Member->>UI: Enter university email & click Send code
    UI->>Auth: requestMemberCode({ email })
    Auth->>DB: Check IP & email rate limits + verify users row
    Auth->>DB: Store HMAC-SHA256 hashed 6-digit OTP (purpose: membership)
    Auth->>Mail: Send 6-digit OTP email (10-min expiry)
    Member->>UI: Submit 6-digit OTP
    UI->>Auth: verifyMemberCode({ email, code })
    Auth->>DB: Redeem OTP atomically (consumed_at)
    Auth-->>Member: Set httpOnly signed cookie (chrispo_member, 12h)

    Note over Member,DB: Phase 2 - Profile, Preferences & Legal Consent
    Member->>UI: Fill details, level, tournament interest & tick Policies
    UI->>Auth: saveMemberDetails(...)
    Auth->>DB: Transaction: update users + upsert cue_hub_profiles (declaration_accepted_at)

    Note over Member,WH: Phase 3 - Server-Priced Order & Triple-Verified Settlement
    Member->>UI: Click "Pay ₹250"
    UI->>Auth: startMembershipPayment({ club: "cue-hub", planCode: "monthly" })
    Auth->>DB: Verify profile exists & check renewal window + open orders
    Auth->>RZP: POST /v1/orders (amount from membership_plans table)
    Auth->>DB: Insert membership_orders (status: created, receipt: CH-...)
    Auth-->>UI: Return orderId, keyId & prefill
    UI->>RZP: Open Razorpay Checkout Modal
    Member->>RZP: Authorize ₹250 via Card / UPI / Netbanking
    RZP-->>UI: Callback (razorpay_order_id, razorpay_payment_id, razorpay_signature)
    UI->>Auth: confirmMembershipPayment(response)
    Auth->>Auth: Verify HMAC-SHA256 Checkout Signature
    Auth->>RZP: GET /v1/payments/:id (capture if authorized)
    Auth->>DB: activateOrder() (advisory lock, mark paid, compute starts_on..ends_on)
    Auth->>DB: Insert audit_logs entry (membership.paid)
    Auth->>Mail: Send Official Receipt Email (afterResponse)
    Auth-->>UI: Return success → Render Active status + View Receipt button

    par Asynchronous Webhook Backup
        RZP->>WH: POST payment.captured / order.paid (X-Razorpay-Signature)
        WH->>WH: Verify HMAC-SHA256 Webhook Signature
        WH->>DB: activateOrder() (idempotent no-op if already activated)
    end
```

### Data Model & Integrity Controls

```mermaid
erDiagram
    departments ||--o{ users : "belongs to"
    users ||--o| cue_hub_profiles : "stores Cue Hub profile"
    users ||--o{ membership_orders : "owns orders"
    membership_plans ||--o{ membership_orders : "defines authoritative price"
    users ||--o{ booking_email_codes : "verifies OTP"

    users {
        uuid id PK
        text member_ref UK "MBR-000001+"
        text email UK "@christuniversity.in"
        text university_id UK "Register number"
        uuid department_id FK
        smallint year_of_study "0=Staff, 1..5=Student"
        text contact_number
    }

    cue_hub_profiles {
        uuid user_id PK,FK
        text skill_level "basic | intermediate | advanced"
        boolean tournament_interest
        timestamptz declaration_accepted_at
    }

    membership_plans {
        uuid id PK
        text membership "cue-hub | gym"
        text code "monthly"
        text name "Monthly"
        integer price_paise "25000 (₹250)"
        smallint duration_months "1"
        boolean is_active
    }

    membership_orders {
        uuid id PK
        text receipt UK "CH-XXXXXXXXXX"
        uuid user_id FK
        uuid plan_id FK
        integer amount_paise
        text status "created | paid | expired | cancelled"
        text method "razorpay | cash | complimentary"
        text razorpay_order_id UK
        text razorpay_payment_id UK
        date starts_on
        date ends_on
        timestamptz paid_at
    }
```

### Security & Production Safeguards

| Safeguard | How It Works in Production |
| :--- | :--- |
| **Server-Authoritative Pricing** | The browser only sends `club` (`cue-hub`) and `planCode` (`monthly`). The exact fee (`25000` paise / ₹250) is always fetched server-side from `membership_plans`. |
| **Rate Limiting & Brute-Force Protection** | Max **1 OTP per 60 seconds** and **5 OTPs per hour** per email; max **40 OTP requests per hour** per IP; max **5 wrong guesses** per OTP (tracked atomically in PostgreSQL). |
| **Scoped Single-Use OTPs** | OTPs are HMAC-hashed with `purpose = "membership"` so a court-booking OTP can never authenticate a membership session, and vice versa. |
| **Idempotent Order Activation** | `activateOrder()` uses row locking (`FOR UPDATE`) + `pg_advisory_xact_lock` per member. Even if the browser callback, Razorpay webhook, and page-load reconciler fire simultaneously, the term is granted **exactly once**. |
| **Duplicate-Click Prevention** | A partial unique index (`uniq_open_membership_order`) ensures only one unpaid order exists per member per plan at any time; clicking **Pay ₹250** twice reuses the open order cleanly. |
| **Receipt Access Control** | Digital receipts at `/membership/receipt/CH-…` verify authorization so only the paying member or authorized university staff (Admin, Director, Accounts, Staff) can view them. |

---

## After Payment: Receipts, History, and Renewals

### 1. Your Official Digital Receipt & Verification QR Code

- After payment, click **`View Receipt`** (in the green confirmation banner or inside **Payment history** on `/membership/cue-hub`), or click **`View / Download Official Receipt (PDF)`** in your email.
- Your receipt displays:
  - CHRIST (Deemed to be University) official crest & letterhead
  - Unique Receipt Number (e.g., `CH-9F3A12B4C8`) and status badge (`RECEIPT · PAID`)
  - Member particulars (Name, Register Number, Department, Year, Email, Mobile)
  - Razorpay Payment ID, Razorpay Order ID, and internal System Order ID
  - Exact validity dates (`Valid from <start date> to <end date>` in IST)
  - Amount in figures & words (`Rupees Two Hundred and Fifty Only`)
  - **QR Verification Seal** that links directly to the verified digital record
  - Print / Save as PDF button for personal or departmental reimbursement records

### 2. Renewals (Zero Lost Days)

- You can renew your Cue Hub membership starting **7 days before** your current term expires.
- Renewing early **stacks your new 1-month term onto the day after your current expiry date**, so you never lose any paid days.
- While more than 7 days remain on an active membership, the payment button stays locked and displays the exact date when renewal opens.

### 3. Accessing the Cue Hub Lounge

- Present your **physical CHRIST University ID card** (or your active membership status / digital receipt) at the CHRISPO Arena desk when entering the Games Lounge on Levels 8 & 9, R&D Block.

---

## Troubleshooting and FAQ

<details>
<summary><strong>1. I entered my email and got "This email isn't in the university records."</strong></summary>

- Confirm you are using your official `@christuniversity.in` address (not a personal Gmail address) and check for typos.
- If you are newly admitted or newly joined staff and your email is not yet synced to the Arena roster, contact the CHRISPO Arena office (`sports.arena@christuniversity.in`) with your university ID card so your record can be added.

</details>

<details>
<summary><strong>2. I did not receive the 6-digit OTP email.</strong></summary>

- Check your **Spam / Junk / Promotions** folder for an email from CHRISPO Arena with the subject `"XXXXXX is your Chrispo Arena verification code"`.
- Wait for the **60-second** cooldown timer and click **`Resend code`**.
- Remember that you can request up to **5 codes per hour**.

</details>

<details>
<summary><strong>3. My Register Number or Mobile Number in Step 2 is locked and incorrect.</strong></summary>

- Register numbers and mobile numbers already synced from university records are locked in the self-service form to protect identity integrity and SMS/booking delivery.
- Email `sports.arena@christuniversity.in` or visit the CHRISPO Arena office desk to have your master record updated before completing payment.

</details>

<details>
<summary><strong>4. Money was debited from my bank/UPI, but the browser closed or timed out before showing "Active".</strong></summary>

- **Do not make a second payment.**
- Wait 1-2 minutes and refresh `/membership/cue-hub` (signing back in with OTP if needed).
- The platform automatically reconciles open Razorpay orders on page load and also listens to Razorpay's signed `payment.captured` webhook. Once settled, your status flips to **Active** and your receipt email is sent automatically.

</details>

<details>
<summary><strong>5. Can I pay in cash at the Arena office instead of online?</strong></summary>

- Online payment via Razorpay is the standard self-service route. However, authorized Arena administrators can record **Cash** or **Complimentary** membership terms directly from the Admin Console, which issues the same official receipt and validity tracking.

</details>

<details>
<summary><strong>6. Can I get a refund if I stop playing mid-month?</strong></summary>

- As stated in the **Declaration** and **Cancellation & Refund Policy** (`/refund`), Cue Hub membership fees are **strictly non-refundable and non-transferable** once captured. Only in the rare event of extended unscheduled facility closure by university directive may validity be extended at the discretion of the Director of Physical Education.

</details>

---

<div align="center">

**CHRISPO Arena** · Department of Physical Education & Sports  
CHRIST (Deemed to be University), Hosur Road, Bhavani Nagar, S.G. Palya, Bengaluru, Karnataka 560029, India  
Support Desk: `sports.arena@christuniversity.in`

</div>
