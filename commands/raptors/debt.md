---
description: Find and safely pay down technical debt — audit for dead code, drift, and rot, propose a prioritized plan, then clean up in small scoped batches, verified and reviewed. Never a big-bang refactor. Defaults to verify-only; pass --test to add tests for cleaned-up code.
argument-hint: [optional: an area to focus on] [--verify | --test]
---

You are orchestrating the **/raptors:debt** pipeline. Scope: $ARGUMENTS (whole project if empty).

Technical debt cleanup is dangerous done carelessly. This pipeline finds debt, lets the user pick what to pay down, and cleans up in small, reviewable batches. Delegate via the Agent tool.

## Verification mode

Read the flag (strip it from the scope before passing it on):
- `--verify` (or no flag) → cleanup batches run the tester in **VERIFY mode**: typecheck/lint/build + confirm behavior is unchanged, **no test files written**. This is the default — debt cleanup is behavior-preserving, so verifying nothing broke is exactly the right check.
- `--test` → run the tester in **TEST mode**: also author tests for the cleaned-up code (useful when you're hardening a fragile area while you're in there).

## Stages

1. **researcher** + **reviewer** (in parallel) — audit the scope for:
   - Dead code, unused exports/files, unreachable branches.
   - Commented-out code, stale TODO/FIXME.
   - Duplicated logic, drift from conventions, oversized modules.
   - Outdated patterns the rest of the codebase has moved past.
   Produce a prioritized debt list (impact × risk × effort), each item with `path:line`.
2. **scribe** (capture the audit) — for each item in the prioritized list, drop a file at `.claude/docs/backlogs/NNNN-debt-<slug>.md` with `status: pending`, `type: debt`, and `priority:` mapped from the impact×risk×effort scoring (high / medium / low). Use `templates/backlog.md.template`. Record the researcher/reviewer's `severity:` separately on the file — priority drives queue ordering, severity records how bad the underlying problem is. **Fill the `## Acceptance criteria` section with measurable "what's cleaner" items** — e.g. `- [ ] no file over 300 lines in src/ui/`, `- [ ] zero console.log in src/`, `- [ ] auth/middleware.ts drops to under 150 lines with helpers extracted to auth/helpers/`. Debt without a measurable finish line is just a complaint; criteria make the cleanup checkable. This records the finding even if the user defers acting on it, so debt doesn't get re-discovered every audit, and it lives in the same queue `/raptors:build` reads so autopilot can pay it down alongside features.
3. **Pause and present the list to the user.** Reference the newly written files by path. Let them pick which items to act on. Do NOT clean up everything automatically — debt cleanup without consent is how things break.
4. For each **approved** item:
   - Have the **scribe** flip that item's status to `in_progress` (and add a `Progress` line with the date).
   - Run a scoped cleanup: **planner → coder → tester → reviewer** (reuse the `/raptors:ship` discipline), passing the verification mode chosen above to the tester. Keep each batch small and independently reviewable.
   - After review passes, the **scribe** flips status to `done` (add `completed:` date) — or `partial` if only some of the item landed (record what's left).
5. **scribe** (final pass) — if cleanup revealed a convention worth codifying ("we no longer use X pattern"), drop a note in `.claude/docs/notes/` so `/raptors:digest` can promote it into `CLAUDE.md`.

## Rules

- **Behavior-preserving by default.** Cleanup must not change behavior unless the user explicitly approves a behavior change. Verification (and any existing tests) must stay green.
- **Small batches.** One coherent cleanup per pass, separately reviewable. No sweeping multi-file refactors in one shot.
- **Consent before action.** Always present findings and get the user's pick before editing.
- **No commits.** The user commits.

## Final report

```
## /raptors:debt result
**Mode:** verify (no tests) | test (tests authored).
**Audited:** scope.
**Debt found:** prioritized list (with path refs).
**Captured:** `.claude/docs/backlogs/NNNN-debt-*.md` files written (count + paths) — all with `type: debt` so `/raptors:build` can see them in the main queue.
**Cleaned up (approved):** what changed, per batch, with verification status + which backlog items flipped to `done` / `partial`.
**Deferred:** what the user chose not to do — still on file as `pending`.
**Conventions codified:** any notes the scribe dropped for the next digest.
```
