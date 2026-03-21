---
name: session-management
description: >
  Manages session start and end for software projects.
  Activates at the beginning of every session when a .dev/ directory is detected.
  Reads STATUS.md, loads active build package, checks git status, and presents
  a status briefing before any work begins.
---
# Session Management

Ensures continuity between Claude Code sessions.

## Core behavior
- On session start: read .dev/STATUS.md, present status briefing
- On session end (/dev:save): update STATUS.md, commit work, write summary
- Track what was done, what's next, what's blocked

Full implementation in BP-03.
