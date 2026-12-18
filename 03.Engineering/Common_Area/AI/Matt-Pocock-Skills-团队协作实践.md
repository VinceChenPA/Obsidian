---
created: 2026-12-11
updated: 2026-12-18
tags:
  - type/note
  - ai-agent
  - matt-pocock-skills
  - spec-driven
  - team-workflow
status: done
source: 98.Raw/2026-12-11-matt-pocock-skills-team-collaboration.md
---

# Matt Pocock Skills 团队协作实践

> 一句话：**单人玩这套 skill，变的是「谁执行、在哪执行、执行完怎么交接」——把前半段（决策/方案/规格/工单）的产出移出代码仓库、放进远程工单系统，再用 Worktree 工作区与分层 PR 评审接住多人并行。**

> 来源：知乎《Matt Pocock Skills 进阶用法与团队协作实践》（给力盐的AI世界，抓取 2026-12-11）。这是上一页 [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-日常速查图（v1.3.2）|日常速查图]] 的续篇，聚焦多人 / 多仓库场景。

> **2026-12-18 上游复核（main `349eb10`，正式版 v1.3.2）**：四个决策点、四条路径、PR 三段式与当前技能口径一致（`pr` 模板为 Summary / Evidence / Merge Danger；`implement-spec` 为单仓库 + 单集成分支 + 按依赖前沿给子代理各开 worktree，默认只开 draft PR 或不开）。按当前上游 SKILL 修正两处来源细节：
> - `setup-matt-pocock-skills` 不再固定三问：A 工单位置必问；B 标签仅在已装 `triage` 时问（main 已会在 GitHub/GitLab 自动创建缺失的映射标签）；C 文档布局单上下文默认落 `GLOSSARY.md` + `docs/adr/` 不问，仅发现多个 bounded context 才问是否用 `GLOSSARY-MAP.md`。写文件规则是「已有 `CLAUDE.md` 改它，否则 `AGENTS.md`，两者都无才问用户」。
> - 默认映射是五个状态标签（`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human` / `wontfix`）；`bug` / `enhancement` 是 `triage` 使用的两个分类角色，不在 `setup` 生成的 `triage-labels.md` 五行默认映射表内。上游 `docs/engineering/setup-matt-pocock-skills.md` 仍写「不创建标签」，与 SKILL/changelog 不一致，以 SKILL 为准（文档滞后）。

## 范围边界

- 覆盖：**需求澄清 → PR 合并**。
- 不覆盖：部署、上线、监控、运维（上一页那个官网的"上线"是另做的）。

## 按产出切两段（整套方法论的分界线）

| 阶段 | 负责什么 | 产出落在哪 | 谁负责 |
|---|---|---|---|
| 前半段（澄清与规划） | 决策、方案、规格、拆分 | **工单系统里的 issue** | 方案负责人 |
| 后半段（实现与交付） | 实现、测试、评审、交付 | **代码仓库的提交与 PR** | 实现者、评审者 |

- 切分依据不是步骤多少，是产出物落在哪。
- 四个决策点本质上都在问同一个问题：**前半段的工作是否已完成**。
- 两段的执行者常常不是同一批人（单人时才会重合）。

## 四个决策点（选错返工成本最高）

| 决策点 | 判断 | 依据 |
|---|---|---|
| **wayfinder vs grill** | 技术路线明确、一个会话能定方案 → 直接 `grill-with-docs`/`grill-me`；路线不明或超两个会话 → 先 `wayfinder`，**地图做完直接进 `to-spec`** | wayfinder 产出决策而非代码；做完再 grill 等于重做讨论 |
| **grill-me vs grill-with-docs** | 仓库内、需维护 `GLOSSARY.md`/ADR → 带 docs；仓库外、跨项目、口头对齐 → `grill-me` | 底层都是 grilling，差别只在是否落文档 |
| **to-spec vs to-tickets** | `to-spec` **可跳**（方案已细 / 单人 / 无需跨会话传递）；`to-tickets` **不可跳** | to-spec 不提问、只综合；to-tickets 会确认粒度 / 阻塞 / 合并拆分 |
| **implement vs implement-spec** | 按工单逐个 → `implement`（每张独立上下文）；单仓库一次做完 → `implement-spec`（按依赖图并发） | implement-spec 硬前提：**单一仓库 + 一个集成分支**，跨仓库不成立 |

关键纠正：

- **spec ≠ 工单**。「目标是让发布可回滚」是 spec；工单必须是「写目录切换脚本，验证发布失败时线上仍指向上一版产物」这种可独立验收的形式。
- **tdd 不是独立阶段**，是 implement 的内部步骤（红-绿-重构）；只有单独验证某行为才手动 `/tdd`。
- wayfinder 的决策地图不是实施清单：那些「是动作、不解锁任何决定」的条目应撤掉。

## 四条典型路径（按任务规模，不按任务类型）

| 规模 | 路径 |
|---|---|
| A 一个会话能完成并演示 | `grill-with-docs → implement（内含 tdd + code-review）→ pr` |
| B 两到五个会话、路线明确 | `grill-with-docs → to-spec → to-tickets → implement × N → 合并前再 code-review → pr → retro` |
| C 关键决策未定 / 跨多模块 | `wayfinder → to-spec → to-tickets → implement 或 implement-spec → 合并前 code-review → pr → retro` |
| D 跨多个代码仓库 | `父会话 grill-me → 主仓库 to-spec、to-tickets → 各仓库 implement、code-review、pr → retro` |

- A/B 的唯一区别：是否需要 spec + 工单来做**跨会话的上下文载体**（超过两三个会话，方案必然在中断后丢失）。
- **code-review 出现两次不是重复**：implement 每张工单一次，合并前再一次（集成分支改动、多人经手、跨工单影响，单看一张看不出）。
- **retro 复盘的是开发环境与协作方式**，不是代码；产出三类：重复性错误→自动检查、判断类问题→规范、代码导航→文档索引。

## 单仓库初始化：`/setup-matt-pocock-skills`

每仓库执行一次，会问三个问题：

1. **工单记在哪**：自动检测 remote 平台 + 已登录 CLI，给出推荐（GitHub→`gh`、GitLab→`glab`、自建→Other）；没有仓库则本地 `.scratch/` markdown。走 Other 要写清"哪个命令建单、正文怎么传、标签怎么打"→ 写入 `docs/agents/issue-tracker.md`。
2. **标签用默认值**：五个状态标签 + `bug`、`enhancement` 两个分类标签，共 7 个，建好后 triage 才能直接用。
3. **Agent skills 段落写进哪个文件**：**DSH 选 `AGENTS.md`**（它优先读取该文件）。

- 写完先展示再落盘：`AGENTS.md` + `docs/agents/` 下三个文件，确认后写入但**不提交**，留 `git diff` 检查。
- 跳过这步的代价：triage 与 to-tickets 找不到标签定义和工单命令时，会在实现到一半时反问你一堆问题。

## 跨仓库：最容易错的是工作目录

| 阶段 | 目录 | 原因 |
|---|---|---|
| 跨项目方案、决策 | 上层工作目录或主仓库 | 不绑定仓库（grill-me 无状态） |
| 规格说明、工单 | 主仓库 | 工单系统按仓库配置，上层目录通常没配 |
| implement、tdd | 各自的代码仓库 | 各有 AGENTS.md、测试命令、分支 |
| code-review、pr | 各自的代码仓库 | 仓库级操作 |
| retro | 父会话或主仓库 | 复盘对象是协作方式 |

四条固定规则：

1. **上层只做规划、拆分和编排，不执行 implement。**
2. 主仓库 = 第一个阻塞项所在仓库，或持有核心契约（接口定义 / 数据结构 / 公共库）的仓库。
3. 每张工单写明：仓库、工作目录、被谁阻塞。
4. 子 agent 的工作目录指向具体仓库，父会话只汇总结果。

- 前提：上层目录不是 Git 仓库时**不要在那里 setup**——setup 要在主仓库执行，或改用本地 markdown 工单。
- 这套规则只对前半段有意义；后半段都是仓库级操作。

## 工单 = 共享任务图，不只是存储

| 放哪 | 换终端可见 | 团队共享 | 与代码历史解耦 | 工单级认领与阻塞 |
|---|---|---|---|---|
| 本地 `.scratch/` | 否 | 否 | 是 | 否 |
| 提交进 Git（GSD `.planning/`） | 是 | 是（需 pull） | 否 | 否 |
| **远程工单系统** | 是 | 是 | 是 | 是 |

GSD 的 `.planning/` 方案代价：大量非代码提交、合并冲突、PR 混入规划文件；`planning.commit_docs` 可退回本地（又失去共享），`/gsd-pr-branch` 只过滤 PR 噪音。

工单系统的四项职责（缺一项就退回"文档存储"）：

1. **认领**：开工先 assign 给自己。
2. **进度**：`ready-for-agent` → 进行中 → 完成。
3. **依赖**：`blocked by` 连成图，只有阻塞全解除的那批（**frontier**，可执行前沿）才能开工。
4. **验收**：每张工单有验收标准，可独立演示。

- 前提：**只有工单系统是远程时才成立**；本地 markdown 是单机状态，换终端/换人看不见。
- 跨仓库要在主仓库建一张 **umbrella issue**，各仓库工单挂在总 issue 下，否则全局进度无人可见。

## PR 与评审：按变更风险分层

| 变更类型 | 评审 | 合并 |
|---|---|---|
| 低风险（文档、测试、注释、文案） | 作者自检 + CI 通过 | 有合并权的作者或 owner |
| 一般功能 / 缺陷修复 | ≥1 名 owner 或评审者 Approve | 有合并权的 owner 或合并者 |
| 高风险（认证、权限、计费、数据迁移、基础设施、安全、对外 API） | ≥1 名**独立**评审者 Approve，建议 2 人 | 有合并权者，建议评审与合并分离 |
| 紧急修复 | 授权人先合并，事后 1 个工作日内补评审并记录原因 | 授权合并者 |

两条硬规则：

- **作者自检 ≠ 独立评审**：作者不能给自己 Approve。
- **批准后又 push，批准失效**：diff 变了；要么定「批准后不再修改」，要么每次 push 重新批准。

PR 描述固定三段：

1. `Summary`：改了什么
2. `Evidence`：改前改后的测试结果或截图
3. `Merge Danger`：**单向门**（不可逆，需认真评审）还是**双向门**（可回滚）

合并前四项一起确认：批准数满足、CI 通过、无未解决的 blocking comment、工单已关联。**合并方式团队统一一种**（merge / squash / rebase 不混用）。

## 九条常见错误

| 做法 | 问题 | 改成 |
|---|---|---|
| 直接 `/implement` | 方案未对齐，返工 | 先 grill |
| 所有任务都先上 wayfinder | 过度规划，成本翻倍 | 只用于高不确定、跨会话任务 |
| 把 to-spec 当工单列表 | spec 不能直接执行 | 再跑 `to-tickets` |
| 跳过 to-tickets 做大型任务 | 无阻塞关系，顺序会乱 | 先拆分、标阻塞 |
| 跨仓库用 implement-spec | 它假设单仓库单分支 | 各仓库分别 implement |
| 在父目录 implement | 不是 Git 仓库，无测试命令/分支 | cwd 指向具体仓库 |
| 跳过合并前 code-review | 集成阶段问题没人看 | implement 内置一次 + 合并前一次 |
| 把 tdd 当独立阶段 | 测试与实现脱节 | 交给 implement 驱动 |
| to-tickets 未确认即发布 | 粒度/阻塞可能是错的 | 先回答它的三个确认问题 |

- 前五条是**顺序错误**（同段内，代价当下可见）；后四条是**层级错误**（两段之间，合并后才暴露）——该分类为原作者的归纳，非原文。

## 速查

| 你的情况 | 走这条 |
|---|---|
| 一个会话能完成 | `grill-with-docs → implement → code-review → pr` |
| 多个会话、路线明确 | `grill-with-docs → to-spec → to-tickets → implement → code-review → pr → retro` |
| 路线不明 / 跨多模块 | `wayfinder → to-spec → to-tickets → implement/implement-spec → code-review → pr → retro` |
| 跨多个仓库 | 父会话 `grill-me` → 主仓库 `to-spec`/`to-tickets` → 各仓库 `implement`/`code-review`/`pr` |
| 只修一个缺陷 | `diagnosing-bugs → tdd → code-review → pr` |
| 接到外部 issue | `triage → implement → code-review → pr` |

角色分工（可兼任）：

| 角色 | 主要 skill |
|---|---|
| 技术负责人 | wayfinder、grill-with-docs、to-spec、to-tickets |
| 实现者 | implement、tdd、code-review、pr |
| 评审者 | code-review |
| 跨项目协调者 | 父会话 grill-me + 子 Agent 编排（每个子 Agent 固定一个仓库） |
| 复盘负责人 | retro |

一句话总结：**先澄清需求再写规格，先拆工单再写代码，每张工单执行 tdd，每个仓库执行 code-review 与 pr。**

## 与库内其它笔记的关系

- [[03.Engineering/Common_Area/AI/Matt-Pocock-AI-工作流详解|Matt Pocock AI 工作流详解]]：单人六步主干（grill → to-spec → to-tickets → implement → code-review）；本页是团队/多仓库版本，补充决策点、四条路径、目录规则、工单任务图与 PR 分层。
- [[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills — AI 编码方法论]]：skill 全景与 GLOSSARY.md（原 CONTEXT.md）/ ADR / docs/agents 文件体系；本页的 `setup-matt-pocock-skills` 问题即落在这些文件上。
- [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-日常速查图（v1.3.2）|Matt Pocock Skills 日常速查图（v1.3.2）]]：上一篇，单图入口分流。
- [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree 概念模型]]：路径 D 的"各仓库并行"与 Orca 的工作区隔离同源。
- [[03.Engineering/Common_Area/AI/Orca-多Agent工作台|Orca 多 Agent 工作台]]：同为多 Agent 编排，Orca 用产品界面表达「父会话/子 Agent 固定仓库」，本页用命令与目录规则表达。
