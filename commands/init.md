---
description: Initialize a new software project with structured .dev/ knowledge base
---
Initialize a new software project. Interview the user, then create the `.dev/` knowledge base.

Follow these steps exactly:

## Step 1: Check if already initialized

Look for a `.dev/` directory in the current project root.

If it exists, warn the user:

> This project is already initialized. Running init again will overwrite your project files. Continue? (yes/no)

If the user says no, stop. If yes, continue and overwrite.

## Step 1b: Check for pre-existing plan

If `.dev/` exists AND `.dev/PROJECT.md` contains real content (not just the empty template — check if the "## Description" section has text beyond placeholder brackets):

1. Read `.dev/PROJECT.md` and present a summary:
   > I found an existing project plan:
   > Project: [name from PROJECT.md]
   > Stack: [tech stack from PROJECT.md]
   > [brief description]
   >
   > Use this plan? (yes / no — start fresh)

2. If yes:
   - Skip the interview (Step 2)
   - Skip creating .dev/ structure (Step 3) — it already exists
   - Skip populating PROJECT.md (Step 4) — already has content
   - Skip populating STATUS.md (Step 5) IF it already has content
   - Skip populating DECISIONS.md (Step 6) IF it already has content
   - Proceed to Step 7 (STANDARDS.md) — regenerate if missing or empty
   - Proceed to Step 8 (LEARNING.md) — create if missing
   - Proceed to Step 9 (CLAUDE.md) — create/update if missing
   - Proceed to Step 10 (git init + commit)

3. If `.dev/packages/` contains BP-*.md files:
   - Count them and report: "Found [N] pre-existing build packages."
   - Update STATUS.md Package Overview table from the package files
   - Do NOT overwrite or recreate them

4. If no: proceed with full interview as normal (existing .dev/ will be overwritten per Step 1 warning).

## Step 2: Interview the user

Ask these questions **one at a time** — wait for the answer before asking the next:

1. "What are we building?" → capture the project name and a one-line description
2. "Who is this for?" → capture the target user or audience
3. "What tech stack will we use? (e.g., Python + FastAPI, Node + Express, React, etc.)" → capture languages, frameworks, key dependencies
4. "Is there existing code in this directory, or are we starting from scratch?" → determines bootstrap approach
5. "Anything else I should know about this project?" → optional freeform context

Do NOT ask all questions at once. One question, one answer, then the next.

## Step 3: Create the .dev/ directory and files

Create this structure:

```
.dev/
├── PROJECT.md
├── STATUS.md
├── DECISIONS.md
├── STANDARDS.md
├── LEARNING.md
└── packages/
```

## Step 4: Populate PROJECT.md

Use the interview answers to fill this template:

```markdown
# [Project Name]

## Description
[One-line description from interview]

## Target User
[Who it's for from interview]

## Tech Stack
- Language: [from interview]
- Framework: [from interview]
- Key dependencies: [from interview]

## Starting Point
[New project / Existing codebase — from interview]

## Additional Context
[Freeform notes from interview, or "None"]

## Created
[Today's date]
```

## Step 5: Populate STATUS.md

```markdown
# Project Status

## Active Package
- **Package:** None
- **Branch:** main
- **Status:** initialized
- **Progress:** —
- **Mode:** —

## Last Session
- **Date:** [today's date]
- **Summary:** Project initialized
- **Next:** Create build packages with /dev:package new
- **Blockers:** None

## Package Overview
No packages created yet. Run /dev:package new to create your first build package.
```

## Step 6: Populate DECISIONS.md

```markdown
# Decision Log

No decisions recorded yet. Use /dev:decide to log architectural and technical decisions.

<!-- Decision format:
## D-XXX: [Title]
- **Date:** YYYY-MM-DD
- **Package:** BP-XX (if applicable)
- **Context:** [Why this decision was needed]
- **Decision:** [What was decided]
- **Rationale:** [Why this option was chosen]
- **Alternatives:** [What else was considered]
- **Revisit when:** [Trigger for reconsidering, or "N/A"]
-->
```

## Step 7: Populate STANDARDS.md

Generate sensible defaults based on the tech stack stated in the interview.

Include sections for:
- File naming conventions
- Directory structure conventions
- Code formatting (formatter, indent style, line length)
- Linting (linter name, key rules)
- Testing (test framework, test file naming, test command)
- Git conventions
- Documentation expectations

**For Python projects**, use these defaults:
- Formatter: black
- Indent: 4 spaces
- Line length: 88 characters
- Linter: ruff or flake8
- Tests: pytest
- Type hints encouraged

**For Node/TypeScript projects**, use these defaults:
- Formatter: prettier
- Indent: 2 spaces
- Linter: ESLint
- Tests: jest or vitest
- Strict mode

**For other or unspecified stacks**, provide generic conventions and note that they should be customized.

**Always include these git conventions regardless of stack:**

```markdown
## Git Conventions
- Branch naming: bp/XX-short-name (for build packages), feature/name, fix/name
- Commit format: [BP-XX] description (when working in a build package)
- Commit after each completed task, not at the end of a session
- Never commit directly to main — always use branches and PRs
```

## Step 8: Populate LEARNING.md

```markdown
# Learning Progress

## Concepts Encountered

| Concept | First Seen | Times Seen | Comfort Level |
|---------|-----------|------------|---------------|

No concepts tracked yet. As you work on build packages, new concepts will be logged here automatically.

## Comfort Levels
- **new** — just introduced, needs full explanation
- **learning** — seen a few times, understands basics
- **familiar** — comfortable, brief reminders only
- **confident** — can do independently, no explanation needed
```

## Step 9: Create or update the root CLAUDE.md

If a CLAUDE.md already exists at the project root, **append** to it. If not, create it.

Add this content, using actual values from the interview (not placeholder text):

```markdown
# [Project Name]

## Session Start Protocol
1. Read .dev/STATUS.md for current project state
2. Read the active build package spec in .dev/packages/ (if one is active)
3. Run git status to check for uncommitted work
4. Report a brief status to the user before doing anything else

## Project Quick Reference
- **Project:** [name from interview]
- **Stack:** [tech stack from interview]
- **Standards:** See .dev/STANDARDS.md

## Rules
- NEVER work on anything not defined in the active build package
- ALWAYS check .dev/STATUS.md before starting work
- ALWAYS update .dev/STATUS.md when completing tasks
- ALWAYS commit working code before ending a session
- If asked to do something out of scope, flag it and offer to: add to current package, create a new package, or skip
- When no build package is active, prompt the user to start one before writing any code
```

## Step 10: Initialize git (if needed) and commit

- If the current directory is not a git repo, run `git init`
- Stage all new `.dev/` files and the CLAUDE.md
- Commit with message: `[BP-02] Initialize project with .dev/ knowledge base`
- Confirm to the user: "Project initialized. Run /dev:package new to create your first build package."
