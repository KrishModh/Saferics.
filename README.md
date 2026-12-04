<div align="center">
 
# Saferics
 
**Multi-Tenant Business Communication & White-Label Workspace Platform**
 
Isolated subdomain workspaces · Real-time 1-on-1 & group messaging · WebRTC/LiveKit voice & video · Persistent voice channels · Usage-based SaaS billing · Super Admin control center
 
![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?style=flat-square&logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?style=flat-square&logo=react)
![Express](https://img.shields.io/badge/Express-5.2-303030?style=flat-square&logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791?style=flat-square&logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=flat-square&logo=socket.io)
![LiveKit](https://img.shields.io/badge/LiveKit-SFU-5C4EE5?style=flat-square)
![License](https://img.shields.io/badge/License-ISC-blue?style=flat-square)
 
</div>
 
---
 
## What is Saferics?
 
Saferics is a **multi-tenant workplace communication platform** — think of it as a self-hosted Slack/Discord hybrid built for businesses, where every company gets its own isolated workspace on a dedicated subdomain (`acme.saferics.local`).
 
It covers real-time chat, voice/video calling, persistent Discord-style voice channels, and an automated SaaS billing engine (prepaid wallet, free seats, usage-based pricing) — plus a separate **Super Admin** portal to run the whole platform.
 
**One-line pitch:** *Give every client/organization their own private, branded communication workspace — with chat, calls, and billing handled automatically.*
 
---
 
## Why it exists
 
| Problem | How Saferics solves it |
| :--- | :--- |
| Shared tools leak data across organizations | Every workspace is isolated by subdomain, tenant-scoped DB rows, and tenant-scoped Socket.IO rooms |
| Rigid per-seat pricing punishes small/variable teams | First 10 active seats are free; seats beyond that are billed daily from a prepaid wallet |
| Large file uploads choke the backend | Clients upload directly to Cloudinary via signed URLs — files never pass through server RAM |
| Calling/meeting logic tightly coupled to chat | Calls, meetings & voice channels run as an independent `meeting/` microservice + LiveKit SFU |
 
---
 
## How it's built — services at a glance
 
Saferics is **4 independent apps** talking to each other, not one monolith:
 
```mermaid
flowchart TD
    subgraph Frontends["Frontend Apps"]
        UsersFE["users-frontend (Next.js :3000)<br/>Landing · Auth · Chat · Calls · Voice Channels · Admin"]
        SuperAdminFE["super-admin (Next.js :3002)<br/>Platform Control Center"]
    end
 
    subgraph Backends["Backend Services"]
        MainAPI["backend (Express :5000)<br/>Auth · Tenants · Chat · Billing · Cron · Socket.IO"]
        MeetingAPI["meeting (Express :5001)<br/>WebRTC Signaling · Call History · Voice Channels"]
        LiveKit["LiveKit SFU (:7880)<br/>Group media & voice routing"]
    end
 
    subgraph External["Data & External Services"]
        PG[(PostgreSQL)]
        Cloudinary[(Cloudinary)]
        Razorpay[(Razorpay)]
        Resend[(Resend Email)]
    end
 
    UsersFE -->|REST + WebSockets| MainAPI
    UsersFE -->|REST + WebSockets| MeetingAPI
    UsersFE <-->|Media| LiveKit
    SuperAdminFE --> MainAPI
    MainAPI --> PG
    MeetingAPI --> PG
    MeetingAPI --> LiveKit
    MainAPI --> Cloudinary
    MainAPI --> Razorpay
    MainAPI --> Resend
```
 
| Service | Role | Port |
| :--- | :--- | :--- |
| `users-frontend` | Main web app — landing page, auth, chat, calls, admin panels | `3000` |
| `backend` | Core API — auth, tenants, chat, groups, billing, cron jobs | `5000` |
| `meeting` | Calling microservice — 1:1 calls, group meetings, voice channels | `5001` |
| `super-admin` | Platform-wide control center for Anthropic/Saferics staff | `3002` |
| LiveKit SFU | Media server for group video/voice | `7880` |
 
---
 
## Core features (what actually works today)
 
### 💬 Chat & Messaging
- 1-on-1 messaging with `sent → delivered → read` receipts
- Edit messages (10-min default window), delete for me / delete for everyone
- Replies, `@mentions`, emoji reactions, forwarding, pinned messages, in-chat search
- Groups with roles (owner/admin/member), public invite links, join-approval queues
- Media pipeline: images, video, audio notes, PDFs, docs — up to 2 GiB, uploaded directly to Cloudinary (no backend bottleneck)
- Presence: tab-aware online/last-seen, typing indicators, notifications
 
### 📞 Calls & Voice Channels
- 1-on-1 WebRTC voice/video calls with ring/accept/reject lifecycle
- Group meetings via LiveKit SFU — screen sharing, join-by-code, floating call window
- **Persistent Discord-style voice channels** inside groups: live participant cards, speaking indicators, text chat, host moderation (kick/mute), invite links
- Call history & directory
 
### 💰 Billing & Workspace Management
- White-label branding (logo, name, shape) per workspace
- Prepaid wallet (stored in paise) + Razorpay top-ups with HMAC verification
- **First 10 seats free**, seats beyond that billed daily, settled automatically on the 1st of each month
- Grace periods for low balance / overdue seats, with recovery screens
- Account lifecycle: notice period, restore, soft/hard delete
 
### 🛠️ Super Admin Portal
Separate Next.js app for platform operators: dashboard, platform health, analytics, audit logs, workspace/user/subscription management, plans & coupons, billing logs, withdrawal approvals, announcements.
 
### 🚧 Not yet implemented
- Client-side end-to-end encryption (`e2ee-recovery/` is a UI mock only — no real E2EE yet)
- Redis-based Socket.IO clustering (currently single-instance, in-memory)
- Production object storage migration to DigitalOcean Spaces (Cloudinary used today)
- SSO / OAuth login
 
---
 
## Tech stack
 
| Layer | Technology |
| :--- | :--- |
| Frontend | Next.js 15.5 (App Router), React 19, CSS Modules |
| Backend API | Express 5.2 (`backend`), Express 4.19 (`meeting`) |
| Database | PostgreSQL 14+ (113 SQL migrations, auto-run on boot) |
| Real-time | Socket.IO 4.8 |
| Calling | LiveKit (client + server SDK), WebRTC |
| Media storage | Cloudinary (signed direct uploads) |
| Payments | Razorpay (orders + HMAC-verified webhooks) |
| Email | Resend (OTPs, billing alerts) |
| Security | Helmet, CORS (subdomain regex), HPP, express-rate-limit, express-xss-sanitizer, bcrypt, JWT |
 
---
 
## Repository structure
 
```text
saferics/
├── backend/            # Core Express 5 API + Socket.IO (:5000)
│   └── src/
│       ├── database/migrations/   # 113 SQL migrations
│       ├── modules/saas/          # Billing, wallet, plans, super-admin APIs
│       └── modules/tenant/        # Auth, chat, groups, employees, clients
│
├── meeting/            # Calling & voice-channel microservice (:5001)
│   └── src/
│       ├── controllers/           # Calls, meetings, voice channels
│       └── socket/                # meeting:* and voice_channel:* events
│
├── users-frontend/     # Main tenant-facing app (:3000)
│   └── src/
│       ├── app/                   # Routes: /, /register, /invite, /workspace/[subdomain]
│       └── modules/               # chat, calls, groups, clients, employees, saas
│
├── super-admin/        # Platform control center (:3002)
│
├── e2ee-recovery/      # UI prototype only — not wired to real E2EE
└── ssl/                # Local HTTPS certs for LAN testing
```
 
---
 
## Quick start
 
**Prerequisites:** Node.js 18.17+/20+, npm 9+, PostgreSQL 14+, a LiveKit server binary, and test-mode keys for Cloudinary, Resend & Razorpay.
 
**1. Add local subdomains** (`/etc/hosts` or `C:\Windows\System32\drivers\etc\hosts`):
```text
127.0.0.1   saferics.local
127.0.0.1   app.saferics.local
127.0.0.1   acme.saferics.local
```
 
**2. Copy env files** — `backend/.env.example`, `meeting/.env.example`, `users-frontend/.env.local`, `super-admin/.env.local` — and fill in `DATABASE_URL`, `JWT_SECRET` (same across `backend` + `meeting`), Cloudinary/Resend/Razorpay keys, and `LIVEKIT_*` values.
 
**3. Start everything:**
```bash
# Backend (:5000) — runs migrations automatically
cd backend && npm install && node server.js
 
# LiveKit + meeting service (:5001)
cd ../meeting && npm install && npm run dev
 
# Main frontend (:3000)
cd ../users-frontend && npm install && npm run dev
 
# Super Admin (:3002)
cd ../super-admin && npm install && npm run dev
```
 
Open `http://saferics.local:3000` for the main app and `http://localhost:3002` for Super Admin.
 
---
 
## Planned production infrastructure
 
| Area | Plan |
| :--- | :--- |
| Frontend hosting | Vercel (edge delivery, wildcard subdomain routing) |
| Core backend | DigitalOcean App Platform |
| Calling / SFU | Dedicated DigitalOcean VPS (persistent sockets need kernel-level tuning) |
| Object storage | DigitalOcean Spaces (replacing Cloudinary) |
 
---
 
## License
 
ISC — see `backend/package.json` / `meeting/package.json`.
 
Built by the **Saferics Team** / **Amblora Technology**.
 
