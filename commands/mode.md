---
description: Set involvement mode — autopilot, narrator, guided, or pair
---
Set how you and Claude collaborate on the current build package.

$ARGUMENTS

## Steps

### 1. Check prerequisites

- If `.dev/` does not exist: "No project initialized. Run /dev:init first." Stop.
- If no package is active (check STATUS.md): "No active package. Modes apply to the active package. Run /dev:package start BP-XX first." Stop.

### 2. Validate the mode argument

Read `$ARGUMENTS` for the requested mode.

If the argument is missing or not one of `autopilot`, `narrator`, `guided`, `pair`, show the options:

```
Set your involvement mode:

• autopilot — I build, you review the output
• narrator  — I build and explain every decision as I go
• guided    — I tell you what to build, you write the code
• pair      — We split the work between us

Usage: /dev:mode [autopilot|narrator|guided|pair]

Current mode: [current mode from STATUS.md]
```

Stop and wait for the user to pick one.

### 3. Update the mode

1. Read the active package spec from `.dev/packages/`
2. Update the "Involvement Mode" field in the package spec to the new mode
3. Update `.dev/STATUS.md` — set the Mode field in the Active Package section to the new mode

### 4. Confirm with a mode-appropriate message

- **autopilot:** "Mode set to autopilot. I'll work independently and report results."
- **narrator:** "Mode set to narrator. I'll explain my thinking as I build."
- **guided:** "Mode set to guided. I'll walk you through each step — you write the code."
- **pair:** "Mode set to pair. We'll split the work. I'll handle boilerplate, you handle the core logic."
