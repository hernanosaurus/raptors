---
description: Configure this repo for the raptors — create a tuned settings.json (permissions for the verify commands), ask whether to wire up Playwright MCP so the verifier can browser-check frontend tasks, scaffold .mcp.json if other external tools are needed, and ensure CLAUDE.md exists. Run once per repo after installing the pack.
argument-hint: [optional: "mcp" to also prompt for other external tool servers]
---

You are configuring the current repo so the raptors run smoothly. This is project
setup — you create config files, you don't write feature code.

Locate the kit's templates:
```bash
KIT="$(raptors where 2>/dev/null || echo "$HOME/Documents/raptors")"
```

## Steps

1. **Detect the stack.** Inspect the repo (package.json / pyproject / go.mod / etc.) to find the real lint, typecheck, test, and build commands. Don't assume names. Also note whether the stack is **frontend-ish** (has a UI — React / Vue / Svelte / Astro / Next / Nuxt / SvelteKit / Remix / Solid / plain HTML+CSS with a dev server). This drives the Playwright prompt in step 4.

2. **Create `.claude/settings.json`** (from `$KIT/templates/settings.json.template`):
   - Fill the `permissions.allow` list with the **actual verify commands** you detected, so agents don't prompt on every run.
   - Keep the deny list for destructive operations.
   - If `.claude/settings.json` already exists, **merge** (add missing allows) rather than overwrite — show the diff and confirm with the user.

3. **Ensure `CLAUDE.md` exists.** If missing, offer to create it from `$KIT/templates/CLAUDE.md.template` and fill it in from the detected stack/conventions (or suggest running `/raptors:onboard` for a deeper pass on an existing codebase).

4. **Playwright MCP — ask whether to wire up browser verification.** This is what powers the `verifier` agent inside `/raptors:ship` for frontend tasks (it walks the ticket's `## Acceptance criteria` in a real Chromium window: measures layout, clicks through flows, screenshots each state). Without it, the verifier reports `blocked` and ship continues without browser verification — the project still works, you just don't get the "is the modal actually centered?" check.

   **If the stack is frontend-ish, ask by default:**
   > "This project looks like a frontend stack ({{detected framework}}). Want me to wire up Playwright MCP so the verifier can browser-check your UI tasks? (recommended — about 30 seconds, one-time 150MB Chromium download the first time you use it) [Y/n]"

   **If the stack is backend-only** (pure API / CLI / library / server with no UI), skip this step entirely — tell the user in the final report that Playwright MCP wasn't offered because the stack has no UI. They can always add it later if that changes.

   **On "yes" — wire it up:**
   1. Register the MCP server:
      ```bash
      claude mcp add playwright npx '@playwright/mcp@latest'
      ```
      This writes the registration locally for this project. Run it from the repo root.
   2. Trigger the Chromium download (one-time per machine, ~150MB):
      ```bash
      npx playwright install chromium
      ```
      Tell the user this may take a minute on first run and that it only happens once.
   3. Verify it registered — remind the user they can run `/mcp` in a fresh Claude session to confirm `playwright` appears in the server list.

   **On "no" — skip but record it.** Note in the final report that Playwright MCP was offered and declined, so the user remembers that ship on frontend tasks will report `verifier: blocked (no browser MCP configured)` and continue. They can re-run `/raptors:setup` later to opt in.

5. **Other MCP servers (only if `$ARGUMENTS` contains "mcp", or the project clearly needs external tools beyond Playwright):**
   - Explain what MCP servers are (external tools: DB, APIs, Jira, Figma…).
   - Ask which the project needs.
   - Scaffold `.mcp.json` (repo root) from `$KIT/templates/mcp.json.template` with the chosen servers, using **env var references for secrets — never literal credentials.**
   - Remind the user to add the real env values to their shell/.env (gitignored) and that `.mcp.json` may need to be added to version control or not, per their preference.

6. **Decision records:** the scribe's shelf at `.claude/docs/decisions/` is created by `raptors install`. You don't need to do anything here — decisions are written per-run when a real architectural call is made, following `$KIT/templates/decision.md.template`.

> Note: the full scribe shelf (`.claude/docs/notes/`, `findings/`, `backlogs/`, `handoffs/`, `decisions/`) is created by `raptors install` — you don't need to do anything here.

## Rules

- **Never write real secrets** into any file. Env var references only.
- **Merge, don't clobber** existing config — confirm changes with the user first.
- **Ask, don't auto-install Playwright.** The ~150MB Chromium download is opt-in — the user needs to know it's happening.
- Setup only; no feature code.

## Final report

```
## /raptors:setup result
**Stack:** detected framework(s), frontend-ish yes/no.
**Verify commands detected:** lint / typecheck / test / build.
**settings.json:** created / merged — permissions added.
**CLAUDE.md:** present / created / suggested onboard.
**Playwright MCP:** wired up (browser verifier active on frontend ships) / declined (verifier will skip browser checks) / not offered (backend-only stack).
**Other MCP:** configured (which servers) / skipped.
**Decision records:** `.claude/docs/decisions/` ready (scribe writes per-run).
**Next:** "you're set — run `/raptors:start` and the concierge will prescribe the next 1-3 commands for this repo (existing codebase → onboard; empty repo → kickoff; etc.)."
```
