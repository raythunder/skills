# Repository Layout

This repo is organized as a standard installable GitHub skills repository.

## Source of Truth

- `skills/` contains the publishable skills
- each skill folder is self-contained and can include optional packaged metadata such as `metadata.json`
- installability is validated with `npx skills add . --list`

## Structure

- `README.md`
  - public repo entry and install instructions
- `skills/`
  - installable skills only
- non-skill root files
  - optional repo metadata or local helper files that do not affect installation

## Current Skill Path

- `skills/git-clean-branches/`
- `skills/git-commit/`
- `skills/git-rollback/`
- `skills/git-worktree/`
- `skills/init-docs/`

That path is the published path that should stay stable once the repo is on GitHub.

## Published Remote

- SSH: `git@github.com:raythunder/skills.git`
- Web: `https://github.com/raythunder/skills`
