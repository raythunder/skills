---
name: git-rollback
description: Roll a Git branch back to an older point with a preview-first flow, explicit target selection, and safe choice between reset and revert. Use when the user asks to 回滚分支, 回到某个提交, 撤销一段提交历史, reset branch, or revert safely.
---

# Git Rollback

Use this skill when a branch must move back in history and the tradeoff between rewriting history and preserving history matters.

## Core Workflow

1. Read `references/workflow.md`.
2. Refresh remote state and inspect the current branch state.
3. Confirm the target branch and rollback target explicitly.
4. Choose between `reset` and `revert` based on collaboration risk.
5. Default to previewing the exact command before execution.
6. Report the post-rollback state and any push implications.

## Operating Rules

- Do not assume the target branch or target revision when they are unclear.
- Prefer `revert` for shared branches unless the user explicitly wants history rewriting.
- Treat protected branches with extra caution.
- Never force-push on the user's behalf unless explicitly requested.
- If rollback risks local uncommitted work, stop and surface the conflict first.

## What Good Output Looks Like

- The branch and target revision that were selected
- A plain explanation of why `reset` or `revert` was chosen
- The exact rollback command previewed or executed
- A note about whether a follow-up push is needed and what kind
