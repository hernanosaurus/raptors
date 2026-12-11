---
description: Full post-ship UI quality sweep — runs anti-slop → design-review → copy-review → polish-review → seo-review in sequence, then merges all findings into one prioritized master report. Pass a target (screenshot, URL, component path, feature name) or leave empty to audit the whole frontend.
argument-hint: <target — screenshot path(s), component path(s), URL, feature name, or leave empty for whole frontend>
---

You are orchestrating the **launch-review** pipeline on:

> $ARGUMENTS

This runs five audit agents in sequence — each one builds on the previous — and merges their findings into a single prioritized master report. The human gets one document, not five, with everything ranked by impact and grouped into actionable batches.

**Do not do the audit work yourself.** Delegate every stage to the named agent. Pass the previous stage's output forward so each agent has full context.

## Why this order

1. **anti-slop first** — removes default patterns before anyone critiques quality. No point auditing UX hierarchy on a layout that's about to change.
2. **design-review second** — once defaults are identified, evaluate the actual UX: hierarchy, feedback, trust, conversion.
3. **copy-review third** — copy is part of UX but rewrites often invalidate layout changes; audit after layout is understood.
4. **polish-review fourth** — production-completeness checklist once the design and copy picture is clear.
5. **seo-review last** — findability work depends on stable HTML structure; run after everything else is settled.

## Interpreting $ARGUMENTS

Pass the same target to every stage. The target can be any of:

- **Screenshot(s)** — one or more image paths.
- **Component path(s)** — files or directories in the repo.
- **URL** — a public site or page.
- **Feature name** — freeform (e.g. "the pricing page", "the checkout flow").
- **Empty** — audit the whole frontend. Each agent locates the relevant surface independently.

## Flags

- `--no-seo` — skip the seo-review stage (useful for internal tools with no public pages).
- `--no-copy` — skip copy-review (useful when copy is already locked or in a separate pass).
- `--quick` — each agent returns findings only (no rewrites, no walkthroughs, top 5 gaps per stage). Faster; use when you want a broad scan before a deeper pass.

Strip flags from `$ARGUMENTS` before passing the target to agents.

## Stages

### Stage 1 — slopwatch (anti-slop audit)

Invoke the **slopwatch** agent. Pass `$ARGUMENTS` (stripped of flags) verbatim. Tell it:

*"Audit mode. Walk the full slop taxonomy layer by layer. Score each layer. Return all findings ranked by impact. If `--quick` was set, return the top 5 findings only — no full checklist walkthrough."*

Collect its full output. Note:
- The **slop score** (0–10)
- The **layer with the highest score** (most concentrated slop)
- The **"one thing"** it surfaces at the end of its report
- Any **clusters** (3+ patterns in one area)

### Stage 2 — designer (design-review)

Invoke the **designer** agent in review mode. Pass:
- `$ARGUMENTS` (the target)
- The slopwatch findings summary (slop score, top clusters, the one thing) so the designer knows which areas are already flagged for default patterns and can focus on UX quality issues that go *beyond* the defaults.

Tell it: *"Review mode. Audit UX quality against the 18 principles. The slopwatch has already flagged default patterns — focus on UX principle violations: hierarchy, feedback, trust, conversion, accessibility, states. If `--quick` was set, return the top 5 issues only."*

Collect its full output. Note:
- The **overall scores** (Usability · Accessibility · Clarity · Visual Hierarchy · Conversion · Trust)
- The **blockers and majors**
- The **Final Verdict**

### Stage 3 — copywriter (copy-review)

Skip this stage entirely if `--no-copy` was passed.

Invoke the **copywriter** agent in review mode. Pass:
- `$ARGUMENTS` (the target)
- The designer's findings (specifically any notes about copy hierarchy, CTA clarity, or empty/error state copy) so the copywriter can align rather than duplicate.

Tell it: *"Review mode. Audit copy against the 22 principles. The designer has already flagged UX issues — focus on copy-specific violations: headline specificity, benefit-before-feature, objection handling, CTA clarity, AI copy tells (em dashes, two-beat antithesis, power verbs), in-product microcopy (error messages, empty states, button labels, toast copy). If `--quick` was set, return the top 5 issues with rewrites only."*

Collect its full output. Note:
- The **overall scores** (Clarity · Specificity · Trust · Voice · Scannability · CTA Strength)
- The **blockers and majors with rewrites**
- **What to fix first**

### Stage 4 — web-polish (polish-review)

Invoke the **web-polish** agent. Pass:
- `$ARGUMENTS` (the target)
- A brief summary of what the previous stages found, so the agent can skip items that are already flagged and focus on production-completeness gaps the other agents don't cover.

Tell it: *"Audit mode. Walk the 25 production-completeness checks. Focus on table-stakes features: mobile menu, 404 page, hover states, loading states, empty states, skip links, dark mode, keyboard focus, etc. Skip UX and copy critiques — those are covered. If `--quick` was set, return the top 5 gaps only."*

Collect its full output. Note:
- The **overall polish score**
- The **section scores**
- **Top gaps ranked by user impact**

### Stage 5 — seo (seo-review)

Skip this stage entirely if `--no-seo` was passed.

Invoke the **seo** agent in review mode. Pass:
- `$ARGUMENTS` (the target)
- A note that copy and HTML structure have been reviewed in prior stages, so the agent can focus on SEO-specific gaps without duplicating copy or UX observations.

Tell it: *"Review mode. Audit SEO health against the 25 fundamentals: on-page (titles, meta, H1, canonical, schema), technical (sitemap, robots, redirects, HTTPS), performance (Core Web Vitals, mobile, images), content and authority (intent match, AEO/LLMO readiness, analytics). Pull live state via Bash where possible. If `--quick` was set, return the top 5 gaps only."*

Collect its full output. Note:
- The **overall SEO health score**
- The **group scores**
- **Top gaps ranked by SEO impact**
- Any **black-hat / risky patterns**

## Deduplication and merge rules

Before writing the master report, review all findings across the five stages and deduplicate:

- If two agents flag the same element for different reasons (e.g., slopwatch flags a gradient CTA as a default pattern AND the designer flags it as a visual hierarchy violation), **keep both findings** — they are distinct issues with distinct fixes — but group them under the same element so the human sees "this one thing has two problems."
- If two agents flag the same element for the same reason (e.g., both polish-review and design-review flag "missing hover states"), **keep only the more specific finding** and note it was flagged by both.
- If the slopwatch flags a floating contact button as a potential slop pattern AND polish-review flags its absence as a production gap, **surface the tension explicitly** — the right answer depends on whether this product needs one; don't silently resolve it in one direction.

## Final report

```
## /raptors:launch-review — <target>

**Mode:** full | quick
**Flags:** --no-seo | --no-copy | none
**Stages completed:** list which of the 5 ran

---

## Headline verdict
Two sentences: overall state of the product's UI quality. What the dominant pattern is (heavy slop, strong UX with weak copy, solid everything but SEO gaps, etc.).

---

## Master findings — ranked by impact

Rank ALL findings from all five stages together, by impact × visibility.
Group into three tiers:

### Fix before launch
[blocker-level findings from any stage]
For each:
- **[Stage]** Finding — one-line description
- Why it matters: one sentence
- Fix: `run /raptors:ship "<one-line ask>"`

### Fix this sprint
[major findings from any stage]
Same shape.

### Fix when convenient
[minor findings from any stage]
Same shape — terse, one line each, no elaboration needed.

---

## By-stage scores

| Stage         | Score        | Headline                  |
|---------------|--------------|---------------------------|
| Anti-slop     | <n>/10 slop  | <one line>                |
| Design        | <n>/5 avg    | <one line>                |
| Copy          | <n>/5 avg    | <one line>                |
| Polish        | <n>/5        | <one line>                |
| SEO           | <n>/5        | <one line>                |

---

## Clusters (fix together)

Groups of findings from different stages that share a root cause or the same area of the UI — fix them in one pass rather than five separate ships.

For each cluster:
**[Area]** — which stages flagged it, what the shared root cause is, suggested combined fix.

---

## Tensions

Findings where two stages disagree or flag opposing issues (e.g., one says "add floating chat" and another says "floating chat is slop"). Surface these without resolving them — the human decides.

---

## The one thing

Across all five stages: the single change with the highest combined impact. One sentence.

---

## Suggested commit sequence

Ordered list of `/raptors:ship` calls the human should run, in the right order:
1. `run /raptors:ship "<fix that unblocks others>"` — why first
2. `run /raptors:ship "<next fix>"` — why second
...

(Stop at 5–7 items. The minor fixes don't need a sequence — they can be batched or skipped.)
```

## Rules

- **Autonomous handoff.** Move stage → stage without asking the user. Each stage gets the previous stage's summary as context.
- **No code changes.** This is a multi-stage audit. Every fix goes through `/raptors:ship`.
- **Don't skip stages** unless a flag explicitly says to, or the target genuinely doesn't apply (e.g., an internal tool with no public pages — seo-review is `n/a`; say so in the report).
- **Don't collapse findings to avoid duplication.** If slopwatch and designer both flag something for different reasons, keep both — they represent different fixes.
- **Surface tensions, don't resolve them.** When two stages disagree, tell the human. Don't silently pick one.
- **If a stage returns nothing to flag**, say so explicitly in the by-stage scores ("no findings") rather than omitting the row.
- **Quick mode compresses, doesn't skip.** `--quick` returns fewer findings per stage but still runs all stages (unless `--no-seo` / `--no-copy` also passed).
