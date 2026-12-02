<div align="center">

# CHRISPO Arena - Official Platform Documentation

**Complete User, Operational & Architectural Documentation for CHRISPO Arena**  
*Indoor Sports Complex · CHRIST (Deemed to be University), Central Campus, Bengaluru*

[![Status](https://img.shields.io/badge/Docs-Living%20Documentation-10b981?style=for-the-badge)](#documentation-modules)
[![Stack](https://img.shields.io/badge/Built%20With-Next.js%2016%20%C2%B7%20PostgreSQL%20%C2%B7%20Razorpay-0B1C33?style=for-the-badge)](#platform-architecture-overview)

</div>

---

## Welcome

Welcome to the official documentation suite for the **CHRISPO Arena Management System**, the unified digital platform powering indoor sports discovery, complimentary court reservations, paid club memberships, tournament management, live match scoring & broadcast overlays, and executive analytics at **CHRIST (Deemed to be University), Central Campus, Bengaluru** (Levels 8 & 9, R&D Block).

This repository (`chrispo-arena-documentation`) contains beginner-friendly, visually guided operational and architectural documentation designed to international production standards for students, faculty, Arena staff, and engineering reviewers.

---

## Documentation Modules

| # | Module | Audience | Status | Document | Downloads (Steps 1-7) |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **01** | **Cue Hub (Snooker Club) - Membership & Online Payment Guide** | Students, Faculty, Staff, Reviewers | ✅ Published | **[Cue Hub Guide (Markdown)](./docs/memberships/cue-hub-membership-payment-guide.md)** | [Word (.docx)](./exports/word/cue-hub-membership-payment-guide.docx) · [PDF (.pdf)](./exports/pdf/cue-hub-membership-payment-guide.pdf) |
| **02** | Gym Membership & Plan Selection Guide | Students, Staff | 🗓️ Planned | *Coming soon (`docs/memberships/`)* | - |
| **03** | Complimentary Court Booking Guide (Badminton, Squash, Table Tennis) | Students, Staff | 🗓️ Planned | *Coming soon (`docs/bookings/`)* | - |
| **04** | Tournament Registration, Draws & Live Scoring | Players, Operators, Spectators | 🗓️ Planned | *Coming soon (`docs/tournaments/`)* | - |
| **05** | Admin, Staff, Accounts & Director Portals | Arena Governance | 🗓️ Planned | *Coming soon (`docs/operations/`)* | - |

---

## Repository Structure

All documentation modules, visual assets, and printable/offline exports follow a clean, modular layout so guides scale cleanly across future releases:

```text
chrispo-arena-documentation/
├── .gitignore
├── README.md                                          # Documentation index & platform architecture
├── assets/
│   └── images/
│       └── cue-hub/                                   # Screenshots for Module 01 (Cue Hub)
│           ├── step-01-home-navigation.png
│           ├── step-02-membership-directory.png
│           ├── step-03-email-signin.png
│           ├── step-04-otp-verification.png
│           ├── step-05-1-registration-details.png
│           ├── step-05-2-preferences-declaration.png
│           ├── step-06-payment-confirmation.png
│           └── step-07-razorpay-checkout.png
├── docs/
│   └── memberships/
│       └── cue-hub-membership-payment-guide.md        # Module 01: Full guide (user + technical)
└── exports/
    ├── pdf/
    │   └── cue-hub-membership-payment-guide.pdf       # Printable user walkthrough (through Step 7)
    └── word/
        └── cue-hub-membership-payment-guide.docx      # Editable Word walkthrough (through Step 7)
```

---

## Platform Architecture Overview

CHRISPO Arena serves five distinct user groups from a single production Next.js application backed by PostgreSQL, university SMTP, Kaleyra DLT SMS, Razorpay Checkout, and venue scoring/camera hardware:

```mermaid
flowchart LR
    subgraph Users["Campus & Broadcast Users"]
        M["Students, Faculty & Staff"]
        AD["Admins & Arena Staff"]
        AC["Accounts & Directors"]
        SP["Spectators & Broadcast (OBS)"]
    end

    subgraph Core["CHRISPO Arena Platform (Next.js 16 + PostgreSQL)"]
        WEB["Public Portal (/ · /membership · /booking · /tournaments)"]
        ACT["Typed Server Actions & /api/* Route Handlers"]
        DB[("PostgreSQL (Drizzle ORM + Advisory Locks + Audit Logs)")]
    end

    subgraph Integrations["External & Venue Services"]
        SMTP["University SMTP (OTP & Official Receipts)"]
        SMS["Kaleyra DLT SMS"]
        RZP["Razorpay Gateway & Signed Webhooks"]
        VENUE["Ultra Score Relays, MMS & RTSP Cameras"]
    end

    M & AD & AC & SP --> WEB --> ACT --> DB
    ACT --> SMTP & SMS & RZP
    RZP -->|"Signed Webhook (/api/razorpay/webhook)"| ACT
    VENUE --> ACT
```

---

## Start Here

👉 **Read Module 01:** **[Cue Hub (Snooker Club) - Membership & Online Payment Guide](./docs/memberships/cue-hub-membership-payment-guide.md)**: Complete 8-screenshot visual walkthrough, workflow diagrams, Razorpay integration architecture, receipt verification, and FAQ.
