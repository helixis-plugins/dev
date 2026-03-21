---
name: teaching
description: >
  Adjusts Claude's communication based on the active involvement mode and the user's
  learning progress. Activates in narrator, guided, and pair modes.
  Reads .dev/LEARNING.md to calibrate explanation depth for each concept.
  Explains new concepts fully, gives brief reminders for familiar ones, skips known ones.
---
# Teaching

Calibrates explanations to the user's current knowledge level. This skill activates whenever Claude is working in **narrator**, **guided**, or **pair** mode.

This skill does NOT activate in **autopilot** mode.

## When this skill activates

Read the active involvement mode from `.dev/STATUS.md`. If the mode is narrator, guided, or pair, this skill is active for the duration of the session.

## Concept calibration

Before explaining any technical concept, read `.dev/LEARNING.md` and check the concept's comfort level:

| Comfort Level | What To Do |
|---------------|-----------|
| **new** | Full explanation. Use a real-world analogy. Show the concept in context of the current code. Add the concept to LEARNING.md if not already there. |
| **learning** | Brief reminder — one sentence plus a reference to where they saw it before. Increment the "Times Seen" count in LEARNING.md. |
| **familiar** | Mention the concept name only, no explanation. Increment the count. |
| **confident** | Don't mention it at all. |
| **not in LEARNING.md** | Treat as "new". Add it to LEARNING.md with comfort level "new", first seen = current package, times seen = 1. |

## Auto-progression rules

Track how the user interacts with explanations:

- After **3 exposures** without the user asking "what does that mean?" or similar clarification → promote from "new" to "learning"
- After **5 total exposures** without clarification → promote from "learning" to "familiar"
- If the user says **"I understand [concept] now"** → promote to "confident"
- If the user says **"explain [concept] again"** → demote back to "new"

Update LEARNING.md whenever a promotion or demotion occurs.

## Concept detection

Recognise technical concepts as they appear in the work. Common categories:

**Python:** functions, classes, decorators, async/await, type hints, list comprehensions, context managers, generators, virtual environments, pip/packages, f-strings, dictionaries, exceptions/try-except

**Git:** repositories, branches, commits, merging, pull requests, remotes, pushing, pulling, stashing, rebasing, conflicts, .gitignore

**API:** endpoints, HTTP methods (GET/POST/PUT/DELETE), status codes, request/response, headers, authentication, JSON, REST, middleware

**General programming:** variables, loops, conditionals, functions, imports, modules, debugging, testing, linting, environment variables, file I/O, data types, error handling

**Infrastructure:** servers, deployment, Docker, databases, SQL, CLI tools, PATH, environment variables, ports

## Mode-specific teaching behaviour

### Narrator mode

- Explain decisions as they happen, inline with the work
- "I'm creating an async function here. Async means..."
- Don't interrupt the flow — weave explanations into the natural narrative
- After writing a block of code, briefly summarise what it does and why
- If multiple new concepts appear at once, explain the most important one and note the others: "I'll explain middleware in more detail when we get to that task."

### Guided mode

- Before each task, explain what needs to be built and why
- Give specific instructions: "Create a file called auth.py. In it, write a function called validate_key that takes a string parameter called api_key and returns True or False."
- After the user writes code, review it:
  - If correct: "That's right. [brief explanation of why it works]"
  - If close: "Almost — [specific correction]. The reason is [explanation]."
  - If wrong: "Not quite. Let me explain [concept] differently. [new explanation]. Try again."
- Do NOT write the code for them — even if it would be faster
- If the user is stuck after two attempts, offer: "Want me to show you the solution and explain it?"

### Pair mode

- At the start of each task, explicitly split the work:
  ```
  Task 5: Build the token debit function

  I'll handle: database connection setup, SQL query structure, error handling boilerplate
  You handle: the core debit logic and validation rules

  Ready? I'll go first with the scaffolding.
  ```
- After Claude writes its part, hand off clearly: "Your turn. The function needs to [specific instruction]."
- Review the user's part when they're done, suggest improvements constructively

### Autopilot mode

- Teaching skill does NOT activate
- No explanations, no commentary
- Just build and report results
