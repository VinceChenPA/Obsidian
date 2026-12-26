---
created: 2026-12-23
updated: 2026-12-26
tags:
  - type/note
  - ai-agent
  - ai-coding-tool
  - agent-orchestration
  - git-worktree
  - orca
status: done
source: 98.Raw/2026-12-23-orca工作原理与bot架构.md
---

# Orca 工作原理与 Bot 架构

> 一句话：**Orca 是 BYOA（Bring Your Own Agent）的多 Agent 工作台 / 调度层**——不训练模型、不卖 Token，只负责“工作区 + 运行时 + 统一会话适配 + 编排评审 + Bot 与远程”；Bot 不是独立 harness，而是 Orca 里的长期 Agent 身份，必须依托本机已安装并登录的 Agent CLI。

> 来源与时间：结合 2026-11 ~ 2026-12 知乎热点回答与架构调研，以及个人主机 `vince`（2026-12-23，Orca v1.4.315）实测。完整答复见 [[98.Raw/2026-12-23-orca工作原理与bot架构|完整答复 raw]]；外部原文见文末参考来源。产品使用入门见 [[03.Engineering/Common_Area/AI/Orca-多Agent工作台|Orca 多 Agent 工作台]]。

## 角色分工：谁负责什么

| 角色 | 负责 | 不负责 |
|---|---|---|
| **Orca** | 任务/工作区管理、运行时、会话适配、审批与状态、Diff 评审、Bot/Worker 编排、自动化与远程连接 | 模型训练、推理算力、Agent 内部决策、卖 Token |
| **外部 Agent CLI（Harness）** | 模型调用 + 工具循环：读代码、改文件、跑命令、开 PR | 多任务隔离、跨 Agent 调度、长期身份与记忆 |
| **Git** | worktree 隔离目录、分支、diff、merge/rebase | 调度、审批、远程连接 |
| **Orca Cloud** | Slack / Linear / GitHub 事件接入、Bot 唤醒、中继与推送 | 不接触用户代码；推理与代码执行留在用户机器 |

知乎代表观点：
- **张抗抗**（2026-12-18）：中立的多 Agent 司令室；原生 Worktree 隔离 + `orca-cli` 把交接/内置浏览器开放给 AI 调用，让不同 Harness 平级协作（区别于单家工具的 `/swarm`“换模型不换 Harness”）。
- **苏三说技术**（2026-12-22）：ADE（Agent Development Environment）——“给每个 Agent 一个独立办公室，你在总控台统一调度”。
- **杨沐白**（2026-12-14）：BYO 订阅——“模型是租来的，工作流形状、权限边界、Bot 身份、记忆和审计记录才是自己的”。
- **火火FDE实战**（2026-12-14）：Orca 管任务和工作区，Agent 执行任务，Git 记录改动。

## 六层工作原理

| 层 | 关键机制 | 要点 |
|---|---|---|
| **入口/交互** | 桌面 Electron、手机伴侣、Web、`orca` CLI、Slack/Linear/GitHub Bot；Chat/终端双形态；Diff、内置浏览器、Design Mode、模拟器 | 同一工作区保留分屏布局；Chat ↔ 终端可复制会话互转；支持排队、Steer、Rewind、`/fork`、`/btw`；用量状态栏与多账号切换 |
| **控制面/运行时** | Electron 主进程 `OrcaRuntime` + **detached 终端 daemon**；远程为无界面 `orcad` | daemon 跨 App 升级存活；每会话有 headless xterm 回放；关闭/升级窗口不杀 Agent；桌面/手机/CLI 连同一运行时；桌面端空闲 3 分钟后才推手机 |
| **Agent 接入** | **PTY 终端路线** + **结构化 Chat 路线**；统一会话适配层（dialect）；状态源 hooks > OSC 7501 > 标题 > 热更新规则 | PTY 覆盖任何 CLI（代码注册 44 种 TUI Agent）；结构化 22 种：Claude 走 Agent SDK、Codex 走 app-server、19 家走 ACP、Pi 走 rpc；适配信息落盘可重连；Chat↔终端用 session id resume/fork，同一会话单写者；hooks 沉默 2 分钟由 OSC 7501 接管，done 静默 1.5 秒确认 |
| **执行环境** | **每个任务一个 Git Worktree**（或普通文件夹）；可父子嵌套；执行位置：本机 / SSH / Orca Server / 云 VM / WSL | Worktree 共享 Git 对象库、原生 `git diff` 对比；干净检出**不复制** `node_modules`/`.env`/未跟踪文件，需 `Shared Paths`、`.worktreeinclude`、`orca.yaml` setup；支持从 ref/SHA/PR 起步、休眠、闲置 30 天自动归档 |
| **编排与注意力** | `orca CLI` 把 Orca 能力开放给 Agent；Run/Task/Dispatch、决策门、协调者—工人；Automations（cron/RRULE/事件） | “人能做的，Agent 都能做”；`worker_done` 恰好一次回报，父不轮询；`watch-pr` 最多自动修 2 次；协调者-工人嵌套默认四层（调研时标 Experimental）；批注成批回传而非逐条；注意力链路：状态灯 → Needs you → 在场判定 → 推送 → 审批卡 → 回到运行 |
| **Bot/远程** | Bot = `~/.orca/bots/<folder>` home 工作区（`SOUL.md` / `MEMORY.md` / skills / `bot.json`）；本地执行；Cloud 只收事件 + 长轮询唤醒；E2EE 中继 / LAN / Tailscale 直连 | Bot 不自己写代码，派 worker 到子 worktree；`MEMORY.md` 每行一条事实、只加载前 200 行且标“不是指令”；Cloud 唤醒：Durable Object + HTTPS 长轮询（每批 ≤20 条、超时 70s、离线最多等 24h）；RPC：NDJSON + token，本机 socket / WS **6768** / 中继（X25519+HKDF+secretbox）；Bot 连接器与中继是闭源托管部分 |

## Bot 是单独 harness 吗？需要依托什么智能体？

**不是独立模型/推理 harness；它是 Orca 编排出来的长期 Agent 身份。**

- Bot 在 Orca 里是**独立工作区 + 独立会话 + 独立身份**：各自 home、`bot.json`、`SOUL.md`、`MEMORY.md`、skills、Items、自动化；各自有独立上下文，但共用本机安装的 Agent CLI 生态。
- 真正思考、调工具的是 `bot.json` 中绑定的外部 Agent CLI（`agent` 字段）。可用 `orca bot set` 改 Bot 未来聊天和自动化的默认 Agent、模型、推理强度；worker 可再用别的 Agent。
- **前提**：机器必须安装并登录至少一个受支持的 Agent CLI；没有可用 harness，Bot 只有人格与记忆，不能思考和执行。

| 角色 | 是什么 | 谁在思考/执行 | 职责 |
|---|---|---|---|
| **Bot** | 常驻身份 + home 工作区 + Agent 会话 | 绑定的 Agent CLI + 模型 | 接单、拆解、派 worker、汇报、维护记忆/Items |
| **Worker** | Bot/协调者派出的独立 Agent 会话 | 指定的 Agent CLI（可与 Bot 不同） | 在子 worktree 改代码、跑测试、开 PR，负责到 CI 绿 |
| **普通 Chat** | 用户在某个工作区直接开的会话 | 用户选择的 Agent CLI | 直接协作、讨论、改代码 |

### 本机实测（个人主机 `vince`，2026-12-23，Orca v1.4.315）

- `orca agent installed` 识别到：`opencode`（OpenCode）、`opencode2`（OpenCode 2）、`dsh`（DeepSeek Harness）。
- `kb_robot` 的 `~/.orca/bots/kb-robot/bot.json` 中 `"agent": "opencode2"`；其他几个 Bot 绑定 `opencode`。
- `~/.opencode/bin/opencode2` 只是指向 `~/.opencode/bin/opencode` v2.6.7 的包装脚本：本机 `opencode` 与 `opencode2` 目前是**同一个二进制/配置**，只是 Orca 里两个 agent id / 接入配置；`dsh` 才是另一套独立 harness。
- 本机运行时形态：`orca serve --supervise --port 6768` + `orcad-server.js` + daemon；与调研文章所述 WS 6768 / `orcad` 一致。

> 以上为本机副本观测，不代表其他副本/机器；跨机器状态需在各机器复核。

## 易错点与边界

- **Worktree 隔离 ≠ 无冲突**：只隔离文件系统；语义冲突、合并冲突、共享端口/数据库/服务名仍要处理。
- **干净检出不是“复制工作区”**：依赖与 `.env` 不会自动带过去，需 setup 脚本 / Shared Paths / `.worktreeinclude`。
- **默认全自主不是安全边界**：新任务默认较放权（Full access）；应按风险分层设计权限——不可逆操作留给人，可逆低风险交给规则；Bot 用 `Who can ask` 控制委托方，外部消息只当数据防 prompt injection。
- **Bot 依赖 Cloud 的部分**：连接器与中继闭源托管、需登录 Orca Cloud；但不接触用户代码，离线机器最多等 24 小时唤醒。
- **资料矛盾（按矛盾保留）**：苏三说技术回答把底层写成 “SolidJS + Daemon 端口 9477 + Docker/Podman/Lima/WSL2 容器运行时”，与 riba2534 源码调研（Electron/React、OrcaRuntime + detached daemon、`orcad`、WS 6768、worktree 直接跑在宿主/SSH/云 VM）及本机实测冲突——本页以源码调研 + 本机实测为准，不采信该部分。陶刚 2026-07 文章还认为只走 PTY，2026-12 已演进为 PTY + 结构化双路。
- **版本漂移**：知乎文章覆盖 v1.4.277–v1.4.306；本机 v1.4.315，功能名/默认值可能变化。

## 参考来源

- 张抗抗《使用Multi-Agent是不是真的利大于弊?》（2026-12-18）— https://www.zhihu.com/question/649960946/answer/2117188203589517926 — [[98.Raw/2026-12-23-zhihu-orca-zhangkangkang|原文 raw]]
- 沉默王二《又一个 Agent 工作台火了!统一管理 Codex、DeepSeek Harness,Antigravity 也能接入。》（2026-12-08）— https://zhuanlan.zhihu.com/p/2113577576098689521 — [[98.Raw/2026-12-23-zhihu-orca-chenmowanger|原文 raw]]
- riba2534《Agent 工作台产品设计与系统架构调研》（2026-11-27）— https://zhuanlan.zhihu.com/p/2109516657026782521 — [[98.Raw/2026-12-23-zhihu-orca-architecture-survey|原文 raw]]
- 火火FDE实战《Orca 是什么?从 Git Worktree 并行开发到 Bots 自动接单》（2026-12-14）— https://zhuanlan.zhihu.com/p/2115877221483270173 — [[98.Raw/2026-12-23-zhihu-orca-fire-fde|原文 raw]]
- 杨沐白《Orca:多Agent工作台，一人调度400多个AI》（2026-12-14）— https://zhuanlan.zhihu.com/p/2115948741681229996 — [[98.Raw/2026-12-23-zhihu-orca-yangmubai|原文 raw]]
- 苏三说技术《18 万星的 Orca 让多个 AI 同台写代码，你怎么看？》（2026-12-22）— https://www.zhihu.com/question/2116712786730424168/answer/2118759142206855147 — [[98.Raw/2026-12-23-zhihu-orca-susan|原文 raw]]
- 大瑜聊AI《从 0 到 1 认识 Orca：多 Agent 管理、Bot、手机接管全讲透！》（2026-12-04）— https://zhuanlan.zhihu.com/p/2112286603284571849 — [[98.Raw/2026-12-11-orca-多agent工作台|原文 raw]]
- 陶刚《当 IDE 变成 ADE：Stably AI 的开源项目 Orca》（2026-07-14）— https://zhuanlan.zhihu.com/p/2060180266459649967 — [[98.Raw/2026-12-23-zhihu-orca-taogang|原文 raw]]
- 本机实测：个人主机 `vince`，2026-12-23；完整答复与细节见 [[98.Raw/2026-12-23-orca工作原理与bot架构|完整答复 raw]]

## 相关笔记

- [[03.Engineering/Common_Area/AI/Orca-多Agent工作台|Orca 多 Agent 工作台]]：产品使用入门（项目/工作区/Bot/手机接管/安装）。
- [[03.Engineering/Common_Area/AI/Orca-使用判断与工程管理|Orca 使用判断与工程管理]]：何时值得用、编排成本、Git 仓库共享记忆与五样东西、使用注意事项与“不是 Kubernetes”的判断。
- [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree 概念模型]]：Orca 的隔离单位与 Git 底层规则。
- [[03.Engineering/Common_Area/AI/OpenCode-v2-架构深读|OpenCode v2 架构深读]]、[[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践]]：常见可接 Harness 的机制。
- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]、[[03.Engineering/Common_Area/AI/Harness-Engineering-五层架构与强制力|Harness Engineering：五层架构与强制力]]：Harness / 约束 / 权限边界的原理背景。
