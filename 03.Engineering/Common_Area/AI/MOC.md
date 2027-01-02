---
tags:
  - type/note
  - MOC
created: 2026-09-06
updated: 2027-01-02
status: active
source:
---

# AI 辅助开发 · 内容地图

> 返回：[[Home|首页]] · 上级：[[03.Engineering/MOC|工程技术]]

> AI 编码方法论 / AI Agent / 工作流归档区。归口 `03.Engineering/Common_Area/AI/`。

## AI 编码方法论与 Skills

> **Matt Pocock 系列读法（2026-12）**：基线 v1.2.3 → `matt-pocock-skills`（方法论）、`安装记录`、`AI 工作流详解`（7 阶段）；路由层 → `工作流速查`（8 图）；最新口径 → `日常速查图（v1.3.2）`（单图）与 `团队协作实践`（多人/多仓库续篇）；多仓组织 → `Matt-Pocock-Home-Repo-理念与实践`（2026-11 提出的 Home Repo 模式，含本机应用建议）。**2026-12-18 对上游 main `349eb10` / 正式版 v1.3.2 复核**：正式插件 27 项（engineering 20 + productivity 7），`retro`/`implement-spec`/`pr` 已入列，v1.3.0 移除 `resolving-merge-conflicts`，`CONTEXT.md`/`CONTEXT-MAP.md` → `GLOSSARY.md`/`GLOSSARY-MAP.md`，安装指令与 misc/in-progress 桶已更新；各页页首均有版本注记。新读者先看「日常速查图」+「团队协作实践」，需要原理再回 `matt-pocock-skills`。

- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系 — 认知/代码库/验收三层 + 纠偏三问]]
- [[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering（前沿工程）— Kiro 的 10 条原则]]
- [[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills — AI 编码方法论（v1.2.3）]]
- [[03.Engineering/Common_Area/AI/matt-pocock-skills-installation-notes|Matt Pocock Skills 安装记录]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|Matt Pocock AI 工作流详解（7 阶段 + 命令顺序）]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-工作流速查|Matt Pocock Skills 工作流速查（8 图：入口分流 · 会话决策 · 情境速查）]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-日常速查图（v1.3.2）|Matt Pocock Skills 日常速查图（v1.3.2 单图：入口 · 主线三岔 · 10 项卡点）]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-团队协作实践|Matt Pocock Skills 团队协作实践 — 四决策点 / 四条路径 / 跨仓库目录 / 工单任务图 / PR 分层]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-Home-Repo-理念与实践|Matt Pocock Home Repo 理念与实践 — 多仓共享 skills/规则/wiki/工具的单入口模式、四步 setup、知乎社区增量（单真身/软链、AGENTS/CLAUDE 适配、worktree 运维）与本机应用建议]]
- [[03.Engineering/Common_Area/AI/AI Workflow 编排（grill-with-docs × OpenSpec × Matt ticket flow）|AI 工作流编排 — grill-with-docs × OpenSpec × Matt ticket flow]]
- [[03.Engineering/Common_Area/AI/llm-wiki|LLM Wiki — 用 LLM 增量维护个人知识库]]
- [[03.Engineering/Common_Area/AI/LLM-Wiki-中文实践指南|LLM Wiki 中文实践指南 — 工作流/最佳实践/技巧]]
- [[03.Engineering/Common_Area/AI/AI-工作流触发指南|AI 工作流触发指南 — 触发方式/例子/技巧]]
- [[03.Engineering/Common_Area/AI/LLM-Wiki-取用知识前后对比|LLM Wiki 前后：取用知识的区别]]
- [[03.Engineering/Common_Area/AI/LLM-Wiki-实现现状|LLM Wiki 实现现状（组件核对 + 首轮全库 lint 基线）]]

## Spec 驱动与规则文件

- [[03.Engineering/Common_Area/AI/Spec-Driven Development|Spec-Driven Development (SDD) — 工具对比与实操指南]]
- [[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系（AGENTS/CONTEXT/CLAUDE）]]

## Agent 循环与自动化

- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering（循环工程）— 概念与 opencode 支持映射]]
- [[03.Engineering/Common_Area/AI/Loop-Engineering-Opencode-Research|Loop Engineering with opencode — 一手来源研究报告（官方能力/缺口/框架/配方）]]
- [[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|Harness Engineering：让 Agent 自主迭代优化业务 Agent — 人机分工五步、落地三关、reward hacking 与擂台晋升]]
- [[03.Engineering/Common_Area/AI/Harness-Engineering-五层架构与强制力|Harness Engineering：五层架构与强制力 — 定义/五层架构/Advice vs Enforcement/文档转化/OpenAI 百万行实验]]
- [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree — 共享对象库的多检出：内部结构 / 应用决策 / 环境坑 / 自动化任务隔离 / AI Coding 平台校验 / opencode·DSH 集成（五件套之 Worktrees 的落地细节）]]

## 工具与 Harness 实践

- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践（软件工程师视角）]]
- [[03.Engineering/Common_Area/AI/Super-Agent-架构（DSH）|Super-Agent 架构（DSH）— Router/Worker、事件驱动、Inline/Spill、BYOM、Watchdog]]
- [[03.Engineering/Common_Area/AI/DSH Go 移动端接入|DSH Go 移动端接入 — 手机连本机 DSH：dshgo 插件、为何不能直连 3080、安装与安全边界]]
- [[03.Engineering/Common_Area/AI/OpenCode-v2-架构深读|OpenCode v2 架构深读 — 把编码 agent 当数据库来设计（事件溯源/持久队列/压缩交接）]]
- [[03.Engineering/Common_Area/AI/Claude Code|Claude Code — 规则文件/skill 布局/命令清单与 opencode·DSH 对照]]
- [[03.Engineering/Common_Area/AI/Orca-多Agent工作台|Orca 多 Agent 工作台 — 一个窗口编排多 Agent：Worktree 工作区 / Bot 托管 / 手机接管]]
- [[03.Engineering/Common_Area/AI/Orca-工作原理与Bot架构|Orca 工作原理与 Bot 架构 — BYOA 调度层：运行时 daemon / PTY+结构化接入 / Bot≠独立 Harness / 远程 E2EE（含本机实测）]]
- [[03.Engineering/Common_Area/AI/Orca-使用判断与工程管理|Orca 使用判断与工程管理 — 可试但别过度依赖：编排四成本 / Git 仓库共享记忆 / 五样东西 / 五条注意事项 / 不是 Agent 时代 Kubernetes]]
- [[03.Engineering/Common_Area/AI/小模型-本地运行与选型|小模型本地运行与选型 — 实际意义/用途、2026 代表开源小模型、本机（i5-3570K 无 AVX2/15GB/无 GPU）可跑性与推荐]]
- [[03.Engineering/Common_Area/AI/Qwen3.5-0.8B-本地资源占用|Qwen3.5 0.8B 本地资源占用（实测校准）— Q4_K_M 峰值 RSS 0.93/1.06 GB、4K/8K 生成 18.6/13.3 t/s（TTFT 36/81 s）、Ollama 运行时 2.76 GB、KV 12 KiB/token 实测证实]]
- [[03.Engineering/Common_Area/AI/copilot vs opencode|copilot vs opencode]]
- [[03.Engineering/Common_Area/AI/Snippets|AI 编程环境五层概念（Rules/Memories/MCP/Skill/Workflow）]]

## 职业与观点

- [[03.Engineering/Common_Area/AI/AI Assisted Programming Workflow|AI 辅助编程工作流 - Matt Pocock（视频笔记）]]
- [[03.Engineering/Common_Area/AI/AI时代的程序员|AI 时代的程序员（GPT 影响职业）]]
