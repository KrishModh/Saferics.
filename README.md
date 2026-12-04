<div align="center">

# 🛡️ Saferics

### One Platform. Every Workspace. Zero Leaks.

**The multi-tenant communication OS for businesses — your own private Slack + Discord + billing engine, spun up in seconds, on your own subdomain.**

![Next.js](https://img.shields.io/badge/Next.js-15.5-000000?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?style=for-the-badge&logo=react)
![Express](https://img.shields.io/badge/Express-5.2-303030?style=for-the-badge&logo=express)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-14+-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?style=for-the-badge&logo=socket.io)
![LiveKit](https://img.shields.io/badge/LiveKit-SFU-5C4EE5?style=for-the-badge)
![E2EE](https://img.shields.io/badge/E2EE-Enabled-success?style=for-the-badge&logo=lock)

**[⚡ Live Demo](#) · [📖 Docs](#getting-started) · [🎥 Walkthrough](#)**

</div>

---

## 🔥 The Problem

Every growing company hits the same wall:

> *"We need Slack for our team, Discord for our community, Calendly-style calling, end-to-end encrypted conversations, AND a billing system to charge clients for seats — but stitching together 5 SaaS tools means 5 bills, 5 logins, and zero control over our own data."*

Existing tools either lock you into **shared infrastructure** (your data sits next to every other customer's) or force **rigid per-seat pricing** that punishes small and growing teams — and almost none of them give you real encryption *and* multi-tenant isolation *and* billing in one box.

## 💡 The Solution — Saferics

Saferics gives every organization its **own sovereign workspace** — `yourcompany.saferics.local` — with real-time chat, end-to-end encryption, voice/video calling, Discord-style persistent voice channels, and **usage-based billing that only charges for active seats.** One platform, infinitely many isolated tenants.

```
🏢 acme.saferics.com        🏢 globex.saferics.com        🏢 initech.saferics.com
   ↓ own data                  ↓ own data                    ↓ own data
   ↓ own encryption keys        ↓ own encryption keys          ↓ own encryption keys
   ↓ own branding               ↓ own branding                 ↓ own branding
   ↓ own billing                ↓ own billing                  ↓ own billing
            └──────────────── one engine, zero cross-over ──────────────┘
```

---

## ✨ What's Inside

<table>
<tr>
<td width="50%" valign="top">

### 💬 Real-Time Chat
- 1-on-1 + group messaging with `sent → delivered → read` receipts
- Edit / delete / reply / forward / pin / @mention / react
- Media pipeline for images, video, audio notes & docs — **up to 2 GiB**, uploaded straight to the cloud (no server bottleneck)
- Live typing indicators & tab-aware presence
- In-chat search across conversation history

</td>
<td width="50%" valign="top">

### 🔐 End-to-End Encryption
- Client-side encrypted 1-on-1 conversations — messages unreadable even at rest in the database
- Key-pair generation & secure key exchange handled per device
- Recovery flow for lost/rotated keys (`e2ee-recovery`)
- Final hardening in progress — core encryption pipeline is working

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📞 Calling & Voice Channels
- 1-on-1 WebRTC calls with ring/accept/reject
- Group video meetings via **LiveKit SFU** with screen share
- **Discord-style persistent voice channels** — live speaking indicators, host moderation, invite links
- Full call history & directory

</td>
<td width="50%" valign="top">

### 💰 Usage-Based Billing Engine
- **First 10 seats free** — forever
- Seats 11+ billed **daily**, settled automatically on the 1st of every month
- Prepaid wallet + Razorpay top-ups with cryptographic (HMAC) verification
- Grace periods, auto-recovery, wallet withdrawals

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏢 Workspace & Tenant Management
- Fully isolated subdomain per organization
- White-label branding — logo, name, logo shape
- Employee & client directories with live presence counters
- Role hierarchy: Owner → Admin → Employee/Client
- Account lifecycle: notice period → restore → soft/hard delete

</td>
<td width="50%" valign="top">

### 🛠️ Super Admin Control Center
- Standalone portal to run the *entire platform*
- Live platform health, analytics, audit logs
- Tenant/user/subscription management, plans, coupons, payouts
- Platform-wide announcements

</td>
</tr>
</table>

---

## 🏗️ How It's Built

Saferics isn't one monolith — it's **4 decoupled services** working together, so calling never slows down chat and billing never touches your media pipeline.

```mermaid
flowchart TD
    subgraph Frontends["🖥️ Frontend"]
        UsersFE["users-frontend (Next.js :3000)<br/>Chat · E2EE · Calls · Voice Channels · Admin"]
        SuperAdminFE["super-admin (Next.js :3002)<br/>Platform Control Center"]
    end

    subgraph Backends["⚙️ Services"]
        MainAPI["backend (Express :5000)<br/>Auth · Tenants · Chat · Billing · Cron"]
        MeetingAPI["meeting (Express :5001)<br/>Calls · Meetings · Voice Channels"]
        LiveKit["LiveKit SFU (:7880)<br/>Media Routing"]
    end

    subgraph External["☁️ External"]
        PG[(PostgreSQL)]
        Cloudinary[(Cloudinary)]
        Razorpay[(Razorpay)]
        Resend[(Resend)]
    end

    UsersFE --> MainAPI
    UsersFE --> MeetingAPI
    UsersFE <--> LiveKit
    SuperAdminFE --> MainAPI
    MainAPI --> PG & Cloudinary & Razorpay & Resend
    MeetingAPI --> PG & LiveKit
```

| Service | What it does | Port |
| :-- | :-- | :-- |
| `users-frontend` | The app your users actually touch — chat, E2EE, calls, admin | `3000` |
| `backend` | The brain — auth, tenants, chat, billing, cron | `5000` |
| `meeting` | Dedicated calling microservice — nothing slows down chat | `5001` |
| `super-admin` | Mission control for the whole platform | `3002` |
| LiveKit SFU | Routes video/voice for group calls | `7880` |

---

## 🧰 Tech Stack

| | |
|---|---|
| **Frontend** | Next.js 15.5 (App Router) · React 19 · CSS Modules |
| **Backend** | Express 5.2 (core API) · Express 4.19 (meeting service) |
| **Database** | PostgreSQL 14+ — **113 migrations**, auto-applied on boot |
| **Real-time** | Socket.IO 4.8 |
| **Encryption** | Client-side E2EE key generation & exchange |
| **Calling** | LiveKit (SFU) + native WebRTC |
| **Storage** | Cloudinary — signed direct uploads, zero backend load |
| **Payments** | Razorpay with HMAC-SHA256 verified webhooks |
| **Email** | Resend — OTPs & billing alerts |
| **Security** | Helmet · tenant-aware CORS · rate limiting · bcrypt · JWT |

---

## 🗂️ Project Structure

```text
saferics/
├── backend/            ⚙️  Core API + Socket.IO  (:5000)
├── meeting/             📞 Calling & voice channels  (:5001)
├── users-frontend/      🖥️  Main app — chat, E2EE, calls  (:3000)
├── super-admin/         🛠️  Platform control center  (:3002)
└── e2ee-recovery/       🔑 Key recovery flow for E2EE
```

---

## 🚀 Getting Started

```bash
# 1. Backend — auto-runs all migrations
cd backend && npm install && node server.js

# 2. Calling service + LiveKit
cd ../meeting && npm install && npm run dev

# 3. Main app
cd ../users-frontend && npm install && npm run dev

# 4. Super Admin
cd ../super-admin && npm install && npm run dev
```

Then hit `http://saferics.local:3000` 🎉

*(Full `.env` setup & local-subdomain config in [`/docs`](#).)*

---

## 🗺️ Status & Roadmap

**Production-ready:**
- [x] Multi-tenant workspaces, chat, groups, media pipeline
- [x] End-to-end encryption for 1-on-1 chats *(final bug-fixing pass in progress)*
- [x] WebRTC calls, LiveKit meetings, persistent voice channels
- [x] Wallet billing, Razorpay, monthly settlements
- [x] Super Admin portal

**Left before production push:**
- [ ] Squash remaining E2EE edge-case bugs
- [ ] Horizontal scaling — Redis-based Socket.IO clustering for multi-instance deployment

---

<div align="center">

### Built different. Built isolated. Built to bill itself.

**Saferics** — by **Amblora Technology** · ISC Licensed

</div>
