# 工作目录规范

本文管"项目怎么搭、怎么守"。一个改动怎么做，见 `workflow.md`。

两边只互相引用，不抄：

| 交界处 | `workflow.md` 管 | 本文管 |
|---|---|---|
| 文件放哪 | 什么时候写 spec、交接 | `docs/rules/layout.md` 写放哪 |
| 06 审查 | 要不要审、谁来审 | 审查标准 `docs/rules/review.md` |
| 07 提交 | 先后顺序、带什么证据 | git flow、CI 必过项、几人批 |
| 08 复盘 | 什么时候用哪个 skill | 结果写到哪 |
| 高风险 | 补哪些验证、要人确认 | 高风险清单 |

## 1. 规则两层

| 层 | 管什么 | 写在哪 |
|---|---|---|
| 通用工作流 | 路线、关卡、用哪个 skill | SOP 根目录；新项目写进 `AGENTS.md` 的流程段 |
| 项目规则 | 技术栈、代码规范、git flow、提交格式 | 项目的 `AGENTS.md` / `CLAUDE.md` |
| 项目规则库 | 架构红线、踩坑、审查标准、文档位置 | 项目的 `docs/rules/` |
| 项目 skill | 某类活怎么做（如接口写法、数据迁移、验证、审查） | 项目的 `.agents/skills/`、`.claude/skills/` |

- 项目规则只能比通用工作流更严，不能更松。
- 老项目：代码怎么写听老项目，开发怎么走听工作流。项目没写的地方，用默认。
- `AGENTS.md` 每次都会读进上下文，所以只放路线、关卡和索引。细节放 `docs/rules/` 和 skill 里，用到再读。

## 2. 高风险清单

碰到任一项，就按 `workflow.md` 的「高风险优先」做：

- 权限：鉴权、角色、权限判断
- 数据迁移：表结构、数据修复
- 资金
- 外部写入：调别的系统写数据、发消息、改对外接口（API、事件、文件格式、命令行参数）
- 删除功能

## 3. 文档放哪

新项目照 `templates/rules/layout.md`，搭项目时复制成 `docs/rules/layout.md`。

老项目：

1. 先找老项目里放这类文件的地方。
2. 有，就放那里。
3. 没有，就照 `templates/rules/layout.md` 建目录。`docs/rules/` 和项目 skill 除外，老项目不建。
4. 这些文件要提交进仓库，跟着 MR 给团队看。
5. 文件内容里不写 SOP、skill 这些字。
6. 查到的位置记进 `./projects/<仓库名>.md`。

### PRD、ADR、spec 的区别

| | PRD | ADR | spec |
|---|---|---|---|
| 回答 | 做什么、为谁 | 为什么这样选 | 怎么做、行为是什么 |
| 范围 | 一个需求 | 一个决定 | 一个功能 |
| 放哪 | 项目外的文档；重大又难的进 `docs/prd/` | `docs/adr/` | `docs/specs/<功能>.md` |
| 寿命 | 需求做完就不改 | 长期留着 | 跟着功能，原地更新 |
| 改了怎么办 | 改原文 | 写新 ADR 取代旧的 | 改原文 |

判断方法：半年后有人问"为什么不用 X"，答案写进 ADR。"它该怎么表现"写进 spec。"别这么写"写进 `docs/rules/`。

## 4. git flow

开新项目时问人选哪种。人不选，默认双主线。

### 双主线（默认）

| 分支 | 从哪拉 | 合到 | 合并方式 |
|---|---|---|---|
| `main` | | | 只放发布过的代码 |
| `develop` | `main` | | 日常开发的汇总 |
| `feature/<issue>-<desc>` | `develop` | `develop` | Squash |
| `release/vX.Y.Z` | `develop` | `main`，再合回 `develop` | Merge commit |
| `hotfix/<issue>-<desc>` | `main` | `main`，再合回 `develop` | Merge commit |

发布：`release/vX.Y.Z` 合进 `main` 后，在 `main` 上打 `vX.Y.Z` Tag。

### 主干开发

| 分支 | 从哪拉 | 合到 | 合并方式 |
|---|---|---|---|
| `main` | | | 随时能发布 |
| `feature/<issue>-<desc>` | `main` | `main` | Squash |
| `hotfix/<issue>-<desc>` | `main` | `main` | Squash |

发布：在 `main` 上打 `vX.Y.Z` Tag。

### 两种都要守的

- `main`（双主线还有 `develop`）设成保护分支：不能直接推，只能走 PR/MR 合并。
- 合并前：CI 全绿，至少一人批准。
- 功能分支合并后删掉。
- 版本号用 `vX.Y.Z`（语义化版本）。
- 提交信息用 Conventional Commits（`feat`、`fix`、`docs`、`refactor`、`test`、`chore`）。

选好的 git flow 写进项目的 `AGENTS.md`。

## 5. 规则库

项目的 `docs/rules/` 放四份：

| 文件 | 放什么 | 谁用 |
|---|---|---|
| `architecture.md` | 架构红线：哪些写法算越界 | 设计、实施、审查 |
| `pitfalls.md` | 踩过的坑：现象、原因、怎么避免 | 实施、审查 |
| `review.md` | 审查标准：每条带编号和严重程度 | 06 审查、人评审 |
| `layout.md` | 文档放哪 | 写任何文档时 |

模板在 `templates/rules/`。

- `AGENTS.md` 里只放这几份的索引，不抄正文。
- 一条规则只写在一处。项目 skill 要用某条规则，写"见 `docs/rules/xxx.md` 的 R-012"。
- 能写成 lint 或测试的规则，就写成 lint 或测试，再从文档里删掉，只留一行"已由 xxx 检查"。
- 新增、删改规则，都要人批。

### 项目 skill

某类活有固定做法，就写成项目 skill，比如接口写法、数据迁移、新页面。

- 放 `.agents/skills/<name>/SKILL.md`，`.claude/skills/` 里放一模一样的一份。CI 比对两份。
- skill 里只写"怎么做"：步骤、命令、模板。规则引用 `docs/rules/`。
- 名字不能跟 `skills.md` 里的通用 skill 重名。
- 04 用 `create-verification-skill` 生成的 `verify-<app>` 也放这里。
- 要按模块派子 agent 审查，就照 `templates/examples/team-review/` 写一个本项目的审查 skill，改名、改成本项目的审查标准。不同项目不共用一个审查 skill。

## 6. 审查标准

06 审查照项目的 `docs/rules/review.md`。老项目用 `./projects/<仓库名>.md` 里写的。

审查意见建议分级：

| 严重程度 | 意思 | 怎么处理 |
|---|---|---|
| 阻断 | 越过红线、出 bug、有安全问题 | 必须修完才能推送 |
| 重要 | 违反规则、少了测试 | 本次修，或开 Issue 记下 |
| 建议 | 写法可以更好 | 人决定改不改 |

每条意见写：文件和行号、哪条规则、证据、怎么改。往 PR/MR 发评论前要人批。

## 7. CI/CD

### CI 必过项

| 阶段 | 检查 | 必过 |
|---|---|---|
| 1 | `AGENTS.md`/`CLAUDE.md` 一致；`.agents/skills/`/`.claude/skills/` 一致 | ✓ |
| 2 | lint、格式 | ✓ |
| 3 | 类型检查 | ✓ |
| 4 | 单元测试 | ✓ |
| 5 | 构建 | ✓ |
| 6 | 新代码覆盖率不低于开发分支 | ✓ |
| 7 | 迁移检查：只有一个 head，能升也能降 | 有数据库时 ✓ |
| 8 | 密钥扫描、依赖漏洞扫描 | ✓ |
| 9 | 端到端测试 | 开项目时问 |

覆盖率不定死百分比，只要求不往下掉。

### 部署

| 部署 | 什么时候 | 谁触发 |
|---|---|---|
| 测试环境 | 合进开发分支 | 自动 |
| 生产环境 | 打 `vX.Y.Z` Tag | 人手动点 |

主干开发没有 `develop`，测试环境改成合进 `main` 时自动部署。

示例在 `templates/ci/`。

## 8. 评审和合并

- 至少一人批准，才能合并。AI 不能点批准，也不能合并。
- 有用户能看到的改动，合并前人自己做真机验收。agent 不管验收。
- 碰到高风险清单，合并前还要负责人确认。
- 被打回：回分支修 → 05 验证 → 06 重审改过的地方 → 推送 → CI → 再请人批。

### 模块负责人（建议）

平台支持的话，用 `CODEOWNERS` 给每个模块指定负责人：

```text
/backend/app/search/    @张三 @李四
/frontend/src/pages/    @王五
*                       @你
```

- 每个模块一个负责人，再加一个备用。
- GitHub：分支保护里打开 "Require review from Code Owners"。GitLab：打开 "Code owner approval"（要付费版）。
- 平台不支持，就不用。只守"至少一人批准"。

## 9. GitHub / GitLab

- 装了 `gh` / `glab`：agent 自己建 Issue、更新进度、开 PR/MR、发行评论。开 PR/MR、发评论前要批。
- 没装：agent 把 Issue、PR/MR 正文写好，人自己贴到网页上。
- 文档全文放仓库，Issue 只放链接和进度。
- 用 Issue 号串起来：分支名带 `<issue>`，PR/MR 里写 `Closes #<issue>`。

## 10. 复盘结果写到哪

08 复盘只在需要时做。人批了以后：

| 去处 | 新项目 | 老项目 |
|---|---|---|
| 能被机器查出来 | 写成 lint 或测试 | 记进笔记，你去提 |
| 项目的坑 | `docs/rules/pitfalls.md` | `./projects/<仓库名>.md` |
| 审查漏掉的 | `docs/rules/review.md` | `./projects/<仓库名>.md` |
| 规则太多 | `no-prose` 删改 `AGENTS.md`、`docs/rules/` | 只记笔记，不改团队文件 |
| 通用工作流的问题 | 提议改 SOP 原本 | 提议改 SOP 原本 |

复盘记录写进 `.agents/retros/YYYY-MM-DD-<主题>.md`。

## 11. 老项目里这些东西怎么用

| 东西 | 老项目里 |
|---|---|
| `docs/rules/` | 不建。审查标准用老项目已有的 |
| 项目 skill | 不往仓库加。用老项目已有的；自己要的（如 `verify-<仓库名>`、审查 skill）放用户目录 |
| 审查评论 | 照常发，发之前你批；不写 skill 的名字 |
| git flow、CI | 听老项目的 |
| 评审、真机验收 | 听老项目的；没有规定，就照本文 |
| 复盘结果 | 记进 `./projects/<仓库名>.md`；值得团队知道的，你去提 |
