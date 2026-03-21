---
description: Show learning progress or explain a concept
---
View your learning progress, get explanations, or manage concept comfort levels.

$ARGUMENTS

Read `$ARGUMENTS` to determine the subcommand. Supported forms:
- `/dev:learn` — show enhanced progress view
- `/dev:learn [topic]` — explain a specific concept
- `/dev:learn reset [topic]` — demote a concept to "new"
- `/dev:learn promote [topic]` — promote a concept to "confident"

## Prerequisites

Check `.dev/` exists. If not: "No project initialized. Run /dev:init first." Stop.

Read `.dev/LEARNING.md`.

---

## `/dev:learn` (no arguments) — Enhanced progress view

If the concepts table is empty: "No concepts tracked yet. As we work together, I'll log new concepts here." Stop.

If concepts exist, display:

```
📚 Learning Progress

Concepts: [total] tracked
  New: [count]  |  Learning: [count]  |  Familiar: [count]  |  Confident: [count]

Recent concepts:
  [concept] — [comfort level] (seen [N] times, first in BP-XX)
  [concept] — [comfort level] (seen [N] times, first in BP-XX)
  [concept] — [comfort level] (seen [N] times, first in BP-XX)

Coming up next:
  Based on [active package name or next package], you'll likely encounter:
  - [concept] — [brief description of what it is]
  - [concept] — [brief description of what it is]
```

**Recent concepts:** show the 5 most recently seen concepts, sorted by last encounter.

**Coming up next:** read the active build package spec (or the next not_started package if none is active) from `.dev/packages/`. Examine the deliverables and tasks to predict what technical concepts will be involved. List 3-5 concepts the user is likely to encounter, with brief descriptions. If the concept is already in LEARNING.md, note their current comfort level.

---

## `/dev:learn [topic]` — Enhanced explanation

1. Search for the topic in the concepts table (case-insensitive, partial match OK)

**If the topic is found:** explain it at the current comfort level:
- **new:** Full explanation with analogy and example from the current project
- **learning:** Brief reminder — one sentence plus reference to where they first saw it
- **familiar:** Quick one-line definition
- **confident:** "You've marked [concept] as confident. Want a refresher anyway?"

**If the topic is NOT found:** treat as new. Give a full explanation with analogy, then add it to LEARNING.md with comfort level "new", first seen = current date, times seen = 1, last clarified = current date.

After explaining, add:

```
Related concepts: [list of concepts that are related and already in LEARNING.md]
You last saw this in: [package where it was last encountered]
```

Update the "Last Clarified" column in LEARNING.md to today's date for this concept.

---

## `/dev:learn reset [topic]`

1. Search for the topic in LEARNING.md (case-insensitive, partial match OK)
2. If not found: "[topic] is not tracked yet. Nothing to reset."
3. If found:
   - Set comfort level to "new"
   - Set Times Seen to 0
   - Clear the Last Clarified field
4. Confirm: "Reset [topic] to 'new'. I'll explain it fully next time it comes up."

---

## `/dev:learn promote [topic]`

1. Search for the topic in LEARNING.md (case-insensitive, partial match OK)
2. If not found: "[topic] is not tracked yet. Run `/dev:learn [topic]` first to add it."
3. If found:
   - Set comfort level to "confident"
4. Confirm: "Marked [topic] as 'confident'. I won't explain it unless you ask."
