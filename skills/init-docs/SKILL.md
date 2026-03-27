---
name: init-docs
description: Initialize or refine a reusable repository documentation architecture around a short AGENTS.md, a top-level ARCHITECTURE.md, and layered docs/ indexes. Use when the user asks to整理 AGENTS.md, 初始化项目文档骨架, 重构文档目录, build a doc system, or make project docs reusable across repos.
---

# Init Docs

Use this skill when a project needs a maintainable documentation system instead of ad hoc markdown files.

## Goal

Turn repository docs into a layered system that is easy for both humans and agents to navigate:

- `AGENTS.md` stays short and acts as a map
- `ARCHITECTURE.md` becomes the repo-level architecture entry
- `docs/` becomes the system of record
- requirements, plans, product summaries, and operating references are separated

## Core Workflow

1. Read `references/workflow.md`.
2. Read `references/naming-and-scope.md`.
3. Inspect the current repo's existing `AGENTS.md`, `README.md`, and `docs/` tree before proposing changes.
4. Create or refine the layered doc structure using the templates in `templates/` only as starters.
5. Keep old doc paths stable unless the user explicitly asks for migration or deletion.
6. Verify the new structure, file inventory, and internal references before reporting success.

## Required Output Shape

When applying this skill to a repo, aim for these anchor files:

- `AGENTS.md`
- `ARCHITECTURE.md`
- `docs/README.md`

Add these when they fit the repo:

- `docs/DESIGN.md`
- `docs/FRONTEND.md`
- `docs/PLANS.md`
- `docs/PRODUCT_SENSE.md`
- `docs/QUALITY_SCORE.md`
- `docs/RELIABILITY.md`
- `docs/SECURITY.md`
- `docs/design-docs/index.md`
- `docs/exec-plans/active/README.md`
- `docs/exec-plans/completed/README.md`
- `docs/generated/*`
- `docs/product-specs/index.md`
- `docs/references/README.md`

## Operating Rules

- Keep `AGENTS.md` under roughly 100 to 150 lines whenever possible.
- Prefer progressive disclosure: map first, detail second.
- Separate durable area docs from change-specific docs.
- Do not delete or rename existing docs without explicit user approval.
- Do not invent libraries, tools, or product behavior not already present in the repo.
- If docs and code disagree, trust the code, then update the docs.

## Verification Checklist

- Confirm all new entry files exist.
- Confirm indexes mention the current files they are supposed to route to.
- Run `git diff --check`.
- Run a lightweight reference check when the repo is large enough that broken doc links are likely.
- Report exactly what was verified.

## Handoff Checklist

- Summarize the new doc architecture in plain language.
- Explain what stayed compatible with the old structure.
- Call out any folders that are scaffolding now but still need future content migration.
