# Workflow

Use this sequence unless the user explicitly asks for a narrower scope.

## 1. Understand the current state

Inspect:

- `AGENTS.md`
- `README.md`
- root `PLANS.md` if present
- `docs/`
- any existing architecture, contribution, or runbook files

Answer these first:

- What is the active implementation path?
- Where is the real source of truth today?
- Which docs are durable references?
- Which docs are change-specific?
- Which files are historical but still linked from somewhere?
- Does this repo need only doc navigation, or also an execution-plan convention?

## 2. Define completion before editing

A documentation architecture task is complete only when:

- entry points are clear
- categories are clear
- old paths are still usable unless the user approved migration
- the user can tell where to put the next requirement, plan, or product note
- the user can tell whether complex work should use root `PLANS.md`
- the work has been self-checked

## 3. Build the minimum useful structure

Start with:

- short `AGENTS.md`
- repo-level `ARCHITECTURE.md`
- `docs/README.md`

Then add only the folders and files that solve a clear navigation problem.

If the repo needs execution plans, add them in this order:

- root `PLANS.md` as the execution-plan rulebook
- `docs/PLANS.md` as the repo-specific plan navigation page
- `docs/exec-plans/active/`
- `docs/exec-plans/completed/`

## 4. Separate by intent

Use this split:

- durable repo and operating knowledge
- product-area summaries
- change requirements
- execution-plan rules
- execution-plan instances
- raw references or generated artifacts

Do not mix all of these into one directory without indexes.

## 5. Preserve compatibility

If a repo already has `docs/plans/` or `docs/requirements/`, prefer:

- keeping them in place
- adding new indexes
- marking new structure as the preferred path

Only move files when the user explicitly asks for migration or when the cost is clearly low and references are under control.
Do not create churn just to make naming look cleaner.

## 6. Verify

Minimum checks:

- `git diff --check`
- file inventory check
- index coverage check
- lightweight internal reference check when practical
- make sure root `PLANS.md` and `docs/PLANS.md` are not describing the same job
