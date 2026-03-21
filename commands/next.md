---
description: Show the next task in the current build package
---
Show the next incomplete task in the active build package.

## Steps

1. **Check for active package.** Read `.dev/STATUS.md` and check the Active Package section. If Package is "None" or no active package is set: "No active package. Run /dev:package start BP-XX to begin." Stop.

2. **Read the package spec.** Find the active package file in `.dev/packages/` and read it.

3. **Find the next incomplete task.** Scan the Tasks section for the first task that is NOT marked as done (not struck through with ~~strikethrough~~ ✅).

4. **Identify related deliverables.** Look at the Deliverables section and find any deliverables that relate to this task.

5. **Display:**

```
Next task for BP-XX [package name]:

Task [N]: [task description]

Deliverables involved:
- path/to/file — description

Mode: [involvement mode from package spec]
```

6. **If all tasks are done:** "All tasks in BP-XX are complete. Run /dev:package done to finish."
