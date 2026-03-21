---
description: Save or load project templates for reuse
---
Manage reusable project templates.

Usage:
- /dev:template save [name] — save current project structure as a template
- /dev:template list — show available templates
- /dev:template use [name] — bootstrap a new project from a template

$ARGUMENTS

Read `$ARGUMENTS` to determine which subcommand was requested. If no subcommand is given, show the usage list above.

---

## Subcommand: save [name]

Save the current project's `.dev/` structure as a reusable template.

### Steps

1. **Check `.dev/` exists.** If not: "No project initialized. Nothing to save as a template." Stop.

2. **Validate name is provided.** If not: "Usage: /dev:template save [name]. Name should be lowercase with hyphens, e.g., 'python-api' or 'react-app'." Stop.

3. **Validate name format.** Must be lowercase, hyphens only, no spaces, max 30 characters. If invalid, show the format rules.

4. **Check for existing template.** If `~/.dev-templates/[name]/` already exists: "Template '[name]' already exists. Overwrite? (yes/no)". If no, stop.

5. **Create the template directory:** `~/.dev-templates/[name]/` (create `~/.dev-templates/` too if it doesn't exist).

6. **Copy and clean the `.dev/` structure:**

   **PROJECT.md** → keep the structure/headings, replace all content with placeholders:
   ```markdown
   # [Project Name]

   ## Description
   [To be filled during /dev:init]

   ## Target User
   [To be filled during /dev:init]

   ## Tech Stack
   [To be filled during /dev:init]

   ## Starting Point
   [To be filled during /dev:init]

   ## Additional Context
   [To be filled during /dev:init]

   ## Created
   [Auto-populated]
   ```

   **STATUS.md** → reset to the empty initial state (same as what /dev:init produces).

   **DECISIONS.md** → keep the format comment/template, remove all decision entries.

   **STANDARDS.md** → keep as-is (coding standards are reusable across similar projects).

   **LEARNING.md** → reset to empty table with headers only (including the Last Clarified column).

   **packages/** → ask the user: "Include the build packages as examples in the template? (yes/no)"
   - If yes: copy all package files but reset their Status sections to `not_started` (State: not_started, Progress: 0/N, Branch: —, Started: —, Completed: —)
   - If no: create an empty `packages/` directory

7. **Copy the root CLAUDE.md** to the template, replacing project-specific values (project name, stack details) with placeholders like `[Project Name]` and `[tech stack]`.

8. **Ask for a description:** "Give this template a one-line description:"

9. **Save template metadata** at `~/.dev-templates/[name]/template.json`:
   ```json
   {
     "name": "[name]",
     "description": "[from user]",
     "tech_stack": "[from original STANDARDS.md]",
     "created_from": "[original project name from PROJECT.md]",
     "created_at": "[today's date, YYYY-MM-DD]",
     "includes_packages": true/false
   }
   ```

10. **Confirm:** "Template '[name]' saved to ~/.dev-templates/[name]/. Use /dev:template use [name] to bootstrap a new project from it."

---

## Subcommand: list

Show all available templates.

### Steps

1. **Check `~/.dev-templates/` exists.** If not: "No templates saved yet. Use /dev:template save [name] in a project to create one." Stop.

2. **Read all subdirectories** in `~/.dev-templates/`.

3. **For each subdirectory**, read `template.json` and extract metadata.

4. **Display:**

```
📁 Available Templates:

| Name | Description | Stack | Packages | Created |
|------|-------------|-------|----------|---------|
| [name] | [description] | [tech_stack] | [count] packages | [created_at] |
```

If `includes_packages` is false, show "0 packages" for that template.

If no template directories found: "No templates saved yet."

---

## Subcommand: use [name]

Bootstrap a new project from a saved template.

### Steps

1. **Validate name is provided.** If not: "Usage: /dev:template use [name]. Run /dev:template list to see available templates." Stop.

2. **Check template exists** at `~/.dev-templates/[name]/`. If not: "Template '[name]' not found. Run /dev:template list to see available templates." Stop.

3. **Check for existing `.dev/`** in the current directory. If it exists: "This directory already has a .dev/ project. Running template use will overwrite it. Continue? (yes/no)". If no, stop.

4. **Copy the template's `.dev/` structure** to the current directory's `.dev/`.

5. **Copy the template's CLAUDE.md** to the current directory. If a CLAUDE.md already exists, ask: "A CLAUDE.md already exists. Replace it with the template version, or append the template content? (replace/append)".

6. **Run a shortened init interview** to fill in project-specific details (one question at a time):
   - "What are we building?" → fills PROJECT.md name and description
   - "Who is it for?" → fills target user
   - "Same tech stack as the template ([stack from template.json])?" → confirm or change
   - "Anything else?" → additional context

7. **Update files with interview answers:**
   - PROJECT.md: fill in name, description, target user, stack, additional context, today's date
   - CLAUDE.md: replace `[Project Name]` and `[tech stack]` placeholders with actual values
   - STANDARDS.md: if the user changed the tech stack, regenerate with appropriate defaults for the new stack

8. **Handle template packages.** If the template includes packages (`includes_packages` is true):
   - Read `template.json` to get the count
   - Ask: "This template includes [N] build packages. Keep them? (yes/no/let me review)"
     - **yes:** keep all package files as-is
     - **no:** delete all files in `.dev/packages/`
     - **let me review:** list each package (number, name, goal) and let the user say which to keep or delete

9. **Initialize git** if the current directory is not already a git repo. Run `git init`.

10. **Commit:** `[init] Project initialized from template: [name]`

11. **Confirm:** "Project initialized from template '[name]'. Run /dev:package list to see packages, or /dev:package new to create new ones."
