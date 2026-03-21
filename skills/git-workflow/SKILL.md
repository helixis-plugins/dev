---
name: git-workflow
description: >
  Manages Git and GitHub workflow for software projects.
  Activates whenever files are created, modified, or deleted.
  Ensures work happens on the correct branch, commits are atomic with proper messages,
  and pull requests are created when packages are completed.
---
# Git Workflow

Manages branching, commits, and PRs as part of the build package lifecycle.

## Core behavior
- Verify work is on the correct branch before modifying files
- Commit after each completed task with format: [BP-XX] description
- Create PRs when packages are marked complete
- In narrator/guided modes, explain git concepts when first encountered

Full implementation in BP-05.
