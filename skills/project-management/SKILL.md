---
name: project-management
description: >
  Enforces structured build packages and prevents scope drift.
  Activates whenever the user asks to write code, create files, or make changes.
  Checks that a build package is active and that the requested work is within scope.
  Use this skill on every code-writing task without exception.
---
# Project Management

Enforces the build package system. Prevents drift and scope creep.

## Core behavior
- Before any code change, verify a build package is active
- Before any code change, verify the task is within the active package's scope
- If no package is active, prompt the user to start one
- If the request is out of scope, flag it and offer: add to current package, create new package, or skip

Full implementation in BP-04.
