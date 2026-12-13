---
description: Turn a manual intervention (a correction you just made, or a pattern surfaced by /raptors:watch) into an automation — a minimal rule change to the agent or command that caused the gap. Proposes the patch; you approve before anything changes.
argument-hint: <describe the intervention or paste the /raptors:watch candidate>
---

You are orchestrating the **/raptors:learn** pipeline for:

> $ARGUMENTS

The goal is to convert one human intervention into one rule — so the same correction never needs to happen twice.

This is the **encode** step of the factory loop: intervention → diagnosis → minimal patch → human review → committed rule.

## Stages

### 1. Understand the intervention

Parse `$ARGUMENTS` to identify:
- **What happened:** what did the agent/command do that required correction?
- **What you did instead:** what was the right behavior?
- **Where it came from:** a one-off correction you're describing, or a pattern from `/raptors:watch`?

If the description is too vague to identify a specific agent or command, ask one clarifying question: "Which agent or command produced the output you corrected?"

### 2. Locate the source

Based on the intervention description, identify:
- Which agent file (`agents/<name>.md`) or command file (`commands/raptors/<name>.md`) contains the instructions that led to the wrong behavior.
- The specific section or rule within that file that needs tightening.

Read the relevant file(s). Look for:
- Missing guard conditions
- Ambiguous instructions that could be read two ways
- Outputs that don't constrain what the next stage needs
- A rule that exists but doesn't cover this case

If the problem stems from a missing rule in `CLAUDE.md` (a cross-cutting convention), identify that too.

### 3. Diagnose — why did this happen?

One clear sentence: "The [agent] did X because its instructions say Y, but the correct behavior is Z."

Do not pad. One sentence. If you can't write it in one sentence, the diagnosis isn't sharp enough yet.

### 4. Draft the minimal patch

Write the smallest rule change that prevents this intervention from recurring. Options in order of preference:

1. **Add a guard** to the existing instructions (a "never do X" or "always check Y before Z" line)
2. **Tighten an ambiguous instruction** (replace a vague phrase with a concrete constraint)
3. **Add an escalation case** (if the agent should stop and ask rather than guess)
4. **Add a cross-cutting rule to `CLAUDE.md`** (only if the gap spans multiple agents)

Do NOT:
- Rewrite entire sections
- Change the agent's output format or model tier
- Add rules that don't directly address the diagnosed gap
- Modify more than 2 files per learn invocation (if the gap spans more, file a backlog item instead)

### 5. Present the patch for review

Show the user:

```
## /raptors:learn proposal

**Intervention:** what happened (one line)
**Diagnosis:** why it happened (one line)
**Root cause:** agents/<name>.md | commands/raptors/<name>.md | CLAUDE.md

**Proposed patch:**

File: <path>
Section: <heading or line range>

Before:
<exact current text>

After:
<exact replacement text>

**What this prevents:** one sentence on what class of mistake this rule eliminates.
**What it won't catch:** any edge cases the patch doesn't cover (or "none identified").
```

If the patch touches `CLAUDE.md`, add: "This is a cross-cutting convention change — it will affect all agents that read CLAUDE.md."

**Wait for the user to approve before applying anything.**

### 6. Apply (on approval)

Apply the patch exactly as proposed. Do not expand it.

After applying:
- Invoke the **scribe** to append a one-line entry to `.claude/docs/decisions/` recording: what was patched, why, and the date.
- Run `raptors check` to verify the pack is still in sync.

### 7. Final report

```
## /raptors:learn result

**Patched:** <file> — <one-line description of the rule added>
**Recorded:** .claude/docs/decisions/<slug>.md
**Check:** passed | failed (details)

**Next step:** "Run `/raptors:build` to verify the new rule holds in the next run." | "Run `/raptors:watch --history` to check for other patterns worth encoding."
```

## Rules

- **Never apply without user approval.** The proposal → review → apply cycle is intentional. Skipping it removes the human from the learn loop.
- **One intervention, one patch.** Don't bundle multiple fixes into one learn invocation — they're harder to review and harder to roll back.
- **Minimal changes only.** The patch should be the smallest diff that closes the gap. No opportunistic cleanup.
- **If the gap can't be closed with a rule** (e.g. it requires a new agent, a new command, or a capability the current agents don't have), say so and suggest filing a backlog item with `/raptors:backlog` instead.
- **Don't patch from a single data point.** If this intervention only happened once and `/raptors:watch` hasn't flagged it as a pattern, note that and ask: "This happened once — want to encode it now, or wait to see if it recurs?" Encoding too eagerly creates brittle rules.
