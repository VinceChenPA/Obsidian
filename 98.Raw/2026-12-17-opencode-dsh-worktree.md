> 来源：DSH Web 会话（lead 代理），2026-12-17（Asia/Shanghai）
> 生成：会话中 AI 完整答复整理，技术表述未删改
> 用途：raw 层原始来源（只读）；提纯版见 [[03.Engineering/Common_Area/AI/Git Worktree 概念模型]]

# 会话：opencode / DSH 与 Git Worktree

## Q1：Opencode 同埋 dsh 点样可以同 Git Worktree 配合使用？

可以。两边都支持，但接入路线不同。当前会话环境（2026-12-17 实测）：`opencode v2.4.5`、`dsh 0.2.2-rc.3`。

| | opencode | DSH |
|---|---|---|
| 是否原生支持 | ✅ 已内建：CLI、GUI、SDK 都有 worktree 能力 | ⚠️ 由官方实验性 bundle 提供，当前 web profile **未启用** |
| 自动创建的位置 | 由 `worktree.directory` 配置；默认在服务数据目录 | 启用后默认 `<仓库>/.agents/worktrees/` |
| 自动化方式 | `opencode run --worktree=...`，由它自己创建 | 先手工创建 worktree，再让 `dsh headless` 在该目录运行 |

## 1. opencode：让 opencode 创建 worktree

```bash
cd /path/to/repo

# 新建 Session，并进入新 worktree 执行
opencode run --worktree=fix-login "修复登录校验并跑测试"

# 名字可省略，自动生成
opencode run --worktree "修复登录校验并跑测试"
```

- 使用 `opencode run --worktree` 启动的会话，其工作目录就是新建的 worktree；这是当前 opencode v2.4.5 中该 flag 的含义。
- 在 Desktop 中，新会话界面可以直接选择 worktree；快捷键是 `Ctrl+Alt+O`（选择 worktree）和 `Ctrl+Alt+B`（选择 base branch）。
- worktree 的存放位置由 `worktree.directory` 控制：

```json
{
  "worktree": { "directory": "../worktrees" }
}
```

相对路径基于项目的 canonical checkout；不设置时，使用服务数据目录下的 `worktree/<projectID 前 6 位>`。

- 如果要做平台或自动化，可以直接用 SDK：

```ts
const worktree = await opencode.worktree.create({ projectID, name: "task" });
await opencode.worktree.refresh({ projectID });
await opencode.worktree.remove({ projectID, directory: worktree.directory, force: false });
```

- 自定义 worktree 策略也可以写成插件，通过 `ctx.worktree.transform` 注册。

### 用你自己已建好的 worktree

```bash
git worktree add -b agent/fix-login ../repo-fix-login origin/main
cd ../repo-fix-login

opencode                      # 开 TUI
opencode run "修复登录校验并跑测试"
```

请注意：当前 v2.4.5 的 `opencode run --help` 中**没有 `--dir`**（这是旧笔记里的写法）；目录参数现在是位置参数（如 `opencode <目录>` 开 TUI），在脚本中最稳妥的做法是直接 `cd` 进去再运行。

## 2. DSH：启用官方 worktree 功能

当前这个 web profile 只启用了 `dsh-base` 和 `dsh-web-app`，**尚未启用 forge bundle**。

在 DSH Web 中启用：**插件页 → 官方分组 → 启用“变更请求与工作树”**。启用后会得到以下功能：

- 新会话界面出现 **“工作树”** 选项，可以选择 base branch，从当前提交创建新的 worktree。
- 默认位置：`<当前 checkout 根>/.agents/worktrees/<name>`。
- 自动分支名：`dsh-<Session id 前 8 位>-<4 位随机 hex>`。
- Session 的工作目录会切换到新 worktree；模型也会获得 `create_worktree({ name?, from? })` 工具，可再建一个新 worktree 并进入，返回 `path`、`branch`、`baseCommit`、`repositoryRoot`；要离开时用 `working_directory({ cd: ... })`。
- 归档 Session 时，会自动回收“干净且无引用”的、由该工具创建的 worktree，但保留分支和提交；插件页可以打开“归档时不删除工作树”。
- 注意：如果项目本身是 linked worktree，Web 的“新建工作树”选项会被禁用；在 workspace-write 模式要求 checkout 和 Git common dir 都在可写根目录内。

## 3. DSH 脚本 / headless：用外部 worktree

这是 DSH 自带文档给出的推荐方式：把 worktree 设为进程工作目录，再额外授权共享 Git 目录。

```bash
# 在主仓库执行
git worktree add -b agent/fix-123 ../wt-fix-123 origin/main
cd ../wt-fix-123

git_dir=$(git rev-parse --path-format=absolute --git-common-dir)

dsh headless --permission-mode workspace-write \
  --add-dir "$git_dir" --json - < task.txt > run.jsonl
```

要点：

- 必须加上 `--add-dir "$git_dir"`：worktree 自己的 `.git` 只是指针文件，真正的 refs、hooks 和 config 位于共享 Git 目录；在 `workspace-write` 模式下，不授权该目录就写不进去。
- `--add-dir` 授予的是共享 Git 元数据的写权限（包括 refs、hooks 和 config），**不授予父工作目录中源文件的写权限**；只应对可信任务使用。
- 需要继续追问时，读取 `run.jsonl` 开头的 `sessionId`，在同一 worktree 里用 `--session-id` 继续运行，并再次带上 `--add-dir` 授权。
- DSH 的写入边界由会话的 workspace 决定；`cd` 不会扩大边界。当前会话中若要把工作目录切到 worktree，要么把 worktree 建在当前 workspace 内，要么新建一个以该 worktree 为 workspace 的会话；headless 则直接把 cwd 设为该 worktree。

## 4. 两个工具一起用时

- **同一个 worktree 同一时间只应有一个写入者**。opencode 和 DSH 同时写入同一个目录时，它们操作的是同一批文件，因此 worktree 不能提供隔离。
- 更稳妥的方式是：opencode 的任务和 DSH 的任务**各用一个 worktree、各自使用分支**，最后再分别合并。
- 一个工具为另一个工具建的 worktree **不会自动被后者“认领”**。DSH 的归档清理只管自己创建的 worktree；opencode 的 remove 或 refresh 也只看自己的记录。交接时，在另一个工具里直接把工作目录指向“项目中的那个 worktree 路径”，清理则手工执行 `git worktree remove`。
- 两边共享的是同一份 `.git`：分支 refs、config、hooks、stash 都是共享的，同一分支仍只能在一个 worktree 检出。未跟踪的 `.env`、依赖、端口和数据库都不会因为 worktree 而自动隔离。
- 平台化做法：由一个编排器统一创建 worktree，然后按任务把 cwd 传给 opencode；DSH 侧用 headless 加 `--add-dir`。这样比让两个工具各自创建一套再对齐更省事。

参考：[OpenCode CLI](https://opencode.ai/docs/cli)、[Worktree 配置](https://opencode.ai/docs/config)、[SDK Worktree API](https://opencode.ai/docs/build/sdk/)、[插件 worktree 策略](https://opencode.ai/docs/build/plugins/server/)、[Desktop 快捷键更新](https://opencode.ai/changelog?area=terminal,desktop,sdk&page=2)。DSH 侧依据为当前安装的 `0.2.2-rc.3` 自带文档（forge bundle、worktree 运行时、headless）。

顺带提醒：你知识库里的“opencode 无 `--worktree`”“opencode 用 `--dir`”两条结论，按当前版本已经过时。这次是纯提问，我没有改知识库；如果需要，我可以按“矛盾保留”的规则补上更正，并把上面这套 opencode/DSH 接法补成一节。

## Q2：opencode v1 原生支持 worktree 吗？

**结论：V1 不原生支持 worktree 管理。** 它能被放在 worktree 里运行，但没有内置创建、列出或切换 worktree 的功能。

我查了本机 `/usr/bin/opencode`（**v1.14.50**）和 V1 文档：

- `opencode --help`、`opencode run --help` 都没有 worktree 子命令或参数；[V1 CLI 文档](https://dev.opencode.ai/v1/docs/cli)里也找不到 worktree。
- V1 文档中的 `context.worktree` 只是**当前 Git 工作树根目录的路径**，供插件或自定义工具定位项目，不是 worktree 管理能力。[V1 custom tools 文档](https://dev.opencode.ai/v1/docs/zh-cn/custom-tools/)
- V1 可以**手动配合** worktree：先用 Git 创建 worktree，再把该目录作为项目目录启动 V1：

```bash
git worktree add -b task/x ../repo-task-x origin/main

opencode ../repo-task-x                     # V1 TUI 的位置参数
opencode run --dir ../repo-task-x "..."     # V1 的 run 用 --dir
```

这只是“在 worktree 目录里运行”，并非原生管理。
- 若想让 V1 自动创建、列出、删除 worktree，需要第三方插件，例如 [opencode-gitwt](https://www.npmjs.com/package/opencode-gitwt)（支持 V1 **1.19.3+**，你的 1.14.50 不满足）。这仍不是原生功能。

原生 worktree 是 **V2** 才加入的：从 v2.2.6 起，`opencode run --worktree` 可以在新 worktree 中启动 session；更晚的 V2 还有 GUI 选择器和 SDK 的 worktree API。若要用这些，需把 V1 升级到 V2。
