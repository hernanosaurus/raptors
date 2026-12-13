---
description: Respond to a live production incident — triage severity, isolate blast radius, identify immediate mitigations, root-cause the failure, produce an engineering diagnosis and a customer-readable RCA, then file an incident record and harden against recurrence. The "prod is on fire" pipeline.
argument-hint: <incident description / error logs / customer message / alert text>
---

You are orchestrating the **/raptors:incident** pipeline for:

> $ARGUMENTS

The goal is to go from "something's broken" to "we know what happened, we've stopped the bleeding, and we won't do it again." No fix is applied during triage — fix goes through `/raptors:fix` after the incident is stabilized. If this is a known bug (not an active outage), use `/raptors:rca` instead (diagnosis + stakeholder write-up without the triage urgency).

## Stages

### 1. incident-responder — triage

Invoke the **incident-responder** with the full incident description (logs, error messages, customer reports, alerts — everything the user provided).

- Output: severity classification (P0–P3), blast radius, immediate mitigation steps, ranked hypotheses, and a debugger brief.
- If the responder returns `needs-info`: surface the question to the user immediately — do NOT proceed until answered. Time matters, but guessing is worse.
- **Act on mitigations now.** If the incident-responder listed immediate mitigations, present them to the user as a prioritized checklist. Wait for the user to confirm which ones to execute before proceeding — mitigations may involve config changes, feature flags, or rollbacks that the user must authorize.

### 2. debugger — root cause

Invoke the **debugger** with the incident-responder's full output (brief + symptoms + ranked hypotheses).

- Feed the debugger all log lines, stack traces, and suspected files from the responder's brief.
- Output: `root-cause-found | cannot-reproduce | needs-info`
- If `cannot-reproduce`: proceed with what's known. Label the root cause as "unconfirmed" in the RCA. Document what evidence is missing.
- If `needs-info`: surface the question to the user and wait.

### 3. Customer-readable RCA (you, the orchestrator)

Take the debugger's diagnosis and produce a stakeholder-facing summary. Write for a non-technical business stakeholder — smart, worried, wants to understand without a translator.

**Rules:**
- **Lead with what happened, in one plain sentence** — no jargon, no filenames.
- **State the impact** — who was affected, when, for how long (use numbers if available; "still measuring" if not).
- **Name the cause in plain language** — one sentence. Translate technical causes: "a component that talks to <X> stopped responding correctly when <plain condition>."
- **What we've done since detecting it** — bullet points, past tense, specific. Include any mitigations already applied.
- **What we're doing next** — the fix + timeline. Give a date range, not "soon."
- **How we'll prevent this** — one sentence about the durable change.
- No blame, no hedging, no jargon. No emojis. Fit on one screen.

### 4. hardener — durable guard (CONDITIONAL)

If the debugger confirmed a root cause, invoke the **hardener** with the root cause + blast radius.

- Output: `rule-proposed | test-recommended | no-durable-guard`
- If `rule-proposed`: present the proposed lint/config change to the user. Do NOT apply it automatically — incident mode is not the time for config changes without review. File it as a backlog item instead (via step 5).
- If `test-recommended`: surface in the final report and file a backlog item.
- If `no-durable-guard`: skip.

### 5. scribe — incident record

Invoke the **scribe** (per-run mode) to write the incident record to `.claude/docs/findings/NNNN_<slug>.md`.

Include:
- Full incident-responder output
- Full debugger diagnosis
- Customer-readable RCA
- Mitigations applied (confirmed by user in step 1)
- Hardener output (if fired)
- Status: `pending` (fix not yet applied) or `done` (if the fix was applied before this pipeline ran)

If the hardener proposed a guard, file it as a backlog item: `.claude/docs/backlogs/NNNN-bug-<slug>.md` with `type: bug`, `priority: high`, `found_by: debugger`, and the hardener's recommendation in the notes.

## Rules

- **No fix is applied.** This pipeline produces diagnosis + communication + record. Fixes go through `/raptors:fix <root cause from this output>` — reference the finding file.
- **Mitigations require user authorization.** Present them, wait for confirmation, then report what was or wasn't applied.
- **Evidence over hypothesis.** The customer summary can only claim what the debugger confirmed. Uncertainty is stated explicitly, not smoothed over.
- **P0/P1 urgency means short messages.** Don't write paragraphs when the user needs a checklist.

## Final report

```
## Incident response — <one-line title>

### Severity
P0 / P1 / P2 / P3 — reason

### Mitigations applied
- <action taken> (confirmed by user) | none applied

### For stakeholders (60-second read)
**What happened.** One sentence.
**Who was affected.** Scope + timeframe.
**Why.** One plain-language sentence.
**What we've done since.** 2–4 bullets, past tense.
**What's next.** Fix + date range.
**How we'll prevent it.** One sentence.

### For engineering (full diagnosis)
<debugger output verbatim: Symptom · Reproduction · Root cause · Blast radius · Suggested fix · Test surface>

### Hardened
<lint rule proposed / regression test recommended / no durable guard / skipped — debugger couldn't confirm root cause>

### Incident record
`.claude/docs/findings/NNNN_<slug>.md`

### Next step
Run `/raptors:fix "<root cause summary>"` to apply the fix. | Resolve open questions first (see above). | No fix needed (misconfiguration corrected via mitigation).
```
