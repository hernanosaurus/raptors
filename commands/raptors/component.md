---
description: Build a common UI component from a stack-agnostic spec — reads the target repo's stack, applies the built-in component spec (behavior, states, variants, accessibility), then runs designer → coder → tester. Supports 13 primitives: button, input, select, form, modal, toast, alert, card, table, empty-state, tabs, badge, skeleton. Pass --all to build every missing component in sequence (skips any that already exist).
argument-hint: <component-name> | --all [--test]
---

You are orchestrating the **/raptors:component** pipeline for:

> $ARGUMENTS

## Parse the arguments

- **`--all`** flag — build all 13 components in sequence. Skip any that already exist. See the `--all` section below.
- **Component name** — a single name (e.g. `button`, `modal`, `table`). Case-insensitive.
- **`--test`** flag — run the tester in TEST mode (author automated tests). Default is VERIFY mode.
- **No arguments** — print the supported component list and stop.

## Supported components

Build order when using `--all` (dependencies first — skeleton before card/table, form after input/select):

| # | Name | What it covers |
|---|---|---|
| 1 | `skeleton` | placeholder shapes, shimmer/pulse, sizing rules |
| 2 | `button` | variants, loading state, disabled, icon slots |
| 3 | `badge` | status, count, dot variant |
| 4 | `input` | text, validation states, label, helper text |
| 5 | `select` | dropdown, searchable, multi-select |
| 6 | `form` | layout, validation summary, submit/reset |
| 7 | `alert` | inline banner, dismissible, severity levels |
| 8 | `toast` | severity levels, auto-dismiss, stacking, action link |
| 9 | `empty-state` | icon/illustration, headline, sub-copy, CTA |
| 10 | `card` | header/body/footer, clickable variant, skeleton |
| 11 | `table` | columns, sorting, pagination, empty state, skeleton |
| 12 | `tabs` | controlled/uncontrolled, keyboard nav, indicator |
| 13 | `modal` | open/close, backdrop, focus trap, sizes |

If a single component name is given and it is not in this list, stop and print the table above.

---

## Mode A — Single component

Skip to **Step 1** below with the named component.

---

## Mode B — `--all`

Build every component in the order above. For each component:

1. **Check if it already exists** — scan the repo's component directory for a file or folder matching the component name (case-insensitive). If found, mark it `skipped (already exists)` and move to the next one. Do not stop the loop.
2. **Run Steps 1–5** (below) for this component.
3. **On success** — mark it `built` and continue to the next.
4. **On blocker** (`needs-clarification`, `plan-is-wrong`, repeated `bug-found`) — mark it `blocked`, record the reason, and continue to the next component. Do not stop the entire run for one failure.
5. After all 13 are processed, print the **`--all` summary report** (see below).

Stack discovery (Step 2) is done **once** before the loop starts — reuse the findings for every component.

---

## Step 1 — Load the component spec

Locate the kit directory:
```bash
KIT="$(raptors where 2>/dev/null || echo "$HOME/Documents/raptors")"
```

Read `$KIT/templates/components/<name>.md`. This is the stack-agnostic spec — the source of truth for what to build.

## Step 2 — Discover the stack

Read the target repo's `CLAUDE.md`, then inspect the nearest component files (look for an existing component directory, e.g. `src/components/`, `components/`, `app/components/`). Identify:
- Framework (React, Vue, Svelte, Angular, plain HTML, etc.)
- Component library in use (if any — shadcn, Radix, Headless UI, Vuetify, etc.)
- Styling approach (Tailwind, CSS Modules, styled-components, vanilla CSS, etc.)
- File naming and structure conventions (e.g. `Button/index.tsx`, `Button.vue`, `button.component.ts`)
- TypeScript vs JavaScript

**Single component mode only:** if a component of this type already exists, stop and tell the user — do not duplicate. Offer to run `/raptors:design-review <existing path>` instead. (`--all` handles this differently — it skips and continues.)

## Step 3 — Designer spec pass

Invoke the **designer** agent in **spec mode**. Pass:
- The full component spec from `$KIT/templates/components/<name>.md`
- The stack discovery findings (framework, component library, styling approach)
- Instruction: *"Spec mode. Produce the designer spec-mode output. Adapt the component spec to the discovered stack and design system. Reuse existing components and tokens wherever possible. No production code."*

If the designer returns `needs-clarification`:
- Single mode: stop and ask the user.
- `--all` mode: mark as `blocked`, record the questions, continue to next component.

## Step 4 — Coder

Invoke the **coder** agent. Pass:
- The designer's spec output
- The component spec from `$KIT/templates/components/<name>.md`
- The stack discovery findings
- Instruction: *"Build the component as specified. Follow the project's file naming and structure conventions. Match the existing design system and styling approach. Discover — do not assume — the stack."*

If the coder returns `needs-clarification` or `plan-is-wrong`:
- Single mode: stop and report.
- `--all` mode: mark as `blocked`, record the reason, continue.

## Step 5 — Tester

Invoke the **tester** agent in the mode chosen from the flag:
- `--test` → TEST mode (author automated tests)
- no flag → VERIFY mode (typecheck/lint/build + exercise the behavior, no test files)

If `bug-found`, send the bug report back to the **coder** to fix, then re-run the tester. Loop at most twice.
- If still failing after two loops — single mode: stop and report. `--all` mode: mark as `blocked`, continue.

## Rules

- **No git operations.** The user commits.
- **No stack assumptions.** Framework, library, and styling are always discovered from the repo.
- **`--all` never stops for a single failure** — it logs the blocker and moves on.
- **Spec is the contract.** The designer and coder must cover all states and variants in the spec — no partial implementations.
- **Accessibility is non-negotiable.** WCAG AA as the floor — this is in every spec.

---

## Final report — single component

```
## /raptors:component result: <BUILT / BLOCKED at <stage>>

**Component:** <name>
**Stack detected:** <framework> + <library if any> + <styling>
**Mode:** verify (no tests) | test (tests authored)
**Files created:**
- list each new file

**States covered:** default, hover, loading, disabled, error, etc. (from the spec)
**Accessibility:** what was implemented (ARIA roles, keyboard nav, focus management)
**Next:** suggest `/raptors:design-review <path>` to audit the result, or `/raptors:component <next>` for the next primitive.
```

## Final report — `--all`

```
## /raptors:component --all result

**Stack detected:** <framework> + <library if any> + <styling>
**Mode:** verify (no tests) | test (tests authored)

**Results:**
| Component | Status | Files created |
|---|---|---|
| skeleton | built / skipped / blocked | ... |
| button | built / skipped / blocked | ... |
| ... | | |

**Skipped (already existed):** list component names — offer `/raptors:design-review <path>` for each.
**Blocked:** list component names + one-line reason for each blocker — these need manual attention.
**Built:** count of newly built components.

**Next:** run `/raptors:design-review` across the new components to audit quality, or commit and start building.
```
