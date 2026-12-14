---
status: done
title: Customer handoff — Lantern notification delivery
pipeline: handoff
date: 2025-03-14
completed: 2025-03-14
---

> **Sample file — safe to delete.** Reference example of a `handoffs/` entry produced by
> `/raptors:handoff`. Fictional project ("Lantern"); nothing here applies to your product.
> Real handoffs land as `NNNN_<slug>.md` starting at `0001`; samples have no numeric prefix.

## Customer handoff — Lantern notification delivery

**Last updated:** 2025-03-14 — v1.4

### What this is
Lantern delivers your transactional notifications (SMS, email, webhook) to your customers reliably, and keeps you informed when something goes wrong.

### What it does for you
- Sends SMS, email, and webhook notifications from your application through one API.
- Automatically retries failed deliveries with backoff — most transient failures recover without you noticing.
- Deduplicates retries using your idempotency keys, so your customers don't get the same message twice.
- Dead-letters any delivery that fails permanently and alerts your on-call contact.
- Gives you a dashboard showing delivery status, failure reasons, and provider-side issues.

### How to use it
1. Generate an API key in the Lantern dashboard (your admin does this once).
2. Add the key to your application's environment as `LANTERN_API_KEY`.
3. POST your notifications to `https://api.lantern.app/notify` with a recipient, channel, and message body.
4. Include an `Idempotency-Key` header on each request so retries don't produce duplicates.
5. Check the dashboard any time for a live view of what's being delivered.

### What to watch for
- Delivery success rate drops below 95% for more than 10 minutes → provider-side issue or bad data in requests; we'll have paged already but worth a glance.
- Any notification stuck in "retrying" for more than 6 hours → it's about to dead-letter; check if the recipient address or webhook URL is still valid.
- "Rate limit exceeded" responses from our API → you're sending faster than your plan allows; batch your requests or upgrade.

### What it doesn't do (yet)
- No bulk scheduling (e.g. "send this to 100k people at 9am tomorrow"). One request = one delivery, now.
- No templating language — bring the final rendered message body. We don't substitute variables for you.
- No native WhatsApp or Push channels. Roadmap for Q3.
- Dashboard shows the last 30 days only. Older history is in our logs; ask us for exports.

### When to contact us
- Dashboard shows a provider-side incident lasting more than 30 minutes.
- You see deliveries succeed in the API response but never arrive at the recipient.
- You need to replay a batch of dead-lettered notifications.
- Your rate limit needs to be raised for a planned campaign.

**Not necessary to contact us for:**
- Individual failed deliveries — check the dashboard's "Why did this fail?" column first.
- API key rotation — do it yourself from the dashboard.
- Rate-limit 429s during normal operation — slow down your sends or batch.

---

### Internal notes (not for the customer)
Researcher's cited map:
- `services/notify.ts:88` — request intake and validation.
- `workers/notifier.ts` — delivery worker with retry + DLQ.
- `lib/http.ts:42` — HTTP-level retries (finding 0003 — note interaction with worker retries).
- `dashboards/delivery.tsx` — dashboard "Why did this fail?" column.
- Idempotency key TTL: 7 days. Documented in `config/idempotency.ts`.
- Rate limit defaults: 10 req/sec per API key. Enterprise plans override via `config/limits.ts`.
- WhatsApp + Push are on the Q3 roadmap per the strategist's phase plan.
