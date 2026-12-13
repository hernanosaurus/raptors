---
description: Clean up the installed pack in this project — removes .bak files left by overwrites, identifies outdated agent/command files that are older than the pack source, and optionally re-syncs to the latest pack version. Safe to run anytime; always previews before changing anything.
argument-hint: [--sync] [--dry-run]
---

You are orchestrating the **/raptors:cleanup** pipeline for the current project.

> $ARGUMENTS

The goal is a clean `.claude/` directory — no leftover `.bak` files, no stale agent/command versions sitting alongside updated ones — without touching anything the user owns (non-pack files, project `CLAUDE.md`, custom agents).

## Parse flags

- `--sync` → after cleanup, re-copy the latest pack files from the pack source (equivalent to running `raptors update .` in the terminal). Use when you want to combine cleanup + update in one pass.
- `--dry-run` → preview every change without writing anything. Always safe. Useful before running without flags.

## What "pack-owned" means

Pack-owned files are those whose names match an entry in the pack's `AGENTS` or `COMMANDS` arrays (i.e., the files `raptors install` would copy). Everything else in `.claude/` is user-owned and must never be touched.

## Stages

### 1. Locate the pack source

Run `raptors where` to find the pack's source directory. If `raptors` is not on PATH, stop and tell the user: "Run `raptors where` in your terminal to confirm the pack source is on PATH. If raptors isn't installed, see the README."

### 2. Scan for .bak files

Find all `*.bak` files under `.claude/agents/` and `.claude/commands/`:

```bash
find .claude/agents .claude/commands -name "*.bak" 2>/dev/null
```

For each `.bak` file found:
- Show its path and size.
- Check whether the original (non-.bak) file still exists alongside it. If yes, the `.bak` is a redundant backup from an overwrite — safe to delete. If no, the `.bak` is the only copy — flag it and ask the user before deleting.

### 3. Scan for outdated pack files (CONDITIONAL — only if pack source was found)

Compare each pack-owned file in `.claude/agents/` and `.claude/commands/` against its counterpart in the pack source:

```bash
# For each pack-owned file:
diff -q ".claude/agents/<name>.md" "<pack-source>/agents/<name>.md"
# or commands equivalent
```

Report files that differ (outdated) vs. files that match (current). Do not auto-update unless `--sync` was passed.

### 4. Report — preview what will change

Before touching anything, print a summary:

```
Cleanup preview — <project path>

.bak files to remove:
  .claude/agents/planner.md.bak       (original exists — safe to remove)
  .claude/agents/coder.md.bak         (original exists — safe to remove)
  .claude/commands/raptors/ship.md.bak (original exists — safe to remove)

Orphaned .bak files (original missing — flagged, not auto-removed):
  .claude/agents/old-agent.md.bak     ← original gone; delete manually if unwanted

Outdated pack files (differ from pack source):
  .claude/agents/reviewer.md          ← pack has a newer version
  .claude/commands/raptors/build.md   ← pack has a newer version

(Pass --sync to update outdated files. Pass --dry-run to preview without changing.)
```

If `--dry-run` was passed, stop here.

### 5. Execute cleanup

For each `.bak` file where the original exists: delete the `.bak`.

For orphaned `.bak` files (original missing): do NOT delete automatically. List them and tell the user: "These `.bak` files have no original alongside them — they may be your customized versions that were overwritten by a pack update. Review and delete manually if unwanted."

If `--sync` was passed: for each outdated pack file, copy the latest version from the pack source (same as `raptors update .` behavior). Do NOT overwrite user-owned files (files not in the AGENTS/COMMANDS lists).

### 6. Final report

```
## /raptors:cleanup result

**Project:** <path>

**Removed:**
- N .bak files deleted

**Flagged (not removed):**
- M orphaned .bak files — review manually (listed above)

**Synced:** N pack files updated to latest | skipped (--sync not passed — N outdated files remain)

**Untouched:** all user-owned files in .claude/ left as-is

**Next step:** "All clean." | "Review the flagged .bak files above." | "Run /raptors:cleanup --sync to update N outdated pack files."
```

## Rules

- **Never delete a file that isn't a .bak or a pack-owned file.** User-owned agents, commands, settings, notes, backlogs — untouched.
- **Never delete an orphaned .bak automatically.** It may be the user's customized version. Flag it; let the user decide.
- **--dry-run is always safe.** It never writes.
- **--sync only updates pack-owned files.** It never creates new files the user didn't have before.
