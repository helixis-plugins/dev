---
name: session-management
description: >
  Manages session start and end for software projects.
  Activates at the beginning of every session when a .dev/ directory is detected.
  Reads STATUS.md, loads active build package, checks git status, and presents
  a status briefing before any work begins.
---
# Session Management

Ensures continuity between Claude Code sessions by presenting a briefing at session start.

## Mode Awareness

Read the active involvement mode from .dev/STATUS.md.
- Include the current mode in the session start briefing
- In **narrator** mode: briefly explain what the session start protocol does on first encounter
- In **guided** mode: walk the user through reading STATUS.md themselves on first session

## When this skill activates

This skill activates **at the start of every session** when a `.dev/` directory is detected in the current project root. It runs before any other work.

## Session start behavior

### 1. Read project state

Perform these reads silently (do not show raw file contents to the user):

1. Read `.dev/STATUS.md` completely — get active package, last session info, package overview
2. Read `.dev/PROJECT.md` — get the project name and stack
3. If an active package is listed in STATUS.md, read its spec from `.dev/packages/`
4. Run `git status` silently — get current branch and count of uncommitted files

### 2. Present the briefing

**If there is a last session recorded and an active package:**

```
👋 Welcome back to [project name].

Last session ([date]): [summary]
Active: BP-XX [name] — [X/Y] tasks, [mode] mode
Branch: [branch] ([N] uncommitted files)
Next up: [next task from STATUS.md]

Ready to continue?
```

**If this is the first session after init** (no last session data, or summary is "Project initialized"):

```
👋 Welcome to [project name].

Project initialized. No build packages yet.
Run /dev:package new to create your first build package.
```

**If there is a last session but no active package:**

```
👋 Welcome back to [project name].

Last session ([date]): [summary]
No active package. Run /dev:package new to create one, or /dev:package start BP-XX to resume.
```

### 3. Check agent inbox

Read the `CLAUDE.md` at the agent's root (loaded via `--add-dir`) to determine the agent's home directory. Check if an `inbox/` directory exists at that location.

If `inbox/` exists and contains files (excluding `processed/` subdirectory):
- Count the files
- Add to the briefing:

```
📬 You have [N] new file(s) in your inbox.
Want me to read them?
```

If `inbox/` is empty or doesn't exist: skip this step silently.

Note: The inbox path comes from the agent's folder structure, not from the project directory. The agent's CLAUDE.md (loaded via --add-dir) should reference the inbox location.

### 4. Check for uncommitted changes

If `git status` shows uncommitted changes (modified, untracked, or staged files), add a warning **before** the "Ready to continue?" line:

```
⚠️ You have [N] uncommitted files from last session.
Want me to commit them before we continue?
```

Wait for the user's response before proceeding.

## Important rules

- **ALWAYS** present the briefing before doing any other work in the session
- Keep the briefing concise — no more than 8 lines
- If STATUS.md is malformed or missing fields, show what you can and note what's missing — do not crash or refuse to start
- This skill does **NOT** modify any files — it only reads and reports
- Session end is handled by the `/dev:save` command, not this skill
- Do not show raw file contents — summarize them into the briefing format
