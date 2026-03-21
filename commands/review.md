---
description: Run quality gates on the current build package
---
Run the full quality gate sequence against the active build package.

## Steps

### Prerequisites

1. Check `.dev/` exists. If not: "No project initialized. Run /dev:init first." Stop.
2. Check an active package exists (read STATUS.md). If not: "No active package. Nothing to review." Stop.
3. Read the active package spec from `.dev/packages/`

### Run quality gates in order

Execute all five gates sequentially. Collect results for the summary.

---

**Gate 1: Deliverables Check**

Read the Deliverables list from the package spec. Check the filesystem for each file listed.

Report:
```
Deliverables: [X/Y] files exist
✅ path/to/file.py
✅ path/to/other.py
❌ path/to/missing.py — NOT FOUND
```

---

**Gate 2: Lint Check**

Read `.dev/STANDARDS.md` for the configured linter and lint command.

- If a linter is configured, run it against the deliverable files
- If no linter is configured, skip: "No linter configured in STANDARDS.md — skipping"

Report:
```
Lint: [pass/fail/skipped]
```

If failed, show the lint errors (first 20 lines max, then "and X more...").

---

**Gate 3: Test Check**

Read `.dev/STANDARDS.md` for the configured test command.

- If tests are configured, run the test command (use the tester subagent)
- If no tests configured, skip: "No test command configured in STANDARDS.md — skipping"

Report:
```
Tests: [X passed, Y failed / skipped]
```

If failed, show failing test names and brief error messages.

---

**Gate 4: TODO Check**

Scan all files listed in the deliverables for the strings: `TODO`, `FIXME`, `HACK`, `XXX`.

Report:
```
TODOs: [N] found
⚠️ path/to/file.py:45 — TODO: handle edge case
⚠️ path/to/other.py:12 — FIXME: this is fragile
```

If none found: "TODOs: clean ✅"

---

**Gate 5: Acceptance Criteria Review**

Read the Acceptance Criteria from the package spec. For each criterion, use the reviewer subagent to evaluate whether the criterion is met. The reviewer reads the criterion text and the relevant deliverable files.

Report per criterion:
```
Acceptance Criteria:
✅ Can create account with API key — verified in auth.py line 23
✅ MCP tools reject invalid keys — verified in middleware.py line 45
❌ Token debit is atomic — no transaction locking found in tokens.py
⚠️ All tests pass — cannot verify, tests not configured
```

---

### Summary report

After all gates have run, present the summary:

**If any gates failed:**
```
📋 Quality Gate Results for BP-XX: [name]

Deliverables:    ✅ 7/7 files exist
Lint:            ✅ clean
Tests:           ⚠️ skipped (no test command configured)
TODOs:           ⚠️ 1 found
Acceptance:      ✅ 5/6 criteria met, 1 failed

Result: [N] failure(s), [N] warning(s)

Fix the failures before marking this package done.
Or run /dev:package done --force to override (will be logged).
```

**If all gates passed:**
```
📋 Quality Gate Results for BP-XX: [name]

Deliverables:    ✅ 7/7 files exist
Lint:            ✅ clean
Tests:           ✅ 12/12 passing
TODOs:           ✅ clean
Acceptance:      ✅ 6/6 criteria met

Result: ALL GATES PASSED ✅

Ready to complete. Run /dev:package done to finish.
```
