# Maintaining the raptors kit

> This file is for working **on the raptors kit itself**. It is NOT copied into
> projects — `raptors install` only copies `agents/` and `commands/`. A target
> project gets its own `CLAUDE.md`. (How to _use_ the pack lives in [README.md](README.md).)

## What this repo is

A portable, **stack-agnostic** set of Claude Code agents + pipeline commands
that get installed into other repos. Target shape: a **factory** — pipelines
and workflows that minimize manual work and verification on deterministic
codebase tasks, drive regression toward zero, and get sharper every iteration
because the system records what went wrong and refuses to repeat it. Agents
confirm their own work (verifier, api-verifier, tester). Run logs feed
`/raptors:watch` → `/raptors:learn`, which turns each intervention into a
minimal patch so the same mistake doesn't happen twice.

The whole value is portability — so the cardinal rule is: **nothing in
`agents/` or `commands/` may hard-code a stack, framework, path, or project.**
Agents discover conventions at runtime from the target repo's `CLAUDE.md` and
nearest files.

## The three layers (keep them separate)

| Layer                                 | Lives in                                                              | Per-project? |
| ------------------------------------- | --------------------------------------------------------------------- | ------------ |
| Agents (roles)                        | `agents/*.md`                                                         | No — generic |
| Commands (pipelines)                  | `commands/raptors/*.md` + `commands/raptors-install.md`               | No — generic |
| Project config (stack, settings, mcp) | the _target_ repo (`CLAUDE.md`, `.claude/settings.json`, `.mcp.json`) | Yes          |

If you're tempted to put a stack-specific rule in an agent, it belongs in the
target project's `CLAUDE.md` instead (or `templates/CLAUDE.md.template`).

## Hard invariants (these must stay in sync — `raptors check` verifies them)

1. **Every agent file in `agents/` must be listed in the `AGENTS=(...)` array in `bin/raptors`.** The array drives `raptors remove`; an orphan means `remove` leaves files behind.
2. **Every command file in `commands/raptors/` must be listed in the `COMMANDS=(...)` array in `bin/raptors`.** Same reason.
3. **Pack commands live in `commands/raptors/`** so they namespace as `/raptors:<name>`. The only flat command is `commands/raptors-install.md` → `/raptors-install` bootstrap. Don't add flat pack commands (they'd risk colliding with built-ins).
4. **Agents are flat and role-named** (`planner.md`, not `raptor-planner.md`). Commands reference them by bare name.
5. **No git operations inside agents/commands.** The human commits. Only `coder`/`tester` may write code/tests; review-type agents never edit.

## Pipeline composition: no slash dispatch across levels

Slash-command dispatch (what the harness does when a running command invokes `/raptors:<other>`) **inlines the child's full instructions into the parent's context window**. One level of nesting is survivable; two levels — especially in a loop — compound the pollution until the parent runs out of room for actual work. This bit us in `/raptors:factory` → `/raptors:build` → `/raptors:ship` (see commit `25e80aa`).

**The rule:** when a command needs to run another pipeline (or an agent), it must spawn it via the `Agent` tool so the child runs in an isolated context window and returns only a bounded summary.

- **Parent commands** (e.g. `build`, `factory`): include a "How to invoke child pipelines" recipe near the top. Child pipelines are spawned as `subagent_type: "general-purpose"` with the child's `.md` contents pasted into the prompt as the instructions.
- **Leaf agents** (planner, coder, tester, scribe, etc.): spawn via the `Agent` tool with the matching specialist `subagent_type`. `/raptors:ship` is the reference implementation.
- **Reader-facing `/raptors:<name>` references stay as-is** in descriptions, user-facing error messages, and advisory suggestions. Those aren't dispatch points — they're documentation.
- **Never type the literal `/raptors:<name>`** in a command as if it's an executable call. It's always a reference for the reader; the actual dispatch is always via the `Agent` tool.

When adding a new pipeline that composes others, copy the recipe from `commands/raptors/factory.md` or `commands/raptors/build.md`.

## Conventions

- **Model tiering** (cost): Opus = architect, planner, debugger, reviewer, security-reviewer, critic, reframer, chairman, evaluator, incident-responder, data-modeler, api-designer · Sonnet = coder, tester, verifier, api-verifier, strategist, designer, stylist, copywriter, web-polish, seo, hardener, slopwatch, optimist, outsider, operator, integrator, support-liaison · Haiku = researcher, scribe, release-writer, run-watcher. Put the cheapest model that does the job in each agent's `model:` frontmatter.
- **Agent frontmatter:** `name`, `description`, `tools`, `model`. Keep `description` precise — it's how the orchestrator picks the agent.
- **Escalation contract:** agents return a clear status instead of guessing. Preserve this when editing. Standard codes:
  - `needs-clarification` — agent has a question only the user can answer (product/UX fork, missing requirement). The pipeline stops and asks the user.
  - `needs-more-context` — agent needs more *information* (logs, artifacts, customer reply) before it can proceed. Used by support-liaison and incident-responder when the input is too thin.
  - `plan-is-wrong` — coder signals the plan has an error it cannot resolve; sent back to the planner.
  - `bug-found` — tester or verifier signals a failure; triggers the debugger gate.
  - `cannot-decide` — chairman/council only; a genuinely missing fact blocks the verdict. Must name the specific fact needed — not a soft "hard call".
- **Output formats** are part of the contract — the next stage consumes them. Don't change an agent's output shape without checking who reads it.
- **Cross-references** between commands use the namespaced form (`/raptors:ship`, not `/ship`).

## Common maintenance tasks

- **Add an agent:** create `agents/<name>.md` (pick a model tier) → add `<name>` to `AGENTS=()` in `bin/raptors` → wire it into whatever command(s) invoke it → run `raptors check`.
- **Add a command:** create `commands/raptors/<name>.md` → add `<name>` to `COMMANDS=()` → reference it (namespaced) where relevant → update the README command table → run `raptors check`.
- **Add a template:** drop it in `templates/`, reference it from the command that uses it (locate via `raptors where`).
- **Change costs:** edit `model:` frontmatter; keep the README Cost-notes table accurate.

## Before committing

- Run `raptors check` (disk ↔ arrays in sync, structure intact).
- Smoke-test: `raptors install /tmp/x && raptors remove /tmp/x` leaves `/tmp/x/.claude` empty.
- Keep the README's agent/command tables matching reality.
- Commit with your personal git identity; do not mention Claude/AI tools in commit messages.
