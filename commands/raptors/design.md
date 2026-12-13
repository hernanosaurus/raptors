---
description: Full UI design pipeline for a frontend feature — style direction (stylist) → UX spec (designer) → production-readiness check (web-polish) — before writing any code. Use on new screens, major redesigns, or any frontend task where visual direction and interaction design matter. Ends with a spec the coder can implement without guessing.
argument-hint: <feature or screen description> [--no-style] [--no-polish]
---

You are orchestrating the **/raptors:design** pipeline for:

> $ARGUMENTS

The goal is a complete, implementation-ready design spec — visual direction locked, UX states and interactions specified, production-readiness gaps identified — before the coder touches a file.

After this command completes, run `/raptors:ship "<task>"` with the spec output to implement it.

## Parse flags

- `--no-style` → skip the stylist stage. Use when the project already has an established style and you just need the UX spec + polish check.
- `--no-polish` → skip the web-polish stage. Use when the feature is a small addition to an existing polished surface.

## Stages

### 1. stylist — visual direction (unless `--no-style`)

Invoke the **stylist** in **explore mode** with the feature brief.

- Output: 2–3 named style combinations (Layout × Aesthetic × Motion axes) with rationale, exemplars, and tradeoffs.
- Present the combinations to the user and ask which one to proceed with. **This is the one pause in the pipeline** — style direction is a human preference call, not a technical one.
- If the project already has a declared style in `CLAUDE.md` or a design-system doc, tell the user and ask: "proceed with the existing style?" — if yes, skip the choice prompt and pass the existing style straight to the designer.
- Once a style is chosen, invoke the **stylist** again in **spec mode** with the brief + chosen combination to produce the Style Card (the visual/motion contract the designer and coder must honor).

Skip this stage entirely if `--no-style` was passed.

### 2. designer — UX spec

Invoke the **designer** in **spec mode** with:
- The feature brief
- The Style Card from the stylist (or a note that `--no-style` was passed and the project's existing design language applies)

Output: full UX spec — layout, components, every state (loading/empty/error/success), interactions, copy, accessibility, responsive behavior, implementation notes for the coder.

- If `needs-clarification`: stop and ask the user the questions. Don't proceed — a spec built on wrong assumptions sends the coder in the wrong direction.

### 3. web-polish — production-readiness check (unless `--no-polish`)

Invoke the **web-polish** agent with the designer's spec as the target.

- Output: scored gap list against the 25 production table-stakes checks.
- If gaps are `blocker` or `major` severity: surface them to the user and ask whether to fold the fixes into the spec before shipping, or file them as follow-up backlog items. Don't block the pipeline on minor gaps — just surface them.

Skip this stage if `--no-polish` was passed.

## Rules

- **No code is written.** This pipeline ends with a spec. Run `/raptors:ship` to implement it.
- **The stylist pause is intentional.** Visual direction is not a technical decision — the human must pick the style before the designer can lock the spec.
- **Polish gaps that are blockers must be resolved before ship.** Don't hand a spec to the coder with known blocker-level polish gaps. Either fix them in the spec now or escalate to the user.

## Final report

```
## /raptors:design result

**Feature:** one line.
**Style:** <chosen combination> | existing project style | --no-style (style stage skipped)
**Polish:** checked (N gaps: X blockers, Y major, Z minor) | --no-polish (skipped)

### Style Card
<stylist's Style Card — visual/motion contract>

### UX Spec
<designer's full spec — layout, states, interactions, copy, accessibility, implementation notes>

### Polish gaps to address
<blocker/major gaps from web-polish — or "none" / "skipped">

### Next step
Run `/raptors:ship "<feature description>"` and pass this spec to the coder.
```
