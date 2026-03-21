---
description: Show current project state — active package, progress, branch, blockers
---
Show the current project status in a clear, formatted report.

Follow these steps exactly:

## Step 1: Check for .dev/ directory

If `.dev/` does not exist, say:

> No project initialized. Run /dev:init first.

Stop here.

## Step 2: Read project state

1. Read `.dev/PROJECT.md` to get the project name
2. Read `.dev/STATUS.md` to get the current status, active package, last session, and package overview
3. If an active package is listed in STATUS.md, read its spec from `.dev/packages/` to get task details

## Step 3: Check git state

1. Run `git status` to get the current branch name and count of uncommitted files (modified, untracked, staged)
2. Run `git log --oneline -5` to get the 5 most recent commits

## Step 4: Present the status report

**If an active package exists:**

```
📋 Project Status: [project name from PROJECT.md]

Active Package: BP-XX [name] ([status], [X/Y] tasks complete)
Branch: [current branch] ([N] uncommitted files)
Mode: [involvement mode from STATUS.md]

Last Session: [date]
[summary from STATUS.md]

Next: [next task from STATUS.md]
Blockers: [blockers from STATUS.md, or "None"]

Recent Commits:
- [commit 1]
- [commit 2]
- [commit 3]
- [commit 4]
- [commit 5]

Package Overview:
| Package | Status |
|---------|--------|
[table from STATUS.md Package Overview section]
```

**If no active package:**

```
📋 Project Status: [project name]

No active package. Run /dev:package new to create one, or /dev:package start BP-XX to resume.

Package Overview:
[table from STATUS.md, or "No packages created yet"]
```

## Formatting rules

- Show the project name from PROJECT.md, not the directory name
- For uncommitted files, count all modified, untracked, and staged files
- If any STATUS.md field is missing or malformed, show "—" for that field rather than crashing
- Keep the output clean — no extra blank lines or filler text
