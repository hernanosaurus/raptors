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

## How to invoke child pipelines (critical)

This command delegates every cycle's work to child pipelines (`/raptors:build`, `/raptors:watch`, `/raptors:learn`). **Do NOT invoke them as slash commands or Skills** — that dumps their full instructions into this context, and because the factory loops, the pollution compounds across cycles until the loop breaks. Instead, spawn each child pipeline as a **general-purpose Agent subagent** so it runs in an isolated context window and returns only a bounded summary.

Recipe for every child-pipeline call in this file:

1. Read the child's instructions from disk: `.claude/commands/raptors/<name>.md` (resolve via `raptors where` if the path isn't obvious).
2. Call the `Agent` tool with `subagent_type: "general-purpose"`.
3. In the prompt, paste the child pipeline's full instructions, substitute `$ARGUMENTS` with the actual payload (flags, candidate text, etc.), and add a closing line: *"Execute this pipeline end to end autonomously. Return a short structured summary of the result — do not dump intermediate agent output into your reply."*
4. Wait for the subagent to return. Treat its summary as the pipeline result — do not re-read or re-run anything it already did.

Agent-level calls (scribe, etc.) also go through the `Agent` tool with the matching specialist `subagent_type` where defined.

**Never** type the literal string `/raptors:<name>` as if it's an executable call. It's a reference for the reader — the actual dispatch is always via the `Agent` tool. This rule is especially critical for factory because it runs in a loop; one slash dispatch per cycle compounds fast.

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

Spawn the `/raptors:build` pipeline (Agent subagent, per the recipe above). The payload is `--no-auto-commit` if that flag was set, otherwise no arguments.

The build pipeline handles all ticket routing, shipping, bug/debt filing, auto-commit, and blockers internally. The factory does not re-implement that logic — it just spawns the build subagent and waits for its summary.

**If build pauses with a blocker question** (its summary includes an unresolved blocker): relay the question to the user, wait for the answer, then spawn a new build subagent to resume from where it paused (build's loop picks up from the first `pending`/`in_progress` item automatically). Record the intervention in a local list (used by the learn step).

### Step 2 — Watch

After build completes (or the queue is empty), spawn the `/raptors:watch` pipeline (Agent subagent, per the recipe above). No arguments.

The watch subagent reads the run log and produces a pattern report. Capture the report from its summary.

### Step 3 — Learn (unless `--no-learn`)

If the watch subagent's report has status `patterns-found`:
- For each item in "Top 3 improvement candidates": spawn the `/raptors:learn` pipeline (Agent subagent, per the recipe above) with the candidate description as the payload.
- The learn subagent will propose a patch and **wait for user approval** before applying. This is the intentional human gate — the factory does not auto-apply rule changes. Relay the proposal to the user as the subagent returns it, collect the approval/decline, and pass that back if the subagent is still waiting (or spawn a follow-up subagent to apply the approved patch if the first run already exited).
- After each candidate is approved or declined, continue to the next.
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

After each cycle, spawn the **scribe** agent (via the `Agent` tool) to append a one-line cycle summary to the factory run log in `.claude/docs/notes/` (`pipeline: factory`):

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

- **Never dispatch child pipelines as slash commands.** Always spawn them via the `Agent` tool (general-purpose subagent) using the recipe at the top of this file. Slash dispatch inlines the child's full instructions into this context — and because the factory loops, that pollution compounds across cycles until the loop breaks. This is the single rule that keeps the factory viable.
- **The factory never skips the watch step.** Every run is observed. That's what makes it a factory and not just a loop.
- **The factory never auto-applies rule changes.** The learn pipeline proposes; the human approves. The factory can propose many patches in a session, but each one requires explicit approval.
- **The factory never pushes.** Auto-commit is ON by default (same as `/raptors:build`), but push is always a human decision.
- **Pausing is correct behavior.** A factory that pushes through genuine blockers silently is worse than one that pauses cleanly. Pause, ask, resume.
- **Don't re-run build stages that the build subagent already ran.** The factory spawns build as a black box — it doesn't re-implement build logic internally.
