<!-- 老项目：第一次进项目时，复制到 SOP 根目录下的 ./projects/<仓库名>.md 再填。仓库名就是 git 仓库文件夹的名字。这份只放你电脑上，不进仓库。 -->

# <仓库名>

- 仓库地址：
- 平台：GitHub / GitLab
- 记录日期：

## 文件放哪

agent 照这张表放文件。没有原位置的，照新项目的放法。

| 文件 | 位置 |
|---|---|
| spec（每个功能一份，原地更新） | `docs/specs/<功能>.md` |
| plan | `docs/superpowers/plans/` |
| PRD、原型 | 项目外的文档，spec 里贴链接 |
| ADR | `docs/adr/` |
| 架构图 | `docs/architecture/` |
| 术语 | `CONTEXT.md` |
| 调研 | `.agents/research/` |
| 交接 | `.agents/handoffs/` |

## 我自己的 skill（放用户目录，不进仓库）

- 验证 skill：<比如 `verify-<仓库名>`；没有就写"无">
- 审查 skill：<照 SOP 根目录下的 `./templates/examples/team-review/` 写的，比如 `review-<仓库名>`；没有就写"用只读窗口">

## 验证入口

- 基线命令：<比如 `pytest`、`npm run test`>
- 用户路径怎么走：

## 审查标准

- 路径：<比如 `.claude/skills/review-checklist/SKILL.md`；没有就写"只用 AGENTS.md">
- 带不带编号：<带 / 不带>

## 项目 skill

- <名字>：<管什么>

## git flow

- 开发分支：
- 分支命名：
- 合并方式：
- 提交格式：

## CI 和评审

- CI 检查：
- MR 要几个人批：
- 有没有模块负责人：

## 会让关卡变松的规则

- <比如"文档改动可以直接推 develop"。写上你怎么处理>

## 复盘记录

08 按需复盘的结果记在这里。值得团队知道的，你自己去提。

### <日期> <主题>

- <问题> → <去处>
