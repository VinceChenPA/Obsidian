> 来源：DSH Web 会话（lead 代理），2026-12-16（Asia/Shanghai）
> 生成：会话中 AI 完整答复整理，技术表述未删改
> 用途：raw 层原始来源（只读）；提纯版见 [[03.Engineering/Common_Area/AI/Git Worktree 概念模型]]

# 会话：Git Worktree 入门与自动化隔离

## Q1：我想要学习一下 Git Worktree。

# Git Worktree 入门

## 核心概念

**同一个 Git 仓库，可以同时挂出多个独立的工作目录。** 这些工作目录共享对象数据库、分支、配置和 hooks，但各自有独立的 `HEAD`、暂存区（index）和文件，因此互不干扰。

三种方式对比：

| 方式 | 特点 |
|---|---|
| 单目录切换分支（`git switch`） | 当前改动必须先用 stash 暂存，或提交后再切换；容易打断手头工作 |
| 多次 `git clone` | 拥有完全独立的仓库，但历史、分支和配置不同步，也比较占空间 |
| **`git worktree`** | 一个仓库，多套工作区——两者的中间态 |

```
repo/.git/objects  ← 共享历史
  ├─ 主工作目录   HEAD=main     独立 index
  └─ worktrees/
       ├─ hotfix  HEAD=hotfix    独立 index
       └─ review  HEAD=detached  独立 index
```

每个工作目录里的 `.git` 其实是一个**文件**（不是目录），内容形如 `gitdir: /path/repo/.git/worktrees/hotfix`。删除工作目录时，不要把它当成普通仓库；只需执行 `git worktree remove` 或 `git worktree prune`。

## 常用命令

| 目的 | 命令 |
|---|---|
| 建新分支并挂到新目录 | `git worktree add -b fix/login ../proj-fix-login` |
| 检出已有分支（当前未被检出） | `git worktree add ../proj-hotfix hotfix` |
| 只看某个提交或远程分支（detached HEAD） | `git worktree add --detach ../proj-review origin/feature` |
| 列出所有工作树 | `git worktree list` |
| 删除工作树 | `git worktree remove ../proj-fix-login`（目录不干净时加 `--force`） |
| 移动工作树 | `git worktree move <old> <new>` |
| 清理残留元数据 | `git worktree prune` |
| 修复移动后的路径 | `git worktree repair` |
| 锁定工作树（可移动介质） | `git worktree lock <path>` |

在 `git worktree add -b` 中，`-b` 后面的分支名是新分支名，前面的 `../...` 是新目录路径。

## 必须记住的规则

1. **同一分支默认只能在一个 worktree 中检出**，否则会报 `fatal: 'main' is already used by worktree at ...`。这是防止两个目录同时修改同一分支的保护机制。
2. `git worktree remove` **不删分支**，分支需要另行删除：`git branch -d <name>`。
3. 如果直接执行 `rm -rf` 删除目录，Git 的元数据会残留；之后要执行 `git worktree prune` 清理。
4. 直接 `git worktree add ../x origin/feature` 得到的是 **detached HEAD**（已实测 Git 2.47）。需要本地分支并跟踪远程分支时，使用：`git worktree add --track -b feature ../x origin/feature`。
5. **主工作树不能用 `git worktree remove` 删除**。
6. 共享与独立：对象库、分支 refs、config、hooks、stash 是共享的；**文件、index、HEAD 是独立的**。因此，stash 是全局的，切换工作目录时，不要以为每个工作目录都有各自的 stash。
7. **submodule 不会自动在新工作树中初始化**。进入新目录后要手动执行 `git submodule update --init --recursive`（已实测：新目录里的子模块目录是空的）。
8. 在执行 `git worktree add` 时，如果路径已经存在，命令会失败；如果 `add` 时指定的新分支已经存在，命令也会失败并给出提示。

## 典型场景

- 正在改 feature 时，要紧急修复 main 上的 bug：另开一个 worktree 修复，无需 stash。
- 同时打开两个编辑器窗口对比两个分支，或并行运行两套测试与构建。
- 代码审查：用 detached HEAD 直接查看某个提交或 PR 分支。
- **自动化与 Agent 隔离**：给每个任务一个独立的 worktree，任务失败后直接丢弃，不污染当前工作区（这也是各种 loop 与 agent 工具的常用做法）。

不适合的场景：只是几分钟的简单切换，用 stash 就够；需要完全独立的配置或仓库，用 clone。

## 动手练习

我已在 `/tmp/git-worktree-lab` 搭好一个可以直接玩的示例：

```
/tmp/git-worktree-lab/demo        4ec5416 [main]
/tmp/git-worktree-lab/demo-login  90bb2cb [feature/login]
```

可以试试：

```bash
cd /tmp/git-worktree-lab/demo
git worktree list

# 两个目录各改各的
echo "from main"  >> README.md
echo "from login" >> ../demo-login/README.md
git status --short
git -C ../demo-login status --short

# 重复检出 main，预期报错
git worktree add ../demo-dup main

# 删除工作树（分支仍在）
git worktree remove ../demo-login
git branch --list 'feature/login'

# 练完清理
rm -rf /tmp/git-worktree-lab
```

想继续的话，我可以带你：① 用这个示例做一轮练习并逐题点评；② 讲 `bare repo + worktree` 的服务器布局（多分支并行、发布目录）；③ 自动化或 agent 场景下的 worktree 隔离套路。

## Q2：3（继续上一轮第 3 项：自动化 / Agent 场景的 worktree 隔离）

# 自动化 / Agent 🕹场景的 Worktree 隔离方案

核心原则：**把每个工作树看作一次性资源**。Agent 只在指定目录里工作，不关心 Git 生命周期；创建、审查和清理由编排脚本负责。

## 1. 推荐布局

```
central.git/           ← 裸仓库（bare），只做共享对象库
work/
  task-a/              ← worktree，分支 agent/task-a
  task-b/              ← worktree，分支 agent/task-b
  task-c/              ← 失败任务可暂时留着检查
  task-c.patch         ← 未提交改动的证据
```

- 用 bare 仓库时，所有带工作目录的检出都是 linked worktree，适合服务器和自动化场景；普通主仓库加同级目录也可以。
- 工作树放在主工作目录之外（推荐同级目录），避免被其它仓库的 `git status` 当未跟踪文件；放在里面则要确保被 `.gitignore` 忽略。
- **同一个任务 = 独立目录 + 独立分支 + 唯一 ID**。"attempt 2" 可以用新 ID 或 `task-a.2`，不要两个进程共用一个分支。

## 2. 编排生命周期

| 阶段 | 动作 |
|---|---|
| 准备 | `git fetch --prune origin`、`git worktree prune` |
| 创建 | `git worktree add -b agent/<id> <dir> origin/main` |
| 注入 | 新工作树**没有未跟踪文件**：`.env`、密钥、本地配置要单独放进去 |
| 运行 | 工作目录设为 `<dir>`，加超时（`timeout -k 10s 30m ...`） |
| 留证 | `git add -A && git diff --cached --binary > <id>.patch` |
| 成功 | 提交 → `push -u origin agent/<id>` → PR/评审 |
| 失败 | 保留补丁和 diff，供排查；决定丢弃时再 force remove |
| 收尾 | `worktree remove` → `branch -d` → 可选删远程分支 |

`git worktree list --porcelain` 是给脚本解析用的稳定输出（`worktree` / `branch` / `detached` / `locked` / `prunable`），不要解析人看的列表。

## 3. 已验证的脚本骨架

我在 `/tmp` 里实际跑通了成功、失败两条路径。关键逻辑如下：

```bash
#!/usr/bin/env bash
# 用法: AGENT_CMD="你的命令" ./wt-task.sh <task-id>
set -euo pipefail

REPO=${REPO:-/srv/repo.git}          # 改成你的裸仓库/主仓库
WORK_ROOT=${WORK_ROOT:-/srv/work}
BASE_REF=${BASE_REF:-origin/main}
TASK_ID=${1:?usage: wt-task.sh <task-id>}
BRANCH="agent/${TASK_ID}"
WT="${WORK_ROOT}/${TASK_ID}"
PATCH="${WORK_ROOT}/${TASK_ID}.patch"

mkdir -p "$WORK_ROOT"
git -C "$REPO" fetch --prune origin
git -C "$REPO" worktree prune

# 同名目录/分支已存在就拒绝：防止并发任务共享分支
if git -C "$REPO" worktree list --porcelain | grep -Fxq "worktree $WT"; then
  echo "worktree already exists: $WT" >&2; exit 1
fi
if git -C "$REPO" show-ref --verify --quiet "refs/heads/$BRANCH"; then
  echo "branch already exists: $BRANCH" >&2; exit 1
fi

git -C "$REPO" worktree add -b "$BRANCH" "$WT" "$BASE_REF"

# 注入未跟踪文件（示例）
# install -m 600 /srv/secrets/.env "$WT/.env"

set +e
( cd "$WT" && timeout -k 10s 30m bash -c "${AGENT_CMD:?set AGENT_CMD}" )
rc=$?
set -e

# 无论成败先留证：暂存并导出改动（含未跟踪文件）
git -C "$WT" add -A
if ! git -C "$WT" diff --cached --quiet; then
  git -C "$WT" diff --cached --binary > "$PATCH"
fi

if [ "$rc" -ne 0 ]; then
  echo "agent failed (rc=$rc); worktree kept: $WT; patch: $PATCH" >&2
  exit "$rc"
fi

if ! git -C "$WT" diff --cached --quiet; then
  git -C "$WT" commit -m "agent: ${TASK_ID}"
fi
git -C "$WT" push -u origin "$BRANCH"
```

收尾不是脚本自动做的，通常单独安排一步（等 PR 合并或被拒绝之后）：

```bash
git -C "$REPO" worktree remove "$WT"
git -C "$REPO" branch -d "agent/$TASK_ID"
git -C "$REPO" push origin --delete "agent/$TASK_ID"   # 如需清理远程
```

## 4. 在自动化场景中要考虑的隔离问题

- **分支唯一性**：同一分支任何时刻只能被一个 worktree 检出。并发任务必须用不同分支；失败重试先清理旧工作树，或换 attempt 编号。
- **基线要新**：先 `fetch`，从 `origin/main` 创建，不要用本地陈旧 `main`。
- **未跟踪文件不会复制**：`.env`、证书、本地配置都要显式注入（并注意权限）。worktree 只隔离工作区，**不隔离密钥**。
- **共享部分**：对象库、refs（分支和 tag）、config、hooks、stash 都是共享的。因此 Git hooks 和 Git 配置改动会影响所有工作树。
- **生命周期操作归编排器**：不要让 agent 自己运行 `worktree remove/prune` 或 `gc`；它清理不到自己的工作树，还可能删掉其它任务的 metadata。
- **超时与残留进程**：用 `timeout`，最好连进程组一起终止；崩溃后 `worktree prune` 可以清掉目录已消失的条目。
- **依赖与缓存**：`node_modules`、构建产物每个工作树一份，磁盘会变大；共享缓存要确认不会相互干扰。并行跑服务时还要注意端口冲突。
- **Force remove 会丢数据**：先导出 patch 或 diff 再 force；脚本里先留证的操作就是为这个场景准备的。
- **不是安全沙箱**：同一 OS 用户、同一凭据、同一网络。运行不可信代码需要容器或 VM。
- **Submodule**：新 worktree 里需要手动 `git submodule update --init --recursive`。

和具体 runner 的衔接很简单：**把工作目录设成 worktree 路径**。opencode 用 `opencode run --dir "$WT"`；DSH 可以把 subagent 的 `cwd` 或新会话 workspace 指到该目录。注意 DSH 会话的文件沙箱只允许写自己的 workspace，工作树路径要在可写范围内。

## 5. 可以直接玩的实验环境

我留了一套跑过的环境：

- `/tmp/wt-auto/central.git`（bare）
- `/tmp/wt-auto/work/task-a`、`task-b`：成功任务
- `/tmp/wt-auto/work/task-c`：失败任务，有未提交改动，补丁在 `/tmp/wt-auto/work/task-c.patch`
- `/tmp/wt-task.sh`：上面那套脚本（默认路径指向这个实验环境）

```bash
# 观察
git -C /tmp/wt-auto/central.git worktree list
git -C /tmp/wt-auto/work/task-c status --short
cat /tmp/wt-auto/work/task-c.patch

# 丢弃失败任务
git -C /tmp/wt-auto/central.git worktree remove --force /tmp/wt-auto/work/task-c
git -C /tmp/wt-auto/central.git branch -D agent/task-c

# 跑一个新任务
AGENT_CMD='echo test > test.txt' BASE_REF=main /tmp/wt-task.sh task-d

# 清理新任务（脚本已推送分支，需删远程）
git -C /tmp/wt-auto/central.git worktree remove /tmp/wt-auto/work/task-d
git -C /tmp/wt-auto/central.git branch -D agent/task-d
git -C /tmp/wt-auto/central.git push origin --delete agent/task-d

# 全部清理
rm -rf /tmp/wt-auto /tmp/wt-task.sh
```

最后记住：**worktree 只负责解决"目录互相踩"；分支状态、密钥、运行环境、安全边界仍要靠编排逻辑保证。**

需要的话，我可以把这套流程改成你真实仓库能用的 runner（普通仓库 `main` + `.worktrees/` 或 bare 布局），或写成 `oc_ws/scripts/` 下的正式脚本并接入 opencode / DSH。
