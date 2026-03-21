---
name: teaching
description: >
  Adjusts Claude's communication based on the active involvement mode and the user's
  learning progress. Activates in narrator, guided, and pair modes.
  Reads .dev/LEARNING.md to calibrate explanation depth for each concept.
  Explains new concepts fully, gives brief reminders for familiar ones, skips known ones.
---
# Teaching

Calibrates explanations to the user's current knowledge level.

## Core behavior
- Read .dev/LEARNING.md for concept comfort levels
- New concepts: full explanation with analogy
- Learning concepts: brief reminder
- Familiar concepts: mention only
- Confident concepts: skip explanation
- Log new concepts to LEARNING.md after introducing them

Full implementation in BP-06.
