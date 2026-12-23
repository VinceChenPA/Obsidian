# 18 万星的 Orca 让多个 AI 同台写代码，你怎么看？

- 作者：苏三说技术
- 时间：发布于2026-12-22 17:25
・四川・
包含 AI 辅助创作 作者对内容负责
- 链接：https://www.zhihu.com/question/2116712786730424168/answer/2118759142206855147

前言

不知道你有没有遇到过这种场景：你同时开着三个终端，一个跑着 Claude Code 在修 bug，一个跑着 Codex 在升依赖，还有一个跑着 Gemini 在写新功能。

三个窗口来回切，切着切着就忘了哪个分支对应哪个任务。

更糟的是，两个 Agent 改到了同一个文件，冲突了，你得手动去解。

我遇到过。

而且不止一次。

后来我开始用一个叫 Orca 的东西。


它不是一个新的 AI 编程助手，它不训练模型，不发布新的 Agent。它做的事情只有一件：给每个 Agent 分配一个独立的“办公室”，然后让你坐在总控台前面统一调度。

这个定位，官方叫它 ADE（Agent Development Environment）。

今天这篇文章就专门跟大家一起聊聊Orca，希望对你会有所帮助。

最近想快速提升项目实战能力（包含多个AI项目），或者最近找工作的小伙伴，可以看看下面 的这个链接（或许真的能够帮到你）:https://www.susan.net.cn/project​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​

一、Orca 到底解决什么问题？

有些小伙伴可能觉得，多开几个终端不就行了？

行，但代价很大。

Orca 的创始人金晶亮在接受采访时说得很直白：现在程序员同时跑 Claude Code、Codex、Gemini 已经很常见了，但很快就会发现一个问题——一个 Agent 在改文件，另一个还在读旧版本；一端代码写完了，另一端还不知道任务变了。

Orca 的做法是：每次启动一个任务，自动创建一个独立的 git worktree、独立的 Git 分支、独立的 Agent 终端。每个 Agent 在自己的工作区里干活，互不干扰。

这张图就是 Orca 的核心价值：物理隔离 + 统一收口。


Agent 之间不打架，你也不用在终端之间来回切。

二、安装：比你想的简单
第一步：打开下载页

浏览器打开 orca.dev。

你会看到三个操作系统的下载选项：

macOS：Apple Silicon 和 Intel 两个版本
Windows：x64 和 ARM64
Linux：AppImage
第二步：安装

macOS：打开 .dmg，拖进 Applications。

Windows：双击 .exe 或 .msi，跟着向导走。

Linux：给 AppImage 加执行权限，直接运行。

Mac 用户如果习惯 Homebrew，官方 README 给了命令：

brew install --cask stablyai/orca/orca

注意：不要用裸名称 orca，官方特别提醒，那可能指向另一个无关软件。

第三步：打开 Orca

第一次打开，你会看到一个引导界面。Orca 会检查你机器上已经装了哪些 AI 编程工具。

三、配置 Agent：把你已有的工具接进来

Orca 自己不提供模型。它做的是把你已经装好的 AI 编程工具接进来。

第一步：打开 Settings → Agents

在 Orca 的侧边栏找到设置，点进去，选 “Agents”。

你会看到一个列表，Orca 会自动发现你机器上已经安装的 Agent。

第二步：核对每个 Agent 的状态

Orca 的官方文档列了一个支持矩阵：




Agent	接入方式	你需要确认的事
Claude Code	CLI	终端里能跑 claude，能回复
Codex	CLI 或 Chat	按 OpenAI 说明安装并登录
反重力（Antigravity）	agy CLI	桌面 App 不等于已安装 CLI，需要单独装 agy
DeepSeek Harness	Chat 或 CLI	按提示完成认证
OpenCode	CLI 或 Chat	核对安装和模型配置




这里有一个最容易踩的坑：装了 Antigravity 桌面 App，不代表 agy CLI 也装了。Orca 接反重力的时候，需要的是同一台机器上能跑 agy 命令。

第三步：Refresh

配置完之后，点 “Refresh”。Orca 会重新扫描，把可用的 Agent 列出来。

如果某个 Agent 没出现，先确认它在终端里能独立跑通。Orca 不负责安装或登录，它只负责“发现”和“调度”。

四、第一个任务：让两个 Agent 修同一个 Bug

这是 Orca 官方推荐的上手方式：同一个 Bug，交给两个 Agent 分别修，然后对比结果。

第一步：添加一个 Git 项目

在 Orca 里点“添加项目”，选一个你本地的 Git 仓库。

必须是 Git 仓库。因为 Orca 的隔离机制依赖 git worktree，没有 Git 就没有 worktree。

第二步：创建第一个工作区

在项目上点“新建任务”，输入任务描述：

修复 UserService.java 中 getUserById 方法在传入 null 时抛出 NullPointerException 的问题

选择 Agent：Claude Code。

Orca 会自动创建一个 worktree、一个分支、一个终端。Claude Code 开始在独立的工作区里干活。

第三步：创建第二个工作区

同样的项目，再点“新建任务”，输入完全相同的任务描述。

选择 Agent：Codex。

Orca 会创建第二个 worktree、第二个分支、第二个终端。Codex 在另一个独立的工作区里干活。

第四步：观察进度

在 Orca 的左侧边栏，你会看到两个 worktree 并列显示。每个 worktree 旁边有状态指示：运行中、完成、阻塞。

点任意一个 worktree，右侧会显示该 Agent 的完整对话历史、代码变更和终端输出。

第五步：对比结果

两个 Agent 都完成后，在 Orca 里可以直接对比两个 worktree 的 Diff。

你会看到 Claude Code 和 Codex 可能给出了完全不同的实现方案。挑质量最高的那份，合并到主分支。

五、Orca 的底层原理

有些小伙伴可能好奇：它跟直接开多个终端到底差在哪？

Orca 的架构分两层。

底层是 Daemon。

Orca 的桌面应用是一个 SolidJS + TypeScript 写的 GUI，它通过一个本地 Daemon（端口 9477）跟容器运行时通信。

在 Linux 上直接调 Docker/Podman，在 macOS 上通过 Lima VM，在 Windows 上通过 WSL2。

上层是任务隔离层。

每个任务对应一个 git worktree、一个 Agent 终端、一个独立的上下文。Orca 的 Daemon 负责管理这些 worktree 的生命周期，确保 Agent 之间的文件系统完全隔离。

关键设计在于：Orca 不碰 Agent 的内部逻辑。

它不训练模型，不修改 Agent 的代码，不干预 Agent 的决策。

它只做一件事：给每个 Agent 一个干净的、独立的、可对比的工作环境。

这也是为什么 Orca 能支持几乎所有主流 Agent。只要一个工具能在终端里跑，就能接进 Orca。

六、几个容易踩的坑
坑一：Agent 装了但 Orca 找不到

先确认它在终端里能独立跑通。比如反重力，你需要装的是 agy CLI，不是桌面 App。在项目目录跑一遍 agy，完成登录，试发一句话，再回 Orca 点 Refresh。

坑二：权限绕过参数

Orca 的官方文档提到，新启动的 Agent 可能带各 CLI 的权限绕过参数。如果你对某个 Agent 的权限控制有要求，去 Settings → Agents → Agent Permissions 核对一下。

坑三：不是所有 Agent 都支持所有功能

Orca 的支持矩阵里，不同 Agent 的接入方式不一样。有的支持 CLI，有的支持 Chat，有的两者都支持。账号切换、用量统计、历史会话这些能力，各 Agent 的实现也不完全一致。别期待所有入口完全一样。

坑四：远程 Daemon 需要额外配置

Orca 支持远程 Daemon，可以在 Linux 服务器上跑 apt install orca-daemon，然后通过 HTTPS 管理。但入门阶段用本地 Daemon 就够了，远程是后面的事。

最近想快速提升项目实战能力（包含多个AI项目），或者最近找工作的小伙伴，可以看看下面 的这个链接（或许真的能够帮到你）:https://www.susan.net.cn/project​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​​

七、总结

回到标题那个问题：为什么越来越多人用 Orca？

不是因为 Orca 本身有多强，而是因为它解决了一个所有同时用多个 AI 编程助手的人都会遇到的问题：乱。

一个 Agent 在改文件，另一个在读旧版本。

一端写完了，另一端不知道任务变了。你切终端切到头晕，最后还得手动解冲突。

Orca 的做法极其简单：给每个 Agent 一个独立的 git worktree，然后在一个界面里统一管理。

它不碰 Agent 的内部，不训练模型，不发布新的编程助手。它就是一个总控台。

官方数据说 Orca 上线 9 个月拿了 18.6 万 Star，冲进 GitHub 总榜前 50。这个数字说明一件事：多 Agent 并行开发已经不是“未来趋势”，它正在发生，而 Orca 是第一个认真解决“并行之后的混乱”的工具。

最后给想上手的兄弟三个实在建议：

第一，从“同一个 Bug 交给两个 Agent”开始。这是官方推荐的上手方式，也是最直观感受 Orca 价值的方式。

第二，先把一个 Agent 在终端里跑通，再接进 Orca。Orca 不负责安装和登录，它只负责调度。

第三，worktree 隔离是核心，别绕过它。如果你让两个 Agent 在同一个目录里干活，Orca 的价值就没了。

参考来源：

Orca 官方下载与文档：https://orca.dev
Orca GitHub 仓库（含架构说明）：https://github.com/edvin/orca

## 图片
![图1](https://pic1.zhimg.com/80/v2-adc8b2283b703f49a46d457c363af884_720w.webp?source=2c26e567)
![图2](https://picx.zhimg.com/80/v2-9141040256cd7545dda66629a2c2dd57_720w.webp?source=2c26e567)
![图3](https://picx.zhimg.com/80/v2-e11af78a63b59df292c2dd0c96fc98ae_720w.webp?source=2c26e567)
![图4](https://pic1.zhimg.com/80/v2-50db86b8c1557bf4657d37491cf6ea9d_720w.webp?source=2c26e567)