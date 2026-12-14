---
status: pending
type: bug
priority: high
title: Notification timestamps off by one hour during DST transitions
date: 2025-03-13
found_by: tester
severity: high
---

> **Sample file — safe to delete.** Reference example of a `backlogs/` bug ticket.
> Fictional project ("Lantern"); nothing here applies to your code. Real tickets land as
> `NNNN-bug-<slug>.md` starting at `0001`; samples have no numeric prefix.

## Goal
Expected: notification `delivered_at` reflects the wall-clock time the webhook fired, in UTC.
Actual: during the spring-forward DST transition on 2025-03-09, deliveries between 02:00–03:00 local time were stamped with the pre-transition hour, making them appear to have been delivered an hour before the request was received.

## Acceptance criteria
- [ ] `delivered_at` is always derived from `Date.now()` / `new Date().toISOString()` at write time, never from local-time arithmetic.
- [ ] Added a test that stubs the clock across a DST boundary (both directions) and asserts stamps are monotonic.
- [ ] Spot-checked the two other timestamp fields (`queued_at`, `attempted_at`) for the same bug — fix or confirm safe.
- [ ] Audit query added to `scripts/audits/` that flags any row where `delivered_at < queued_at`.

## Notes
- Reproduces at `workers/notifier.ts:144` — uses `date-fns` `set()` with a local-time construction before converting to UTC.
- Three customer tickets (#2101, #2109, #2114) traced to this.
- Steps to reproduce: set system TZ to `America/New_York`, freeze clock at `2025-03-09 01:59:55`, enqueue a delivery, advance clock to `2025-03-09 03:00:05`, inspect `delivered_at`.

## Progress
- 2025-03-13: captured after tester reproduced from ticket #2101
