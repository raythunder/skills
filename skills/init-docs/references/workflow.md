# Workflow

Use this sequence unless the user explicitly asks for a narrower scope.

## 1. Understand the current state

Inspect:

- `AGENTS.md`
- `README.md`
- `docs/`
- any existing architecture, contribution, or runbook files

Answer these first:

- What is the active implementation path?
- Where is the real source of truth today?
- Which docs are durable references?
- Which docs are change-specific?
- Which files are historical but still linked from somewhere?

## 2. Define completion before editing

A documentation architecture task is complete only when:

- entry points are clear
- categories are clear
- old paths are still usable unless the user approved migration
- the user can tell where to put the next requirement, plan, or product note
- the work has been self-checked

## 3. Build the minimum useful structure

Start with:

- short `AGENTS.md`
- repo-level `ARCHITECTURE.md`
- `docs/README.md`

Then add only the folders and files that solve a clear navigation problem.

## 4. Separate by intent

Use this split:

- durable repo and operating knowledge
- product-area summaries
- change requirements
- execution plans
- raw references or generated artifacts

Do not mix all of these into one directory without indexes.

## 5. Preserve compatibility

If a repo already has `docs/plans/` or `docs/requirements/`, prefer:

- keeping them in place
- adding new indexes
- marking new structure as the preferred path

Only move files when the user explicitly asks for migration or when the cost is clearly low and references are under control.

## 6. Verify

Minimum checks:

- `git diff --check`
- file inventory check
- index coverage check
- lightweight internal reference check when practical
