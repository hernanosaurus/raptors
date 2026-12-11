---
description: Run every pending and in-progress backlog item autonomously — features, bugs, and debt all live in one queue (.claude/docs/backlogs/). Loops /raptors:ship over each item, files newly discovered bugs and debt back into the same queue, lets high-priority bugs interrupt the feature flow, hardens against repeat bugs, pauses only for genuine blockers, and appends a plain-language run summary when done.
argument-hint: (no arguments — picks up from the backlog)
---

You are orchestrating the **/raptors:build** pipeline — an autonomous loop that works the unified backlog (`.claude/docs/backlogs/`), where **features, bugs, and tech debt all share one queue**. The filename convention is `NNNN-<type>-<slug>.md` so the type is visible at a glance; the frontmatter has `type:` (`feature | bug | debt`) and `priority:` (`high | medium | low`).

Goal: get through as much of the backlog as possible without interrupting the user, learn from every bug fix (via the hardener) so the loop stops re-introducing the same class of mistake, and pause only when a decision genuinely cannot be made without the user.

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

### Step 2 — Ship it
Invoke **`/raptors:ship`** with the backlog item's title + file path as the task description. Pass the full file content so the shipper has `type`, `priority`, goal, **acceptance criteria**, notes, and any debugging context. `/raptors:ship` itself handles planner → coder → tester → (verifier, if frontend) → (debugger, if bug-found) → (security) → reviewer → (hardener, if the debugger fired) → scribe, so the hardener learning loop AND the browser verification happen naturally inside ship. You do NOT re-invoke them out here — ship already did them when it mattered.

**Acceptance criteria drive the status flip.** The scribe inside ship checks each criterion box based on the verifier's output (frontend items) or the ship summary (backend items). All boxes checked → `done`. Some boxes checked → `partial`, and the unchecked ones stay open — the next pass of the loop will pick the ticket back up and ship the rest.

### Step 3 — Evaluate the result

**A) SHIPPED** — task completed cleanly, all acceptance criteria met.
- Move on. (The scribe inside ship already flipped the backlog status to `done` and recorded anything worth capturing.)

**A2) SHIPPED-PARTIAL** — build and verification ran, but one or more acceptance criteria couldn't be met (verifier hit `spec-not-met` beyond the retry cap, or a criterion is blocked by missing info).
- The scribe inside ship flipped the ticket to `partial` with the unchecked boxes still open. Treat this like `SHIPPED` — move on. The next pass of the loop will pick the ticket back up if it's still the highest-priority `partial`/`pending` item. If the partial outcome needs a product decision (not just more code work), surface it per outcome F.

**B) Pre-existing bug surfaced during ship** — ship's output notes the debugger fired on an `outside-diff` cause and the fix landed in the same PR.
- Nothing extra to do here — ship already fixed it in-flight and the hardener may have proposed a guard. Move on.

**C) A separate, non-blocking bug found that was NOT fixed in this ship** (e.g. the tester noticed a second symptom; the reviewer flagged a tangentially related issue):
- **Do not stop.** Invoke the **scribe** to file it as a new backlog item: `.claude/docs/backlogs/NNNN-bug-<slug>.md`, `type: bug`, `priority:` chosen by this triage rule:
  - `high` — breaks a core user flow, data loss, security-adjacent, or blocks another backlog item.
  - `medium` — wrong behavior in a non-critical path, or a flaky area the next shipper will trip on.
  - `low` — cosmetic, edge case, or already has a workaround.
- Include `found_by:`, suspected `path:line`, repro steps, and which backlog item surfaced it. Then continue — the loop will pick it up when its priority comes due (or immediately, if `high`, via step 1's re-check).

**D) Tech-debt discovered during ship** (duplicated logic, dead code, drift from conventions, oversized module touched during the change):
- Invoke the **scribe** to file it as: `.claude/docs/backlogs/NNNN-debt-<slug>.md`, `type: debt`, `priority:` usually `low` or `medium` (debt rarely interrupts; set `high` only if it actively blocks a pending feature).
- Record `severity:` on the file for context, but priority is what drives the queue.
- Continue.

**E) Blocking issue — but you can resolve it yourself** (ambiguous plan, missing dependency you can install, a conflict you can reason through):
- Resolve it autonomously. Prefer invoking a single agent (planner, architect, coder) over spinning up a full command pipeline.
- Record the call: invoke the **scribe** to write `.claude/docs/decisions/NNNN_<slug>.md` explaining what you decided and why.
- Continue the task from where it was blocked.

**F) Blocking issue — you genuinely cannot decide** (requires product judgment, user preference, or information you don't have):
- **Pause the loop.**
- Ask the user a single, plain-language question. No jargon — frame it as a real choice a non-technical person can weigh:
  - Bad: "Should I use optimistic locking or a serializable transaction for the inventory update?"
  - Good: "To prevent two users from buying the last item at the same time, I can either reject the second purchase instantly (faster) or let both go through and refund one automatically (friendlier). Which feels right for your store?"
- Wait for the answer. Once answered, resume the loop from the blocked item.

## Token-saving rules (follow these strictly)

- **Don't call `/raptors:fix` as a standalone from inside build** — if a bug surfaces during ship, ship already handles it (debugger + coder + tester + hardener). If you choose to fix a *newly-filed* bug backlog item in this same run, run it through `/raptors:ship` again — ship's hardener gate is what makes the loop learn.
- **Don't re-run stages ship already ran.** Ship's reviewer passed → don't re-review out here.
- **Skip the security-reviewer gate** on items that clearly don't touch sensitive surfaces (ship already applies this rule internally; don't double-invoke).
- **One scribe call per task** — batch any note + new-backlog-item + status flip + decision write into a single scribe invocation per task, not multiple.

## After the loop

Once all queue items are processed (or the queue is empty after paused items resume), invoke the **scribe** to write or append to the build log.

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

- **No git operations.** The user commits.
- **Never skip a `pending` item silently.** If prioritization pushes something to the back of the queue, that's fine — but every item must get its turn or be explicitly reported as not reached.
- **Preserve `depends_on:` order** within any priority tier — dependencies trump tier ordering.
- **Prioritization recomputes each iteration** (step 1) — a high-priority bug filed mid-run can jump ahead of the next queued feature.
- **One question at a time.** If multiple blockers stack up, queue them and ask together in one numbered message.
