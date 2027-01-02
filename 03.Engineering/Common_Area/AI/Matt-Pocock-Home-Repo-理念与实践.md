---
created: 2027-01-02
updated: 2027-01-02
tags:
  - type/note
  - ai
  - ai-coding
  - matt-pocock
  - home-repo
  - multi-repo
  - agent-workflow
  - context-engineering
status: done
source: 98.Raw/2027-01-02-matt-pocock-home-repo-理念与实践.md
---

# Matt Pocock 的 Home Repo 理念与实践应用

> 一句话：**Home Repo = 一个独立、版本化的 Git 仓库（推荐私有），集中存放跨仓库共享的 skills、AGENTS.md、共享文档（规范/词表/ADR）、wiki 和自制工具；所有 Agent 会话从它启动，再用 AGENTS.md 里“每仓一行”的指针去打开/克隆/开 worktree 操作其他仓库；业务代码、历史、远端、issue 留在原地。** 它解决多仓共享规则/技能复制同步漂移的问题，是“能合 monorepo 就合、合不了（公私混合/组织不采纳）时的退路”。

> 来源：Matt Pocock 一手材料（文章/视频/推文/AI Coding Dictionary，2026-11-12）+ 第三方实践（截至 2027-01-02 检索）。2027-01-02 经 Researcher 只读复核后按意见修订（初版 commit a2e6221；复核意见 [R1] 见 raw）；知乎社区增量来自 Researcher [[98.Raw/2027-01-02-home-repo-zhihu-增量研究|知乎高相关内容增量研究 raw]]（2027-01-02：MCP 未返回赞数且无 Home Repo 专属问答，故称“高相关/高质量”而非“高赞”）。完整论证、来源清单、局限与任务记录见 [[98.Raw/2027-01-02-matt-pocock-home-repo-理念与实践|研究报告原文 raw]]。本页涉及本机的结论均为 2027-01-02 CST 只读观测，仅适用个人主机 `vince`，不代表其他机器或副本；其中 OpenCode `external_directory` 触发范围等为待实测项。

## 1. 为什么提出：多仓 Agent 的痛点

- **启动目录决定 Agent 天然看得到什么**：Agent 每次会话自动拿到的 AGENTS.md、skills 描述、settings 都来自启动目录。只改一个仓库没问题，跨仓同时改也能做到；难的是**每个会话都该带的共享材料放哪**。
- **做法一：复制进每个仓库** → 30–40 个仓库要手工同步；漏改不报错，副本悄悄分叉，不同仓库按不同版本的规则干活。
- **做法二：放用户目录（如 `~/.claude/skills`）** → 只有一份，但对用户不可见、长期不更新；且用户目录应保留给“个人习惯”，不该承担“团队/共享规则”。
- **Home Repo 的第三条路**：共享材料收进一个独立 Git 仓库并永远从它启动；业务仓库原地保留一切。

## 2. 定义与组成

> 官方定义：Home Repo 是持有你的 skills、AGENTS.md 和共享文档的一个仓库；你在 Home Repo 里运行 Agent，它的 AGENTS.md 为其他每个仓库保存一个导航指针，Agent 可按需打开或克隆。

| 放进 Home Repo | 留在各业务仓库 |
|---|---|
| 跨仓库复用的 skills（含不公开的私有 skills） | 仓库代码 |
| Home 的 AGENTS.md（Claude Code 读 CLAUDE.md），含 Other Repos 指针 | 该仓库自己的 AGENTS.md、构建/测试命令 |
| 共享文档：编码规范、术语表、系统级决策/ADR | 只关于该仓库的文档 |
| 工具：连接外部服务的 CLI（S1 原文：所需环境变量也放在同一 Home Repo） | Git 历史、远端、issue tracker |
| 共享 wiki（可选；Matt 的 personal wiki 放在 home） | 仓库专属内容 |

要点：

- **编码规范是第一份值得共享的文档**（通用、易复制走样）。
- **私有仓库是推荐做法**：S1 在 setup prompt 中推荐新建私有仓库，HXLoLi 也强调 Home 应为私有；这不是 S1 明文绝对规则。
- **安全提醒（报告方，与 S1 原文区分）**：S1 原文允许把工具所需环境变量放在同一 Home Repo；本报告建议**敏感密钥/token 不入库**（用 `.env` + `.gitignore` 或密钥管理，仅非敏感配置随私有仓版本化）。
- **共享规则与仓库专属规则冲突**：优先把冲突修掉；每个仓库保留一个小的 AGENTS.md，只写该仓特有事项，避免 Home 的 AGENTS.md 变成“例外清单”（Researcher 复核补充的社区实践）。
- `settings.json` 等 harness 设置可随 Home 版本化，改一处下次启动生效。
- 团队共享 Home Repo；用户目录只是过渡方案。

## 3. 运作机制

1. **固定入口**：永远从 Home Repo 启动 Agent；AGENTS.md（或 harness 实际加载文件）是共享规则 + 仓库地图。
2. **每仓一行上下文指针（context pointer）**：名称（是什么/技术栈）+ 本地路径 + 缺失时的 clone 远端 + 提示（如“先读它的 AGENTS.md”“本地可能过期先 git pull”）。只有路径不够，必须有让 Agent 判断“何时值得跟过去”的描述。
3. **按需渐进披露（progressive disclosure）**：指针只占一行上下文，背后文档/代码跟过去才花 token；AGENTS.md 保持短小。
4. **缺失即 clone、已有即用**；每个仓库只 clone 一次。
5. **并发用 worktree**：每个功能在该 clone 里开一个 `git worktree`，多个 Agent 可同时改同一仓库；需定期清理。
6. **跨仓会话与交付**：从 Home 发起跨仓 feature 的 grilling/PLAN，一次会话可读多仓代码与 issue，甚至同时出多个 PR。**跨仓交付不是原子的**：Home 只提供导航与共享上下文，每个仓库仍各自 branch/commit/PR/CI/测试，部分失败需协调或回退。

**指针的边界**：指针只是**提示词层指令**——不会自动 clone、不会授予权限、不会自动同步版本；它依赖 Agent 主动遵循与 harness 权限/沙箱设置。指针宜附“何时读/先读 AGENTS.md”，并配简单 lint/check（检查路径存在、定期 `git pull` 防 stale pointer）。（Researcher 复核补充）

指针示例：

```text
Storefront (Next.js app): ~/repos/acme/storefront. Clone from git@github.com:acme/storefront.git if missing.
Payments API: ~/repos/acme/payments-api. Read its AGENTS.md before changing it.
AI Hero: ~/repos/ai/ai-hero (git pull to view latest, likely out of date)
```

**中文社区补充（知乎）**：

- **规则归属判断**：“想想它下次会因为什么而改”——因团队约定/跨仓规范而改的（发布顺序、术语、PR 模板、skills）进 Home；因某仓库代码而改的（构建/集成测试命令）留在该仓（鹏鹏场）。
- **指针要写“何时读”**：如“`../search-api`：搜索接口和响应格式。查空结果时，从这里入手”；跨仓改动前先读相关仓 AGENTS.md，列清受影响的契约/验证方式/发布依赖（鹏鹏场）。
- **入口不是唯一形态**：除“从 Home 启动”外，社区还有“start repo / 壳工程”同构做法，也有“向内指针”（在各自隔离仓启动，用几行指针指回主仓）与“只改单仓的任务仍在原仓启动”的做法；每仓保留小的 AGENTS.md，只写本仓特有脚本/lint/禁止事项，否则主仓会变成“例外清单”（鸟窝转述 X 评论、feisan；Matt 亦同意不搬空子仓 AGENTS.md）。

### 规模与替代方案（阈值为经验值，未测量）

| 规模/场景 | 做法 |
|---|---|
| ≤ 约 20 个仓库 | 每仓一行平铺指针（经验值） |
| 几百个仓库（约 400） | 按业务域拆文件：AGENTS.md 指向 `repos/billing.md` 等，域文件再列仓库（经验值） |
| 几千个仓库 | 考虑 skills marketplace（经验值） |
| 5–10 个仓库 | 可用 submodules；纯路径指针也能做同样的事 |
| 能合 monorepo | **优先 monorepo**；Home 是公私混合/团队不采纳时的替代 |
| CI / software factory | Home Repo 放入沙箱，按需 clone 其他仓库；工厂代码可住 Home 或指向的仓库 |

> 20/400/几千均为 Matt 的经验示例，非实测上限（HXLoLi 亦指出为经验值）。
>
> **Submodule 的社区补充**：Matt 说 5–10 仓可用 submodule 或纯路径指针，但“可用”不等于低成本——worktree 下 submodule 需逐 worktree 初始化/同步且支持不完整；binder+submodule 方案作者自限 2–6 仓，>8 仓规则膨胀，且 Rules 应禁止 agent 改 `.gitmodules`（百度Geek说、闲云野鹤）。默认仍推荐纯路径指针。

### 官方 setup prompt（四步）

文章附带可复制 prompt，核心纪律：**事实自己查（文件系统/git/gh，可派 subagents），只把决策交给人；决策分轮编号并给推荐答案；批准前只读；不读 `.env` 等秘密文件**。

1. **盘点仓库**：找出所有 git 仓库（跳过依赖目录），记录路径/远端/公私/最后提交；首轮问：哪些仓库进指针、Home 放哪（推荐新私有仓库）、个人还是团队、harness 加载 `AGENTS.md` 还是 `CLAUDE.md`。
2. **盘点共享材料**：列出各仓 + 用户技能目录里的 skills（`SKILL.md` 目录）、AGENTS/CLAUDE、Agent 文档；每项只进一桶：**shared**（跨仓成立）/ **duplicate**（多处副本，diff 留最新）/ **repo-specific**（只属一仓）/ **installed**（从公开库/marketplace 安装）。
3. **定计划**：给出每项现状→去向表及 Home 的 AGENTS.md 草案（短引言 + Other Repos；>20 仓按域拆文件）；等主人批准。
4. **执行**：建 Home 与 AGENTS.md（其他加载文件名则加一行指向）；搬入 shared（技能目录整搬）；在每个子仓**新本地分支**删除搬走的副本；在 Home 提交（推送由人决定）；逐行报告结果/分支/跳过项。

## 4. Matt 自己的 Home Repo 实景

- `CLAUDE.md`/`AGENTS.md`：Other Repos 指针（skills、课程视频管理器、CO5、AI coding crash course 等）。
- `.claude/skills/`：不公开发布的私有 skills（业务敏感）；`settings.json` 版本化。
- **personal wiki**：Karpathy 式 LLM wiki，大量 Markdown 保存对其生意重要的数据；HXLoLi 引述其 wiki skill 实践：`index.md` 每页一句摘要，每页一件事，来源只引用不复制，ingest/query/lint 三动作，写历史不写“现在”（带日期/提交号，旧条目标过期）。
- **工具集**：`wiki help` 集成 Gmail、Slack、Discord、YouTube、GitHub、Google Calendar、Cold Turkey 屏蔽、发布一次性 HTML 报告等；可完成“去 Discord 查反馈 → 进课程仓库修 bug → 用课程管理 skill 改课程”的跨系统流程。
- 立场：很喜欢 monorepo（前 Vercel Turborepo 布道者），能合就合；Home Repo 用于公私混合或合不了的现实。

## 5. 第三方实践与限制

| 来源 | 观察/限制 |
|---|---|
| **Bilibili 搬运**（ChHsich，BV1BuWZ6REZ5，约 8:54） | 中文翻译搬运（不是独立证据）；要点与原文一致：固定入口、每仓一行路径、缺失 clone、并发 worktree、20/400 规模、personal wiki + 工具、四步 prompt |
| **01Coder（小木头）实测**（YouTube，2026-11-23；二手，未在本机复现） | 用 Antigravity + 两个真实仓库验证同一会话跨仓修改/验证；**“能访问业务目录 ≠ 业务仓库的 skills 会自动进入会话”**，skill 发现规则因工具而异，业务专属技能接入需按工具配置；建议从 2 个常协作的仓库开始，写清谁负责什么/改哪里/在哪验证 |
| **HXLoLi 整理**（2026-12-07；二手整理，未在本机复现） | 真实漂移案例：同一 skill 五份副本中一份与根目录分叉（少两段规则、9 个文件不同）且不报错；强调 Home 应私有；**子仓会被单独 clone 的场景（CI、只拉一个仓）要单独考虑共享技能可得性**；入口要映射到 Home 根（从子仓启动看不到根目录 skill/AGENTS）；指针写清“是什么”+“先读 AGENTS.md” |
| **productivitytech（Claude Code 实践）** | `~/repositories` 作为启动目录积累 164 clone、141 个同级 worktree、54 GB；**Claude Code 的 `EnterWorktree` 只能切到启动目录内嵌套仓库的 worktree**，从 Home 启动时外部 clone 不可达；改用“仍从工作区根启动 + 根 CLAUDE.md 指向 Home/指针文件”，worktree 放每个 clone 内部（`.claude/worktrees/...`），指针文件生成 + lint 防漂移。单一第三方报告，未在本机复现；**作者自注该限制来自工具文档、未端到端跑完整流程** |

### 知乎社区增量（Researcher 检索，2027-01-02）

> 口径说明：知乎 MCP 本次**未检索到以 Home Repo 为题的专门问答**，也**未返回赞同数/评论数/收藏数**（仅有 authority_level 与随查询波动的 ranking_score）；因此称“高相关/高质量文章与回答”，不声称具体“高赞”。共检索 12+ 组关键词、去重约 58 条，通读 10 篇专栏 + 1 篇回答；完整清单、证据分级与抓取限制见 [[98.Raw/2027-01-02-home-repo-zhihu-增量研究|知乎增量研究 raw]]。

| 主题 | 增量要点 | 来源（知乎） |
|---|---|---|
| **社区变体** | start repo / 公司“壳工程”（每任务新工作区只拉所需端代码）；反方向“向内指针”（项目仓启动，指针指回主仓，避免 agent 在主仓乱逛）；单仓任务可仍在原仓启动；Home 不替代 monorepo；入口/目录可见 ≠ skills 自动发现 | 鸟窝（转述 X 评论）、feisan、鹏鹏场 |
| **规则归属与入口地图** | “因什么而改”判断归属；入口写清“何时读”；用一张真实跨仓需求单做 2–3 仓最小试点，反复被问到的才写入 | 鹏鹏场 |
| **跨工具共享层（单真身+软链）** | 公共真身放独立 Git 仓；各 Agent 用户级/项目级目录只放软链入口（`~/.agents/skills`、`~/.claude/skills`、`~/.config/opencode/skills` 等）；项目内 `ai/skills` / `.agents/skills` 双层；`config.example.json` 入库、`config.json` 各机本地；改规则后旧会话不一定刷新，需新开会话 | 谢彦、测试逆转大师、尹延 |
| **Symlink 陷阱** | 安装器（如 `npx skills`）的“Symlink”可能是“源目录复制到 `~/.agents/skills` 实体副本 → 再软链到工具目录”，改源不生效；用 `ls -ld`/`readlink` 核对真实链路；工具私有入口可再链到共享入口；UI 重名不等于不同步 | 测试逆转大师 |
| **AGENTS/CLAUDE 兼容** | 亲测（3 仓 Codex+Claude Code 混用 2 个多月）：约 90% 规则是共性，按模型专属每仓仅 3–5 行；推荐 **AGENTS.md 主干 + CLAUDE.md `@AGENTS.md` 薄引用 + 工具专属尾巴**；曾因测试命令一边 `pnpm` 一边 `npm test` 导致 agent 乱改依赖/lock 文件 | AI实验室回答、尹延 |
| **加载器语义** | `@AGENTS.md` 是 Claude Code 专属导入语法，Codex 不解析；Codex 从项目根向 cwd 逐层查找，每层 `AGENTS.override.md` > `AGENTS.md` > 配置备用名，同目录最多取一份（不叠加）；迁移先 diff 裁决冲突，改后用各自新会话验证实际加载；共享文字 ≠ 统一加载器 | 武子康（官方文档整理）、AI实验室 |
| **CI 漂移与密钥** | SSOT 方案含 `scripts/check_ssot_drift.py` 在 CI 校验 `.claude/skills`、`.agents/skills` 与 `ai/skills` 哈希一致；MCP 只存脱敏 `servers.template.json`，密钥放 `~/.env.secrets`（0600）；核心原则“Core Once, Thin Adapters Everywhere” | 尹延 |
| **Worktree 运维清单** | 新 worktree 不带 `.env`/`node_modules`，需准备 env 模板/重装依赖、每任务独立端口；同一分支不能双检出；清理 `git worktree remove`（脏树会拒绝，别急 `--force`）+ `git worktree prune`；子模块在 worktree 支持不完整；两任务改同一批核心文件只是把冲突推迟到合并，不如串行 | maomeme-AI、百度Geek说 |
| **Submodule/binder** | worktree 需逐仓 `git submodule sync --recursive && update --init --recursive`；可用“分支名预占 REQ-ID”做同机并发互斥但跨机无效；binder+submodule 适合 2–6 仓，>8 仓规则膨胀；Rules 应禁止 agent 改 `.gitmodules`；共享 dev DB 未隔离 | 百度Geek说、闲云野鹤 |
| **同步工具风险** | skillshare v0.38.10 源码 review：默认 symlink、Windows 可退回复制、空源不清已有交付但 MCP/hooks/plugins 不在保护内、冲突需显式 `--replace-entry`、审计可被 `--force`/`--skip-audit` 绕过、软链并发“后保存者赢”无锁；用前 `--dry-run`，本项目前不直接引入 | 恒星 |
| **验收方法** | 改规则/技能链接后用各工具**新开会话**查加载记录/实际脚本，而非旧会话问“看到规则了吗”；记录 commit、客户端版本、启动目录、配置范围；失败先分辨入口没找到、候选被 override、导入未展开还是读了没执行 | 武子康、AI实验室 |

**知乎核心来源**：鸟窝《Home Repo 模式:把 Agent 的家安在一个仓库里》[Z1](https://zhuanlan.zhihu.com/p/2104517755328382237)；鹏鹏场《AI 编程跨多个仓库,怎么共用规则和工具?》[Z2](https://zhuanlan.zhihu.com/p/2111845765878489324)；feisan《智能体能跨仓库改代码,共享规则要有固定入口》[Z3](https://zhuanlan.zhihu.com/p/2111586979938842455)；谢彦《多个 Agent 共用一套规则》[Z4](https://zhuanlan.zhihu.com/p/2085420791684921253)；测试逆转大师《别把 Skill 装得到处都是》[Z5](https://zhuanlan.zhihu.com/p/2054874933805823454)；尹延《一套规范驱动双工具》[Z6](https://zhuanlan.zhihu.com/p/2113929711722223020)；武子康《CLAUDE.md 引用 AGENTS.md 后…》[Z7](https://zhuanlan.zhihu.com/p/2084692039145465366)；AI实验室回答 [Z8](https://www.zhihu.com/question/2075884873601004024/answer/2115144289437087428)；maomeme-AI [Z9](https://zhuanlan.zhihu.com/p/2119163550283339641)；百度Geek说 [Z10](https://zhuanlan.zhihu.com/p/2068702235966624768)；闲云野鹤 [Z11](https://zhuanlan.zhihu.com/p/2088663772055581067)；恒星 [Z12](https://zhuanlan.zhihu.com/p/2122331446081742028)。其余 Z13–Z15 见 raw。

## 6. 对本机的实践应用建议（2027-01-02 只读盘点）

### 6.1 当前环境（个人主机 `vince`，只读观测）

| 项目 | 观测 |
|---|---|
| Orca repo/workspace | `oc_ws`、`dsh_ws`、`my_trade_ws`（根目录均不是 git 仓库） |
| 实际 Git 仓库（`~/work` 深度 4） | `oc_ws/Obsidian`（HEAD a2e6221）、`dsh_ws/Obsidian`（161d09e）、`my_trade_ws/Obsidian`（03d3e96）三个工作区克隆（remote 均为 `git@github.com:VinceChenPA/Obsidian.git`；HEAD 不同，仅通过 `git pull --rebase`/`git push` 同步）；另 `my_trade_ws/quant_trading`。⚠️ 库内 `Obsidian/AGENTS.md` 仍写“三份副本：客户端主库 + OpenCode 副本 + DSH 副本”，**未提 `my_trade_ws/Obsidian`**；客户端主库路径未核实，实际至少为“3 个工作区克隆 + 客户端主库（另算）”，规则与现状不一致，迁移/指针设计前需先厘清（M1） |
| 共享规则 | `~/work/AGENTS.md`（OpenCode/DSH 向上查找；写边界、任务隔离、安全）；另有知识库 `AGENTS.md`、`quant_trading/AGENTS.md`、各 Bot `SOUL.md`；五样东西规则多处重复 |
| 共享技能 | `~/.agents/skills/` 约 57 项（39 项 Matt Pocock + getnote/openspec 等；OpenCode/DSH 自动读取）；这是 Matt 所说的“用户目录过渡方案” |
| 知识库 | Obsidian 独立 git 仓库，已有 raw/wiki/schema 三层、MOC、`log.md`、Ingest/Query/Lint、`AGENTS.md`；`oc_ws/Obsidian` 是工作库副本 |
| 工具/研究 | `oc_ws/scripts/`（如 `orca-stack-update.sh`）、`research/`、`impl/`、`tools/` 等位于非 git 的 `oc_ws/` 根下 |
| 写边界 | `~/work/AGENTS.md`：`oc_ws/` 仅 OpenCode 可写、`dsh_ws/` 仅 DSH 可写、同一文件禁止双 harness 同写、禁止 `$HOME` 作 cwd；Obsidian `AGENTS.md`：DSH 写入边界固定在会话启动目录，`cd` 不扩大 |
| 权限 | `~/.config/opencode/opencode.json`：`external_directory: ask`（`*`）、`sudo *` deny、`git push *` ask 等（未读/未输出密钥） |
| Bot home | `~/.orca/bots/` 由 Orca 管理（Brain、Bot Designer、Trader、Researcher、Implementor 等的 `SOUL.md`/`MEMORY.md`），不是普通 git 仓 |

判断：**已有“半个 Home Repo”的零件**（共享规则、全局技能、知识库 wiki、工具、Orca worktree 隔离），**缺一个私有、版本化的 Home Repo 入口与明确 Other Repos 指针**；但现有写边界与 harness 限制决定不能照搬“从 Home 启动写所有仓库”。

### 6.2 三个落地方案（待主人选择）

| 方案 | 做法 | 优点 | 局限/前提 |
|---|---|---|---|
| **A（建议先试点，前提是先实测 M2）** | 在 `oc_ws/` 下新建私有 git 仓库 `~/work/oc_ws/home/`（可注册为 Orca 新 repo/workspace） | 目标在 `oc_ws/` 内，写出不越现有写边界；OpenCode/Brain 可作主入口；不动 `~/work/AGENTS.md` | **需先实测从 `oc_ws/home` 启动时 OpenCode 项目根判定与 `external_directory: ask`**：若项目根被识别为 home，则 `oc_ws/Obsidian`、`oc_ws/scripts` 也在项目外，访问同样触发 ask；DSH 边界在 `dsh_ws/`，不能直接写；需避免双 harness 同写 |
| **B** | 新建顶层 `~/work/home/` 私有 git 仓库，各 harness 各 clone | 语义最干净、多 harness/团队可共享（类似 Obsidian 模式） | 需修改 `~/work/AGENTS.md` 加写边界例外与多副本同步规则；需主人拍板；运维稍高 |
| **C（过渡）** | 不建新仓：维护 `~/work/AGENTS.md` 指针 + 技能继续放 `~/.agents/skills/` + Obsidian 当 wiki | 零迁移 | 共享规则/工具仍无 Git 版本化，无法根治漂移；长期不满足 Home 核心价值 |

**建议**：先用 A 做 2–3 仓小试点（先在 `/tmp/opencode` 或临时测试目录验证项目根/权限，见 6.4）；并先厘清 M1 的 Obsidian 克隆/规则不一致，验证后再评估是否值得升级到 B。

### 6.3 内容分类（四桶法初稿）

| 内容 | 桶 | 去向 |
|---|---|---|
| 五样东西规则、跨仓通用约定 | shared/duplicate | 抽成 Home 共享规范单一来源；其他副本改为引用/指向（注意 Orca 管理的 Bot `SOUL.md` 不要随意改） |
| 39 项 Matt 公开技能、getnote、openspec 等 | installed | 保持现有安装/更新机制（`~/.agents/skills` 或上游插件），不复制进 Home |
| 自研/私有脚本（`orca-stack-update.sh`、本地模型封装、研究辅助脚本等） | shared | 可迁入 Home `scripts/`/`tools/`；删旧副本前确认引用 |
| 编码规范、词表、系统级决策/ADR | shared | Home `docs/`；正式笔记可留在 Obsidian 并互相链接 |
| Obsidian 知识库（raw/wiki/MOC/附件；多个工作区克隆 + 客户端主库） | canonical wiki，不入 Home | 不复制；Home AGENTS 指针指向本工作区对应的副本路径并提示“先读其 AGENTS.md、只写当前副本”；继续 git pull/push；先按 M1 厘清副本数量与 AGENTS 描述 |
| `quant_trading`、`oc_ws/research`、`impl` 等 | repo-specific | 原地保留；Home 只写指针/描述；需要版本化的先各自 git 化 |
| `~/.orca/bots/*` | harness 管理 | 不动 |
| `.env`、API/SSH key、token、模型权重/大文件 | 禁止入 Home（报告方安全提醒） | `.gitignore` + 私有仓库；凭据留原位；S1 原文允许非敏感 env 随仓，敏感密钥按本报告建议不入库 |

### 6.4 本机 Harness 注意点

- **OpenCode/opencode2**：`external_directory: ask` 的**触发范围取决于 OpenCode 对项目根的判定，需实测**（M2）：若从独立仓库 `~/work/oc_ws/home/` 启动时项目根被判定为 home，则 `~/work/oc_ws/Obsidian`、`~/work/oc_ws/scripts` 也在项目外，访问会触发 ask/卡自动化；不要预设仅“`oc_ws/Obsidian` 之外”才触发。试点前先在 `/tmp/opencode` 或临时测试目录验证（不改全局 `opencode.json`），再决定是否加允许路径，或把子仓 clone 在 Home 内并 gitignore（Matt 提到的变体）。`opencode.json` 全局共享，改动影响所有 opencode/opencode2 Bot。
- **DSH**：写边界固定在建会话时的目录，`cd` 不扩大；从 `dsh_ws` 启动无法写其他路径。若用 Home，需在 `dsh_ws` 内放一份只读/独立 clone，并遵守“禁止两 harness 同写同一份”；不要把 DSH 当跨仓写入口。
- **Codex**：沙箱/可写目录/审批需实测；先只读/研究或按需授权目录。
- **Orca**：Orca worktree 与“每仓 clone 一次 + 每功能 worktree”天然契合；Home 若要被 Orca 管理需注册为 repo/workspace；Bot home 不做 Home Repo；据 Bot 记忆记录（2026-12-23）worker 默认派 `oc_ws`，是历史记忆、是否现行需确认；若仍成立则与方案 A 位置一致便于试点。
- **技能发现与链路**：OpenCode/DSH 自动读 `~/.agents/skills`（本机 57 项；`~/.claude/skills`、`~/.config/opencode/skills` 于 2027-01-02 实测不存在）；Home 内 `.claude/skills` 或 `.agents/skills` 是否被所有 harness 自动发现需逐个验证。若未来放私有共享技能，参考“Home 内 `skills/<name>/SKILL.md` 为唯一真身 → `~/.agents/skills/<name>` 放软链入口”；修改 `~/.agents/skills` 属用户级、需主人确认；先用 `ls -ld`/`readlink` 查现有条目链路（安装器可能把入口链到副本，见知乎 Z5），再新开会话验证加载，失败只删入口软链不动源。不要盲目创建不存在的 Claude/OpenCode 目录。
- **规则文件加载差异**：本机 OpenCode/DSH/Codex 场景不要套用 Claude Code 专属 `@AGENTS.md`；若未来用 Claude Code，用“AGENTS.md 主干 + CLAUDE.md `@AGENTS.md` 薄引用 + 少量专属尾巴”，不要双写全文；Codex 同目录只取一份指令文件（override > AGENTS.md > 备用名），不叠加。改规则后用各自新会话验证实际加载。
- **Worktree 运维**：若试点并行任务，每任务准备 env 模板/依赖/独立端口、独立分支；清理用 `git worktree remove` 与 `git worktree prune`；当前工作区是独立 clone 非 submodule，无需 submodule 初始化，但未来用 submodule 需逐 worktree 初始化。
- **知识库同步**：不要把 Obsidian vault 嵌为 Home 子模块/副本，避免破坏各工作区克隆按库规则只通过 `git pull --rebase/push` 同步（库内“三份副本”描述需先按 M1 校正）；只用指针链接并写清本工作区副本路径、“先读 AGENTS、只写当前副本”。
- **安全**：Home 推荐私有；按报告方安全提醒，不入库 `.env`/token/SSH key/`service.json`/模型文件；迁移前检查 `git status` 与 `.gitignore`；工具集成用最小 OAuth scopes、token 安全存储/轮换/审计，只开放必要数据范围（Researcher 复核建议）；密钥可参考 `~/.env.secrets`（0600）+ 脱敏模板，但别把宽权限 token 放仓库。

### 6.5 试点步骤（待主人授权后再执行）

1. 定位置与所有权（方案 A/B；方案 A 先按 6.4 在临时目录验证项目根/权限；若需新建顶层目录或改 `~/work/AGENTS.md`，先让主人确认）。
2. 用文章四步 prompt 做只读盘点，产出现状→去向表与 Home AGENTS.md 草案（不改文件）；按“因什么而改”判断规则归属；同时按 M1 核对 Obsidian 客户端主库路径与各工作区克隆，厘清“三份副本”规则。
3. 建私有 Home Repo；`AGENTS.md` 写短引言 + Other Repos 指针（如本工作区对应的 Obsidian 副本（先读其 AGENTS、只写当前副本）、`my_trade_ws/quant_trading` 等）；只迁 1–2 项真正 shared 的内容；公开技能保持 installed；Obsidian 不复制；指针写清“何时读/先读 AGENTS.md”，并配路径存在性检查与 `git pull` 提示。
4. 先以 OpenCode 做一个小试点：用**一张真实跨仓需求单**（鹏鹏场建议）从 Home 查知识库资料 + 改 `oc_ws` 脚本之类的跨仓任务，观察权限询问、项目根判定、路径是否正确、是否需 git pull 提示、worktree 是否干净，记录结果；改规则/技能链接后按“新开会话验证实际加载”验收（知乎 Z7/Z8/Z12）。
5. 顺畅后再考虑加 `quant_trading` 指针、更多自研脚本或 DSH/Codex 独立 clone；并行任务按 §5 worktree 清单准备 env/依赖/端口；不顺就维持现状即可。
6. `todo.md` 已有「学习 Matt Pocock 介绍的 home repo 理念并应用于实际项目」条目：本报告覆盖调研部分；“应用”是否勾选由主人决定，本报告未改 todo。

## 7. 风险与边界速查

- **不必要**：单一仓库/单一 monorepo 已有统一根目录，不用套 Home。
- **敏感信息集中**：推荐私有仓库；敏感密钥/token 不入库（报告方安全提醒；S1 允许非敏感 env 随仓）、控制访问与备份。
- **工具集成权限**：CLI 集成 Gmail/Slack/Discord/GitHub/Calendar 等时权限与数据集中，用最小 OAuth scopes、token 安全存储/轮换/审计、只开放必要数据。
- **单点/同步**：共享规则改坏影响所有仓；指针只是提示词层指令（不自动 clone/授权/同步）；用 Git review + 提示“git pull” + 路径 lint/check + 定期复查。
- **跨仓交付非原子**：各仓各自 branch/commit/PR/CI/测试，部分失败需协调或回退。
- **写边界/权限**：Claude Code EnterWorktree 嵌套限制（作者自注未端到端验证）、DSH 固定写边界、OpenCode 外部目录 ask（触发范围需实测）——按 harness 调整启动目录/授权/嵌套 clone。
- **技能发现差异**：能访问目录 ≠ 对方 skills 自动加载；安装器 Symlink 可能链到副本，用 `ls -ld`/`readlink` 核对真实链路；改规则/链接后新开会话验证实际加载。
- **加载器语义**：`@AGENTS.md` 仅 Claude Code 支持；Codex 同目录只取一份指令文件（override > AGENTS.md > 备用名）；不要假设“共享同一段文字 = 各工具加载一致”。
- **CI/单独 clone**：子仓 CI 若依赖共享技能，删副本前确认可得；多工具共享层可用 CI 哈希检查防漂移。
- **Submodule/同步工具成本**：worktree 下 submodule 需初始化且支持不完整；binder 方案 2–6 仓、防 agent 改 `.gitmodules`；skillshare 等同步工具有软链并发“后保存者赢”、冲突覆盖、审计绕过风险，先 `--dry-run`，不直接替换 Git 真身。
- **规模/维护**：≤20 平铺、几百按域拆、几千 marketplace（经验值，非实测）；管好 worktree（env/依赖/端口/分支独占/remove+prune）、散文件、指针 lint。

## 8. 来源与相关

- 完整来源清单（[S1]–[S8]、Researcher 复核意见 [R1]、本机只读检查 [L1]–[L7]、局限与任务完成记录）：[[98.Raw/2027-01-02-matt-pocock-home-repo-理念与实践|研究报告原文 raw（2027-01-02 复核修订版）]]
- 知乎增量报告（Researcher，2027-01-02，含 Z1–Z15 全部来源、互动数据限制、证据分级与五样记录）：[[98.Raw/2027-01-02-home-repo-zhihu-增量研究|Home Repo 知乎高相关内容增量研究报告 raw]]
- 一手：Matt Pocock, [The Home Repo Pattern](https://aihero.dev/the-home-repo-pattern)（2026-11-12）；[YouTube: The Home Repo](https://www.youtube.com/watch?v=hWe-j78vNpc)（2026-11-12）；[X post](https://x.com/mattpocockuk/status/2120847219788308872)；AI Hero AI Coding Dictionary（[Home Repo](https://www.aihero.dev/ai-coding-dictionary/home-repo)、[Context pointer](https://www.aihero.dev/ai-coding-dictionary/context-pointer)、[Progressive disclosure](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)）
- 二手/实践：Bilibili [BV1BuWZ6REZ5](https://www.bilibili.com/video/BV1BuWZ6REZ5)；01Coder [YouTube 实测](https://www.youtube.com/watch?v=kwhlEbhhGHg)；HXLoLi [Home Repo 模式整理](https://hengxin666.github.io/HXLoLi/knowledge-base/%E5%B7%A5%E5%85%B7%E9%93%BE/Home-Repo%E6%A8%A1%E5%BC%8F-%E8%AE%A9Agent%E4%BB%8E%E4%B8%80%E4%B8%AA%E4%BB%93%E5%BA%93%E5%87%BA%E5%8F%91)；productivitytech [141 Stray Worktrees](https://productivitytech.io/claude-code-home-repo-pattern)
- 相关：[[03.Engineering/Common_Area/AI/matt-pocock-skills|Matt Pocock Skills — AI 编码方法论]]、[[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-团队协作实践|Matt Pocock Skills 团队协作实践]]、[[03.Engineering/Common_Area/AI/AI Agent 规则文件体系|AI Agent 规则文件体系]]、[[03.Engineering/Common_Area/AI/Orca-工作原理与Bot架构|Orca 工作原理与 Bot 架构]]、[[03.Engineering/Common_Area/AI/LLM-Wiki-实现现状|LLM-Wiki 实现现状]]
- 本报告未嵌入外部配图（研究型文字报告，无外部文章配图入库需求）。
