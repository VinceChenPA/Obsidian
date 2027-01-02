> 来源：Researcher 定稿研究报告《Home Repo 知乎高互动内容增量研究报告》（2027-01-02，知乎 MCP 检索与抓取）
> 审定：主人要求结合知乎内容丰富 Home Repo 知识（2027-01-02）；本文件为 Researcher 交付报告原文，未删改
> 原始副本：/home/vince/work/oc_ws/research/2027-01-02-home-repo-zhihu.md
> 用途：raw 层原始来源；提纯内容并入 03.Engineering/Common_Area/AI/Matt-Pocock-Home-Repo-理念与实践.md
# Home Repo 知乎高互动内容增量研究报告

检索日期：2027-01-02（CST）  
检索方式：知乎 MCP（`zhihu_search` 检索 12+ 组关键词；`zhihu_fetch` 抓取并通读 10 篇专栏文章 + 1 篇回答）  
研究目的：在已有《Matt Pocock 的 Home Repo 理念与实践应用研究报告》（2027-01-02 修订版，下称“现有报告”）基础上，补充知乎社区对 Home Repo 的增量观点、落地细节、反例与边界。  
范围：仅收与 Matt Pocock 的 Home Repo Pattern 直接相关，及其“跨工具共享规则/skills、AGENTS/CLAUDE、多仓 worktree”直接相关的实践；不收“yum home repo”“Android repo 工具”“Git 仓库基础”等同名无关内容。  
研究本身只读，未修改任何知识库文件或配置。

## 摘要（一页以内）

1. **“高赞回答”的可得性**：知乎 MCP 本次**没有检索到以 Home Repo 为题的专门问答（Question/Answer）**；直接讨论 Home Repo Pattern 的中文内容主要是 3 篇专栏文章（鸟窝、鹏鹏场、feisan）。另有 1 篇直接经验型回答（AI实验室，关于 Claude Code vs Codex 共用 AGENTS/CLAUDE）和若干跨工具规则共享、worktree 实操的高质量文章可作为增量。**知乎 MCP 未返回赞同数/评论数**，仅返回作者权威等级（authority_level）与随查询波动的 ranking_score；因此本报告不能确认“高赞数”，只能按相关性、内容质量与可得权威字段选取，并如实注明。
2. **最大增量 1——跨工具共享层的具体做法与坑**：Home Repo 的“共享 skills/AGENTS.md”落地到多 Agent 时，需要“单一真身 + 每个 Agent 的轻入口（软链/同步工具）”：谢彦给出各工具目录映射；测试逆转大师揭示安装器的“Symlink”常常把工具入口链到 `.agents/skills` 的**副本**而非源目录；尹延给出 AGENTS.md/CLAUDE.md 单主干+薄适配、CI 漂移检查与密钥边界；恒星点评 skillshare 的链接/复制、冲突、空源保护与“后保存者赢”风险。
3. **最大增量 2——规则文件与多工具兼容的细节**：AI实验室的亲测（3 仓、Codex+Claude Code 混用 2 个多月）显示约九成规则是项目共性，真正按模型分的每仓只有 3–5 行；其做法是 **AGENTS.md 主干 + CLAUDE.md `@AGENTS.md` 薄引用 + 少量工具专属尾巴**，并记录了一次因 AGENTS.md 与 CLAUDE.md 测试命令不同步导致 agent 乱改依赖的事故。武子康则提醒：`@AGENTS.md` 是 Claude Code 专属导入语法，Codex 不会解析；Codex 同目录最多读一份指令文件（override > AGENTS.md > 备用名），不能假设“复制/引用同一段文字 = 两个加载器行为一致”。
4. **最大增量 3——中文社区的变体与适用边界**：鸟窝记录 X 评论区多种形态（start repo、公司“壳工程”按任务建工作区、在各自隔离仓启动并用“向内指针”指回主仓）；Matias 提醒别搬空子仓 AGENTS.md，否则主仓会变成例外清单；feisan 强调**只改单个仓库的任务仍可在原仓启动**、Home Repo 只补入口不能替代 monorepo、能访问目录 ≠ 技能被发现；鹏鹏场给出规则的归属判断法（“想想它下次会因为什么而改”）与“带何时读”的入口地图写法，并建议用一张真实跨仓需求单做 2–3 仓最小试点。
5. **最大增量 4——worktree 与多仓 submodule 的运维细节**：maomeme-AI 列出 worktree 常被忽略的坑（`.env`/`node_modules` 不随 worktree、端口冲突、同一分支不能双检出、清理与 `prune`）；百度Geek说说明多仓 submodule 下 worktree 需额外初始化子模块、REQ-ID 并发可用“建分支”做互斥；闲云野鹤的 binder+submodule 方案给出 2–6 仓适用边界和“禁止 AI 改 `.gitmodules`”约束；并提醒 submodule 多 worktree 支持不完整。
6. **对本机**：现有报告“自研私有技能可进 Home Repo”的落地，可参考“唯一真身放 Home Repo（或独立公共仓）→ 在 `~/.agents/skills/<name>` 放软链入口”的模式；本机当前约 57 项技能均在 `~/.agents/skills`，`~/.claude/skills`、`~/.config/opencode/skills` 不存在；修改 `~/.agents/skills` 属于工作区外的用户级改动，需主人确认，且应先用 `ls -ld`/`readlink` 验证链路、新开会话验证加载。本次未做任何改动。

## 一、检索方法与数据可得性

- **检索查询**：`home repo Matt Pocock`、`home repo 模式 AI 编程`、`AI coding 多仓库 home repo`、`Codex Claude Code 多仓库 单一入口`、`如何评价 Matt Pocock Home Repo`、`Home Repo 好用吗 知乎`、`多仓库 AI Agent 共享规则 入口 知乎 回答`、`多个仓库 共用 CLAUDE.md skills 怎么管理`、`一个项目 多个仓库 AI 编程 怎么让 AI 知道`、`跨仓库 开发 AI Agent 最佳实践`、`多仓库 管理 Codex Claude Code 知乎`、`多仓库 单一入口 AI 编程 坑` 等。
- **检索结果概况**：去重后约 58 条；其中与 Home Repo 直接相关的文章 3 篇；与“跨工具共享规则/skills、多仓 worktree、submodule”直接相关的高质量文章/回答约 10 篇；其余为 yum repo、Android repo、同名的 HomeKit/家居、泛 AI Coding 等，已排除。
- **互动数据限制**：知乎 MCP 的 `zhihu_search` 返回 `authority_level`、`ranking_score`、`author_badge_text` 等字段，但**不返回赞同数、评论数、收藏数**；`zhihu_fetch` 仅返回标题、作者、发布时间、链接与正文。`ranking_score` 随查询词变化（同一文章在不同查询下约 0.8–1.6 不等），**不能当作赞数或热度绝对值**。本报告表格中记录的是 MCP 可得的权威等级与排序分快照，无法确认的数据已标注。
- **抓取完整度限制**：连玉君文章在知乎正文指向外部 lianxh.cn，抓取内容只到引言；尹延、百度Geek说文章抓取有截断；其余核心文章均通读正文。
- **证据分级**：
  - **亲测/经验**：AI实验室回答（自述 3 仓 Codex+Claude Code 混用 2 个多月、含一次漂移事故）；其余多为方法设计、源码阅读或社区观察。
  - **方法/方案**：谢彦、尹延、武子康、鹏鹏场、测试逆转大师等为作者整理的实施方法或源码/文档分析，未提供对照实验。
  - **转述/整理**：鸟窝（翻译 Matt 推文/文章 + 摘录 X 评论区）、feisan（综合 Matt 文章/视频 + 社区资料）。
  - **单一第三方源码阅读**：恒星对 skillshare v0.38.10 的 review，非独立实测。

## 二、高相关回答/文章清单（检索快照：2027-01-02）

> 说明：未找到以 Home Repo 为题的专门知乎问答；“回答”列仅为内容类型（Article/Answer）。互动数据为 MCP 可得字段，非赞数。

| # | 作者 | 类型 | 标题 / 问题 | 发布/编辑时间 | 可得互动/权威数据（快照） | 链接 | 核心观点 / 增量 |
|---|---|---|---|---|---|---|---|
| Z1 | 鸟窝 | Article | Home Repo 模式:把 Agent 的家安在一个仓库里 | 2026-11-13 10:15 | authority=3；ranking≈1.37–1.55（随查询变化） | https://zhuanlan.zhihu.com/p/2104517755328382237 | 最早中文全文转述 + setup prompt 翻译；摘录 X 评论区：start repo / 壳工程 / 向内指针变体；子仓保留小 AGENTS.md，否则主仓成例外清单 |
| Z2 | 鹏鹏场 | Article | AI 编程跨多个仓库,怎么共用规则和工具? | 2026-12-03 15:41 | authority=4；ranking≈0.85–1.62 | https://zhuanlan.zhihu.com/p/2111845765878489324 | 三仓“搜索空态”实例；可抄的 AGENTS.md 地图（含“何时读”）；规则归属判断“因什么而改”；2–3 仓 + 真实需求单试点 |
| Z3 | feisan | Article | 智能体能跨仓库改代码,共享规则要有固定入口 | 2026-12-02 22:27 | authority=2；ranking≈0.78–1.32 | https://zhuanlan.zhihu.com/p/2111586979938842455 | Pi monorepo 对照；单仓任务可在原仓启动；入口不替代 monorepo；Antigravity 目录权限与 skills 发现分离；两仓实测（github-home） |
| Z4 | 谢彦 | Article | 多个 Agent 共用一套规则 | 2026-09-21 17:32 | authority=4；ranking≈1.11–1.14 | https://zhuanlan.zhihu.com/p/2085420791684921253 | 公共真身仓库 + 各 Agent 用户级/项目级软链入口的目录清单与同步工具设计原则 |
| Z5 | 测试逆转大师 | Article | 别把 Skill 装得到处都是：多 AI 工具共用一套技能，关键看这几个目录 | 2026-06-29 10:32 | authority=3；ranking≈0.98 | https://zhuanlan.zhihu.com/p/2054874933805823454 | 源码目录 / 共享入口 / 工具私有入口三层；安装器 Symlink 可能链到副本而非源码；同源双入口导致 UI 重名；配置分离 |
| Z6 | 尹延 | Article | 一套规范驱动双工具：AGENTS.md、Skills 与 MCP 跨工具复用架构 | 2026-12-09 09:40 | authority=4；ranking≈1.22 | https://zhuanlan.zhihu.com/p/2113929711722223020 | Claude Code+Antigravity SSOT 目录拓扑：AGENTS.md 正文 + CLAUDE.md `@AGENTS.md` 薄包装 + `ai/skills` 双软链 + hooks 双协议 + MCP 密钥分离 + CI 漂移检查 |
| Z7 | 武子康 | Article | CLAUDE.md 引用 AGENTS.md 后，两边真的读到同一套规则吗？ | 2026-09-19 17:18 | authority=4；ranking≈0.95 | https://zhuanlan.zhihu.com/p/2084692039145465366 | `@AGENTS.md` 仅 Claude Code 的导入语法；Codex 同目录最多读一份；备用名不是追加；迁移应先 diff 裁决冲突，用新会话验证实际加载 |
| Z8 | AI实验室 | Answer | 怎么看 Claude Code 团队回应:「坚持 CLAUDE.md 是因为模型系列不能互换」? | 2026-12-12 18:01 | authority=4；ranking≈1.09 | https://www.zhihu.com/question/2075884873601004024/answer/2115144289437087428 | 亲测：3 仓 Codex+Claude Code 混用 2 个多月；90% 规则可共用一个 AGENTS.md 主干 + CLAUDE.md `@` 引用 + 3–5 行工具专属尾巴；一次测试命令不同步导致乱改依赖 |
| Z9 | maomeme-AI | Article | 两个 AI 同时改一个仓库，先用 git worktree 分开目录 | 2026-12-23 20:13 | authority=3；ranking≈1.18 | https://zhuanlan.zhihu.com/p/2119163550283339641 | worktree 三步实操 + 坑：`.env`/`node_modules` 不随过去、端口冲突、同分支独占、remove 拒绝脏树、prune、submodule 支持不完整 |
| Z10 | 百度Geek说 | Article | 面向 Coding Agent 的多仓库 Git Worktree | 2026-08-06 14:28 | authority=4；ranking≈1.13 | https://zhuanlan.zhihu.com/p/2068702235966624768 | 父仓 + submodule 的 worktree 需初始化子模块；REQ-ID 并发用建分支互斥；wt.sh 封装端口/环境；共享 dev DB 不隔离 |
| Z11 | 闲云野鹤 | Article | Git Submodule 统一管理移动端多项目,AI编程一次改三端的实战技巧 | 2026-09-30 16:19 | authority=4；ranking≈1.30 | https://zhuanlan.zhihu.com/p/2088663772055581067 | “binder 仓库 + submodules” 2–6 仓适用；>8 仓规则膨胀；Rules 禁止 agent 改 `.gitmodules`；submodule 指针管理是最大坑 |
| Z12 | 恒星 | Article | skillshare：把分散的 AI 配置收成一份源 | 2027-01-01 14:00 | authority=3；ranking≈1.21 | https://zhuanlan.zhihu.com/p/2122331446081742028 | 同步工具源码 review（v0.38.10）：默认软链、复制退路、空源不清交付物、冲突需显式覆盖、审计可被 flag 绕过、软链并发“后保存者赢” |
| Z13 | 连玉君 | Article | 一套Skills，多Agent共享：Claude Code、Codex 统一管理方案 | 2026-08-31 17:09 | authority=4；ranking≈0.68 | https://zhuanlan.zhihu.com/p/2077804098976536184 | 单一公共源 + 轻入口 + 随规模引入 Registry/Router；符号链接；正文外链，抓取仅到引言（证据有限） |

**其他相关检索线索（未抓取全文，仅作后续检索参考）**：智猩猩《腾讯开源Harness管理工具,WorkBuddy和Codex共享Skill和规则!》（2026-08-19，https://zhuanlan.zhihu.com/p/2073470393948680240 ，authority=4）与 AICoder《TeamAI-CLI:腾讯开源的 AI Agent 团队管理工具,让你的团队共享同一套规则和技能》（2026-08-20，https://zhuanlan.zhihu.com/p/2073678697358423853 ，authority=2）介绍 `teamai-cli` 把 Skills/Rules/Docs/Hooks/MCP 放团队 Git 仓库再分发到各 CLI；未抓取核对，且早于 Home Repo 热帖，仅作工具线索。

## 三、增量知识条目（每条带来源、证据等级与建议补入位置）

### Z-1 社区变体：Home Repo 没有唯一形态；入口方向可向外也可向内
- **内容**：
  - X 评论区出现与 Home Repo 本质相同的做法：@vikingmute 的 “start repo”（所有 steering 文件放主仓，md 指路）；@RyanCen10 说公司早叫“壳工程”：多仓统一管理，每任务新建工作区目录、只拉需要的端代码，壳工程里放 skill 和知识库。
  - 反方向做法（@BobClowdr）：agent 在各自隔离的仓库里启动，每个仓库放几条指向主仓库相关章节的指针；理由是在主仓库启动时 agent 可能自我发挥去逛别的仓库。
  - 关键纪律（@pobletedev，Matt 回复同意）：不要搬空每个仓库的 AGENTS.md；每仓保留精简版，只写脚本、lint、禁止事项等“只在这里成立”的事，否则主仓库 AGENTS.md 会膨胀成例外清单。
- **来源**：Z1（鸟窝，转述 X 评论区）；Z3（feisan，单仓任务可在原仓启动）  
- **证据等级**：社区转述/经验（鸟窝转引 X 回复，非独立实测）  
- **建议补入**：wiki §1“为什么提出”或 §5“第三方实践与限制”新增“中文社区变体”小节；以及 §6.2 方案 A/B 的讨论（向内/向外指针可选）。

### Z-2 规则归属判断法与可抄的入口地图
- **内容**：
  - 归属准则：**“想想它下次会因为什么而改”**。因团队约定而改的（跨仓 PR 发布顺序、术语、PR 模板、skills）→ Home Repo；因某仓库代码而改的（某 API 的集成测试命令、构建命令）→ 该仓库。
  - 入口不必只写路径，要写“什么时候该去看它”：例如“`../search-api`：搜索接口和响应格式。查空结果时，从这里入手”“`../event-schema`：埋点名称、字段和校验规则”；并在跨仓改动前先读相关仓 AGENTS.md、列清受影响的契约/验证方式/发布依赖。
  - 试点方法：挑 2–3 个常一起改的仓库，写清路径与职责，用**一张真实的跨仓需求单**跑一次；观察 agent 能否自己找到接口/页面/埋点处，仍反复被问到的问题才写进入口。
- **来源**：Z2（鹏鹏场）  
- **证据等级**：方法/示例（作者构造的三仓实例，非受控测试）  
- **建议补入**：wiki §3“每仓一行指针”示例段与 §6.5 试点步骤。

### Z-3 入口只补导航，不替代 monorepo；单仓任务不必从 Home 启动；目录可见 ≠ 技能可用
- **内容**：
  - 若代码已能放一个 monorepo，已有统一根目录就不需要 Home Repo（以开源 agent Pi 的 monorepo 为例）；只改单个仓库的工作仍可在该仓库启动 agent，不必把所有会话搬到主仓。
  - 入口/目录权限与技能发现是两回事：如 Antigravity 默认只在项目提供的目录内读写，业务仓库未加入工作区就不会被访问；即使加入目录，业务仓库自己的 skills 也**不保证自动进入会话**。主仓适合提供共享环境与导航，业务专属能力需按具体工具配置。
  - 01Coder/小木头实践（github-home + boring-video-studio + verysmallwoods）：两个仓一改工具、一在内容侧验证；入口仓库本身不等于模板。
- **来源**：Z3（feisan，引用 01Coder、Pi、Antigravity 文档）  
- **证据等级**：二手综合 + 01Coder 视频观察（未在本机复现）  
- **建议补入**：wiki §1 适用边界、§3 机制（技能发现）、§5 第三方实践（补充 01Coder 的来源细节）。

### Z-4 跨工具共享层落地：单一真身 + 各 Agent 用户级/项目级软链入口
- **内容**：
  - 公共内容集中在一个专门 Git 仓库（如 `skills/personal`、`skills/shared`、`guidelines/AGENTS.md`），各 Agent 用户级目录只放**软链接入口**，不复制内容：如 `~/.agents/skills/`（Codex/OpenCode/Cline/Warp 等）、`~/.claude/skills/`（Claude Code，也常作 OpenCode 兼容位）、`~/.config/opencode/skills/`（OpenCode 原生位）、`~/.codebuddy/skills/`、`~/.openclaw/skills/`、`~/.cursor/skills/` 等；Copilot 是例外，通过设置加入发现范围。
  - 全局规则文件同理：`~/.codex/AGENTS.md`、`~/.config/opencode/AGENTS.md`、`~/.claude/CLAUDE.md`、`~/.codebuddy/rules/AGENTS.md` 等可指向同一份 `guidelines/AGENTS.md`。
  - 项目级内容仍只服务本项目：项目内保留 `skills/` 真身，通过 `.claude/skills`、`.agents/skills`、`.github/skills` 等入口软链暴露；用户级与项目级两层可同时存在。
  - 同步脚本原则：只增/修正入口，不覆盖真实目录或真实文件；默认只增不删；已有正确链接跳过；脚本不直接照搬（Linux/ macOS/Windows 的目录与链接方式不同）。
  - 修改共享规则后，**已打开的会话不一定自动刷新**，通常需新开会话。
  - 本机配置不要写进技能源码：用 `config.example.json`（仓库内）与 `config.json`（各机本地，不同步）。
- **来源**：Z4（谢彦）；补充 Z5（测试逆转大师：源目录/共享入口/工具私有入口三层，`config.example.json` vs `config.json`）  
- **证据等级**：方法/方案（作者自用实践，未提供量化对照；目录路径随各工具版本可能变化，需以本机实测为准）  
- **建议补入**：wiki §3“固定入口/技能发现”新子节；§6.4 本机 Harness 注意点的“技能发现”；raw 新增独立小节“Zhihu：跨工具共享层的目录与软链模式”。

### Z-5 安装器“Symlink (Recommended)”可能是链接到副本，不是源码；验证链路
- **内容**：
  - `npx skills` 等安装器的 Symlink 选项，实际链路可能是：`源目录 --复制--> ~/.agents/skills/<skill>（实体副本） --symlink--> ~/.claude/skills/<skill>`；这会导致改源目录后工具仍读旧副本。需用 `ls -ld` / `readlink` 检查实际指向。
  - 长期自维护的技能，最稳的是让共享入口直接指向源目录：`~/.agents/skills/<skill> -> /path/to/source`；工具私有入口可再链到共享入口形成两级链；不要混用“安装器副本”和“源码入口”。
  - 同一技能同时出现在 `~/.agents/skills` 与 `~/.claude/skills` 且都指向同一源时，工具 UI 可能显示两个同名技能（不是内容不同步）；删除哪个入口前要确认对应工具是否还能从另一入口发现。
  - 卸载/删除手动软链时，删的是入口链接，不是源目录。
- **来源**：Z5（测试逆转大师）  
- **证据等级**：作者排查记录（偏实践；工具行为可能随版本变化）  
- **建议补入**：wiki §6.4 技能发现、§6.3 内容分类（installed 技能保持现有安装时，需验证链路）；raw 新增“技能入口链路检查”小节。

### Z-6 AGENTS.md / CLAUDE.md：单主干 + 薄适配 + 工具专属尾巴；加载器语义不能想当然
- **内容**：
  - 亲测经验（AI实验室，3 仓、Codex+Claude Code 混用 2 个多月）：约 90% 规则是项目共性；真正按模型分写的每仓仅 3–5 行。现在做法：公共规则全放 `AGENTS.md`；`CLAUDE.md` 第一行 `@AGENTS.md` 引入主干，下面写几条 Claude 专属（如小改动不用等确认）；Codex 需特殊对待的，在 AGENTS.md 末尾单开一节。即“**一份主干，两个小尾巴**”。单用 Claude Code 的用户写 CLAUDE.md 即可。
  - 真实事故：曾因 `AGENTS.md` 将测试命令改为 `pnpm` 而 `CLAUDE.md` 仍写 `npm test`，Claude Code 跑错命令后自行“修依赖”，动了 lock 文件。说明双份全文难同步且代价真实。
  - 加载器差异（武子康，基于 2026-09-16 官方文档核验；文中为教学示例，作者声明未跑客户端实验）：`@AGENTS.md` 导入是 Claude Code 官方支持的语法；Codex 不会解析这一导入语法。Codex 指令发现是从项目根向 cwd 逐层查找，每层按 `AGENTS.override.md` > `AGENTS.md` > 配置的备用名，**同一目录最多取一份**，不是多个文件相加；备用名（如 CLAUDE.md）只在前面候选不存在或为空且配置包含它时才被选中。相对导入路径以包含导入语句的文件所在位置为基准。
  - 迁移纪律：先把两份旧文件的差异逐项裁决（共同事实进 AGENTS.md、过期删除、真正客户端专属留在 CLAUDE.md、未确认的冲突作为阻塞），再删副本；迁移后用**各自的新会话**检查实际加载记录/行为，不要用旧会话能回答一句规则当验收证据，也不能用“复述规则”代替实际加载检查。
  - “共享文字不会统一加载器”；不要把 Claude 的 `@` 语法当成通用 Markdown 协议；也不要靠“备用文件名”让 Codex 追加另一份文件。
- **来源**：Z8（AI实验室，回答）；Z7（武子康）  
- **证据等级**：Z8 为个人亲测经验（单一自述，3 仓）；Z7 为官方文档核对 + 教学示例（作者明确未执行客户端实验）  
- **建议补入**：wiki §3/§4 的 AGENTS.md 与 CLAUDE.md 说明；§7 风险速查；raw 新增“规则文件跨工具兼容”小节。

### Z-7 跨工具 SSOT 架构、CI 漂移检查与密钥边界
- **内容**（尹延的 Claude Code + Google Antigravity 双工具方案，作者称可在 15 分钟内迁移）：
  - 目录拓扑：根 `AGENTS.md` 为唯一共享规则正文（建议 10–16KB / 150 行以内）；`CLAUDE.md` 仅 `@AGENTS.md` 薄引用 + 少量 Claude 专属；`ai/skills/` 为技能真身；`.claude/skills -> ../ai/skills`、`.agents/skills -> ../ai/skills`；`scripts/agent-hooks/guard_core.py --protocol claude|agy` 统一业务规则、双端薄适配；`scripts/check_ssot_drift.py` 在 CI 检查 `.claude/skills`、`.agents/skills` 与 `ai/skills` 文件哈希一致。
  - MCP/密钥：仓库只存脱敏模板 `servers.template.json`，密钥放 `~/.env.secrets`（0600），不入明文 JSON。
  - Windows 不便 symlink 时可用同步脚本 + CI 哈希校验。
  - 原则：“Core Once, Thin Adapters Everywhere”；对单工具小仓库避免过度设计。
  - 连玉君提出类似思路：唯一公共源目录 + 各 Agent 轻入口；规模增大再引入 Registry/Router（仅抓到引言，细节未核对）。
- **来源**：Z6（尹延）；Z13（连玉君，引言级）  
- **证据等级**：方案设计（尹延给出代码片段与拓扑；未提供独立生产验证；截断部分未读）  
- **建议补入**：wiki 新增“团队/多工具共享层架构”子节（§3 或 §6.4）；风险速查加 CI 漂移检查与密钥分离；raw 来源与方法部分注记抓取截断。

### Z-8 Worktree 使用清单：环境、依赖、端口、分支、清理
- **内容**：
  - 每个任务：`git worktree add -b <branch> ../<task-dir> <base>`；主目录保留看 diff/合并，不让 agent 在主目录乱改。
  - 新 worktree 只带版本库文件：`.env`、本地配置、`node_modules` 等未入库内容不会过去，需先复制 `.env` 模板/重装依赖；并发服务需给每个任务分配独立端口写进各自 `.env`。
  - 同一分支不能同时在两个 worktree 检出（Git 拒绝）；每任务必须独立分支。
  - 清理：`git worktree list` → `git worktree remove`；有未提交/未跟踪文件时 remove 会拒绝（保护，别直接 `--force`）；手动删目录后用 `git worktree prune` 清失效记录，否则同名分支再开可能报占用。
  - 子模块在 worktree 中支持不完整（Git 官方亦说明）；重依赖 submodule 时先小任务试点。
  - 两个任务改同一批核心文件时，worktree 只把冲突推迟到合并，不如排队串行。
- **来源**：Z9（maomeme-AI）  
- **证据等级**：作者实践总结；与 Git 官方文档一致的点较多，但未做本机复现  
- **建议补入**：wiki §3 第 5 条“并发用 worktree”扩为操作清单；§7/§6.4 加并行任务环境/端口注意。

### Z-9 多仓 submodule worktree 与 REQ-ID 并发
- **内容**（百度Geek说的 LLM Arena 多仓架构，父仓用 Git Submodule 管理多个代码仓）：
  - 在父仓执行 `git worktree add` 只创建父仓工作目录；子模块目录可能为空，需在每个 worktree 内 `git submodule sync --recursive && git submodule update --init --recursive`。Git 官方文档指出多 worktree 下 submodule 支持不完整，不推荐对 superproject 多重检出。
  - 用 `wt.sh` 把 worktree 创建、子模块初始化、独立端口分配、环境配置固化为确定性流程，避免每次让 agent 临时推断步骤。
  - 并发 REQ-ID 冲突：两个会话读到同一“最新编号”会分配相同 REQ-ID，合并时目录/路径冲突；解法是让 REQ-ID 同时进入分支名 `feat/<id>`，`git worktree add -b` 对已有分支会失败，以“建分支”作为编号预占锁；仅在**同机同一父仓**的共享 Git 引用空间有效，跨机器不适用。
  - 共享 dev 数据库未隔离、E2E 测试需手动/顺序执行。
- **来源**：Z10（百度Geek说）  
- **证据等级**：企业团队实践文章（含脚本与流程片段；非独立评测）  
- **建议补入**：wiki §3 worktree、§6.4 多仓（若未来采用 submodule）、§7 风险；与现有“Matt 说 5–10 仓可用 submodule”对照：可用 ≠ 无额外初始化/并发成本。

### Z-10 Submodule + binder 仓库替代模式与适用边界
- **内容**：
  - “binder 仓库 + Git Submodule” 方案适合 2–6 个子仓的团队/个人；超过约 8 个子仓后 binder 规则文件会臃肿影响 AI 上下文管理，此时考虑 monorepo 或 Git X-Modules 等；文章中“Token 节省 50–70%”为作者说法，未独立验证。
  - 必须在 Rules 中约束 agent：不要修改 `.gitmodules`，添加子模块需人工执行（Cursor Agent 可能自动改 `.gitmodules`）；最大坑是 submodule 指针管理和 iOS 差异化代码保护。
  - 流程：在 binder 仓库处理需求 → 依次改子仓 → 各子仓分别 commit/push → 回 binder 更新 submodule 指针并提交。
- **来源**：Z11（闲云野鹤）  
- **证据等级**：实践文章（移动端多项目场景；部分结论针对 2026 上半年工具能力）  
- **建议补入**：wiki §3 规模与替代方案（submodule 的社区成本）、§6.5 试点选择（优先纯路径指针，不默认 submodule）。

### Z-11 同步工具（skillshare）的能力与风险
- **内容**（恒星对 `runkids/skillshare` v0.38.10 的源码阅读）：
  - 一份本地源（`~/.config/skillshare/`，含 `skills/`、`agents/`、`extras/`）投递到多个 CLI；macOS/Linux 默认符号链接；Windows 文件夹用 junction（无管理员），文件级软链需开发者模式，否则退回复制；`target ... --mode copy` 后修改不再自动与源同步。
  - 源为空时（v0.38.10 起）sync 不再清掉已有交付物；删除是单独且默认停住的路径；但 MCP/hooks/plugins 不在这条空源保护内；`sync --all` 默认不同步 plugins；忽略规则变更仍可能删除文件。
  - MCP 冲突默认挡计划，需显式 `--replace-entry`；另一配置占用的条目可能任何 flag 都无法覆盖；审计是默认闸门，但交互确认、`--force`、`--skip-audit` 可绕过（`--frozen` 不能带 force）。
  - **符号链接并发写**：两个进程同时编辑同一链接文件时“后保存者赢”，无文件锁/三方合并；更新 `--all` 可能覆盖本地目录里的多技能包，需先 `--dry-run`。
  - 项目级同步（`init -p`）范围与失败回滚在源码中并不完全保守（备份失败只警告继续），作者指出“项目同步完全隔离/不会出错”是过度理解。
- **来源**：Z12（恒星）  
- **证据等级**：单一第三方源码评论（非实测、非安全审计；版本特定）  
- **建议补入**：wiki 新增“自动化同步工具”条目（§3 或 §6.4），作为可评估的外部工具，不直接替换 Home Repo Git 真身；突出“源为空/冲突/软链并发”注意事项。

### Z-12 验收方法：新会话验证实际加载，不迷信“共享成功”
- **内容**：
  - 修改 AGENTS/CLAUDE/技能链接后，用各自工具**新开会话**检查加载记录、实际选择的脚本/动作，而非在旧会话中问“你看到规则了吗”；模型复述不能替代加载记录。
  - 记录验收条件：仓库 commit、客户端及版本、启动目录、实际配置范围；不同用户级/项目级规则可能叠加，共同段相同不等于完整有效指令集相同。
  - 迁移时若一端失败，先判断是入口没找到、候选被 override 抢占、导入未展开，还是读到了没执行；前几种修加载安排，最后一种未必靠复制文件解决。
- **来源**：Z7（武子康，基于官方文档）  
- **证据等级**：方法/文档核对（教学示例未执行客户端实验）  
- **建议补入**：wiki §6.5 试点步骤、§3 指针边界（验证方法）。

## 四、与现有报告的差异/冲突或需修正处

1. **AGENTS.md vs CLAUDE.md 的写法要更具体**：现有报告 §3 行 54-60 / wiki §2-3 已说“指针放 harness 实际加载文件（Claude Code 读 CLAUDE.md）”。Zhihu Z6/Z7/Z8 建议补充：更实用的形态是 **AGENTS.md 作为单主干 + CLAUDE.md 薄导入（`@AGENTS.md`）+ 少量工具专属尾巴**；同时警告 `@AGENTS.md` 是 Claude Code 专属语法，Codex 不解析，且 Codex 同目录只选一份（`AGENTS.override.md` > `AGENTS.md` > 备用名）。这属于“细化/补风险”，不推翻现有结论。
2. **技能发现需给出具体入口目录与链路检查**：现有报告只说“需逐个验证”；Z4-Z6/Z12 给出了具体目录映射、symlink 实际可能指向副本、UI 重名原因、源为空/并发写风险。建议在 wiki §6.4 与 raw §7.5 补“技能发现链路：源目录→共享入口→工具私有入口，`ls -ld`/`readlink` 验证，新会话验证加载”。
3. **Worktree 段落缺运维坑**：现有报告 §3 第 5 条与 wiki §3 只有一句“每功能开 worktree，定期清理”。Z9/Z10 补充环境文件/依赖/端口/分支独占/prune/submodule 初始化/REQ-ID 并发/共享 DB 不隔离，建议扩写为操作清单。
4. **Submodule 的“可以用”不等于“低成本”**：Matt 原文 FAQ 说 5–10 仓可用 submodule 或纯路径指针；Z10 指出多 worktree 下 submodule 支持不完整，Z11 的 binder 方案自限 2–6 仓、>8 仓规则膨胀且要防 AI 改 `.gitmodules`。不是直接矛盾，但应在现有报告“规模与替代方案”表及风险表补“社区实践提示维护成本高，默认仍推荐纯路径指针”。
5. **共享 vs 仓库专属规则冲突**：现有修订版已加“优先修掉冲突、每仓保留小 AGENTS.md”；Z8 给出亲测数据（90% 共同、每仓 3–5 行模型专属）与一次真实漂移事故，可作为该条的实证/案例强化。
6. **“高赞回答”口径**：知乎 MCP 本次未返回赞数/评论数，且未找到以 Home Repo 为题的专门问答；现有报告若后续引用“知乎高赞回答”，建议写“知乎高相关专栏文章/回答（MCP 未返回赞数，authority_level/ranking_score 见来源）”，不要声称有具体高赞数。
7. **入口名称与形态**：现有报告主要用 Matt 的 “从 Home Repo 启动”；Z1/Z3 补充“壳工程/start repo”、“向内指针”（从项目仓启动指回主仓）、“单仓任务不必从 Home 启动”。建议写入“适用边界/社区变体”，避免把“所有会话必须从 Home 启动”写成绝对规则。

## 五、对本机的进一步建议（在现有方案 A/B/C 基础上）

1. **私有共享 skills 的发现链路**：若 Home Repo 中放自研/私有技能，可采用 Z4/Z5 模式——Home Repo 内 `skills/<name>/SKILL.md` 为唯一真身，在 `~/.agents/skills/<name>` 建软链入口（本机 OpenCode/DSH 已读该目录；当前共 57 项，包含 39 项 Matt 公开技能及 getnote/openspec 等）。但：
   - `~/.agents/skills` 在 `oc_ws` 之外，属用户级目录；修改需主人明确确认，且不能与现有安装/更新机制冲突；
   - 先用 `ls -ld`/`readlink` 验证现有条目的真实链路，避免安装器造成“入口→副本”断裂（Z5）；
   - 建链后用新会话验证 OpenCode/DSH 是否实际发现该 skill；失败回退即删入口软链，不动源。
2. **本机当前没有 `~/.claude/skills` 与 `~/.config/opencode/skills`**（今日只读复核仍不存在）：不要照搬文章盲目创建 Claude/Antigravity 等目录；只有实际安装对应 harness 时再按其真实发现路径加软链/薄入口（用户级与项目级以各工具文档为准）。
3. **若未来用 Claude Code**：可参考 Z6/Z8 的“AGENTS.md 主干 + CLAUDE.md `@AGENTS.md` + 3–5 行 Claude 专属尾巴”；不要双写全文；每次改规则后新开会话验证。当前本机 OpenCode/DSH/Codex 场景不适用 `@AGENTS.md` 语法，别把它当成跨工具通用。
4. **规则迁移前先做差异裁决**：把 `~/work/AGENTS.md`、Obsidian `AGENTS.md`、Bot `SOUL.md` 等共享内容归入 Home Repo 前，按 Z2 的“因什么而改”判断归属；对“五样东西规则”等重复项先 diff 保留最新版；保留每个仓库/知识库的小 AGENTS.md；Bot SOUL 由 Orca 管理不动。
5. **Worktree 试点清单**：如后续在 Home Repo 试点跨仓并行，按 Z9/Z10 准备 env 模板、依赖安装、端口分配、每任务独立分支、完工清理（不加 `--force`）、`worktree prune`；当前工作区是独立 clone 不是 submodule，不需要 submodule 初始化流程。
6. **工具采用节奏**：skillshare/teamai-cli 等可减少多工具配置分发工作，但按 Z12 源码 review，存在软链并发写、冲突覆盖、审计可绕过、版本行为变化等风险；本机当前不建议直接引入，也不替换 Git 真身；如未来团队/多机需要，先 dry-run、备份、小范围验证。
7. **数据与安全边界**：Home Repo 私有仓库也不放 `.env`/token/`service.json`/SSH key（现有报告已强调）；Z6 的 `~/.env.secrets`（0600）模式可作为未来工具集成时的密钥存放参考；工具 OAuth scopes 最小化，避免把 Gmail/Slack 等宽权限 token 放进仓库。
8. **Obsidian 指针**：Z4/Z5 的多入口风险提示同样适用于知识库三克隆。Home Repo 的 Other Repos 应分别写清本工作区对应副本路径与“只读/只写当前副本/先读 AGENTS.md”，不要用 symlink 合并 Obsidian 克隆（维持现有报告结论）；并先按 M1 修正库内“三份副本”过时描述。

## 六、局限

- **无赞数/评论数**：知乎 MCP 未返回赞同/评论/收藏数据，无法验证“高赞”或做热度排序；`authority_level` 与 `ranking_score` 只是可得代理，后者随查询词波动。本报告称“高相关/高质量”而非“高赞”。
- **无专门 Home Repo 问答**：本次搜索范围内未找到以 Home Repo 为题的知乎 Question/Answer；Z8 是相邻问题的回答，其余为专栏文章。若需“高赞回答”，需放宽到相邻主题或由主人提供指定问题链接。
- **抓取截断**：Z13 正文外链仅抓取到引言；Z6、Z10 部分截断（未读到完整 CI 脚本/脚本实现）；Z14/Z15 仅检索摘要未抓取全文。
- **证据多为个人/团队实践**：除 Z8 自述亲测外，多为方法设计或文档整理，未做对照实验；工具行为（Codex 指令发现、Claude Code `@` 导入、Antigravity skills 发现、npx skills symlink、skillshare 行为）可能随版本变化，本报告未在本机逐项验证。
- **时间与范围**：检索快照 2027-01-02 20:41 CST；部分文章（Z4-Z7、Z10-Z11）发布时间早于 Matt 热帖，作为相邻实践引用而非 Home Repo 原始证据；只覆盖中文知乎来源，不替代一手文档核对（一手定义/流程见现有报告 S1–S8）。
- **未改动**：本次研究只读，未改知识库、未建软链、未安装工具、未跑 worktree；本机现状数字来自只读检查。

## 七、来源清单（检索日期：2027-01-02，CST）

**知乎（经知乎 MCP 检索/抓取；格式：作者/标题/类型/时间/链接）**

- [Z1] 鸟窝，《Home Repo 模式:把 Agent 的家安在一个仓库里》，Article，2026-11-13。https://zhuanlan.zhihu.com/p/2104517755328382237
- [Z2] 鹏鹏场，《AI 编程跨多个仓库,怎么共用规则和工具?》，Article，2026-12-03。https://zhuanlan.zhihu.com/p/2111845765878489324
- [Z3] feisan，《智能体能跨仓库改代码,共享规则要有固定入口》，Article，2026-12-02。https://zhuanlan.zhihu.com/p/2111586979938842455
- [Z4] 谢彦，《多个 Agent 共用一套规则》，Article，2026-09-21。https://zhuanlan.zhihu.com/p/2085420791684921253
- [Z5] 测试逆转大师，《别把 Skill 装得到处都是：多 AI 工具共用一套技能，关键看这几个目录》，Article，2026-06-29。https://zhuanlan.zhihu.com/p/2054874933805823454
- [Z6] 尹延，《一套规范驱动双工具：AGENTS.md、Skills 与 MCP 跨工具复用架构》，Article，2026-12-09。https://zhuanlan.zhihu.com/p/2113929711722223020
- [Z7] 武子康，《CLAUDE.md 引用 AGENTS.md 后，两边真的读到同一套规则吗？》，Article，2026-09-19。https://zhuanlan.zhihu.com/p/2084692039145465366
- [Z8] AI实验室，《怎么看 Claude Code 团队回应:「坚持 CLAUDE.md 是因为模型系列不能互换」?》，Answer，2026-12-12。https://www.zhihu.com/question/2075884873601004024/answer/2115144289437087428
- [Z9] maomeme-AI，《两个 AI 同时改一个仓库，先用 git worktree 分开目录》，Article，2026-12-23。https://zhuanlan.zhihu.com/p/2119163550283339641
- [Z10] 百度Geek说，《面向 Coding Agent 的多仓库 Git Worktree》，Article，2026-08-06。https://zhuanlan.zhihu.com/p/2068702235966624768
- [Z11] 闲云野鹤，《Git Submodule 统一管理移动端多项目,AI编程一次改三端的实战技巧》，Article，2026-09-30。https://zhuanlan.zhihu.com/p/2088663772055581067
- [Z12] 恒星，《skillshare：把分散的 AI 配置收成一份源》，Article，2027-01-01。https://zhuanlan.zhihu.com/p/2122331446081742028
- [Z13] 连玉君，《一套Skills，多Agent共享：Claude Code、Codex 统一管理方案》，Article，2026-08-31。https://zhuanlan.zhihu.com/p/2077804098976536184
- [Z14] 智猩猩，《腾讯开源Harness管理工具,WorkBuddy和Codex共享Skill和规则!》，Article，2026-08-19。https://zhuanlan.zhihu.com/p/2073470393948680240 （仅检索摘要，未抓取全文）
- [Z15] AICoder，《TeamAI-CLI:腾讯开源的 AI Agent 团队管理工具,让你的团队共享同一套规则和技能》，Article，2026-08-20。https://zhuanlan.zhihu.com/p/2073678697358423853 （仅检索摘要，未抓取全文）

**本机只读检查（2027-01-02 20:41 CST）**

- [L1] `ls ~/.agents/skills | wc -l` → 57；`ls -d ~/.claude/skills ~/.config/opencode/skills` → 均不存在。
- [L2] 现有知识库材料只读参考：`~/work/oc_ws/Obsidian/98.Raw/2027-01-02-matt-pocock-home-repo-理念与实践.md` 与提纯笔记 `~/work/oc_ws/Obsidian/03.Engineering/Common_Area/AI/Matt-Pocock-Home-Repo-理念与实践.md`。

**一手来源（沿用现有报告，本次未重复抓取，仅用于对照）**

- Matt Pocock, “The Home Repo Pattern”, AI Hero, 2026-11-12. https://aihero.dev/the-home-repo-pattern ；YouTube 版本 https://www.youtube.com/watch?v=hWe-j78vNpc ；AI Coding Dictionary 词条（Home Repo / Context pointer / Progressive disclosure）。

## 任务完成记录

- **实现**：用知乎 MCP 检索 12+ 组关键词、去重 58 条结果，抓取并通读 3 篇 Home Repo 直接相关文章 + 1 篇相邻问答 + 7 篇跨工具共享/worktree/submodule 相关文章，产出《Home Repo 知乎高互动内容增量研究报告》并落盘 `/home/vince/work/oc_ws/research/2027-01-02-home-repo-zhihu.md`；只读检查本机 skills 目录现状。
- **决策**：因知乎 MCP 无赞数/评论数且无 Home Repo 专属问答，未编造“高赞”数据，改以“直接相关 3 篇专栏 + 1 篇亲测回答 + 相邻高相关实践”分层收录并注明证据等级；排除同名 repo/yum 等无关结果；不修改知识库，交 Brain 入库。
- **测试**：将知乎增量与现有报告逐条对照（AGENTS/CLAUDE 写法、技能发现、worktree、submodule、规则冲突、入口变体），标出“细化/补充/非矛盾”；核对了知乎文章中引用的 Codex/Claude Code 加载语义（武子康对官方文档的整理）及 skillshare 版本特定风险；只读确认本机 `~/.agents/skills` 57 项、两个 skills 目录不存在；未做实际软链/worktree/工具测试。
- **遗留**：未获得赞数/评论数等互动绝对值；未找到 Home Repo 专属问答；Z13 仅引言、Z6/Z10 部分截断、Z14/Z15 未抓全文；部分相邻文章早于 2026-11-12 Home Repo 发布；工具行为需在本机/团队实际版本中验证。
- **交接**：建议 Brain 入库与更新 wiki 的落点：§3 指针/技能发现 + worktree 清单；§5 增补中文社区实践与变体（含知乎来源表）；§6.4/§6.5 增补“单一真身 + 软链入口”“新会话验收”“worktree 环境/端口清单”；§7 风险速查补 symlink 链路、并发写、submodule 成本、加载器差异；raw 文件新增“四、知乎高互动内容增量研究”或独立附加节，保留本报告完整来源、互动数据限制与证据等级。定稿/主人确认后由 Brain 执行入库。
