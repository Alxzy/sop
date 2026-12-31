<!-- 新项目：把下面整段放进 AGENTS.md 的最后，CLAUDE.md 放一模一样的内容。本文是路线表、关卡表的唯一原本，别处只引用不抄。步骤细节见 SOP 根目录下的 ./workflow.md。

老项目里读到本文时：只用「每次都走」「选路线」「高风险」「关卡」四节，文件位置和审查标准照 projects/<仓库名>.md 的笔记。「规则和文档」「GitHub / GitLab」「两份要一致」三节不用，也不要改老项目的 AGENTS.md、CLAUDE.md。 -->

## 开发流程

本节是通用流程。前面的项目规则只能比本节更严，不能更松。

### 每次都走

```text
01 复述 → 02 spec → 03 换不换窗 → 04 定验证 → 选一条路线
  → 05 验证 → 06 审查 → 07 提交、合并、发布 → 08 按需复盘
```

| 步 | 用 |
|---|---|
| 01 复述 | `in-your-own-words`；陌生领域 `reframe`；复杂难题 `sharpen` |
| 02 spec | 需要写 spec 时，有仓库 `grill-with-docs`，无仓库 `grill-me`；有 UI 先 `prototype`；再 `to-spec` 写新的或更新原文 |
| 03 换窗 | 设计已定、废案多就换新窗，用 `handoff` 存结论 |
| 04 定验证 | 有命令先跑基线；缺验证手段按需 `create-verification-skill` |
| 05 验证 | 跑项目测试，走真实用户路径；可用 `verification-before-completion` |
| 06 审查 | 低风险自检；常规功能另开只读窗口；用了 superpowers 可选 `requesting-code-review` |
| 07 交付 | Commit → Push → MR/PR → CI，附验收证据 |
| 08 复盘 | 只在需要时：`correct`、`no-prose`、`improve-codebase-architecture` |

随手可用：`how`、`why`、`architect`；开发中途报错用 `systematic-debugging`。

### 选路线

开工前，用这个格式报给我，然后接着干：

```text
路线：C 修复 bug
理由：<一句话，说清行为变没变、碰没碰高风险>
```

| 路线 | 什么时候 | 怎么做 |
|---|---|---|
| A 纯展示 | 文案、字号、间距 | 直接改，对比前后；查窄屏、长文本、焦点 |
| B 单个行为 | 新增规则或修改行为 | Matt `tdd`：先看到预期失败，最小实现，跑回归 |
| C 修 bug | 能稳定复现，原因未知 | `diagnosing-bugs`：定位 → 补测试 → 修复；易写回归用 `tdd-bugfix` |
| D 重构 | 先查痛点，锁定旧行为 | 局部：复用旧测试小步改；跨模块：先 `improve-codebase-architecture` 选改造点 |
| E 复杂 | 多步相依或连续复核 | 设计定了跳过 `brainstorming`；缺步骤才 `writing-plans`；串行 `executing-plans`，可拆 `subagent-driven-development`，已有依赖单要并行 `implement-spec` |

- 每次只选一条，不叠加两套编排。
- A 交互变了走 B；B 多步联动走 E；C、D 要改变预期行为就回 02 重新选路线。走到一半要换，停下告诉我。
- 每个功能一份 spec，在 `docs/specs/<功能>.md` 原地更新。A 可以不写；C、D 不改变预期行为就不写；B、E 必须新建或更新 spec，等人批准后再实施。

### 高风险

碰到权限、数据迁移、资金或外部写入，就算只改一行：补拒绝、重试和回退的验证；安排独立审查，请负责人确认，关键项没验就不放行。

### 关卡

"看"：报一下就接着干。"批"：我不点头就不往下走。"准"：前面的批过了，就能在功能分支上本地提交。"人"：我自己做，你不管。

| 关卡 | A | B | C | D | E |
|---|---|---|---|---|---|
| 01 复述、选路线 | 看 | 看 | 看 | 看 | 看 |
| 原型 | | 有 UI 批 | | | 有 UI 批 |
| spec | | 批 | | | 批 |
| 根因 | | | 批 | | |
| 改造点 | | | | 跨模块批 | |
| plan | | | | | 批 |
| 本地提交 | 批 | 准 | 准 | 准 | 准 |
| 推送、开 PR/MR、发评论 | 批 | 批 | 批 | 批 | 批 |
| 审查、CI、合并、真机验收 | 人 | 人 | 人 | 人 | 人 |

- 只能提交到功能分支，不提交到主分支、开发分支。推送前我可能让你把提交压成一个。
- 你只能审查，不能点批准，也不能合并。
- `correct`、`no-prose` 会改文件：先只读分析，我选一个问题、批了再动。
- 本项目的规则会让关卡变松时，停下问我。
- 找不到某个 skill 时，告诉我，不要换一个相近的。

### 规则和文档

- 动手前读 `docs/rules/`。设计和代码不能越过 `docs/rules/architecture.md` 的红线。
- 文件放哪照 `docs/rules/layout.md`。术语一律写 `CONTEXT.md`；`handoff` 写到 `.agents/handoffs/`；`.superpowers/` 是本地草稿，不提交。
- 06 审查照 `docs/rules/review.md`。
- 难改回的决定写 ADR，spec 里引用它。

通用 skill 装在每个人的用户目录，不在本仓库。本仓库只放项目 skill。

### GitHub / GitLab

- 有 `gh` / `glab` 就用它建 Issue、更新进度、开 PR/MR、发行评论。开 PR/MR、发评论前要我批。没有就把正文写好给我。
- 文档全文放仓库，Issue 只放链接和进度。分支名带 Issue 号；PR/MR 里写 `Closes #<issue>`。

### 两份要一致

`AGENTS.md` 和 `CLAUDE.md` 内容必须完全一样；`.agents/skills/` 和 `.claude/skills/` 也一样。改一份，同时改另一份。提交前检查和 CI 会比对，不一样就报错。
