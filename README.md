# SALAS — Smart Attendance and Learning Analytics System

An offline-first digital student engagement platform built for a Nigerian university department, designed to run for years as a departmental asset rather than a one-off demo.

## What this is

- `server/` — Node.js + Express + SQLite classroom backend. Runs entirely offline; syncs to the cloud when internet is available. Uses Node's built-in `node:sqlite` (Node 22.5+) — no compiler toolchain required, which matters for long-term maintenance on classroom hardware.
- `client/` — React + Tailwind Progressive Web App (PWA). One codebase serves student, lecturer, and admin views based on login role. Installable to a phone home screen; works without internet once loaded.
- `docs/` — the seven planning/operations documents: architecture, installation guide, and manuals for students, lecturers, admins, plus a maintenance guide and roadmap.

## Quick start (local dev / demo)

```
cd server
npm install
cp .env.example .env
npm run seed      # creates sample admin/lecturer/student accounts, password: password123
npm start          # http://localhost:4000

cd ../client
npm install
npm run dev         # http://localhost:5173
```

For real classroom deployment (WiFi hotspot, production build, cloud sync setup), see `docs/installation-guide.md`.

## Start here

1. `docs/architecture.md` — how the whole system fits together and why.
2. `docs/installation-guide.md` — get it running, locally or in the cloud.
3. `docs/student-manual.md`, `docs/lecturer-manual.md`, `docs/admin-manual.md` — day-to-day usage per role.
4. `docs/maintenance-guide.md` — for whoever inherits this system after the original developers graduate.
5. `docs/roadmap.md` — what's next, honestly scoped.

## What's real vs. what's a documented next step

Built and tested in this prototype: role-based auth, dynamic rotating QR + verification code + classroom-subnet + time-window attendance verification (all four checks tested end-to-end), duplicate-attendance prevention, offline SQLite storage with a background Supabase sync loop, student/lecturer/admin dashboards with live data and charts, a rule-based offline AI assistant answering the four example question types from the brief, and CSV report exports.

Deliberately scoped as roadmap items rather than built now: branded PDF/Excel reports, bulk roster/score upload UI, a native companion app for stronger presence verification, and a hosted-LLM upgrade to the AI assistant. See `docs/roadmap.md` for the full list and reasoning.
