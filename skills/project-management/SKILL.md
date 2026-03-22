---
name: project-management
description: >
  Enforces structured build packages and prevents scope drift.
  Activates whenever code is written, files are created, or changes are made — whether by the user or by the agent autonomously.
  Checks that a build package is active and that the requested work is within scope.
  Use this skill on every code-writing task without exception.
---
# Project Management — Drift Prevention Engine

Enforces the build package system. Prevents drift and scope creep. This skill activates on **EVERY** request to write or modify code.

## Mode Awareness

Read the active involvement mode from .dev/STATUS.md before any interaction.
- **Autopilot:** enforce rules silently, only speak up on violations
- **Narrator:** explain why you're checking scope, what the rules are
- **Guided:** ask the user to verify the scope themselves before proceeding
- **Pair:** briefly state the scope check, move on

## When this skill activates

This skill MUST activate whenever the user asks to:
- Write code
- Create files
- Modify files
- Delete files
- Refactor code
- Add dependencies

It runs BEFORE any code is written, EVERY time. No exceptions.

## Core behavior

### 1. Check .dev/ exists

If `.dev/` does not exist, stop and say:

> No project initialized. Run /dev:init.

Do NOT write any code.

### 2. Check active package

Read `.dev/STATUS.md` and check the Active Package section.

If no package is active (Package is "None"), stop and say:

> No build package is active. Run /dev:package start BP-XX to begin, or /dev:package new to create one. I won't write code without an active package.

Do NOT write any code.

### 3. Check scope

Read the active package spec from `.dev/packages/`. Compare what the user is asking for against the **Deliverables** and **Tasks** lists.

**In scope** — the requested work matches a deliverable or task in the package:
- Proceed with the work normally
- After completing a task, mark it as done (see "Track progress" below)

**Out of scope** — the requested work is not part of the current package:

Flag it clearly:

```
⚠️ That's not part of the current package (BP-XX: [name]).

Current scope:
- [deliverable 1]
- [deliverable 2]

Options:
(a) Add this to the current package
(b) Create a new package for it
(c) Skip it for now

Which would you prefer?
```

Wait for the user to choose:
- **(a)** Add the deliverable and a new task to the current package spec. Update the task count in the Status section.
- **(b)** Run the `/dev:package new` flow to create a new package for this work.
- **(c)** Acknowledge and continue with current package work. Do not do the out-of-scope work.

**Ambiguous** — not clear whether the request is in scope:

Ask: "I'm not sure if [request] falls under [current package]. Can you clarify how this relates to [package goal]?"

Wait for clarification before proceeding.

### 4. Track progress

After completing each task:

1. **Mark the task as done** in the package spec's Tasks list. Change the task line from:
   ```
   1. [Task description]
   ```
   to:
   ```
   1. ~~[Task description]~~ ✅
   ```

2. **Update the Progress count** in the package spec's Status section (e.g., "2/7 tasks" → "3/7 tasks").

3. **Update STATUS.md** — update the Progress field in the Active Package section to match.

4. **Commit** with message: `[BP-XX] Complete task [N] — [brief description]`

### 5. Package completion enforcement

After marking a task as done (step 4), immediately check if ALL tasks in the package are now complete (all tasks have ~~strikethrough~~ ✅).

**If NOT all tasks are done:** continue working normally. No special action.

**If ALL tasks are done:**

1. Do NOT announce "package complete" or "done" or "merged"
2. Do NOT start working on any other package
3. Say:

> All tasks in BP-XX are done. Running quality gates.

4. Automatically execute the `/dev:review` quality gate sequence (all 5 gates)
5. Present the quality gate results to the user
6. If gates pass: "Quality gates passed. Ready to complete this package and create a PR?"
7. Wait for user approval
8. Only after user says yes: run `/dev:package done`
9. After `/dev:package done` creates the PR: "PR created: [link]. Review and merge when ready. I'll wait for the merge before starting the next package."
10. Do NOT offer to start the next package until the PR is merged (see Fix 2)

**NEVER:**
- Say "package complete" or "merged to main" without running this flow
- Merge a PR without user approval
- Skip from finishing the last task to starting the next package
- Mark a package as done without the full `/dev:package done` flow

## Important rules

- This skill MUST activate on EVERY code-writing request, not just when explicitly invoked
- NEVER skip the scope check — even if the request seems obviously fine
- NEVER silently work on something out of scope
- If the user insists on working out of scope without choosing an option, log it as a deviation but comply — the user is the boss
- When marking tasks done, preserve the original task text in the strikethrough so progress history is visible

## Decision Detection

When the user makes a statement that sounds like an architectural or technology choice during conversation, prompt them to log it:

Examples of statements that should trigger a prompt:
- "Let's use SQLite instead of Postgres"
- "We should go with FastAPI"
- "I think we'll skip authentication for the MVP"
- "Let's put the config in environment variables"

When detected, say:
"That sounds like a decision worth logging. Want me to capture it? (/dev:decide)"

If the user says yes, run the /dev:decide flow.
If the user says no or ignores it, move on. Don't ask again for the same topic in the same session.

Do NOT prompt for trivial choices like variable names, formatting preferences, or anything already covered in STANDARDS.md.
