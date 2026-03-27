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
sed -n '1,160p' README.md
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
   - 提交语言优先跟随仓库证据，而不是跟随当前对话语言

5. **执行提交**
   - 默认尊重本地 hooks
   - 只有用户明确要求时才跳过校验
   - 如果是 amend，要明确说明是在修补上一次提交

## Commit Language Detection

按下面顺序判断用户常用的提交语言，命中后就停止，不要自己脑补：

1. **先看仓库入口文档**
   - 优先检查 `README.md`
   - 如果仓库还有明显的主入口文档，例如根目录 `AGENTS.md`、`docs/README.md`，也可以一并参考
   - 如果这些入口文档明显以中文为主，优先用中文提交
   - 如果这些入口文档明显以英文为主，优先用英文提交

2. **再看历史提交**
   - 查看最近一段提交主题，例如 `git log -n 30 --pretty=%s`
   - 如果大多数提交明显是中文，就用中文
   - 如果大多数提交明显是英文，就用英文
   - 如果历史里混用，但某一种明显占主导，就跟主导语言

3. **最后看仓库主要内容语言**
   - 只在 README 和历史提交都不够明显时才走这一步
   - 可以从注释、文档、目录命名的整体风格做保守判断

4. **仍然不明确时**
   - 明确告诉用户语言证据不足，不要自行假设

## Language Application Rule

- 一旦判断出常用语言，本次提交标题和正文都使用同一种语言
- 不要标题英文、正文中文，或反过来
- 不要因为用户这次用中文提需求，就强行把英文仓库的提交改成中文
- 只有用户明确指定提交语言时，才覆盖仓库推断结果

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

## Final Reply Rule

- 成功提交后，只列出这一次实际创建的提交信息
- 多个提交就按行列出多个标题
- 不要补充提交语言、hooks、暂存动作、剩余未提交内容等说明，除非用户明确要求
- 如果没有成功创建提交，再直接说明阻塞点或缺少的信息

## Final Reply Template

```text
- <commit headline 1>
- <commit headline 2>
```

## Things To Avoid

- 只看 `git status` 就仓促写提交信息
- 用户这次用什么语言提需求，就机械跟着用什么语言提交
- 用户没说要 `--all`，却把所有改动自动暂存
- 把不同目的的改动塞进一个大提交
- 为了凑提交而顺手改源码
