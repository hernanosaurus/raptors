---
status: partial
topic: How notification delivery retries work end-to-end
pipeline: explore
date: 2025-03-10
---

> **Sample file — safe to delete.** Reference example of a durable `findings/` entry from
> `/raptors:explore` or `/raptors:rca`. Fictional project ("Lantern"), nothing here applies
> to your code. Real entries start at `0001_<slug>.md`; samples have no numeric prefix.

## Summary
Retries are handled in two independent places — the HTTP client (`lib/http.ts`) does 3 retries with exponential backoff on 5xx/network errors, and the queue worker (`workers/notifier.ts`) re-enqueues failed jobs up to 5 times before dead-lettering. There is no coordination between them, which means a single failed delivery can trigger up to 15 real attempts against the downstream provider.

## Key files
- `lib/http.ts:42` — HTTP client retry policy (3x, exp backoff, retries 5xx + ECONNRESET).
- `workers/notifier.ts:118` — queue-level retry loop (5x, 30s / 2m / 10m / 1h / 6h).
- `workers/notifier.ts:190` — dead-letter queue write.
- `config/providers.ts:22` — per-provider retry overrides (currently unused — Twilio and SendGrid both use defaults).

## How it works
A `/notify` request enqueues one job per recipient. The worker pulls the job, calls the provider via `lib/http.ts`. If the HTTP client exhausts its 3 retries, it throws; the worker catches the throw and re-enqueues with a backoff. If the worker exhausts its 5 re-enqueues, the job lands in the DLQ and PagerDuty fires.

## Gotchas
- The HTTP client's retries are silent — no log line per attempt, only on final failure. If you're debugging "why did we hit the provider 15 times?", you won't see the first 10 in the logs.
- Provider-side idempotency keys **are** sent (`X-Idempotency-Key`), so the duplicate attempts don't cause duplicate messages — but they do count against the provider rate limit, which has bitten us during provider-side incidents (see finding 0004).
- The DLQ has no automatic replay; recovery is manual via `scripts/replay-dlq.ts`.

## Open questions
- Should the HTTP-client-level retries be disabled for the notifier path, leaving all retry logic at the queue level? Would simplify reasoning but is a behavior change for other callers of `lib/http.ts`.
- No metric currently distinguishes "HTTP retry" from "queue retry" in Datadog — we can't answer "what % of deliveries hit the provider more than once?" without instrumenting.
