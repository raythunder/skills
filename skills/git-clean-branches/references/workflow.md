# Git Clean Branches Workflow

## Use This Skill For

- 删除已合并的本地分支
- 清理长期未更新的分支
- 预览分支清理方案
- 同步清理远程分支

## Safety Defaults

- 先执行 `git fetch --all --prune`
- 默认先做 dry-run 预览
- 默认保护 `main`、`master`、当前分支，以及用户配置的保护分支
- 远程删除必须单独说明

## Suggested Decision Order

1. **确认基准分支**
   - 优先使用用户指定的基准分支
   - 否则按 `main`、`master` 的顺序探测
   - 如果仍不明确，停止并请用户确认，不要自行假设

2. **读取保护规则**
   - 读取 `git config --get-all branch.cleanup.protected`
   - 支持精确分支名和简单通配模式，例如 `release/*`

3. **区分两类候选**
   - 已合并分支：可以优先清理
   - 长期未更新分支：只算候选，不等于一定可删

4. **输出预览**
   - 分开列出本地分支和远程分支
   - 分开列出“已合并”和“过期未动”两类
   - 明确说明不会删除哪些分支以及原因

5. **执行删除**
   - 本地优先用 `git branch -d <branch>`
   - 只有用户明确要求时才用 `git branch -D <branch>`
   - 远程删除使用 `git push origin --delete <branch>`

## Recommended Command Set

```bash
git fetch --all --prune
git branch --merged <base>
git for-each-ref --format='%(refname:short) %(committerdate:iso8601)' refs/heads
git config --get-all branch.cleanup.protected
git push origin --delete <branch>
```

## Reporting Template

- 基准分支：`<base>`
- 保护规则：`<rules>`
- 可安全删除的已合并本地分支：`<list>`
- 需要人工判断的过期分支：`<list>`
- 远程候选分支：`<list>`
- 执行状态：预览 / 已删除

## Things To Avoid

- 没确认基准分支就开始删
- 把“过期”当成“肯定没用”
- 不区分本地和远程，直接一起删
- 没有预览结果就直接执行大批量删除
