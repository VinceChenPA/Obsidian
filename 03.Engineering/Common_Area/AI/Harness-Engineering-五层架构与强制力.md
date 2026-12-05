---
tags:
  - type/note
  - AI编码
  - Harness
  - Agent-编排
  - 工程治理
created: 2026-12-06
updated: 2026-12-06
status: done
source: 98.Raw/2026-12-06-zhihu-harness-engineering-overview.md
---
# Harness Engineering：五层架构与强制力

> 来源：知乎专栏《驾驭工程（Harness Engineering）：AI 时代软件工程的新范式》（作者：徐晓鹏）。本文是**提纯版**：只留决策规则、层级表、阈值与易错点，论证与原文表述见 [`98.Raw/2026-12-06-zhihu-harness-engineering-overview.md`](../../../98.Raw/2026-12-06-zhihu-harness-engineering-overview.md)（两者冲突以 raw 为准）。
> 相关笔记：[[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]]、[[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]、[[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|Harness Engineering：让 Agent 自主迭代优化业务 Agent]]、[[03.Engineering/Common_Area/AI/Claude Code|Claude Code]]、[[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系]]

## 一句话结论

Harness Engineering **不优化模型，优化模型运行的环境**。公式：`Agent = Model + Harness`——「如果你不是模型本身，你就是 Harness 的一部分」。核心不是「写规则」，而是**把人类对「正确」的判断，编码成 Agent 无法绕过的约束系统**。

> **来源核实（2026-12-06）**：Addy Osmani（2026-04-19）与 Birgitta Böckeler（2026-04-02）两篇已抓取全文核实；OpenAI 原站直连返回 404，仅据第三方摘要交叉印证。核实发现三处归属/表述需修正（术语命名者、棘轮、Böckeler 作者）、一处分类系该文整合（五层架构）；另 98.4% 的**泄露事件已证实、比例属社区估算**（详见 [[03.Engineering/Common_Area/AI/Claude Code|Claude Code]]）。正文已按核实结果修正，差异清单见 [`98.Raw/2026-12-06-harness-engineering-primary-sources.meta.md`](../../../98.Raw/2026-12-06-harness-engineering-primary-sources.meta.md)。

## 一、定义与演进位置

| 阶段 | 时间 | 优化对象 | 核心问题 |
|---|---|---|---|
| Prompt Engineering | 2022–2024 | 一次对话 | 如何表达意图 |
| Context Engineering | 2024–2025 | 一个上下文窗口 | 如何喂养模型 |
| Harness Engineering | 2026– | **整个任务生命周期** | 如何驾驭 Agent |

> **口径与时间线（与本库关系）**：本页采用广义定义——harness 含「系统提示、工具注册表、权限系统、上下文管理、反馈回路、会话持久化、编排逻辑」。本库 [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]] 的四层次表把 Harness 收窄为「连接层」，那是 runoob 二手划法；本页引的一手来源（OpenAI / Martin Fowler / Addy Osmani）都把它当整体可靠性层。**时间上 harness（2026 上半年）早于 Loop（2026-06）**，所以四层次表的先后顺序没错，错的是把 Harness 窄化为连接层——详见 Loop 页的口径注记。

## 二、五层架构

> **归属更正（2026-12-06）**：五层分类是**该文作者的整合**，不是三篇一手来源的分类——Addy 原文列六类（prompts/AGENTS.md/skills、tools/MCP、bundled infrastructure、orchestration、hooks & middleware、observability），Böckeler 用「前馈/反馈 × 计算/推理」。引用时须说明这一点。

| 层级 | 核心问题 | 制品与机制 |
|---|---|---|
| Layer 1 记忆层（Memory） | Agent 知道什么 | CLAUDE.md、AGENTS.md、architecture.md、Skills |
| Layer 2 工具层（Tools） | Agent 能触达什么 | Bash/Read/Write/Grep 等权限门控工具、MCP 服务器 |
| Layer 3 权限层（Permissions） | Agent 被允许做什么 | settings.json、deny-first 规则体系、权限模式 |
| Layer 4 钩子层（Hooks） | 运行时强制执行什么 | PreToolUse / PostToolUse 钩子、自定义 Linter、结构测试 |
| Layer 5 可观测层（Observability） | 人类能看到什么 | 会话日志、成本追踪、自我验证循环 |

### 强制力分级（本页最重要的判断）

| 载体 | 性质 | 模型能否绕过 |
|---|---|---|
| CLAUDE.md / AGENTS.md / Skills | **Advice（建议）** | **能**——一次上下文截断、一次高置信度幻觉即可覆盖 |
| PreToolUse 钩子（退出码 **2**） | Enforcement | 不能 |
| settings.json 的 deny 规则 | Enforcement | 不能 |
| CI 质量门控 | 门控（提交/合并环节） | 不能（除非改 CI） |

> 口诀：**只有 AGENTS.md 的 harness = 只有交通法规、没有红绿灯和摄像头的道路系统。**

> **退出码 2 的注**：PreToolUse 退出码 2 阻断是 Claude Code hooks 的约定，出自该文转述；本次一手核实只到「hooks 是强制层」这一判断（Addy 原文："Hooks are what separate 'I told the agent to do X' from 'the system enforces X'"），未核实具体退出码。

## 三、三个调节维度（Birgitta Böckeler，martinfowler.com）——勿与「潘锦三层」混用

| 维度 | 调节对象 | 手段 | 成熟度 |
|---|---|---|---|
| 可维护性 Harness | 代码内部质量 | 重复代码、圈复杂度、覆盖率、架构漂移、风格；Linter/类型检查器可靠覆盖 | 最成熟 |
| 架构适应性 Harness | 非功能特征 | 性能、可观测性规范、安全编码；Fitness Functions 量化 | 中 |
| 行为 Harness | 是否按预期功能运行 | AI 生成测试质量参差 | **最难**：依赖 AI 验证 AI，信任链有根本缺陷，仍需大量人工测试与监督 |

> **作者更正（2026-12-06）**：该文把这三类归给 Martin Fowler（参考文献 [3]），实际作者是 **Birgitta Böckeler**（Thoughtworks Distinguished Engineer），发表于 martinfowler.com（2026-04-02）。Böckeler 原文的措辞也比「根本性缺陷」温和：行为 Harness 的问题是「对 AI 生成测试的信任过重，还不够好」+「我们还有很多要做」，并点名 approved fixtures 模式只是局部解法。

### 控制模型：Guides / Sensors × Computational / Inferential（Böckeler 一手核实）

| | 前馈 Guides（行动前引导） | 反馈 Sensors（行动后自纠） |
|---|---|---|
| 计算型（CPU，确定、毫秒级） | 测试/类型检查/Lint/结构分析；OpenRewrite 代码变换 | 预提交或 agent hook 跑 ArchUnit、Lint、类型检查 |
| 推理性（GPU，慢、非确定） | AGENTS.md、Skills | AI code review、LLM-as-judge、审查 skill |

- **缺一不可**：只有前馈 → 规则是否生效永远不知道；只有反馈 → 反复犯同样的错。
- 信号要「为 LLM 优化」：自定义 linter 消息内嵌修复指令 = 正向提示注入。
- **质量左移**：便宜快的检查放在提交前/集成前；贵的放集成后。
- **Harnessability**：强类型、清晰模块边界、框架抽象提升可驾驭性；greenfield 可先天设计，legacy「最需要 harness 却最难建」。
- 人的定位：好 harness 不追求完全消除人的输入，而是**把人的输入导向最重要的地方**。

> ⚠️ 与 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]] 的「认知 / 代码库 / 验收三层」**不是同一分类轴**：本篇是「调节目标」三维，潘锦那篇是「治理层次」三层。都叫「三层/三维」，引用时须点名。

## 四、双层 Harness（Builder / User）

| 层 | 谁构建 | 内容 | 可改性 |
|---|---|---|---|
| 构建者 Harness | 工具提供商（如 Anthropic） | Agent 循环、工具分发、权限系统、上下文压缩 | 黑盒，仅配置接口可调 |
| 用户 Harness | 工程团队 | CLAUDE.md、自定义 Linter、架构约束、反馈回路、Skills | **实践主战场** |

- 同一模型在不同 harness 里得分差异巨大：**Viv Trivedy 的团队**（Addy 原文 "Viv's team"，2026-04-19）仅改 harness，在 Terminal Bench 2.0 从第 30 名到第 5 名；Opus 4.6 在 Claude Code 内得分低于定制 harness，是 Addy 文中引用的 Viv / HumanLayer 数据点，不是 Addy 自己的分析结论。
- 结论：**模型提供智能，Harness 提供可靠性；模型相同时，用户 Harness 是唯一差异化变量。**

> 排名说法已由 Addy 原文核实（原文即 "Top 30 to Top 5"）；Terminal Bench 的原始评测数据本库未核实，按「该文称」理解。

## 五、传统文档 → Harness 制品转化表

| 传统文档 | Harness 对应制品 | 转化性质 |
|---|---|---|
| BRD 业务目标 | SPEC.md 的 Why/Vision 区块 | 浓缩保留 |
| PRD 功能列表 | 分阶段 Tasks 文件（每任务 **5–15 分钟**，可测试检查点） | 结构化拆解 |
| PRD 验收标准 | 可执行 BDD 场景 / 结构测试 | 可执行化 |
| PRD 非目标 | 显式约束声明（DO NOT CHANGE 保护模式） | 显式化 |
| TRD 架构规范 | 自定义 Linter + 结构测试（错误消息内嵌修复指令） | 机械化强制 |
| TRD 架构描述 | architecture.md 活体文档（CI 钩子检测漂移） | 持续同步 |
| 开发规范文档 | AGENTS.md 代码风格区块 | 示例化 |
| ADR 架构决策 | 版本化 ADR（仓库内） | **完整保留，地位提升** |

> 三个前提判断：模糊性无法被 Agent 推断（要可测量指标）、整体性叙述无法顺序执行（要分阶段可验收任务）、文档与代码分离等于不存在（必须进仓库）。ADR 是唯一原样保留者——记录「为什么」，AI 无法从代码推断。

## 六、两个正交维度：哪些工作属于 Harness Engineering

| | AI 可替代 | AI 不可替代 |
|---|---|---|
| **属于 HE** | Linter / Hooks / AGENTS.md 初稿 / architecture.md 初稿 / CI 门控 / MCP 配置 / 文档园丁 | 决定哪些约束值得编码、设计反馈信号语义、制定验收标准、ADR 权衡、判断介入时机 |
| **不属于 HE** | 业务代码、单测、重构（Agent 的输出物） | 产品战略、系统级架构权衡、安全威胁建模 |

> 一句话：**AI 可以执行，但无法定义「正确」；验收标准是 Harness 的「根」。**

## 七、三个误解

| 误解 | 事实 |
|---|---|
| 写 AGENTS.md 就是 Harness Engineering | 它只是 Layer 1 的意图层，是建议不是约束；必须有强制执行层（hooks / permissions / CI 门控） |
| Harness Engineering 是一次性工作 | 持续演化系统；Addy Osmani 的「**棘轮（Ratchet）**」原文是「**只在看到真实失败时加约束，只在强模型使其冗余时移除**」，每行可追溯一个失败案例——不是「只加不减」（该文转述有误）；Addy 还要求 AGENTS.md 保持**短**（HumanLayer 在 60 行以内） |
| 更大的上下文窗口会让 Harness 多余 | 窗口解决「能看到多少」，harness 解决「如何确保输出符合约束」，两个维度 |

## 八、OpenAI 百万行实验（实证）

数据：**5 个月 / 3 名工程师起步（后增至 7 人）/ 0 行手写代码 / 约 100 万行 / 约 1,500 PR / 人均日均 3.5 PR / 约为传统方式 10 倍**。OpenAI 原站直连 404，以上据第三方摘要交叉印证；「3 人」应补「后增至 7 人」（该文漏了后半句）。

| 原则 | 做法 |
|---|---|
| 设计环境，而非编写代码 | Agent 卡住时诊断「缺什么能力」，让它自己构建；人负责识别缺口 |
| 机械化执行架构约束 | 依赖方向（Types → Config → Repo → Service → Runtime → UI）写成 Linter，错误消息内嵌修复指令 |
| 仓库即唯一事实源 | Slack / Google Docs 里的知识对 Agent 等于不存在 |
| 可观测性接到 Agent | 经 Chrome DevTools Protocol 取 DOM 快照、日志、指标，让 Agent 自我验证 |
| 主动对抗熵 | 后台 Agent 定期清理低质生成物（AI Slop），清理吞吐量与生成同步扩展 |

## 九、与本库其他页的关系（含矛盾保留）

1. **与 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]] 的对立点 A：棘轮 vs 纠偏三问**
   - 本文：AGENTS.md 每行可追溯一个失败案例；棘轮「失败后加、冗余时移除」（转述稿误作「只加不减」，已按 Addy 原文修正）。
   - 潘锦：发现同类错误**严禁直接改 AGENTS.md**，先问「能改 API？能写 Lint？」，第 4 层应改得最少。
   - 保留双方。调和方向：**棘轮的「加」应加在能强制的那一层**（hooks / Lint / CI / 权限），AGENTS.md 只沉淀无法编码的偏好；否则「只加不减」等于让建议层无限膨胀。
2. **对立点 B：人工验收存废**
   - 本文：行为 Harness 最难，「AI 验证 AI」信任链有根本缺陷，**仍需大量人工测试与监督**。
   - 潘锦：几百 PR/天时逐行 review 不可行，团队**基本不再做人工 Code Review**。
   - 保留双方。适用条件不同：高频代码交付场景看吞吐与回滚率；Agent 效果/行为正确性要求高的场景必须人验收（上轮 [[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|汉松文]] 的「人验收 + 人工复核后放行」也站本文一边）。
3. **与 [[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering]] 原则 02 的张力**：本文「任务切到 5–15 分钟」 vs 原则 02「给 Agent 更长任务、跑 30 分钟以上甚至过夜」。辨析：粒度由**验证成本**与 Agent 可靠性决定——检查点足够细、验证足够快时，长任务同样可行。
4. **与 [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]]**：Loop 可视为 harness 的反馈回路/外环实践，而非更高一层；两者不是「改名」关系（术语由 **Viv Trivedy** 创造「harness engineering」一词，Addy 2026-04 写 harness、2026-06 谈 loop，是同一作者的两篇文章）。
5. **与 [[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|Harness Engineering：让 Agent 自主迭代优化业务 Agent]]**：同一范式的两种落法——本篇讲定义/架构/强制力，那篇讲评测闭环实践；那篇的「训练集/验证集 + champion-challenger」可视为**行为 Harness 的具体化**。

## 十、易错点

1. 把 AGENTS.md 当全部：没有强制执行层，规则只是建议。
2. 把 harness 当一次性工程：无棘轮、不随失败案例与模型升级演进。
3. 认为大上下文窗口让约束多余：窗口与约束是两个维度。
4. 把「Fowler 三个调节维度」与「潘锦三层结构」混为一谈。
5. 把 AI 生成的测试当独立验证：AI 验证 AI，信任链有根缺陷。
6. 把 Loop Engineering 当成 Harness Engineering 的改名。
7. 用治理层次表（认知/代码库/验收）替代强制力分级：**层级≠强制力**，同一层里既有 Advice 也有 Enforcement。

## 相关笔记

- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering（循环工程）]]
- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]
- [[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|Harness Engineering：让 Agent 自主迭代优化业务 Agent]]
- [[03.Engineering/Common_Area/AI/Claude Code|Claude Code]]
- [[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系]]
- [[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering（Kiro 10 原则）]]
- [`98.Raw/2026-12-06-harness-engineering-primary-sources.meta.md`](../../../98.Raw/2026-12-06-harness-engineering-primary-sources.meta.md) — 三篇一手来源的核实记录与差异清单
