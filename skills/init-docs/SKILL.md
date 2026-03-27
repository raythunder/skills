---
name: init-docs
description: Initialize or refine a reusable repository documentation architecture around a short AGENTS.md, a top-level ARCHITECTURE.md, layered docs/ indexes, and optional PLANS.md execution-plan support for complex work. Use when the user asks to整理 AGENTS.md, 初始化项目文档骨架, 重构文档目录, build a doc system, add ExecPlan/PLANS conventions, make project docs reusable across repos, or asks to set up doc or planning structure before a long-running feature or refactor.
---

# Init Docs

Use this skill when a project needs a maintainable documentation system instead of ad hoc markdown files.

## Goal

Turn repository docs into a layered system that is easy for both humans and agents to navigate:

- `AGENTS.md` stays short and acts as a map
- `ARCHITECTURE.md` becomes the repo-level architecture entry
- `docs/` becomes the system of record
- requirements, plans, product summaries, and operating references are separated
- `PLANS.md` at the repo root becomes the execution-plan rulebook only when the repo needs long-running or multi-stage implementation work

## Output Tiers

Apply the minimum tier that solves the user's actual problem.

### 1. Base Layer

Use this for most repos:

- `AGENTS.md`
- `ARCHITECTURE.md`
- `docs/README.md`

### 2. Planning Layer

Add this when the repo needs a clear place for change-specific requirements and implementation plans:

- `docs/PLANS.md`
- `docs/exec-plans/active/README.md`
- `docs/exec-plans/completed/README.md`

### 3. Plan Rulebook Layer

Add the repo-root `PLANS.md` only when at least one of these is true:

- the repo regularly ships complex features or large refactors
- the user wants Codex or another agent to execute multi-stage work from a written plan
- the repo needs a self-contained execution-plan format that can survive handoff or restart

If the user only wants cleaner doc navigation, do not force `PLANS.md`.

## Core Workflow

1. Read `references/workflow.md`.
2. Read `references/naming-and-scope.md`.
3. If the repo may need execution plans, also read `references/exec-plans.md`.
4. Inspect the current repo's existing `AGENTS.md`, `README.md`, root `PLANS.md` if present, and `docs/` tree before proposing changes.
5. Decide which output tier is actually needed before editing anything.
6. Create or refine the layered doc structure using the templates in `templates/` only as starters.
7. Keep old doc paths stable unless the user explicitly asks for migration or deletion.
8. Verify the new structure, file inventory, and internal references before reporting success.

## Planning Rules

- `AGENTS.md` should mention execution plans only when the repo actually uses them.
- Root `PLANS.md` defines how to write and maintain execution plans. It is a rulebook, not a backlog.
- `docs/PLANS.md` explains where planning artifacts live in this repo. It is a navigation file, not the rulebook.
- `docs/exec-plans/active/` stores in-progress plan documents.
- `docs/exec-plans/completed/` stores completed plan documents or archives.
- If the repo already uses `docs/plans/` or another plan location, prefer keeping it and adding indexes rather than moving files for aesthetics.
- Never mix execution-plan rules, plan instances, and product requirements into one undifferentiated folder.

## Recommended Output Shape

When applying this skill to a repo, aim for these anchor files first:

- `AGENTS.md`
- `ARCHITECTURE.md`
- `docs/README.md`

Add these when the repo has active planning needs:

- `docs/PLANS.md`
- `docs/exec-plans/active/README.md`
- `docs/exec-plans/completed/README.md`

Add root `PLANS.md` only when the repo needs execution-plan conventions for complex work.

Add these when they fit the repo:

- `docs/DESIGN.md`
- `docs/FRONTEND.md`
- `docs/PRODUCT_SENSE.md`
- `docs/QUALITY_SCORE.md`
- `docs/RELIABILITY.md`
- `docs/SECURITY.md`
- `docs/design-docs/index.md`
- `docs/generated/*`
- `docs/product-specs/index.md`
- `docs/references/README.md`

## Operating Rules

- Keep `AGENTS.md` under roughly 100 to 150 lines whenever possible.
- Prefer progressive disclosure: map first, detail second.
- Separate durable area docs from change-specific docs.
- Define execution plans in plain language and make them self-contained when you add `PLANS.md`.
- Do not delete or rename existing docs without explicit user approval.
- Do not invent libraries, tools, or product behavior not already present in the repo.
- If docs and code disagree, trust the code, then update the docs.

## Verification Checklist

- Confirm all new entry files exist.
- Confirm any newly referenced `PLANS.md` or `docs/exec-plans/` paths are described consistently.
- Confirm indexes mention the current files they are supposed to route to.
- Run `git diff --check`.
- Run a lightweight reference check when the repo is large enough that broken doc links are likely.
- Report exactly what was verified.

## Handoff Checklist

- Summarize the new doc architecture in plain language.
- Explain whether the repo now has only doc navigation, or doc navigation plus execution-plan support.
- Explain what stayed compatible with the old structure.
- Call out any folders that are scaffolding now but still need future content migration.
