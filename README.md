# Saferics

> **Enterprise-grade, multi-tenant workplace communication and collaboration platform — real-time 1-on-1 and group messaging, rich media sharing, permission controls, and automated usage-based SaaS billing.**

---

## Table of Contents

1. [Overview](#overview)
2. [Problem Statement & Solution](#problem-statement--solution)
3. [Architecture & System Design](#architecture--system-design)
4. [Production Architecture](#production-architecture)
5. [Tech Stack](#tech-stack)
6. [Feature Matrix: Implemented vs. Planned](#feature-matrix-implemented-vs-planned)
7. [Core Features & Modules](#core-features--modules)
   - [Tenant & Workspace Management](#tenant--workspace-management)
   - [Authentication, Security & OTP](#authentication-security--otp)
   - [1-on-1 Direct Messaging](#1-on-1-direct-messaging)
   - [Group Chat & Collaboration](#group-chat--collaboration)
   - [Real-Time Socket Engine & Presence](#real-time-socket-engine--presence)
   - [Media & Attachment Pipeline](#media--attachment-pipeline)
   - [SaaS Billing, Wallet & Usage System](#saas-billing-wallet--usage-system)
   - [Notice Period, Account Lifecycle & Soft-Delete](#notice-period-account-lifecycle--soft-delete)
8. [Directory Structure](#directory-structure)
9. [Database Schema & Migrations](#database-schema--migrations)
10. [API Architecture & Endpoints](#api-architecture--endpoints)
11. [Roles, Permissions & Access Control](#roles-permissions--access-control)
12. [User Flows](#important-user-flows)
13. [Environment Configuration](#environment-configuration)
14. [Installation & Local Setup](#installation--local-setup)
15. [Security Architecture](#security-architecture)
16. [Testing, Known Limitations & Roadmap](#testing-known-limitations--roadmap)
17. [Contributing & License](#contributing--license)

---

## Overview

**Saferics** is a multi-tenant workplace communication platform architected to provide isolated, sovereign workspace environments for companies and their distributed teams.

In Saferics, every organization operates under its dedicated subdomain (e.g. `acme.saferics.local`), ensuring that chat records, user identities, notifications, group collaboration spaces, and billing transactions remain scoped to the tenant.

Beyond conventional team chat capabilities, Saferics integrates an automated SaaS billing lifecycle — featuring prepaid workspace wallets, auto-pay renewals, extra seat billing with automatic grace-period enforcement, and deterministic daily-active usage tracking.

---

## Problem Statement & Solution

### The Challenges
* **Tenant Data Leaks & Shared State:** Generic communication tools often intermix organizational namespaces or require complex third-party federations that risk compliance.
* **Rigid Per-Seat Pricing:** Traditional workplace SaaS forces companies into upfront commitments for dormant accounts, penalizing fluctuating or contractor-heavy teams.
* **Attachment Security Risks:** Allowing arbitrary direct uploads creates bandwidth and storage bottlenecks while risking unsafe document delivery.

### The Saferics Solution
* **Isolated Multi-Tenant Routing:** Strict subdomain-based routing where database lookups and Socket.IO rooms are keyed to the tenant organization.
* **Hybrid Billing & Flexible Seats:** Base plan tiers with included seats (10 free active seats by default), supplemented by usage tracking and prepaid wallet deductions with automated grace period handling.
* **Direct-to-Cloud Signed Media:** End-to-end media upload pipeline using Cloudinary signed parameters, ensuring files never strain backend application memory.

---

## Architecture & System Design

```mermaid
flowchart TD
    subgraph Clients["Clients & Frontend (Next.js 15 App Router)"]
        Landing["Landing / Registration Portal<br/>(saferics.local:3000)"]
        TenantPortal["Tenant Workspace<br/>(acme.saferics.local:3000)"]
        AdminDashboard["Admin Management Panel"]
        ChatInterface["Real-Time Chat & Groups UI"]
    end

    subgraph BackendGateway["Express 5 Backend Server (:5000)"]
        CorsHelmet["CORS Subdomain Matcher & Helmet & HPP"]
        RateLimiters["Tiered Rate Limiters<br/>(Global, Auth, OTP, Chat, Admin)"]
        AuthMiddleware["JWT Verification & Tenant Extraction"]
        SocketEngine["Socket.IO Real-Time Gateway"]
        CronEngine["Billing Scheduler & Grace Period Sweeper"]
    end

    subgraph ExternalServices["External Services"]
        PG[(PostgreSQL 14+ Database)]
        Cloudinary[(Cloudinary Media Storage)]
        Razorpay[(Razorpay Payment Gateway)]
        Resend[(Resend Transactional Email API)]
    end

    Landing -->|Create Workspace & Onboarding| RateLimiters
    TenantPortal -->|Subdomain Scoped Requests| RateLimiters
    AdminDashboard -->|Workspace Config, Seats, Wallet| RateLimiters
    ChatInterface -->|REST APIs| RateLimiters
    ChatInterface <-->|WebSocket Events & Presence| SocketEngine

    RateLimiters --> AuthMiddleware
    AuthMiddleware --> PG
    SocketEngine <--> PG

    BackendGateway -->|Direct Signature Generation| Cloudinary
    ChatInterface -->|Direct Upload via Signed URL| Cloudinary
    BackendGateway -->|Orders & Webhook Verification| Razorpay
    BackendGateway -->|OTPs & Billing Alert Notices| Resend
    CronEngine -->|Hourly Sweep & 1st-of-Month Settlement| PG
```

---

## Production Architecture

The planned production infrastructure for Saferics is engineered for sovereign multi-tenancy, high scalability, and clear operational separation between application services, media storage, and real-time media streams.

```mermaid
flowchart TD
    User([User / Web Browser])

    subgraph CDN_Edge["Frontend Edge"]
        Vercel["Vercel Edge Platform<br/>(Saferics Frontend)"]
    end

    subgraph DO_AppPlatform["Backend & Real-Time Gateway"]
        DO_App["DigitalOcean App Platform<br/>(Express 5 REST API & Socket.IO Engine)"]
    end

    subgraph DO_Storage["Media & Object Storage"]
        DO_Spaces[("DigitalOcean Spaces<br/>(Production Media & Object Storage)")]
    end

    subgraph DO_Compute["Calling Infrastructure"]
        DO_VPS["DigitalOcean VPS<br/>(Dedicated Calling Infrastructure)"]
    end

    User -->|HTTPS Traffic| Vercel
    Vercel -->|API & WebSocket Requests| DO_App
    Vercel -.->|Direct Media Upload / Download| DO_Spaces
    DO_App -.->|Signed Access / Management| DO_Spaces
    User <-->|Media Streaming & Signaling| DO_VPS
```

### Production Infrastructure Breakdown

#### Frontend Hosting: Vercel
The Saferics frontend (Next.js App Router) will be deployed on **Vercel**, taking advantage of automatic global edge routing, incremental static optimization, and resilient zero-downtime deployments.

#### Backend / Chat Server: DigitalOcean App Platform
The core API gateway and real-time Socket.IO chat server will run on **DigitalOcean App Platform**. This fully-managed container platform provides automated zero-downtime deploys, health monitoring, horizontal auto-scaling, and secure environment isolation.

#### Calling Infrastructure: DigitalOcean VPS
Calling-related infrastructure and media streaming services will run on a dedicated **DigitalOcean VPS**. Because real-time audio and video protocols (such as WebRTC media routing, TURN/STUN relays, and SFU/MCU pipelines) require persistent UDP/TCP network sockets and specialized kernel tuning, this workload is segregated from the stateless application backend.

#### Media / Object Storage: DigitalOcean Spaces
**DigitalOcean Spaces** will be used as the production object and media storage layer. Production storage is planned around DigitalOcean Spaces for:
* Uploaded chat files and attachments
* Chat media (images, audio, and videos)
* Profile photos and workspace logos
* Shared documents and PDFs

> **Current Implementation Note:** Cloudinary is currently present in the application implementation for development and initial prototyping, while the planned production storage architecture uses DigitalOcean Spaces. Migration to DigitalOcean Spaces is planned for production deployment.

### Production Technology Table

| Area | Production Technology | Purpose |
| :--- | :--- | :--- |
| **Frontend Hosting** | Vercel | Hosts the Saferics Next.js web application with global edge delivery |
| **Backend / Chat Server** | DigitalOcean App Platform | Runs the Express 5 REST API, Socket.IO gateway, and background billing jobs |
| **Calling** | DigitalOcean VPS | Runs dedicated calling-related real-time infrastructure and relays |
| **Media / Object Storage** | DigitalOcean Spaces | Stores production media, images, video assets, documents, and chat attachments |

---

## Tech Stack

### Frontend Application (`users-frontend/`)
* **Framework:** Next.js 15.5+ (React 19, App Router)
* **Styling:** Modular Vanilla CSS with comprehensive Design Tokens & Themes (`[data-theme='light']`, `[data-theme='dark']`)
* **Real-time Client:** `socket.io-client` (v4.8.3)
* **HTTP Client:** Axios (v1.18.0) with central interceptors and subdomain resolution
* **Payment Integration:** Razorpay Checkout modal script integration

### Backend Application (`backend/`)
* **Runtime:** Node.js (CommonJS modules)
* **HTTP Framework:** Express 5.2+
* **Database Driver:** `pg` (node-postgres v8.21.0) with Connection Pooling & Transaction Clients
* **Real-time Engine:** Socket.IO v4.8.3 with tenant room isolation and presence tracking
* **Security & Sanitization:** `helmet`, `cors` (custom subdomain regex validator), `express-xss-sanitizer`, `hpp`, `express-rate-limit`, `bcrypt` (v6.0)
* **File Processing:** `multer` (in-memory parsing) + `cloudinary` (v2.10) signed uploads
* **Email Delivery:** Resend SDK (v6.12)
* **Payments:** Razorpay Node SDK (v2.9.6) with HMAC-SHA256 signature verification

### Data Layer
* **Primary Database:** PostgreSQL 14+ with relational schema, stored procedures, triggers, and automated startup migration runner.

---

## Feature Matrix: Implemented vs. Planned

To maintain transparency, Saferics explicitly distinguishes between features currently functioning in the codebase and features planned for subsequent phases:

| Feature Area | Implemented & Working in Codebase | Planned / Future Roadmap |
| :--- | :--- | :--- |
| **Workspace Isolation** | Dynamic subdomain routing, tenant ID validation, multi-tenant DB schemas | Dedicated tenant isolation policies |
| **Authentication** | Email + Password, 6-digit OTP email verification via Resend, JWT in HTTP headers/cookies, Tenant-scoped uniqueness | SAML / SSO / OAuth (Google, GitHub), WebAuthn |
| **1-on-1 Chat** | Real-time messaging, editing (15-min window), delete for me/everyone, reply/quote, forwarding, message delivery/read receipts (`sent`, `delivered`, `read`) | End-to-end encryption (E2EE) with client-side key pairs |
| **Group Chat** | Group creation, member addition/removal, role promotions (Owner/Admin/Member), group avatars, public invite links, join request approval queue | Group thread channels, ephemeral group chats |
| **Media Sharing** | Cloudinary signature generation, direct uploads (images, videos with custom player, audio, PDF, documents) up to 2GB | In-chat audio voice notes recorder widget |
| **Real-time Engine** | Socket.IO presence (online/offline/last seen), visibility awareness, typing indicators, group join/leave rooms | Clustered Redis Socket.IO adapter |
| **Audio / Video Calls** | Mock UI layout (`CallsDirectoryLayout`, history lists, contact status) | **WebRTC P2P/SFU live audio/video streaming** |
| **Screen Sharing** | *Not implemented in active codebase* | WebRTC `getDisplayMedia` screen sharing |
| **Billing & Wallet** | Prepaid workspace wallet, Razorpay order/verify, AutoPay toggle, low-balance grace periods, seat quotes, monthly usage settlements | Automated recurring card tokenization |
| **Account Lifecycle** | Notice period staging, restore from notice period, permanent soft/hard deletion with dependency cleanup | Bulk CSV member import / export |

---

## Core Features & Modules

### Tenant & Workspace Management
* **Dynamic Workspace Resolution:** Tenants access their portal via `https://[subdomain].saferics.local`. The frontend middleware and API layer extract and validate the subdomain against the `companies` and `company_subdomains` registry.
* **Workspace Settings:** Tenant administrators can update workspace brand names, notification policies, default member permissions, and upload company logos via Cloudinary.
* **Primary Admin Ownership:** Every workspace has an designated primary owner. Sensitive operations (such as workspace permanent deletion or wallet withdrawal requests) enforce ownership checks and secondary OTP challenges.

### Authentication, Security & OTP
* **Tenant-Scoped Identity:** User accounts (email and username) are scoped per tenant (`idx_users_tenant_email` and `idx_users_tenant_username`), allowing identical emails across separate organization tenants without conflict.
* **OTP Engine:** Powered by `Resend`. Generates time-bounded 6-digit verification codes for registration verification, password resets, and high-impact administrative actions.
* **JWT Access Control:** Stateless JSON Web Tokens carrying `id`, `role`, `tenantId`, and `email`, verified on every HTTP request and Socket.IO handshake.

### 1-on-1 Direct Messaging
* **Instant Delivery:** Real-time bi-directional message dispatch using Socket.IO.
* **Message Delivery States:** Full lifecycle tracking:
  - `sent`: Persisted in PostgreSQL.
  - `delivered`: Emitted when recipient's client receives the payload.
  - `read`: Emitted when recipient views the conversation window.
* **Message Editing & Deletion:** Senders can edit messages within an allowed window (configurable via `MESSAGE_DELETE_WINDOW_MINUTES`, default 15 minutes) or delete them ("Delete for Me" or "Delete for Everyone").
* **Rich Interactions:** In-line message replies with context quotes, message forwarding across contacts, and conversation message pinning.

### Group Chat & Collaboration
* **Group Management:** Creation of private and public groups with member limit enforcement.
* **Permission Hierarchy:**
  - **Owner:** Full group sovereignty; transfer ownership or delete group.
  - **Admin:** Approve join requests, manage group metadata, update avatar, add/remove members.
  - **Member:** Send messages, reply, forward, view participant list.
* **Group Join Mechanisms:**
  - Direct invitation by group admins.
  - Public invite links with token preview and expiration.
  - Join request queue requiring administrative approval.
* **Group Message Receipts:** High-scale status tracking using `group_message_receipts` to determine when each individual member has received and read a group message.

### Real-Time Socket Engine & Presence
* **Online & Last-Seen State:** Accurate presence monitoring via `presence:visibility` socket events, tracking browser tab visibility to avoid false "online" indications.
* **Typing Indicators:** Lightweight `typing:start` and `typing:stop` broadcast scoped to active conversation participants.
* **Tenant Isolation:** Sockets automatically join rooms corresponding to their `tenantId`, preventing cross-tenant broadcast leaks.

### Media & Attachment Pipeline
* **Signed Direct Upload Pipeline:** Secure zero-backend-load upload flow:
  1. Frontend requests signed upload parameters via `POST /api/v1/messages/attachment-signature`.
  2. Backend cryptographically signs upload authorization parameters.
  3. Client uploads directly to the object storage service without passing file bytes through backend RAM.
  4. Client submits verified asset metadata with the message payload.
  *(Note: Cloudinary is currently present in the development codebase; production storage is planned around DigitalOcean Spaces).*
* **Multi-Format Viewers:** Built-in modal viewers for images with zoom controls, audio previews, PDF viewing with signed access tokens, and a custom HTML5 video player.

### SaaS Billing, Wallet & Usage System
* **Prepaid Workspace Wallet:** Workspaces maintain an active prepaid balance stored in paise (1 INR = 100 paise) within `workspace_wallets`.
* **Add Money via Razorpay:** Seamless top-ups with server-side order generation (`POST /api/v1/company/wallet/order`) and cryptographic HMAC signature verification.
* **10 Free Seats Policy:** The first 10 active members (ordered deterministically by `created_at ASC`) are completely free.
* **Daily Active User Billing:** Members ranked 11+ who log in or connect to the socket on a given day trigger daily usage records evaluated at 1/30th of the additional seat rate.
* **Automated Monthly Settlement:** On the 1st of every month at 00:00 IST, `billingScheduler` aggregates daily usage into `monthly_usage_settlements` and debits the workspace wallet.
* **Grace Period & Low-Balance Safeguards:** When wallet funds drop below threshold or seat bills become overdue, a 3-day grace period is initiated. If unaddressed, workspace accounts are restricted safely.
* **Withdrawal Requests:** Workspace owners can request wallet refunds via bank transfer (`POST /api/v1/company/wallet/withdraw`) backed by mandatory email OTP verification.

---

## Directory Structure

```text
saferics/
├── backend/                              # Express 5 REST & Socket.IO Backend
│   ├── .env.example                      # Backend environment variable template
│   ├── package.json                      # Backend dependencies & scripts
│   ├── server.js                         # Application bootstrap, DB init & cron runner
│   ├── src/
│   │   ├── config/                       # Database pool (pg), Cloudinary, & env config
│   │   ├── database/
│   │   │   └── migrations/               # 67+ SQL migration files (001 to 067)
│   │   ├── modules/
│   │   │   ├── saas/                     # SaaS-level domains (Companies, Billing, Plans, Wallet)
│   │   │   │   ├── controllers/
│   │   │   │   ├── repositories/
│   │   │   │   ├── routes/
│   │   │   │   ├── services/             # Daily usage, Wallet, Razorpay, Billing Cycle
│   │   │   │   └── validators/
│   │   │   └── tenant/                   # Tenant-scoped domains
│   │   │       ├── auth/                 # Tenant login, signup, OTP verification
│   │   │       ├── chats/                # 1-on-1 chats, messages, pins, requests
│   │   │       ├── clients/              # Client entity endpoints & relations
│   │   │       ├── employees/            # Employee directory & access
│   │   │       ├── groups/               # Group chats, membership, invite links
│   │   │       ├── notifications/        # User notifications & alerts
│   │   │       └── users/                # User profile & preferences
│   │   ├── routes/                       # Central API v1 router index
│   │   └── shared/
│   │       ├── middleware/               # Auth, rate-limiting, upload, sanitization
│   │       ├── repositories/             # Shared repositories (e.g. audit logs)
│   │       ├── services/                 # Shared domain services
│   │       ├── socket/                   # Socket.IO initialization & presence logic
│   │       ├── templates/                # Transactional email HTML templates
│   │       └── utils/                    # Billing scheduler, email dispatch, response helpers
│   └── uploads/                          # Local temporary upload directory
│
├── users-frontend/                       # Next.js 15 App Router Frontend
│   ├── .env.example                      # Frontend environment variable template
│   ├── next.config.mjs                   # Next.js configuration & image domains
│   ├── package.json                      # Frontend dependencies & scripts
│   └── src/
│       ├── app/                          # Next.js 15 App Router pages & layouts
│       │   ├── globals.css               # Global baseline stylesheet
│       │   ├── page.js                   # Public landing page
│       │   ├── register/                 # Workspace registration flow
│       │   ├── invite/                   # Public group invite acceptance flow
│       │   └── workspace/[subdomain]/    # Tenant workspace application routes
│       │       ├── admin/                # Workspace Admin Portal
│       │       ├── dashboard/            # Employee & Client Dashboard
│       │       ├── forgot-password/      # Password reset flow
│       │       └── signup/               # Tenant user invitation signup
│       ├── contexts/                     # React Contexts (User, Theme)
│       ├── modules/                      # Domain feature modules
│       │   ├── calls/                    # Call history UI & contacts directory
│       │   ├── chat/                     # Full-featured chat UI components & hooks
│       │   ├── groups/                   # Group directory, modal managers & settings
│       │   ├── saas/                     # Billing, plans, and workspace settings UI
│       │   └── tenant/                   # Admin, Employee, Client portals & auth
│       ├── shared/                       # Shared UI components, hooks, & SocketContext
│       └── utils/                        # Frontend API helpers & storage utilities
│
├── super-admin/                          # Super-admin control panel (Directory stub)
├── ssl/                                  # Local development SSL certificates
└── README.md                             # Comprehensive project documentation
```

---

## Database Schema & Migrations

The database is built on PostgreSQL with strict referential integrity, automated triggers, and indexes. Migrations run automatically on server boot in alphabetical order (`001_create_roles.sql` through `067_enforce_tenant_scoped_uniqueness.sql`).

```mermaid
erDiagram
    COMPANIES ||--o{ USERS : "employs / owns"
    COMPANIES ||--o{ COMPANY_SUBDOMAINS : "registers"
    COMPANIES ||--o| WORKSPACE_WALLETS : "owns"
    COMPANIES ||--o{ SUBSCRIPTIONS : "subscribes"
    USERS ||--o{ CHAT_MEMBERS : "participates"
    CHATS ||--o{ CHAT_MEMBERS : "contains"
    CHATS ||--o{ MESSAGES : "holds"
    USERS ||--o{ MESSAGES : "authors"
    MESSAGES ||--o{ ATTACHMENTS : "includes"
    MESSAGES ||--o{ PINNED_MESSAGES : "pinned_as"
    CHATS ||--o| GROUPS : "backed_by"
    GROUPS ||--o{ GROUP_INVITES : "issues"
    MESSAGES ||--o{ GROUP_MESSAGE_RECEIPTS : "tracks"
    WORKSPACE_WALLETS ||--o{ WALLET_TRANSACTIONS : "records"
    COMPANIES ||--o{ DAILY_USER_USAGE : "incurs"
    COMPANIES ||--o{ MONTHLY_USAGE_SETTLEMENTS : "bills"
```

### Key Tables
1. `companies`: Core workspace entity (name, owner name, owner email, logo URL, status).
2. `company_subdomains`: Subdomain routing mapping to `company_id`.
3. `users`: Workspace members scoped by `tenant_id` (email, username, password hash, role, status).
4. `roles`: Role definitions (`head_admin`, `admin`, `employee`, `client`).
5. `subscriptions` & `subscription_plans`: Subscription tiers, validity dates, base seat limits.
6. `chats` & `chat_members`: 1-on-1 and group conversation sessions.
7. `messages`: Content, type (`text`, `media`, `system`), reply references, edit/delete timestamps.
8. `attachments`: Media records (Cloudinary public ID, secure URL, file type, file size).
9. `pinned_messages`: Pinned messages per chat conversation.
10. `groups`: Group metadata (name, description, avatar URL, is_private, member caps).
11. `group_invites` & `group_public_invites`: Direct group invitations and public token-based links.
12. `group_message_receipts`: Delivery and read status tracking per group member.
13. `workspace_wallets` & `wallet_transactions`: Prepaid balance in paise and auditable ledger.
14. `daily_user_usage`: Daily active seat login tracking for billing rank > 10.
15. `monthly_usage_settlements`: Aggregated monthly usage invoices and payment records.
16. `wallet_withdrawal_requests`: Formal withdrawal and refund requests with status tracking.

---

## API Architecture & Endpoints

All backend endpoints are versioned under `/api/v1` and protected by appropriate rate limiters:

### Public & SaaS Routes
* `POST /api/v1/company/create` — Register new workspace, subdomain, and owner account.
* `GET  /api/v1/subdomain/check` — Check subdomain availability during onboarding.
* `POST /api/v1/otp/email/send` — Request 6-digit verification code.
* `POST /api/v1/otp/email/verify` — Validate OTP token.
* `GET  /api/v1/payment/plans` — List active subscription plans.

### Tenant Authentication (`/api/v1/auth`)
* `POST /check-username` — Verify username availability within tenant.
* `POST /check-email` — Verify email availability within tenant.
* `POST /login` — Authenticate member, generate JWT, record daily active usage.
* `POST /signup` — Register new member under tenant workspace.
* `POST /forgot-password` — Initiate password reset OTP.
* `POST /forgot-password/verify-otp` — Verify password reset code.
* `POST /forgot-password/reset` — Set new password using verified token.

### Direct & Group Messaging (`/api/v1/chats`, `/api/v1/messages`)
* `GET    /api/v1/chats/list` — Retrieve paginated list of conversations with unread counters.
* `GET    /api/v1/chats/:id` — Retrieve full conversation history.
* `POST   /api/v1/chats/start` — Initiate 1-on-1 conversation.
* `POST   /api/v1/messages/send` — Send text message or attach Cloudinary media.
* `PATCH  /api/v1/messages/:messageId` — Edit sent message (within allowed window).
* `DELETE /api/v1/messages/:messageId` — Delete message (for me or everyone).
* `POST   /api/v1/messages/forward` — Forward message to other conversations.
* `POST   /api/v1/messages/attachment-signature` — Generate signed Cloudinary upload params.
* `POST   /api/v1/chats/:id/pin-message` — Pin message in conversation.
* `DELETE /api/v1/chats/:id/pin-message/:messageId` — Unpin message.

### Group Operations (`/api/v1/groups`)
* `POST   /` — Create new group conversation.
* `GET    /` — List all accessible groups in tenant.
* `GET    /:id` — Get group details, rules, and participant list.
* `PUT    /:id` — Update group name and description.
* `DELETE /:id` — Delete group (Owner only).
* `POST   /:id/avatar` — Upload and update group avatar.
* `POST   /:id/members` — Add members to group.
* `DELETE /:id/members/:userId` — Remove member from group.
* `PATCH  /:id/members/:userId/role` — Promote or demote member (Admin / Member).
* `POST   /:id/leave` — Voluntarily leave group.
* `POST   /:id/public-link` — Generate shareable public invite link.
* `GET    /api/v1/invite/:token` — Preview public group invite before joining.
* `POST   /api/v1/invite/:token/join` — Join group via verified public link.

### Wallet & SaaS Billing (`/api/v1/company`)
* `GET    /wallet` — Retrieve current wallet balance and auto-pay status.
* `GET    /wallet/transactions` — Ledger of debits, credits, top-ups, and fees.
* `POST   /wallet/order` — Create Razorpay order to top up wallet balance.
* `POST   /wallet/verify` — Verify Razorpay payment signature and credit balance.
* `POST   /wallet/autopay` — Toggle automatic wallet deduction for renewals.
* `POST   /wallet/withdraw/request-otp` — Request OTP for balance refund.
* `POST   /wallet/withdraw` — Submit withdrawal request with bank details.
* `POST   /seats/quote` — Calculate pro-rated cost for extra seat purchases.
* `POST   /seats/order` — Create Razorpay order for extra seats.
* `POST   /seats/verify` — Verify payment and allocate additional seat quota.

---

## Roles, Permissions & Access Control

Saferics enforces strict role-based access control (RBAC) across workspace boundaries:

| Permission / Action | Primary Admin (Owner) | Admin | Employee | Client |
| :--- | :---: | :---: | :---: | :---: |
| Access Workspace Dashboard | Yes | Yes | Yes | Yes (Restricted) |
| Manage Workspace Settings & Branding | Yes | Yes | No | No |
| Purchase Additional Seats & Manage Wallet | Yes | Yes | No | No |
| Request Wallet Withdrawal / Refund | Yes | No | No | No |
| Delete Entire Workspace | Yes | No | No | No |
| Create Public & Private Groups | Yes | Yes | Yes | Dependent on Settings |
| Invite Members & Manage Group Roles | Yes | Yes | If Group Admin | No |
| Edit Own Messages (< 15 mins) | Yes | Yes | Yes | Yes |
| Delete Own Messages for Everyone | Yes | Yes | Yes | Yes |
| Send Direct Messages to Colleagues | Yes | Yes | Yes | Client-Allowed Only |

---

## Important User Flows

### 1. Workspace Creation & Onboarding Flow
```mermaid
sequenceDiagram
    autonumber
    actor Founder as Workspace Creator
    participant FE as Frontend Portal
    participant API as Backend API
    participant Mail as Resend Email Service
    participant DB as PostgreSQL

    Founder->>FE: Enter Workspace Name, Subdomain & Email
    FE->>API: POST /api/v1/otp/email/send
    API->>Mail: Dispatch 6-digit OTP code
    Mail-->>Founder: Receive OTP email
    Founder->>FE: Enter OTP & Account Password
    FE->>API: POST /api/v1/company/create
    API->>DB: Check subdomain uniqueness
    API->>DB: Insert Company, Subdomain, & Admin User
    API->>DB: Initialize Workspace Wallet & Free Trial
    API-->>FE: Return JWT & Workspace Subdomain
    FE->>Founder: Redirect to acme.saferics.local:3000/workspace/acme
```

### 2. Real-Time Chat & Media Upload Flow
```mermaid
sequenceDiagram
    autonumber
    actor Alice as Sender (Alice)
    actor Bob as Recipient (Bob)
    participant FE_A as Alice Frontend
    participant FE_B as Bob Frontend
    participant API as Backend API
    participant Cloud as Cloudinary
    participant Socket as Socket.IO Gateway

    Alice->>FE_A: Select Image/Video Attachment
    FE_A->>API: POST /api/v1/messages/attachment-signature
    API-->>FE_A: Return signature, timestamp & upload preset
    FE_A->>Cloud: POST direct upload to Cloudinary
    Cloud-->>FE_A: Return secure_url & public_id
    FE_A->>API: POST /api/v1/messages/send (with attachment metadata)
    API->>API: Persist message in DB
    API->>Socket: emit("message:receive") to Bob's socket
    Socket-->>FE_B: Receive message payload
    FE_B->>Socket: emit("message:delivered")
    Socket-->>FE_A: Update bubble state to double checkmark (delivered)
    Bob->>FE_B: Opens conversation window
    FE_B->>Socket: emit("message:read")
    Socket-->>FE_A: Update bubble state to blue checkmark (read)
```

---

## Environment Configuration

Saferics separates configuration between backend and frontend services. Never commit production secrets to source control.

### Backend (`backend/.env`)
```env
# Application Runtime
NODE_ENV=development
PORT=5000

# PostgreSQL Database Connection URL
DATABASE_URL=postgresql://postgres:password@localhost:5432/saferics

# Resend Transactional Email API
RESEND_API_KEY=re_xxxxxxxxxxxxxxxxxxxx
RESEND_FROM_EMAIL=noreply@saferics.com

# Cloudinary Storage Configuration
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Razorpay Payment Gateway (Test/Live Keys)
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxxxx

# JWT & Cookie Encryption Secrets (Use 64+ char random strings in production)
JWT_SECRET=super_secure_long_random_jwt_secret_key_minimum_64_chars
COOKIE_SECRET=super_secure_long_random_cookie_secret_key
JWT_EXPIRES_IN=7d

# Domain & CORS Boundaries
FRONTEND_URL=http://localhost:3000
BASE_DOMAIN=saferics.local

# Messaging Rules
MESSAGE_DELETE_WINDOW_MINUTES=15

# Upload Limits (Bytes)
MAX_PROFILE_UPLOAD_SIZE=5242880
GROUP_AVATAR_MAX_SIZE_MB=50
```

### Frontend (`users-frontend/.env.local`)
```env
# Application Metadata
NEXT_PUBLIC_APP_NAME=Saferics
NEXT_PUBLIC_COMPANY_NAME=Amblora Technology
NEXT_PUBLIC_BASE_DOMAIN=saferics.local
NEXT_PUBLIC_SUPPORT_EMAIL=legal@saferics.com

# Service Endpoints
NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1
NEXT_PUBLIC_SOCKET_URL=http://localhost:5000

# Client-Side Razorpay Public Key
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx

# Messaging Rules
NEXT_PUBLIC_MESSAGE_DELETE_WINDOW_MINUTES=15

# Upload Constraints (Bytes)
NEXT_PUBLIC_MAX_UPLOAD_SIZE=2147483648
NEXT_PUBLIC_GROUP_AVATAR_MAX_SIZE_MB=50
```

---

## Installation & Local Setup

### Prerequisites
* **Node.js:** v18.17+ or v20+ recommended
* **npm:** v9+ or v10+
* **PostgreSQL:** v14+ running locally or in Docker
* **Cloudinary Account:** For media storage
* **Resend Account:** For transactional emails
* **Razorpay Account:** Test mode API keys

### Step 1: Configure Local Domain Resolution (`hosts` file)
Because Saferics uses dynamic subdomains, add local resolution entries to your system hosts file:
* **Windows:** `C:\Windows\System32\drivers\etc\hosts`
* **Linux/macOS:** `/etc/hosts`

Add the following lines:
```text
127.0.0.1   saferics.local
127.0.0.1   app.saferics.local
127.0.0.1   acme.saferics.local
127.0.0.1   test.saferics.local
```

### Step 2: Clone the Repository
```bash
git clone https://github.com/KrishModh/Saferics.git
cd Saferics
```

### Step 3: Setup Backend
```bash
cd backend
npm install

# Copy environment configuration
cp .env.example .env
# Edit .env with your PostgreSQL credentials, Cloudinary, Resend, and Razorpay keys

# Start backend server (PostgreSQL database and migrations initialize automatically)
node server.js
```
The backend initializes the database, applies all 67+ SQL migrations, starts the Express server, and launches Socket.IO on `http://localhost:5000`.

### Step 4: Setup Frontend
```bash
cd ../users-frontend
npm install

# Copy environment configuration
cp .env.example .env.local

# Run Next.js development server
npm run dev
```
Open your browser and navigate to `http://saferics.local:3000`.

---

## Security Architecture

1. **Subdomain-Isolated CORS:** The backend uses dynamic regex origin matching to ensure API and WebSocket connections are strictly accepted from authorized subdomains under `BASE_DOMAIN`.
2. **HTTP Parameter Pollution (HPP) & XSS Protection:** Middleware sanitizes input payloads via `express-xss-sanitizer` and prevents query parameter injection via `hpp`.
3. **Helmet Security Headers:** Sets secure HTTP response headers (CSP, HSTS, frameguard, etc.) out of the box.
4. **Tiered Rate Limiting:**
   - Global requests: General threshold to protect against brute-force DDoS.
   - Authentication endpoints: Strict thresholds to thwart password guessing.
   - OTP endpoints: Dedicated throttles to prevent email SMS/OTP flooding.
   - Chat message routes: Throttled to prevent socket/database message spamming.
5. **Direct Media Ingestion:** File contents do not pass through application server RAM. Direct-to-Cloudinary signed uploads prevent memory-exhaustion denial of service attacks.
6. **Cryptographic Payment Verification:** Razorpay webhook and payment callbacks use HMAC-SHA256 checksums calculated with secret keys before updating balance ledgers.

---

## Testing, Known Limitations & Roadmap

### Current Verification & Testing Status
* **Unit/Integration Tests:** Backend scripts and controllers follow strict transactional rollbacks and isolated test assertions.
* **Manual Cross-Browser Testing:** Verified across modern desktop and mobile browsers (Chrome, Firefox, Safari, Edge) for responsive design and light/dark theme consistency.

### Known Limitations
* **Audio/Video Calls:** The current calling UI (`CallsDirectoryLayout`) displays interactive history and mock connection states; native WebRTC media streaming is not yet integrated.
* **Socket Clustering:** Real-time state currently operates in-memory on a single Node.js instance. Multi-instance horizontal scaling requires the addition of `@socket.io/redis-adapter`.
* **Subdomain Wildcard Certificates:** Production deployment with SSL across subdomains requires a wildcard certificate (`*.saferics.com`) configured at the reverse proxy (Nginx / Cloudflare).

### Future Roadmap
- [ ] **Phase 1: Native WebRTC Voice & Video Calling:** P2P audio/video rooms, screen sharing, and adaptive bitrate streaming.
- [ ] **Phase 2: End-to-End Encryption (E2EE):** Optional zero-knowledge client-side encryption for private 1-on-1 chats.
- [ ] **Phase 3: Redis Distributed Socket Scaling:** Multi-node horizontal scaling support with pub/sub socket broadcasting.
- [ ] **Phase 4: Message Threads & Channels:** Slack/Discord-style structured discussion threads within groups.
- [ ] **Phase 5: Super-Admin Multi-Tenant Oversight:** Complete the `super-admin/` portal for global SaaS monitoring, fraud alerts, and platform metrics.

---

## Contributing & License

### Contributing
Contributions are welcomed from the community. Please follow these steps:
1. Fork the repository.
2. Create a descriptive feature branch (`git checkout -b feature/amazing-feature`).
3. Commit your changes with clear messages (`git commit -m 'feat: add amazing feature'`).
4. Push to your branch (`git push origin feature/amazing-feature`).
5. Open a Pull Request detailing the changes and relevant issue references.

### License
This project is licensed under the ISC License. See the [package.json](backend/package.json) file for details.

---

<div align="center">
  <sub>Built with modern full-stack standards for secure, sovereign workplace communication.</sub>
</div>
