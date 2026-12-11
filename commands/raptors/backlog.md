---
description: File tickets — turn an idea, list, or epic into backlog files under .claude/docs/backlogs/ (status: pending). Features by default; pass --bug or --debt to file a different type. No code, no plan.
argument-hint: <one idea, or a list/epic to break down> [--feature | --bug | --debt] [--priority high|medium|low]
---

You are orchestrating the **/raptors:backlog** pipeline for:

> $ARGUMENTS

Goal: capture buildable work as backlog files under `.claude/docs/backlogs/`. **No implementation, no plan** — just well-formed tickets a human (or a later `/raptors:ship` or `/raptors:build`) can pick up. Delegate via the Agent tool.

## Parse flags

Strip these from the argument before passing it on:
- `--bug` → `type: bug`. (A ticket about something broken.)
- `--debt` → `type: debt`. (A ticket about cleanup / cruft.)
- `--feature` (or no type flag) → `type: feature`. **Default.**
- `--priority high|medium|low` → sets `priority:`. Default: `medium`. Bugs that break a core flow or block other work should be `high`; debt rarely needs more than `low`/`medium`.

State the chosen type and priority in the final report.

## Stages

1. **strategist** — decide SCOPE vs DECOMPOSE from the input:
   - SCOPE mode when the input is a single ticket's worth of work → produce one scoped task (goal, in/out scope, acceptance criteria).
   - DECOMPOSE mode when the input is a list, epic, or product-sized ask → produce an ordered backlog of independently-shippable tasks, each with acceptance criteria and dependencies, plus an MVP cut line if relevant.
   - **Acceptance criteria are mandatory on every ticket** — concrete, checkable items (behavioral, measurable, or visual) the verifier can confirm against the running product. "Add settings page" is not a ticket; "settings page with name/email/password fields, Save button disabled until changed, success toast on save, accessible at /settings" is.
   - If the input is too terse to produce real criteria, return `needs-clarification` and ask the user the narrowest questions to fix it. Do not file vague tickets.
   - If it returns `needs-clarification`, stop and ask the user. Don't guess product decisions.
2. **scribe** (per-run mode) — write **one file per task** to `.claude/docs/backlogs/NNNN-<type>-<slug>.md` using `templates/backlog.md.template`. Numbering continues from the highest existing prefix in that directory (shared across all three types — it's one queue). All new tasks start `status: pending`, with the `type:` and `priority:` parsed above. Set `phase:` when the strategist marked one (MVP / post-MVP / phase-2 / …). Fill `depends_on:` for any inter-task dependencies the strategist called out. For bugs/debt: fill `found_by:` and `severity:` if known. **Copy the strategist's acceptance criteria verbatim into the `## Acceptance criteria` section as `- [ ]` checkboxes** — this is the contract the verifier will walk when the ticket ships.

## Rules

- **No code, no implementation plan.** Neither agent chooses libraries, files, or approach. That's `/raptors:triage` (plan) or `/raptors:ship` (build).
- **Every ticket is buildable.** Each file must have a filled-in `## Acceptance criteria` checklist — vague tickets are why backlogs rot, and the verifier can't walk a checklist that isn't there.
- **Don't duplicate.** Scribe reads existing backlog files first; if a proposed task overlaps an existing `pending` one (any type), merge rather than create.
- **No git operations.** The human commits.

## Final report

```
## /raptors:backlog result

**Input:** one-line restatement.
**Type:** feature | bug | debt
**Priority:** high | medium | low
**Mode:** scope | decompose
**Filed:** N ticket(s)
  - `.claude/docs/backlogs/NNNN-<type>-<slug>.md` — title (phase, depends_on if any)
  - ...
**MVP cut line:** which tickets make the first milestone (decompose mode only).
**Next:** "run `/raptors:triage NNNN` to plan a ticket, `/raptors:ship NNNN` to build one, or `/raptors:build` to work the whole queue."
```
