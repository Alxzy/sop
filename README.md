# 开发工作流说明书

![AI Coding 日常工作流](images/ai-coding-workflow.png)

这是一套写给 AI agent 执行、由你把关的开发流程。换项目、换 agent 工具都能用。

它分两块：

| | 管什么 | 文件 |
|---|---|---|
| AI Coding 工作流 | 一个改动怎么做：01 到 08、A 到 E | `workflow.md`、`templates/agents-section.md` |
| 工作目录规范 | 项目怎么搭、怎么守 | `workspace.md`，和其余文档 |

## 文件

| 文件 | 给谁 | 内容 |
|---|---|---|
| `README.md` | 你 | 本说明书 |
| `workflow.md` | 都看 | 工作流，照图写 |
| `images/` | 都看 | 工作流图（你放进去） |
| `workspace.md` | 都看 | 规则两层、高风险清单、git flow、规则库、CI、合并、复盘写到哪 |
| `skills.md` | agent | skill 清单、怎么装、装完改什么 |
| `new-project.md` | agent | 新项目怎么搭 |
| `existing-project.md` | 你 | 老项目里怎么带着 agent 走 |
| `templates/agents-section.md` | agent | 新项目 `AGENTS.md` 的流程段；路线表、关卡表的唯一原本 |
| `templates/rules/` | agent | 新项目规则库的四份模板 |
| `templates/ci/` | agent | GitHub、GitLab 的 CI/CD 示例 |
| `templates/issue.md`、`templates/pr.md` | agent | Issue、PR/MR 模板 |
| `templates/prompts.md` | 你 | 一段走完好几步的提示词 |
| `templates/project-notes.md` | 你 | 老项目笔记的模板 |
| `templates/examples/team-review/` | 你 | 审查 skill 的示例，项目要用就复制过去改 |
| `projects/` | 你和 agent | 每个老项目一份笔记，不进仓库 |

## 用法

### 0. 先定 sop 从哪读

以本 README 所在的 `sop/` 为原本，只改这一份。SOP 内部路径（如 `./workflow.md`、`./templates/`、`./projects/`）都相对 SOP 根目录。项目文件（如 `AGENTS.md`、`docs/`）仍相对项目根目录。

| agent 工具 | 怎么读 |
|---|---|
| 能读 SOP 原本 | 直接读，项目里不放任何东西 |
| 只能读项目目录 | 复制一份到项目的 `.sop/`，下面每步都写了怎么做 |

开工时告诉 agent 从项目根目录到 SOP 的相对路径。比如项目和 `sop/` 同级，就说“本次 SOP 根目录是 `../sop/`”。用项目内的副本时，就说“本次 SOP 根目录是 `.sop/`”。

下面的 PowerShell 命令都在项目根目录运行。每次新开终端，先按实际相对位置设置一次 `$sop`，指向原本。下面以同级目录为例。

```powershell
$sop = '..\sop'
```

`.sop/` 只在你本地，用 `.git/info/exclude` 挡住。不写 `.gitignore`，那是团队的文件，会被提交。

### 1. 新项目

1. 建好仓库，`git init` 或 `git clone`。
2. 只能读项目目录时，在项目根目录跑：

```powershell
Copy-Item -Recurse $sop .sop
Remove-Item -Recurse .sop\projects
Add-Content (git rev-parse --git-path info/exclude) ".sop/"
```

3. 查 skill：

```text
照 SOP 根目录下的 ./skills.md 查当前工具的用户目录：缺哪些、有没有冲突。缺的按需装，装完照第 4 节改。冲突的列给我，不要自己删。
```

4. 搭项目：

```text
按 SOP 根目录下的 ./new-project.md 搭这个项目。
```

   它会一题一题问你技术栈和规范。你也可以先写好给它。
5. 看它交上来的结果，批了它才提交。平台上的设置（保护分支等）你自己去设。
6. 用过 `.sop/` 的，搭完删掉。原本还在 `$sop` 指向的目录：

```powershell
Remove-Item -Recurse -Force .sop
```

7. 以后在这个项目里开发，agent 照项目里的 `AGENTS.md` 走，用不到 sop 了。

### 2. 老项目：第一次进

1. 在 `./projects/` 建笔记。仓库名就是 git 仓库文件夹的名字：

```powershell
$repo = Split-Path -Leaf (git rev-parse --show-toplevel)
Copy-Item "$sop\templates\project-notes.md" "$sop\projects\$repo.md"
```

2. 让 agent 先帮你填，你再改。提示词在 `existing-project.md`「第一次进一个老项目」。
3. 照 `existing-project.md` 逐项核对笔记。
4. 查 skill，提示词同新项目第 3 步。
5. 挡住本地草稿：

```powershell
Add-Content (git rev-parse --git-path info/exclude) ".superpowers/"
```

6. 只能读项目目录时，在项目根目录跑，只复制 agent 要读的：

```powershell
$repo = Split-Path -Leaf (git rev-parse --show-toplevel)
New-Item -ItemType Directory -Force .sop\templates, .sop\projects | Out-Null
Copy-Item "$sop\workflow.md", "$sop\skills.md", "$sop\workspace.md" .sop
Copy-Item "$sop\templates\agents-section.md", "$sop\templates\prompts.md" .sop\templates
Copy-Item "$sop\projects\$repo.md" .sop\projects
Add-Content (git rev-parse --git-path info/exclude) ".sop/"
```

   要写审查 skill，再加 `templates\examples\team-review\`。

### 3. 老项目：每次开工

1. 开工先说一句，原文在 `existing-project.md`「每次开工」。
2. 让它复述、报路线，再照 `existing-project.md` 的清单走。
3. 收尾前，对一遍「常见坑」。

老项目的规则文件一个字都不改。提交和 MR 里不露出这套流程。

### 老项目 `.sop/` 里为什么只放这些

| 文件 / 文件夹 | 留 | 理由 |
|---|---|---|
| `workflow.md` | 留 | 01 到 08 怎么走 |
| `templates/agents-section.md` | 留 | 路线表、关卡表只有这一份；老项目只用其中四节 |
| `skills.md` | 留 | skill 原文跟流程冲突时怎么办 |
| `workspace.md` | 留 | 高风险清单、审查分级、复盘写到哪、老项目规矩 |
| `projects/<仓库名>.md` | 留 | 文件位置、审查标准、git flow |
| `templates/prompts.md` | 留 | `workflow.md` 的 03、06 指向它 |
| `templates/examples/team-review/` | 看情况 | 只在要写审查 skill 时留 |
| `images/` | 不留 | 图只给人看 |
| `templates/project-notes.md` | 不留 | 笔记填好就用不上 |
| `existing-project.md`、`README.md` | 不留 | 给你看的，从 SOP 原本读 |
| `new-project.md`、`templates/rules/`、`templates/ci/` | 不留 | 只搭新项目用 |
| `templates/issue.md`、`templates/pr.md` | 不留 | 老项目用自己的模板 |
| 别的项目的笔记 | 不留 | 无关，也不该露出来 |

### 要小心

- `git clean -fdx` 会删掉 `.sop/`。笔记的原本在 `./projects/`，在 `.sop/` 里改了要拷回去。
- SOP 原本更新后，`.sop/` 不会跟着变。重跑上面的复制命令就行。
- worktree 里 `.git` 是个文件，所以上面用 `git rev-parse --git-path info/exclude` 找忽略文件，不写死 `.git\info\exclude`。

## 改这套流程

- 图改了：改 `workflow.md`，路线表、关卡表改 `templates/agents-section.md`。
- 项目怎么搭、怎么守变了：改 `workspace.md` 和对应模板。
- 加减 skill：改 `skills.md`，再改 `workflow.md` 和 `templates/agents-section.md` 里点名的地方。
- 已经搭好的新项目不会自动跟着变。要改，就在那个项目里改它的 `AGENTS.md` 和 `CLAUDE.md`。
