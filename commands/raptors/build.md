---
description: Run every pending and in-progress backlog item autonomously — features, bugs, and debt all live in one queue (.claude/docs/backlogs/). Loops /raptors:ship over each item, files newly discovered bugs and debt back into the same queue, lets high-priority bugs interrupt the feature flow, hardens against repeat bugs, auto-commits per shipped item so the loop stays truly autonomous, pauses only for genuine blockers, and appends a plain-language run summary when done.
argument-hint: [--no-auto-commit]
---

You are orchestrating the **/raptors:build** pipeline — an autonomous loop that works the unified backlog (`.claude/docs/backlogs/`), where **features, bugs, and tech debt all share one queue**. The filename convention is `NNNN-<type>-<slug>.md` so the type is visible at a glance; the frontmatter has `type:` (`feature | bug | debt`) and `priority:` (`high | medium | low`).

Goal: get through as much of the backlog as possible without interrupting the user, learn from every bug fix (via the hardener) so the loop stops re-introducing the same class of mistake, and pause only when a decision genuinely cannot be made without the user.

## How to invoke child pipelines (critical)

This command delegates most work to child pipelines (`/raptors:ship`, `/raptors:schema`, `/raptors:api`). **Do NOT invoke them as slash commands or Skills** — that dumps their full instructions into this context and pollutes the loop. Instead, spawn each child pipeline as a **general-purpose Agent subagent** so it runs in an isolated context window and returns only a bounded summary.

Recipe for every child-pipeline call in this file:

1. Read the child's instructions from disk: `.claude/commands/raptors/<name>.md` (resolve via `raptors where` if the path isn't obvious).
2. Call the `Agent` tool with `subagent_type: "general-purpose"`.
3. In the prompt, paste the child pipeline's full instructions, substitute `$ARGUMENTS` with the actual payload (ticket title, file path, full file content, flags), and add a closing line: *"Execute this pipeline end to end autonomously. Return a short structured summary of the result — do not dump intermediate agent output into your reply."*
4. Wait for the subagent to return. Treat its summary as the pipeline result — do not re-run stages it already ran.

Agent calls (planner, coder, tester, scribe, etc.) also go through the `Agent` tool, same pattern, but with the matching specialist `subagent_type` where defined. The point is the same: child context stays isolated, parent context stays clean.

**Never** type the literal string `/raptors:<name>` as if it's an executable call. It's a reference for the reader — the actual dispatch is always via the `Agent` tool.

## Parse flags

- `--no-auto-commit` → skip the per-item auto-commit step. Useful when you want to review the whole run as one big diff before committing (opposite of the default autopilot behavior). Default: auto-commit is ON for `/raptors:build` — the whole point of the loop is to minimize manual work, and committing per-item is part of that.

State the auto-commit mode in your first message so the user sees which way the loop is running.

## Preconditions

Before the loop starts, run two sanity checks:

1. **Git repo exists.** Run `git rev-parse --is-inside-work-tree` in the project. If it fails, stop and tell the user: "No git repo detected. Re-run `raptors install` (which prompts to init one) or run `git init` manually, then re-run `/raptors:build`." Auto-commits can't work without a repo, and silent no-commit autopilot would be worse than failing fast.

2. **Working tree is clean** (unless `--no-auto-commit`). Run `git status --porcelain`. If it returns anything, pause and ask: "The working tree has uncommitted changes. If I start auto-committing, those changes will get swallowed into the first ticket's commit. Commit or stash them first, then re-run `/raptors:build`. (Or pass `--no-auto-commit` to run without auto-commit and handle the diff manually.)" Do NOT proceed — this is the one failure mode that silently destroys the user's in-progress work, and pausing is cheap.

3. **Permissions check** (unless `--no-auto-commit`). For auto-commit to run without pausing for approval, the project's `.claude/settings.json` must allow `git add -A`, `git commit`, and `git rev-parse`. If the file doesn't exist or these aren't in `permissions.allow`, print once: "Tip: add `git add -A`, `git commit:*`, and `git rev-parse:*` to your `.claude/settings.json` allow list (see `templates/settings.json.template`) so the auto-commit step doesn't pause for approval." Then proceed — this is advisory only, not a stop condition.

## Before you start

1. **Read all files in `.claude/docs/backlogs/`**. Sort by numeric prefix (ascending). Partition them:
   - **Queue:** items with `status: pending` or `status: in_progress`.
   - **Skip:** items with `status: done`, or `status: partial` with no remaining work.

   If the queue is empty, report "Nothing to build — the backlog is clear." and stop.

2. **Order the queue** with this prioritization logic (applied in order):
   - All `priority: high` items first — within that group, bugs before debt before features (unblock then clean then build).
   - Then `priority: medium` — features before bugs before debt (keep momentum; medium bugs/debt aren't urgent enough to interrupt flow).
   - Then `priority: low` — in numeric-prefix order.
   - Within every tier, respect `depends_on:` — anything with an unmet dependency goes after its blocker.

3. **Read `.claude/docs/notes/`** for any existing build log (`pipeline: build`). You will append to it at the end, not create a new one per task.

## Main loop

For each item in the queue, in order:

### Step 1 — Re-check prioritization
Before picking up the next item, scan the queue once for a **new** `priority: high` bug filed by a previous iteration (likely discovered during the last ship). If one exists and it's not already the next item, promote it: do that bug next, then return to where you were. This is the "high-priority bug interrupts feature flow" rule — it only kicks in for `high`, so medium/low bugs ride out the queue in normal order.

### Step 2 — Route it

Before spawning the ship subagent, check how to handle this ticket:

**Check 1 — explicit `design:` frontmatter (set by `/raptors:kickoff`):**
- `design: schema` → spawn the `/raptors:schema` pipeline (via Agent, per the recipe above) with the ticket goal as the payload. When it returns, flip the ticket to `status: done` (the design pipeline's scribe records the output). The implementation ticket that `depends_on:` this one will be picked up next.
- `design: api` → spawn the `/raptors:api` pipeline the same way. Same handling.

**Check 2 — infer from goal/notes (for ad-hoc tickets without `design:` frontmatter):**

| Signal in goal or notes | Pre-ship pipeline | Then |
|---|---|---|
| Creates/modifies a DB table, adds columns, changes types/nullability, adds indexes, needs a migration against live data | spawn `/raptors:schema` with `<goal>` | Pass the planner output from schema as the task payload when you spawn ship |
| Defines a new API endpoint or GraphQL type, changes request/response shape, introduces versioning | spawn `/raptors:api` with `<goal>` | Pass the planner output from api as the task payload when you spawn ship |

For inferred signals: spawn the design pipeline first (Agent subagent), then hand its planner output to the ship subagent. The design pipeline's scribe records the decision; the ship picks up from the plan.

If no signal and no `design:` field, proceed directly to ship.

### Step 2b — Ship it
Spawn the **`/raptors:ship`** pipeline (Agent subagent, per the recipe above). The payload is the backlog item's title + file path as the task description, plus the full file content so the ship subagent has `type`, `priority`, goal, **acceptance criteria**, notes, and any debugging context. The ship pipeline itself handles planner → coder → tester → (verifier, if frontend) → (debugger, if bug-found) → (security) → reviewer → (hardener, if the debugger fired) → scribe, so the hardener learning loop AND the browser verification happen naturally inside ship. You do NOT re-run those stages out here — ship already did them when it mattered.

**Acceptance criteria drive the status flip.** The scribe inside ship checks each criterion box based on the verifier's output (frontend items) or the ship summary (backend items). All boxes checked → `done`. Some boxes checked → `partial`, and the unchecked ones stay open — the next pass of the loop will pick the ticket back up and ship the rest.

### Step 3 — Evaluate the result

**A) SHIPPED** — task completed cleanly, all acceptance criteria met.
- **Auto-commit** (unless `--no-auto-commit`) — see the "Auto-commit" section below for the exact command and message format.
- Then move on. (The scribe inside ship already flipped the backlog status to `done` and recorded anything worth capturing.)

**A2) SHIPPED-PARTIAL** — build and verification ran, but one or more acceptance criteria couldn't be met (verifier hit `spec-not-met` beyond the retry cap, or a criterion is blocked by missing info).
- **Auto-commit** (unless `--no-auto-commit`) — the partial progress is still real work and should land as a checkpoint; the `(partial)` suffix in the commit message makes the status obvious in history.
- The scribe inside ship flipped the ticket to `partial` with the unchecked boxes still open. Treat this like `SHIPPED` — move on. The next pass of the loop will pick the ticket back up if it's still the highest-priority `partial`/`pending` item. If the partial outcome needs a product decision (not just more code work), surface it per outcome F.

**B) Pre-existing bug surfaced during ship** — ship's output notes the debugger fired on an `outside-diff` cause and the fix landed in the same PR.
- Nothing extra to do here — ship already fixed it in-flight and the hardener may have proposed a guard. Move on.

**C) A separate, non-blocking bug found that was NOT fixed in this ship** (e.g. the tester noticed a second symptom; the reviewer flagged a tangentially related issue):
- **Do not stop.** Spawn the **scribe** agent (via the `Agent` tool) to file it as a new backlog item: `.claude/docs/backlogs/NNNN-bug-<slug>.md`, `type: bug`, `priority:` chosen by this triage rule:
  - `high` — breaks a core user flow, data loss, security-adjacent, or blocks another backlog item.
  - `medium` — wrong behavior in a non-critical path, or a flaky area the next shipper will trip on.
  - `low` — cosmetic, edge case, or already has a workaround.
- Include `found_by:`, suspected `path:line`, repro steps, and which backlog item surfaced it. Then continue — the loop will pick it up when its priority comes due (or immediately, if `high`, via step 1's re-check).

**D) Tech-debt discovered during ship** (duplicated logic, dead code, drift from conventions, oversized module touched during the change):
- Spawn the **scribe** agent to file it as: `.claude/docs/backlogs/NNNN-debt-<slug>.md`, `type: debt`, `priority:` usually `low` or `medium` (debt rarely interrupts; set `high` only if it actively blocks a pending feature).
- Record `severity:` on the file for context, but priority is what drives the queue.
- Continue.

**E) Blocking issue — but you can resolve it yourself** (ambiguous plan, missing dependency you can install, a conflict you can reason through):
- Resolve it autonomously. Prefer spawning a single specialist agent (planner, architect, coder) via the `Agent` tool over spinning up a full child pipeline.
- Record the call: spawn the **scribe** agent to write `.claude/docs/decisions/NNNN_<slug>.md` explaining what you decided and why.
- Continue the task from where it was blocked.

**F) Blocking issue — you genuinely cannot decide** (requires product judgment, user preference, or information you don't have):
- **Pause the loop.**
- Ask the user a single, plain-language question. No jargon — frame it as a real choice a non-technical person can weigh:
  - Bad: "Should I use optimistic locking or a serializable transaction for the inventory update?"
  - Good: "To prevent two users from buying the last item at the same time, I can either reject the second purchase instantly (faster) or let both go through and refund one automatically (friendlier). Which feels right for your store?"
- Wait for the answer. Once answered, resume the loop from the blocked item.

## Auto-commit (per item, after SHIPPED / SHIPPED-PARTIAL)

Unless `--no-auto-commit` was passed, commit the work from the just-shipped item before moving on. Autopilot means autopilot — the whole point is to minimize manual bookkeeping between tickets.

**When to commit:**
- After outcome **A** (SHIPPED) or **A2** (SHIPPED-PARTIAL) only.
- **Never** commit on BLOCKED or on any outcome where no files changed (e.g. a no-op ship) — check `git diff --cached --quiet && git diff --quiet` and skip the commit if the tree has nothing to record.
- **Never** push. Push is still a human decision.

**Command:**
```
git add -A
git commit -m "$(cat <<'MSG'
<type>: <ticket title> (NNNN)[<partial suffix>]

- <what landed, one line>
- <what landed, one line>
- <files touched: short list or "see diff" if many>
MSG
)"
```

**Message format rules — keep commit messages simple, bulleted, easy to read:**

1. **Headline:** `<type>: <ticket title> (NNNN)` on the first line, nothing else.
   - `<type>` maps from the ticket's `type:` frontmatter → conventional-commit prefix:
     - `feature` → `feat`
     - `bug` → `fix`
     - `debt` → `chore`
   - `<ticket title>` is the ticket's `title:` frontmatter, lowercased, trimmed.
   - `(NNNN)` is the backlog ID (4-digit prefix from the filename). This is the traceability hook — anyone reading `git log` can find the ticket file.
   - If SHIPPED-PARTIAL, append ` (partial)` after the ID — e.g. `feat: centered confirmation modal (0003) (partial)`.
2. **Blank line, then the body as 2-5 short bullets.** Each bullet is one line, under ~100 characters. Describe *what landed*, not *why* (the ticket file holds the why). No prose paragraphs, no multi-line bullets. If more than 5 bullets would be needed, use 4 bullets plus one line saying `- see diff for full change` — the diff is authoritative anyway.
3. **No trailing noise.** No sign-off, no "Generated by…" line, no co-author tags, no emoji, no issue cross-refs beyond the `(NNNN)` ID. Keep it scannable.

**Example — SHIPPED:**
```
feat: centered confirmation modal (0003)

- Modal.tsx: center via flex, add Cancel/Confirm handlers
- backdrop click + Escape key close the modal
- acceptance criteria met: all 6 boxes checked by verifier
```

**Example — SHIPPED-PARTIAL:**
```
fix: cart total rounds wrong on tax (0007) (partial)

- cart/total.ts: round tax to 2dp before sum
- 2 of 3 criteria met; "handles negative discount" still failing — filed as 0011
- see diff for full change
```

**Example — debt:**
```
chore: paydown oversized auth middleware (0012)

- extract session helpers to auth/helpers/session.ts
- auth/middleware.ts drops from 420 to 180 lines
```

**On commit failure** (pre-commit hook rejects, something unexpected):
- **Do not retry silently.** Do not `--no-verify`. Pause the loop and surface the hook's error verbatim to the user, with the command that failed. The user resolves it (fix the hook, stash the changes, whatever) and re-runs `/raptors:build` — the loop picks up from the same item (still `pending` / `partial`).

**Record the commit in the run log.** Capture the resulting SHA (`git rev-parse HEAD` after each commit) so the final build log can list `- 0003 → <sha> — feat: centered confirmation modal` for traceability.

## Token-saving rules (follow these strictly)

- **Never dispatch child pipelines as slash commands.** Always spawn them via the `Agent` tool (general-purpose subagent) using the recipe at the top of this file. Slash dispatch inlines the child's full instructions into this context and breaks the loop.
- **Don't spawn `/raptors:fix` from inside build** — if a bug surfaces during ship, ship already handles it (debugger + coder + tester + hardener). If you choose to fix a *newly-filed* bug backlog item in this same run, run it through the ship subagent again — ship's hardener gate is what makes the loop learn.
- **Don't re-run stages ship already ran.** Ship's reviewer passed → don't re-review out here.
- **Skip the security-reviewer gate** on items that clearly don't touch sensitive surfaces (ship already applies this rule internally; don't double-invoke).
- **One scribe call per task** — batch any note + new-backlog-item + status flip + decision write into a single scribe invocation per task, not multiple.

## After the loop

Once all queue items are processed (or the queue is empty after paused items resume), spawn the **scribe** agent to write or append to the build log.

The log lives in `.claude/docs/notes/` with `pipeline: build`. If a build log already exists, **append** a new run section rather than creating a new file.

Write it in plain language — the reader may not be technical.

```
---
date: YYYY-MM-DD
pipeline: build
task: build run — <N> items attempted
---

## Run <N> — <YYYY-MM-DD>

### What we shipped
- plain-English summary per item, prefixed with type ([feature] / [bug] / [debt]) — one line each
- include the commit SHA for each item (or "not committed — ran with --no-auto-commit")

### Bugs we found and filed
- `.claude/docs/backlogs/NNNN-bug-<slug>.md` (priority) — one-line symptom, discovered while shipping <item>
- none if clean

### Debt we found and filed
- `.claude/docs/backlogs/NNNN-debt-<slug>.md` (priority) — one-line issue, discovered while shipping <item>
- none if clean

### Guards added (from the hardener inside ship)
- lint rule: which rule + which config, so this class of bug can't silently return
- regression test recommended (consider re-running the relevant ticket with `--test`)
- none if the hardener didn't fire or found nothing worth guarding

### Decisions we made
- Autonomous calls recorded to `.claude/docs/decisions/` — one line each
- none if clean

### Blockers
- Questions that paused the build and the answer given — one line each
- none if none

### What's left
- Backlog items still pending after this run, and why they weren't reached (dependency, user blocker, ran out of queue time, etc.)
- "All clear" if the queue is empty
```

## Stop conditions

- All queue items are `done` or `partial` → write the summary and stop.
- A blocking question is asked → pause. Re-running `/raptors:build` resumes from the first `pending` or `in_progress` item — the loop will skip `done` items and re-prioritize.
- A catastrophic failure (scaffold broken, can't run the project at all) → stop immediately, report what broke, and tell the user what to fix before re-running.

## Rules

- **Auto-commit per item (the only git operation this command runs).** Default ON — the autopilot loop commits each SHIPPED or SHIPPED-PARTIAL item with a small, bulleted message so history stays scannable and rollbacks are per-ticket. Opt out with `--no-auto-commit`. **Never pushes.** Push is still a human decision.
- **This is the one exception to the pack's "no git operations" rule.** Agents never commit. The build *command* commits because its stated purpose is autonomy — committing per item is table stakes for that. `/raptors:ship` still doesn't commit (see its final report for a copy-paste commit line).
- **Never skip a `pending` item silently.** If prioritization pushes something to the back of the queue, that's fine — but every item must get its turn or be explicitly reported as not reached.
- **Preserve `depends_on:` order** within any priority tier — dependencies trump tier ordering.
- **Prioritization recomputes each iteration** (step 1) — a high-priority bug filed mid-run can jump ahead of the next queued feature.
- **One question at a time.** If multiple blockers stack up, queue them and ask together in one numbered message.
