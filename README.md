<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="users-frontend/public/assets/branding/logo-light.png" />
    <source media="(prefers-color-scheme: light)" srcset="users-frontend/public/assets/branding/logo-dark.png" />
    <img alt="Saferics Logo" src="users-frontend/public/assets/branding/logo.png" width="180" />
  </picture>

  <h1>Saferics</h1>
  <p><strong>Multi-Tenant Business Communication &amp; White-Label Workspace Platform</strong></p>
  <p>
    Isolated subdomain workspaces, real-time 1-on-1 and group messaging, WebRTC &amp; LiveKit voice/video calling, persistent voice channels, usage-based SaaS billing, and a dedicated Super Admin control center.
  </p>

  <p>
    <img src="https://img.shields.io/badge/Next.js-15.5-000000?style=flat-square&logo=next.js" alt="Next.js 15.5" />
    <img src="https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react" alt="React 19" />
    <img src="https://img.shields.io/badge/Express-5.2-303030?style=flat-square&logo=express" alt="Express 5.2" />
    <img src="https://img.shields.io/badge/PostgreSQL-14+-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 14+" />
    <img src="https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socket.io" alt="Socket.IO 4.8" />
    <img src="https://img.shields.io/badge/LiveKit-SFU-5C4EE5?style=flat-square" alt="LiveKit SFU" />
    <img src="https://img.shields.io/badge/License-ISC-blue?style=flat-square" alt="ISC License" />
  </p>
</div>

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Problem Statement & Solution](#problem-statement--solution)
3. [Complete Feature Showcase](#complete-feature-showcase)
   - [Real-Time Communication](#real-time-communication)
   - [Voice, Video & Persistent Channels](#voice-video--persistent-channels)
   - [Workspace & SaaS Billing Management](#workspace--saas-billing-management)
   - [Super Admin Control Center](#super-admin-control-center)
4. [Visual Product Showcase](#visual-product-showcase)
5. [System Architecture](#system-architecture)
   - [Local & Service Architecture](#local--service-architecture)
   - [Planned Production Infrastructure](#planned-production-infrastructure)
6. [Technology Stack](#technology-stack)
7. [Repository Structure](#repository-structure)
8. [Database Schema & Migrations](#database-schema--migrations)
9. [API Architecture & Endpoints](#api-architecture--endpoints)
10. [Roles & Permissions](#roles--permissions)
11. [Security Overview](#security-overview)
12. [Getting Started](#getting-started)
13. [Project Status & Roadmap](#project-status--roadmap)
14. [Contributing & Development Standards](#contributing--development-standards)
15. [License & Credits](#license--credits)

---

## Project Overview

**Saferics** is a multi-tenant workplace communication and collaboration platform built for organizations that need sovereign, subdomain-isolated workspaces for internal teams and external clients.

Each organization operates on its own dedicated subdomain (for example, `acme.saferics.local`), keeping user identities, conversations, groups, voice channels, notifications, branding, and financial ledgers strictly scoped to that tenant. Alongside real-time chat and WebRTC/LiveKit calling, Saferics includes an automated SaaS billing engine with prepaid workspace wallets, a 10-free-seat policy, daily active seat usage tracking, monthly settlements, and a separate platform-wide Super Admin portal.

### Who It Is Built For

* **Growing Organizations & Agencies:** Separate internal employees and external clients inside one branded workspace with role-based permissions.
* **White-Label & Multi-Tenant Operators:** Provision isolated workspaces per customer with custom logos, logo shapes, and subdomain routing.
* **Engineering & Product Reviewers:** Inspect a decoupled service architecture spanning two Next.js frontends (`users-frontend`, `super-admin`), two Node.js backends (`backend`, `meeting`), a LiveKit SFU media server, and 113 PostgreSQL SQL migrations.

---

## Problem Statement & Solution

| Challenge | How Saferics Addresses It |
| :--- | :--- |
| **Cross-Tenant Namespace Leaks** | Dynamic subdomain routing (`[subdomain].saferics.local`), tenant-scoped user uniqueness indexes (`tenant_id`), and tenant-isolated Socket.IO rooms. |
| **Rigid Upfront Per-Seat Pricing** | First 10 active seats (ordered by `created_at ASC`) are free; members ranked 11+ incur daily active usage billed from a prepaid workspace wallet on the 1st of each month. |
| **Backend Memory Bottlenecks on Media** | Cryptographically signed direct-to-Cloudinary upload parameters let clients upload attachments (up to 2 GiB) without streaming file bytes through Express RAM. |
| **Coupled Real-Time Media Signaling** | Calling, group meetings, and persistent voice channels run in an independent `meeting/` microservice backed by Socket.IO and a LiveKit SFU (`livekit-server`). |

---

## Complete Feature Showcase

### Real-Time Communication

* **1-on-1 Direct Messaging:** Bi-directional Socket.IO delivery with `sent`, `delivered`, and `read` receipt lifecycles, message editing (configurable window, default 10 min), and deletion ("Delete for Me" or "Delete for Everyone" within 15 min).
* **Group Conversations:** Private and public groups, role hierarchy (`owner`, `admin`/`co-admin`, `member`), group avatars, shareable public invite tokens (`/invite/[token]`), and join-request approval queues.
* **Rich Message Interactions:** Inline reply previews, `@mentions`, emoji reactions, message forwarding, conversation message pinning (`pinned_messages`), and in-conversation search.
* **Media & Attachment Pipeline:** Signed direct uploads for images, videos (custom HTML5 player), audio/voice notes, PDFs, and documents up to 2 GiB, paired with fullscreen image and media viewers.
* **Presence & Notifications:** Tab-visibility-aware online/last-seen tracking (`presence:visibility`), typing indicators, sound-configurable notification bells, and browser/toast alerts.
* **Responsive Workspace UI:** Supports desktop 3-column resizable panels, foldable/tablet overlay drawers, and single-view mobile navigation (`Chat List → Active Chat → Info / Voice Channels`).

### Voice, Video & Persistent Channels

* **1-on-1 Voice & Video Calls:** Direct WebRTC peer-to-peer calling with ring/accept/reject/end lifecycle, incoming/missed call banners, offline-user notices, and STUN/TURN ICE server configuration.
* **Group Meetings:** Multi-participant LiveKit SFU video/audio meetings with join-by-code support (`meetingCode`), participant invitations, waiting/ending screens, screen sharing, and floating minimized call windows.
* **Persistent Group Voice Channels:** Discord-style voice channels inside group chats with real-time participant cards, speaking indicators, camera & screen-share (with audio), participant pinning/pagination, channel text chat, per-channel permissions/settings, invite links (`/voice-invite/[token]`), and host/admin moderation (`kick`, `mute`).
* **Call History & Directory:** Dedicated Calls section (`CallsDirectoryLayout`) with call logs, active participant inspection, and quick-dial contacts.

### Workspace & SaaS Billing Management

* **White-Label Branding:** Customizable workspace name, company logo, and logo shape (`square`, `rounded_square`, `circle`, `rectangle`), reflected across headers and transactional emails.
* **Employee & Client Directories:** Separate directories for employees and clients with live online/offline counters, search, and connection management.
* **Prepaid Wallet & Razorpay Integration:** Wallet balances stored in paise (`workspace_wallets`), Razorpay top-up orders with HMAC-SHA256 verification, AutoPay toggle, pro-rated extra seat quotes/orders, and bank withdrawal requests protected by email OTP.
* **Automated Billing Scheduler:** Hourly grace-period sweepers and 1st-of-month (`00:00 IST`) usage settlements (`monthly_usage_settlements`), plus blocked-workspace recovery screens for expired subscriptions, overdue extra seats, or minimum balance thresholds.
* **Account Lifecycle:** Notice-period staging, workspace/account restoration, and permanent soft/hard deletion with dependency cleanup.

### Super Admin Control Center

Implemented as a standalone Next.js application (`super-admin/` on port `3002`) backed by `/api/v1/super-admin/*`:

* **Platform Monitoring:** Executive dashboard, platform health checks (`/platform-health`), analytics (`/analytics`), and audit logs (`/audit-logs`).
* **Tenant & User Governance:** Workspace directory and status controls (`/companies`), platform-wide user management (`/users`), and subscription oversight (`/subscriptions`).
* **Monetization & Payouts:** Subscription plan management (`/plans`), coupons & promotional offers (`/offers`), billing logs (`/billing`), and workspace wallet withdrawal approvals (`/withdrawals`).
* **Communications:** Platform-wide announcements (`/announcements`) and Super Admin notifications/profile management (`/notifications`, `/profile`).

---

## Visual Product Showcase

<div align="center">
  <img src="users-frontend/public/images/hero-illustration.png" alt="Saferics Platform Illustration" width="720" />
</div>

> **Screenshot Slots:** Captured UI screenshots are not committed to the repository yet. Once captured in `docs/screenshots/`, they can be dropped into the layout below:

| View | Light Theme | Dark Theme |
| :--- | :--- | :--- |
| **Landing & Onboarding** | *Pending capture* | *Pending capture* |
| **Workspace Chat & Groups** | *Pending capture* | *Pending capture* |
| **Voice Channels & Meetings** | *Pending capture* | *Pending capture* |
| **Super Admin Control Center** | *Pending capture* | *Pending capture* |

---

## System Architecture

### Local & Service Architecture

```mermaid
flowchart TD
    subgraph Frontends["Frontend Applications"]
        UsersFE["users-frontend (Next.js 15 :3000)<br/>Landing, Auth, Chat, Calls, Voice Channels, Admin"]
        SuperAdminFE["super-admin (Next.js 15 :3002)<br/>Platform Control Center"]
    end

    subgraph Backends["Backend Microservices"]
        MainAPI["backend (Express 5 :5000)<br/>Auth, Tenants, Chat, Billing, Cron, Socket.IO"]
        MeetingAPI["meeting (Express 4 :5001)<br/>WebRTC Signaling, Call History, Voice Channels, Socket.IO"]
        LiveKit["LiveKit SFU (:7880)<br/>Group Media & Voice Channel Routing"]
    end

    subgraph DataAndExternal["Data & External Integrations"]
        PG[(PostgreSQL 14+)]
        Cloudinary[(Cloudinary Media Storage)]
        Razorpay[(Razorpay Payments)]
        Resend[(Resend Email API)]
    end

    UsersFE -->|REST /api/v1 & WebSockets| MainAPI
    UsersFE -->|REST /api/v1/meeting & WebSockets| MeetingAPI
    UsersFE <-->|WebRTC Media Tracks| LiveKit
    SuperAdminFE -->|REST /api/v1/super-admin| MainAPI

    MainAPI --> PG
    MeetingAPI --> PG
    MeetingAPI -->|Room & Token API| LiveKit

    MainAPI -->|Signed Upload Params| Cloudinary
    UsersFE -->|Direct Signed Upload| Cloudinary
    MainAPI -->|Orders & HMAC Verification| Razorpay
    MainAPI -->|OTP & Billing Emails| Resend
```

### Planned Production Infrastructure

* **Frontend Hosting (Vercel):** Edge delivery for `users-frontend` and `super-admin` with wildcard subdomain routing.
* **Core Backend (DigitalOcean App Platform):** Hosts the Express 5 REST API, Socket.IO chat/presence gateway, and billing scheduler.
* **Calling & SFU (DigitalOcean VPS):** Dedicated compute node for the `meeting/` signaling service and LiveKit SFU media server.
* **Object Storage (DigitalOcean Spaces):** Planned production replacement for Cloudinary for chat attachments, media, and avatars (Cloudinary is currently used in the active codebase).

---

## Technology Stack

| Technology | Purpose | Relevant Application |
| :--- | :--- | :--- |
| **Next.js `^15.5.19` / React `^19.2.7`** | App Router SSR/CSR UI & CSS Modules | `users-frontend`, `super-admin` |
| **Express `^5.2.1` / `^4.19.2`** | REST API servers & middleware pipelines | `backend` (`5.2`), `meeting` (`4.19`) |
| **PostgreSQL (`pg` `^8.21.0` / `^8.11.5`)** | Relational multi-tenant database & migrations | `backend`, `meeting`, `super-admin` |
| **Socket.IO `^4.8.3` / `^4.7.5`** | Real-time messaging, presence, and call signaling | `backend`, `meeting`, `users-frontend`, `super-admin` |
| **LiveKit (`livekit-client` `^2.24.0`, `livekit-server-sdk` `^2.19.3`)** | SFU audio/video/screen-share rooms & voice channels | `meeting`, `users-frontend` |
| **Axios `^1.18.0` / `^1.17.0`** | HTTP client with subdomain & auth interceptors | `users-frontend`, `backend` |
| **Cloudinary `^2.10.0` & Multer `^2.1.1`** | Signed direct media uploads & avatar handling | `backend` |
| **Razorpay `^2.9.6`** | Wallet top-ups, seat orders & HMAC verification | `backend`, `users-frontend` |
| **Resend `^6.12.4`** | Transactional OTP, invitation & billing emails | `backend` |
| **Security Middleware (`helmet`, `cors`, `hpp`, `express-rate-limit`, `express-xss-sanitizer`, `bcrypt`, `jsonwebtoken`)** | Request sanitization, rate limits, hashing & JWT | `backend`, `meeting` |

---

## Repository Structure

```text
saferics/
├── backend/                              # Main Express 5 REST API & Socket.IO Server (:5000)
│   ├── server.js                         # App bootstrap, DB init, migrations & billing cron
│   ├── run-migration.js                  # Standalone migration runner
│   ├── .env.example                      # Backend environment template
│   └── src/
│       ├── config/                       # Env validation, PostgreSQL pool, Cloudinary
│       ├── database/migrations/          # 113 SQL migrations (001 through 111+)
│       ├── modules/
│       │   ├── saas/                     # Companies, plans, coupons, wallet, Razorpay, super-admin APIs
│       │   └── tenant/                   # Auth, OTP, chats, messages, groups, employees, clients, notifications
│       ├── routes/                       # Central /api/v1 router & email preview routes
│       └── shared/                       # Middleware, Socket.IO gateway, email templates, billing scheduler
│
├── meeting/                              # Independent Calling & Voice Channel Service (:5001)
│   ├── bin/                              # Local LiveKit server binary & livekit.yaml
│   ├── .env.example                      # Meeting & LiveKit environment template
│   └── src/
│       ├── controllers/                  # 1-on-1 calls, group meetings, persistent voice channels
│       ├── routes/meeting.routes.js      # /api/v1/meeting endpoints
│       ├── services/                     # LiveKit token/room service & call lifecycle
│       └── socket/                       # Dedicated meeting:* & voice_channel:* Socket.IO handlers
│
├── users-frontend/                       # Tenant & Public Next.js 15 Frontend (:3000)
│   ├── .env.example                      # Frontend environment template
│   ├── public/assets/branding/           # Saferics logos & favicons
│   └── src/
│       ├── app/                          # App Router pages (/, /register, /invite, /voice-invite, /workspace/[subdomain]/*)
│       ├── contexts/                     # ThemeContext (dark/light), UserContext
│       ├── modules/                      # calls, chat, clients, employees, groups, meeting, saas, tenant
│       └── shared/                       # SocketContext, UploadContext, Avatar, Skeletons, Toasts
│
├── super-admin/                          # Platform Super Admin Next.js 15 Portal (:3002)
│   ├── .env.example                      # Super Admin environment template
│   └── src/app/                          # Analytics, announcements, audit-logs, billing, companies, offers, plans, health, users, withdrawals
│
├── e2ee-recovery/                        # Local-only E2EE Recovery Mock UI (:3005 — UI prototype only)
└── ssl/                                  # Local HTTPS certificates for multi-device LAN testing
```

---

## Database Schema & Migrations

PostgreSQL migrations in `backend/src/database/migrations/` (`001_create_roles.sql` through `111_add_workspace_logo_shape.sql` and companion scripts, 113 files total) initialize automatically on backend boot.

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
    GROUPS ||--o{ VOICE_CHANNELS : "hosts"
    MESSAGES ||--o{ GROUP_MESSAGE_RECEIPTS : "tracks"
    WORKSPACE_WALLETS ||--o{ WALLET_TRANSACTIONS : "records"
    COMPANIES ||--o{ DAILY_USER_USAGE : "incurs"
    COMPANIES ||--o{ MONTHLY_USAGE_SETTLEMENTS : "bills"
```

---

## API Architecture & Endpoints

* **Main Backend (`/api/v1`):**
  * **Public & Onboarding:** `/otp/*`, `/company/create`, `/subdomain/check`, `/payment/plans`, `/policy/*`
  * **Tenant Auth:** `/auth/login`, `/auth/signup`, `/auth/check-username`, `/auth/check-email`, `/auth/forgot-password/*`
  * **Messaging & Groups:** `/chats/*`, `/messages/*`, `/groups/*`, `/invite/*`, `/chat-requests/*`, `/tenant/notifications/*`
  * **Directory & Billing:** `/employees/*`, `/clients/*`, `/users/*`, `/company/wallet/*`, `/company/seats/*`
  * **Super Admin:** `/super-admin/auth`, `/dashboard`, `/workspaces`, `/users`, `/plans`, `/coupons`, `/billing`, `/analytics`, `/withdrawals`, `/announcements`, `/profile`, `/notifications`
* **Meeting Service (`/api/v1/meeting`):**
  * **1-on-1 Calls:** `POST /calls/initiate`, `/calls/accept`, `/calls/reject`, `/calls/end`, `GET /calls/active`, `GET /calls/history`, `DELETE /calls/history`
  * **Group Meetings:** `POST /group/initiate`, `/group/invite`, `/group/token`, `/group/join-by-code`, `GET /group/:roomId/participants`
  * **Voice Channels:** `GET /voice-channels/groups/:groupId`, `POST /voice-channels`, `PATCH /voice-channels/:channelId/settings`, `POST /voice-channels/:channelId/settings/reset`, `DELETE /voice-channels/:channelId`, `POST /voice-channels/:channelId/token`, `GET /voice-channels/:channelId/participants`, `POST /voice-channels/:channelId/kick`, `/mute`
  * **WebRTC Config:** `GET /ice-servers`

---

## Roles & Permissions

### Workspace-Level Roles

| Capability | Primary Admin (Owner) | Admin | Employee | Client |
| :--- | :---: | :---: | :---: | :---: |
| Access Workspace Portal | Yes | Yes | Yes | Restricted |
| Workspace Branding, Settings & Seat Purchases | Yes | Yes | No | No |
| Wallet Withdrawals & Workspace Deletion | Yes | No | No | No |
| Create Groups & Manage Voice Channels | Yes | Yes | Group-setting dependent | Group-setting dependent |
| Group Moderation (Roles, Requests, Kick/Mute) | Yes | Yes | If Group Owner/Admin/Co-Admin | No |
| 1-on-1 Chat, Calls & Group Meetings | Yes | Yes | Yes | Connected/Allowed Only |

### Platform-Level Role

* **Super Admin (`super-admin/`):** Operates outside tenant workspaces with dedicated server credentials (`SUPER_ADMIN_USERNAME` / `SUPER_ADMIN_PASSWORD`) to monitor platform health, manage workspaces, plans, coupons, billing ledgers, announcements, and withdrawal approvals.

---

## Security Overview

* **Tenant Isolation:** Subdomain validation paired with tenant-scoped database queries, `idx_users_tenant_email` / `idx_users_tenant_username` uniqueness, and tenant-scoped Socket.IO rooms.
* **Request & Input Hardening:** `helmet` security headers, dynamic `BASE_DOMAIN` CORS regex validation, `hpp` parameter-pollution protection, `express-xss-sanitizer` / `sanitize-html` input sanitization, and tiered `express-rate-limit` rules across auth, OTP, chat, and admin routes.
* **Authentication & Verification:** Passwords hashed with `bcrypt`; stateless JWTs verified on HTTP and Socket.IO handshakes; 6-digit Resend email OTPs for registration, password reset, and wallet withdrawals.
* **Payment Integrity:** Razorpay order verification and callbacks validate HMAC-SHA256 signatures server-side before crediting wallet balances.
* **Encryption Scope Note:** Transport uses HTTPS/WSS when SSL certificates are configured, and media uploads use signed parameters. Client-side end-to-end message encryption (E2EE) is **not yet active**—`e2ee-recovery/` is currently a local mock UI prototype, and `E2EE_MASTER_KEY` is reserved in configuration for future implementation.

---

## Getting Started

### Prerequisites

* **Node.js** `18.17+` or `20+` and **npm** `9+`
* **PostgreSQL** `14+`
* **LiveKit Server** (`meeting/bin/livekit-server.exe` on Windows or system `livekit-server`) for group meetings and voice channels
* Accounts/keys for **Cloudinary**, **Resend**, and **Razorpay** (test mode)

### 1. Configure Local Subdomains (`hosts` file)

Add local loopback entries in `C:\Windows\System32\drivers\etc\hosts` (Windows) or `/etc/hosts` (macOS/Linux):

```text
127.0.0.1   saferics.local
127.0.0.1   app.saferics.local
127.0.0.1   acme.saferics.local
```

### 2. Environment Configuration

Copy each `.env.example` to `.env` (or `.env.local` for Next.js) and fill in placeholder values—never commit real secrets:

* **Main Backend (`backend/.env`):** `PORT=5000`, `DATABASE_URL`, `JWT_SECRET`, `COOKIE_SECRET`, `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `CLOUDINARY_*`, `RAZORPAY_*`, `BASE_DOMAIN=saferics.local`, `FRONTEND_URL=http://localhost:3000`, `SUPER_ADMIN_URL=http://localhost:3002`, `SUPER_ADMIN_USERNAME`, `SUPER_ADMIN_PASSWORD`.
* **Meeting Service (`meeting/.env`):** `PORT=5001`, `NODE_ENV=development`, `DATABASE_URL`, `JWT_SECRET` (must match `backend`), `BASE_DOMAIN=saferics.local`, `LIVEKIT_URL=ws://127.0.0.1:7880`, `LIVEKIT_API_KEY`, `LIVEKIT_API_SECRET`.
* **Users Frontend (`users-frontend/.env.local`):** `NEXT_PUBLIC_BASE_DOMAIN=saferics.local`, `NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1`, `NEXT_PUBLIC_SOCKET_URL=http://localhost:5000`, `NEXT_PUBLIC_MEETING_API_URL=http://localhost:5001/api/v1/meeting`, `NEXT_PUBLIC_MEETING_SOCKET_URL=http://localhost:5001`, `NEXT_PUBLIC_RAZORPAY_KEY_ID`.
* **Super Admin (`super-admin/.env.local`):** `PORT=3002`, `NEXT_PUBLIC_API_URL=http://localhost:5000/api/v1`, `NEXT_PUBLIC_SOCKET_URL=http://localhost:5000`, `NEXT_PUBLIC_BASE_DOMAIN=saferics.local`.

### 3. Install & Start Services

```bash
# 1. Main Backend (:5000) — automatically runs SQL migrations on startup
cd backend
npm install
node server.js

# 2. LiveKit SFU (:7880) & Meeting Service (:5001)
cd ../meeting
npm install
# Start LiveKit using meeting/bin/livekit.yaml, then:
npm run dev

# 3. Users Frontend (:3000)
cd ../users-frontend
npm install
npm run dev

# 4. Super Admin Portal (:3002)
cd ../super-admin
npm install
npm run dev
```

### Development URLs & Build Commands

* **Users Portal:** `http://saferics.local:3000` (workspaces at `http://<subdomain>.saferics.local:3000`)
* **Super Admin Portal:** `http://localhost:3002`
* **Production Builds:** Run `npm run build` inside `users-frontend/` and `super-admin/`.
* **HTTPS LAN Testing:** `users-frontend` also provides `npm run dev:https` using certificates in `ssl/`.

---

## Project Status & Roadmap

| Area | Status | Notes |
| :--- | :---: | :--- |
| Multi-tenant workspaces, auth & OTP | **Implemented** | Subdomain routing, JWT, Resend OTPs, 113 SQL migrations |
| 1-on-1 & group chat + media pipeline | **Implemented** | Receipts, replies, reactions, pins, Cloudinary signed uploads |
| 1-on-1 calls, group meetings & voice channels | **Implemented** | Dedicated `meeting/` service + LiveKit SFU + screen share |
| SaaS billing, wallet & Razorpay | **Implemented** | 10 free seats, daily usage, monthly settlement, withdrawals |
| Super Admin Control Center | **Implemented** | Standalone Next.js app (`super-admin/`) + backend routes |
| Responsive User Dashboard (Mobile/Foldable/Desktop) | **Implemented** | Single-view mobile nav, foldable drawers, light & dark themes |
| `e2ee-recovery/` & Client E2EE | **Mock UI / Planned** | `e2ee-recovery/` is currently static mock UI only |
| DigitalOcean Spaces & Redis Socket Adapter | **Planned** | Production storage migration & multi-node Socket.IO scaling |

---

## Contributing & Development Standards

* **Modular Architecture:** Feature domains live under `src/modules/` in both `backend/` and `users-frontend/`.
* **Styling Rules:** Use external CSS and CSS Modules (`*.module.css`) with shared design tokens (`[data-theme='light']` / `[data-theme='dark']`); avoid inline styles.
* **Configuration & Secrets:** Keep secrets in local `.env` / `.env.local` files only; update `.env.example` templates with placeholders when adding variables.
* **Verification:** Run `npm run build` in `users-frontend` and `super-admin`, and `npm test` in `meeting` before opening a Pull Request.

---

## License & Credits

* **License:** ISC License (see [backend/package.json](backend/package.json) and [meeting/package.json](meeting/package.json)).
* **Credits:** Built by the **Saferics Team** / **Amblora Technology**.
