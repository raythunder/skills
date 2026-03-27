---
name: git-commit
description: Create clear Git commits from real staged or unstaged changes, with split-commit suggestions, conventional commit messages, repository-aware language inference, optional emoji, and safe handling of amend or hook skipping. Use when the user asks to 提交代码, 写提交信息, conventional commit, 拆分提交, amend 提交, or run git commit well.
---

# Git Commit

Use this skill when a commit needs to be accurate, atomic, and based on Git evidence instead of guesswork.

## Core Workflow

1. Read `references/workflow.md`.
2. Inspect repository state before touching the index or commit message.
3. Compare staged and unstaged changes separately.
4. Suggest split commits when the diff mixes unrelated concerns.
5. Infer the user's usual commit language from repo evidence such as `README.md` and commit history, then generate the message in that language.
6. Respect local hooks by default and verify the result after committing.

## Operating Rules

- Default to atomic commits.
- Prefer keeping unrelated changes out of the same commit.
- Infer commit language from repository evidence instead of defaulting to English or matching the current chat language.
- Do not use `--no-verify`, `--amend`, `--signoff`, or bulk staging unless the user explicitly asked.
- Do not edit working tree files just to make the commit cleaner.
- If the repo is in merge, rebase, or conflict state, stop and explain the blocker first.
- After a successful commit, reply with only the commit message list created in this run. Keep it brief and do not add extra explanation unless the user asked for more detail.

## What Good Output Looks Like

- Before committing, explain only what is needed to confirm split strategy or resolve blockers.
- After a successful commit, list the commit message headline for each commit created in this run.
- If no commit was created, explain the blocker or missing information directly.
