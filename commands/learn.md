---
description: Show learning progress or explain a concept
---
View your learning progress or get an explanation of a specific concept.

$ARGUMENTS

## When run with no arguments: `/dev:learn`

1. Check `.dev/` exists. If not: "No project initialized. Run /dev:init first." Stop.
2. Read `.dev/LEARNING.md`
3. If the concepts table is empty: "No concepts tracked yet. As we work together, I'll log new concepts here."
4. If concepts exist, display the table sorted by most recently seen (most recent first):

```
📚 Learning Progress

| Concept | First Seen | Times Seen | Comfort Level |
|---------|-----------|------------|---------------|
| [concept] | [package] | [count] | [level] |
| ... | ... | ... | ... |

Summary:
- Total concepts: [N]
- New: [count] | Learning: [count] | Familiar: [count] | Confident: [count]
```

## When run with a topic: `/dev:learn [topic]`

1. Check `.dev/` exists. If not: "No project initialized. Run /dev:init first." Stop.
2. Read `.dev/LEARNING.md`
3. Search for the topic in the concepts table (case-insensitive, partial match OK)

**If the topic is found:** explain it at the current comfort level:
- **new:** Full explanation with analogy and example from the current project
- **learning:** Brief reminder — one sentence plus reference to where they first saw it
- **familiar:** Quick one-line definition
- **confident:** "You've marked [concept] as confident. Want a refresher anyway?"

**If the topic is NOT found:** treat as new. Give a full explanation with analogy, then add it to LEARNING.md with comfort level "new", first seen = current date, times seen = 1.

## Notes

This is a partial implementation. Full learning analytics, auto-progression, and concept recommendations will be added in BP-09.
