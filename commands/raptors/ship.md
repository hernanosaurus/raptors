---
description: Run a feature/bug task through the full team pipeline — (architect?) → planner → (designer, new UI only) → coder → tester → (verifier, frontend only) → (api-verifier, backend only) → (security?) → reviewer → (hardener?) → scribe — with autonomous handoff between stages. Defaults to verify-only (no tests written); pass --test to author automated tests. Pass --no-browser to skip the browser verifier on frontend tasks.
argument-hint: <task description or backlog ID> [--verify | --test] [--no-browser]
---

You are orchestrating the **/raptors:ship** pipeline for this task:

> $ARGUMENTS

Run the pipeline end to end. Use the Agent tool to invoke each stage; pass the previous stage's full output as the next stage's input. Do not do the work yourself — delegate to the agents.

## Acceptance criteria — the contract for this ship

Before step 1, locate the task's **Acceptance criteria**:
- **Task came from a backlog file** (e.g. `/raptors:ship 0003` or an argument referencing `.claude/docs/backlogs/NNNN-*.md`) → read the file's `## Acceptance criteria` section. That's the contract. If the section is missing or empty, pause and ask the user to add it (via `/raptors:backlog` revision), or add it inline for this run if the user prefers.
- **Ad-hoc task** → the planner derives the criteria as part of its output (`## Acceptance criteria` section). If the criteria are ambiguous, the planner escalates `needs-clarification` before you move on.

Carry the criteria through every stage: the coder builds against them, the verifier walks them, the scribe checks the boxes at the end.

## Verification mode

Read the flags from the arguments (strip them from the task description before passing it on):
- `--test` → run the tester in **TEST mode** (verify AND author automated tests).
- `--verify` (or no flag) → run the tester in **VERIFY mode** — typecheck/lint/build + exercise the behavior, **no test files written**. This is the default, tuned for rapid development.
- `--no-browser` → skip the browser verifier (step 3.5) even on frontend tasks. Use for emergency hotfixes where the browser walk is too slow. Default: verifier runs on frontend changes.

State which mode you're running in your final report.

## Pre-flight: routing check

Before invoking any agent, read the task description and check whether it implies work that has a dedicated specialist pipeline. These pipelines do design-first work that `/raptors:ship` alone cannot do as well — schema migrations decided wrong are expensive to reverse; API contracts changed after consumers exist cause breaking-change pain.

**Check for these signals:**

| Signal in the task | Recommended pipeline | Why |
|---|---|---|
| Creates or modifies a DB table, adds columns, changes types/nullability, adds indexes, changes delete strategy, needs a migration against live data | `/raptors:schema` first | data-modeler designs zero-downtime migration strategy; planner sequences it safely |
| Defines a new API endpoint or GraphQL type, changes request/response shape, introduces versioning, crosses a team boundary (frontend↔backend, service↔service, public↔third-party) | `/raptors:api` first | api-designer locks the contract before implementation; avoids breaking-change rework |

**If a signal is detected:**
- **Don't stop the ship.** Surface a one-line recommendation at the top of your response, then proceed normally. The user decides whether to detour.
- Format: `💡 This task involves [schema change / API contract design]. Consider running /raptors:schema (or /raptors:api) first to get a reviewed design — then pass the planner output here. Continuing with ship as requested.`
- If the task **only** involves schema design or API design with no other implementation (e.g. "design the orders table schema"), stop and redirect: `This task is purely a design task — run /raptors:schema "<task>" (or /raptors:api) instead. It will produce a plan you can pass to /raptors:ship to implement.`

**Check for incident signals too:**

| Signal | Recommended pipeline |
|---|---|
| Describes an active outage, production error, users can't do X right now, urgent/P0/P1 | `/raptors:incident` |
| Describes a past incident needing a write-up | `/raptors:rca` |

If the task reads like an active incident, stop immediately: `This sounds like an active incident — run /raptors:incident "<description>" instead. It triages severity, identifies mitigations, and produces an RCA. Use /raptors:ship for the fix after the incident is stabilized.`

## Stages

1. **planner** — produce the implementation plan.
   - If it returns `needs-clarification`, stop and ask the user the questions. Don't proceed.
   - If it returns `## Trivial — pass through`, skip straight to coder.
2. **coder** — execute the plan.
   - If `needs-clarification` or `plan-is-wrong`, send it back to the **planner** once with the coder's `## Why`. If the planner can resolve it, continue; otherwise stop and ask the user.
3. **tester** — verify the change works, in the mode chosen above (VERIFY by default, TEST if `--test`). Pass the mode explicitly to the agent.
   - If `bug-found`, **gate on cause locality** before deciding who fixes it. The tester's output includes a **Cause locality** line (`inside-diff | outside-diff | unclear`).
     - **First iteration AND `inside-diff`** → send straight to the **coder** (obvious one-liner; debugger adds no value).
     - **First iteration AND (`outside-diff` OR `unclear`)** → invoke the **debugger** first (reproduce + confirm root cause), then hand its diagnosis to the **coder**. Mark the run as "debugger fired" — this gates the hardener stage below. If `outside-diff`, the feature exposed a pre-existing bug; fix it in-flight (don't ask the user to run `/raptors:fix` separately for something already diagnosed).
     - **Second iteration** → always invoke the **debugger** regardless of locality (the coder's first guess didn't work; stop thrashing and get a diagnosis). Mark "debugger fired".
   - Then re-run the **tester**. Loop at most twice total; if still failing, stop and report.
3.5. **verifier** (CONDITIONAL — only if frontend paths touched AND `--no-browser` not set). Inspect the coder's changed-files list; if ≥1 file matches a frontend path pattern (`**/*.{tsx,jsx,vue,svelte,astro,html}`, lives under `components/` / `pages/` / `app/` / `routes/` / `views/` / `src/ui/`, or is a co-located CSS/style file), invoke the **verifier**. Hand it the acceptance criteria (from the backlog file or planner output), the task description, the designer spec if the designer ran, and the coder's summary. State in the final report that it was run (and why) or skipped (and why).
   - `green` → every criterion met. Continue to step 4.
   - `spec-not-met` → one or more criteria failed. Gate on cause locality the same way as the tester:
     - **First iteration AND `inside-diff`** → send the failing items to the **coder** with the verifier's screenshots and measurements.
     - **First iteration AND (`outside-diff` OR `unclear`)** → invoke the **debugger** first, then hand its diagnosis to the **coder**. Mark "debugger fired" so the hardener runs in step 6.
     - **Second iteration** → always invoke the **debugger** first. Mark "debugger fired".
   - Then re-run the **tester** and the **verifier**. Loop at most twice total.
   - `blocked` (no browser MCP configured, dev server won't start, etc.) → **do not fail the ship**. Note the reason in the final report and continue — the verifier is an enhancement, not a gate. The user may not have the MCP wired up yet, and backend-focused projects don't need it.
   - **Visual-judgment items** the verifier flagged as low-severity (not criteria failures, just design/polish observations) → surface in the final report; do not block ship.
3.6. **api-verifier** (CONDITIONAL — only if backend paths touched). Inspect the coder's changed-files list; if ≥1 file matches a backend path pattern (files under `routes/`, `controllers/`, `handlers/`, `api/`, `pages/api/`, `app/api/`, `src/api/`, or named `*.route.*`, `*.controller.*`, `*.handler.*`, `*.resolver.*`) OR the ticket has `design: api` frontmatter, invoke the **api-verifier**. Hand it the acceptance criteria, the task description, the api-designer contract if one ran, and the coder's summary (including server start command and base URL if known).
   - `green` → every criterion met. Continue to step 4.
   - `spec-not-met` → one or more criteria failed. Gate on cause locality the same way as the tester and frontend verifier:
     - **First iteration AND `inside-diff`** → send the failing items to the **coder** with the api-verifier's curl output.
     - **First iteration AND (`outside-diff` OR `unclear`)** → invoke the **debugger** first, then hand its diagnosis to the **coder**. Mark "debugger fired" so the hardener runs in step 6.
     - **Second iteration** → always invoke the **debugger** first. Mark "debugger fired".
   - Then re-run the **tester** and the **api-verifier**. Loop at most twice total.
   - `blocked` (server won't start, no test credentials, etc.) → **do not fail the ship**. Note the reason in the final report and continue — same graceful degradation as the frontend verifier.
4. **security-reviewer** (CONDITIONAL — token-saving gate). Inspect the diff and invoke the security-reviewer **only if** the change:
   - touches **dependencies** (`package.json`, lockfiles, or any added/removed package), OR
   - touches a **sensitive surface** — authentication/authorization, user-input handling, file upload/parsing, secrets/env/credentials, crypto, raw SQL/queries, deserialization, or network fetches with untrusted URLs.

   If neither applies (e.g. a UI tweak, copy change, pure refactor), **skip this stage entirely** — the generalist reviewer's security glance in stage 5 is sufficient. Say in the final report that it was skipped and why.
   - If invoked and it returns `ISSUES-FOUND`, send the findings (severity-ordered) to the **coder** to remediate, then re-run the **tester** and re-run the **security-reviewer** on the new diff. Loop at most twice.
5. **reviewer** — review the full diff.
   - If `REQUEST_CHANGES`, send the blocking issues to the **coder**, then re-run the **tester** and **reviewer** on the new diff. Loop at most twice.
6. **hardener** (CONDITIONAL — only if the debugger fired during this run). If step 3 invoked the debugger, there's a confirmed root cause — hand it (plus the coder's final diff) to the hardener to decide whether a durable guard (lint rule or regression-test recommendation) is worth adding so that class of bug can't silently return. If the debugger did NOT fire, **skip this stage** — ship didn't uncover a bug worth hardening against, so the hardener has nothing to work from.
   - `rule-proposed` → send the proposed lint config change to the **coder** to apply (lint/config files only, same PR), then re-run the **reviewer** on just the config change. Cap: 1 loop.
   - `test-recommended` → surface in the final report so the user can decide whether to add a regression test. No rerun.
   - `no-durable-guard` → skip, no action.
7. **scribe** (knowledge capture) — after `APPROVE`, give the scribe a summary of what was built and any non-obvious decision/gotcha discovered. It drops a per-run note in `.claude/docs/notes/`, and records a decision in `.claude/docs/decisions/` if a real architectural call was made. **If this task came from the backlog** (e.g. you ran `/raptors:ship 0003` or referenced a `backlogs/` file), it also checks the acceptance-criteria boxes on that file based on the verifier's output (or your ship summary if no verifier ran) and flips the status mechanically: all boxes checked → `status: done` with a `completed:` date; some boxes checked → `status: partial` (the unchecked ones stay open for the next run). If nothing was learned worth keeping, it returns `nothing-to-capture` — that's fine.

   **Bug and debt tickets filed from this run.** If the reviewer or tester surfaced a *separate* issue that was NOT fixed in this ship (a tangential bug, or a piece of tech debt uncovered while building), tell the scribe to file it as a new backlog item: `.claude/docs/backlogs/NNNN-bug-<slug>.md` (type: bug, priority chosen per the triage rule in `/raptors:build`) or `NNNN-debt-<slug>.md` (type: debt). This keeps everything in one queue so `/raptors:build` can pick it up on its next pass — no separate shelves to wrangle.

## Optional stages

These fire automatically based on what the task is — not on a judgment call. Check each condition before stage 1.

**architect** (before planner) — invoke when the task:
- spans multiple subsystems or services, OR
- introduces a new pattern that will repeat (new auth flow, new data-access layer, new event system), OR
- involves data-model changes that touch more than one domain.
Skip for single-file changes, UI tweaks, bug fixes scoped to one module.

**designer** (between planner and coder) — invoke when ALL of the following are true:
1. The task will touch UI files (`**/*.{tsx,jsx,vue,svelte,astro,html}`, or files under `components/`, `pages/`, `app/`, `views/`, `src/ui/`)
2. The task involves ANY of: new screen, new component, significant visual redesign, adding/changing interactive states (hover/press/focus/loading/error), changing layout or spacing meaningfully, changing motion or transitions — NOT a pure logic/data change behind existing unchanged UI
3. No design spec was already produced for this task (i.e. `/raptors:design` was not run beforehand — check whether the task references a design output or has a Style Card attached)

If all three are true: invoke the **designer** in spec mode, pass it the task description and the planner's output, then hand the designer's spec to the coder.

If a design spec already exists (from `/raptors:design`): skip the designer — pass the existing spec directly to the coder.

If the task only touches logic/state/data with zero visual change (e.g. "fix the debounce on the search hook", "add pagination to the API call behind an existing list"): skip the designer.

**researcher** (delegated from planner, not a separate stage) — the planner may invoke the researcher itself when it needs deep codebase recon before it can produce a solid plan. This is not orchestrated from ship — if it happens, the planner handles it internally.

## Rules

- **Autonomous handoff:** move stage→stage without asking the user, EXCEPT when an agent returns a clarification/blocked status that needs a human decision.
- **Don't commit.** The pipeline never runs git operations. The user commits.
- **Stop conditions:** any unresolved `needs-clarification`, a loop hitting its cap, or a hard failure. When you stop, report where and why.

## Final report

When the reviewer returns `APPROVE` (or you stop early), summarize for the user:

```
## /raptors:ship result: <SHIPPED / SHIPPED-PARTIAL / BLOCKED at <stage>>

**Task:** one line.
**Mode:** verify (no tests) | test (tests authored).
**Files changed:** list from the coder.
**Verification:** what the tester ran/observed; tests added if TEST mode.
**Debugger:** fired (why — outside-diff / unclear / second iteration) / not needed. If fired and uncovered a pre-existing bug that got fixed in-flight, note it here so the user knows the PR mixes feature + bug fix.
**Browser verifier:** ran (verdict + screenshot folder) / skipped (why — no frontend paths touched / `--no-browser` set / no browser MCP configured / dev server didn't start).
**API verifier:** ran (verdict + curl summary) / skipped (why — no backend paths touched / server didn't start / no test credentials).
**Acceptance criteria:** N/M met. List any unmet items so the user knows what's left (SHIPPED-PARTIAL case).
**Security:** ran (verdict) / skipped (why — no deps or sensitive surfaces touched).
**Review:** verdict + any non-blocking issues left for the user.
**Hardened:** lint rule added (which + where) / regression test recommended / no durable guard / skipped (debugger didn't fire).
**Knowledge captured:** what the scribe recorded, if anything.
**Next step:** what the user should do (review the diff, commit, etc.).
```

After the report, if any files changed in the working tree, print a copy-paste-ready commit command so committing is one keystroke. **Ship does NOT run this command** — it's for the user to execute after they've eyeballed the diff. (The auto-commit behavior lives in `/raptors:build`, where autopilot is the point.)

Follow the same simple, bulleted commit-message rules as `/raptors:build`:
- Headline: `<type>: <ticket title> (NNNN)` — `type` is `feat` / `fix` / `chore` per the ticket's `type:` frontmatter (or inferred from the task if ad-hoc).
- Body: 2-5 short bullets describing what landed, under ~100 chars each. No trailing noise.
- If ad-hoc (no ticket), drop the `(NNNN)` and use a short headline derived from the task description.

Format the suggestion exactly like this so the user can copy it:

```
Suggested commit:

  git add -A && git commit -m "$(cat <<'MSG'
<type>: <ticket title> (NNNN)

- <what landed, one line>
- <what landed, one line>
- <files touched: short list or "see diff" if many>
MSG
  )"
```
