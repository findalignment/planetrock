# CLAUDE.md — Client Command Center

> A secure, solo-use client intake and booking command center for Rock Hudson's businesses in Santa Cruz, CA. One screen. All leads. No friction between inquiry and revenue.

---

## Project Overview

**What this is:** A self-hosted web app that unifies client inquiries, follow-ups, and booking across three businesses into one clean interface. Built for one user (Rock), accessed only by Rock, with security as a first-class requirement.

**The businesses:**

1. **RockUrBody** (rockurbody.com) — Structural Integration (Anatomy Trains). 12-series at $3,000. Discovery calls, single sessions. Primary revenue driver.
2. **Mavericks Fitness** (gym) — 1-to-1 personal training, functional fitness. Monthly memberships and session packages.
3. **Santa Cruz Scent** (santacruzscent.com) — Fragrance decants, candles, incense. Scent flights (cal.com/santa-cruz-scent/flight), scent parties, retail.

**The problem it solves:** Rock runs all three businesses solo. Leads come in through email, Cal.com, website forms, and DMs. There's no single place to see open inquiries, no system to track follow-ups, and no way to know what money is sitting on the table. Rock is a builder, not a closer — this tool makes closing frictionless.

---

## Tech Stack

```
Frontend:  Next.js 14+ (App Router) with TypeScript
Styling:   Tailwind CSS — Apple-inspired minimal aesthetic
Database:  SQLite via Prisma (local-first, no external DB needed)
Auth:      Single-user, passkey/WebAuthn (no passwords to leak)
API:       Google Calendar API, Gmail API (read-only)
Hosting:   Self-hosted on local machine or a VPS (Hetzner, Fly.io)
```

### Why this stack:
- **Next.js** — Rock already builds custom sites. Familiar ecosystem.
- **SQLite** — Zero external dependencies. The database is a file on disk. Easy to back up, easy to encrypt. No cloud database means no attack surface.
- **Passkey/WebAuthn** — No passwords. Hardware-bound authentication. Phishing-proof.
- **Google APIs (read-only)** — Pulls from existing Google Calendar and Gmail. No new systems to maintain. Data stays in Google's infrastructure.

---

## Security Requirements (NON-NEGOTIABLE)

This app handles client names, emails, phone numbers, and business context. Security is not optional.

### Authentication
- **WebAuthn/Passkey only.** No username/password. No magic links. No OAuth to third parties.
- Single registered passkey tied to Rock's device(s).
- Session tokens: HTTP-only, Secure, SameSite=Strict cookies.
- Session expiry: 24 hours max. Re-auth required after.
- Rate limiting on all auth endpoints.

### Data Protection
- **SQLite database encrypted at rest** using SQLCipher or application-level encryption.
- All client PII (name, email, phone) encrypted in the database using AES-256-GCM.
- Encryption key stored in environment variable, never in code.
- HTTPS only (enforced via HSTS header).
- No analytics, no tracking, no third-party scripts.

### API Security
- Google OAuth tokens stored encrypted, refreshed server-side only.
- API routes protected by session middleware — no public endpoints.
- CORS locked to single origin.
- CSP headers configured.
- All inputs sanitized. SQL injection impossible (Prisma parameterized queries).

### Operational Security
- No client data logged to console or files.
- Error messages generic to user, detailed in secure server logs only.
- Automatic session invalidation on suspicious activity.
- Database backups encrypted.

---

## Data Model

```prisma
model Lead {
  id          String   @id @default(cuid())
  name        String   // encrypted
  email       String?  // encrypted
  phone       String?  // encrypted
  business    Business
  source      Source
  status      Status   @default(NEW)
  value       Float?   // estimated revenue (e.g., 3000 for a 12-series)
  notes       String?
  nextAction  String?
  nextActionDate DateTime?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt
  archivedAt  DateTime?
  followUps   FollowUp[]
}

model FollowUp {
  id        String   @id @default(cuid())
  leadId    String
  lead      Lead     @relation(fields: [leadId], references: [id])
  type      FollowUpType
  content   String?  // encrypted — what was said
  sentAt    DateTime @default(now())
}

model QuickReply {
  id       String   @id @default(cuid())
  name     String
  business Business
  subject  String?
  body     String
  order    Int      @default(0)
}

enum Business {
  ROCKURBODY
  MAVERICKS
  SANTA_CRUZ_SCENT
}

enum Source {
  EMAIL
  CALCOM
  WEBSITE_FORM
  DM
  PHONE
  WALKIN
  REFERRAL
  OTHER
}

enum Status {
  NEW
  CONTACTED
  FOLLOW_UP
  BOOKED
  CLOSED_WON
  CLOSED_LOST
  ARCHIVED
}

enum FollowUpType {
  EMAIL_SENT
  CALL
  TEXT
  NOTE
}
```

---

## Core Features (V1 Scope)

### 1. Unified Lead Feed
The main screen. Shows all open leads across all three businesses in a single chronological feed.

- **Color-coded by business:** RockUrBody (warm charcoal), Mavericks (deep teal), Santa Cruz Scent (amber/gold)
- **Each card shows:** Name, business, source, time since inquiry, status badge, estimated value
- **Sorting:** By date (default), by value (money on the table), by staleness (oldest untouched first)
- **Filtering:** By business, by status, by source
- **Quick actions on each card:** Mark as contacted, schedule follow-up, add note, archive

### 2. Money on the Table
A persistent summary bar at the top showing:
- Total estimated revenue from open leads
- Broken down by business
- Number of leads with no follow-up in 48+ hours (the danger zone)
- Number of leads with no follow-up in 7+ days (likely lost)

### 3. Quick Reply Templates
Pre-written response templates for common inquiries. One tap to copy or send.

**RockUrBody templates:**
- "What is structural integration?" response
- 12-series pricing and what to expect
- Discovery call booking link
- Post-consult follow-up

**Mavericks templates:**
- New client inquiry response
- Pricing info
- Scheduling first session

**Santa Cruz Scent templates:**
- Scent flight booking confirmation
- Party inquiry response
- Product availability

Templates are editable in the app. Markdown supported. Variables like {{name}} auto-replaced.

### 4. Lead Detail View
Click into any lead for the full picture:
- Complete follow-up history (timeline)
- Editable notes
- Next action + date
- Quick reply launcher
- Google Calendar availability sidebar (read-only)
- Estimated value and conversion probability

### 5. Google Calendar Integration (Read-Only)
- Shows Rock's availability alongside lead details
- Pulls upcoming appointments to see existing bookings
- Does NOT write to calendar — booking happens through existing Cal.com / manual flow
- OAuth 2.0 with minimal scopes: `calendar.readonly`

### 6. Gmail Integration (Read-Only, Optional V1.5)
- Scans inbox for new inquiries matching patterns (e.g., from Cal.com notifications, website form submissions)
- Auto-creates lead entries from detected inquiries
- OAuth 2.0 with minimal scopes: `gmail.readonly`
- Can be disabled entirely

---

## UI/UX Design Direction

**Aesthetic:** Apple-inspired. Clean, minimal, lots of whitespace. Think Apple Reminders meets a CRM.

**Typography:**
- System SF Pro stack (-apple-system, BlinkMacSystemFont)
- Large, light-weight numbers for the "money on the table" display
- Small, medium-weight labels for metadata

**Color palette:**
```css
--bg: #fafafa;
--surface: #ffffff;
--text: #1d1d1f;
--text-secondary: #86868b;
--border: #e8e8ed;
--rockurbody: #1d1d1f;      /* Warm charcoal */
--mavericks: #0d7377;        /* Deep teal */
--scent: #c4841d;            /* Warm amber */
--success: #34c759;
--warning: #ff9f0a;
--danger: #ff3b30;
```

**Layout:**
- Sidebar: Business filter, status filter, quick stats
- Main: Lead feed (scrollable)
- Detail: Slide-over panel from right (like Apple Mail)
- Responsive: Works on iPad/phone for quick checks on the go

**Motion:**
- Staggered card entrance on load
- Smooth slide-over for detail panel
- Subtle scale on card hover
- Status badge color transitions

---

## Implementation Order

### Phase 1: Foundation (Days 1-2)
1. Next.js project scaffolding with TypeScript
2. Tailwind setup with custom theme
3. Prisma + SQLite setup with encrypted fields
4. WebAuthn authentication flow
5. Basic layout (sidebar + feed + detail panel)

### Phase 2: Core CRUD (Days 3-4)
6. Lead creation form (manual entry)
7. Lead feed with filtering and sorting
8. Lead detail view with notes and follow-up timeline
9. Quick reply template management
10. Status workflow (NEW → CONTACTED → FOLLOW_UP → BOOKED → CLOSED)

### Phase 3: Integrations (Days 5-6)
11. Google Calendar OAuth + read-only availability display
12. "Money on the table" summary bar with calculations
13. Stale lead warnings (48hr, 7d thresholds)

### Phase 4: Polish (Day 7)
14. Animations and micro-interactions
15. Mobile responsive refinements
16. Database backup utility
17. Error handling and edge cases

### Phase 5 (Future):
- Gmail auto-import
- SMS follow-up via Twilio
- Revenue tracking and close rate analytics
- Cal.com webhook for auto-lead creation

---

## File Structure

```
command-center/
├── CLAUDE.md                    # This file
├── prisma/
│   └── schema.prisma
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx             # Main dashboard
│   │   ├── login/page.tsx       # WebAuthn login
│   │   └── api/
│   │       ├── auth/
│   │       │   ├── register/route.ts
│   │       │   ├── login/route.ts
│   │       │   └── session/route.ts
│   │       ├── leads/
│   │       │   ├── route.ts     # GET all, POST new
│   │       │   └── [id]/
│   │       │       ├── route.ts # GET, PATCH, DELETE
│   │       │       └── followups/route.ts
│   │       ├── templates/
│   │       │   └── route.ts
│   │       └── calendar/
│   │           └── route.ts     # Google Calendar proxy
│   ├── components/
│   │   ├── lead-feed.tsx
│   │   ├── lead-card.tsx
│   │   ├── lead-detail.tsx
│   │   ├── money-bar.tsx
│   │   ├── sidebar.tsx
│   │   ├── quick-reply.tsx
│   │   └── calendar-sidebar.tsx
│   ├── lib/
│   │   ├── db.ts                # Prisma client
│   │   ├── encryption.ts        # AES-256-GCM helpers
│   │   ├── auth.ts              # WebAuthn utilities
│   │   ├── session.ts           # Session management
│   │   └── google.ts            # Google API client
│   └── types/
│       └── index.ts
├── .env.example
├── package.json
├── tailwind.config.ts
└── tsconfig.json
```

---

## Environment Variables

```env
# Database
DATABASE_URL="file:./data/command-center.db"
ENCRYPTION_KEY="<generate: openssl rand -hex 32>"

# WebAuthn
WEBAUTHN_RP_NAME="Command Center"
WEBAUTHN_RP_ID="localhost"  # or your domain
WEBAUTHN_ORIGIN="https://localhost:3000"

# Google APIs (optional)
GOOGLE_CLIENT_ID=""
GOOGLE_CLIENT_SECRET=""
GOOGLE_REDIRECT_URI="https://localhost:3000/api/auth/google/callback"

# Session
SESSION_SECRET="<generate: openssl rand -hex 32>"
```

---

## Key Decisions

- **No cloud database.** SQLite keeps everything on Rock's machine. No third-party data access.
- **No passwords.** WebAuthn/passkeys are phishing-proof and simpler.
- **Read-only integrations.** Google Calendar and Gmail are pull-only. The app never writes to external services.
- **No notification system.** Rock checks the app when he wants to. No push notifications, no emails from the tool itself. Simplicity.
- **Manual lead entry first.** Auto-import from Gmail comes later. V1 is manual, reliable, and trustworthy.
- **Estimated value is manual.** Rock knows a 12-series inquiry is worth $3,000. A scent party is worth $200-500. He enters this. No guessing.

---

## Voice & Style

This is Rock's tool. The UI copy should be:
- Direct, no filler
- No corporate CRM language ("pipeline", "funnel", "conversion")
- Instead: "Open leads", "Money on the table", "Needs follow-up", "Closed"
- Warm but efficient

---

## How to Use This File

1. Open Claude Code
2. Create a new project directory: `mkdir command-center && cd command-center`
3. Paste this file as `CLAUDE.md` in the root
4. Tell Claude Code: "Read CLAUDE.md and start building Phase 1"
5. Work through each phase sequentially
6. Test as you go — each phase should be independently functional
