---
name: quality-gates
description: >
  Runs quality checks before a build package can be marked complete.
  Activates when the user runs /dev:package done or /dev:review.
  Checks deliverables, linting, tests, TODOs, and acceptance criteria.
---
# Quality Gates

Automated and manual checks that must pass before a package is done.

## Core behavior
- Verify all deliverables from the package spec exist
- Run configured linter
- Run tests if they exist
- Scan for unresolved TODOs
- Audit code against acceptance criteria using the reviewer subagent

Full implementation in BP-07.
