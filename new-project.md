# 新项目怎么搭

给 agent 照着做。每一步做完再做下一步。全部做完，给人看结果。人没批，不提交。

## 1. 定项目规则

项目规则指技术栈、代码规范、目录分层、git flow、提交格式、测试和 lint 工具。

- 人已经写好了，就照着用，不再问。
- 没写，就一次问一个决定。每题给 2 到 3 个选项和一个推荐，说清推荐的理由。人说"全按推荐"，剩下的就按推荐定。
- 不套任何现成的技术栈模板。按这个项目的需要问。

下面几题一定要问：

| 题 | 选项 | 默认 |
|---|---|---|
| git flow | 双主线 / 主干开发（见 `workspace.md` 第 4 节） | 双主线 |
| 平台 | GitHub / GitLab | 问 |
| 有没有数据库 | 有就要迁移检查 | 问 |
| 要不要端到端测试 | 要就加进 CI | 问 |
| 要哪几个项目 skill | 按技术栈提，比如接口写法、数据迁移、新页面、审查（照 `templates/examples/team-review/`） | 问 |
| 要不要验证 skill | 应用能跑起来时，用 `create-verification-skill` 生成 `verify-<app>` | 问 |
| 用不用模块负责人 | 平台支持才用（见 `workspace.md` 第 8 节） | 不用 |

问完，把结果整理成 `AGENTS.md` 的项目规则段。git flow 那张分支表要写进去。

## 2. 建目录

```text
<项目>/
├── AGENTS.md
├── CLAUDE.md
├── CONTEXT.md
├── docs/
│   ├── rules/
│   │   ├── architecture.md
│   │   ├── pitfalls.md
│   │   ├── review.md
│   │   └── layout.md
│   ├── specs/
│   ├── adr/
│   ├── architecture/
│   └── superpowers/
│       └── plans/
├── .agents/
│   ├── skills/
│   ├── research/
│   ├── handoffs/
│   └── retros/
└── .claude/
    └── skills/
```

空目录放一个 `.gitkeep`。`CONTEXT.md` 先只写标题。`docs/prd/` 不建，重大又难的需求要进仓库时再建。

## 3. 写规则库

1. 把 `templates/rules/` 的四份复制进 `docs/rules/`，删掉最上面的注释。
2. 按第 1 步定的技术栈和分层，改写 `architecture.md` 的红线，和 `review.md` 里后端、前端、数据库那几节。例子换成这个项目的真规则，用不上的节删掉。`layout.md` 按项目实际删掉用不上的行。
3. `pitfalls.md` 先只留标题和说明，等复盘再加。
4. 能马上写成 lint 或测试的规则（比如分层不能跨），直接写成检查，规则里注明"已由 xxx 检查"。

改完给人看，人批了再往下。

## 4. 写项目 skill

对第 1 步定下的每个项目 skill：

1. 写 `.agents/skills/<name>/SKILL.md`：

```markdown
---
name: <name>
description: "<这个项目里做某类活的步骤>。Use when <什么时候用>."
---

# <标题>

## 步骤
1. ……

## 命令
……

## 规则
- 见 `docs/rules/architecture.md` 的 A-1
- 见 `docs/rules/review.md` 的 R-301
```

2. 只写步骤、命令、模板。规则不抄，只引用编号。
3. 名字不能跟 `skills.md` 里的通用 skill 重名。
4. 把 `.agents/skills/` 原样复制到 `.claude/skills/`。

## 5. 写 AGENTS.md 和 CLAUDE.md

1. `AGENTS.md` 先写第 1 步的项目规则段。
2. 接着写规则库索引：

```markdown
## 规则库

动手前读这几份，审查照它们来：
- `docs/rules/architecture.md`：架构红线，越过就是阻断
- `docs/rules/pitfalls.md`：踩过的坑
- `docs/rules/review.md`：审查标准
- `docs/rules/layout.md`：文档放哪，写文档前看

项目 skill：`.agents/skills/` 下的 <列出名字>。
```

3. 再把 `templates/agents-section.md` 里注释下面的内容原样接在后面。
4. 把 `AGENTS.md` 原样复制成 `CLAUDE.md`。两份必须一字不差。

## 6. 加一致性检查

要比对两组：

```bash
git diff --no-index --quiet AGENTS.md CLAUDE.md || { echo "AGENTS.md 和 CLAUDE.md 不一致"; exit 1; }
git diff --no-index --quiet .agents/skills .claude/skills || { echo "两份项目 skill 不一致"; exit 1; }
```

放两处：

- **提交前检查**：项目用 pre-commit 就加一个 local hook；用 husky 就加进 `pre-commit`；都没有，就按第 1 步定的工具加。
- **CI**：第 8 步的 CI 模板里已经有了。

## 7. 忽略本地草稿

`.gitignore` 加一行：

```text
.superpowers/
```

## 8. 搭工具链和 CI/CD

1. 按第 1 步定的工具，配好 lint、格式化、类型检查、测试、覆盖率、构建。有数据库，再配迁移检查。
2. 按平台复制 CI 模板：
   - GitHub：`templates/ci/github-ci.yml` 放到 `.github/workflows/ci.yml`，`templates/ci/github-deploy.yml` 放到 `.github/workflows/deploy.yml`。
   - GitLab：`templates/ci/gitlab-ci.yml` 放到 `.gitlab-ci.yml`。
3. 模板里的 `make xxx` 换成真命令，或写一个 `Makefile` 实现它们。用不上的 job 删掉（比如没有数据库就删迁移检查），端到端测试按第 1 步的答案留或删。
4. 主干开发时，按模板注释把 `develop` 去掉。
5. 每个检查都在本地真跑一遍，看到通过。部署命令先留占位，等人给出部署方式再填。

## 9. Issue、PR/MR 模板和 CODEOWNERS

- GitHub：`templates/issue.md` 放到 `.github/ISSUE_TEMPLATE/task.md`，`templates/pr.md` 放到 `.github/pull_request_template.md`。
- GitLab：分别放到 `.gitlab/issue_templates/task.md` 和 `.gitlab/merge_request_templates/default.md`。

模板最上面的 HTML 注释删掉。

第 1 步选了模块负责人，再写 `.github/CODEOWNERS` 或 `.gitlab/CODEOWNERS`，名单问人要。

## 10. 查 skill

照 `skills.md` 第 3 节查当前工具的用户目录：缺的按需装，装完照第 4 节改；冲突的列给人，agent 不自己删、不自己卸。

通用 skill 不要复制进项目仓库。仓库里只放项目 skill。

## 11. 交给人看

列出：

- 新建了哪些文件
- 项目规则段、规则库、项目 skill 的内容
- 工具链和 CI 每一项真跑的结果

再列出平台上要人自己去设的（agent 不改平台设置）：

| 设置 | 怎么设 |
|---|---|
| 保护分支 | `main`（双主线还有 `develop`）：不能直接推，只能走 PR/MR |
| 合并条件 | CI 全绿；至少一人批准 |
| 合并方式 | 功能分支 Squash；双主线的 release、hotfix 用 Merge commit |
| 合并后删分支 | 打开 |
| 生产部署 | GitHub：production 环境加 Required reviewers；GitLab：模板里已是手动 |
| 模块负责人（可选） | GitHub："Require review from Code Owners"；GitLab："Code owner approval" |

人批了，再按项目的提交格式提交。推送也要人批。
