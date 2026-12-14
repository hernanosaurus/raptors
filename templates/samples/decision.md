# 0003 — Use PostgreSQL LISTEN/NOTIFY for the notification queue instead of Redis

- **Date:** 2025-03-08
- **Status:** accepted

> **Sample file — safe to delete.** Reference example of a `decisions/` ADR. Fictional
> project ("Lantern"); nothing here applies to your architecture. Real ADRs land as
> `NNNN_<slug>.md` starting at `0001`; samples keep the leading number for authenticity
> but live in `.claude/docs/samples/` so they don't collide with real decisions.

## Context
We needed a job queue for the notifier worker. The notifier handles ~50k deliveries per day today, with a projected 10x over the next 12 months. Options on the table were Redis (with Bull / BullMQ), SQS, and PostgreSQL's built-in LISTEN/NOTIFY with a queue table. We already run Postgres as our primary store; adding Redis would mean a new piece of infrastructure to monitor, back up, and secure.

## Decision
Use PostgreSQL LISTEN/NOTIFY with a `delivery_jobs` table for the queue. Workers `SELECT ... FOR UPDATE SKIP LOCKED` to pull jobs, and the application fires `NOTIFY` on insert so idle workers wake immediately instead of polling.

## Alternatives considered
- **Redis + BullMQ** — most mature option, great tooling, but adds a new service to our ops surface. Rejected for operational cost at current scale. Revisit if sustained throughput exceeds 10k deliveries/hour.
- **SQS** — zero-ops, great durability, but adds a cross-service hop and latency, and we lose transactional enqueue (we can't enqueue a job in the same transaction as the business write). Rejected.
- **Plain polling of the queue table (no LISTEN/NOTIFY)** — simpler code, but 1-5s latency between enqueue and pickup during idle periods. Rejected because the webhook contract commits us to <2s median delivery.

## Consequences
**Easier:**
- One less piece of infrastructure to run.
- Transactional enqueue: a business write and its notification job commit or roll back together.
- Visibility: we can inspect the queue with the same tools we inspect everything else (psql, our existing dashboards).

**Harder:**
- Postgres connection pool now carries the queue load — each worker holds a long-lived `LISTEN` connection. We've sized the pool for current + 2x headroom.
- Fan-out to many consumers is weaker than Redis. Not a problem today (one worker type), may become one if we add parallel processing paths.
- No built-in retry/backoff machinery — we had to write our own in `workers/notifier.ts`. Battle-tested now; was the single largest source of bugs during the first two weeks.

**Revisit when:** sustained queue depth exceeds 1000 jobs for more than 5 minutes during normal operation, OR we add a second distinct worker type that would benefit from Redis's pub/sub fan-out.
