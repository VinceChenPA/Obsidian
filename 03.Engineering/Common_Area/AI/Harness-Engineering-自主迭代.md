---
tags:
  - type/note
  - AI编码
  - Harness
  - Agent-编排
  - 评测闭环
created: 2026-12-06
updated: 2026-12-06
status: done
source: 98.Raw/2026-12-06-zhihu-harness-engineering.md
---
# Harness Engineering：让 Agent 自主迭代优化业务 Agent

> 来源：知乎回答《Harness Engineering 的本质是什么？》（作者：汉松）。本文是**提纯版**：只留决策规则、阈值、清单与易错点，论证与原文表述见 [`98.Raw/2026-12-06-zhihu-harness-engineering.md`](../../../98.Raw/2026-12-06-zhihu-harness-engineering.md)（两者冲突以 raw 为准）。
> 相关笔记：[[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]]、[[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]、[[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering]]、[[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DSH 最佳实践]]

## 一句话结论

把研发流程从「人写代码」改成「**人定义目标、约束和验收；Agent 执行、验证、修复和交付**」——80% 的步骤交给 Agent，人只负责最难的两件事：**定义问题**与**验收**。而这件事的成效上限不由模型决定，由**可验证的评测集 + 稳定的评测环境 + 防作弊机制**决定。

## 口径澄清（读本文前必看）

本库 [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]] 的四层次表把 Harness Engineering 定义为「连接模型、工具、数据形成工作流」的**窄义层**（该表出自 runoob 二手整理）。本页与 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]、[[03.Engineering/Common_Area/AI/OpenCode-v2-架构深读|OpenCode-v2 架构深读]]（引 Anthropic“每个 harness 组件都是一条模型做不好的假设”）均采用**广义**定义：harness = 模型能力之外的整套脚手架与研发闭环，**自主迭代循环也在其内**。

两种口径不在同一坐标轴上，引用时须说明，勿混用。

## 一、人机分工（五步流程）

| 步骤 | 执行者 | 人的角色 |
|---|---|---|
| 定义问题 | **人** | 唯一不可让渡的起点 |
| 提出方案 | Agent | 审阅方向、否掉偏航方案 |
| 开发代码 | Agent | — |
| 进行测试 | Agent 自测 | **人验收** |
| 发布上线 | Agent | 人工复核后放行 |

推论：人的时间应从「点按钮、串流程」投向「定义问题 + 验收」；凡需人手动串联的环节（发布、启评测）都是待工具化的缺口。

## 二、落地三关

### 第一关：研发工具必须变成 Agent 可调用的能力

| 必须工具化 | 形态 |
|---|---|
| 开发代码 / 部署代码 / 发起评测 / 获取评测结果 | CLI 或 MCP / skill，**不能只有 GUI** |

任务 prompt 必须固化的配置清单：

- 环境（如预发）、指定 userid、代码库、分支（**禁止看其他分支**）
- 部署相关 skill、评测相关 skill（发起/下载/查进度）、结果分析 skill（**仅子 agent 使用**）
- 评测平台：api_key / domain_id / 评测任务 id / 创建人工号

> 判定：**如果某个环节还要人去点页面按钮，第一关就没过。**

### 第二关：长程任务防早停、空转、上下文打爆

四条执行约束（直接写进 prompt）：

| 约束 | 防的问题 |
|---|---|
| 不允许向用户提问，自行判断并持续执行 | 模型默认“请示领导”，打断自主流程 |
| 持续执行直到任务完成，禁止早停 | 跑 3 轮就宣称“差不多了” |
| 相同异常反复出现时不能机械重试，必须先分析 | 死循环空转 |
| 一次只专注做一件事 | 多目标 + 长上下文导致迷失当前目标 |

父子 Agent 拆分规范（复杂分析必须委托子 agent）：

- 父 agent **不 fork 当前上下文**，只给必要说明
- 子 agent 必须加载结果分析 skill
- 必须告知：当前轮次、champion 所在轮次
- 给子 agent 的指令要符合**它自己的角色视角**，不能沿用对父 agent 的指导口吻

### 第三关：评测闭环防 reward hacking 与策略退化

**reward hacking 的典型形态**：某个 case 扣分原因是「编造了无来源的‘降低 xx%’」，模型为拿分就在 prompt 里加一条只针对该 case 的硬规则「不得虚构降低 xx%」——把 edge case 硬编码、堆 few-shot 规则，等于作弊。

两道对策：

| 对策 | 做法 |
|---|---|
| **训练集 / 验证集分离** | 训练集可见问题、回答、打分理由、得分；**验证集只给总分**，逼策略泛化 |
| **champion-challenger 擂台** | champion = 未过拟合的历史最高分轮次；challenger = 本轮改动；**从 champion 出发改**，且必须在**各维度全面超过** champion 才能晋升 |

challenger 判定清单（含阈值）：

1. **总览粒度**：对比总分与各指标分变化
2. **得分行粒度**（case + 指标）：关键升降行逐条分析得失
3. 采信前必须同时看四项：
   - 训练 / 验证得分结合，判断是否过拟合
   - badcase 模式是否**真的**发生变化
   - 样本少本身有噪声，总分或单维**微小变化不作为有效信号**
   - 过滤量是否异常（**超过 35%**）

## 三、实证数据（该文给出的唯一一组实测）

- 自主运行 **17 小时**，完成 **16 轮**迭代，**1 轮**通过人工复核并上线
- 擂台晋升过程：round 1 基线 → 2（−0.0028 ❌）→ 3（−0.0155 ❌）→ 4（+0.0192 ✅ 晋升）
- round 1→2 领域外拒答类 case 涨分：`0.1→1.0`、`0.4→1.0`、`0.55→1.0`（多例）
- 迭代形态：第 1 轮**做加法**（任务分流 + 全面性框架 + 正确性细则），第 2、3 轮**连续做减法**（规则打架 → 删「全面性框架」→ 再删抑制规则与部分正确性细则），第 4 轮收敛达标

> 关键启示：**加规则不是解，减法也是迭代的一部分**；把“领域身份约束过硬”错判为“需要补知识”就永远修不好，正解是纠正任务分流逻辑。

## 四、起步清单

1. **造环境**：研发工具链全员 CLI 化（测试/部署/验证/查日志）；自主验证机制——功能类需求由**人**定义并验收功能测试，效果类需求核心是**评测集 + 自动化评测**。
2. **用顶级模型**：干不成往往是模型太差，而不是任务不可能。
3. **Skill 化**：先像带实习生一样手把手带做一遍，再让 Agent 把过程总结成 Skill，下次举一反三。

## 五、易错点 / 无银弹

| 易错点 | 说明 |
|---|---|
| 只盯模型、不盯评测集 | 16 轮里后 13 轮拿不到成绩，根因是评测标准不合理，错误反馈把 AI 带偏 |
| 忽略评测环境稳定性 | 评测失败反复重试，一晚上零进展；这类问题 AI 自己解决不了 |
| 以为 AI 能消灭复杂度 | 软件工程无银弹，**个体提效 ≠ 组织提效**（常说提效几倍，组织效率没快多少） |
| 阶段误判 | 作者判断：harness 工程**短期被高估、长期被低估**，会随 AI 基建与评测集进步释放 |
| 把 Loop Engineering 当全新发明 | 作者认为它“只是把大家的日常实践起了个新名字” |

## 六、与本库其他页的关系（张力辨析，非冲突）

- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]（潘锦）主张「克制一步登天搞全自动软件工厂，先把确定性约束做好是所有自动化的前提」。**与本页不矛盾**：本页最大教训正是评测集标准与评测环境这类确定性前提的缺失；差异在场景——代码交付看架构/Lint/回滚率，Agent 效果优化看评测集/验证集/防作弊。两页应互链为「同一原则的两种落地」。
- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]]：本页把它当作 harness 闭环的「下一步」（小循环 → 大循环）；Loop 页把它当独立的「自主闭环」层。参见上方口径澄清。
- [[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering]] 原则 02（最大化 agent 时间）、09（全生命周期用 agent）、10（持续调优配置）与本页同构。
- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DSH 最佳实践]]：「能交给子代理的就不占主线」与本页父子 agent 规范一致。
- [[03.Engineering/Common_Area/AI/Harness-Engineering-五层架构与强制力|Harness Engineering：五层架构与强制力]]：同一范式的**架构侧**——五层 harness（记忆/工具/权限/钩子/可观测）与 Advice vs Enforcement 的强制力分级；本页的评测闭环可视为其「行为 Harness」的具体化。

## 相关笔记

- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering（循环工程）]]
- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]
- [[03.Engineering/Common_Area/AI/Frontier-Engineering|Frontier Engineering（Kiro 10 原则）]]
- [[03.Engineering/Common_Area/AI/DeepSeek Harness 最佳实践|DeepSeek Harness 最佳实践]]
- [[03.Engineering/Common_Area/AI/Harness-Engineering-五层架构与强制力|Harness Engineering：五层架构与强制力]]
