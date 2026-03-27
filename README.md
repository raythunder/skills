# 我的自定义技能集

当前仓库保持 GitHub 风格的技能目录约定：

- 技能放在 `skills/<skill-name>/`
- 每个技能必须包含 `SKILL.md`
- 技能可以附带 `metadata.json`
- 额外资料放在技能自己的目录里，例如 `references/`、`templates/`、`scripts/`

## 文档入口

如果你要理解这个仓库本身，而不是某一个具体技能，按这个顺序看：

1. `docs/README.md`
2. `ARCHITECTURE.md`
3. `AGENTS.md`

如果你要处理某一个技能，再进入对应的 `skills/<skill-name>/SKILL.md` 和它同目录下的资料。

## 技能

| 技能 | 说明 |
| --- | --- |
| `git-clean-branches` | 安全预览并清理已合并或长期未更新的 Git 分支，支持保护分支和远程清理。 |
| `git-commit` | 基于真实 Git 改动生成清晰提交信息，并在需要时建议拆分提交。 |
| `git-rollback` | 安全回滚分支到旧版本，帮助判断该用 reset 还是 revert。 |
| `git-worktree` | 用结构化目录管理 Git worktree，支持创建、清理和迁移未提交改动。 |
| `init-docs` | 初始化或整理仓库文档结构，围绕简洁的 `AGENTS.md`、顶层 `ARCHITECTURE.md` 和分层的 `docs/` 入口来组织文档。 |

## 安装

安装整个仓库里的技能：

```bash
npx skills add raythunder/skills
```

先查看可安装技能：

```bash
npx skills add raythunder/skills --list
```

只安装某一个技能：

```bash
npx skills add raythunder/skills --skill init-docs
```

如果你是维护这个仓库，本地克隆可以直接用：

```bash
git clone git@github.com:raythunder/skills.git
```

### 安装到本地 Codex 全局

如果你当前就在这个仓库目录里，直接执行：

```bash
npx skills add . --global
```

如果你想从 GitHub 仓库直接安装：

```bash
npx skills add raythunder/skills --global
```

执行后按提示选择 `Codex`。如果接受默认目标，也可以加 `--yes` 跳过确认：

```bash
npx skills add . --global --yes
```

安装完成后，重启 Codex，或开启一个新的 Codex 会话，让新技能被重新加载。

## 仓库结构

```text
docs/
  README.md
skills/
  git-clean-branches/
    SKILL.md
    metadata.json
    references/
  git-commit/
    SKILL.md
    metadata.json
    references/
  git-rollback/
    SKILL.md
    metadata.json
    references/
  git-worktree/
    SKILL.md
    metadata.json
    references/
  init-docs/
    SKILL.md
    metadata.json
    references/
    templates/
```

## 本地校验

发布前建议先跑一遍：

```bash
npx skills add . --list
```

如果改了某个具体技能，还需要确认它引用的文件都还能从自己的目录正常找到。
