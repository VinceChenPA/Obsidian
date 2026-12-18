---
tags:
  - type/note
  - AI编码
  - Matt-Pocock
  - Skills
created: 2026-12-10
updated: 2026-12-18
status: done
source: 98.Raw/2026-11-24-matt-pocock-skills-daily-cheatsheet.md
---
# Matt Pocock Skills 日常速查图（v1.3.2）

> 来源：微信公众号「会走的月亮井」《Matt Pocock Skills 日常速查图》（2026-11-24，单张图片版）。本文是**提纯版**：把一张图拆成三张决策表，去掉版式；原文转写与原图见 [`98.Raw/2026-11-24-matt-pocock-skills-daily-cheatsheet.md`](../../../98.Raw/2026-11-24-matt-pocock-skills-daily-cheatsheet.md)。
> 与库内旧页的关系：[[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-工作流速查|工作流速查（8 图，v1.2.3 基线）]] 讲会话判断与易错点，本页是 v1.3.2 单页速查，两者互补无冲突。
> **2026-12-18 上游复核（main `349eb10`，正式版 v1.3.2）**：正式插件仍为 **27 项**，技能名称与本页清单一致。`pr` 为 model-invoked，`retro`/`implement-spec` 为 user-invoked。上游 `ask-matt` 主线顺序是 `... code-review → pr（需要 PR 时）→ retro`；本页保留原图把 `retro` 画在 `pr` 之前的顺序，属画法差异（`retro` 是末步复盘，`pr` 可独立被触发）。领域中词典 v1.3.0 起为 `GLOSSARY.md` / 多上下文 `GLOSSARY-MAP.md`（原 `CONTEXT.md` / `CONTEXT-MAP.md`）。
> 相关笔记：[[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills — AI 编码方法论]]、[[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|AI 工作流详解]]、[[03.Engineering/Common_Area/AI/AI Workflow 编排（grill-with-docs × OpenSpec × Matt ticket flow）|AI 工作流编排]]

## 一句话结论

正式插件 **27 个技能**，回答三个问题：**入口**（你现在遇到什么）→ **主线**（下一步怎么走）→ **卡点**（缺什么查哪里）。两个全局兜底：首次配置找 `setup-matt-pocock-skills`，不知道用谁找 `ask-matt`。

## 一、入口分流：先确定"你现在遇到什么"

| 你遇到什么 | 技能 | 下一步 |
|---|---|---|
| 想做一个功能 | `grill-with-docs` | 把需求讨论清楚 |
| 项目很大，方向模糊 | `wayfinder` | 关键决策明确后 → `to-spec` |
| 代码难理解、难修改 | `improve-codebase-architecture` | 选定方案 → `grill-with-docs` |
| 收到反馈、需求或外部 PR | `triage` | 任务就绪 → `implement` |
| 遇到难查的故障 | `diagnosing-bugs` | 复现与修复 → `retro` |

五条入口全部汇入同一条主线，**区别只在起点**：功能从需求讨论进，方向从 `wayfinder` 进，结构问题从架构扫描进，外部输入从分诊进，故障从复现进。

## 二、主线：三个分叉点决定后面全部工作

```
grill-with-docs 讨论需求
  ├─ 需要先看界面/验证逻辑 → handoff → prototype（新会话）→ handoff → 回到需求讨论
  ↓
任务有多大？
  ├─ 小任务 → implement
  └─ 大任务 → to-spec → to-tickets → implement 或 implement-spec
  ↓
实现中：tdd + code-review → 检查实际效果 → retro → （需要时）pr
```

| 分叉点 | 判据 | 走法 |
|---|---|---|
| 要不要原型 | 界面/交互/方案取舍"说不清，试了才知道" | 走原型支线：`handoff` 写清待验证问题 → 新会话 `prototype` → `handoff` 带回结论 |
| 任务有多大 | 能否在一次会话内做完、信息是否都落在文件里 | 小 → `implement`；跨多个会话 → `to-spec` → `to-tickets` |
| 逐项还是并行 | 依赖图是否清晰、是否要逐步检查 | `implement`：逐项推进，每个任务新会话；`implement-spec`：按依赖调度子代理 |
| 收不收尾 | 是否需要对外说明改动 | 需要 → `pr`（可选，非必走） |

## 三、卡点速查：想不起用哪个时，按"缺什么"查

工程侧：

| 卡在哪里 | 技能 |
|---|---|
| 缺资料或技术事实 | `research` |
| 需要问客户 / 同事 | `to-questionnaire` |
| 必须由你手动操作 | `wizard` |
| 只聊想法，没有项目目录 | `grill-me` |
| 没听懂，让 AI 重讲 | `wait-what` |

方法与协作侧：

| 想要什么 | 技能 |
|---|---|
| 想系统学习与练习 | `teach` |
| 统一业务术语与决策 | `domain-modeling` |
| 设计模块接口与测试位置 | `codebase-design` |
| 深入追问的方法 | `grilling` |
| 编写技能与 AI 工作说明 | `writing-for-agents` |

跨会话、跨目录、跨工具时用 `handoff` 整理交接材料（图中单独标注，不属上面任一列）。

## 四、与旧速查页（8 图，v1.2.3 基线）的差异

| 维度 | 旧页 [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-工作流速查\|工作流速查]] | 本页（v1.3.2） |
|---|---|---|
| 形态 | 8 张流程图 + 文字说明 | 单张速查图，三块结构 |
| 主线 | 同样三岔：原型 / 会话容量 / 逐项 vs 并行 | 一致，多了"pr 可选"节点 |
| 入口 | 按"已有项目工作类型"分四类 | 改为按"你现在遇到什么"分五类（多"项目很大方向模糊"） |
| 卡点 | 6 项 | 10 项，分工程 / 方法两侧 |
| 会话判断 | 有专门一节（继续 / 新开 / compact / handoff） | 无，只在原型支线与交接处提 `handoff` |

## 五、易错点

- **27 个是"正式插件"口径**：不含 `in-progress` 与 `misc` 桶；数技能数量时别把仓库全部目录算进来。
- **卡点表按"缺什么"选，不是按技能名背**：先判断缺事实、缺对齐、缺环境，映射自然出来。
- **`implement-spec` 的前提是 `to-tickets` 的阻塞边**：依赖没标清就并行调度，等于把冲突留给集成分支。
- **原型支线两头都是 `handoff`**：去时要写清"待验证问题"，回时要带回"验证结论"，否则原型变成又一次没结论的讨论。
- **`pr` 只是可选收尾**：没有对外交付需求时，`retro` 就是终点。
- **`grill-me` 与 `grill-with-docs` 的分界是"在不在仓库"**：没有项目目录、只聊想法用前者；要落 `GLOSSARY.md` / ADR 用后者。
- **`pr` 不是必走终点**：上游 `pr` 只负责 PR 正文格式（Summary / Evidence / Merge Danger），不推送、不开 PR；不开 PR 时 `retro` 即收尾。

## 原图

![[99.Attachments/matt-pocock-daily-cheatsheet-v1.3.2.webp|Matt Pocock Skills 日常速查图 v1.3.2]]

## 相关笔记

- [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-团队协作实践|团队协作实践（续篇）— 四个决策点 / 四条路径 / 跨仓库目录 / 工单任务图 / PR 分层]]
- [[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|AI 工作流详解 — 单人六步主干与各阶段要点]]
