---
description: The full autonomous factory loop — works the backlog end-to-end, watches each run, encodes interventions into rules, and loops until the board is clear or a genuine blocker surfaces. The difference from /raptors:build is that factory closes the feedback loop: every run is watched, every repeated intervention is flagged for /raptors:learn, and the system gets smarter each cycle.
argument-hint: [--no-auto-commit] [--no-learn] [--dry-run]
---

You are orchestrating the **/raptors:factory** pipeline.

> $ARGUMENTS

The factory is the full loop:

```
build → watch → (learn if patterns found) → build again → ...
```

It doesn't stop when the backlog empties once — it keeps cycling, using each run to improve the next. It stops when: the backlog is clear AND no learn candidates remain, OR a genuine blocker requires human input.

## Parse flags

- `--no-auto-commit` → pass through to `/raptors:build`. No auto-commits — user handles the diff manually.
- `--no-learn` → skip the `/raptors:learn` step each cycle. Watch still runs (you still observe), but no patches are proposed. Use when you want to run the full backlog fast and defer rule-encoding to a separate session.
- `--dry-run` → read the backlog and show the planned work order and estimated cycle count, but don't execute any build or learn steps. Always safe to run.

State the active flags in your first message.

## Preconditions

Run the same preconditions as `/raptors:build`:
1. Git repo exists (`git rev-parse --is-inside-work-tree`)
2. Working tree is clean (unless `--no-auto-commit`)
3. Permissions advisory for auto-commit

If any hard precondition fails, stop immediately with the same guidance as `/raptors:build`.

## Dry-run mode

If `--dry-run` was passed:
1. Read `.claude/docs/backlogs/` and report the queue in priority order (same logic as `/raptors:build` step 2).
2. Estimate how many build cycles it will take (1 cycle = one full pass through all ready items).
3. Check `.claude/docs/notes/` for any existing watch history — report whether `/raptors:learn` candidates already exist.
4. Print:
```
## /raptors:factory dry run

**Queue:** N items (F features, B bugs, D debt)
**Blocked:** N items waiting on depends_on
**Estimated cycles:** N (assuming no new bugs/debt filed mid-run)
**Existing learn candidates:** N patterns already flagged by /raptors:watch (or "none")

Run without --dry-run to start the factory.
```
Stop here.

## The factory loop

Each **cycle** is one complete pass:

### Cycle start

Print a short cycle header:
```
--- Factory cycle <N> — <YYYY-MM-DD> ---
Queue: <M items remaining>
```

### Step 1 — Build

Invoke `/raptors:build` (passing `--no-auto-commit` if that flag was set).

`/raptors:build` handles all ticket routing, shipping, bug/debt filing, auto-commit, and blockers internally. The factory does not re-implement that logic — it just invokes build and waits for the result.

**If build pauses with a blocker question:** relay the question to the user, wait for the answer, then resume build from where it paused. Record the intervention in a local list (used by the learn step).

### Step 2 — Watch

After build completes (or the queue is empty), invoke `/raptors:watch`.

The watch step reads the run log and produces a pattern report. Capture the report.

### Step 3 — Learn (unless `--no-learn`)

If the run-watcher's report has status `patterns-found`:
- For each item in "Top 3 improvement candidates": invoke `/raptors:learn "<candidate description>"`.
- `/raptors:learn` will propose a patch and **wait for user approval** before applying. This is the intentional human gate — the factory does not auto-apply rule changes.
- After the user approves (or declines) each patch, continue.
- If the user declines a patch: note it as "deferred" in the cycle log. Don't re-propose it in the same session.

If `patterns-found` but `--no-learn` is set: surface the top candidate to the user as an advisory — "Pattern found: <X>. Run `/raptors:learn \"<X>\"` to encode it."

If `clean-history` or `insufficient-data`: skip the learn step.

### Step 4 — Decide: continue or stop

After the learn step (or skip), check the backlog:

**Re-read `.claude/docs/backlogs/`.**

| State | Action |
|---|---|
| Items still pending or in_progress | Start the next cycle |
| Queue empty, no learn candidates remain | **Stop. Factory complete.** |
| Queue empty, but learn candidates exist and `--no-learn` is set | Stop and surface the candidates to the user |
| A blocker was surfaced and the user hasn't answered | Pause. Wait for the answer, then resume from the same cycle |
| Same ticket failed 3+ cycles in a row | Escalate: surface the ticket to the user with a summary of what keeps failing. Don't loop on it again without input |

### Step 5 — Cycle log entry

After each cycle, invoke the **scribe** to append a one-line cycle summary to the factory run log in `.claude/docs/notes/` (`pipeline: factory`):

```
Cycle <N> — <YYYY-MM-DD>: <M> items shipped, <B> bugs filed, <D> debt filed, <L> rules learned, <I> interventions
```

## Factory run log

The scribe writes (or appends to) `.claude/docs/notes/NNNN-factory-run.md`:

```
---
date: YYYY-MM-DD
pipeline: factory
---

## Factory run — <YYYY-MM-DD>

### Cycles
- Cycle 1 — <date>: N items shipped, N bugs filed, N debt filed, N rules learned, N interventions
- Cycle 2 — ...

### Rules learned this run
- agents/<name>.md — <what rule was added>
- none

### Interventions this run
- <what the user was asked> → <what they answered>
- none

### Final state
- Backlog: <N items done, M remaining>
- Queue: clear | N items still pending
- Factory status: complete | paused (blocker) | paused (learn gate)
```

## Stop conditions

- **Factory complete:** backlog is clear, no pending learn candidates, no open blockers.
- **Paused — blocker:** a ticket requires human judgment. Tell the user exactly what's needed. Re-running `/raptors:factory` resumes from the first pending item.
- **Paused — learn gate:** patterns were found, `--no-learn` is set, and the user should run `/raptors:learn` manually before the next cycle.
- **Hard stop — repeated failure:** same ticket failed 3+ cycles. Surface it with a diagnosis and stop. Don't loop indefinitely on a stuck ticket.

## Final report

```
## /raptors:factory result

**Cycles run:** N
**Items shipped:** N (F features, B bugs, D debt)
**Bugs filed:** N (high: N, medium: N, low: N)
**Debt filed:** N
**Rules learned:** N (or "0 — run /raptors:watch --history to find candidates")
**Interventions:** N (questions asked + user corrections)

**Factory status:** complete | paused — <reason>

**Next step:**
- "Backlog is clear. Run `/raptors:watch --history` to review patterns." | 
- "N items remain. Re-run `/raptors:factory` to continue." |
- "<Specific blocker> needs your input before the factory can continue."
```

## Rules

- **The factory never skips the watch step.** Every run is observed. That's what makes it a factory and not just a loop.
- **The factory never auto-applies rule changes.** `/raptors:learn` proposes; the human approves. The factory can propose many patches in a session, but each one requires explicit approval.
- **The factory never pushes.** Auto-commit is ON by default (same as `/raptors:build`), but push is always a human decision.
- **Pausing is correct behavior.** A factory that pushes through genuine blockers silently is worse than one that pauses cleanly. Pause, ask, resume.
- **Don't re-run `/raptors:build` stages that build already ran.** The factory invokes build as a black box — it doesn't re-implement build logic internally.
