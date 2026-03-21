---
name: code-standards
description: >
  Enforces coding conventions defined in the project's .dev/STANDARDS.md file.
  Activates whenever writing or reviewing code.
  Checks formatting, naming, file structure, and project-specific rules.
---
# Code Standards

Reads and enforces the project's coding standards.

## Mode Awareness

Read the active involvement mode from .dev/STATUS.md.
- **Autopilot:** apply standards silently
- **Narrator:** explain which standard is being applied and why, especially on first encounter
- **Guided:** tell the user which standard applies and ask them to apply it
- **Pair:** apply formatting standards automatically, explain architectural standards

## Core behavior

- Read .dev/STANDARDS.md at start of any coding task
- Apply conventions to all code written
- Flag violations during code review
- Standards are project-specific, not hardcoded

Full enforcement implementation in BP-07.
