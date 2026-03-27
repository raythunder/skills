# My Custom Skills Collection

[![Language: English](https://img.shields.io/badge/Language-English-111827)](./README.en.md)
[![Language: 中文](https://img.shields.io/badge/Language-%E4%B8%AD%E6%96%87-1677ff)](./README.md)
[![Skills](https://img.shields.io/badge/Skills-5-2f855a)](./skills)
[![Docs](https://img.shields.io/badge/Docs-Entry-8b5cf6)](./docs/README.md)

This repository contains a set of installable custom skills. The layout follows a stable GitHub-friendly skill directory structure so the repo stays easy to maintain, publish, and reuse.

## Quick Links

- English: [`README.en.md`](./README.en.md)
- 中文说明: [`README.md`](./README.md)
- Documentation entry: [`docs/README.md`](./docs/README.md)
- Architecture overview: [`ARCHITECTURE.md`](./ARCHITECTURE.md)
- Agent guide: [`AGENTS.md`](./AGENTS.md)

If you want to understand the repository itself instead of a single skill, read these files in order:

1. `docs/README.md`
2. `ARCHITECTURE.md`
3. `AGENTS.md`

If you are working on a specific skill, jump into `skills/<skill-name>/SKILL.md` and the supporting files inside that same directory.

## Repository Conventions

| Item | Description |
| --- | --- |
| Skill location | `skills/<skill-name>/` |
| Required file | Every skill must include `SKILL.md` |
| Optional metadata | A skill may include `metadata.json` |
| Supporting assets | Keep references, templates, and scripts inside the skill's own directory |

## Skills

| Skill | Description |
| --- | --- |
| `git-clean-branches` | Safely preview and clean merged or stale Git branches, including protected branch handling and optional remote cleanup. |
| `git-commit` | Generate clear commit messages from real Git changes and suggest split commits when the diff mixes concerns. |
| `git-rollback` | Roll a branch back safely and help choose between `reset` and `revert`. |
| `git-worktree` | Manage Git worktrees with a structured layout, including creation, cleanup, and migration of uncommitted changes. |
| `init-docs` | Initialize or refine repository documentation around a short `AGENTS.md`, a top-level `ARCHITECTURE.md`, layered `docs/` entry files, and optional root `PLANS.md` execution-plan support when the repo needs it. |

## Installation

Install every skill in this repository:

```bash
npx skills add raythunder/skills
```

List the installable skills first:

```bash
npx skills add raythunder/skills --list
```

Install only one skill:

```bash
npx skills add raythunder/skills --skill init-docs
```

If you maintain this repository, you can clone it locally:

```bash
git clone git@github.com:raythunder/skills.git
```

### Install Into The Global Skills Directory

If you are already in this repository directory:

```bash
npx skills add . --global
```

If you want to install directly from GitHub:

```bash
npx skills add raythunder/skills --global
```

If you accept the default destination, add `--yes` to skip the prompt:

```bash
npx skills add . --global --yes
```

After installation, restart your terminal or app so the new skills are reloaded.

## `init-docs` Usage Examples

Add this prompt to your global `AGENTS.md`:

```text
When the task is about documentation structure, or before a large feature or refactor to decide whether the repo needs PLANS.md and docs/exec-plans, always use the init-docs skill.
```

## Repository Layout

```text
.
├── AGENTS.md
├── ARCHITECTURE.md
├── README.en.md
├── README.md
├── docs/
│   └── README.md
└── skills/
    ├── git-clean-branches/
    │   ├── SKILL.md
    │   ├── metadata.json
    │   └── references/
    ├── git-commit/
    ├── git-rollback/
    ├── git-worktree/
    └── init-docs/
```

## Maintenance And Verification

Run this before publishing:

```bash
npx skills add . --list
```

If you changed a specific skill, also confirm that every referenced local file still resolves from that skill directory.

Then run a lightweight diff check:

```bash
git diff --check
```
