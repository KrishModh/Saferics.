<div align="center">

<img src="users-frontend/public/assets/branding/logo.png" alt="Saferics Logo" width="110" />

# SAFERICS

### Connect. Collaborate. Stay Secure.

**Multi-tenant B2B SaaS workplace communication platform — isolated per organization, white-labeled, and built with prepaid INR billing.**

[![Next.js](https://img.shields.io/badge/Next.js-15.5%2B-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react&logoColor=white)](https://react.dev/)
[![Express](https://img.shields.io/badge/Express-5.2%20%2F%204.19-303030?style=for-the-badge&logo=express&logoColor=white)](https://expressjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14%2B-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=for-the-badge&logo=socket.io&logoColor=white)](https://socket.io/)
[![LiveKit](https://img.shields.io/badge/LiveKit-SFU%20%26%20WebRTC-FF5A5F?style=for-the-badge&logo=webrtc&logoColor=white)](https://livekit.io/)
[![Razorpay](https://img.shields.io/badge/Billing-Razorpay%20INR-0C2451?style=for-the-badge&logo=razorpay&logoColor=white)](https://razorpay.com/)

[Quick Start](#developer-quick-start) · [System Architecture](#system-architecture) · [Features](#core-features) · [Security Model](#authentication-security--encryption) · [API Overview](#api--real-time-architecture) · [Troubleshooting](#troubleshooting--faq)

</div>

---

## Table of Contents

- [What Is Saferics?](#what-is-saferics)
- [Core Features](#core-features)
  - [Communication & Collaboration](#1-communication--collaboration)
  - [Calling, Meetings & Voice Channels](#2-calling-meetings--voice-channels)
  - [Workspace Management & Role-Based Access](#3-workspace-management--role-based-access)
  - [Authentication, Security & Encryption](#4-authentication-security--encryption)
  - [Subscription Plans, Wallet & Platform Admin](#5-subscription-plans-wallet--platform-admin)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Project Structure](#project-structure)
- [Developer Quick Start](#developer-quick-start)
  - [Prerequisites](#prerequisites)
  - [Installation & Database Setup](#installation--database-setup)
  - [Starting All Services](#starting-all-services)
  - [Environment Configuration](#environment-configuration)
  - [Local HTTPS & Subdomain Setup](#local-https--subdomain-setup)
- [API & Real-Time Architecture](#api--real-time-architecture)
- [Performance, Caching & Testing](#performance-caching--testing)
- [Performance & Scalability Roadmap](#performance--scalability-roadmap)
  - [Roadmap Status Overview](#roadmap-status-overview)
  - [Security Hardening Roadmap](#security-hardening-roadmap)
  - [Infrastructure & Optimization Tracks](#infrastructure--optimization-tracks)
- [Troubleshooting & FAQ](#troubleshooting--faq)

---

## What Is Saferics?

**Saferics** is a decoupled, multi-tenant B2B SaaS communication platform designed for organizations that need **internal employee collaboration and controlled client communication inside one isolated workspace**.

Each organization operates on its own subdomain (`<tenant>.saferics.com`) with:

- **Strict tenant isolation** across REST APIs, Socket.IO rooms, CORS origin validation, PostgreSQL queries, and encrypted media access.
- **Three first-class roles** (`Head Admin`, `Employee`, `Client`) with distinct portals and permissions rather than bolted-on guest flags.
- **Per-workspace white-label branding** (custom logo, logo shape, organization name, and workspace-branded transactional emails).
- **Prepaid INR SaaS billing** powered by Razorpay, daily active-seat tracking, monthly settlements, and workspace wallets.

```text
🏢 acme.saferics.local          🏢 globex.saferics.local        🏢 initech.saferics.local
   ├─ Tenant-scoped DB rows        ├─ Tenant-scoped DB rows        ├─ Tenant-scoped DB rows
   ├─ White-label branding         ├─ White-label branding         ├─ White-label branding
   └─ Prepaid INR wallet           └─ Prepaid INR wallet           └─ Prepaid INR wallet
```

---

## Core Features

### 1. Communication & Collaboration

- **1-on-1 & Group Messaging**: Real-time direct conversations and multi-member group chats with custom chat tabs (`/api/v1/chats/tabs`).
- **Chat Requests**: Controlled connection requests (`send`, `pending`, `sent`, `respond`, `cancel`) before initiating direct conversations.
- **Rich Message Lifecycle**:
  - Replies (`replyTo`), message forwarding (`POST /api/v1/messages/forward`), and pinned messages (both 1-on-1 and group chats).
  - Configurable message editing (`MESSAGE_EDIT_WINDOW_MINUTES`, default `10` min) and deletion (`MESSAGE_DELETE_WINDOW_MINUTES`, default `15` min).
  - Emoji reactions (one reaction per user per message) and delivery/read receipts (`message:status_update`, `group:status_update`).
- **Presence & Notifications**: Real-time online/visibility presence (`presence:initial`, `presence:update`, `presence:visibility`), typing indicators (`typing:start`, `typing:stop`), and PostgreSQL-synced notification feeds (`notification:new`, `notification:count-update`).
- **Encrypted Media Attachments**: Up to `2 GiB` (`MAX_CHAT_ATTACHMENT_BYTES`) per attachment, chunked for files over `8 MB`, stored on Cloudinary, and streamed with HTTP `206` byte-range support for video/audio seeking.

### 2. Calling, Meetings & Voice Channels

Handled by the dedicated **`meeting`** microservice (`:5001`) and **LiveKit SFU** (`:7880`) so media signaling never blocks chat traffic:

- **1-on-1 WebRTC Calls**: Direct voice and video calls (`RTCPeerConnection`) with screen sharing, mute/video/screen-share state sync, call type switching, 45–60s ring timeouts, and a `3000ms` disconnect grace period (`OFFLINE_DISCONNECT_GRACE_MS`) for seamless reconnection.
- **Group Meetings (LiveKit SFU)**: Multi-participant meetings (default up to `100` participants in `livekit.yaml`) with meeting codes, invitations, 1-on-1-to-group call upgrades (`meeting:room_converted_to_group`), and call history tracking.
- **Meeting Moderation & Collaboration**:
  - Waiting room admission controls (`request_admission`, `admit_waiting_participant`, `reject_waiting_participant`).
  - Meeting lock, access/permission settings, host/co-host role assignment, and host transfer.
  - Mute all, stop all cameras, force screen-share off, and participant removal.
  - In-meeting text chat, raised hands, and live reactions.
- **Persistent Group Voice Channels**: Discord-style voice channels inside groups (`vc_<channelId>`) with real-time participant counts, join/leave/mute/camera/screen-share indicators, host kick/mute moderation, and shareable voice-channel invite links (`/voice-invite/[token]`).

### 3. Workspace Management & Role-Based Access

`users-frontend` dynamically routes `<subdomain>.<BASE_DOMAIN>` to `/workspace/[subdomain]` via Next.js middleware and resolves tenant metadata server-side.

| Capability | Head Admin | Employee | Client |
|---|:---:|:---:|:---:|
| **Portal Route** | `AdminEntry` | `EmployeeEntry` | `ClientEntry` |
| **Workspace Settings & White-Label Branding** | ✅ | ❌ | ❌ |
| **Wallet, Plans, Seats & Billing** | ✅ | ❌ | ❌ |
| **Employee Onboarding Approvals** | ✅ | ❌ | ❌ |
| **Account Notice Period / Restore / Delete** | ✅ | ❌ | ❌ |
| **Employee & Client Directories** | ✅ | ✅ | Employee directory only |
| **1-on-1 & Group Messaging** | ✅ | ✅ | Permitted scope |
| **Calls, Meetings & Voice Channels** | ✅ | ✅ | Permitted scope |

Additional workspace lifecycle features:
- **Subdomain & Invite Flows**: Live subdomain availability checking during onboarding (`/register`) and public/direct group invite links (`/invite/[token]`).
- **Account Lifecycle Controls**: Notice-period soft removal, single/bulk restoration, and permanent deletion (`/api/v1/company/accounts/*`).
- **Workspace Deletion**: Billing/wallet settlement verification + Email OTP confirmation (`/api/v1/company/delete/*`).

### 4. Authentication, Security & Encryption

> [!IMPORTANT]
> **Security Architecture Transparency**: Saferics implements **server-side AES-256-GCM encryption at rest** for messages, notification previews, and envelope-encrypted attachments. Encryption keys (`E2EE_MASTER_KEY`) are managed on the server—messages and files are **not** client-side end-to-end encrypted (there is no `crypto.subtle` or client-held key pair in `users-frontend`).

Verified security controls implemented in the codebase:

- **Authentication & Password Hashing**: Email/password login with `bcrypt` hashing (12 rounds in `PasswordService`, 10 rounds in user password update), JWT access tokens (`jsonwebtoken`), and 30-day rotating refresh tokens stored as SHA-256 hashes in `user_sessions`.
- **Email OTP & Optional 2FA**: 6-digit email OTP verification via Resend for signup, password reset, password change, account/workspace deletion, wallet withdrawal, and optional per-user Email 2FA (`two_factor_challenges`).
- **Multi-Device Session Management & Remote Logout**: Tracks device type, OS, browser, IP prefix, and activity in `user_sessions`. Users can revoke individual sessions or log out all other devices; revocations emit `pg_notify('session_revoked', ...)` to immediately disconnect active Socket.IO connections across both `backend` and `meeting`.
- **Server-Side Encryption at Rest (`EncryptionService`)**:
  - **Messages & Notification Previews**: Authenticated `AES-256-GCM` with random 12-byte IV (`nonce`), 16-byte `authTag`, and AAD (`v1` / `saferics-notif-v1`).
  - **File Attachments**: Envelope encryption using a per-file random 32-byte Data Encryption Key (`AES-256-GCM`, AAD `saferics-file-v1`) wrapped with the master key (`AES-256-GCM`, AAD `saferics-dek-v1`), streamed via 64 KB chunks.
- **API Hardening & TLS**: `helmet`, subdomain-validated `cors`, `express-xss-sanitizer`, `hpp`, `express-validator`, `express-rate-limit` (including strict IP + email OTP rate limits), HTTPS/TLS support across services, and non-blocking `audit_logs` recording.
- **Payment Integrity**: Razorpay order verification using HMAC-SHA256 signatures.

<details>
<summary><strong>Phase 1 — Authentication Safety (Implemented)</strong></summary>

- **Fail-Closed DB Validation**: `authenticateToken` in `backend` verifies live `users` status (`deleted_at`, `notice_period`, `deleted`, `permanently_deleted`, `pending_approval`, `rejected`) and fails closed (`503` in `backend`, `500` in `meeting`) if authoritative database validation fails during an outage.
- **Server-Side Session Validation**: When a JWT carries a `sid` claim, `backend` validates `user_sessions` via `SessionService.verifyActiveSession` and `meeting` validates `users` + `user_sessions` in a single PostgreSQL query (`fetchUserWithOptionalSession`).
- **Targeted Cross-Service Revocation**: Revoking a session emits `pg_notify('session_revoked', ...)`; both `backend` and `meeting` (`startSessionRevocationListener`) emit `session:revoked` and disconnect only sockets in `session:<sid>` rooms without disrupting other active call/meeting participants.
- **Verified Scope & Limitations**: Session revocation checks apply when `sid` is present on the JWT—legacy tokens without `sid` bypass `user_sessions` revocation checks, and current automated tests (`backend/tests/auth.middleware.test.js`, `meeting/tests/sessionValidation.test.js`) cover unit/mocked behavior rather than live multi-service integration.

</details>

### 5. Subscription Plans, Wallet & Platform Admin

- **Subscription Plans**: Seeded `Trial` (30-day), `Starter`, `Growth`, `Business`, and `Annual` plans with plan upgrades, queued plan changes (`subscription_plan_change_queue`), and promotional coupons (`coupons`, `coupon_redemptions`).
- **Prepaid Wallet & Billing Gates**:
  - Razorpay wallet top-ups, AutoPay toggle, and OTP-verified withdrawal requests.
  - Minimum workspace wallet balance enforcement (default `500000` paise / ₹5,000) with a 3-day grace period (`gracePeriodService`).
  - Active `authenticateToken` middleware enforces subscription expiry, wallet minimum balance, and extra-seat overdue gates (`402` responses).
- **Daily Seat Tracking & Monthly Settlement**: `dailyUsageBilling.service.js` logs daily active seats (`daily_user_usage`), and `billingScheduler.js` runs hourly to process AutoPay renewals, expiry reminders, grace-period sweeps, and 1st-of-month (IST) extra-seat settlements.
- **Super Admin Portal (`super-admin`, `:3002`)**: Dedicated Next.js control center for platform KPIs, workspace directory, user directory, plan pricing, billing/invoices, withdrawal approvals, coupons, revenue analytics, announcements, and real-time notifications.

---

## System Architecture

Saferics separates web clients, core business/chat APIs, real-time calling/SFU media routing, and platform administration into decoupled services backed by a shared PostgreSQL database.

```mermaid
flowchart TD
    subgraph Clients["Client Applications"]
        UsersFE["users-frontend (Next.js :3000)<br/>Subdomain Workspaces · Chat · Calls · Admin"]
        SuperAdminFE["super-admin (Next.js :3002)<br/>Platform Control Center"]
    end

    subgraph Services["Backend & Media Services"]
        MainAPI["backend (Express 5 :5000)<br/>Auth · Tenants · Chat · Billing · Cron · Socket.IO"]
        MeetingAPI["meeting (Express 4 :5001)<br/>WebRTC Signaling · Voice Channels · /rtc Proxy"]
        LiveKit["LiveKit SFU (:7880)<br/>Group Meetings & Voice Channel Media"]
    end

    subgraph DataExternal["Data & External Providers"]
        PG[("PostgreSQL 14+<br/>116 Migrations · LISTEN/NOTIFY")]
        Cloudinary[("Cloudinary<br/>Encrypted Attachments & Avatars")]
        Razorpay[("Razorpay<br/>Orders · Wallet · HMAC Verify")]
        Resend[("Resend<br/>OTP · 2FA · White-Label Emails")]
    end

    UsersFE -->|"REST + Socket.IO"| MainAPI
    UsersFE -->|"REST + Socket.IO + /rtc WSS Proxy"| MeetingAPI
    UsersFE <-->|"WebRTC Media"| LiveKit
    SuperAdminFE -->|"REST + Socket.IO"| MainAPI

    MainAPI --> PG
    MeetingAPI --> PG
    MeetingAPI -->|"RoomService & AccessToken"| LiveKit
    PG -.->|"LISTEN/NOTIFY: session_revoked,<br/>notification_created, voice_channel_access_changed"| MainAPI
    PG -.->|"LISTEN: session_revoked"| MeetingAPI

    MainAPI -->|"AES-256-GCM Blobs"| Cloudinary
    MainAPI -->|"Payments & Verify"| Razorpay
    MainAPI -->|"Transactional Email"| Resend
```

<details>
<summary><strong>Service Ports & Responsibilities</strong></summary>

| Service | Directory | Default Port | Framework | Primary Responsibility |
|---|---|:---:|---|---|
| **Users Frontend** | `users-frontend/` | `3000` | Next.js `15.5+` / React `19` | Public SaaS landing, onboarding, `<subdomain>` workspace portal, chat, calls, admin |
| **Super Admin** | `super-admin/` | `3002` | Next.js `15.5+` / React `19` | Platform-wide KPIs, workspaces, users, plans, invoices, withdrawals, announcements |
| **Main Backend** | `backend/` | `5000` | Express `5.2+` / Socket.IO `4.8` | Auth, 2FA, sessions, tenants, chat, groups, encryption, billing, cron, notifications |
| **Meeting Service** | `meeting/` | `5001` | Express `4.19+` / Socket.IO `4.7` | 1-on-1 WebRTC signaling, LiveKit tokens/moderation, voice channels, `/rtc` proxy |
| **LiveKit SFU** | `meeting/bin/` | `7880` | LiveKit Server | Selective Forwarding Unit for group video/audio & persistent voice channels |

</details>

<details>
<summary><strong>Authentication, Session Revocation & Cross-Service Sync Flow</strong></summary>

```mermaid
sequenceDiagram
    participant U as users-frontend (:3000)
    participant B as backend (:5000)
    participant P as PostgreSQL
    participant M as meeting (:5001)

    U->>B: POST /api/v1/auth/login (email, password)
    B->>P: Verify bcrypt hash & create user_sessions row (sid)
    B-->>U: JWT (with sid) + refresh_token (or 2FA challenge)
    U->>B: Socket.IO connect (auth.token)
    U->>M: Socket.IO connect (auth.token)
    M->>P: Verify JWT & active user_sessions (sid)

    Note over U,M: Remote Device Logout
    U->>B: DELETE /api/v1/users/sessions/:sessionId
    B->>P: Revoke user_sessions row & NOTIFY session_revoked
    P-->>B: LISTEN session_revoked -> emit session:revoked & disconnect
    P-->>M: LISTEN session_revoked -> emit session:revoked & disconnect
```

</details>

---

## Technology Stack

Verified directly from each service's `package.json` and source imports:

| Layer | Technologies |
|---|---|
| **Frontends** | Next.js (`15.5.19` in `users-frontend` & `super-admin`), React `19.2.7`, CSS Modules + CSS custom properties (`dark`/`light` themes), Axios `1.18.0`, `socket.io-client` `4.8.x`, `livekit-client` `2.24.0` |
| **Backend APIs** | Node.js (CommonJS), Express (`5.2.1` in `backend`, `4.19.2` in `meeting`), Socket.IO (`4.8.3` / `4.7.5`), `http-proxy` `1.18.1` |
| **Real-Time Media** | WebRTC (`RTCPeerConnection`), LiveKit Server (`meeting/bin/livekit-server.exe`) & `livekit-server-sdk` `2.19.3` |
| **Database** | PostgreSQL `14+` via `pg` (`8.21.0` / `8.11.5`), raw parameterized SQL + `116` sequential SQL migrations |
| **Security & Auth** | `jsonwebtoken` (`9.0.x`), `bcrypt` `6.0.0`, Node `crypto` (AES-256-GCM), `helmet`, `cors`, `express-rate-limit`, `express-xss-sanitizer`, `hpp`, `express-validator`, `sanitize-html`, `xss` |
| **Cloud & Integrations** | **Cloudinary** (`cloudinary` `2.10.0`) for media/attachments, **Razorpay** (`razorpay` `2.9.6`) for INR payments, **Resend** (`resend` `6.12.4`) for transactional/OTP emails |
| **Testing & Tooling** | Node built-in test runner (`node:test` & `node:assert/strict`), ESLint `9` (`eslint-config-next`), `mkcert` local SSL certificates (`ssl/`) |

---

## Project Structure

```text
saferics/
├── backend/                          # Main Express 5 API, Socket.IO & billing scheduler (:5000)
│   ├── server.js                     # Entry point: DB bootstrap, HTTP/HTTPS server, Socket.IO, cron
│   ├── .env.example                  # Backend environment template
│   ├── src/
│   │   ├── config/                   # env.js, db.js (pg Pool), cors.js, cloudinary.js, emailBranding.js
│   │   ├── database/migrations/      # 116 sequential SQL migrations (001..114)
│   │   ├── modules/
│   │   │   ├── saas/                 # Plans, wallet, Razorpay, daily seat tracking, Super Admin APIs
│   │   │   └── tenant/               # Auth, 2FA, sessions, chats, messages, groups, employees, clients
│   │   ├── routes/index.js           # Central /api/v1 router
│   │   └── shared/                   # EncryptionService, Socket.IO server, rate limiters, audit, cache
│   └── tests/                        # node:test suites (auth.middleware.test.js, attachmentMemory.test.js)
├── meeting/                          # Dedicated WebRTC, LiveKit & Voice Channel microservice (:5001)
│   ├── bin/                          # Local LiveKit SFU binary (livekit-server.exe) & livekit.yaml
│   ├── src/
│   │   ├── config/env.js             # Validated meeting & LiveKit env config
│   │   ├── controllers/              # 1-on-1 calls, group meetings, moderation, voice channels
│   │   ├── services/                 # LiveKit token/RoomService, session validation, PG notifications
│   │   ├── socket/meeting.socket.js  # Socket.IO signaling, waiting rooms, voice channel rooms
│   │   └── utils/originValidator.js  # Multi-tenant origin validation against PostgreSQL
│   └── tests/                        # node:test suite (sessionValidation.test.js)
├── users-frontend/                   # Tenant & SaaS Next.js App Router frontend (:3000)
│   ├── next.config.mjs               # Dev rootCA.pem TLS patch, allowedDevOrigins, image formats
│   ├── public/assets/branding/       # Saferics logos & favicons
│   └── src/
│       ├── middleware.js             # Subdomain -> /workspace/[subdomain] rewrite
│       ├── app/                      # Landing, /register, /invite, /voice-invite, /workspace/[subdomain]
│       ├── modules/                  # chat (IndexedDB & Cache Storage), meeting (WebRTC/LiveKit), admin
│       └── shared/                   # API client (auto token refresh), SocketContext, UploadContext, styles
├── super-admin/                      # Platform Control Center Next.js app (:3002)
│   └── src/app/                      # Dashboard, companies, users, plans, billing, withdrawals, analytics
└── ssl/                              # Local mkcert certificates (rootCA.pem, localhost+4*.pem)
```

---

## Developer Quick Start

### Prerequisites

- **Node.js** `18+` (LTS `20+` recommended — required for `node --watch` and `node --test`).
- **PostgreSQL** `14+` running locally or remotely.
- **LiveKit Server** (for group meetings & voice channels — Windows binary included in `meeting/bin/livekit-server.exe` with `livekit.yaml`; on macOS/Linux, install `livekit-server` and pass the same config).
- **External Accounts** (for full `backend` functionality):
  - [Cloudinary](https://cloudinary.com/) (media & encrypted attachment storage)
  - [Razorpay](https://razorpay.com/) (INR checkout & wallet orders)
  - [Resend](https://resend.com/) (OTP, 2FA, and transactional emails)
- **mkcert** (optional, required for local HTTPS & `*.saferics.local` subdomain testing with WebRTC/LiveKit).

### Installation & Database Setup

1. **Install dependencies** in each service directory:

   ```bash
   cd backend && npm install
   cd ../meeting && npm install
   cd ../users-frontend && npm install
   cd ../super-admin && npm install
   ```

2. **Create `.env` files** from each service's `.env.example` (see [Environment Configuration](#environment-configuration) below). Ensure `JWT_SECRET` and `DATABASE_URL` match between `backend` and `meeting`.

3. **Database Initialization**:
   - Ensure your PostgreSQL server is running and `DATABASE_URL` points to your target database (e.g., `saferics`).
   - `backend/server.js` automatically runs `ensureDatabase()` on startup, which creates the database if missing and executes all `116` SQL migrations in `backend/src/database/migrations/` sequentially.

### Starting All Services

Run each service in its own terminal (from the repository root):

```bash
# 1. Main Backend API & Socket.IO (:5000)
cd backend && node --watch server.js

# 2. LiveKit SFU (:7880) — Windows example using bundled binary
cd meeting/bin && .\livekit-server.exe --config livekit.yaml

# 3. Meeting & Signaling Microservice (:5001)
cd meeting && npm run dev

# 4. Users Frontend (:3000) — use dev:https for local SSL/subdomains
cd users-frontend && npm run dev

# 5. Super Admin Portal (:3002)
cd super-admin && npm run dev
```

<details>
<summary><strong>Environment Configuration (All Services)</strong></summary>

> [!CAUTION]
> Never commit `.env` files or expose real secrets, database credentials, or `E2EE_MASTER_KEY` values.

#### `backend/.env`

| Variable | Required | Purpose & Safe Placeholder |
|---|:---:|---|
| `PORT` | Yes | HTTP/HTTPS port (`5000`) |
| `NODE_ENV` | No | `development` \| `production` \| `test` |
| `DATABASE_URL` | Yes | PostgreSQL URI (`postgresql://postgres:password@localhost:5432/saferics`) |
| `JWT_SECRET` | Yes | Secret for signing access JWTs (must match `meeting`) |
| `COOKIE_SECRET` | Yes | Secret for signed cookies & fallback key derivation |
| `JWT_EXPIRES_IN` | Yes | Access token TTL (`15m` or `7d`) |
| `E2EE_MASTER_KEY` | No | 32-byte hex/base64 key or passphrase for server-side AES-256-GCM encryption |
| `FRONTEND_URL` | Yes | Main frontend origin (`http://localhost:3000`) |
| `BACKEND_URL` | No | Public backend base URL (`http://localhost:5000`) |
| `BASE_DOMAIN` | Yes | Base domain for tenant subdomains (`saferics.local`) |
| `SUPER_ADMIN_URL` | No | Super Admin origin (`http://localhost:3002`) |
| `SUPER_ADMIN_USERNAME` / `SUPER_ADMIN_PASSWORD` | No | Super Admin login credentials |
| `CLOUDINARY_CLOUD_NAME` / `_API_KEY` / `_API_SECRET` | Yes | Cloudinary media & attachment storage |
| `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` | Yes | Razorpay order creation & HMAC verification |
| `RESEND_API_KEY` / `RESEND_FROM_EMAIL` | Yes | Resend email delivery |
| `ALLOWED_ORIGINS` | No | Comma-separated extra CORS origins |
| `SSL_KEY_PATH` / `SSL_CERT_PATH` | No | Custom TLS cert paths (auto-detects `../ssl/localhost+4*.pem` if unset) |
| `MIN_WORKSPACE_WALLET_BALANCE_PAISE` | No | Minimum wallet balance in paise (default `500000` = ₹5,000) |
| `MAX_CHAT_ATTACHMENT_BYTES` | No | Max attachment size in bytes (default `2147483648` = 2 GiB) |
| `MESSAGE_EDIT_WINDOW_MINUTES` / `_DELETE_WINDOW_MINUTES` | No | Edit (`10`) & delete (`15`) time windows |
| `ENABLE_PERF_BASELINE` | No | Enables `/api/v1/_perf-baseline` (`false`) |

#### `meeting/.env`

| Variable | Required | Purpose & Safe Placeholder |
|---|:---:|---|
| `NODE_ENV` | Yes | One of `development`, `test`, `staging`, `production` |
| `PORT` | No | Meeting service port (`5001`) |
| `DATABASE_URL` | Yes | Shared PostgreSQL URI (same DB as `backend`) |
| `JWT_SECRET` | Yes | Must match `backend` `JWT_SECRET` |
| `LIVEKIT_API_KEY` / `LIVEKIT_API_SECRET` | Yes | LiveKit API credentials (dev `livekit.yaml` uses `devkey` / `secret`) |
| `LIVEKIT_URL` | No | Internal LiveKit WebSocket URL (`ws://127.0.0.1:7880`) |
| `LIVEKIT_PUBLIC_URL` | No | Optional browser-facing `wss://` override |
| `LIVEKIT_PROXY_TARGET` | No | Optional HTTP target for `/rtc` proxy |
| `BASE_DOMAIN` | No | Tenant base domain (`saferics.local`) |
| `FRONTEND_URL` / `ALLOWED_ORIGINS` | No | Allowed CORS origins |
| `CALL_TIMEOUT_MS` / `OFFLINE_DISCONNECT_GRACE_MS` | No | Ring timeout (`60000`) & reconnect grace (`3000`) |
| `ICE_SERVERS` | No | JSON array of STUN/TURN servers |
| `SSL_KEY_PATH` / `SSL_CERT_PATH` | No | Custom TLS cert paths (auto-detects `../../ssl/localhost+4*.pem`) |

#### `users-frontend/.env.local` & `super-admin/.env.local`

| Variable | Service | Purpose & Safe Placeholder |
|---|---|---|
| `NEXT_PUBLIC_API_URL` | Both | Main backend API (`http://localhost:5000/api/v1`) |
| `NEXT_PUBLIC_SOCKET_URL` | Both | Main backend Socket.IO (`http://localhost:5000`) |
| `NEXT_PUBLIC_BASE_DOMAIN` | Both | Base domain for subdomain routing (`saferics.local`) |
| `NEXT_PUBLIC_MEETING_API_URL` | `users-frontend` | Meeting REST API (`http://localhost:5001/api/v1/meeting`) |
| `NEXT_PUBLIC_MEETING_SOCKET_URL` | `users-frontend` | Meeting Socket.IO (`http://localhost:5001`) |
| `NEXT_PUBLIC_RAZORPAY_KEY_ID` | `users-frontend` | Public Razorpay key ID |
| `INTERNAL_API_URL` | `users-frontend` | Optional SSR-only backend API URL |
| `NEXT_PUBLIC_MAX_UPLOAD_SIZE` | `users-frontend` | Max upload bytes (`2147483648`) |
| `PORT` | `super-admin` | Super Admin port (`3002`) |

</details>

<details>
<summary><strong>Local HTTPS & Multi-Tenant Subdomain Setup</strong></summary>

WebRTC screen sharing, `getUserMedia` on LAN IPs, and tenant subdomain cookies work best over HTTPS:

1. **SSL Certificates (`ssl/`)**:
   - `backend/server.js` and `meeting/src/server.js` automatically detect `ssl/localhost+4-key.pem` and `ssl/localhost+4.pem` when `SSL_KEY_PATH` / `SSL_CERT_PATH` are unset.
   - `users-frontend/next.config.mjs` automatically loads `ssl/rootCA.pem` (or `%LOCALAPPDATA%\mkcert\rootCA.pem`) in development so Next.js SSR `fetch()` trusts local `mkcert` certificates.
   - Start `users-frontend` with HTTPS via:
     ```bash
     cd users-frontend && npm run dev:https
     ```
2. **Local Subdomain Hosts**:
   Map your test tenant subdomains in your OS hosts file (`C:\Windows\System32\drivers\etc\hosts` on Windows, `/etc/hosts` on macOS/Linux):
   ```text
   127.0.0.1 saferics.local
   127.0.0.1 acme.saferics.local
   127.0.0.1 globex.saferics.local
   ```
   Update `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SOCKET_URL`, `NEXT_PUBLIC_MEETING_API_URL`, and `NEXT_PUBLIC_MEETING_SOCKET_URL` to use `https://` when running in HTTPS mode. Note that `meeting` proxies `/rtc/*` over port `5001` so LiveKit WebSocket connections work over `wss://` without mixed-content errors.

</details>

---

## API & Real-Time Architecture

<details>
<summary><strong>Main Backend REST Endpoints (<code>/api/v1/*</code>)</strong></summary>

| Route Group | Key Endpoints & Capabilities |
|---|---|
| **`/auth` & `/otp`** | Email OTP send/verify, username/email availability, signup, login, Email 2FA challenge/resend, token refresh, logout, forgot-password flow |
| **`/users`** | Profile, avatar, password change (OTP), theme & notification sound, 2FA enable/disable, active `user_sessions` list & remote logout, user/recipient search, account deletion |
| **`/company`** | Workspace settings & logo upload, account lifecycle (notice-period, restore, permanent delete), subscription renewal/plan-change/seat quotes, wallet top-up/AutoPay/withdrawals, workspace deletion |
| **`/payment` & `/subdomain`** | Public plan listing, Razorpay order creation & verification, 30-day trial registration, subdomain availability & SSR resolution |
| **`/chats` & `/chat-requests`** | Chat list, start chat, custom tabs, pin chats/messages, meeting & voice-channel invites, pending/sent/respond/cancel chat requests |
| **`/messages`** | Send, forward, edit, delete, reactions, Cloudinary upload signatures, encrypted attachment upload & authorized range-streamed download/view |
| **`/groups` & `/invite`** | Group CRUD, settings/reset, avatars, member roles, join requests, direct/public invite links (`/invite/:token`) |
| **`/employees`, `/clients`, `/tenant/notifications`** | Employee/client directories, onboarding request approval/rejection, tenant notification feed & unread counts |
| **`/super-admin/*`** | Super Admin auth, dashboard KPIs, workspaces, users, plans, coupons, billing/invoices, analytics, withdrawals, announcements, profile, notifications |

</details>

<details>
<summary><strong>Meeting Service REST & Socket.IO Events (<code>:5001</code>)</strong></summary>

- **REST (`/api/v1/meeting/*`, JWT-protected)**:
  - **1-on-1 Calls**: `POST /calls/initiate`, `/calls/accept`, `/calls/reject`, `/calls/end`, `GET /calls/active`, `/calls/active-participants`, `/calls/history`, `DELETE /calls/history`, `GET /ice-servers`
  - **Group Meetings**: `POST /group/initiate`, `/group/invite`, `/group/token`, `/group/join-by-code`, `GET /group/:roomId/participants`
  - **Voice Channels**: `GET /voice-channels/groups/:groupId`, `POST /voice-channels`, `PATCH /voice-channels/:channelId/settings`, `POST /voice-channels/:channelId/settings/reset`, `DELETE /voice-channels/:channelId`, `POST /voice-channels/:channelId/token`, `GET /voice-channels/:channelId/participants`, `POST /voice-channels/:channelId/kick`, `POST /voice-channels/:channelId/mute`
- **Socket.IO Rooms & Events**:
  - **Main Backend (`:5000`)**: Presence (`presence:initial`, `presence:update`, `presence:visibility`), typing (`typing:start`, `typing:stop`), 1-on-1 & group delivery/read receipts, group/channel membership, notifications, billing/usage updates, and `session:revoked`.
  - **Meeting Service (`:5001`)**: 1-on-1 WebRTC signaling (`meeting:signal_offer`, `meeting:signal_answer`, `meeting:ice_candidate`), group invitations & waiting room admission, host moderation (`mute_all`, `stop_all_cameras`, `remove_participant`, `set_cohost`, `transfer_host`), in-meeting chat/hands/reactions, and persistent voice channel state (`voice_channel:*`).
  - **PostgreSQL `LISTEN/NOTIFY`**: Cross-process synchronization for `session_revoked`, `notification_created`, and `voice_channel_access_changed`.

</details>

---

## Performance, Caching & Testing

### Implemented Optimizations

- **Attachment Memory & Streaming Optimization (`backend`)**:
  - **Disk-Backed Uploads**: `multer.diskStorage` writes chat attachments (up to `2 GiB`) to `os.tmpdir()/saferics-uploads`, avoiding full-file in-memory Multer buffers on upload.
  - **Streaming Encryption**: `encryptFileStreamToTemp` stream-encrypts files on disk using `AES-256-GCM` + wrapped DEK with `64 KB` `highWaterMark` streams.
  - **Bounded Chunk Downloads & Deduplication**: Encrypted attachments over `8 MB` are chunked on Cloudinary and fetched via `downloadChunksBounded` (bounded concurrency, client-abort cancellation) with `inFlightDecrypts` deduplicating concurrent decryptions.
  - **Bounded Decrypted Cache & Range Validation**: `DecryptedAttachmentCache` enforces a `25`-entry, `64 MB` total (`16 MB` max item, `5 min` TTL) LRU budget, while `parseByteRange` validates HTTP `Range` headers (`206 Partial Content` / `416 Range Not Satisfiable`).
  - **Temp-File Cleanup**: `safeUnlink` in `finally` blocks cleans up raw and encrypted temp files on success, failure, or client abort.
  - **Known Limitation**: `viewAttachment` still buffers the full decrypted payload in memory before slicing HTTP `Range` responses (large-file downloads are not yet end-to-end streaming), and `backend/tests/attachmentMemory.test.js` validates local/mocked behavior rather than live Cloudinary integration.
- **Backend Caches & Performance Baseline**:
  - `superAdminCache` provides a TTL + tag-invalidated in-memory cache (`500` entries max) for Super Admin dashboards and analytics.
  - Opt-in `AsyncLocalStorage` + `monitorEventLoopDelay` instrumentation (`ENABLE_PERF_BASELINE=true` → `GET /api/v1/_perf-baseline`) tracks per-route `p50`/`p95`/`p99` latencies, DB query counts/durations, and slow queries (`>= 50ms`) for local/controlled baselining (not production capacity benchmarks).
- **Frontend Browser Caching (`users-frontend`)**:
  - **Two-tier Chat Cache**: Bounded in-memory `Map` (`50` conversations) backed by tenant/user-scoped **IndexedDB** (`saferics-chat-cache`) with LRU eviction.
  - **Layered Media Cache**: In-memory `ObjectURL` LRU (`150` images, `30` videos/docs) + **Cache Storage API** (`saferics-media-v2`) with token-free internal cache keys.
  - **Upload Metadata Persistence**: IndexedDB (`saferics_uploads`) tracks upload queue state across refreshes.

### Running Tests

Tests use the built-in Node.js test runner (`node:test` and `node:assert/strict`):

```bash
# Backend unit & integration tests (13 tests: auth middleware + attachment memory/streaming)
cd backend && node --test tests/*.test.js

# Meeting service tests (session validation & Socket.IO revocation)
cd meeting && npm test

# Users Frontend utility tests (participant pagination)
cd users-frontend && node --test src/modules/meeting/utils/participantPagination.test.mjs
```

> [!NOTE]
> `backend/package.json` still has the default `"test"` placeholder script; run `node --test tests/*.test.js` directly in `backend/`.

---

## Performance & Scalability Roadmap

> [!NOTE]
> Items marked **Planned** or **Under Evaluation** below are **not yet implemented** in the current codebase. Technologies such as Redis, BullMQ, Nginx, Docker, Kubernetes, Prometheus, and Grafana are evaluated candidates rather than active dependencies.

### Roadmap Status Overview

| Area | Current Status | Next Objective |
|---|---|---|
| **Authentication Safety** | Implemented (Unit-Tested; `sid`-scoped) | Retire legacy `sid`-less tokens & add live integration tests |
| **Attachment Memory** | Implemented (Unit-Tested; buffered decrypt) | True streaming decryption & live Cloudinary integration validation |
| **Performance Baseline** | Implemented (Opt-in `_perf-baseline`) | Controlled load testing & remove request duplication |
| **Frontend & Dashboard Loading** | Partially Implemented (IndexedDB / Cache API) | Critical-first loading, request deduplication & list virtualization |
| **Backend API & Auth Queries** | Planned | Consolidate repeated `authenticateToken` DB reads & trim payloads |
| **PostgreSQL Optimization** | Planned | Composite/partial index evaluation, keyset pagination & N+1 reduction |
| **Redis & Distributed Caching** | Under Evaluation (Not Implemented) | Tenant-isolated metadata caching, rate limiting & Socket.IO adapter |
| **Background Job Processing** | Partially Implemented (Hourly `setInterval`) | Durable retryable queue (e.g., BullMQ candidate) for emails & fan-out |
| **Load Balancing & Scaling** | Planned (Single-Instance Today) | Multi-instance readiness, WebSocket routing & graceful shutdown |
| **Observability & Monitoring** | Partially Implemented (Local Baseline) | Centralized metrics, error tracking & regression benchmarks |

### Security Hardening Roadmap

- **Session & Token Hardening**: Retire or migrate legacy JWTs lacking a `sid` claim so all requests undergo `user_sessions` revocation checks; add end-to-end integration tests for cross-service revocation across `backend` and `meeting`.
- **Auth Query Consolidation**: Reduce per-request database round-trips in `authenticateToken` (currently multiple sequential queries across `users`, `user_sessions`, `companies`, `subscriptions`, `gracePeriod`, and `dailyUsage`) without weakening live revocation or tenant-status checks.
- **Cache & Multi-Instance Security**: Enforce strict tenant-isolated cache keys, authorization-aware caching, and fail-safe degradation during database or future cache outages.
- **Operational & Media Security**: Harden large-file delivery against resource exhaustion, secure background task execution, expand `audit_logs` coverage, and formalize dependency, configuration, and encryption architecture reviews.

### Infrastructure & Optimization Tracks

<details>
<summary><strong>A. Frontend Performance Optimization (<code>users-frontend</code> & <code>super-admin</code>)</strong></summary>

- **Dashboard & Route Loading**: Eliminate unnecessary sequential API calls on dashboard initialization, deduplicate repeated requests, prioritize critical-first data loading, and defer nonessential fetches.
- **Rendering & State**: Split heavy React contexts to reduce unnecessary re-renders, apply route/component lazy loading and code splitting, and virtualize long chat message lists.
- **Media & Caching**: Improve image/video lazy loading and refine browser cache invalidation on top of the existing `saferics-chat-cache` and `saferics-media-v2` layers.

</details>

<details>
<summary><strong>B. Backend API Optimization (<code>backend</code> & <code>meeting</code>)</strong></summary>

- **Middleware & Auth Path**: Consolidate safe database reads in `authenticateToken` and optimize middleware execution on high-frequency chat and presence routes.
- **Payloads & Concurrency**: Trim oversized API response payloads, deduplicate concurrent identical reads, bound external API calls, batch notification processing, and reduce nonessential synchronous writes (e.g., `recordDailyActiveUsage` / `last_activity_at`).
- **Latency Tracking**: Monitor per-route latency and error rates continuously.

</details>

<details>
<summary><strong>C. PostgreSQL Performance</strong></summary>

- **Indexing & Queries**: Evaluate composite and partial indexes on high-traffic chat, message, notification, and session tables (not yet created); eliminate N+1 query patterns.
- **Pagination & Fan-Out**: Adopt keyset pagination for message history and chat list retrieval, optimize group message fan-out and subscription/wallet queries, and enable slow-query analysis alongside safe transactional boundaries.

</details>

<details>
<summary><strong>D. Redis & Distributed Caching <em>(Planned / Under Evaluation)</em></strong></summary>

- **Candidate Use Cases**: Workspace, safe profile, and subscription metadata caching; notification unread-count caching; selected dashboard response caching; distributed rate limiting; ephemeral presence sync; `@socket.io/redis-adapter`; and session cache acceleration backed by authoritative revocation checks.
- **Design Requirements**: Strict tenant-isolated cache keys, explicit TTLs and invalidation hooks, security-aware fallback when Redis is unavailable, and memory/eviction monitoring.

</details>

<details>
<summary><strong>E. Background Job Processing <em>(Planned)</em></strong></summary>

- **Async Offloading**: Move noncritical email delivery (Resend), notification fan-out, and scheduled cleanup operations out of request paths into durable, idempotent, retryable background jobs.
- **Queue Evaluation**: Evaluate durable queue systems (such as **BullMQ** as a candidate) with dead-letter handling, queue monitoring, and multi-instance scheduler coordination to replace single-process `setInterval` loops (`billingScheduler.js`).

</details>

<details>
<summary><strong>F. Load Balancing & Horizontal Scaling <em>(Planned)</em></strong></summary>

- **Multi-Instance Readiness**: Prepare `backend` and `meeting` for horizontal scaling behind a WebSocket-aware reverse proxy/load balancer with shared Socket.IO coordination, distributed rate limiting, and shared session revocation.
- **Lifecycle & Pools**: Implement graceful shutdown, connection draining, health/readiness probes, scaled PostgreSQL connection pooling, and leader-elected/distributed cron scheduling.

</details>

<details>
<summary><strong>G. Real-Time Communication Optimization</strong></summary>

- **Socket.IO Efficiency**: Reduce redundant presence broadcasts, optimize listener lifecycles, prevent duplicate socket connections, and stabilize reconnection/participant sync under high concurrency.
- **Media Separation**: Keep application signaling (`backend` `:5000` & `meeting` `:5001`) decoupled from LiveKit SFU media routing (`:7880`), optimizing active-speaker and voice-channel state updates.

</details>

<details>
<summary><strong>H. Media & Storage Optimization</strong></summary>

- **True Streaming Decryption**: Evolve `viewAttachment` beyond full-buffer decryption so large encrypted downloads and HTTP `Range` requests stream end-to-end with minimal RAM.
- **Delivery & Cleanup**: Evaluate CDN/object-storage options (e.g., S3-compatible storage), enforce upload/download concurrency limits, ensure reliable temp-file cleanup, and add live Cloudinary integration tests.

</details>

<details>
<summary><strong>I. Observability & Monitoring</strong></summary>

- **Metrics & Tracing**: Expand beyond the local opt-in `_perf-baseline` (`p50`/`p95`/`p99` route latency, DB query stats, `monitorEventLoopDelay`) to track CPU/RAM, WebSocket connection counts, cache hit/miss ratios, error rates, and request tracing.
- **Verification**: Run controlled load tests and regression benchmarks in staging/production-like environments before scaling rollouts.

</details>

---

## Troubleshooting & FAQ

<details>
<summary><strong>Common Development Issues & Solutions</strong></summary>

1. **Next.js SSR fails with `UNABLE_TO_VERIFY_LEAF_SIGNATURE` against local HTTPS backend**
   - Ensure `ssl/rootCA.pem` (or your `mkcert` root CA) exists. `users-frontend/next.config.mjs` automatically patches `tls.createSecureContext` in development to trust `../ssl/rootCA.pem`. You can also set `NODE_EXTRA_CA_CERTS` in your environment.
2. **LiveKit group meetings or voice channels fail to connect over HTTPS**
   - Verify `livekit-server` is running on port `7880` (`meeting/bin/livekit.yaml`) and that `meeting` (`:5001`) is running. In HTTPS mode, `meeting` proxies `/rtc/*` HTTP and WebSocket upgrades to LiveKit on port `5001` to avoid mixed-content blocks.
3. **API requests return `402` (`SUBSCRIPTION_EXPIRED`, `EXTRA_SEAT_BILLING_OVERDUE`, or `MINIMUM_WALLET_BALANCE_REQUIRED`)**
   - `authenticateToken` enforces active subscription, minimum wallet balance, and extra-seat billing gates. Check workspace billing in the Admin portal (`company_settings`), or use `SIMULATED_DATE` / `POST /api/v1/company/usage-billing/dev-trigger-settlement` in non-production environments.
4. **`meeting` service rejects connections or `backend` & `meeting` sessions mismatch**
   - Both services share the same PostgreSQL `DATABASE_URL` and `JWT_SECRET`. Ensure both `.env` files use identical values.
5. **Running `npm test` in `backend/` exits with `Error: no test specified`**
   - Run `node --test tests/*.test.js` inside `backend/` instead of `npm test`.

</details>

---

<div align="center">

**SAFERICS** — Enterprise Workplace Communication Platform

*Built by Krish Modh*

[↑ Back to top](#saferics)

</div>
