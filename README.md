# 🦖 Raptors

A reusable, **stack-agnostic** pack of Claude Code AI dev agents and pipelines.
Clone it once per machine, then release the pack into **each** repo with one
command — nothing is installed automatically anywhere.

## What this is

Raptors is a **factory**, not just an orchestration layer. The goal is to
minimize the deterministic work you still do by hand — scoping, planning,
building, testing, verifying, reviewing, writing it up — and to push regression
toward zero across every project the pack is installed in.

Three principles hold the factory together:

1. **Pipelines over prompts.** Work moves through fixed chains (`/raptors:ship`,
   `/raptors:fix`, `/raptors:factory`) where each stage has a narrow job and a
   contract with the next. You don't orchestrate agents; the pipeline does.
2. **Agents confirm their own work.** The verifier walks acceptance criteria in a
   real browser; the api-verifier hits live endpoints with `curl`; the tester
   proves the suite is green. Nothing claims "done" without evidence the
   next stage can read.
3. **The factory learns.** Every run is logged. `/raptors:watch` reads the logs
   and surfaces recurring interventions, repeated failures, and stalled
   tickets. `/raptors:learn` turns each intervention into a minimal patch to an
   agent, a command, or `CLAUDE.md` — so the same mistake doesn't happen twice.
   Bugs become guards (hardener). Fixes become regression tests. Mistakes
   become rules. Regression trends toward zero because the system refuses to
   forget.

The raptors are the specialists inside that factory. One scopes, one plans, one
builds, one tests, one verifies, one reviews — each with a narrow job and a
contract. Together they ship clean changes and get sharper every iteration.

## The idea: three layers

| Layer | What it is | Where it lives | Changes per project? |
|---|---|---|---|
| **Agents** | Roles — *who* does the work | `agents/*.md` → repo's `.claude/agents/` | No (generic) |
| **Commands** | Pipelines — *how* roles chain | `commands/*.md` → repo's `.claude/commands/` | No (generic) |
| **CLAUDE.md** | The stack — *what* this repo is | `<project>/CLAUDE.md` | **Yes** |

Agents never hard-code a stack. They read `CLAUDE.md` (and `docs/`) at runtime and
match local conventions. To use the pack on a new project you write one `CLAUDE.md`,
not a dozen agents.

## The pack (agents)

| Raptor | Job | Edits code? |
|---|---|---|
| **strategist** | Single request → scoped requirements; OR a product/epic → ordered backlog | No |
| **architect** | Cross-cutting / structural design + phasing (above the planner) | No |
| **researcher** | Read-only codebase recon, cited findings | No |
| **planner** | Scoped task → concrete step-by-step plan | No |
| **designer** *(optional)* | UI/UX spec before coding (frontend work) | No |
| **stylist** *(optional)* | Owns the 17-style visual vocabulary across 3 axes (Layout, Aesthetic, Motion) — proposes combinations, produces Style Cards, audits style coherence | No |
| **copywriter** *(optional)* | Writes and audits conversion copy — headlines, subheads, CTAs, objection handling, above-the-fold selling — against 22 principles | No |
| **web-polish** *(optional)* | Audits a site for the 25 table-stakes production features (hover states, 404, mobile menu, dark mode, search, cookie banner, skip links, print stylesheet, etc.) | No |
| **seo** *(optional)* | Owns findability — on-page (titles, meta, headers, schema), technical (sitemap, robots, canonical, HTTPS), performance (Core Web Vitals), and content/authority against 25 fundamentals | No |
| **coder** | Execute the plan → working code | Yes |
| **tester** | Write tests, get the suite green | Tests only |
| **verifier** *(frontend only)* | Confirms the thing the task asked for was actually built — walks the Acceptance criteria from the backlog item (or planner's derived checklist) in a real browser via MCP: behavioral checks (click/type/assert), measurable checks (centered? right size? right columns? read DOM geometry + computed styles), visual-judgment checks (screenshot → designer/web-polish review). Returns per-item pass/fail. Fires inside `/raptors:ship` when the diff touches frontend paths. | No |
| **reviewer** | Judge the diff → APPROVE / REQUEST_CHANGES | No |
| **debugger** | Reproduce + root-cause a bug before any fix | No |
| **hardener** | After a fix, proposes a durable guard (lint rule or regression test) so that class of bug can't silently return — runs at the end of `/raptors:fix` | No |
| **security-reviewer** | Vulnerability + dependency audit, ranked by severity | No |
| **scribe** | Maintains CLAUDE.md / docs / decision records — the team's memory | Docs only |
| **release-writer** | PR descriptions, changelogs, release notes from a diff | No |
| **critic** | Finds the strongest reason an idea/plan fails — steel-manned objections | No |
| **reframer** | Asks "is this the right problem?" — surfaces alternative framings | No |
| **optimist** | Steel-mans the upside — concrete wins and second-order effects | No |
| **outsider** | Fresh-eyes reaction to an idea, page, or flow — as a first-time user | No |
| **operator** | Feasibility check + the cheapest test to de-risk the bet | No |
| **chairman** | Presides over `/raptors:council` — rules pursue / reframe / defer / kill | No |
| **integrator** | Reads a third-party's API/webhook docs and maps their model to ours — adapter spec (auth, rate limits, failure modes) before the planner | No |
| **evaluator** | Judges real AI outputs against ground truth — scored failure clusters + ranked interventions (baseline, regression, complaint RCA) | No |
| **support-liaison** | Translates raw customer input (emails, chats, tickets, call notes) into a clean engineering brief — what they said, what they need, the narrowest clarifying question | No |
| **slopwatch** | Audits a site for AI-generated default patterns across 10 layers (visual, typography, layout, content, component, motion, technical, accessibility, pricing theater, organizational tells) — returns a scored slop report ranked by impact. Invoked by `/raptors:anti-slop` and `/raptors:launch-review` | No |
| **incident-responder** | First-responder for live production incidents — classifies severity (P0–P3), isolates blast radius, identifies immediate mitigations, and produces a structured brief for the debugger. Invoked by `/raptors:incident` | No |
| **data-modeler** | Designs schemas, relationships, indexes, and migration strategies before the planner breaks them into steps — normalization, nullability, enums vs. lookup tables, soft-delete, audit trails, zero-downtime migration sequencing. Invoked by `/raptors:schema` | No |
| **api-designer** | Defines REST or GraphQL API contracts — routes, request/response shapes, error envelopes, versioning, auth, rate limits — before the planner writes implementation steps. Invoked by `/raptors:api` | No |
| **run-watcher** | Reads structured build/factory run logs and surfaces recurring patterns — which agents keep failing, which interventions repeat, what classes of work keep stalling. Used by `/raptors:watch` and `/raptors:factory` to feed the learn loop. | No |
| **api-verifier** | Confirms a backend API change actually behaves as specified — hits live endpoints with `curl`, checks status codes, response shapes, error envelopes, auth enforcement, and edge cases from the acceptance criteria. Fires inside `/raptors:ship` when the diff touches route/handler/controller files or the ticket has `design: api` frontmatter. The backend counterpart to the frontend verifier. | No |

## Pipelines (commands)

All pack commands are namespaced under `raptors:` (they live in `commands/raptors/`),
so they never collide with Claude Code's built-ins or other plugins. Type `/raptors`
and autocomplete shows the whole pack.

| Command | Chain | Output |
|---|---|---|
| **/raptors:start** | (concierge — reads repo state, routes) | The next 1-3 commands to run in this repo, with a one-line reason each. Safe to run any time (cold open, after a long break, mid-flow). Read-only — recommends only, never executes. |
| **/raptors:council** `<idea>` | critic ∥ reframer ∥ optimist ∥ outsider ∥ operator → chairman → scribe | Verdict on whether to pursue: pursue / reframe / defer / kill (no code) |
| **/raptors:outsider** `<target>` | outsider | Fresh-eyes reaction to a page, spec, flow, or copy — product feedback |
| **/raptors:design-review** `[target]` | designer (review mode) | Scored UI/UX critique of a screenshot, component, feature, or whole frontend — prioritized fixes tied to 18 design principles |
| **/raptors:component** `<name\|--all>` `[--test]` | designer → coder → tester | Build a common UI component from a stack-agnostic spec — discovers the repo's framework, library, and styling approach, then implements the full component (all states, variants, accessibility). `--all` builds all 13 in sequence, skipping any that already exist. Supports: button, input, select, form, modal, toast, alert, card, table, empty-state, tabs, badge, skeleton |
| **/raptors:pdp-review** `<target>` | designer (review mode, PDP focus) | Scored critique of a product detail page against 9 e-commerce conversion patterns (status anchor, imagination-gap imagery, specific social proof, swatches, hover reassurance, subscribe-default cards, bundle disclosure, journey CTA, tailored trust badges) |
| **/raptors:style-explore** `<brief>` | stylist (explore mode) | Menu of 2-3 named visual-style combinations (Layout × Aesthetic × Motion — 17 styles across 3 axes) with exemplars, rationale, and tradeoffs — no spec, no code |
| **/raptors:style-spec** `<brief + combination>` | stylist → designer | Style Card (visual/motion contract) + full UX spec locked to it — layout, states, copy, accessibility, interactions honoring the chosen style |
| **/raptors:style-review** `<target [+ style]>` | stylist (review mode) | Per-axis coherence audit — does this UI actually hold its declared (or inferred) style, or is it drifting? Distinct from `design-review` (UX principles) |
| **/raptors:anti-slop** `[target]` | slopwatch | Default-pattern audit across 10 layers — flags the AI-generated choices made by analogy to other sites rather than from this specific product. Scored slop report, findings ranked by impact, clusters grouped for batch fixes |
| **/raptors:copy-review** `<target>` | copywriter (review mode) | Scored critique of landing/marketing/product copy against 22 conversion principles + concrete rewrites for the highest-impact issues |
| **/raptors:polish-review** `[target]` | web-polish | Production-readiness audit — walks the 25 table-stakes feature checklist, scores by section, ranks gaps by user impact |
| **/raptors:seo-review** `[target]` | seo (review mode) | Findability audit against 25 SEO fundamentals — on-page, technical, performance, content/authority — with black-hat pattern detection |
| **/raptors:launch-review** `[target]` `[--quick]` `[--no-seo]` `[--no-copy]` | slopwatch → designer → copywriter → web-polish → seo | Full post-ship UI quality sweep in one command — runs all five review stages in sequence (anti-slop → design → copy → polish → SEO), deduplicates overlapping findings, surfaces tensions where stages disagree, and returns one prioritized master report with a suggested `/raptors:ship` sequence |
| **/raptors:kickoff** `<idea>` | strategist → architect → coder → tester → scribe | A scaffolded, runnable project + first CLAUDE.md + backlog (from scratch) |
| **/raptors:setup** `[mcp]` | — (config helper) | Tuned settings.json, asks whether to wire up Playwright MCP so the verifier can browser-check frontend tasks, optional .mcp.json for other external tools, ensures CLAUDE.md — run once per repo |
| **/raptors:status** | — (read-only) | What's shipped / in flight / next, from the backlog |
| **/raptors:ship** `<task>` `[--verify\|--test]` `[--no-browser]` | (architect, cross-cutting only) → planner → **(designer, new UI / redesign only — skipped if spec already exists)** → coder → tester → **(verifier, frontend paths only)** → **(api-verifier, backend paths only)** → (security, sensitive surfaces only) → reviewer → (hardener, only if debugger fired) → scribe | Working, verified, reviewed change + captured knowledge. The designer fires automatically on new screens and redesigns — not on logic changes or minor tweaks, and not if `/raptors:design` already ran. Frontend tasks get browser verification (verifier walks Acceptance criteria in Chromium). Backend API tasks get endpoint verification (api-verifier hits the live server with `curl`). Mid-ship bugs get root-caused and hardened. |
| **/raptors:build** `[--no-auto-commit]` | loop → `/raptors:ship` per queue item (features + bugs + debt in `.claude/docs/backlogs/`, `priority: high` bugs interrupt the feature flow) → bugs/debt discovered mid-ship get filed back to the queue → auto-commit per shipped item | Autopilot: works the whole backlog — ships features, fixes bugs, pays down debt — in priority order. The hardener fires inside ship so the loop stops re-introducing the same class of bug. The verifier fires inside ship on frontend items so the loop actually confirms the UI matches the ticket's Acceptance criteria. **Auto-commits each shipped item** (`feat: …`, `fix: …`, `chore: …`) with a short bulleted message so history stays clean and rollbacks are per-ticket — never pushes, that's still your call. Opt out with `--no-auto-commit`. Pauses only on real blockers. |
| **/raptors:fix** `<bug>` `[--verify\|--test]` | debugger → planner → coder → tester → (security) → reviewer → (hardener) → scribe | Root-caused, verified fix + durable guard (lint rule or test recommendation) + lesson recorded |
| **/raptors:triage** `<idea>` | strategist → planner | A ready-to-ship scoped task (no code) |
| **/raptors:backlog** `<idea/list/epic>` `[--feature\|--bug\|--debt]` `[--priority ...]` | strategist → scribe | One or many tickets filed under `.claude/docs/backlogs/` as `NNNN-<type>-<slug>.md`. Features by default; `--bug`/`--debt` for other types (all share one queue). No code, no plan. |
| **/raptors:review** `[base/PR]` | (tester) → reviewer | Verdict on a diff |
| **/raptors:explore** `<question>` | researcher(s) | A cited map of the codebase |
| **/raptors:onboard** `[area]` | researcher(s) → scribe | Project mental model, persisted to CLAUDE.md |
| **/raptors:digest** | scribe (digest mode) | Folds accumulated `.claude/docs/notes/` into CLAUDE.md / README — human-approved diff |
| **/raptors:debt** `[area]` `[--verify\|--test]` | researcher + reviewer → scribe files `NNNN-debt-*.md` into the unified backlog → (ship per approved item) → scribe | Prioritized debt audit → tickets land in `.claude/docs/backlogs/` so `/raptors:build` can pay them down alongside features |
| **/raptors:audit** `[scope]` `[--verify\|--test]` | security-reviewer → (ship per fix) → re-audit → scribe | Ranked vulns, remediated with consent |
| **/raptors:release** `[base/PR/range]` | release-writer | PR description / changelog / release notes |
| **/raptors:integrate** `<vendor + docs URL / payloads path>` | integrator → planner | Adapter spec (auth, data mapping, rate limits, failure modes) + implementation approach — for wiring third-party APIs (e-commerce, help desks, CRMs, payments) |
| **/raptors:evaluate** `<traces path / feature / capability>` | (researcher) → evaluator → scribe | Scored report of AI performance — failure clusters, ranked interventions, baseline saved to `findings/`. No prompt or code changes |
| **/raptors:rca** `<incident / logs / customer message>` | debugger → scribe | Customer-readable root-cause analysis (stakeholder 60-sec read + engineering diagnosis) — no fix applied |
| **/raptors:handoff** `<feature / integration / area>` | researcher → scribe | Customer-facing handoff document (what it does, how to use it, what to watch, when to call) — for go-live sign-off, not for engineers joining the codebase |
| **/raptors:incident** `<description / logs / alert>` | incident-responder → debugger → scribe → (hardener) | Live-incident pipeline: triage severity (P0–P3), isolate blast radius, identify immediate mitigations, root-cause the failure, produce a customer-readable RCA and an engineering diagnosis, harden against recurrence, and file an incident record. No fix applied — use `/raptors:fix` after stabilizing. |
| **/raptors:schema** `<change description>` | data-modeler → (architect) → planner → scribe | Design a database schema change before writing any code — tables, columns, indexes, relationships, migration strategy (zero-downtime for live tables). Ends with a decision record and a planner output ready for `/raptors:ship`. |
| **/raptors:api** `<API description>` | api-designer → (architect) → planner → scribe | Design a REST or GraphQL API contract before writing any handler — endpoints, request/response shapes, auth, error envelope, versioning, rate limits. Ends with a decision record and a planner output ready for `/raptors:ship`. |
| **/raptors:support** `<customer message / ticket / email>` | support-liaison → (/raptors:fix or /raptors:rca) → scribe | Translate raw customer input into a clean engineering brief before routing to fix or rca. Use when the starting material is an angry email or confusing ticket, not a structured bug report. |
| **/raptors:design** `<feature description>` `[--no-style]` `[--no-polish]` | stylist (explore + spec) → designer → web-polish | Full UI design pipeline before writing any code — visual direction (style card), full UX spec (every state, interaction, copy, accessibility), and production-readiness check. The one pause: human picks the style combination before the spec is locked. |
| **/raptors:cleanup** `[--sync]` `[--dry-run]` | — (maintenance) | Clean up the installed pack — removes `.bak` files left by overwrites, identifies outdated pack files, optionally re-syncs to the latest version (`--sync`). Always previews before changing anything. Safe to run anytime. |
| **/raptors:watch** `[--history]` `[--since YYYY-MM-DD]` | run-watcher | Read the last build/factory run, surface recurring patterns (interventions, agent overrides, stalled tickets), and append a structured watch summary to the run log. Run after any `/raptors:build` or `/raptors:factory` to close the observe loop. |
| **/raptors:learn** `<intervention>` | (researcher) → scribe | Turn a manual intervention — a correction you just made, or a pattern from `/raptors:watch` — into a minimal rule change in the agent or command that caused the gap. Proposes the patch; you approve before anything changes. One intervention, one rule. |
| **/raptors:factory** `[--no-auto-commit]` `[--no-learn]` `[--dry-run]` | loop → `/raptors:build` → `/raptors:watch` → `/raptors:learn` per pattern → loop | The full autonomous factory: works the backlog end-to-end, watches each run, encodes interventions into rules, and loops until the board is clear. The difference from `/raptors:build`: factory closes the feedback loop — every run is watched, every repeated intervention is flagged for `/raptors:learn`, and the system gets smarter each cycle. |
| **/raptors-install** | — | Bootstrap: releases the pack into the current repo (flat, always-available) |

> The bootstrap command is intentionally flat (`/raptors-install`, not `/raptors:install`)
> so it's available *before* the pack is installed in a repo — no chicken-and-egg.

> **Verify vs. test (rapid dev by default).** `ship` and `fix` **default to verify-only** —
> they typecheck/lint/build and exercise the actual behavior, but write **no test files**.
> That matches fast product work and keeps tokens down. Add **`--test`** when a change is
> worth locking in with automated tests (core logic, a bug you don't want returning, pre-release).
> `--verify` is the explicit form of the default.

> **Security is token-aware.** `(security)` in the `ship`/`fix` chains is a *conditional*
> stage: the security-reviewer fires automatically **only when the diff touches
> dependencies or a sensitive surface** (auth, user input, secrets, crypto, uploads,
> raw queries). Routine changes skip it and pay no extra tokens. For a full, deliberate
> sweep, run `/raptors:audit` on a cadence (before releases, after dependency bumps).

> **Verification is intent-driven, conditional, and symmetric.** Two verifiers run inside `/raptors:ship` (and therefore inside `/raptors:build`) — each fires only when relevant:
>
> **Frontend verifier** — fires when the diff touches frontend paths. Reads the ticket's `## Acceptance criteria` and walks each item in a real browser: measurable items (centered? right size? right column count?) get read off the DOM; behavioral items get clicked and asserted; visual-judgment items get screenshotted and handed to the designer or web-polish for a verdict. Hands the coder a precise list of what's missing. Requires **Playwright MCP** — `/raptors:setup` wires it up once per project. If not configured, degrades gracefully (ship continues without browser checks). Add `--no-browser` to skip on a single run.
>
> **API verifier** — fires when the diff touches backend route/handler/controller files, or the ticket has `design: api` frontmatter. Hits the live server with `curl`, checks: status codes match the contract, response shapes are correct, error envelopes are well-formed, auth actually blocks unauthenticated requests, and edge cases from the criteria behave as specified. No browser MCP needed — just `curl` and a running server. If the server won't start or test credentials aren't discoverable, degrades gracefully.
>
> Both verifiers share the same cause-locality contract with the debugger (`inside-diff | outside-diff | unclear`) and the same loop cap (2 iterations max before escalating).

### Commits: manual on /raptors:ship, automatic on /raptors:build

Two different modes because the two commands have different purposes:

- **`/raptors:ship <task>`** — you're doing one intentional thing and will look at
  the diff. Ship never commits. It prints a copy-paste-ready `git commit` command
  in the final report (short headline + bulleted body) so you can land it with one
  keystroke after eyeballing.
- **`/raptors:build`** — autopilot. If committing required a human for each ticket,
  autopilot wouldn't be autopilot. Build **auto-commits per shipped item** with a
  small bulleted message (`feat: …`, `fix: …`, `chore: …`, with the backlog ID in
  parens so every commit traces back to its ticket file). Rollbacks stay per-ticket;
  `git log --oneline` reads like a changelog. Push is still a human decision — the
  loop never pushes.

Both use the same commit-message style: **one-line headline, blank line, 2-5 short
bullets describing what landed.** No trailing noise, no co-author tags, no prose
paragraphs — scannable by design. Opt out of auto-commit on a single build run with
`--no-auto-commit` (use when you want to review the whole run as one diff).

### Acceptance criteria: the contract every ticket must have

Every backlog ticket under `.claude/docs/backlogs/` includes a `## Acceptance criteria`
section — a concrete, checkable checklist (mix of **behavioral**, **measurable**, and
**visual-judgment** items). This is the contract that flows through the whole pipeline:

- **`/raptors:kickoff`** / **`/raptors:backlog`** / **`/raptors:debt`** — the strategist or
  researcher writes the criteria when the ticket is filed. Vague tickets ("add settings
  page") get sent back for more structure.
- **`/raptors:ship`** — the planner carries them into the plan, the coder builds against
  them, the verifier walks them on frontend tasks (and the reviewer eyes them on all tasks).
- **Status flips mechanically.** When the ship finishes, the scribe checks each box based
  on the verifier's output (or the ship summary for backend work): all boxes checked →
  `status: done`. Some boxes checked → `status: partial`, and the unchecked ones stay
  open — `/raptors:status` surfaces them so you can see exactly what's left, and
  `/raptors:build` picks the ticket back up on the next pass.

This is the piece that lets you stop eyeballing. The "did we build the right thing"
question is answered by a checklist you (or the strategist) already wrote.

### Workflows: specialized pipelines

#### C. Live production incident

```
/raptors:incident "<what broke / paste logs / alert text>"
```

Use when prod is actively broken. The pipeline:
1. **incident-responder** classifies severity (P0–P3), isolates blast radius, and lists immediate mitigations for your authorization
2. **debugger** confirms the root cause
3. Produces a **stakeholder-readable RCA** (60-second read for non-technical people) + full engineering diagnosis
4. **hardener** proposes a durable guard if the root cause warrants it
5. **scribe** files the incident record to `.claude/docs/findings/`

After the pipeline: run `/raptors:fix "<root cause>"` to apply the fix.

> Use `/raptors:rca` instead when the incident is already resolved and you just need the diagnosis + stakeholder write-up without the triage urgency.

#### D. Schema change (before writing any migration)

```
/raptors:schema "add a soft-deleted orders table with audit trail"
/raptors:schema "add an index on users.email — table has 2M rows, needs zero-downtime"
```

Use before writing any migration file. The pipeline:
1. **data-modeler** designs the schema (tables, columns, indexes, FKs, migration order, zero-downtime strategy)
2. **architect** reviews if the change is cross-cutting (new patterns, multi-tenancy, ownership changes)
3. **planner** turns the design into concrete migration steps with exact filenames
4. **scribe** records the design decision so future devs know *why* the schema is shaped that way

After the pipeline: run `/raptors:ship "<planner output>"` to implement the migration.

#### E. API design (before writing any handler)

```
/raptors:api "POST /orders endpoint — takes cart items, returns order ID, needs auth"
/raptors:api "GraphQL mutation for updating a user profile with optimistic locking"
```

Use before writing any route or handler. The pipeline:
1. **api-designer** defines the contract (routes, request/response shapes, error envelope, auth, rate limits, versioning)
2. **architect** reviews if the change crosses service boundaries or introduces a new API pattern
3. **planner** turns the contract into concrete implementation steps
4. **scribe** records the contract decision

After the pipeline: run `/raptors:ship "<planner output>"` to implement the contract.

#### F. The factory loop (self-improving autopilot)

```
/raptors:factory            # full loop: build → watch → learn → build again → …
/raptors:factory --dry-run  # preview the queue and estimated cycle count first
/raptors:factory --no-learn # run the full backlog fast, defer rule-encoding to later
```

Use when you want the system to work the backlog end-to-end *and* improve itself from each run. The four steps the factory closes:

1. **Build** — `/raptors:build` works the full backlog in priority order (features, bugs, debt)
2. **Watch** — `/raptors:watch` reads the run log and surfaces recurring patterns (which agents keep failing, which interventions repeat, what tickets keep stalling)
3. **Learn** — `/raptors:learn` turns each pattern into a minimal rule change — one sentence added to the agent or command that caused the gap. You review and approve before anything changes
4. **Loop** — back to step 1 with a smarter system

The difference between `/raptors:build` and `/raptors:factory`:
- **`/raptors:build`** works the backlog once, stops when empty.
- **`/raptors:factory`** works the backlog, watches the run, proposes rule improvements, and loops — stopping only when the board is clear AND no learn candidates remain, or a genuine blocker surfaces.

You can also run the steps individually:
```
/raptors:build              # work the backlog once
/raptors:watch              # observe what just ran and surface patterns
/raptors:watch --history    # pattern-match across all past runs
/raptors:learn "<pattern>"  # encode a specific intervention as a rule
```

---

### Workflows: starting a new product vs. continuing an existing one

Two entry points, same destination — a warm `CLAUDE.md`, a populated backlog, and a loop you can hand off to.

#### A. Starting a brand-new product

```
raptors install            # drop the pack into the repo (once)
/raptors:setup             # tune settings.json, asks about Playwright MCP (for the browser
                           #   verifier — recommended on frontend stacks), ensure CLAUDE.md
/raptors:kickoff "<idea>"  # strategist → architect → coder → tester → scribe
                           #   seeds the stack, scaffolds a runnable skeleton,
                           #   writes the first CLAUDE.md, and files the ordered
                           #   backlog into .claude/docs/backlogs/ (all type: feature)
/raptors:status            # eyeball the queue before you turn autopilot on
/raptors:build             # autopilot the whole queue — ships features, files any
                           #   bugs/debt it finds back into the same backlog,
                           #   lets high-priority bugs interrupt feature flow,
                           #   and hardens against repeats (lint rule or test rec)
```

That's it for the greenfield path. `/raptors:build` pauses only when a decision genuinely needs you — answer the question, re-run it, it picks up where it left off.

#### B. Continuing an existing product (new to you, or gone cold)

```
raptors install            # drop the pack into the repo (once)
/raptors:setup             # same as above — permissions, optional Playwright MCP, CLAUDE.md
/raptors:onboard           # researcher(s) → scribe
                           #   maps architecture, run/build/test commands, risky
                           #   areas, and writes a lean CLAUDE.md (or drift-checks
                           #   an existing one). Next session starts warm.
/raptors:backlog "<ideas>" # file the work you want done as tickets
                           #   (or /raptors:debt to audit tech debt and file it
                           #    into the same backlog as type: debt)
/raptors:status            # see what's queued, by type and priority
/raptors:build             # same autopilot loop as above
```

Variants:
- Want to build one specific thing instead of the whole queue? `/raptors:ship <task>` (or a backlog ID like `/raptors:ship 0003`).
- Have a specific bug? `/raptors:fix "<description>"` — reproduces, roots-causes, fixes, hardens against repeats.
- Not sure what's in the codebase? `/raptors:explore "<question>"` to map it first.

#### How the backlog grows and what feeds it

Everything buildable — features, bugs, tech debt — lives in `.claude/docs/backlogs/` as `NNNN-<type>-<slug>.md`. The type is in the filename AND in frontmatter, so you can scan the directory and immediately see what's queued. Four pipelines feed this queue:

| Source                                    | Writes                                   |
|-------------------------------------------|------------------------------------------|
| `/raptors:kickoff`                        | initial `NNNN-feature-*.md` (one per MVP task) |
| `/raptors:backlog`                        | `NNNN-feature-*.md` by default; `--bug` / `--debt` for other types |
| `/raptors:debt`                           | `NNNN-debt-*.md` (audit output)          |
| `/raptors:build` or `/raptors:ship` finds a bug mid-run | `NNNN-bug-*.md` (filed automatically, priority triaged) |

`/raptors:build` reads all of them as one queue: `priority: high` first (bugs → debt → features), then medium (features → bugs → debt — momentum), then low. A `high` bug filed mid-run interrupts the feature flow.

### The 6-month lifecycle

The pack is built for a project you live with, not just a one-off task:

- **Set up:** `/raptors:setup` once per repo to tune permissions (`settings.json`), wire external tools (`.mcp.json`), and ensure `CLAUDE.md` exists.
- **Start:** `/raptors:kickoff` for a from-scratch app (scaffold + first `CLAUDE.md` + backlog), or `/raptors:onboard` a cold existing repo → warm `CLAUDE.md` for everyone after you. Track progress anytime with `/raptors:status`.
- **Design first (when it matters):** `/raptors:design` for UI-heavy work (style → spec → polish before the coder starts); `/raptors:schema` before any DB migration; `/raptors:api` before new endpoints that cross team boundaries.
- **Build:** `/raptors:triage` to scope → `/raptors:ship` to build (the scribe captures what's learned each time), or `/raptors:build` to autopilot the entire backlog — features, bugs, and debt share one queue (`.claude/docs/backlogs/`, filename `NNNN-<type>-<slug>.md`), high-priority bugs interrupt the feature flow, and the hardener learns from every fix so the same bug can't silently return.
- **Factory mode:** once you have a few build runs under your belt, switch to `/raptors:factory` — it closes the full loop: build → `/raptors:watch` (surface patterns) → `/raptors:learn` (encode each repeated intervention as a rule) → build again. Each cycle the system gets smarter; each correction you make gets encoded so you never make the same correction twice.
- **Maintain:** `/raptors:fix` bugs with reproduction-first discipline; `/raptors:debt` to audit and file debt tickets; `/raptors:audit` to keep deps/security healthy; `/raptors:cleanup` to remove `.bak` files and sync outdated pack files.
- **Customer issues:** `/raptors:support` to translate a messy customer message into an engineering brief before routing to `/raptors:fix` or `/raptors:rca`.
- **Incidents:** `/raptors:incident` when prod is on fire (triage → root cause → RCA → harden); `/raptors:rca` for post-incident write-ups.
- **Deliver:** `/raptors:review` before merge; `/raptors:release` for PR text and changelogs.

The thread that makes it compound: **the scribe writes down what the team learns**, so month 6 isn't day-one for the 180th time.

---

### The daily rhythm

Once the pack is installed and the backlog has tickets, your daily session is three commands:

```
/raptors:factory        ← this IS the work session (ships, commits, loops)
/raptors:watch          ← reads the run: what patterns emerged?
/raptors:learn "..."    ← encode the top pattern as a rule (30 seconds)
```

**The factory is the work** — you're not running it to prepare and then going off to code. It plans, codes, tests, reviews, and commits. You supervise: answer the blockers it surfaces (product decisions, ambiguous requirements), approve the rule changes `/raptors:learn` proposes.

The compounding effect:
- **Day 1:** factory pauses 8 times asking you things
- **Day 3:** you've encoded 4 of those as rules — now it pauses 4 times
- **Day 7:** 2 pauses
- **Day 14:** the factory runs clean most days, interrupted only by genuine product decisions

---

### Where records are kept

Everything the factory produces lives in `.claude/docs/` inside the target project:

```
.claude/docs/
├── backlogs/
│   ├── NNNN-feature-<slug>.md   tickets filed by kickoff, backlog, or you
│   ├── NNNN-bug-<slug>.md       bugs discovered mid-run (auto-filed)
│   └── NNNN-debt-<slug>.md      debt noticed mid-run or from /raptors:debt
├── notes/
│   └── NNNN-factory-run.md      the main run log — one file, each cycle appended
│                                 plain language, readable by anyone
├── decisions/
│   └── NNNN-<slug>.md           autonomous decisions made during runs
│                                 (why the factory chose X over Y)
└── findings/
    └── NNNN-incident-<slug>.md  incident records from /raptors:incident
```

**How to read it:**
- `/raptors:status` — quick view: what's shipped, in flight, and next
- `/raptors:watch --history` — pattern analysis across all past runs
- Read `.claude/docs/notes/NNNN-factory-run.md` directly — it's plain language

Over time this becomes a full project diary: every cycle logged, every decision recorded, every rule learned. When you come back after a week away, `/raptors:status` tells you exactly where you left off.

---

## Setup on a new machine (clone + bootstrap)

```bash
git clone <your-repo-url> ~/Documents/raptors
cd ~/Documents/raptors
./bootstrap.sh          # adds `raptors` to PATH + installs the /raptors-install command
```

Open a new terminal (or `source ~/.zshrc`). The `raptors` CLI and the
`/raptors-install` slash command are now available everywhere — but the pack is
released into a repo **only when you ask**.

## Release the pack into a repo

Two equivalent ways — pick whichever fits the moment:

**From the terminal (the `raptors` command):**
```bash
cd /path/to/project
raptors install .           # copy agents+commands into ./.claude — personal by default
raptors install . --shared  # OR install so the team can commit .claude/ to the repo
raptors install . --dry-run # preview what would change — writes nothing
raptors install . --no-git  # skip the git-init prompt (e.g. CI, scripted installs)
raptors install . --remote git@github.com:you/proj.git   # init repo + set origin
raptors link .              # OR symlink them (pack edits auto-propagate)
raptors update .            # re-copy latest pack files after you pull updates
raptors remove .            # recall the pack (leaves CLAUDE.md and .bak files alone)
raptors where               # print the pack's source path
raptors help                # all subcommands
```

**Personal by default.** `raptors install` treats the pack as *your* tooling and adds
`.claude/` to the project's `.gitignore` so it never leaks into commits. Re-installing
never duplicates the entry; if the repo already has an `!.claude/` un-ignore rule (a
team that deliberately shares the pack), it's respected — nothing is added. Pass
`--shared` when the team wants the pack committed alongside the code. `update` /
`update-all` never touch `.gitignore` — the sharing decision is made at install time.

**Git init on first install.** If the target isn't already a git repo, `raptors install`
asks once whether to `git init` (recommended — `/raptors:build`'s auto-commit needs a
repo, and cheap rollback between tickets is worth having from day one). It also offers
to set `origin` to a remote URL if you provide one (optional — commits work locally
without a remote; push whenever you're ready). Pass `--no-git` to skip the prompt
(scripted installs, or when you prefer to init the repo yourself). Existing repos are
never touched.

**Safe to run on a repo that already has a `.claude/`.** The installer only writes
the files it owns; your other agents/commands are untouched. If a name *does* collide
(e.g. the repo already has its own `agents/planner.md`), the installer **backs up the
existing file to `<name>.bak` before overwriting** — nothing is silently lost. Use
`--dry-run` first to see exactly what would be added vs. overwritten:

```
raptors install . --dry-run
  unchanged agents/coder.md
  OVERWRITE agents/planner.md  (existing → agents/planner.md.bak)
  add       commands/raptors/ship.md
  Dry run — nothing written. Would overwrite 1, add 1 file(s).
```

To restore an original after an overwrite: `mv agents/planner.md.bak agents/planner.md`.

**From inside a Claude session in that project:**
```
/raptors-install            # copy
/raptors-install --link     # symlink
```

Then give the pack context:
```bash
cp ~/Documents/raptors/templates/CLAUDE.md.template /path/to/project/CLAUDE.md
# edit it: stack, verify commands, conventions, domain rules
```
(`/raptors-install` will offer to create and fill this in for you.)

## Using the raptors

Inside a project that has the pack installed and a `CLAUDE.md`:

```
/raptors:explore how does authentication work
/raptors:triage  add a "remember me" checkbox to the login form
/raptors:ship    fix the off-by-one in pagination on the orders page
/raptors:review                 # reviews the working-tree diff
/raptors:review 42              # reviews PR #42
```

`/raptors:ship` runs all core stages with autonomous handoff and stops only when an
agent needs a human decision. Retry loops (tester→coder, reviewer→coder) are
capped at 2 to bound cost.

---

## Updating the pack everywhere

```bash
cd ~/Documents/raptors && git pull
```
- Repos installed with `raptors link` get updates automatically (symlinks).
- Repos installed with `raptors install` (copy): run `raptors update .` in each.

## Design principles baked into every raptor

- **Discover, don't assume the stack** — read `CLAUDE.md` + nearest files.
- **Narrow roles** — planning, coding, testing, reviewing never blur.
- **Structured handoff** — each agent's output is the next one's input.
- **Escalation contract** — agents return `needs-clarification` / `plan-is-wrong` / `bug-found` instead of guessing.
- **Clean diffs** — smallest change, reuse before create, cleanup only within touched hunks.
- **No git, no commits** — the human commits.

## Cost notes

The pack is tuned for cost as well as quality — important when one `/raptors:ship` spawns 5–6 agents.

**Model tiering** — each agent runs on the cheapest model that does its job well:

| Tier | Agents | Why |
|---|---|---|
| **Opus** | architect, planner, debugger, reviewer, security-reviewer, critic, reframer, chairman, evaluator, incident-responder, data-modeler, api-designer | Judgment calls where a weaker model costs you in bad plans / missed bugs / mushy decisions |
| **Sonnet** | coder, tester, verifier, api-verifier, strategist, designer, stylist, copywriter, web-polish, seo, slopwatch, optimist, outsider, operator, integrator, support-liaison | Capable execution at a fraction of Opus cost |
| **Haiku** | researcher, scribe, release-writer, run-watcher | Read/search/write-docs — mechanical work, no deep reasoning needed |

This keeps the expensive reasoning on Opus while the grunt work runs cheap. Adjust any agent's `model:` frontmatter to taste.

Other levers:
- All pipeline agents read `CLAUDE.md`, so **keep it lean** (a few hundred lines). A root `CLAUDE.md` is auto-loaded by Claude Code, so referencing it is nearly free — bloat is the only real cost.
- The big multiplier is **stages × loops**, not file reads. `/raptors:ship` caps retries at 2.
- The `(security)` stage is **conditional** — it fires only on dependency / sensitive-surface diffs, so routine work pays nothing.
- Use the lighter pipelines (`/raptors:explore`, `/raptors:review`, `/raptors:status`) when you don't need the full build loop.

## Customizing

- **Drop a raptor:** delete its `agents/*.md` and remove it from the relevant command. Core 4 (planner, coder, tester, reviewer) is the `/raptors:ship` minimum.
- **Change a model:** edit the `model:` field in an agent's frontmatter.
- **Add a pipeline:** new `commands/raptors/*.md` that orchestrates existing agents.
- **After any add/remove:** run `raptors check` to verify the files and the CLI's `AGENTS`/`COMMANDS` arrays are in sync (this is what keeps `raptors remove` correct). Maintainer guidance lives in [CLAUDE.md](CLAUDE.md).

## Layout

```
raptors/
├── README.md
├── bootstrap.sh                 one-time per-machine setup (PATH + bootstrap command)
├── install.sh                   thin wrapper around bin/raptors
├── bin/raptors                  the CLI you run from any terminal
├── agents/                      the raptors (flat, role-named)
├── commands/
│   ├── raptors/                 the pipelines → /raptors:<name>
│   └── raptors-install.md       flat bootstrap → /raptors-install
└── templates/
    └── CLAUDE.md.template       per-project context glue
```

## License

[MIT](LICENSE) © hernanosaurus — use it, fork it, adapt it freely.
