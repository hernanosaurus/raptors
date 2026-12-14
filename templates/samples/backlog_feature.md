---
status: pending
type: feature
priority: medium
title: Per-customer webhook signing secrets
phase: post-MVP
date: 2025-03-12
---

> **Sample file — safe to delete.** Reference example of a `backlogs/` feature ticket.
> Fictional project ("Lantern"); nothing here applies to your code. Real tickets land as
> `NNNN-feature-<slug>.md` starting at `0001`; samples have no numeric prefix.

## Goal
Each customer gets their own webhook signing secret (rotatable), replacing the single shared secret we use today. Customers can verify incoming webhooks are from us without us distributing one master key.

## Acceptance criteria
- [ ] Each customer row has a `webhook_secret` column, generated on customer creation.
- [ ] Outgoing webhook requests include an `X-Lantern-Signature` header = HMAC-SHA256(secret, body).
- [ ] Customers can rotate their secret from the dashboard — old secret keeps working for a 24h grace window, both signatures sent during that window.
- [ ] Rotation emits an audit log entry (`webhook.secret.rotated`).
- [ ] Documentation page added at `/docs/webhooks/signing` with Node + Python verification snippets.
- [ ] Existing customers migrated: backfill script generates secrets for all current customers; they continue to work with the legacy shared secret until they rotate.

## Notes
- Depends on 0028 (audit log table) landing first.
- Keep the shared secret path working for at least one release after this ships — some customers verify in Zapier and won't update immediately.
- Don't invalidate secrets on customer deletion — we'd lose the ability to verify any trailing in-flight webhooks.

## Progress
- 2025-03-12: captured from support request #1842 (customer asking how to verify signatures)
