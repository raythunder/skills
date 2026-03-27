# Execution Plans

Use this file as the rulebook for execution plans in this repository.

An execution plan should be used for complex features, significant refactors, or any work that may span multiple sessions or contributors.

## Required Standard

Every execution plan must:

- be self-contained and understandable without chat history
- explain the user-visible goal before describing edits
- define how to validate the result with observable behavior
- stay up to date as implementation proceeds

## Required Sections

Every execution plan must include these sections:

- `Purpose / Big Picture`
- `Progress`
- `Surprises & Discoveries`
- `Decision Log`
- `Outcomes & Retrospective`
- `Context and Orientation`
- `Plan of Work`
- `Concrete Steps`
- `Validation and Acceptance`
- `Idempotence and Recovery`

## Writing Rules

- define unfamiliar terms in plain language
- name the exact files or directories involved
- make acceptance about behavior, not just code edits
- include the commands to run and what success should look like
- update the plan when scope changes or discoveries matter

## Repo Navigation

- use `docs/PLANS.md` to explain where plan files live in this repository
- store active plan files under `docs/exec-plans/active/`
- store completed plan files under `docs/exec-plans/completed/`
