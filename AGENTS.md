# Skills Repo Guide

Use this file as a short map. The detailed documentation entry point lives in `docs/README.md`.

## Start Here

Read in this order:

1. `docs/README.md`
2. `ARCHITECTURE.md`
3. `README.md`
4. the target skill under `skills/<skill-name>/SKILL.md`

If repo docs and packaged skill content disagree, trust the packaged skill files under `skills/` and then update the docs.

## Active Implementation Path

- installable skills live under `skills/`
- each skill directory is the publishable unit
- each skill must contain `SKILL.md`
- packaged references, templates, scripts, and metadata stay inside that same skill directory

## Repo Map

```text
.
├── README.md          # public overview and install instructions
├── AGENTS.md          # short agent-facing map
├── ARCHITECTURE.md    # repo-level structure guide
├── docs/              # documentation entry and durable repo guidance
└── skills/            # publishable installable skills
```

## Change Rules

- keep published skill paths stable unless the user explicitly approves a change
- prefer adding docs indexes before introducing new top-level markdown files
- when a skill changes, update both the skill files and any root-level docs that describe repo structure or usage
- keep repo-level docs focused on navigation; keep skill-specific truth inside the target skill folder

## Verification

- `npx skills add . --list`
- if touching a specific skill, verify that its local references still resolve from that skill directory
- `git diff --check`
