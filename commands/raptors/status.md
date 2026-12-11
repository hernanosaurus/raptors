---
description: Show project progress at a glance — what's shipped, what's in flight, and what's next from the unified backlog (features, bugs, debt). Read-only.
argument-hint: (none)
---

You are reporting project status. **Read-only — change nothing.**

## Steps

1. **Read the backlog.** List `.claude/docs/backlogs/*.md` (seeded by `/raptors:kickoff`, grown by `/raptors:backlog`, `/raptors:debt`, and bugs filed by `/raptors:build`/`/raptors:ship`, kept current by the scribe). Each file's filename `NNNN-<type>-<slug>.md` and `type:` frontmatter show whether it's a `feature`, `bug`, or `debt` item. Group by `type:` first, then `status:` (`done`, `in_progress`, `partial`, `pending`), then `priority:` (high → medium → low). For features, also note the `phase:`. **For `partial` items, read the `## Acceptance criteria` section and list the unchecked boxes** — those are the open work, and surfacing them is what makes `partial` actionable instead of mysterious. If the directory is empty or missing, say so and suggest `/raptors:kickoff` (new project) or that this project isn't tracking a backlog.
2. **Cross-check reality.** Glance at recent git history and the codebase to confirm the file statuses reflect what's actually been built (flag drift if a file says `pending` but the code shows it shipped, or vice-versa).
3. **Summarize** concisely.

## Final report

```
## Project status

### Features
**Done:** [0001] …, [0002] …  (count)
**In progress:** [00XX] … (if any)
**Partial (open work left):** [00YY] — unchecked criteria:
  - [ ] <criterion still open>
  - [ ] <criterion still open>
**Next up:** [00ZZ] — one-line goal (lowest-numbered `pending` in the earliest phase).
**Remaining by phase:** MVP: N · post-MVP: M · …

### Bugs
**Open (high):** [00XX] … (count)
**Open (medium/low):** [00YY] … (count)
**Fixed:** N
(or "none open" if the queue is clear)

### Debt
**Open (high/medium):** [00XX] … (count)
**Paid down:** N
(or "none open" if the queue is clear)

### Drift
- anything where a backlog file's status and the code disagree (or "none")

### Suggested next
- "run `/raptors:build` to work the queue in priority order", or
- "run `/raptors:ship 00YY` to ship the highlighted next feature", or
- "run `/raptors:ship 00ZZ` to fix the top-priority open bug"
```
