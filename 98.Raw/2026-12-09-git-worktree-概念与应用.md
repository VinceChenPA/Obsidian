> 来源：DSH Web 会话（lead 代理），2026-12-09 12:30–13:15（Asia/Shanghai）
> 生成：会话中 AI 完整答复整理，技术表述未删改
> 用途：raw 层原始来源（只读）；提纯版见 [[03.Engineering/Common_Area/AI/Git Worktree 概念模型]]

# 会话：Git worktree 的概念与在 dsh_ws 的应用

## Q1：worktree 怎样应用？

直接答：指 **git worktree**，因为在你知识库里 "Worktrees" 是 Loop Engineering 五件套之一（并行 agent 隔离）。我在你的 `Obsidian` 仓库上实测了一遍。

### 它是什么

`git worktree` 让**同一个 `.git` 对象库**对应多个检出目录，每个目录各挂一个独立分支。不是 clone——不复制历史、不产生第二个远端。

实测结果（在当前 Obsidian 仓库）：

| 检查项 | 结果 |
|---|---|
| 新目录内容 | 完整，125 篇 md 都在 |
| `.git` | **4 KB 的指针文件**（`gitdir: .../.git/worktrees/wt-demo`），不是目录 |
| 在 worktree 里改 `Home.md` | `git status` 显示 `M Home.md`，**主副本完全无变化** |
| 分支 | 各自独立（如 `demo/check`），提交历史共享 |
| 同一分支两处检出 | ❌ 实测被拒：`'demo/check' 已经被工作区 ... 使用` |

### 基本用法

```bash
# 建新分支 + 新 worktree（最常用）
git worktree add ../wt-feature -b feat/xxx

# 检出已存在的分支
git worktree add ../wt-fix bugfix/login

# 临时看某个提交，不占分支
git worktree add --detach ../wt-look d09aeab

git worktree list          # 看当前所有 worktree
git worktree remove ../wt-feature   # 删除（目录必须干净）
git worktree prune         # 清理失效登记（目录被 rm 掉后必做）
```

### 在你的环境里，能用在哪

**适合用**：

1. **并行写代码时隔离**。多个 agent 改同一个仓库时，各自一个 worktree，A 的编辑物理上碰不到 B 的检出（Addy Osmani 的原话）。前提是**有写操作**；只读任务用了纯属浪费。
2. **仓库级大重构前后对比**。比如批量改 Obsidian 的 wikilink：在 worktree 里改并验证，主库全程干净，验证通过再 merge。

**不适合用**（这里容易误判）：

| 场景 | 为什么 worktree 不行 | 你现在的做法 |
|---|---|---|
| Obsidian 三副本同步 | worktree 必须**同机、同仓库**；你的三份是跨 Windows/Linux、跨客户端 | ✅ 三份克隆，正确 |
| 三个副本同时写 master | worktree 共享分支命名空间，同一分支不能两处检出，反而更容易冲突 | ✅ clone 各自 master |
| 多 harness 版本长期隔离 | worktree 共享 refs 与配置，且 DSH 写入边界按目录算 | ✅ clone |

**会冲突的地方（要小心）**：`AGENTS.md` 规定「只写当前会话所在的那一份」，worktree 等于造出第四份。想用就必须先改库规则，否则你自己就违反了契约。

### 你这个环境的四个实际问题

1. **`/tmp` 是一次性沙箱**。我一开始把 worktree 建在 `/tmp/opencode/` 下，下一条命令目录就没了，但 `.git/worktrees/wt1` 登记还在，只能 `git worktree prune` 清掉。**worktree 不要放 `/tmp`**，放 `~/work/` 下或工作区内。
2. **落点必须在写入边界内**。当前边界是 `/home/vince/work/dsh_ws`；`git worktree add` 还要写 `.git/worktrees/`，仓库元数据若只读就会直接失败。
3. **DSH 和 opencode 都没有 worktree 原语**。`dsh worktree` 会被当成 profile 名；`--worktree` 和 `isolation: worktree` 是 Claude Code 的。要用就只能自己敲 git 命令。
4. **删要用 `git worktree remove`**，直接 `rm -rf` 会留失效登记，之后 `git status` 报错、`list` 出现幽灵条目。

### 一个可以直接抄的配方

```bash
cd /home/vince/work/dsh_ws/Obsidian
git pull --ff-only                      # 库规则：先同步
git worktree add ../wt-refactor -b chore/link-pass
#   → agent 只在 ../wt-refactor 里干活
cd ../wt-refactor && ...认领/改动/验证...
git commit && git push                  # 推到远端
cd /home/vince/work/dsh_ws/Obsidian
git merge chore/link-pass               # 或走 PR
git worktree remove ../wt-refactor
git branch -d chore/link-pass
```

实测后仓库已还原干净（`git worktree list` 只剩主目录，`demo/*` 分支已删）。

---

## Q2：介绍一下 Git worktree 的概念

上一轮答的是「怎么用」，这次讲清它的**概念模型**为什么长这样。用刚才实测的内部结构佐证。

### 一句话定义

> **worktree 是同一个 git 仓库的第二个（或第 N 个）"检出视图"：共享同一份历史与对象库，独占一份工作区状态（哪个分支、索引、未提交改动）。**

类比：**一个数据库 + 多个连接会话**。数据一份，每个会话有自己的游标和事务。

### 它解决的问题：git 的"单工作区"假设

在 git 2.5（2015）之前，git 概念上假设**一个仓库只有一个工作区**：

- 想同时看 main 和另一个分支 → 只能 `clone` 第二份（对象库整个重复，几十 MB 起）
- 或者 `stash` → `checkout` → 看完再切回（打断工作、容易丢改动）
- 或者 `git archive` 导出（没有 .git，不能提交）

`git worktree` 在 2015 年成为内建（前身是 `contrib/worktree/git-new-workdir` 脚本）。它把「**仓库状态**」和「**工作区状态**」拆开：前者一份，后者可以多份。

### 内部结构（实测）

```
Obsidian/                       ← 主 worktree（primary）
├── .git/                       ← 真正的仓库目录（common dir）
│   ├── objects/  refs/  config  hooks/     ← 共享
│   ├── index                              ← 主 worktree 自己的
│   └── worktrees/wt-intro/     ← 每个附属 worktree 一项
│       ├── HEAD   index   ORIG_HEAD  logs/  ← 附属 worktree 自己的
│       ├── gitdir                          ← 指回它自己的检出目录
│       └── commondir                       ← 指向 ../..
└── wt-intro/                   ← 附属 worktree
    └── .git                    ← 普通文本文件：gitdir: /…/.git/worktrees/wt-intro
```

实测 `git rev-parse` 的差别：

| | 主 worktree | 附属 worktree |
|---|---|---|
| `--git-dir` | `.git` | `…/.git/worktrees/wt-intro` |
| `--git-common-dir` | `.git` | `…/.git` |
| `--show-toplevel` | 仓库根 | worktree 自己的目录 |
| `HEAD` 内容 | `ref: refs/heads/master` | `ref: refs/heads/demo/intro` |

**共享**：`objects/`（`git count-objects` 实测 1307 个 in-pack 对象只存一份）、`refs/`、`config`、`hooks/`、`FETCH_HEAD`。
**独立**：`HEAD`、`index`、`ORIG_HEAD`、`logs/HEAD`（各自的 reflog）。

这就是"**共享历史、隔离视图**"的物理形态。工作区文件是真实复制到磁盘的（不是 overlay），所以两个工作区里的编辑彼此不可见。

### 三组容易混的概念

| | 隔离的东西 | 共享的东西 | 能跨机器 |
|---|---|---|---|
| **branch** | 提交指针 | 工作区、索引 | 能（push/pull） |
| **worktree** | 工作区、索引、HEAD | 对象库、refs、config | ❌ 必须同机同仓库 |
| **clone** | 全部 | 仅通过远端同步 | 能 |

关键差异：`branch` 是**逻辑**概念，`worktree` 是**物理**概念。所以 worktree **不是**"换个地方干活"那么轻——它占分支。

### 由共享带来的三条不变量

1. **一个分支同一时刻只能被一个 worktree 检出**。实测第二次检出直接报错。原因是 HEAD+索引是每个 worktree 独占的，两处同时检出同一分支索引状态就没法表达。要强占用只能 `--force`，代价是两边索引互相覆盖。
2. **仓库级操作全局生效**。在任一 worktree 里 `fetch` / `push` / `gc` / 改 `config`，所有 worktree 立刻可见。共享 config 也意味着 `core.*` 配置是共用的，不能按 worktree 分。
3. **清理是仓库级动作**。`git worktree prune` 回收的是所有 worktree 的失效登记；`remove -f` 会丢改动，不区分哪一份。

### 概念边界

- **worktree 适合"同一仓库、同机、需要对多个起点并行检出"的场景**：并行 agent、对比重构、一边热修一边开发。
- **不适合**：跨机器、需要独立 config、需要独立权限边界——这时候真该 clone。
- 它**不提供额外隔离**：worktree 之间是文件系统隔离，不是安全隔离。两边的进程仍能互相读写对方的目录。

一句话收束：**worktree 把"仓库的当前检出"从单例变成了可以实例化多份**——这正是它被 Loop Engineering 选作并行 agent 隔离件的原因，也是它在你的 Obsidian 三副本场景不适用的原因（那份需求本质是跨机 clone，不是同机多检出）。

### 附：实测环境记录

- 日期：2026-12-09，git 2.47.3，Debian（per /etc/os-release）
- 仓库：`/home/vince/work/dsh_ws/Obsidian`，master @ `d09aeab`
- 期间发现：`/tmp/opencode` 为一次性沙箱，跨 bash 调用不保留；`.git/worktrees` 残留需 `git worktree prune`
- 实测后已还原：worktree 列表仅剩主目录，`demo/*` 分支已删除，`git status` 干净
