# Skills Repo Guide

This repository is a GitHub-distributed skills repo.

## Read Order

1. `README.md`
2. `ARCHITECTURE.md`
3. the target skill under `skills/<skill-name>/SKILL.md`

## Layout Rules

- installable skills live under `skills/`
- each skill directory must contain `SKILL.md`
- optional resources stay inside the same skill directory
- keep published skill paths stable unless the user explicitly approves a change

## Verification

- `npx skills add . --list`
- if touching a specific skill, verify that skill's files still resolve from its own folder
