---
description: End session — save progress, commit work, update status
---
Run the session end routine. Save progress, update status, and commit work.

Follow these steps exactly:

## Step 1: Check for .dev/ directory

If `.dev/` does not exist, say:

> No project initialized. Run /dev:init first.

Stop here.

## Step 2: Generate session summary

Reflect on the work done in this session and determine:

1. **Summary** — what was accomplished this session, in 1-2 sentences
2. **Next** — what should be done in the next session
3. **Blockers** — anything preventing progress, or "None"

## Step 3: Update .dev/STATUS.md

Update the **Last Session** section with:
- **Date:** today's date
- **Summary:** the summary from Step 2
- **Next:** the next task from Step 2
- **Blockers:** blockers from Step 2

If tasks were completed during the session and an active package is listed, update the **Progress** field in the Active Package section to reflect the new count (e.g., "3/7 tasks").

Do NOT change the Package Overview table — that is managed by /dev:package commands.

Keep the STATUS.md format consistent and parseable. Do not add new sections or change the structure.

## Step 4: Commit uncommitted changes

Run `git status` to check for uncommitted changes.

**If there are uncommitted changes:**
- Stage all changes
- Determine the commit message format:
  - If an active build package is known: `[BP-XX] Session save — [brief description of what was done]`
  - If no active package: `[session] Save — [brief description of what was done]`
- Commit with that message

**If there are no uncommitted changes:**
- Skip the commit step

## Step 5: Confirm to the user

**If a commit was made:**

```
💾 Session saved.

Summary: [what was done]
Next: [what to do next session]
Committed: [commit hash] on branch [branch name]

See you next time. Run /dev:status at the start of your next session.
```

**If nothing to commit:**

```
💾 Session saved.

Summary: [what was done]
Next: [what to do next session]
No uncommitted changes to commit.
```

## Rules

- Always update STATUS.md before committing, so the status file is included in the commit
- The summary should reflect actual work done, not planned work
- Keep the commit message concise — under 72 characters for the subject line
- Do NOT push to remote — only commit locally. The user decides when to push.
