# Git Commit Workflow

## Use This Skill For

- 生成提交信息
- 判断是否需要拆分提交
- 补做暂存并执行提交
- amend 上一次提交
- 只用 Git 视角理解改动

## Inspection First

先看这几类信息，再决定怎么提交：

```bash
git rev-parse --is-inside-work-tree
git status --short
git diff --cached
git diff
git log -n 30 --pretty=%s
```

## Decision Order

1. **确认仓库状态**
   - 如果不在 Git 仓库里，直接停止
   - 如果正在 merge、rebase、cherry-pick、conflict，先解决冲突

2. **区分 staged 和 unstaged**
   - staged 是“准备提交的内容”
   - unstaged 是“还没决定是否进这次提交的内容”
   - 没有明确要求时，不要默认把所有改动都塞进一次提交

3. **判断是否应该拆分**
   - 不同目录但同一件事，可以一起提交
   - 不同功能、不同目的、代码和文档混杂、代码和测试修补混杂，优先拆分
   - 超大 diff 或跨多个顶层目录时，默认先给拆分建议

4. **生成提交信息**
   - 优先使用 Conventional Commits
   - 标题简短、明确、祈使句
   - 正文只写最重要的 1 到 3 点
   - 语言优先跟随仓库最近的提交风格

5. **执行提交**
   - 默认尊重本地 hooks
   - 只有用户明确要求时才跳过校验
   - 如果是 amend，要明确说明是在修补上一次提交

## Conventional Commit Hints

- `feat`: 新功能
- `fix`: 修问题
- `docs`: 文档
- `refactor`: 重整结构但不改功能
- `test`: 测试
- `chore`: 杂项维护
- `ci`: 持续集成配置
- `perf`: 性能优化
- `revert`: 回滚提交

## Split Heuristics

优先建议拆分的情况：

- 一个提交同时包含功能改动和纯文档更新
- 一个提交同时包含重构和缺陷修复
- 一个提交覆盖多个彼此独立的模块
- 一个提交还顺手带了格式化、重命名、清理噪音

## Reporting Template

- 当前提交策略：单提交 / 建议拆分为 `<n>` 组
- 本次提交范围：`<paths or concern>`
- 提交标题：`<headline>`
- 剩余未提交内容：`<summary>`
- 是否运行 hooks：是 / 否

## Things To Avoid

- 只看 `git status` 就仓促写提交信息
- 用户没说要 `--all`，却把所有改动自动暂存
- 把不同目的的改动塞进一个大提交
- 为了凑提交而顺手改源码
