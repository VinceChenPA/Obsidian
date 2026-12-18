---
tags:
  - type/note
  - AI编码
  - Matt-Pocock
  - Skills
created: 2026-12-08
updated: 2026-12-18
status: done
source: 98.Raw/2026-11-30-matt-pocock-skills-workflow-guide.md
---
# Matt Pocock Skills 工作流速查（8 张流程图）

> 来源：微信公众号「AI时代的呐喊与彷徨」《Matt Pocock Skills 工作流指南》（2026-11-30，图片版）。本文是**提纯版**：把 8 张图压成决策表与判断点，去掉版式与装饰；原文转写与全部卡片文字见 [`98.Raw/2026-11-30-matt-pocock-skills-workflow-guide.md`](../../../98.Raw/2026-11-30-matt-pocock-skills-workflow-guide.md)，原图见 [图 01–08](#原图)。
> 定位：这是**路由层**（什么情况用哪个技能、下一步去哪），技能本身的语义与版本沿革见 [[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills — AI 编码方法论]] 与 [[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|AI 工作流详解]]。
> **版本提示（2026-12-10）**：本篇基于 2026-11-30 的 v1.2.3 八图；「会走的月亮井」2026-11-24 另发 **v1.3.2 单张速查图**，见 [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-日常速查图（v1.3.2）|日常速查图（v1.3.2）]]——卡点表扩到 10 项、主线补 `pr` 可选收尾，与本文无结论冲突。
> **2026-12-18 上游复核（main `349eb10`，正式版 v1.3.2）**：正式插件仍为 27 项；本文 §八 的 `retro`/`implement-spec`/`pr` 与 `GLOSSARY.md` 更名均属实。补充：v1.3.0 移除了 `resolving-merge-conflicts`（无替代，本页未列）；`pr` 是 **model-invoked**；多上下文仓库用 `GLOSSARY-MAP.md` 指向各 `GLOSSARY.md`；上游 `ask-matt` 主线把 `pr` 排在 `code-review` 后、`retro` 前（仅需 PR 时），本页保留原图集顺序。
> 相关笔记：[[03.Engineering/Common_Area/AI/AI Workflow 编排（grill-with-docs × OpenSpec × Matt ticket flow）|AI 工作流编排]]、[[03.Engineering/Common_Area/AI/Spec-Driven Development|Spec-Driven Development]]、[[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]

## 一句话结论

整套技能只有一条主干：**先把需求问清（grill）→ 按会话容量决定"直接做"还是"写规格拆任务"→ 实现后用新上下文审查 → 复盘**。其余技能都是这条主干的**入口分流**（已有项目、卡住、跨会话）与**专项回路**（故障、反馈、方向、架构）。

## 一、主链路与唯一分叉点

```
想法 → grill-with-docs 讨论需求 ──(需验证)──⇄ prototype
            ↓
      一次会话能做完？
       ├─ 能  → implement
       └─ 不能 → to-spec → to-tickets → 逐项/并行实现
            ↓
        code-review → retro 复盘
```

| 判断 | 判据 | 走法 |
|---|---|---|
| 一次会话能做完？ | 需求已清、改动集中、无需跨会话交接 | **能**：`implement` 直接做 |
| | 需要多会话、多任务单并行、或要留 spec 给他人 | **不能**：`to-spec` → `to-tickets` → 实施 |
| 需求"要试过才知道"？ | 说不清 UI/交互/方案取舍 | 走 `prototype` 一次性验证，再回需求讨论 |
| 原型在另一会话做？ | 需要腾出干净上下文 | `handoff` 写下问题 → 新会话 `prototype` → `handoff` 带回结论 |

## 二、新项目启动三件套

1. **建 Git 仓库**（技能都假设有版本控制与 git 历史）
2. **`setup-matt-pocock-skills` 配置项目**——只配三样：任务位置（issue tracker）、分诊标签（triage labels）、文档位置（domain docs / ADR）
3. **`grill-with-docs` 讨论需求**——产出 `GLOSSARY.md`（术语表）+ `docs/adr/`（决策记录）

> 顺序不可换：没配置就跑 `to-spec`/`triage`，技能不知道任务写哪、标签叫什么。
>
> **2026-12-18 上游细节**：`setup-matt-pocock-skills` 现在不是固定三问——工单位置必问；标签只在已装 `triage` 时问（并在 GitHub/GitLab 创建缺失的映射标签）；文档布局单上下文默认落 `GLOSSARY.md` + `docs/adr/` 不问，仅发现多个 bounded context 才问 `GLOSSARY-MAP.md`。写入 `CLAUDE.md`（若存在）否则 `AGENTS.md`，两者都无才问用户。

## 三、从规格到第一版：两条实施路径

| | `implement` | `implement-spec` |
|---|---|---|
| 粒度 | 一次一张任务单 | 整份规格（全部 ticket） |
| 会话 | 每张任务单**各开新会话** | 一个会话内按依赖调度 |
| 依赖 | 人工按顺序喂 | 按阻塞边并行，汇入**集成分支** |
| 适用 | 手工推进、需要逐步检查 | 依赖图清晰、可以放手跑 |
| 收尾 | 内部驱动 `tdd`，结束跑 `code-review` | 全量落同一分支后 `code-review` |

两条路径之后都是 `tdd` → `code-review` → `retro`。

## 四、已有项目从哪开始（按工作类型选入口）

| 工作类型 | 入口 | 下一步 |
|---|---|---|
| 新功能 | `grill-with-docs` | 判「任务大小」：小 → `implement`；大 → 写规格、拆任务 |
| 明确的小改动 | `tdd` | → `code-review` |
| 疑难故障 | `diagnosing-bugs` | → 修复 → `retro` |
| 外部反馈（issue/PR） | `triage` | → `implement` |

四类专项的固定回路：

- **故障诊断**：可靠复现 → 修复 → 回归测试（复现不了就别改代码）
- **外部反馈**：核实 → 分诊 → 补信息 ／ 代理处理 ／ 人工处理 ／ 不处理（四条出口，"不处理"是合法结论）
- **方向模糊**：列出待决问题 → 逐个决策 → `to-spec`（`wayfinder` 的决策图）
- **代码维护**：扫描结构 → 选择改进点 → `grill-with-docs`

## 五、卡住时：先判断"缺什么"，再选技能

| 缺什么 | 技能 | 产出 |
|---|---|---|
| 缺资料 / 一手事实 | `research` | 带来源的研究笔记 |
| 需要问别人才能定 | `to-questionnaire` | 问卷 |
| 需要人工操作（凭据、面板、迁移） | `wizard` | 交互式向导脚本 |
| 没听懂 | `wait-what` | 用术语表词汇通俗重讲 |
| 要交接工作 | `handoff` | 交接文件（仅跨 harness/目录/同事） |
| 需要持续学习 | `teach` | 跨会话学习与练习 |

## 六、继续当前会话还是开新会话

判断入口始终是「**下一步需要哪些信息？**」

| 情况 | 做法 |
|---|---|
| 下一步沿用刚才的讨论 | 继续当前会话 |
| 任务单已自足（信息都落在文件里） | 开新会话 |
| 仍需前文、但会话过长 | 压缩上下文（`/compact`） |
| 换目录、工具或协作者 | `handoff` 交接 |
| 只需独立调查结果 | 委派子代理 |

> Claude Code 对应 `/clear`（清空）与 `/compact`（压缩）；智能区约 15 万 token，超了宁可新开。

## 七、情境 → 技能速查

| 情境 | 技能 | 情境 | 技能 |
|---|---|---|---|
| 首次配置 | `setup-matt-pocock-skills` | 审查分支 | `code-review` |
| 讨论想法 | `grill-with-docs` | 开发复盘 | `retro` |
| 原型验证 | `prototype` | 诊断故障 | `diagnosing-bugs` |
| 写规格 | `to-spec` | 分诊反馈 | `triage` |
| 拆任务 | `to-tickets` | 探索大型项目 | `wayfinder` |
| 做一张任务单 | `implement` | 改善代码结构 | `improve-codebase-architecture` |
| 实施整份规格 | `implement-spec` | 选择下一步 | `ask-matt` |
| 测试驱动开发 | `tdd` | 写 PR 描述 | `pr` |

## 八、与库内 v1.2.3 笔记的三处差异（重要）

本图集（2026-11-30）比库内 [[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills]] 的 v1.2.3（2026-09-06）基线条目更新。已对本机上游镜像 `github_repos/skills`（2026-10-18 同步至 `49dd158`）核对，以下三项**在上游确实存在**，不是图作者自创（2026-12-18 再对上游 main `349eb10` 复核仍属实）：

1. **新增 `retro`（开发复盘）**：回读会话日志，从导航指针、自动化检查、编码标准、AGENTS.md 瘦身、工具开销、无效指令、信息可达性六类找改进点；默认**把规则变成检查**（linter/CI 钩子），只有真正需要判断的部分才写进 `CODING_STANDARDS.md`。属 user-invoked（`disable-model-invocation: true`）。
2. **新增 `implement-spec`**：与 `implement` 分工如上表——`implement` 一次一张单、`implement-spec` 一次整份规格并落**单一集成分支**。
3. **新增 `pr`**：写 PR 正文的技能（credits 标注来自 Humanlayer 的 show-me），要求三件事：小图展示改动、前后对比证明有效、说明是否容易撤销。

另一处术语变更：**`CONTEXT.md` 已被 `GLOSSARY.md` 取代**（上游 `domain-modeling` 现写 `GLOSSARY.md` + `GLOSSARY-FORMAT.md`；2026-12-18 复核补充 `GLOSSARY-MAP.md` 多上下文索引；v1.3.0 起全链路更名）。旧笔记中「CONTEXT.md 是体系基石」的表述保留但已过时——含义不变，只是文件名改了。

## 九、易错点

- **`grill-with-docs` 不是"问问题"而是"问问题 + 落文档"**：没有 `GLOSSARY.md`/ADR 产出时，等于跑了一次 `grill-me`，后续所有技能都少了共享词汇。
- **`to-spec` 前先确认会话容量**：能一次做完的活写 spec 是纯开销；只有跨会话/多人/多任务才值得。
- **`handoff` 不是"续聊"工具**：同目录同工具只是上下文长了，用 `/compact`；跨 harness/目录/同事才 handoff。
- **`retro` 的产出是环境改进，不是代码改动**：别把它当 code-review 用。
- **`triage` 允许"不处理"**：分诊的价值是关掉噪声，不是把所有反馈都排进队列。

## 原图

![[99.Attachments/matt-pocock-flow-01.webp|01 从想法到交付]]
![[99.Attachments/matt-pocock-flow-02.webp|02 从空仓库到需求清晰]]
![[99.Attachments/matt-pocock-flow-03.webp|03 从规格到第一版]]
![[99.Attachments/matt-pocock-flow-04.webp|04 已有项目从哪开始]]
![[99.Attachments/matt-pocock-flow-05.webp|05 四类专项工作流]]
![[99.Attachments/matt-pocock-flow-06.webp|06 卡住时你缺什么]]
![[99.Attachments/matt-pocock-flow-07.webp|07 继续聊还是开新会话]]
![[99.Attachments/matt-pocock-flow-08.webp|08 情境与技能速查]]
