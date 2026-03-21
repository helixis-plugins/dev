# software-developer

A Claude Code plugin for structured software development. Maintains project context, enforces build packages, manages Git workflow, and teaches you as you build. Designed to be a development partner that keeps projects organized and prevents scope drift — whether you're a beginner learning to code or an experienced developer managing complex builds.

## Installation

**Development (local):**
```bash
claude --plugin-dir /path/to/software-developer
```

**Production:**
Available via the Claude Code plugin marketplace (coming soon).

## Commands

All commands are prefixed with `/dev:`.

| Command | Description |
|---------|-------------|
| `/dev:init` | Initialize a new software project with structured .dev/ knowledge base |
| `/dev:status` | Show current project state — active package, progress, branch, blockers |
| `/dev:next` | Show the next task in the current build package |
| `/dev:save` | End session — save progress, commit work, update status |
| `/dev:package` | Manage build packages — create, list, start, or complete packages |
| `/dev:decide` | Log an architectural or technical decision with rationale |
| `/dev:review` | Run quality gates on the current build package |
| `/dev:mode` | Set involvement mode — autopilot, narrator, guided, or pair |
| `/dev:learn` | Show learning progress or explain a concept |
| `/dev:template` | Save or load project templates for reuse |

## Skills

Skills activate automatically based on context — no manual invocation needed.

| Skill | Description |
|-------|-------------|
| project-management | Enforces build packages and prevents scope drift on every code change |
| git-workflow | Manages branching, commits, and PRs as part of the build lifecycle |
| code-standards | Enforces project-specific coding conventions from .dev/STANDARDS.md |
| quality-gates | Runs quality checks before a build package can be marked complete |
| teaching | Adjusts explanation depth based on involvement mode and learning progress |
| session-management | Handles session start/end — loads context, saves progress |

## Agents

| Agent | Description |
|-------|-------------|
| reviewer | Code review subagent — audits code against build package acceptance criteria |
| tester | Test runner subagent — executes project tests and reports results |

## Status

This is **v0.1.0** — the plugin skeleton. All commands and skills are defined but return placeholder responses only. Real functionality is being built incrementally across build packages BP-02 through BP-10.
