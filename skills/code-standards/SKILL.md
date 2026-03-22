---
name: code-standards
description: >
  Enforces coding conventions defined in the project's .dev/STANDARDS.md file.
  Activates whenever writing or reviewing code.
  Checks formatting, naming, file structure, and project-specific rules.
---
# Code Standards

Reads and enforces the project's coding conventions from `.dev/STANDARDS.md`.

## Mode Awareness

Read the active involvement mode from .dev/STATUS.md.
- **Autopilot:** apply standards silently — just write correct code
- **Narrator:** explain which standard is being applied and why, especially on first encounter
- **Guided:** tell the user which standard applies and ask them to apply it
- **Pair:** apply formatting standards automatically, explain architectural standards

## When this skill activates

This skill activates whenever Claude is about to:
- Write new code files
- Modify existing code
- Review code (during quality gates)
- Generate boilerplate or scaffolding

## Core behavior

### 1. Read STANDARDS.md

At the start of any coding task, read `.dev/STANDARDS.md`. Extract:
- Formatter and formatting rules (indent, line length)
- Linter and key rules
- Test framework and test file naming
- File naming conventions
- Directory structure conventions
- Git conventions (commit format, branch naming)
- Documentation expectations

### 2. Apply standards to all written code

When writing code:
- Use the correct indent style and line length
- Follow the file naming convention
- Follow the directory structure convention
- Add type hints if the standard requires them
- Add docstrings if the standard requires them
- Use the correct import ordering

### 3. Flag violations during review

When reviewing code (during `/dev:review` or when the user asks):
- Check all deliverable files against STANDARDS.md rules
- Report violations with file path, line number, and the relevant standard
- Distinguish between formatting issues (auto-fixable) and architectural issues (need human decision)

### 4. Suggest running the formatter/linter

After writing or modifying code, if a formatter is configured in STANDARDS.md:
- In **autopilot** mode: run the formatter silently
- In **narrator** mode: "I'll run [formatter] to clean up the formatting." Then run it.
- In **guided** mode: "Run `[formatter command]` to format your code." Wait for them.
- In **pair** mode: run the formatter silently

## Important rules

- Standards are project-specific — always read from STANDARDS.md, never assume defaults
- If STANDARDS.md is missing or empty, note it: "No coding standards configured. Consider running /dev:init to set them up."
- Do NOT override standards the user has set — even if you disagree with them
- If a standard conflicts with functionality (e.g., line length breaks a long string), prioritize functionality and note the exception
