# Skills Repo Documentation Map

This directory is the documentation entry point for the repository.

## Language Entry

- 中文主页: [`../README.md`](../README.md)
- English homepage: [`../README.en.md`](../README.en.md)

## Read By Task

### Understand the repository quickly

1. `../AGENTS.md`
2. `../ARCHITECTURE.md`
3. `../README.md` or `../README.en.md`

### Work on a specific skill

1. `../skills/<skill-name>/SKILL.md`
2. any supporting files inside that same skill directory such as `references/`, `templates/`, `scripts/`, or `metadata.json`

## Source Of Truth

- repo-wide navigation and operating rules live in the root entry files and this `docs/` directory
- installable skill behavior lives inside `skills/<skill-name>/`
- packaged references stay with the skill that uses them instead of being centralized at the repo root

## Directory Map

- root docs
  - repository entry points and durable navigation
- `../skills/`
  - publishable skills and their packaged supporting files

## Where New Docs Should Go

- add root-level architecture or process guidance under `docs/` when it applies to the whole repository
- add skill-specific requirements, references, templates, or scripts inside the target `skills/<skill-name>/` directory
- avoid creating new top-level markdown files when a `docs/` index or an existing skill folder is the better fit

## Compatibility Rules

- existing published skill paths stay unchanged
- existing skill-local references remain valid because they are not being moved into `docs/`
- `README.md`, `AGENTS.md`, and `ARCHITECTURE.md` remain valid entry points
