# Phase 1 prototype — Slotwise — Appointment Booking

Self-contained working demo. **Just open `index.html`** in a browser — no install,
no server, no network. Dummy data only; state persists in `localStorage`;
**Reset demo** restores the seed. Language picker EN/HI/AR (Arabic RTL),
theme System/Day/Dark.

## What works
- Weekly-style booking list with service + status filters
- Create booking (service, guest, date, start, timezone label)
- Overlap check against confirmed bookings — conflicting slot is rejected with a fix-it message
- Cancel a booking (frees the slot)
- Stats: today / confirmed / cancelled
- localStorage persistence + reset; EN/HI/AR picker (RTL), System/Day/Dark theme

## What is intentionally not here
Backend, auth, real data, email/payments/notifications — see `../ROADMAP.md`
Phase 2+. Do not enter real personal/customer data.
