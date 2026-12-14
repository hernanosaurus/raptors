---
date: 2025-03-14
pipeline: ship
task: Add rate limiting to the /notify endpoint
---

> **Sample file — safe to delete.** This is a reference example of a per-run `notes/` entry
> so the scribe and other agents can see the expected shape, tone, and level of detail.
> It uses a fictional "Lantern" notification-delivery SaaS as the running example; nothing
> here applies to your project. Numbering: real entries start at `0001` — samples have no
> numeric prefix so they don't collide.

## What changed
- Added `rateLimiter` middleware on `/notify` (10 req/sec per API key, token bucket, in-memory).
- New config block in `config/limits.ts` — defaults live there, env overrides win.
- 429 responses now include `Retry-After` header and a structured error body.

## Non-obvious things learned
- The existing `middleware/auth.ts` resolves the API key **before** any rate check could run, so the limiter had to sit downstream of auth (not upstream, as the planner initially proposed). Reversed in the plan, worked first try.
- `express-rate-limit`'s default store is per-process — fine for our single-node deploy today, but we'll need Redis when we go multi-node. Flagged as backlog item 0041.
- Token bucket > fixed window for this use case: customers batch-upload at the top of each minute and fixed windows gave them false 429s at the boundary.

## Follow-ups
- Backlog 0041 — swap in-memory store for Redis before multi-node rollout.
- Decide whether to expose current bucket state on `/notify/limits` for customer dashboards (not in scope for this ticket).
