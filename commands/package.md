---
description: Manage build packages — create, list, start, or complete packages
---
Manage build packages for the current project.

Usage:
- /dev:package new — create a new build package through interactive interview
- /dev:package list — show all packages with their current status
- /dev:package start BP-XX — set a package as active and create its git branch
- /dev:package done — run quality gates and mark the active package as complete

$ARGUMENTS

Read `$ARGUMENTS` to determine which subcommand was requested. If no subcommand is given, show the usage list above.

First, check that `.dev/` exists. If not, say: "No project initialized. Run /dev:init first." and stop.

---

## Subcommand: new

Create a new build package through an interactive interview.

### Interview (one question at a time — wait for each answer):

1. "What's the goal of this package?" → capture a one-paragraph description
2. "What files will it produce?" → capture a list of file paths with brief descriptions (these become the deliverables checklist)
3. "What packages does it depend on?" → list of BP-XX references, or "None"
4. "How do we know it's done? List the acceptance criteria." → testable conditions
5. "What is explicitly NOT part of this package?" → out of scope items
6. "What involvement mode? (autopilot / narrator / guided / pair)" → default to narrator if unsure

Do NOT ask all questions at once. One question, one answer, then the next.

### Generate the package

After the interview:

1. **Determine the next package number** by reading existing files in `.dev/packages/`. If no files exist, start with BP-01. Otherwise, find the highest number and increment by 1.

2. **Generate the filename:** `BP-XX-short-name.md` — derive short-name from the goal (lowercase, hyphens, max 30 chars).

3. **Auto-generate the Tasks section.** Based on the goal and deliverables, break the work into logical steps:
   - Typically one task per deliverable, plus setup and testing tasks
   - Each task should be completable in one sitting
   - Number them sequentially

4. **Present the task list to the user for confirmation** before saving:
   > Here's the task breakdown I've generated. Want to adjust anything?
   >
   > 1. [task 1]
   > 2. [task 2]
   > ...

   Wait for the user to confirm or request changes. Apply any changes they request.

5. **Create the package file** in `.dev/packages/` using this exact format:

```markdown
# BP-XX: [Name]

## Goal
[From interview]

## Depends On
- [BP-YY Name] — or "None"

## Involvement Mode
[From interview]

## Deliverables
- [ ] path/to/file — description
- [ ] path/to/other — description

## Tasks
1. [Task description]
2. [Task description]
3. [Task description]

## Acceptance Criteria
- [ ] [From interview]
- [ ] [From interview]

## Out of Scope
- [From interview]

## Status
- **State:** not_started
- **Progress:** 0/[N] tasks
- **Branch:** —
- **Started:** —
- **Completed:** —
```

6. **Update `.dev/STATUS.md`** — add the new package to the Package Overview table.

7. **Confirm:** "Created BP-XX: [name]. Run /dev:package start BP-XX when ready to begin."

---

## Subcommand: list

Show all packages in a formatted table.

1. Read all files in `.dev/packages/`
2. For each file, extract the package number, name, State, Progress, and Branch from the Status section
3. Display:

```
Build Packages:

| # | Package | Status | Progress | Branch |
|---|---------|--------|----------|--------|
| BP-01 | [Name] | [state] | [X/Y] | [branch or —] |
| BP-02 | [Name] | [state] | [X/Y] | [branch or —] |

Valid states: `not_started`, `in_progress`, `review`, `done`
```

If no packages exist: "No packages yet. Run /dev:package new to create one."

---

## Subcommand: start BP-XX

Start working on a specific package.

1. **Find the package.** Read the specified package file from `.dev/packages/`. Match on the BP-XX number in the filename. If it doesn't exist: "Package BP-XX not found. Run /dev:package list to see available packages."

2. **Check dependencies.** Read each package listed in the "Depends On" section. For each dependency, read its package file and verify State is "done". If any dependency is not done: "Can't start BP-XX yet. Dependency BP-YY is not complete."

3. **Check for active package.** Read STATUS.md. If another package is currently active: "BP-YY is currently active. Finish or pause it first. Run /dev:package done to complete it, or manually update STATUS.md to pause it."

4. **Check previous package is merged.** Read the Package Overview table in STATUS.md. Find the most recently completed package (State: done). If it has a Branch field that is NOT "merged" and NOT "—":
   - Silently check if the branch still exists: `git branch --list [branch-name]`
   - If the branch still exists (not yet merged): "The PR for BP-YY ([branch name]) hasn't been merged yet. Merge it first, then come back. Run: `git checkout main && git pull && git branch -d [branch-name]`"
   - Stop here — do not allow starting the next package.
   - If the branch does NOT exist (already merged/deleted): proceed normally. Update the package's Branch field to "merged" in its spec and in STATUS.md.

5. **Confirm with the user.** Say: "Ready to start BP-XX: [name]? This will create a branch and set it as active." Wait for confirmation. If the user says no or wants to change something, stop.

6. **Start the package.** If confirmed:
   - Derive the branch name from the package filename: `bp/XX-short-name`
   - Run: `git checkout -b bp/XX-short-name`
   - Update the package file's Status section:
     - State: `in_progress`
     - Branch: `bp/XX-short-name`
     - Started: today's date
   - Update `.dev/STATUS.md`:
     - Set Active Package fields: Package name, Branch, Status (in_progress), Progress, Mode
     - Update the package overview table
   - **GitHub issue (optional):** Silently check if `gh` CLI is available (`which gh`). If available, create a GitHub issue: `gh issue create --title "BP-XX: [package name]" --body "[goal from package spec]"`. Store the issue number in the package spec Status section by adding: `- **Issue:** #[number]`. If `gh` is not available, skip this step silently.
   - Confirm: "Started BP-XX: [name]. Branch: bp/XX-short-name. Mode: [mode]. First task: [task 1 description]"

---

## Subcommand: done

Complete the active package. Runs quality gates first.

Read `$ARGUMENTS` for optional flags. If `--force` is present, this is a force override (see step 3b).

1. **Check for active package.** Read STATUS.md. If no active package: "No active package." Stop.

2. **Read the package spec.** Find and read the active package file from `.dev/packages/`.

3. **Run quality gates.** Execute the full `/dev:review` quality gate sequence (5 gates: deliverables, lint, tests, TODOs, acceptance criteria).

   **3a. If all gates pass:** proceed to step 4.

   **3b. If any gate fails:**
   - Show the full quality gate results
   - Say: "Quality gates did not pass. Fix the issues and run /dev:review again."
   - Offer: "Or run /dev:package done --force to override. The override will be logged in DECISIONS.md."
   - Stop here (unless --force flag is present).

   **3c. If --force flag is present:**
   - Ask the user: "Why are you overriding the quality gates?" Wait for their rationale.
   - Determine the next decision number by reading `.dev/DECISIONS.md`
   - Log a decision in `.dev/DECISIONS.md`:
     ```
     ## D-XXX: Quality gate override for BP-XX
     - **Date:** [today]
     - **Package:** BP-XX
     - **Context:** Quality gates did not fully pass when marking package done
     - **Decision:** Override accepted by user
     - **Rationale:** [user's rationale]
     - **Alternatives:** Fix the failing gates
     - **Revisit when:** N/A
     ```
   - Proceed to step 4.

4. **Complete the package.**
   - Mark all remaining unchecked items in the Deliverables list as checked: `- [x]`
   - Update the package file's Status section:
     - State: `review`
     - Progress: `[N]/[N] tasks`
     - Completed: today's date
   - **After PR is created:** set State to `review` (not `done`). The package transitions to `done` only when the branch is merged. The merge verification in `/dev:package start` handles this automatically — when the next package is started and the branch no longer exists, the previous package is updated to `done` with Branch set to "merged".
   - Update `.dev/STATUS.md`:
     - Clear the Active Package section (set Package to "None", Branch to "main", Status to "initialized", Progress to "—", Mode to "—")
     - Update the package overview table to show this package as "done"
   - Stage all changes and commit: `[BP-XX] Package complete — [name]`
   - **Pull request (optional):** Silently check if `gh` CLI is available (`which gh`). If available:
     - Push the branch: `git push -u origin bp/XX-short-name`
     - Create a PR: `gh pr create --title "[BP-XX] [package name]" --body "[auto-generated from package spec: Goal, Deliverables checklist, Acceptance Criteria. Include 'Closes #[issue number]' if an issue was created during start]"`
     - Tell the user: "BP-XX complete. PR created: [URL]. Review and merge when ready."
   - If `gh` is NOT available:
     - Tell the user: "BP-XX complete. Branch bp/XX-short-name is ready to merge. Push and create a PR: `git push -u origin bp/XX-short-name` then visit: https://github.com/[remote]/compare/bp/XX-short-name"
