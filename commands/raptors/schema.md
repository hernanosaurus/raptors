---
description: Design a database schema change — new tables, column changes, relationships, indexes, or migration strategy — before writing any code. Routes through data-modeler → architect (if cross-cutting) → planner, producing a schema design and sequenced migration plan the coder can execute safely. No code is written.
argument-hint: <schema change description — what data needs to be stored, how it's queried, what changes>
---

You are orchestrating the **/raptors:schema** pipeline for:

> $ARGUMENTS

The goal is a reviewed schema design and a safe migration plan — before anyone writes code. Schema decisions are expensive to reverse once real data exists; the extra design pass here pays for itself the first time you avoid a table lock or a breaking migration in prod.

After this command completes, run `/raptors:ship "<task from schema output>"` to implement the migration.

## Stages

### 1. data-modeler — schema design

Invoke the **data-modeler** with the full task description.

- Output: `ready | needs-clarification`
- If `needs-clarification`: stop and ask the user the questions. Don't proceed — a schema built on wrong assumptions is worse than no schema.
- Output includes: proposed schema (tables, columns, types, constraints, indexes, FKs), migration strategy (ordered steps, zero-downtime notes), tradeoffs, and a decision to record.

### 2. architect — cross-cutting review (CONDITIONAL)

Invoke the **architect** only if the schema change is cross-cutting — it touches multiple subsystems, introduces a new pattern (soft-delete, audit trail, multi-tenancy, sharding), changes data ownership boundaries, or the data-modeler's output flagged it as structurally significant.

Skip if it's a contained change (adding a column, adding an index, a new table with one clear owner).

- Output: structural feedback, phasing adjustments, risks the data-modeler may have missed.
- If the architect proposes changes to the schema design, send them back to the **data-modeler** for a revised design. Cap: 1 loop.

### 3. planner — migration plan

Invoke the **planner** with the final schema design (data-modeler output + any architect adjustments).

- The planner turns the schema design into concrete, ordered migration steps the coder can execute.
- It names exact files (migration filenames, model files, seed files), the ORM or raw SQL approach, and any application-layer changes needed alongside the migration.
- Output: `ready | needs-clarification`
- If `needs-clarification` on a technical detail: resolve it autonomously (read the codebase). If a product decision: stop and ask the user.

### 4. scribe — decision record

Invoke the **scribe** (per-run mode) to write the design decision to `.claude/docs/decisions/NNNN_<slug>.md`.

Use the data-modeler's "Decision to record" section as the body. This is the institutional memory that explains *why* the schema is shaped the way it is — future developers (and future agent runs) will read it.

## Rules

- **No code is written.** This pipeline ends with a plan. Run `/raptors:ship` to implement it.
- **Schema design is a blocker for implementation.** Don't let the planner skip ahead if the data-modeler returned `needs-clarification`.
- **Preserve zero-downtime guidance.** The planner must carry the data-modeler's migration ordering into the step list — don't let it collapse a 3-step zero-downtime migration into one.

## Final report

```
## /raptors:schema result

**Task:** one line.
**Schema change:** what tables/columns/indexes were designed.
**Migration steps:** N steps, zero-downtime: yes/no.
**Architect:** invoked (what it added) / skipped (contained change).
**Decision recorded:** `.claude/docs/decisions/NNNN_<slug>.md`

### Schema summary
<data-modeler's proposed schema, condensed — table names, key columns, indexes, relationships>

### Migration plan
<planner's ordered steps — numbered, with filenames and what each step does>

### Next step
Run `/raptors:ship "<task description from planner output>"` to implement the migration.
```
