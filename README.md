# 🤝 SkillSwap — Local Skill-Swap & Meetup Platform

![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Replica_Set-47A248?logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6.4-2D3748?logo=prisma&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-1.9.4-199900?logo=leaflet&logoColor=white)
![Vitest](https://img.shields.io/badge/Tested_with-Vitest-6E9F18?logo=vitest&logoColor=white)

A full-stack **Local Skill-Swap & Meetup Platform**. Users list the skills they can **teach** and the skills they want to **learn**, get matched with nearby peers for mutual swaps, chat with connections, exchange session reviews, and host or join local skill meetups on an interactive map — with security and privacy built in from the start.

---

## 📑 Table of Contents

- [Architecture Overview](#-architecture-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [Project Directory Structure](#-project-directory-structure)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Option A: Local Development Setup](#option-a-local-development-setup)
  - [Option B: Production Build & Deployment](#option-b-production-build--deployment)
- [Environment Variables](#-environment-variables)
- [Demo Credentials](#-demo-credentials)
- [API Reference](#-api-reference)
- [Security Architecture](#-security-architecture)
- [Testing & Quality Gates](#-testing--quality-gates)
- [Authors & Acknowledgements](#-authors--acknowledgements)
- [License](#-license)

---

## 🏗️ Architecture Overview

SkillSwap is a decoupled **React SPA + Express REST API** backed by **MongoDB (Prisma)**. In development, Vite proxies `/api/*` to Express. In production, Express serves the built SPA and the API from a single origin with a strict Content Security Policy.

```text
┌──────────────────────┐   /api   ┌───────────────────────────────┐     ┌──────────────────────┐
│  React 19 SPA        │ ───────► │  Express API (port 4000)      │ ──► │  MongoDB via Prisma  │
│  Vite · Router · TW  │          │  Helmet · CSRF · Rate limits  │     │  10 models, indexed  │
│  Leaflet map view    │          │  Zod validation · Cookie JWT  │     │  AvatarFile (WebP)   │
└──────────────────────┘          │  Pure domain rules (matching) │     └──────────────────────┘
                                  └──────┬──────────┬──────────┬──┘
                                         │          │          │
                              OpenStreetMap     Google OAuth   Resend
                              (geocoding)       (PKCE)         (email)
```

---

## ✨ Key Features

- 🔐 **Cookie JWT Authentication** — Email/password registration and login (`bcryptjs`, cost 10) with signed HS256 JWTs in `HttpOnly`, `SameSite=Lax` cookies (`skillswap_session`), timing-attack mitigation and Origin-based CSRF validation. Optional **Google OAuth 2.0 PKCE** sign-in with zero external OAuth packages.
- 🧠 **Skill Profiles & Matching Engine** — Manage teach skills (Beginner → Expert) and learn skills; automatically discover mutual swaps and ranked community matches.
- 📍 **Geolocation & Privacy-First Distance** — Nominatim/OpenStreetMap address search proxied and cached server-side (`/api/geocode`). Peer distances are rounded to whole km and event distances to 0.1 km — raw coordinates are never sent to the browser.
- 🖼️ **Secure Avatar Uploads** — Magic-byte file sniffing, 25 MP cap, 512×512 WebP conversion (`sharp`), EXIF/GPS metadata stripping and path-traversal-guarded serving at `/api/avatars/:file`.
- 🗺️ **Local Meetups & Interactive Map** — Browse upcoming and hosted meetups, switch between card grid and Leaflet map, set optional attendee limits, edit or cancel events, and RSVP with capacity enforcement.
- 💬 **Messaging & Reviews** — Two-panel chat with visibility-aware 3-second polling, and 5-star session reviews gated to accepted matches (one review per peer pair).
- ✉️ **Email Notifications (Resend)** — Fire-and-forget emails for new connection requests, accepted requests and cancelled events, with abuse limits, opt-outs and a dormant fallback when unconfigured.
- 🗑️ **Account Deletion & Data Privacy** — Self-service `DELETE /api/user/account` with a full cascading purge across all collections, plus Privacy Policy and Terms of Service pages.
- 📊 **Production Observability** — Structured single-line JSON request logs with `X-Request-Id`, redacted crash logs, and `/api/health/db` with a 3-second ping timeout.
- 🎞️ **Polished UI** — `motion/react` animations that respect `prefers-reduced-motion`, accessible Radix UI components and a responsive Tailwind layout.

---

## 🛠️ Technology Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** (`client/`) | React 19, Vite 6, React Router v7, Tailwind CSS v4, Radix UI, Lucide icons, `motion/react`, Leaflet 1.9.4 (ES Modules, JSX — plain JavaScript) |
| **Backend** (`server/`) | Node.js 22 (ESM), Express 4, Helmet (CSP & security headers), `cookie-parser`, Zod 4, `jsonwebtoken`, `bcryptjs`, `sharp` |
| **Database** (`prisma/`) | MongoDB Replica Set (`rs0` locally or Atlas) via Prisma ORM 6.4.0 — 10 models, 3 enums, indexed queries |
| **Auth** | HS256 JWT in HttpOnly cookie, optional Google OAuth 2.0 PKCE |
| **Integrations** | OpenStreetMap Nominatim (geocoding), Resend (email) |
| **Testing & Lint** | Vitest 3 (`node` + `jsdom`), Testing Library, ESLint 9, GitHub Actions CI |

---

## 📂 Project Directory Structure

```text
skillswap/
├── client/                    # React (Vite) Single-Page Application (port 5173 in dev)
│   ├── public/                # Static assets (favicon, demo avatars)
│   ├── scripts/               # Client proxy verification scripts
│   └── src/
│       ├── components/        # Navbar, Layout, ProtectedRoute, MapView, EventDialog, AddressSearch, ui/
│       ├── config/            # Site-wide configuration (site.js)
│       ├── context/           # AuthContext (session synchronization)
│       ├── lib/               # api.js, geo.js, events.js
│       ├── pages/             # Home, Auth, Dashboard, ProfileDetail, Chat, Reviews, ProfileSetup, Events, Privacy, Terms
│       └── test/              # Vitest + Testing Library unit tests
├── server/                    # Express API & production SPA server (port 4000)
│   ├── scripts/               # Real-server integration checks & DB utilities
│   ├── src/
│   │   ├── config/            # Zod-validated environment configuration
│   │   ├── db/                # Prisma client singleton
│   │   ├── lib/               # Domain rules: matching, geo, geocode, avatar, pagination, rate-limit, event-rules, oauth, email
│   │   ├── middleware/        # auth, csrf, logger, not-found, error-handler
│   │   └── routes/            # auth, profile, users, skills, matches, conversations, messages, reviews, events, geocode, avatar, health
│   └── test/                  # Vitest unit & integration suites
├── prisma/                    # Shared Prisma schema, seed script and archived SQLite database
├── scripts/                   # Root orchestrators (dev.mjs, start.mjs)
├── docs/                      # Audit, architecture decisions, plans, deployment & launch guides
├── render.yaml                # Render.com deployment blueprint
└── package.json               # Thin root orchestrator
```

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v22.0.0 or higher)
- [npm](https://www.npmjs.com/) (v10 or higher)
- [MongoDB](https://www.mongodb.com/) running as a **replica set** (local `rs0` on port `27018`, or a free [Atlas](https://www.mongodb.com/atlas) cluster)

### Option A: Local Development Setup

**1. Clone the repository**

```bash
git clone https://github.com/ambulgerushabh45-star/skillswap.git
cd skillswap
```

**2. Install dependencies**

```bash
npm install
npm --prefix server install
npm --prefix client install
```

**3. Configure environment variables**

```bash
cp server/.env.example server/.env
```

Open `server/.env` and set at least `MONGODB_URL` (see [Environment Variables](#-environment-variables)).

**4. Generate the Prisma client and create collections**

```bash
npm --prefix server exec -- prisma generate --schema=prisma/schema.prisma
npm --prefix server exec -- prisma db push --schema=prisma/schema.prisma
```

**5. Seed demo data**

```bash
npm run seed
```

**6. Start backend and frontend together**

```bash
npm run dev
# Express API  → http://localhost:4000
# React client → http://localhost:5173
```

Or run them in two terminals:

```bash
npm run dev:server   # Express on port 4000
npm run dev:client   # Vite on port 5173
```

### Option B: Production Build & Deployment

In production (`NODE_ENV=production`), Express serves the built React app and the API on one origin.

```bash
# 1. Build the React frontend into client/dist/
npm run build

# 2. Set a strong JWT_SECRET and production ALLOWED_ORIGINS in server/.env
# 3. Start Express in production mode
npm start
# → http://localhost:4000
```

**Deploy on Render.com + MongoDB Atlas**

- `render.yaml` provisions a Node 22 web service with health check `/api/health`, an auto-generated `JWT_SECRET` and `TRUST_PROXY=true`.
- Avatars are stored in MongoDB (`AvatarFile`), so they survive Render's ephemeral disk.
- Step-by-step guides: [`docs/DEPLOYMENT.md`](docs/DEPLOYMENT.md) and [`docs/LAUNCH-CHECKLIST.md`](docs/LAUNCH-CHECKLIST.md).

> ⚠️ **Single-instance constraint:** rate limiting, the geocode cache and the event RSVP lock are in-memory. Run exactly **one** instance; horizontal scaling needs Redis and a database-level capacity guard.

---

## 🔑 Environment Variables

Configure in `server/.env` (copy from `server/.env.example`):

| Variable | Required | Example / Default | Description |
| :--- | :--- | :--- | :--- |
| `PORT` | No | `4000` | Express listen port |
| `MONGODB_URL` | **Yes** | `mongodb://127.0.0.1:27018/skillswap?replicaSet=rs0&directConnection=true` | MongoDB connection string |
| `JWT_SECRET` | **Yes** (prod) | random, ≥ 32 chars | HS256 signing key |
| `NODE_ENV` | No | `development` | `development` \| `production` \| `test` |
| `ALLOWED_ORIGINS` | **Yes** (prod) | `http://localhost:5173,http://localhost:4000` | Comma-separated origins allowed by CSRF checks |
| `PUBLIC_URL` | No | auto-detected | Canonical public URL for OAuth redirects and emails |
| `TRUST_PROXY` | No | `false` | Set `true` behind a reverse proxy (Render, NGINX) |
| `AVATAR_STORAGE` | No | `mongo` | `mongo` stores avatars in MongoDB; `disk` uses the filesystem |
| `NOMINATIM_USER_AGENT` | No | `SkillSwap-App/1.0` | User-Agent sent to OpenStreetMap |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Optional | `""` | Enables Google Sign-In |
| `RESEND_API_KEY` / `EMAIL_FROM` | Optional | `""` | Enables email notifications |

---

## 👥 Demo Credentials

After running `npm run seed`, sign in with the demo account:

| Role | Email | Password |
| :--- | :--- | :--- |
| Demo User | `alex@example.com` | `password123` |

> Demo data is for local testing only — remove it before a real launch.

---

## 📡 API Reference

All routes are prefixed with `/api`. List endpoints support `limit` (1–100) pagination with `X-Total-Count` headers.

| Method | Endpoint | Description | Auth Required |
| :---: | :--- | :--- | :---: |
| `POST` | `/api/auth/register` | Register a new account | No |
| `POST` | `/api/auth/login` | Log in and set session cookie | No |
| `POST` | `/api/auth/logout` | Clear session cookie | No |
| `GET` | `/api/auth/session` | Get current session state | No |
| `GET` | `/api/auth/providers` | List enabled sign-in providers | No |
| `GET` | `/api/auth/google` | Start Google OAuth (PKCE) flow | No |
| `GET` | `/api/auth/google/callback` | Google OAuth callback | No |
| `GET` | `/api/user/profile` | Fetch own profile | Yes |
| `PUT` | `/api/user/profile` | Update profile, skills and location | Yes |
| `DELETE` | `/api/user/account` | Delete account and all related data | Yes |
| `POST` | `/api/user/avatar` | Upload avatar (converted to WebP) | Yes |
| `DELETE` | `/api/user/avatar` | Remove avatar | Yes |
| `GET` | `/api/avatars/:file` | Serve a stored avatar | Yes |
| `GET` | `/api/users/:id` | Public profile of another user | Yes |
| `GET` | `/api/skills` | List skills | No |
| `POST` | `/api/skills` | Create a skill | Yes |
| `GET` | `/api/matches` | Ranked matches and connection status | Yes |
| `POST` | `/api/matches` | Send a connection request | Yes |
| `PATCH` | `/api/matches/:id` | Accept or decline (recipient only) | Yes |
| `GET` | `/api/conversations` | List conversations | Yes |
| `GET` | `/api/messages` | Messages for a match | Yes |
| `POST` | `/api/messages` | Send a message | Yes |
| `GET` | `/api/reviews` | List reviews | Yes |
| `POST` | `/api/reviews` | Submit a review (accepted matches only) | Yes |
| `GET` | `/api/events` | List upcoming and hosted events | Optional |
| `POST` | `/api/events` | Create a meetup | Yes |
| `PATCH` | `/api/events/:id` | Edit an event (host only) | Yes |
| `POST` | `/api/events/:id/cancel` | Cancel an event (host only) | Yes |
| `POST` | `/api/events/:id/rsvp` | Toggle RSVP with capacity enforcement | Yes |
| `GET` | `/api/geocode` | Proxied, cached address search | Yes |
| `GET` | `/api/health` | Liveness check | No |
| `GET` | `/api/health/db` | Database ping (3 s timeout) | No |

---

## 🛡️ Security Architecture

- **NoSQL Injection Resistance** — Zod schemas enforce primitives and reject nested operator objects such as `{ "$ne": "" }`.
- **CSRF Defence** — Rejects state-changing requests with `Sec-Fetch-Site: cross-site` and validates `Origin` against `ALLOWED_ORIGINS`.
- **Timing-Attack Protection** — Login runs a dummy bcrypt comparison for unknown emails.
- **Anti-Abuse Messaging** — On pending requests only the requester may send up to 3 intro messages; declined requests reject all messages.
- **Privacy Allow-Lists** — Public profile responses use explicit field selection; password hashes, emails and coordinates are never exposed.
- **Hardened Headers** — Helmet CSP, `Referrer-Policy`, `Permissions-Policy`, COOP, HSTS in production and `x-powered-by` disabled.
- **Safe Proxy Handling** — Rate limiting uses `req.ip`, not a spoofable `X-Forwarded-For`, unless `TRUST_PROXY=true`.
- **Event Capacity Safety** — RSVPs are serialised per event so attendance can never exceed `maxAttendees`.

---

## 🧪 Testing & Quality Gates

```bash
npm run lint     # ESLint across server and client
npm test         # Vitest: 228 server tests + 129 client tests
npm run build    # Production client bundle (code-split, lazy routes)
npm run check    # Real-server integration checks on a scratch database
```

Integration checks run against isolated databases named `skillswap_test_<timestamp>`, so they never touch your development data. **GitHub Actions** runs lint, unit tests and the production build on every push, plus integration checks against a MongoDB 7 replica-set container.

---



---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
