---
description: Translate raw customer input — an angry email, confusing Slack thread, support ticket, Loom transcript, or call notes — into a clean engineering brief before handing off to /raptors:fix or /raptors:rca. Use when the starting material is a customer message rather than a structured bug report.
argument-hint: <paste the customer message, ticket, email, or Slack thread>
---

You are orchestrating the **/raptors:support** pipeline for:

> $ARGUMENTS

The goal is to go from messy customer language to a clean engineering brief — without losing what the customer actually said, and without acting on a misread of what they need.

## Stages

### 1. support-liaison — translate

Invoke the **support-liaison** with the full customer artifact (paste as-is — do not summarize or clean it up before handing it over; the liaison needs the raw signal).

- Output: `brief-ready | needs-more-context | not-a-technical-issue | needs-clarification`
- If `needs-more-context`: stop and tell the user exactly what to ask the customer before this pipeline can proceed.
- If `not-a-technical-issue`: stop and report the category (billing / feature request / policy / general question) so the user can route it correctly. Do not force it into a bug shape.
- If `needs-clarification`: stop and ask the user for the missing context.
- If `brief-ready`: continue.

### 2. Route to the right next pipeline

Based on the liaison's output and `Suggested next step`:

| Liaison suggests | What to do |
|---|---|
| Run `/raptors:fix` | Invoke `/raptors:fix "<translated problem>"` with the liaison's brief as the starting input. The debugger now has a structured repro instead of a customer rant. |
| Run `/raptors:rca` | Invoke `/raptors:rca "<translated incident>"` — for incidents that are already resolved and need a customer-readable write-up. |
| Reply to customer first | Stop here. Present the clarifying question the liaison drafted. Wait for the user to confirm sending it, then resume when the customer replies. |
| Route to billing/success/product | Stop here. Report the routing recommendation. No technical pipeline needed. |

### 3. scribe — record (CONDITIONAL)

If the pipeline continued to `/raptors:fix` or `/raptors:rca`, invoke the **scribe** to append the liaison's brief to the fix or RCA note — so the incident record includes both the technical diagnosis and the customer's original words.

If the pipeline stopped at routing or clarification, no scribe call needed.

## Rules

- **Never clean up the customer artifact before handing it to the liaison.** The raw wording is data — the liaison needs to separate signal from noise themselves.
- **One clarifying question at a time.** If the liaison flagged a question, surface only that one. Don't pile on.
- **No PII in scribe output.** The liaison redacts PII in its brief; the scribe records the brief, not the raw artifact.

## Final report

```
## /raptors:support result

**Customer artifact:** one-line description (e.g. "3-email thread from enterprise customer, 2026-12-14").
**Liaison verdict:** brief-ready | needs-more-context | not-a-technical-issue | needs-clarification
**What they actually need:** one sentence from the liaison brief.
**Emotional temperature:** calm | frustrated | churn-risk | public-escalation

**Routed to:** /raptors:fix | /raptors:rca | awaiting customer reply | billing/success/product

**Next step:** what the user should do right now — one line.
```
