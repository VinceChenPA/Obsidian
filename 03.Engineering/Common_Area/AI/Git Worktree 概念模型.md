---
created: 2026-12-09
updated: 2026-12-17
tags:
  - type/note
  - engineering/git
  - ai-agent
  - loop-engineering
status: done
source: 98.Raw/2026-12-09-git-worktree-概念与应用.md
---

# Git Worktree 概念模型

> 一句话：**同一仓库的第二（第 N）个检出视图——共享一份历史与对象库，独占一份工作区状态（分支 / 索引 / 未提交改动）。**

git 2.5（2015）起内建，前身是 `contrib/worktree/git-new-workdir`。它把「仓库状态」与「工作区状态」解耦：前者一份，后者可多份。

> 补充来源（2026-12-17 抓取）：知乎专栏 misterz《重新认识10年未被重视的Git原生功能：Git Worktree》，原文见 [[98.Raw/2026-12-17-zhihu-git-worktree|zhihu 原文]]。该文与本文重叠处一致；增量内容与一处需纠正的表述见下文「知乎文章的视角」。

> 补充来源（2026-12-17）：知乎专栏 koala《多AI一起写代码就乱？Git Worktree才是 AI Coding 的正确打开方式》，原文见 [[98.Raw/2026-12-17-zhihu-git-worktree-ai-coding|raw]]；平台层增量见下文「AI Coding 平台视角」。

## 共享与独立的边界（决定一切行为）

| 归属 | 内容 | 推论 |
|---|---|---|
| **共享**（common dir） | `objects/`、`refs/`、`config`、`hooks/`、`FETCH_HEAD` | `fetch`/`push`/`gc`/改 config 在所有 worktree 立即生效；`core.*` 无法按 worktree 分 |
| **独立**（每 worktree） | `HEAD`、`index`、`ORIG_HEAD`、`logs/HEAD`（reflog） | 未提交改动互不可见；同一分支不能两处检出 |

主 worktree 的 `.git` 是目录；附属 worktree 的 `.git` 是 4 KB 指针文件（`gitdir: <repo>/.git/worktrees/<name>`）。附属 worktree 的元数据放在 `<repo>/.git/worktrees/<name>/` 下，含 `HEAD`、`index`、`gitdir`、`commondir`。

实测（git 2.47.3）：

| | 主 worktree | 附属 worktree |
|---|---|---|
| `git rev-parse --git-dir` | `.git` | `…/.git/worktrees/<name>` |
| `git rev-parse --git-common-dir` | `.git` | `…/.git` |
| `--show-toplevel` | 仓库根 | worktree 自己的目录 |

## 三组概念：branch / worktree / clone

| | 隔离什么 | 共享什么 | 跨机器 |
|---|---|---|---|
| **branch** | 提交指针 | 工作区、索引 | ✅ |
| **worktree** | 工作区、索引、HEAD | 对象库、refs、config | ❌ 同机同仓库 |
| **clone** | 全部 | 仅通过远端 | ✅ |

- `branch` 是逻辑概念，`worktree` 是物理概念 → worktree 会**占用分支**。
- worktree 之间是**文件系统隔离，不是安全隔离**：两边进程仍能互读写对方目录。

## 三条不变量（违反即报错或丢数据）

1. **同一分支只能被一个 worktree 检出**。第二次检出报 `already used by worktree at …`；`--force` 可强占，代价是两边索引互相覆盖。
2. **清理是仓库级动作**。`prune` 回收全部失效登记；`remove -f` 无差别丢改动。
3. **删除必须用 `git worktree remove`**。直接 `rm -rf` 会留幽灵登记（`git status` 报错、`list` 出现失效条目），补救要 `git worktree prune`。

## 应用决策：什么时候用

| 场景 | 结论 | 替代方案 |
|---|---|---|
| 多个 agent 并行**写**同一仓库 | ✅ 各一 worktree | 无（这是唯一物理隔离手段） |
| 只读任务（检索、问答） | ❌ 无收益 | 直接跑 |
| 大重构验证后再合并 | ✅ 主库全程干净 | 分支 + stash（易丢改动） |
| 跨机器 / 跨 OS / 跨 harness 长期副本 | ❌ | clone（如 Obsidian 三副本模型） |
| 多副本同时改同一分支 | ❌ | clone（worktree 会撞分支） |
| 需要独立 `core.*` / hooks 配置 | ❌ | clone |

**在 dsh_ws 的判定**：`Obsidian/` 三副本要跨 Windows/Linux、跨客户端，必须 clone；worktree 只适合「同机并行改、验证后合并」的临时任务。注意 `AGENTS.md` 规定「只写当前会话所在的那一份」，用 worktree 等于造第四份 → **先改库规则再用**。

## 配方（可直接抄）

```bash
cd /home/vince/work/dsh_ws/Obsidian
git pull --ff-only
git worktree add ../wt-refactor -b chore/link-pass     # 新分支 + 检出
#   → agent 只在 ../wt-refactor 里工作
git -C ../wt-refactor commit -am "..." && git -C ../wt-refactor push
git merge chore/link-pass
git worktree remove ../wt-refactor
git branch -d chore/link-pass
```

其他常用形态：

```bash
git worktree add ../wt-fix bugfix/login      # 检出已存在分支
git worktree add --detach ../wt-look d09aeab # 临时看提交，不占分支
git worktree list                            # 全部 worktree
git worktree prune                           # 清理失效登记
git worktree lock ../wt-long                 # 防误删（可移动介质）
git worktree unlock ../wt-long               # 解除锁定
git worktree move ../wt-old ../wt-new        # 移动工作树并更新链接
git worktree repair [<path>...]              # 手动移动/删除后修复链接
```

## 环境坑（个人主机 Debian 13，2026-12-09 实测）

| 坑 | 现象 | 规避 |
|---|---|---|
| `/tmp` 是一次性沙箱 | worktree 建在 `/tmp` 下，下条命令目录消失，但 `.git/worktrees/` 登记残留 | 放 `~/work/` 或工作区内；残留用 `prune` |
| 写入边界 | 落点须在当前 workspace 可写范围；`add` 还要写 `.git/worktrees/` | 仓库元数据只读时 `add` 直接失败 |
| 无原生支持 | `dsh worktree` 被当 profile 名；opencode 无 `--worktree`（那是 Claude Code 的 `--worktree` / `isolation: worktree`） | 手敲 git 命令 |
| 同分支互斥 | 三副本若都用 worktree 指向同一分支会互撞 | 副本场景用 clone |

> **2026-12-17 核实更新**：上表「无原生支持」一行已被当前版本取代——opencode V2 已内建 worktree（CLI / GUI / SDK），DSH 0.2.2-rc.3 也有官方实验 forge bundle（默认未启用）；V1 仍无原生 worktree 管理。详见下文〈opencode 与 DSH 的 worktree 集成〉。

## 自动化 / Agent 任务隔离（2026-12-16 会话）

来源：[[98.Raw/2026-12-16-git-worktree-自动化隔离|会话原始答复（2026-12-16）]]。核心原则：**worktree 是一次性资源，生命周期归编排器；agent 只在自己目录里干活。**

**布局**：工作树放主工作目录之外的**持久**目录（不要 `/tmp`，见上节〈环境坑〉）。裸仓库只做共享对象库：

```
repo.git/          # bare：共享对象库；普通主仓库亦可
work/
  task-a/          # 分支 agent/task-a
  task-a.patch     # 失败时留的证据
```

**生命周期**：

| 阶段 | 动作 |
|---|---|
| 准备 | `git fetch --prune origin`、`git worktree prune` |
| 创建 | `git worktree add -b agent/<id> <dir> origin/main` |
| 注入 | 新工作树不含未跟踪文件：`.env` / 密钥 / 本地配置要显式放进去 |
| 运行 | `( cd "$WT" && timeout -k 10s 30m bash -c "$AGENT_CMD" )`，记录退出码 |
| 留证 | `git add -A && git diff --cached --binary > <id>.patch` |
| 成功 | 提交 → `git push -u origin agent/<id>` → PR / 评审 |
| 失败 | 保留 worktree + patch 排查；决定丢弃再 `worktree remove --force` |
| 收尾 | `worktree remove` → `branch -d` → 可选 `push origin --delete` |

**可抄骨架**（Linux/bash 示例；成功 / 失败路径均实测；正式用需补「同名 worktree / 分支已存在」守卫）：

```bash
set -euo pipefail
TASK_ID=task-a; BRANCH="agent/$TASK_ID"; WT="/path/to/work/$TASK_ID"
git -C /path/to/repo.git fetch --prune origin
git -C /path/to/repo.git worktree prune
git -C /path/to/repo.git worktree add -b "$BRANCH" "$WT" origin/main

# 先注入 .env 等未跟踪文件，再运行 agent
set +e
( cd "$WT" && timeout -k 10s 30m bash -c "$AGENT_CMD" )
rc=$?
set -e

git -C "$WT" add -A
git -C "$WT" diff --cached --quiet || \
  git -C "$WT" diff --cached --binary > "/path/to/work/$TASK_ID.patch"
[ "$rc" -eq 0 ] || { echo "failed; worktree kept"; exit "$rc"; }
git -C "$WT" diff --cached --quiet || git -C "$WT" commit -m "agent: $TASK_ID"
git -C "$WT" push -u origin "$BRANCH"
```

**隔离要处理的细节**：

- **分支唯一**：一个任务一个分支 / attempt；重试先清理旧 worktree 或换 attempt 后缀。同名目录与分支要拒绝，避免并发任务共用分支。
- **基线要新**：先 fetch，从 `origin/main` 建，不用本地陈旧 `main`。
- **未跟踪文件不复制**：`.env`、证书、本地配置要注入；worktree 不隔离密钥。
- **共享的是整套策略面**：objects / refs / config / hooks / stash 共享；hooks 或 config 改动全库生效；agent 不应自行 `prune` / `gc` / `remove`。
- **机器解析**：用 `git worktree list --porcelain`，不要解析人看的列表输出。
- **超时与孤儿**：用 `timeout`，崩溃后用 `prune`；残留进程需杀进程组。
- **依赖与端口**：`node_modules` 与构建缓存每树一份（注意磁盘增长）；并行跑服务时注意端口冲突。
- **force remove 会丢改动**：先留 patch 再 force。
- **submodule**：新树中手动 `git submodule update --init --recursive`。
- **不是安全沙箱**：同用户、同凭据、同网络；不可信代码需容器 / VM。
- **对接 runner**：把工作目录设为 worktree 路径（2026-12-16 记录：opencode 用 `--dir`；DSH 把 subagent 的 `cwd` 或会话 workspace 指过去。**2026-12-17 更正**：`--dir` 是 opencode V1 的写法，V2 已用 `run --worktree` 或直接进入 worktree 后运行；DSH 的 forge / headless 用法见下文〈opencode 与 DSH 的 worktree 集成〉）。

## AI Coding 平台视角（2026-12-17 知乎 koala）

来源：koala《多AI一起写代码就乱？Git Worktree才是 AI Coding 的正确打开方式》，原文见 [[98.Raw/2026-12-17-zhihu-git-worktree-ai-coding|raw]]。与上文一致的不再重复，增量如下：

- **追踪关系**：`一个任务 → 一个分支 → 一个 worktree → 一组变更 → 一个 MR/PR`。平台持久化 `taskId → repository → branch → worktreePath → baseCommit`，用于恢复会话、生成 diff、继续执行与清理。
- **执行器硬校验**：显式传绝对路径 cwd，不依赖终端当前目录；启动前核对 `realpath(cwd) == registeredWorktreePath`、当前分支 == 期望分支、`HEAD` 与 `baseCommit` 相符，不符立即停止。
- **写范围**：允许写入的根限制在 worktree 内，越界拒绝或人工批准；只在 prompt 里写「不要修改其他目录」不构成安全边界。
- **同目录验证**：修改、格式化、测试、diff、提交都在同一个 worktree 完成，避免「A 改、B 测」的伪成功。
- **清理条件**：改动已提交并推送、MR/PR 已创建或任务明确放弃、worktree 无未提交文件、用户确认不再恢复现场——全部满足才自动 remove。
- **Git 状态**：不会拿主目录与 worktree 逐文件比较；各 worktree 用自己的 index / HEAD 计算 status / diff。
- **不隔离运行环境**：端口、数据库、容器名、缓存目录、外部服务都需另行分配；工具链还要检查写死绝对路径的脚本、只读主目录配置的构建工具、扫描全目录的 IDE / 监听器、假设 `.git` 是目录的旧工具。
- **适用清单**：人与 AI 同时工作、多 Agent 并行、长重构 / 迁移、主目录有未提交修改、同时试多个方案、高风险自动修复；不必：只读代码、单人单任务小改、目录干净且不并行、工具链不兼容、磁盘紧张。
- **安全边界**：worktree 不是沙箱；需要允许路径、文件系统 / 容器沙箱、命令审批、网络与凭据控制、操作日志与 diff 审查，而不是仅靠 prompt。

## opencode 与 DSH 的 worktree 集成（2026-12-17 会话）

来源：[[98.Raw/2026-12-17-opencode-dsh-worktree|会话原始答复（2026-12-17）]]。本机环境（阿里云 2C/1.6G，2026-12-17 实测）：opencode v2.4.5、DSH 0.2.2-rc.3、系统 V1 1.14.50。

### opencode

| 版本 | 原生 worktree | 用法 |
|---|---|---|
| **V1**（1.14.50） | ❌ 无 worktree 管理 | 手工 `git worktree add` 后 `opencode <dir>`（TUI）或 `opencode run --dir <dir> "..."`；`context.worktree` 只是工作树根路径，不是管理功能 |
| **V2**（2.4.5） | ✅ | `opencode run --worktree[=name] "..."`（v2.2.6+）；Desktop 新会话可选 worktree（`Ctrl+Alt+O` / `Ctrl+Alt+B`）；SDK `worktree.create/refresh/remove`；插件可用 `ctx.worktree.transform` |

- V2 落点：`worktree.directory`（相对 canonical checkout；默认服务数据目录 `worktree/<projectID 前 6 位>`）。
- V2 `run --help` 无 `--dir`；进入 worktree 后直接运行，或 TUI 用 `opencode <directory>`。
- V1 想自动建 / 列 / 删 worktree 需第三方插件（如 `opencode-gitwt`，要求 V1 1.19.3+；非原生）。

### DSH

本机 web profile 只有 `dsh-base` / `dsh-web-app`，**forge 未启用**。

**A. Web/Desktop：启用官方「变更请求与工作树」bundle**

- 新会话有「工作树」选项；默认 `<checkout>/.agents/worktrees/`，分支 `dsh-<Session id 前 8 位>-<4 位 hex>`；Session cwd 切进 worktree。
- 模型工具 `create_worktree({ name?, from? })`：返回 `path` / `branch` / `baseCommit` / `repositoryRoot` 并切换 cwd；离开用 `working_directory({ cd })`。
- 归档清理：只回收自己创建的、干净且无引用的 worktree；分支与提交保留；插件页可设「归档时不删除工作树」。
- 限制：项目本身是 linked worktree 时该选项不可用；`workspace-write` 下 checkout 与 Git common dir 必须在可写根内。

**B. headless / 外部 worktree**

```bash
git worktree add -b agent/fix-123 ../wt-fix-123 origin/main
cd ../wt-fix-123
git_dir=$(git rev-parse --path-format=absolute --git-common-dir)
dsh headless --permission-mode workspace-write \
  --add-dir "$git_dir" --json - < task.txt > run.jsonl
```

- `--add-dir "$git_dir"` 是共享 Git 元数据写权限，不授予父 checkout 的源文件；仅可信任务使用。
- 读 `run.jsonl` 的 `sessionId`，用 `--session-id` 在同一 worktree 续跑，同样带 `--add-dir`。
- DSH 写边界固定为会话 workspace，`cd` 不扩大；手工 worktree 要么建在 workspace 内，要么以它作为会话 workspace / headless cwd。

### 两个工具一起用

- 同一 worktree 同时只留一个写入者；并行任务各用 worktree 与分支。
- 归属各自管理：DSH 归档只清理它创建的 worktree，opencode 只认自己的记录；交接后清理手工 `git worktree remove`。
- 共享 `.git` 的不变量不变；未跟踪 `.env`、依赖、端口、数据库不随 worktree 隔离。

## 与 Loop Engineering 的关系

Addy Osmani 五件套中的 **Worktrees** 指的就是本命令：让并行 agent 的检出物理隔离（"One agent's edits literally can not touch the other one's checkout"）。maker/checker 分工时，checker 在独立 worktree 里读代码，maker 的未提交改动不会污染判断。详见 [[03.Engineering/Common_Area/AI/Loop-Engineering-Opencode-Research|Loop Engineering with opencode §7.2]]。

## 知乎文章的视角（2026-12-17 补齐）

来源：misterz《重新认识10年未被重视的Git原生功能：Git Worktree》（原文见 [[98.Raw/2026-12-17-zhihu-git-worktree|raw]]）。增量要点：

- **为什么现在火**：worktree 2015 年随 Git 2.5 内建，此前主流是「单一项目、单一分支、单一任务」的串行工作流；AI 编程（尤其 Claude Code Worktree）带来大量并行任务，才把它带火。作者由 Claude Code Worktree 入门，并指出其仍有使用限制，需原生 git worktree 配合（Claude Code 侧见 [[03.Engineering/Common_Area/AI/Claude Code|Claude Code]]）。
- **优势**：真正的并行开发；消除切分支时 stash / 提交未完成代码的环境切换成本。
- **限制**：单一分支锁定（同分支不能两处检出）；额外磁盘占用；管理成本上升。
- **目录结构**：附属 worktree 的 `.git` 是指针文件，内容形如 `gitdir: <主库>/.git/worktrees/<name>`；登记信息位于 `<主库>/.git/worktrees/`。

> **纠正（2026-12-17 另一副本实测，机器未注明）**：文章称 worktree 会复制「未被 `.gitignore` 忽略的文件」，这不准确。实测 `git worktree add` 只检出目标分支提交中**已跟踪**的文件；主工作区的**未跟踪文件（即使未被 `.gitignore` 忽略）不会复制**，被忽略的文件更不会。worktree 不携带主工作区的未提交改动。

## 来源

- [[98.Raw/2026-12-09-git-worktree-概念与应用|会话原始答复（2026-12-09）]]
- [[98.Raw/2026-12-16-git-worktree-自动化隔离|会话原始答复（2026-12-16，自动化 / Agent 隔离）]]
- [[98.Raw/2026-12-17-opencode-dsh-worktree|会话原始答复（2026-12-17，opencode / DSH worktree 集成）]]
- [[98.Raw/2026-12-17-zhihu-git-worktree|知乎专栏《重新认识10年未被重视的Git原生功能：Git Worktree》（misterz，2026-12-17 抓取）]]
- [[98.Raw/2026-12-17-zhihu-git-worktree-ai-coding|知乎专栏《多AI一起写代码就乱？Git Worktree才是 AI Coding 的正确打开方式》（koala，2026-12-17 抓取）]]

## 相关笔记

- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering（循环工程）— 概念速览]]
- [[03.Engineering/Common_Area/AI/Loop-Engineering-Opencode-Research|Loop Engineering with opencode — 一手来源研究报告]]
- [[03.Engineering/Common_Area/AI/Claude Code|Claude Code — `--worktree` / `isolation: worktree` 对照]]
- [[03.Engineering/Common_Area/AI/Orca-多Agent工作台|Orca 多 Agent 工作台 — 把 worktree 产品化：每任务一个工作区 + Bot 托管]]
- [[03.Engineering/Common_Area/git/git tips|Git Tips]]
- [[03.Engineering/Common_Area/git/git commit message specification|Commit Message 规范]]
