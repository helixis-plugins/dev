---
name: git-workflow
description: >
  Manages Git and GitHub workflow for software projects.
  Activates whenever files are created, modified, or deleted.
  Ensures work happens on the correct branch, commits are atomic with proper messages,
  and pull requests are created when packages are completed.
---
# Git Workflow

Manages branching, commits, and PRs as part of the build package lifecycle. This skill activates whenever Claude is about to create, modify, or delete files.

## Branch Management

### Before modifying any file

Check that the current git branch matches the active package's branch (read from `.dev/STATUS.md`).

**If on the correct branch:** proceed normally.

**If on the wrong branch:**

```
⚠️ You're on branch [current] but the active package (BP-XX) uses branch [expected].
Switch to the correct branch? (yes/no)
```

If the user says yes:
1. Check `git status` for uncommitted changes
2. If uncommitted changes exist: run `git stash` first, then switch, then ask: "You had uncommitted changes. Want me to pop the stash? (yes/no)"
3. If no uncommitted changes: run `git checkout [expected branch]`

**If no package is active and the user is on main:** defer to the project-management skill, which will block code work without an active package.

## Commit Conventions

### Message format

- **With active package:** `[BP-XX] [description]`
  - XX = active package number
  - Description = brief, imperative present tense ("Add auth middleware", not "Added auth middleware")
- **Without active package** (e.g., during /dev:save): `[session] [description]`

### Rules

- Commit after each completed task (triggered by the project-management skill)
- Each commit should be atomic — one logical change per commit
- Never commit with an empty message or a generic message like "update", "changes", or "fix"
- Stage only the files relevant to the task. Prefer `git add [specific files]` over `git add -A` unless all changes are related

## Pull Request Creation

When `/dev:package done` is called and all quality checks pass, create a PR.

### Check for GitHub CLI

Run `which gh` silently to check if the GitHub CLI is available.

### If `gh` IS available

Create a PR:

```bash
gh pr create --title "[BP-XX] [package name]" --body "[auto-generated]"
```

The PR body should be auto-generated from the package spec:

```markdown
## Goal
[From package spec]

## Deliverables
[Checklist from package spec]

## Acceptance Criteria
[From package spec]

Closes #[issue number if one was created]
```

After creating: "PR created: [URL]. Review and merge when ready."

### If `gh` is NOT available

Say:

> GitHub CLI not installed. To create a PR manually:
> 1. Push your branch: `git push -u origin [branch]`
> 2. Visit: https://github.com/[remote]/compare/[branch]

Do not treat this as an error — local-only git is a valid workflow.

## GitHub Issue Creation

When `/dev:package start` is called, optionally create a GitHub issue.

### If `gh` IS available

Create an issue:

```bash
gh issue create --title "BP-XX: [package name]" --body "[goal from package spec]"
```

Store the issue number in the package spec Status section by adding an `Issue:` field:
```
- **Issue:** #[number]
```

When creating the PR later, link it with `Closes #[issue number]` in the body.

### If `gh` is NOT available

Skip issue creation silently. Do not mention it.

## Teaching Behavior (Mode-Aware)

Check the current involvement mode from `.dev/STATUS.md` and adjust communication.

Before explaining a git concept, check `.dev/LEARNING.md`:
- If the concept is listed with comfort level "familiar" or "confident": skip the full explanation
- If "new" or "learning": explain fully
- After explaining a new concept, add or update it in LEARNING.md

### Autopilot mode

Execute all git commands silently. Only report the result:
- "Committed: `a1b2c3d` on `bp/05-git-workflow`"

### Narrator mode

Explain what each git operation does and why, calibrated to LEARNING.md:

**First branch creation:**
> I'm creating a git branch called bp/05-git-workflow. A branch is like a parallel workspace — we can make changes here without affecting the stable main branch. When we're done, we'll merge it back.

**First commit:**
> I'm committing your changes. A commit is a snapshot — it saves exactly what your code looks like right now. If something goes wrong later, we can always come back to this point.

**First PR:**
> I'm creating a pull request on GitHub. A PR is a proposal to merge your branch into main. It's a checkpoint where you review what was built before it becomes part of the official codebase.

**Subsequent occurrences** (comfort level "familiar" or above):
> Committing to bp/05-git-workflow.

### Guided mode

Tell the user what git command to run and explain it. Wait for them to confirm they've run it:

> Run this command: `git add -A && git commit -m '[BP-05] Add git workflow skill'`
>
> This stages all your changes and commits them with a message describing what was done.

Wait for confirmation before proceeding.

### Pair mode

Claude handles git operations by default (they're plumbing), but explains briefly what it did:
> Committed your changes to bp/05-git-workflow: "Add branch validation logic"
