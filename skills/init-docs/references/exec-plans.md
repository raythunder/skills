# Exec Plans

Use this reference only when the repo needs a real execution-plan convention for complex work.

This file adapts the OpenAI Cookbook article "Using PLANS.md for multi-hour problem solving" into repo-friendly rules for `init-docs`.

## When to add root `PLANS.md`

Recommend a repo-root `PLANS.md` when:

- complex features or large refactors happen often
- work is handed between agents or between sessions
- the team wants a written plan that survives loss of chat context

Do not add it when the user only wants cleaner doc entry points.

## What root `PLANS.md` is for

Root `PLANS.md` is a rulebook for writing execution plans.

It should explain that a good plan:

- is self-contained and understandable without prior chat history
- is a living document that gets updated during implementation
- explains the user-visible goal before listing edits
- uses observable outcomes for acceptance, not only file changes
- gives enough context for a newcomer to execute it safely

## Required living sections

If you add an execution-plan format, require these sections in each plan:

- `Progress`
- `Surprises & Discoveries`
- `Decision Log`
- `Outcomes & Retrospective`

These sections are the minimum needed to make a plan restartable after interruption.

## Required distinction

Keep these roles separate:

- root `PLANS.md`: the rulebook
- `docs/PLANS.md`: where plan files live in this repo
- `docs/exec-plans/active/`: current plan instances
- `docs/exec-plans/completed/`: archived or completed plan instances

Do not collapse them into one file.

## Plan quality bar

An execution plan should make it obvious:

- why the work matters
- which files or areas are involved
- what to run
- what success looks like
- how to retry or recover

Avoid plans that only describe code edits. The plan should let a newcomer prove the change works.
