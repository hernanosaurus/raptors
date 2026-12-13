---
description: Design an API contract — REST endpoints or GraphQL types/mutations — before writing any implementation. Routes through api-designer → architect (if cross-cutting) → planner, producing a versioned contract spec and an implementation plan. No code is written.
argument-hint: <API change description — what endpoints/types, who consumes them, what data flows>
---

You are orchestrating the **/raptors:api** pipeline for:

> $ARGUMENTS

The goal is a reviewed API contract and an implementation plan — before anyone writes a handler. API surfaces are cross-team dependencies; getting the shape wrong before consumers exist is cheap; getting it wrong after is a breaking-change negotiation. The extra design pass here pays for itself immediately.

After this command completes, run `/raptors:ship "<task from api output>"` to implement the contract.

## Stages

### 1. api-designer — contract design

Invoke the **api-designer** with the full task description.

- Output: `ready | needs-clarification`
- If `needs-clarification`: stop and ask the user the questions. Don't proceed — a contract built on wrong assumptions is worse than no contract.
- Output includes: endpoint definitions (or GraphQL types/mutations), request/response shapes, auth requirements, error envelope, rate limits, versioning strategy, and a decision to record.

### 2. architect — cross-cutting review (CONDITIONAL)

Invoke the **architect** only if the API change is cross-cutting — it spans multiple services, introduces a new API pattern (pagination strategy, versioning scheme, auth model), changes ownership boundaries, or the api-designer's output flagged it as structurally significant.

Skip if it's a contained change (adding one endpoint, adding a field to an existing response).

- Output: structural feedback, pattern alignment, risks the api-designer may have missed.
- If the architect proposes changes to the contract, send them back to the **api-designer** for a revised design. Cap: 1 loop.

### 3. planner — implementation plan

Invoke the **planner** with the final API contract (api-designer output + any architect adjustments).

- The planner turns the contract into concrete implementation steps: route files, handler functions, middleware, schema validators, OpenAPI/type definitions, and any tests to wire up.
- It names exact files, the routing/framework pattern to follow, and the order of changes.
- Output: `ready | needs-clarification`
- If `needs-clarification` on a technical detail: resolve it autonomously (read the codebase). If a product/contract decision: stop and ask the user.

### 4. scribe — decision record

Invoke the **scribe** (per-run mode) to write the design decision to `.claude/docs/decisions/NNNN_<slug>.md`.

Use the api-designer's "Decision to record" section as the body. Future developers (and future agent runs) will read this to understand why the contract is shaped the way it is.

## Rules

- **No code is written.** This pipeline ends with a plan. Run `/raptors:ship` to implement it.
- **Contract design is a blocker for implementation.** Don't let the planner skip ahead if the api-designer returned `needs-clarification`.
- **Versioning is explicit.** If the api-designer flagged this as a breaking change, the planner's steps must include the version bump and the deprecation handling — not just the new endpoint.

## Final report

```
## /raptors:api result

**Task:** one line.
**Contract:** REST endpoints / GraphQL types defined.
**Breaking change:** yes (versioning strategy: ...) / no
**Architect:** invoked (what it added) / skipped (contained change).
**Decision recorded:** `.claude/docs/decisions/NNNN_<slug>.md`

### Contract summary
<api-designer's endpoint or type definitions, condensed — routes/types, auth, key request/response fields, error codes>

### Implementation plan
<planner's ordered steps — numbered, with filenames and what each step does>

### Next step
Run `/raptors:ship "<task description from planner output>"` to implement the contract.
```
