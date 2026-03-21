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

## When this skill activates

This skill activates at the start of **every interaction** where the user asks to write code, create files, or modify files. It runs before any code is written.

## Behavior

### 1. Check for .dev/ directory

Look for a `.dev/` directory in the current project root.

**If `.dev/` does NOT exist**, stop and tell the user:

> This project hasn't been initialized yet. Run /dev:init to set up project management.

Do NOT write any code. Wait for the user to initialize.

### 2. Check for active build package

Read `.dev/STATUS.md` and check the `Active Package` section.

**If no package is active** (Package is "None"), stop and tell the user:

> No build package is active. Run /dev:package new to create one, or /dev:package start BP-XX to resume an existing one.

Do NOT write any code. Wait for the user to start a package.

### 3. Verify scope

If a package is active, read its spec from `.dev/packages/` and check whether the user's requested work falls within the package's deliverables and tasks.

**If the work is within scope**, proceed normally.

**If the work is out of scope**, flag it to the user and offer three options:

1. Add this task to the current package
2. Create a new package for this work
3. Skip — do it without tracking (not recommended)

Wait for the user to choose before proceeding.
