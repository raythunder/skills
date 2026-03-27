# 我的自定义技能集

[![Language: 中文](https://img.shields.io/badge/Language-%E4%B8%AD%E6%96%87-1677ff)](./README.md)
[![Language: English](https://img.shields.io/badge/Language-English-111827)](./README.en.md)
[![Skills](https://img.shields.io/badge/Skills-5-2f855a)](./skills)
[![Docs](https://img.shields.io/badge/Docs-Entry-8b5cf6)](./docs/README.md)

这个仓库收纳了一组可安装的自定义技能，结构保持 GitHub 风格的技能目录约定，便于维护、发布和复用。

## 快速导航

- 中文说明：[`README.md`](./README.md)
- English version: [`README.en.md`](./README.en.md)
- 文档入口：[`docs/README.md`](./docs/README.md)
- 架构说明：[`ARCHITECTURE.md`](./ARCHITECTURE.md)
- 仓库指引：[`AGENTS.md`](./AGENTS.md)

如果你要理解这个仓库本身，而不是某一个具体技能，建议按下面顺序阅读：

1. `docs/README.md`
2. `ARCHITECTURE.md`
3. `AGENTS.md`

如果你要处理某一个技能，再进入对应的 `skills/<skill-name>/SKILL.md` 和它同目录下的资料。

## 仓库约定

| 项目 | 说明 |
| --- | --- |
| 技能位置 | `skills/<skill-name>/` |
| 必需文件 | 每个技能必须包含 `SKILL.md` |
| 可选元数据 | 技能可以附带 `metadata.json` |
| 附加资料 | 额外资料放在技能自己的目录里，例如 `references/`、`templates/`、`scripts/` |

## 技能一览

| 技能 | 说明 |
| --- | --- |
| `git-clean-branches` | 安全预览并清理已合并或长期未更新的 Git 分支，支持保护分支和远程清理。 |
| `git-commit` | 基于真实 Git 改动生成清晰提交信息，并在需要时建议拆分提交。 |
| `git-rollback` | 安全回滚分支到旧版本，帮助判断该用 `reset` 还是 `revert`。 |
| `git-worktree` | 用结构化目录管理 Git worktree，支持创建、清理和迁移未提交改动。 |
| `init-docs` | 初始化或整理仓库文档结构，围绕简洁的 `AGENTS.md`、顶层 `ARCHITECTURE.md`、分层的 `docs/` 入口，并在需要时补上根目录 `PLANS.md` 与执行计划体系。 |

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

### 安装到本地全局技能目录

如果你当前就在这个仓库目录里，直接执行：

```bash
npx skills add . --global
```

如果你想从 GitHub 仓库直接安装：

```bash
npx skills add raythunder/skills --global
```

如果接受默认目标，也可以加 `--yes` 跳过确认：

```bash
npx skills add . --global --yes
```

安装完成后，重启终端或者应用，让新技能被重新加载。

## `init-docs` 使用示例

在全局 `AGENTS.md` 里面添加这句提示：

```text
整理文档结构，或在大型功能/重构开始前判断是否需要 PLANS.md 与 docs/exec-plans 时，始终先使用 init-docs 技能。
```

## 仓库结构

```text
.
├── AGENTS.md
├── ARCHITECTURE.md
├── README.en.md
├── README.md
├── docs/
│   └── README.md
└── skills/
    ├── git-clean-branches/
    │   ├── SKILL.md
    │   ├── metadata.json
    │   └── references/
    ├── git-commit/
    ├── git-rollback/
    ├── git-worktree/
    └── init-docs/
```

## 维护与校验

发布前建议先跑一遍：

```bash
npx skills add . --list
```

如果改了某个具体技能，还需要确认它引用的文件都还能从自己的目录正常找到。

格式校验建议再补一遍：

```bash
git diff --check
```
