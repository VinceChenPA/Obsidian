---
created: 2026-12-11
updated: 2026-12-26
tags:
  - type/note
  - ai-agent
  - ai-coding-tool
  - git-worktree
  - agent-orchestration
status: done
source: 98.Raw/2026-12-11-orca-多agent工作台.md
---

# Orca 多 Agent 工作台

> 一句话：**Orca 是开源桌面工作台，把本机已安装并登录的多个编码 Agent CLI 放进同一个窗口，用「项目 → 工作区（Git Worktree）→ 会话」组织任务，再叠加可长期托管的 Bot 与手机远程接管。**

> 来源：知乎《从 0 到 1 认识 Orca：多 Agent 管理、Bot、手机接管全讲透！》（大瑜聊AI，抓取 2026-12-11）。文中实测版本 v1.4.288（macOS / Homebrew），细节可能随版本变化。官网 https://orca.dev/ 。

## 为什么需要它：多 Agent 协作的四个痛点

| 痛点 | 症状 | Orca 的对策 |
|---|---|---|
| 窗口来回切 | 出方案、改代码、查改动要跨多个 App 找 | 多会话同窗，标签分屏（⌘D）；左侧按任务找回工作区 |
| 方案手动传 | 换工具要重贴方案、交代上下文 | 同一工作区共用目录，`PLAN.md` 等产物直接给下一个 Agent 读 |
| 改动混一起 | 两个功能在同一目录，提交前难拆分 | 每任务一个 Git Worktree 工作区，各自改、各自验收 |
| 手机接管慢 | 手机浏览器连 Remote Control 要等页面加载/配代理 | 原生移动端（iOS/Android）配对后直连会话 |

![[99.Attachments/orca-workbench-00.webp|多 Agent 协作的四个痛点：窗口来回切 / 方案手动传 / 两项改动混一起 / 手机接管慢]]

## 四个核心概念

| 概念 | 是什么 | 关键约束 |
|---|---|---|
| **Project 项目** | 本机一个文件夹（代码目录 / 内容目录） | 加进左侧栏后一键切换 |
| **Session 会话** | 与某个 Agent 的一条对话 | 同一工作区可开多条会话，**共用该工作区目录** |
| **Workspace 工作区** | 基于 **Git Worktree** 的独立目录（`⌘N` 或项目旁 + 新建） | 需选已有提交的 Git 仓库；普通文件夹也能建，但会共用原目录、失去隔离 |
| **Bot** | 面向一类任务、可记忆规则的助手（开发 Bot / 运营 Bot …） | 任务进度在 Bot「主页」，待确认项在「需要你」 |

- Worktree = 物理目录，branch = 提交进度；同一仓库可开多个 Worktree，共享提交历史。原理见 [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree 概念模型]]。
- 支持的 Agent（文中列举）：Codex、Claude Code、Antigravity、DeepSeek Harness、Qoder CLI、OpenCode、Cursor CLI、GitHub Copilot CLI、Qwen Code 等；主界面左下角直接显示各 Agent 已用额度。

![[99.Attachments/orca-workbench-10.webp|主界面三块：左侧项目与 Bot、中间聊天、右侧文件树]]

## 三种协作模式（选型口诀）

> **亲手盯的 → Worktree 直接聊；甩手管的 → Bot 直接派；干一半想甩手的 → 移交给 Bot 接盘。**

| 模式 | 形态 | 适用 |
|---|---|---|
| **接力** | 同一工作区开 3 条会话：Claude Code 出方案写 `PLAN.md` → Antigravity(Gemini) 照方案改码 → Codex 审查改动找回归 | 一个功能，多工具分工（方案/实现/审查） |
| **并行** | 每个功能一个 Worktree（如「加收藏」「改分享页」），各自验收、各自提交 | 功能互相独立；两边改到同一段代码仍需解冲突 |
| **托管** | 建 Bot → 主聊天说「接管工作区 A、B、C」→ Bot 合并功能、测试、汇报 | 项目变大、要协调多分支；也适合运营类跨项目任务 |

- 按任务选模型省钱：整理需求/汇总反馈用 DeepSeek Flash 的 OpenCode；难查 Bug、多文件改造再上 Codex / Gemini。
- 「接力」也是按成本分层的具体做法：便宜模型干粗活，贵模型只做难活。

![[99.Attachments/orca-workbench-22.webp|一个项目、三个 Worktree：三个功能各占一块地、互不影响]]

## 安装与初始化

1. 安装（macOS Homebrew）：`brew install --cask stablyai/orca/orca`；Windows/Linux 走官网 Download。
2. 前提：先在本机安装并登录**至少一个**受支持的 Agent CLI。
3. 首次引导四步：选「聊天」（普通人推荐）而非「终端」→ 选默认 Agent 与权限（**首次建议关掉 Yolo 模式**，保留审批提示）→ 主题 → GitHub 任务可「稍后设置」跳过（要管 Issue/PR 再装 `gh`）。
4. 验收：导入项目 → 发一句「先读目录，告诉我这个项目做什么」→ 左侧有项目、右侧有文件树、Agent 能说对用途即跑通。
5. Agent 列表为空时：终端运行 `orca agent installed` 查看识别结果；补装并登录后到 设置 → Agents 刷新。

![[99.Attachments/orca-workbench-06.webp|首次引导：选「聊天」（推荐）还是「终端」]]

## Bot 的三个用法要点

1. **让它记住固定规则**：在 Bot 聊天里说「以后写的草稿都放进 X 项目，帮我记住这条」，确认后对后续新聊天生效。
2. **派任务说清三件事**：去哪找资料、要交什么、哪一步等你确认。
3. **用依据防编造**：要求「已上线」的功能必须有版本记录或代码依据；团队共用时用 `Who can ask` 限定派任务的人。

![[99.Attachments/orca-workbench-17.webp|Bot 主页：进行中 / 已关闭任务与自动化入口]]

## 手机接管：三种方案

| 方案 | 前提 | 适用 | 验收方法 |
|---|---|---|---|
| **局域网直连** | 同一可信 Wi‑Fi；**不需要** Orca 账号 | 家里 / 公司工位 | 扫配对码后往正在跑的会话发一句，电脑即时响应 |
| **官方中继 Orca Relay** | 电脑与手机登录同一 Orca 账号 | 出门走蜂窝网络 | 关 Wi‑Fi 切蜂窝重进会话发消息，电脑正常反馈 |
| **自建服务器中转** | 自有服务器 + 已配好的 SSH | 想把手机接入限制在可控网络 | `orca pair --mobile --address <组网地址>` 生成二维码；核对转发日志 |

![[99.Attachments/orca-workbench-26.webp|手机端「动态」页：Bots / 活跃会话 / 电脑列表与「配对电脑」]]

- 配对入口：电脑端账户/状态菜单或 设置 → 手机配对；未扫的二维码默认 **10 分钟**过期。
- **出门前必查三件事**：① Mac 保持唤醒（设置 → 代理 → 防止电脑休眠；**合盖仍会休眠**）② 网络在线 ③ Orca 窗口别关。

## 易错点

- 普通文件夹也能开「工作区」，但**不会**建独立 Worktree，会共用原目录 —— 想要隔离必须先选 Git 仓库。
- 两个 Worktree 并行改同一段代码，合并时照样要解冲突；「隔离」不等于「无冲突」。
- 配对二维码/链接含设备凭证：扫完即删，不进公开素材。
- 局域网配不上，先排查是否连了隔离设备的**访客 Wi‑Fi**，再确认电脑端 Orca 没关。
- Yolo 模式 = 不询问直接执行命令/改文件；新手先关，看清审批再逐步放开。

## 与本库其它笔记的关系

- [[03.Engineering/Common_Area/AI/Orca-工作原理与Bot架构|Orca 工作原理与 Bot 架构]]：底层机制提纯——运行时 daemon / 双路 Agent 接入 / Bot 不是独立 harness（依托外部 Agent CLI）/ 远程 E2EE 与本机实测。
- [[03.Engineering/Common_Area/AI/Orca-使用判断与工程管理|Orca 使用判断与工程管理]]：何时值得用 Orca、编排成本、Git 仓库共享记忆与「五样东西」、五条使用注意事项与“不是 Agent 时代 Kubernetes”的判断。
- [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree 概念模型]]：Orca 的工作区就是 Git Worktree 的产品化封装（含多检出隔离、同分支互斥等约束）。
- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践]]、[[03.Engineering/Common_Area/AI/OpenCode-v2-架构深读|OpenCode v2 架构深读]]：文中列为可接入的 Agent；Orca 本身不提供模型，只做编排与可视化。
- [[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|Matt Pocock AI 工作流详解]]：同属「按阶段分工 + 用便宜模型干粗活」的思路；Orca 把这套分工落到多 Agent 的产品界面。
- 与 Codex 桌面端 Worktree 的差别（文中对比）：入口与「按任务找回」的方式不同，Codex 可用 Handoff 把对话与改动交接回本地目录。

## 原文配图

![[99.Attachments/orca-workbench-01.webp|Orca 官网：Ship 100x with the agent IDE]]

原图来源：知乎正文（2026-12-11 补抓，共 30 张），已存 `99.Attachments/orca-workbench-00.webp` … `orca-workbench-29.webp`；正文按章节嵌入 7 张代表图（含本图），其余为同一教程的逐步截图。
