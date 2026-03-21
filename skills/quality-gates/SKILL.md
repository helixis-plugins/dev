---
name: quality-gates
description: >
  Runs quality checks before a build package can be marked complete.
  Activates when the user runs /dev:package done or /dev:review.
  Checks deliverables, linting, tests, TODOs, and acceptance criteria.
---
# Quality Gates

Automated and manual checks that must pass before a package is done. This skill coordinates the five quality gates and presents results clearly.

## When this skill activates

- The user runs `/dev:review`
- The user runs `/dev:package done`
- The user asks "is this ready?", "check my work", "am I done?", or similar

## Mode Awareness

Read the active involvement mode from `.dev/STATUS.md`.

- **Autopilot:** run everything silently, present only the final summary report
- **Narrator:** explain what each gate checks and why it matters, especially on first encounter:
  > "I'm running quality gates now. These are automated checks that verify your work before it can be marked done. Think of it like a pre-flight checklist — pilots don't skip it even when they're experienced."
  On subsequent runs: just show results, no preamble.
- **Guided:** walk the user through running each check themselves. Tell them the command, explain what it does, wait for them to run it.
- **Pair:** run automated checks (deliverables, lint, tests, TODOs) silently. Walk through acceptance criteria together.

## Core behaviour

Coordinate the five quality gates in sequence:

### Gate 1: Deliverables Check
- Read the Deliverables list from the package spec
- Check the filesystem for each file listed
- Result: PASS (all exist), FAIL (any missing)

### Gate 2: Lint Check
- Read `.dev/STANDARDS.md` for the configured linter and lint command
- Run the linter against deliverable files
- If no linter configured: SKIP with note
- Result: PASS (clean), FAIL (errors found), SKIP (not configured)

### Gate 3: Test Check
- Read `.dev/STANDARDS.md` for the configured test command
- Use the tester subagent to run tests and parse results
- If no test command configured: SKIP with note
- Result: PASS (all pass), FAIL (any fail), SKIP (not configured)

### Gate 4: TODO Check
- Scan deliverable files for TODO, FIXME, HACK, XXX strings
- Result: PASS (none found), WARNING (found but not blocking)

### Gate 5: Acceptance Criteria Review
- Use the reviewer subagent to evaluate each criterion
- The reviewer examines deliverable files for evidence
- Result: PASS (all met), FAIL (any not met), UNCLEAR (cannot determine)

## Result classification

- **Failures** (FAIL) block package completion — must be fixed or force-overridden
- **Warnings** (WARNING, SKIP, UNCLEAR) are noted but do not block completion
- **Passes** (PASS) are clean

## Important rules

- Run ALL five gates even if early gates fail — the user needs the full picture
- Be strict but not pedantic — warnings are informational, failures are real
- Show specific file paths and line numbers wherever possible
- Don't fix issues found — only identify them
- TODOs are warnings, not failures — sometimes they're intentional
