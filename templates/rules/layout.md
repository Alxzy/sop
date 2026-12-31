<!-- 新项目：放到 docs/rules/layout.md，删掉本注释。路径按项目实际改。 -->

# 文档放哪

写任何文档前，先看这张表。表里没有的，问人。

| 产物 | 位置 | 提交 |
|---|---|---|
| 规则库：架构红线、踩坑、审查标准、本文 | `docs/rules/` | 是 |
| spec：每个功能一份，原地更新 | `docs/specs/<功能>.md` | 是 |
| plan | `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` | 是 |
| ADR | `docs/adr/NNNN-<slug>.md` | 是 |
| 架构图、类图、时序图 | `docs/architecture/` | 是 |
| 术语 | `CONTEXT.md`；多个上下文用 `CONTEXT-MAP.md` | 是 |
| PRD、原型 | 项目外的文档（飞书、Figma 等），spec 开头贴链接 | 否 |
| 重大又难的需求的 PRD | `docs/prd/<功能>.md`，人同意才建 | 是 |
| 项目 skill（含 `verify-<app>`） | `.agents/skills/`，`.claude/skills/` 放一样的一份 | 是 |
| 调研、现状说明 | `.agents/research/` | 是 |
| 交接 | `.agents/handoffs/` | 是 |
| 复盘记录 | `.agents/retros/YYYY-MM-DD-<主题>.md` | 是 |
| 执行台账、审查草稿、原型草稿 | `.superpowers/` | 否 |
| 原型代码 | 临时分支 `prototype/<功能>` | 不合并 |
| 模块负责人（可选） | `.github/CODEOWNERS` 或 `.gitlab/CODEOWNERS` | 是 |

## spec 开头

```markdown
# <功能>

- 需求来源：<PRD 链接、原型链接、Issue 链接>
- 相关 ADR：<链接>

## 行为
## 反例
## 验证入口
```

## 跟 skill 原文不一样的地方

- spec：`to-spec` 默认发到 Issue 平台，`brainstorming` 默认按日期新建。本项目一律写 `docs/specs/<功能>.md`，有就改原文。
- 术语：skill 原文写 `GLOSSARY.md`、`GLOSSARY-MAP.md`，本项目一律用 `CONTEXT.md`、`CONTEXT-MAP.md`。
- 交接：`handoff` 默认写系统临时目录，本项目写 `.agents/handoffs/`。
- 验证 skill：`create-verification-skill` 默认写 `.cursor/skills/`，本项目写 `.agents/skills/` 和 `.claude/skills/`。

## 写法

- 图用 Mermaid 写在 Markdown 里。
- 文件名用英文小写和短横线，正文用中文。
