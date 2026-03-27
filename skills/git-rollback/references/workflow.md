# Git Rollback Workflow

## Use This Skill For

- 把某个分支回到旧版本
- 生成反向提交撤销最近一段历史
- 预览 reset 或 revert 的影响
- 帮用户安全判断该用哪种回滚方式

## Safety Defaults

- 先 `git fetch --all --prune`
- 默认先预览，不直接执行
- 默认不替用户强推
- 对 `main`、`master`、`production`、`release/*` 这类分支提高警惕

## Decision Order

1. **确认目标**
   - 分支不明确就停下来问
   - 目标版本不明确就停下来问
   - 可以接受 commit hash、tag、reflog 引用，但不要猜

2. **检查工作区**
   - 如果有未提交改动，先说明风险
   - 不要在脏工作区里直接做 hard reset

3. **选择模式**
   - `revert`：保留历史，更适合共享分支
   - `reset --hard`：改写历史，更适合私人分支或明确授权场景

4. **输出预览**
   - 清楚写出即将执行的 Git 命令
   - 说明执行后是否需要普通推送或 `--force-with-lease`

5. **执行后复核**
   - 看最新 HEAD 是否符合预期
   - 说明当前分支和目标点的关系

## Recommended Command Set

```bash
git fetch --all --prune
git branch --all
git log --oneline --decorate -n 20
git reflog -n 20
git switch <branch>
git reset --hard <target>
git revert --no-edit <target>..HEAD
```

## Reset vs Revert

### Prefer `revert` when

- 分支已经共享给别人
- 不想改写公开历史
- 想保留清楚的撤销记录

### Prefer `reset` when

- 分支还没共享，或者用户明确允许改历史
- 目标是把分支直接退回一个旧点
- 用户接受后续可能需要 `git push --force-with-lease`

## Reporting Template

- 目标分支：`<branch>`
- 目标版本：`<target>`
- 回滚方式：`reset` / `revert`
- 预览命令：`<command>`
- 执行结果：`<new head>`
- 后续动作：普通推送 / 需要强推 / 暂不推送

## Things To Avoid

- 把 `reset` 和 `revert` 讲得含糊不清
- 在保护分支上直接做 destructive 操作
- 没说推送后果就执行回滚
- 目标版本模糊时自己猜
