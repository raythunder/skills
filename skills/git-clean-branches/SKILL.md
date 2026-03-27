---
name: git-clean-branches
description: Safely inspect and clean merged or stale Git branches with dry-run-first behavior, protected branch rules, and optional remote cleanup. Use when the user asks to 清理分支, 删除已合并分支, 清理过期分支, prune branches, or manage branch cleanup safely.
---

# Git Clean Branches

Use this skill when branch cleanup needs to be safe, reviewable, and reversible in process.

## Core Workflow

1. Read `references/workflow.md`.
2. Refresh branch state before making decisions.
3. Determine the base branch explicitly or infer `main`/`master`.
4. Separate merged branches from stale branches.
5. Exclude protected branches before proposing deletion.
6. Default to previewing the cleanup plan before deletion.

## Operating Rules

- Prefer dry-run output first unless the user explicitly asks to delete now.
- Never delete the current branch.
- Never delete protected branches or wildcard-protected families such as `release/*`.
- Treat remote deletion as a second step, not an automatic side effect.
- Use force deletion only when the user explicitly asks for it and understands the risk.

## What Good Output Looks Like

- A clear list of local branches that are safe to remove
- A separate list of stale branches that need human judgment
- The base branch and protection rules used for the decision
- The exact Git commands executed, or the previewed commands when staying in dry-run
