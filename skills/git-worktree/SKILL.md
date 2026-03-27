---
name: git-worktree
description: Manage Git worktrees for parallel work using a structured sibling directory layout, safe add/list/remove flows, and optional migration of uncommitted changes. Use when the user asks to 创建 worktree, 管理 worktree, 并行开分支开发, move changes into another worktree, or use git worktree cleanly.
---

# Git Worktree

Use this skill when the user wants parallel branches without duplicating the whole repository.

## Core Workflow

1. Read `references/workflow.md`.
2. Detect the main repository root correctly, even when running inside an existing worktree.
3. Use absolute paths for all new worktrees.
4. Keep new worktrees under the structured sibling directory layout.
5. Handle content migration only after checking both source and target states.
6. Report the created, listed, removed, or migrated worktree plainly.

## Operating Rules

- Default new worktrees to `../.worktrees/<project>/<name>`.
- Prefer creating a dedicated branch for each worktree.
- Never create nested `.worktrees` paths from a relative path mistake.
- Do not remove a worktree that still has uncommitted changes without explicit confirmation.
- Treat environment file copying as opt-in logic driven by repo conventions, not a blind copy of secrets.

## What Good Output Looks Like

- The resolved main repository path
- The exact worktree path involved
- The branch attached to that worktree
- Whether any uncommitted content or env files were migrated
- The final worktree list or operation result
