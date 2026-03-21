---
name: session-management
description: >
  Manages session start and end for software projects.
  Activates at the beginning of every session when a .dev/ directory is detected.
  Reads STATUS.md, loads active build package, checks git status, and presents
  a status briefing before any work begins.
---
# Session Management

Ensures continuity between Claude Code sessions.

## When this skill activates

This skill activates **at the start of every session** when a `.dev/` directory is detected in the current project root.

## Session start behavior

### 1. Read project state

- Read `.dev/STATUS.md` for current project status
- If an active package is listed, read its spec from `.dev/packages/`
- Run `git status` to check for uncommitted changes

### 2. Present status briefing

**If an active package exists**, show:

```
Project: [name from PROJECT.md]
Active Package: [package name] ([status], [X/Y] tasks complete)
Branch: [current branch name] ([N] uncommitted files)
Last session: [date] — [summary from STATUS.md]
Mode: [mode from STATUS.md]
Ready to continue?
```

**If no active package**, show:

```
Project: [name from PROJECT.md]
No active package. Run /dev:package new to create one.
```

### 3. Check for uncommitted work

If `git status` shows uncommitted changes, warn the user:

> There are [N] uncommitted files from the last session. Would you like to commit them before continuing?

## Session end behavior

Session end is handled by the `/dev:save` command (BP-03). This skill does not handle session end.
