---
description: Read the last build/factory run, surface patterns from run history, and append a structured summary to the run log. Run after any /raptors:build or /raptors:factory run to close the observe loop.
argument-hint: [--history] [--since <YYYY-MM-DD>]
---

You are orchestrating the **/raptors:watch** pipeline.

> $ARGUMENTS

The goal is to close the **observe** step of the factory loop: read what just ran, surface what it means, and write it back so future runs (and /raptors:learn) have structured signal to work from.

## Parse flags

- `--history` → don't just read the last run — read all runs in the log and produce a full pattern report across the entire history. Useful before running `/raptors:learn` for the first time.
- `--since <YYYY-MM-DD>` → limit history analysis to runs on or after this date.

## Stages

### 1. Locate the run log

Look for `.claude/docs/notes/` files with `pipeline: build` or `pipeline: factory`. If none exist, stop and report: "No run logs found in `.claude/docs/notes/`. Run `/raptors:build` or `/raptors:factory` first."

### 2. Read the run(s)

- **Default (no flags):** read only the most recent run section.
- **`--history` or `--since`:** read all matching run sections.

### 3. Invoke the run-watcher

Hand the run-watcher the log content to analyze. If `--history` is passed, hand it the full log (or the date-filtered slice). The run-watcher returns a structured pattern report.

If the run-watcher returns `insufficient-data`: report that to the user and suggest running `/raptors:build` a few more times before using `--history`.

### 4. Append the watch summary to the run log

After the run-watcher completes, **append** (do not overwrite) a watch section to the same run log file:

```
---
watch: YYYY-MM-DD
scope: last-run | full-history | since-YYYY-MM-DD
---

## Watch — <YYYY-MM-DD>

### Recurring interventions
<from run-watcher>

### Agents with repeated overrides
<from run-watcher>

### Stalled tickets
<from run-watcher>

### Top 3 improvement candidates
<from run-watcher, with the suggested rule/patch per candidate>

### Clean runs
<from run-watcher>
```

If the run-watcher returned `clean-history`, write a short summary: "No recurring patterns found across N runs. The factory is running cleanly."

### 5. Surface actionable patterns to the user

Print a plain-language summary — not the full structured output, just the top signal:

```
## /raptors:watch result

**Runs analyzed:** N
**Recurring interventions:** N patterns found (or "none")
**Top improvement candidate:** one line — what it is and estimated impact

**Next step:** "Run `/raptors:learn \"<top candidate>\"` to turn the top pattern into an automation." | "No patterns to automate — factory is running cleanly."
```

## Rules

- **Never modify agent files, command files, or CLAUDE.md.** Watch only reads and reports. /raptors:learn does the patching.
- **Never delete run log entries.** Append only.
- **If no patterns surface, say so plainly.** A clean report is a good result.
