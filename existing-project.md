# 老项目手册

给你自己看。老项目是团队的，规则文件不能改，这套流程也不能露出去。所以在老项目里，由你来带着 agent 走工作流。

## 原则

| 事 | 听谁 |
|---|---|
| 代码怎么写、目录、git flow、提交格式、CI | 老项目的 `AGENTS.md` / `CLAUDE.md` |
| 01 到 08、路线、关卡、验证、审查 | 工作流（`workflow.md`） |
| 老项目没写的 | 工作流和 `workspace.md` 的默认 |
| 老项目的规则让关卡变松 | 你来定 |

- 老项目的 `AGENTS.md`、`CLAUDE.md` 一个字都不改。
- 提交信息、PR/MR 说明、审查评论、文档内容里，不写 SOP、skill、superpowers 这些字。
- 通用 skill 装在你的用户目录，仓库里不放。
- 新项目那套东西在这里怎么用，见 `workspace.md` 第 11 节。

## 第一次进一个老项目

做一次就行。结果记在 `./projects/<仓库名>.md`，不放仓库。换电脑时跟着 `sop` 文件夹走。

1. 把 `templates/project-notes.md` 复制成 `./projects/<仓库名>.md`。仓库名就是 git 仓库文件夹的名字。
2. 让 agent 先帮你填，你再改：

```text
先别动手。读本仓库的 AGENTS.md、CLAUDE.md、CONTRIBUTING.md、docs/、项目 skill 目录和 CI 配置，照 SOP 根目录下的 ./templates/project-notes.md 的格式填好，写到同一根目录下的 ./projects/<仓库名>.md。拿不准的写"待确认"。
```

3. 照笔记逐项核对：
   - 文件放哪：老项目有原位置就改成原位置，没有就留默认。spec 要能按功能原地更新。
   - 审查标准：路径，带不带编号。
   - git flow：开发分支、分支命名、合并方式、提交格式。
   - CI 有哪些检查，MR 要几个人批，有没有模块负责人。
   - 会让关卡变松的规则，比如"可以直接推 main""不用跑测试"。写上你打算怎么处理。
4. 照 `skills.md` 查用户目录里 skill 装没装、有没有冲突。
5. 在 `.git/info/exclude` 里加一行 `.superpowers/`。superpowers 会在里面写草稿。这个忽略只在你本地生效。

## 每次开工

开工先说一句：

```text
先读 SOP 根目录下的 ./projects/<仓库名>.md，文件位置、审查标准、git flow 照它。代码怎么写照本仓库 AGENTS.md。
工作流和关卡分别照 SOP 根目录下的 ./workflow.md 和 ./templates/agents-section.md。
提交信息、MR 正文、评论和文档里不要写 skill 的名字。
```

一段走完好几步的提示词，见 `templates/prompts.md`。

按 `README.md`「先定 sop 从哪读」告诉 agent 本次 SOP 根目录的相对路径。用项目内的副本时，指定 `.sop/` 即可。

### 01 到 04：每条路线都走

| 步 | 你敲 | 你看什么 |
|---|---|---|
| 01 | `/in-your-own-words <要做什么>`；陌生领域加 `/reframe`；难题加 `/sharpen` | 理解得对不对；**它报的路线对不对** |
| 02 | A 可跳过；C、D 不改变预期行为就跳过，要改变则回 02 重新选路线。B、E 用 `/grill-with-docs`，有 UI 先 `/prototype`，再 `/to-spec` | B、E：**你批原型（如有）、spec**；按笔记里的位置更新或新建 spec，链接需求来源 |
| 03 | 要换窗就 `/handoff` | 交接写了 spec 路径（如有）、验收项、分支、未提交改动、测试入口 |
| 04 | 有命令先跑基线；缺验证手段 `/create-verification-skill` | 基线输出；生成的验证 skill 放在用户目录，没进仓库 |

### 路线

| 路线 | 你敲 | 你看什么 |
|---|---|---|
| A 纯展示 | 让它直接改 | 前后对比：窄屏、长文本、焦点；**你批本地提交** |
| B 单个行为 | `/tdd` | 先看到预期失败，再最小实现 |
| C 修 bug | `/diagnosing-bugs`；易写回归加 `/tdd-bugfix` | **你批根因**；用原路径确认修好 |
| D 重构 | 局部：直接小步改；跨模块：`/improve-codebase-architecture` | 旧测试全过；跨模块时 **你批改造点** |
| E 复杂 | 缺计划才 `/writing-plans`；再选 `/executing-plans`、`/subagent-driven-development` 或 `/implement-spec` 之一 | **你批 plan**；只用了一套编排 |

### 05 到 07：每条路线都走

| 步 | 你敲 | 你看什么 |
|---|---|---|
| 05 | `/verification-before-completion` | 有没有真跑，输出对不对；用的是最终版本 |
| 06 | 低风险自检；常规功能照 `templates/prompts.md` 另开只读窗口 | 意见对不对；要发的评论 **你批** |
| 07 | 你批了再推送、开 MR | 推送前要不要压成一个提交；附了验收证据 |
| 07 | 等 CI、团队评审 | 红了或被打回：回分支修，从 05 再验 |
| 07 | 有用户能看到的改动，你真机验收 | |
| 07 | 发布后验关键路径 | 只合并了就标"未发布" |

### 随时

| 情况 | 你敲 |
|---|---|
| 开发中途报错、测试失败 | `/systematic-debugging` |
| 读代码、查来历 | `/how`、`/why` |
| 上下文快满了 | `/handoff`，告诉它交接放哪 |
| 中途碰到权限、数据迁移、资金、外部写入 | 叫停，按「高风险优先」补验证，加独立审查 |
| 同类错误反复出现、规则太多、模块反复牵连 | 08：先只读分析，结果记进笔记的「复盘记录」 |

## 常见坑

| 坑 | 怎么发现 | 怎么办 |
|---|---|---|
| 选错路线，或一次叠了两套编排 | 它报的路线跟改动对不上；同时调了 `executing-plans` 和 `subagent-driven-development` | 叫停，让它重报路线，只留一套 |
| A 里混进了行为改动 | diff 里有逻辑改动 | 换成 B |
| 没批 spec、根因、plan 就动手 | 它开始改代码了，你还没见过 | 叫停，补那一步 |
| spec 按日期新建了一份 | 出现带日期的 spec 文件 | 让它并回这个功能原来那份 |
| `to-spec` 把 spec 发到了 Issue 平台 | 平台上多出 spec Issue | 删掉；spec 写成文件，Issue 里只放链接 |
| 交接写到系统临时目录 | `handoff` 说存到了 `%TEMP%` | 让它挪到交接目录 |
| 术语写进了 `GLOSSARY.md` | 仓库里多了这个文件 | 让它并进笔记里写的术语文件，删掉 `GLOSSARY.md` |
| 验证 skill 写进了仓库 | `git status` 里出现 `.cursor/skills/` 或 `.claude/skills/verify-*` | 挪到用户目录 |
| 只跑了生成验证时的试跑 | 05 贴的是 04 的输出 | 让它用最终版本重跑 |
| 没批就提交了 | `git log` 里多出你没批的提交 | 先别推送。用 `git reset --soft HEAD~<n>` 撤回，改动还在 |
| 提交太碎，或格式不合老项目 | 推送前看 `git log` | 推送前让它压成一个，按老项目格式写 |
| 提交信息、MR 正文、评论漏出 skill 名 | 搜 `skill`、`superpowers` | 让它改掉再发 |
| `.superpowers/` 被加进提交 | `git status` 里看到它 | 加进 `.git/info/exclude` |
| `correct`、`no-prose` 直接改了团队文件 | `git status` 里有 `AGENTS.md`、规则文件的改动 | 撤回；老项目里只做分析，结果记笔记 |
| 评论里出现团队没见过的编号 | 发之前看要发的列表 | 审查标准不带编号时，只写规则原文 |
| 用错相近的 skill，比如 SP 的 `test-driven-development`、`code-review` | 它说用了清单里没有的名字 | 说清用清单里的那个 |
