---
tags:
  - type/note
  - AI编码
  - Coding-Agent
  - Skills
  - 工程治理
  - Harness
created: 2026-12-04
updated: 2026-12-04
status: done
source: 98.Raw/2026-12-04-zhihu-superpowers-工程纪律框架.md
---
# obra/superpowers — 用「技能 + 门禁」把工程纪律写进代理

> 来源：知乎文章《Superpowers 是如何成为 AI 编程代理所公认的工程纪律框架的？》（作者：带带科研，22 赞同，2026-12-04 抓取）。本文是**提纯版**：只留结构、决策表、门禁与风险，论证与原文表述见 [`98.Raw/2026-12-04-zhihu-superpowers-工程纪律框架.md`](../../../98.Raw/2026-12-04-zhihu-superpowers-工程纪律框架.md)（冲突以 raw 为准）。原文两张配图已本地化为 `99.Attachments/2026-12-04-superpowers-*.jpg`（raw 原文层未改动，故其首段仍写着「插图未抓取」）。
> 相关笔记：[[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]、[[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills]]、[[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系]]、[[03.Engineering/Common_Area/AI/Spec-Driven Development|Spec-Driven Development]]、[[03.Engineering/Common_Area/AI/Snippets|AI 编程环境五层概念]]、[[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]]

## 一句话结论

**代理的问题不是不够聪明，而是不够自律。** Superpowers 的解法不是更好的提示词，而是把「资深工程师编码前的动作」固化成**会话级门禁**：一旦检测到构建意图，先刹车（设计）→ 隔离（worktree）→ 拆微任务（计划）→ 逐任务换上下文（子代理）→ TDD → 代码审查 → 收尾。规范以 **Markdown 技能**承载，用 **Hooks** 在会话启动时注入，用 **Plugins** 适配多平台——同一套纪律复用到 8 个工具。

## 一、三层架构：物理分离，依赖倒置

| 层 | 目录 | 职责 | 设计要点 |
|---|---|---|---|
| Skills | `skills/<name>/SKILL.md`（15 个） | 行为规范与工作流 | 一份「可执行的过程文档」：YAML frontmatter 元数据 + 自然语言规范 + Graphviz DOT 决策图 + Red Flags 表格 |
| Hooks | `hooks/*.json` + `session-start`（bash，约 57 行） | 在会话节点注入上下文 | 不改代理，只在正确时机「喂」正确指令；`SessionStart` 匹配 `startup\|clear\|compact`，`async:false` 保证注入完成后才接用户输入 |
| Plugins | `.claude-plugin/`、`.cursor-plugin/`、`.codex-plugin/`、`.opencode/`、`gemini-extension.json` | 各工具加载适配 | 新增平台只改 Plugins + Hooks，Skills 层零改动 |

依赖倒置是关键：**Skills 不知道自己跑在哪个平台**，平台差异全部收敛到 `session-start` 的环境变量判断（`CURSOR_PLUGIN_ROOT` / `CLAUDE_PLUGIN_ROOT` / `COPILOT_CLI`），并输出三种 JSON 形状（Cursor `additional_context` snake_case、Claude Code `hookSpecificOutput.additionalContext`、其他平台 SDK 标准 `additionalContext`）。

## 二、技能库分布：一半以上在管「协作」

15 个技能中 **Collaboration 8 个（53%）**，Testing 2、Debugging 2、Meta 2、Philosophy 1（原文配图口径；正文技能表只列了 14 项——Testing 仅列 `test-driven-development`、Philosophy 类未展开，合计以配图的 15 为准，缺项待核）。这个比例本身就是论点：**瓶颈不是码写得不好，而是协作流程不规范**。

![[2026-12-04-superpowers-技能分布与框架象限.jpg]]

> 配图左：技能库分布（Collaboration 53%）；右：agentic 框架象限图——横轴强制性（Prescriptiveness）× 纵轴方法论完整度（Methodology Completeness），气泡大小为 GitHub stars。Superpowers 位于右上角「强制性高 + 方法论完整」。

| 类别 | 技能（触发时机 → 职责） |
|---|---|
| Testing | `test-driven-development`（任何功能/bugfix 前 → 强制 RED-GREEN-REFACTOR，铁律「没有失败测试就不许有生产代码」） |
| Debugging | `systematic-debugging`（四阶段根因分析）、`verification-before-completion`（声称完成前必须拿证据） |
| Collaboration | `brainstorming`（苏格拉底式提问，一次只问一个）、`writing-plans`（2–5 分钟微任务，含精确路径/完整代码/验证步骤）、`executing-plans`、`subagent-driven-development`（每任务换新子代理 + 两级审查）、`dispatching-parallel-agents`、`requesting-code-review`、`receiving-code-review`、`using-git-worktrees`、`finishing-a-development-branch` |
| Meta | `using-superpowers`（会话启动注入）、`writing-skills`（怎么写技能：TDD for Skills、3+ 组合压力场景、逐字捕获代理的借口、元测试、防弹验证） |

## 三、七阶段门禁流水线

| # | 阶段 | 硬性产出 / 门禁 |
|---|---|---|
| 1 | `brainstorming` | 探索上下文 → 一次一问 → 2–3 方案带权衡 → 分段获批 → 设计写入 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md` → 规格自审（占位符/矛盾/歧义/范围蔓延）→ **用户明确批准** |
| 2 | `using-git-worktrees` | 新建 worktree 分支作隔离区，跑 setup，验证测试基线干净 |
| 3 | `writing-plans` | 拆成 2–5 分钟微任务，每任务含文件路径 + 完整代码 + 验证步骤 |
| 4 | `subagent-driven-development` | 每任务派全新子代理；完成后①规格合规审查（审查者持怀疑态度，不信实现者报告）②代码质量审查 |
| 5 | `test-driven-development` | RED（测试必须先失败）→ GREEN（最小实现）→ REFACTOR（每步跑测试）；先写了代码就**删掉重写** |
| 6 | `requesting-code-review` | 任务间按计划做预审查，Critical 阻塞 |
| 7 | `finishing-a-development-branch` | 验证测试 → 给选项（合并 / PR / 保留 / 丢弃）→ 清理工作区 |

![[2026-12-04-superpowers-七阶段工作流与三层架构.jpg]]

> 配图上半：七阶段流水线（Brainstorm → Git Worktrees → Write Plans → Subagent Dev → TDD → Code Review → Finish Branch）；下半：三层架构（Skills 15 个 SKILL.md / Hooks 会话启动注入 / Plugins 7 个 IDE·CLI 适配器）。

> 反模式警告原文点名：「这太简单了，不需要设计」。**即使是一个单函数工具、配置变更，也必须走流程**——设计可以只有几句话，但必须被呈现并获批。

## 四、反合理化三件套（对抗「找借口跳步」）

| 机制 | 做法 | 作用点 |
|---|---|---|
| Red Flags 表格 | 列举代理常见借口（「我手动测过了」「这太简单」）并逐条预制反驳 | 让「合理化」在文档里就被堵死 |
| 铁律式措辞 | `NO PRODUCTION CODE WITHOUT A FAILING TEST FIRST` 这类绝对句 | 不留解释空间 |
| 说服原则 | 在 `writing-skills` 中引用 Cialdini《影响力》（权威/一致/稀缺）教人写约束 | 提高遵守概率 |

## 五、与同类框架的定位对比（原文引用第三方评测）

| 框架 | 定位 | 与 Superpowers 的关键差异 |
|---|---|---|
| Superpowers | 强制工作流 + 技能库 | 最强调 TDD 与子代理隔离；强制项最多 |
| Spec Kit | 规格驱动开发 | 4 阶段 `/specify → /plan → /tasks → /implement`，靠人机审批门禁 |
| BMAD Method | 全敏捷生命周期 | 12+ 角色（PM/架构师/开发/QA），适合 5–20 人团队 |
| Anthropic Skills | 技能目录 | 目录最广，但**没有方法论强制层** |
| Claude-Flow | 多代理编排 | Swarm 拓扑，配置复杂 |

第三方（Ry Walker）结论：**个人或 2–3 人团队首选**（几分钟装好就能获得全流程强制），**已有强开发纪律的团队可能觉得过度**。

> 象限定位见第二节配图右半：横轴强制性 × 纵轴方法论完整度，Superpowers 落在右上角；Anthropic Skills 偏「目录广、强制性低」，Claude-Flow 偏「编排强、方法论弱」。

## 六、可迁移的 5 条设计思想（本笔记的落点）

1. **三层分离**：规范（Skills）/ 注入（Hooks）/ 平台适配（Plugins）解耦，比给每个平台写提示词模板可持续。
2. **Markdown 即规范**：规范文档同时是机器指令，改规范 = 改 Markdown，不需要另建配置体系。
3. **流程门禁 > 提示词工程**：与其把提示词打磨得更能「说服」，不如让跳步在流程上做不到。
4. **子代理 = 上下文隔离容器**：不只是并行单元，更是防止长会话漂移的手段。
5. **测试技能，而非测试代码**：agentic 语境下「正确性」= 技能能不能挡住违规行为。

## 七、局限与风险（采用前必须知道）

| 风险 | 说明与应对 |
|---|---|
| 子代理上下文丢失 | 原文引 2026-01 的 issue #237：子代理可能看不到主会话注入的 `using-superpowers`，纪律性弱于主会话 → **别假设子代理继承了门禁**，关键约束要在任务提示里重申 |
| 简单任务 overhead | 单行修复/配置变更跑七阶段明显过重 → 按任务量级裁剪，但裁剪规则要显式写明，不要口头默认 |
| 供应链安全 | 原文引 Snyk 数据：36% 的技能存在提示注入漏洞，生态缺签名与沙箱 → 引入第三方技能前先读内容 |
| 平台差异 | 各平台 Skill 工具实现不同，一致性靠测试兜底 |
| 新平台成本 | 8 个平台适配仍需为每个新平台写 Hooks/Plugins |

## 八、与本库既有结论的关系（矛盾显式标注）

[[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]] 主张的投入优先级是：**架构/API > 静态检查 > 运行时与形式化验证 > 自然语言规则**，并明确「AGENTS.md 是大家改得最多、却应改得最少的一层」。

Superpowers 的重心恰好落在最后那一层：以 Markdown 技能为主体、靠 hooks 注入、用 Red Flags 和铁律施压。**两者不构成直接冲突，但优先级相反**——一种解释是适用条件不同：

- 有代码库可治理、有测试与类型系统可依托的团队 → 走「下沉」路线（Harness 笔记）；
- 面向个人开发者、跨 8 个工具的「过程纪律」交付 → 只能靠技能文档，因此要在文档层把门禁做到极致（Superpowers 路线）；
- 二者的交集是**门禁思想本身**：让跳步在流程上不成立，而不是靠提示词劝服。

> 本小节为本次消化时的判断（非原文），后续如有实操数据再修正。

## 九、待核实（原文数字未经一手核对）

原文自带引用标记但数据未逐项核对，且行文特征疑似 AI 生成，**引用前请以仓库实际状态为准**：

- Stars 203k+ / Forks 18.1k / Issues 142 / Contributors 32 / 最新版 v5.1.0（2026-05-04）；「7 个月 203k stars」「issue/star 0.07%」等比例话术。
- `test-driven-development` 的 SKILL.md「371 行 / 9.64 KB」、`writing-skills`「555 行」。
- 竞品 Stars（Spec Kit 71k、Anthropic Skills 73k、BMAD 37k、Claude-Flow 14k）。
- Snyk 的「36% 技能有提示注入漏洞」结论的原始出处与口径。
- 作者身份描述（Jesse Vincent = Request Tracker 作者、Perl 5 发布负责人）方向可信，但具体头衔表述未核。

## 相关笔记

- [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]] — 同一问题的「下沉」路线，优先级相反
- [[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills]] — 另一套技能化工作流（grill → research → plan → 实现）
- [[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系]] — AGENTS/CONTEXT/CLAUDE 的寄存位置与强制力
- [[03.Engineering/Common_Area/AI/Spec-Driven Development|Spec-Driven Development]] — Spec Kit 路线（对照第四节对比表）
- [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]] — 自动化外环；与「先做确定性约束再做自动化」互为前提
- [[03.Engineering/Common_Area/AI/Claude Code|Claude Code]] — 技能与插件在 Claude Code 侧的实际布局
