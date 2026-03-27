# Skills Repository Architecture Map

This file is the short architecture entry point for the repository.

## Current System Shape

- the active implementation path is `skills/`
- each skill directory is a self-contained publishable package
- root files explain how to use and maintain the repository
- `docs/` now acts as the documentation entry layer for repo-wide guidance

## Source Of Truth

- packaged skill content lives under `skills/<skill-name>/`
- repo-wide navigation lives in `AGENTS.md`, `ARCHITECTURE.md`, `README.md`, and `docs/README.md`
- installability is validated with `npx skills add . --list`

## Repository Layout

```text
.
├── README.md
├── AGENTS.md
├── ARCHITECTURE.md
├── docs/
│   └── README.md
└── skills/
    ├── git-clean-branches/
    ├── git-commit/
    ├── git-rollback/
    ├── git-worktree/
    └── init-docs/
```

## Skill Package Model

- `SKILL.md` defines how the skill should be applied
- `metadata.json` provides packaged metadata when present
- `references/`, `templates/`, and `scripts/` stay with the skill that needs them
- skill folders are intended to remain stable once published

## Read By Need

- use `README.md` for public install and usage instructions
- use `docs/README.md` for repository documentation routing
- use `skills/<skill-name>/SKILL.md` for task-specific execution details

## Published Remote

- SSH: `git@github.com:raythunder/skills.git`
- Web: `https://github.com/raythunder/skills`
