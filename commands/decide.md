---
description: Log an architectural or technical decision with rationale
---
Record a decision in the project's DECISIONS.md with context, rationale, alternatives, and revisit triggers.

$ARGUMENTS

## Prerequisites

Check `.dev/` exists. If not: "No project initialized. Run /dev:init first." Stop.

## Quick-log path

If `$ARGUMENTS` contains inline text (e.g., `/dev:decide Use SQLite for local storage`), use the quick-log path:

1. Use the inline text as both the **title** and the **decision**
2. Ask only one question: "Why this choice?" → capture as rationale
3. Auto-fill the remaining fields:
   - **Context:** "Inline decision during [active package name from STATUS.md, or 'general work']"
   - **Alternatives:** "Not discussed"
   - **Revisit when:** "N/A"
4. Proceed to step 3 below (determine ID and append)

## Full interview path

If no inline text is provided, walk through an interactive interview — one question at a time:

1. "What's this decision about?" → short title
2. "What's the context? Why does this decision need to be made?" → context
3. "What did you decide?" → the choice
4. "Why this option?" → rationale
5. "What alternatives did you consider?" → alternatives (can be "None")
6. "When should we revisit this?" → trigger or "N/A"

Do NOT ask all questions at once. One question, one answer, then the next.

## Append to DECISIONS.md

1. Read `.dev/DECISIONS.md` and find the highest existing D-XXX number. If none exist, start with D-001.
2. Increment by 1 for the new decision ID.
3. Read `.dev/STATUS.md` to get the active package name (use "N/A" if none active).
4. Append to `.dev/DECISIONS.md` using this exact format:

```markdown
## D-XXX: [Title]
- **Date:** [today's date, YYYY-MM-DD]
- **Package:** [active package from STATUS.md, or "N/A"]
- **Context:** [from interview or auto-filled]
- **Decision:** [from interview or inline text]
- **Rationale:** [from interview]
- **Alternatives:** [from interview or "Not discussed"]
- **Revisit when:** [from interview or "N/A"]
```

5. Confirm: "Decision D-XXX logged: [title]"
