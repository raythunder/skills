# Git Worktree Workflow

## Use This Skill For

- 创建新的 worktree 分支工作区
- 查看当前 worktree 列表
- 删除不再需要的 worktree
- 清理无效 worktree 记录
- 把未提交改动迁移到另一个 worktree

## Default Layout

默认把新 worktree 放到：

```text
../.worktrees/<project>/<name>
```

这里的 `<project>` 必须来自主仓库目录名，而不是当前 worktree 目录名。

## Path Handling Rule

无论当前是在主仓库还是已有 worktree 里执行，都先解析主仓库根目录，再拼出绝对路径。不要直接拿相对路径做 `git worktree add`，否则很容易生成嵌套的 `.worktrees` 目录。

## Decision Order

1. **确认主仓库路径**
   - 用 `git rev-parse --show-toplevel`
   - 再结合 `git rev-parse --git-common-dir` 判断当前是不是在 worktree 中

2. **确认目标路径和分支**
   - 没指定分支时，可以默认用路径名当分支名
   - 没指定路径时，不要猜，要求用户给出清楚名字

3. **执行操作**
   - `add`: 创建 worktree 和分支
   - `list`: 列出现有 worktree 状态
   - `remove`: 删除 worktree
   - `prune`: 清理失效记录
   - `migrate`: 迁移未提交内容或 stash

4. **做迁移前检查**
   - 源 worktree 必须真的有内容可迁
   - 目标 worktree 应该保持干净
   - 如果会覆盖或冲突，先停下来

## Recommended Command Set

```bash
git rev-parse --show-toplevel
git rev-parse --git-common-dir
git worktree list
git worktree add <absolute-path> -b <branch> <base>
git worktree remove <path>
git worktree prune
git stash list
```

## Env File Guidance

如果仓库约定把 `.env`、`.env.local` 之类文件加入 `.gitignore`，可以在创建新 worktree 后按需复制，但要遵守这些规则：

- 只复制真实使用的环境文件
- 不复制模板文件，比如 `.env.example`
- 不要在不知情的情况下扩散敏感文件
- 报告里要明确说明复制了哪些文件

## Reporting Template

- 主仓库：`<main repo>`
- worktree 路径：`<path>`
- 分支：`<branch>`
- 操作：创建 / 列表 / 删除 / 清理 / 迁移
- 额外动作：打开 IDE / 复制环境文件 / 迁移未提交改动

## Things To Avoid

- 在 worktree 里继续相对创建 worktree，导致路径套娃
- 删除仍有未提交改动的 worktree
- 没检查目标是否干净就迁移改动
- 把敏感环境文件复制当成默认必做步骤
