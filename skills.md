# skill 清单和安装指南

给 agent 看。SOP 目录里不存 skill 原文。到一个项目里开工前，按本文查装了没有，缺的按需装，装完照「装完要改的」改。

## 1. 清单

来源：

| 简称 | 仓库 |
|---|---|
| SP | [obra/superpowers](https://github.com/obra/superpowers/tree/main/skills) |
| Matt | [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills) |
| pstack | [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) |

### 工作流用的

| 装成的名字 | 来源 | 上游路径 | 用在 |
|---|---|---|---|
| `in-your-own-words` | pstack | `pstack/skills/in-your-own-words` | 01 |
| `reframe` | pstack | `pstack/skills/reframe` | 01 陌生领域 |
| `sharpen` | pstack | `pstack/skills/sharpen` | 01 复杂难题 |
| `grill-with-docs` | Matt | `skills/engineering/grill-with-docs` | 02 有仓库 |
| `grill-me` | Matt | `skills/productivity/grill-me` | 02 无仓库 |
| `to-spec` | Matt | `skills/engineering/to-spec` | 02 写 spec |
| `prototype` | Matt | `skills/engineering/prototype` | 02 有 UI |
| `handoff` | Matt | `skills/productivity/handoff` | 03 换新窗 |
| `create-verification-skill` | pstack | `pstack/skills/create-verification-skill` | 04 |
| `tdd` | Matt | `skills/engineering/tdd` | B |
| `diagnosing-bugs` | Matt | `skills/engineering/diagnosing-bugs` | C |
| `tdd-bugfix` | pstack | `pstack/skills/tdd` | C 易写回归（改了名） |
| `improve-codebase-architecture` | Matt | `skills/engineering/improve-codebase-architecture` | D 跨模块、08 |
| `brainstorming` | SP | `skills/brainstorming` | E |
| `writing-plans` | SP | `skills/writing-plans` | E |
| `executing-plans` | SP | `skills/executing-plans` | E 紧密相依 |
| `subagent-driven-development` | SP | `skills/subagent-driven-development` | E 可拆开 |
| `implement-spec` | Matt | `skills/engineering/implement-spec` | E 已有依赖单要并行 |
| `verification-before-completion` | SP | `skills/verification-before-completion` | 05 |
| `requesting-code-review` | SP | `skills/requesting-code-review` | 06 用了 superpowers 时 |
| `correct` | pstack | `pstack/skills/correct` | 08 |
| `no-prose` | pstack | `pstack/skills/no-prose` | 08 |

### 随手用的

| 装成的名字 | 来源 | 上游路径 | 用在 |
|---|---|---|---|
| `how` | pstack | `pstack/skills/how` | 读代码怎么跑 |
| `why` | pstack | `pstack/skills/why` | 查当初为什么这么写 |
| `architect` | pstack | `pstack/skills/architect` | 先画类型和模块 |
| `systematic-debugging` | SP | `skills/systematic-debugging` | 原因好找的报错 |

`systematic-debugging` 和 `diagnosing-bugs` 的分工：C 路线（能复现、原因未知）一律用 `diagnosing-bugs`。开发中途冒出来的报错、测试失败，用 `systematic-debugging`。

### 依赖

别的 skill 会去调它们，要一起装。它们不在工作流里单独点名。

| 装成的名字 | 来源 | 上游路径 | 谁要它 |
|---|---|---|---|
| `grilling` | Matt | `skills/productivity/grilling` | `grill-with-docs`、`grill-me`、`improve-codebase-architecture` |
| `domain-modeling` | Matt | `skills/engineering/domain-modeling` | `grill-with-docs`、`improve-codebase-architecture` |
| `codebase-design` | Matt | `skills/engineering/codebase-design` | `tdd`、`improve-codebase-architecture` |
| `principle-encode-lessons-in-structure` | pstack | `pstack/skills/principle-encode-lessons-in-structure` | `no-prose` |
| `using-superpowers/references/` | SP | `skills/using-superpowers/references` | `executing-plans`。只装这个文件夹，不装它的 `SKILL.md` |

### 不装

| 不装 | 原因 |
|---|---|
| SP `test-driven-development`、pstack 原名 `tdd` | 跟 Matt `tdd` 重名或重复 |
| Matt `code-review`、`to-tickets`、`setup-matt-pocock-skills` | 图里没有 |
| pstack `poteto-mode` | 会自己调别的 skill，跳过关卡 |
| 其余所有 | 图里没有 |

## 2. 装在哪

只装在用户目录，项目仓库里不放。

| 工具 | 位置 | 调用 |
|---|---|---|
| Claude Code | `~/.claude/skills/<名字>/` | `/how` |
| Codex | `~/.agents/skills/<名字>/` | `$how` |
| Cursor | `~/.cursor/skills/<名字>/` | `/how` |
| Kiro | `~/.kiro/skills/<名字>/` | `/how` |

## 3. 怎么装

1. **查已装的**：列出当前工具 skill 目录下的文件夹。Claude Code 再用 `/plugin` 看有没有插件形式的 superpowers、pstack、Matt。
2. **报冲突**：下面这些列给人，人处理，agent 不自己删、不自己卸：
   - 插件形式装着这三家的 skill。
   - 目录里有「不装」表里的名字，或名字只差一点的（比如 `code-review-mattpocock`）。
   - 同名但内容跟上游不一样的。
3. **装缺的**：只装这次要用的，加上它的依赖。上游路径下的整个文件夹都要拷，不只 `SKILL.md`（很多 skill 带 `scripts/`、`references/`、提示词文件）。拉法：

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/mattpocock/skills <临时目录>/matt
git -C <临时目录>/matt sparse-checkout set skills/engineering/tdd
# 再把 skills/engineering/tdd 整个复制到 ~/.claude/skills/tdd
```

   另外两家同理，换仓库地址和路径。临时目录用完删掉。
4. **照第 4 节改**。
5. **试一下**：重开工具，敲 `/<名字>` 看能不能调出来。

## 4. 装完要改的

只有这一处改原文：

| skill | 改什么 |
|---|---|
| `tdd-bugfix` | 文件夹名叫 `tdd-bugfix`；`SKILL.md` 里 `name: tdd` 改成 `name: tdd-bugfix`。别的字不动 |

其余的不改原文，用的时候照下表跟它说：

| skill | 原文做法 | 照这个来 |
|---|---|---|
| `to-spec` | 发到 Issue 平台，要先跑 `setup-matt-pocock-skills` | 写到 spec 文件，不发平台；Issue 里只放链接。位置：新项目见 `docs/rules/layout.md`，老项目见 `projects/<仓库名>.md` 的笔记 |
| `implement-spec` | 要 `to-tickets` 的依赖单；最后调 `code-review` | 只在已有依赖单时用；最后改用 `requesting-code-review`，或照 06 另开窗口审 |
| `tdd` | 最后提到 `code-review` | 没装就跳过，审查照 06 |
| `create-verification-skill` | 写到 `.cursor/skills/verify-<app>/` | 新项目写到 `.agents/skills/verify-<app>/`，再复制一份到 `.claude/skills/`；老项目写到用户目录，名字叫 `verify-<仓库名>` |
| `no-prose` | 读 `poteto-mode` 的 `playbooks/eval.md` | 没装就跳过盲评那步，只做第一轮"能改成检查的改成检查" |
| `diagnosing-bugs`、`tdd`、`improve-codebase-architecture`、`domain-modeling`、`grill-with-docs` | 术语文件叫 `GLOSSARY.md` | 一律用 `CONTEXT.md`，多上下文用 `CONTEXT-MAP.md` |
| `handoff` | 写到系统临时目录 | 写到交接目录（新项目见 `docs/rules/layout.md`，老项目见笔记） |
| `brainstorming` | spec 写完就提交 | 设计已定就跳过；要写 spec 时写到 spec 文件，原地更新 |
| `writing-plans` | 让人选执行方式 | 按工作流 E 路线的规则选 |
| `correct` | 每类错误一个提交 | 先只读分析，人选一个问题、批了再动 |
| `finishing-a-development-branch` | `executing-plans` 最后会调它 | 没装就跳过，提交照 07 |

## 5. 查更新

人说"查更新"时才查：

1. 拿用户目录里装着的，和上游最新版逐个比。`tdd-bugfix` 比的时候忽略 `name` 那一行。
2. 列出：哪些改了、改了什么；哪些改名或删了；有没有新的重复 skill。
3. 人批了才换，换完照第 4 节重改。
