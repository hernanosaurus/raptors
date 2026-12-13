---
description: Start a project from scratch — turn a product idea into a scaffolded, runnable skeleton with a first CLAUDE.md and an ordered backlog you can ship task by task.
argument-hint: <product idea, e.g. "a recipe app where users save and rate recipes">
---

You are orchestrating the **/raptors:kickoff** pipeline — the from-zero entry point for a greenfield project:

> $ARGUMENTS

Goal: go from an idea to a repo you can immediately start `/raptors:ship`-ing into. Delegate via the Agent tool.

## Stages

1. **strategist** (DECOMPOSE mode) — turn the idea into a product goal + an ordered backlog of independently-shippable tasks, with an MVP cut line. **Each task must include concrete acceptance criteria** — the checklist the verifier and the reviewer use to decide it's built. Vague tasks ("add settings page") get sent back for more structure; the whole point of a well-formed backlog is that every item is buildable without re-thinking the spec.
   - It may ask a few product questions first (who it's for, the one core job, hard constraints). If it returns `needs-clarification`, ask the user before continuing.
   - **Schema and API work must be filed as separate design tickets, before their implementation tickets.** When the strategist identifies a task that requires a database schema (new tables, migrations, relationships) or a new API contract (endpoints, GraphQL types, cross-team surfaces), it must split that work into two sequential tickets:
     1. A design ticket: `NNNN-feature-schema-<entity>.md` (goal: "Design the <entity> schema") or `NNNN-feature-api-<resource>.md` (goal: "Design the <resource> API contract") — these are `design: schema | api` tickets that `/raptors:build` will route through `/raptors:schema` or `/raptors:api`.
     2. An implementation ticket that `depends_on:` the design ticket: `NNNN-feature-<slug>.md` — the actual build work, which `/raptors:build` will route through `/raptors:ship` using the design output as the plan.
   - This split ensures the data model and API contract are reviewed before any code is written — schema migrations decided wrong are expensive to reverse; API contracts changed after consumers exist cause breaking-change pain.
2. **architect** (Greenfield mode) — choose the stack/tooling, design the initial project structure, and produce the **scaffold plan** + what the first `CLAUDE.md` should contain.
   - Present the stack choice to the user for a quick confirm before building (it's hard to change later). If they have preferences, fold them in.
   - The architect must also identify **all database entities and API surfaces** the product will need and pass this list to the strategist's output so design tickets are filed for each one. If the architect sees that the strategist missed a schema or API split, it should flag it.
3. **coder** — execute the scaffold plan: init the project, install dependencies (authorized here — this is a greenfield setup), create the directory structure, and a minimal "it builds and runs" skeleton.
   - **Dependency installs and project init are explicitly authorized for this command** (the normal "no package.json changes" rule is lifted for scaffolding).
4. **tester** — set up the test harness and add one smoke test that proves the skeleton runs green.
5. **scribe** — write the first `CLAUDE.md` (stack, verify commands, conventions, structure) from the architect's design, and seed the backlog as **one file per task** in `.claude/docs/backlogs/NNNN-feature-<slug>.md` using `templates/backlog.md.template` (`type: feature`, `priority: medium` unless something is clearly critical or trivial). Number them in the strategist's order; set `phase:` (MVP / post-MVP / phase-2 / …) so phased work is visually grouped. **Each file's `## Acceptance criteria` section must be filled in with the strategist's checklist for that task** — not empty, not a placeholder; the verifier reads these when `/raptors:ship` runs the ticket. All start `status: pending`. Also drop an initial architecture note in `.claude/docs/notes/`. `/raptors:status` and later `/raptors:ship`/`/raptors:build` runs keep the per-task status current. (Backlog items of `type: bug` and `type: debt` will land in the same directory as `/raptors:build` or `/raptors:debt` discover them — one queue.)
   - **For design tickets** (schema or API), add a `design: schema | api` field to the frontmatter so `/raptors:build` can recognize and route them correctly. The `depends_on:` field on the implementation ticket must reference the design ticket's number.

## Rules

- **Confirm the stack with the user** before the coder scaffolds. Everything else flows autonomously.
- **Scaffolding may modify dependencies and project config** — that's the point of this command.
- **No git operations.** The user inits/commits the repo (or already has). Don't run git.
- After this, the project is ready: the user runs `/raptors:ship [T1]` for the first backlog task.

## Final report

```
## /raptors:kickoff result
**Product:** one line.
**Stack:** chosen stack + why (brief).
**Scaffolded:** what now exists (structure, skeleton, smoke test status).
**CLAUDE.md:** written — the team now has conventions to follow.
**Backlog:** the ordered tasks — one file per task in `.claude/docs/backlogs/` (grouped by phase, MVP first).
**Next:** "run `/raptors:ship 0001` to build the first backlog task."
```
