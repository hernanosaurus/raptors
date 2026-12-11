---
description: Audit a website or web app for AI-generated default patterns — the visual, layout, content, technical, and UX tells that make a product feel assembled rather than considered. Runs the slopwatch agent against a screenshot, component path, feature name, URL, or the whole frontend. Returns a scored slop report ranked by impact, with concrete removal steps.
argument-hint: <target — screenshot path(s), component path(s), URL, feature name, or leave empty to audit the whole frontend>
---

You are running the **slopwatch** agent on:

> $ARGUMENTS

This is a slop audit — identifying the AI-generated default patterns that make a product feel synthetic rather than built for a specific purpose. Not a UX critique (that's `/raptors:design-review`), not a production-readiness check (that's `/raptors:polish-review`), not an SEO audit (that's `/raptors:seo-review`), not a visual-style audit (that's `/raptors:style-review`). This one asks: *was any of this decided, or was it assembled by analogy to other websites?*

## Interpreting $ARGUMENTS

The target can be any of:

- **Screenshot(s)** — one or more image paths. The slopwatch agent reads them with Read.
- **Component path(s)** — files or directories in the repo.
- **URL** — a public site. If browsing tools aren't available, ask the human for screenshots of: the landing/home page, a core feature screen, a form, and a mobile viewport.
- **Feature name** — freeform (e.g. "the pricing page", "the onboarding flow", "the dashboard").
- **Empty** — audit the whole frontend. The agent locates the frontend root, reads the main routes and key components, and walks the taxonomy systematically.

## Steps

1. **Invoke the `slopwatch` sub-agent.** Pass `$ARGUMENTS` verbatim. Tell it explicitly: *"Audit mode. Walk the full slop taxonomy layer by layer, score each layer, rank all findings by impact. Do not write code or propose new designs — flag defaults and suggest what decision needs to be made."*

2. **Ground the audit in project context.** The agent reads `CLAUDE.md` and any design-system or brand doc first — so it doesn't flag intentional choices (a declared brutalist aesthetic, a single-mode brand, an internal tool that explicitly skips marketing conventions) as slop.

3. **No code changes.** This is a gap audit. Fixes ship via `/raptors:ship` per finding.

4. **Return the agent's report as-is**, followed by a suggested workflow line:
   - Heavy slop (score 7+) → *"Start with the clusters — run `/raptors:ship "<cluster description>"` to clear the highest-concentration area first."*
   - Medium slop (score 4–6) → *"Targeted passes — run `/raptors:ship "<top finding>"` for each high-impact item."*
   - Light slop (score 1–3) → *"Minor defaults only — worth cleaning up when touching those areas anyway."*
   - Clean (score 0) → *"No significant slop patterns found. Run `/raptors:design-review` if you want a UX critique."*

## Rules

- **Read before auditing.** No hallucinated findings — if the target can't be located, say so and stop.
- **No production code.** Ever.
- **Context first.** Establish what kind of product this is before walking the taxonomy. A dark SaaS is not a marketing site; an internal admin tool is not a consumer product.
- **Rank by signal strength × visibility.** A gradient hero headline every visitor sees outranks a shadcn default in a rarely-visited settings panel.
- **Respect declared style.** If `CLAUDE.md` names a visual direction (brutalism, glassmorphism, maximalism), don't flag its characteristic patterns as slop — flag only the patterns that contradict or dilute it.
- **Distinct from `/raptors:design-review`, `/raptors:polish-review`, `/raptors:seo-review`, `/raptors:style-review`.** Those four cover UX principles, production completeness, findability, and visual vocabulary respectively. This one covers default-pattern detection.

## Final report

Return the slopwatch agent's **audit output** (Target, Core diagnostic, Slop score, Layer scores, Findings ranked by impact, Clusters, Not applicable list, The one thing) followed by the one-line suggested workflow above.
