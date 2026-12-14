---
status: pending
type: debt
priority: low
title: Consolidate three near-duplicate HTTP retry helpers
date: 2025-03-11
found_by: reviewer
severity: low
---

> **Sample file — safe to delete.** Reference example of a `backlogs/` debt ticket.
> Fictional project ("Lantern"); nothing here applies to your code. Real tickets land as
> `NNNN-debt-<slug>.md` starting at `0001`; samples have no numeric prefix.

## Goal
Three retry helpers exist (`lib/http.ts`, `workers/retryable.ts`, `integrations/providerClient.ts`) that implement nearly identical logic with small drift (jitter in one, not the others; different backoff curves). Collapse to one shared helper so the retry contract is single-sourced.

## Acceptance criteria
- [ ] One `withRetry()` helper in `lib/retry.ts` with explicit options (max, backoff, jitter, retryable predicate).
- [ ] Both `lib/http.ts` and `integrations/providerClient.ts` call the shared helper.
- [ ] `workers/retryable.ts` deleted; its one caller (`workers/sync.ts`) migrated to the shared helper.
- [ ] No behavior change — existing tests still pass with no modifications to assertions.

## Notes
- `workers/retryable.ts:28` — the odd one out; uses linear backoff instead of exponential. Need to check with the author (git blame: added for the Shopify sync path 8 months ago) whether that was intentional before removing.
- Cost of leaving it: every retry-related bug report requires reading three files to confirm which path is in use.
- Not urgent — nothing broken, just friction when touching retry logic.

## Progress
- 2025-03-11: filed by reviewer during ship of ticket 0036
