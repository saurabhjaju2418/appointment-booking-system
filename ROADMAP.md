# Roadmap — Slotwise — Appointment Booking

> Status labels are honest: **Phase 1 is done** (phase1/ folder, dummy data, not live-deployed).
> Nothing here claims a backend, auth, or deployment that does not exist yet.

## What this is
A small service studio calendar: choose service, time and guest, with timezone context visible and overlaps prevented.

**Stack (from repo README):** Next.js 15 · React 19 · TypeScript · Supabase + Resend (planned) · Vercel

## Phase 0 — Scaffold (existing repo)
- [x] README with product scope, planned architecture, data-model sketch
- [x] Starter app / API skeleton in the repo
- [ ] Production backend, auth, deployment — explicitly not done yet

## Phase 1 — Working local prototype ✅ done locally
Open `phase1/index.html` in any browser. No install, no network, dummy data only,
state in `localStorage`, reset button restores the seed.

- [x] Weekly-style booking list with service + status filters
- [x] Create booking (service, guest, date, start, timezone label)
- [x] Overlap check against confirmed bookings — conflicting slot is rejected with a fix-it message
- [x] Cancel a booking (frees the slot)
- [x] Stats: today / confirmed / cancelled
- [x] localStorage persistence + reset; EN/HI/AR picker (RTL), System/Day/Dark theme

**Acceptance check:** open the file, perform the main action above, refresh — state survives;
use Reset demo — seed data returns; switch language/theme — UI updates (Arabic = RTL).

## Phase 2 — Real backend
- [ ] Supabase Auth + workspace-scoped services/resources/bookings with RLS
- [ ] Server-side availability in IANA timezone; timestamptz storage
- [ ] Postgres exclusion constraint against overlapping confirmed bookings
- [ ] Idempotent reservation endpoint for retries/concurrent slot picks
- [ ] Tests: unit for core rules + integration for the main flow
- [ ] Full i18n string coverage (Phase 1 covers shell + key labels), theme kept

## Phase 3 — Integrations & depth
- [ ] Resend confirmations, cancellations and reminders from server jobs
- [ ] Payments/deposits, cancellation policy, buffer rules
- [ ] Calendar sync (Google/Outlook) and public booking page

## Phase 4 — Ship
- [ ] Deploy preview + production (zero-spend tier first), error monitoring
- [ ] README screenshots/demo GIF, honest status badges, CHANGELOG + v1.0 tag
- [ ] Accessibility + performance pass as a real user (mobile included)

## Data model sketch (from README)
- `services(id, workspace_id, duration_minutes, buffer_minutes, price)`
- `availability_rules(id, resource_id, weekday, local_start, local_end, timezone)`
- `bookings(id, workspace_id, resource_id, service_id, starts_at, ends_at, status, idempotency_key)`

## Risks / open questions
- Confirm target user + one core workflow before Phase 2 scope grows.
- Any paid service needs explicit approval first (zero-spend rule).
- Dummy data only until auth + tenant scoping land — never enter real data in Phase 1.
