> 来源：应主人要求研究整理《Matt Pocock 的 Home Repo 理念与实践应用研究报告》（Brain / 知识库小管家，2027-01-02）
> 审定：主人直接要求研究并保存研究报告（2027-01-02）；2027-01-02 经 Researcher 只读复核后按意见修订（初版 commit a2e6221）
> 检索日期：2027-01-02（CST；所有网页均为当日访问）
> 用途：raw 层原始来源；提纯版见 03.Engineering/Common_Area/AI/Matt-Pocock-Home-Repo-理念与实践.md

# Matt Pocock 的 Home Repo 理念与实践应用研究报告

日期：2027-01-02（CST）  
研究问题：Matt Pocock 提出的 Home Repo（Home Repo Pattern）是什么、解决什么问题、如何运作；有哪些第三方实践与限制；如何应用到本机（个人主机 `vince`）当前的多仓库 / Orca / OpenCode / DSH / Codex 工作流。  
方法：优先一手来源（Matt Pocock 的 AI Hero 文章、YouTube 视频、X 推文、AI Coding Dictionary 词条），辅以中文翻译/搬运与第三方实践文章（明确区分证据等级）；本机现状为 2027-01-02 只读盘点（目录、Git、Orca repo 列表、现有 AGENTS/skills 结构），未改动任何文件。

## 摘要（一页以内）

**结论先行**：Home Repo 是 Matt Pocock 在 2026-11-12 提出的多仓库 Agent 工作模式——**单独建一个 Git 仓库（Home Repo），集中存放跨仓库共享的 skills、AGENTS.md、共享文档（编码规范/词表/系统级决策）、wiki 和自制工具；所有 Agent 会话都从 Home Repo 启动；Home Repo 的 AGENTS.md 用“每仓一行”的上下文指针（仓库名 + 是什么 + 本地路径 + 缺失时的 clone 地址/提示）指向其他业务仓库；业务代码、Git 历史、远端、issue 留在各自仓库。**

- **它解决的问题**：多仓共享的 skills/配置复制到 30–40 个仓库会产生同步漂移；放到用户目录（如 `~/.claude/skills`）容易长期不更新，而且用户目录更适合放个人偏好；跨仓库需求缺少全局入口与视野。
- **核心机制**：固定入口（Home Repo）+ 按需上下文指针（context pointer）+ 缺失时 clone + 并发时 `git worktree`；不是 monorepo 的替代品，而是“能合 monorepo 就合、合不了（公私仓混合、组织不采纳）时的现实退路”。
- **规模法则（经验值，未测量）**：约 20 个仓库以内平铺指针可行；几百个仓库按业务域分文件（progressive disclosure）；几千个仓库考虑 skills marketplace；5–10 个仓库也可用 submodule，但纯路径指针即可。20/400/几千均为 Matt 的经验示例，非实测上限（HXLoLi 亦指出为经验值）。
- **官方设置流程**：文章附一段可复制的 setup prompt，四步：① 盘点仓库；② 盘点共享材料并分四桶（shared / duplicate / repo-specific / installed）；③ 出迁移表与 Home Repo AGENTS.md 等主人批准；④ 建 Home Repo、搬共享物、在各子仓新分支删重复副本并提交（推送由人决定）。批准前只读、不读 `.env` 等秘密文件。
- **Matt 的实景**：Home Repo 同时是他的 personal wiki（Karpathy 式 LLM wiki，含业务敏感数据）和工具集（`wiki` CLI 集成 Gmail、Slack、Discord、YouTube、GitHub、Google Calendar、Cold Turkey 等），可完成“去 Discord 查反馈 → 进课程仓库修 bug → 用课程管理 skill 改课程”这类跨系统流程；`settings.json`、私有 skills（`.claude/skills`）随 Home Repo 版本化，团队共享同一 Home Repo。
- **第三方实践**：中文搬运/实测（Bilibili 翻译、01Coder）验证了固定入口和跨仓操作可行，但提醒“能访问业务目录 ≠ 该仓库的 skills 会自动被发现”；HXLoLi 的落地记录显示技能多副本会分叉，且子仓被单独 clone 的 CI 需另行保证共享技能可得；productivitytech 的 Claude Code 实践指出 `EnterWorktree` 只能进入启动目录内嵌套仓库的 worktree（作者自注：来自工具文档、未端到端跑完整流程），因而改用“从工作区启动 + CLAUDE.md 指向 Home Repo”的变体（单一第三方报告，未在本机复现）。
- **对本机的应用判断**：本机已具备 Home Repo 的大部分“零件”——共享规则（`~/work/AGENTS.md`）、全局技能（`~/.agents/skills/` 约 57 项）、知识库（Obsidian 多个工作区 git 克隆 + 客户端主库，规则与现状存在不一致）、共享工具（`oc_ws/scripts/` 等）、Orca worktree/workspace 隔离；但**缺一个私有、版本化的 Home Repo 与显式仓库指针**，且现有写边界规则会限制跨仓写入（OpenCode 只能写 `oc_ws/`、DSH 只能写 `dsh_ws/`；DSH 写入边界固定在会话启动目录、`cd` 不扩大；OpenCode 当前 `external_directory: ask`，其触发范围需实测）。
- **建议**：先做 2–3 个仓库的小范围试点，不要全量迁移；新建私有 Home Repo（位置需主人在 `~/work/oc_ws/home/` 与 `~/work/home/` 等方案中决定，并处理写边界规则）；只迁 shared/duplicate（如重复的五样东西规则、私有自定义技能/工具、共享规范与指引），公开安装技能保持 installed，Obsidian 作为 canonical wiki 仅用指针链接不复制；先由 OpenCode 在一个允许跨目录的入口验证跨仓任务（方案 A 先实测项目根与 `external_directory` 行为），再决定是否扩展。应用实施需主人另行确认；本研究未改工作区结构、未勾选 todo。

## 一、研究问题与范围

### 1.1 研究问题

1. Matt Pocock 所说的 Home Repo 是什么？它针对什么痛点？
2. 它由哪些部分组成？日常运作和设置流程是什么？
3. 在规模、团队协作、monorepo、CI/沙箱等场景下怎么定位？
4. 第三方实践反馈了哪些收益、限制和坑？
5. 在主人当前的本机环境（`~/work/oc_ws`、`~/work/dsh_ws`、`~/work/my_trade_ws`、Orca、OpenCode、DSH、Codex、Obsidian 知识库）中，如何理解和落地？

### 1.2 范围与不研究

- **范围**：Matt Pocock 2026-11-12 发布的 Home Repo Pattern 一手材料；中文翻译与第三方实践；本机工作区/技能/知识库结构只读盘点与应用建议。
- **不研究**：其他多仓工具（Nool、Jules 等）的详细对比；Orca 内部实现；实际执行迁移或修改任何配置/仓库（本次只研究并保存报告）。
- **证据分级**：
  - **一手**：AI Hero 文章《The Home Repo Pattern》；YouTube 视频《The Home Repo》；X 推文；AI Hero AI Coding Dictionary 词条（Home Repo / Context pointer / Progressive disclosure）。
  - **二手**：Bilibili 中文字幕搬运（ChHsich，AI 辅助转录+翻译+人工校对）；01Coder（小木头）实测视频；HXLoLi 知识库整理；productivitytech 的 Claude Code 落地文章；其他检索到的转述/整理。

## 二、背景：多仓 Agent 工作流的痛点

Matt 在视频与文章中把问题定义得很直接：当项目跨多个仓库时，**Agent 从哪个仓库启动，就只天然看得到哪个仓库**（会话开始时加载的 AGENTS.md、skills 描述、settings 全部来自启动目录）。只改一个仓库时没问题，甚至一个会话里跨目录改多个仓库、各出一个 PR 也能做到；真正难的是**每个会话都该带的共享材料放哪里**：

1. **复制进每个仓库**：skills、tooling、AGENTS.md、wiki 链接等复制到 30–40 个仓库；第二次修改规则时所有副本都要同步，漏改不会报错，不同仓库的 Agent 按不同版本规则工作（规则漂移）。
2. **放用户目录（如 `~/.claude/skills`）**：只有一份，哪里都能读；但对用户/团队不可见，随时间没人更新、落后于团队版本；而且用户目录应保留给“我自己怎么工作”的个人偏好，不应承担“团队要求怎么工作”的共享规则。

Matt 的 Home Repo 是第三条路：**把共享材料收进一个独立 Git 仓库，Agent 永远从它启动**；它像普通仓库一样能通过路径访问其他仓库，同时把共享材料版本化、可共享、只有一个副本。视频中还提到，他原本觉得这个技巧“太简单、不值得发”，在训练营答疑展示后在 X 上走红（推文 2026-11-12 发布；社交平台浏览/点赞计数随检索时点与抓取源变化，本报告不引用具体数字）。

## 三、定义与组成

### 3.1 官方定义

> A Home Repo is one repository that holds your skills, your AGENTS.md and your shared docs. You run your agent in the Home Repo. Its AGENTS.md holds a navigation pointer to each of your other repos, so the agent can open or clone them as it needs to. [S1]

AI Coding Dictionary 的定义与划分更精炼：Home Repo 持有跨仓库共享的 skills、AGENTS.md（带每个仓库的指针）、共享文档（编码规范、词表、系统级决策）和工具（如连接外部服务的 CLI）；**每个仓库保留自己的代码、自己的 AGENTS.md、构建/测试命令和仅关于该仓库的文档**。词表还提醒避免旧名 “agent repo” 与 “meta-repo”。[S5]

| 放进 Home Repo | 留在各业务仓库 |
|---|---|
| 跨仓库复用的 skills（含不外发的私有 skills） | 仓库代码 |
| Home 的 AGENTS.md（或 harness 启动时加载的 CLAUDE.md），含每个仓库的导航指针 | 该仓库自己的 AGENTS.md、构建与测试命令 |
| 共享文档：编码规范、术语表（glossary）、系统级决策/ADR | 只关于该仓库的文档 |
| 工具：如连接外部服务的 CLI（一手原文：所需环境变量也放在同一 Home Repo） | 该仓库的 Git 历史、远端、issue |
| 共享 wiki（可选；Matt 把自己的 personal wiki 放在 home） | 仓库专属 wiki/笔记（如有） |

**关键提醒（HXLoLi 整理、文章与复核意见）**：[S1][S6][R1]

- 文章特别指出：**编码规范是第一份值得共享的文档**——一套通用规范能跨项目迁移，又最容易复制走样。
- **私有仓库是推荐做法**：S1 在 setup prompt 中推荐新建**私有仓库**（理由是里面有私有 skills/内部路径/工具配置）；HXLoLi 整理也强调 Home 应为私有。这是推荐做法，并非 S1 明文绝对规则。
- **报告方安全提醒（与原文区分）**：S1 原文允许“工具所需环境变量放在同一 Home Repo”；本报告建议**敏感密钥/token 不入库**，用 `.env` + `.gitignore` 或密钥管理，仅非敏感配置随私有仓版本化；`.env` 等秘密文件保持原位、迁移前不读。
- **共享规则与仓库专属规则冲突时**：按 Researcher 复核补充的社区实践建议，优先把冲突修掉；每个仓库保留一个小的 AGENTS.md，只写该仓特有的事项，避免 Home 的 AGENTS.md 膨胀成“例外清单”（Matt 在评论回复中亦主张修掉冲突）。[R1]
- `settings.json` 等 harness 设置可版本化放进 Home Repo；团队场景下 Home Repo 本身就是要共享的东西，所有人都在其中跑 Agent。
- 对团队而言，用户目录只是过渡方案；理想状态是同一套 skills 跟着项目版本控制走。

## 四、运作机制

### 4.1 固定入口 + 上下文指针

1. **固定入口**：Agent 每次从 Home Repo 启动（不是从各业务仓库启动）；Home Repo 的 AGENTS.md（Claude Code 读 `CLAUDE.md`，其他 harness 按实际启动文件）是共享规则与仓库地图。
2. **每仓一行指针（context pointer）**：文章建议在 `## Other Repos` 一节，每仓写一行：

```
Storefront (Next.js app): ~/repos/acme/storefront. Clone from git@github.com:acme/storefront.git if missing.
Payments API: ~/repos/acme/payments-api. Read its AGENTS.md before changing it.
AI Hero: ~/repos/ai/ai-hero (git pull to view latest, likely out of date)
```

词条强调指针需要两样东西：**稳定路径 + 足够让 Agent 判断“何时值得跟过去”的描述**；只写路径，Agent 没有理由跟过去。指针只占一行上下文，背后文档可能数千 token，任务需要时才加载（progressive disclosure）。[S5]

3. **缺失即 clone，已有即用**：路径上已有仓库就直接工作；不存在则 Agent 按指针里的远端 clone。也有人把子仓 clone 进 Home Repo 内部再 gitignore。
4. **并发用 worktree**：每个仓库只 clone 一次；每个功能在该 clone 里开一个 `git worktree`，多个 Agent 可同时在同一仓库工作；代价是需要定期清理 worktree。
5. **跨仓会话与交付**：从 Home Repo 启动会话，可同时读多个仓库的代码、issue tracker，一次会话出多个仓库的 PR；跨仓 feature 的 grilling（需求盘问）也在 Home Repo 进行。**跨仓交付不是原子的**：Home Repo 只提供导航与共享上下文，每个仓库仍各自 branch/commit/PR/CI/测试，部分仓库失败时需要协调或回退。[R1]

**指针的边界（重要）**：指针只是**提示词层指令**——不会自动 clone、不会授予文件/命令权限、不会自动同步版本；它依赖 Agent 主动遵循与 harness 的权限/沙箱设置。建议指针附“何时读/先读 AGENTS.md”，并用简单 lint/check 检查路径是否存在、定期 `git pull` 防 stale pointer。[R1]

### 4.2 规模与替代方案（文章 FAQ；阈值为经验值、未测量）[S1][S5][R1]

| 规模 | 做法 |
|---|---|
| 约 20 个仓库以内 | 平铺“每仓一行”指针可行（经验值） |
| 几百个仓库（约 400） | 用 progressive disclosure：AGENTS.md 只指向“每业务域一个文件”（如 Billing / Storefront / Internal tools），域文件内再列该域仓库（经验值） |
| 几千个仓库 | skills 消费者太多，考虑 skills marketplace 分发（经验值） |
| 5–10 个仓库 | 可用 git submodules；但纯路径指针也能做同样的事，无需 submodule |
| 能合 monorepo 时 | **优先 monorepo**；Home Repo 是公私仓混合或团队不采纳 monorepo 时的替代/退路 |
| 团队 | Home Repo 本身是共享物，所有人在其中启动 Agent |
| CI / software factory | 把 Home Repo 放进沙箱，它按需 clone 其他仓库；工厂代码可放 Home Repo 或它指向的仓库[^1] |

[^1]: 原文问答原句：“Does it work in CI? Yes. In a software factory, put the Home Repo in the sandbox, and it clones the other repos as it needs them. The code that runs the factory lives in the Home Repo, or in one of the repos it points at.”

### 4.3 官方设置流程（setup prompt 四步）[S1]

文章提供了一段可直接粘贴到新会话的 prompt（Agent 在存放各仓库的目录中启动），核心约束：**事实自己查（文件系统/git/gh，可用 subagents 做宽搜索），只把决策交给人；决策分轮编号并给推荐答案（回“yes”即可接受）；Step 3 批准前只读；secrets 留在原地不读（`.env` 等）**。

1. **Step 1：盘点仓库**——找家目录下所有 git 仓库（跳过依赖目录），记录路径、远端、公私、最后提交日期；第一轮问：哪些仓库进指针（推荐最近有提交的）、Home Repo 放哪（推荐新私有仓库，放在其他仓库旁边）、个人还是团队共享、harness 启动加载 `AGENTS.md`/`CLAUDE.md` 还是两者。
2. **Step 2：盘点共享材料**——跨所选仓库与用户级技能目录（如 `~/.claude/skills`）列出每个 skill（含 `SKILL.md` 的目录）、每个 AGENTS.md/CLAUDE.md、每个写给 Agent 的文档（编码规范、词表、ADR），把每项分到且只分到一个桶：
   - **shared**：跨仓库都成立；
   - **duplicate**：多处相同/相似，先 diff，标出最新版；
   - **repo-specific**：只关于某个仓库的代码、命令、领域；
   - **installed**：从公开 skills 仓库或 marketplace 安装的。
3. **Step 3：定计划**——给出每项的现状、去向表：shared/duplicate 搬到 Home Repo（只留最新一份），repo-specific 留在原仓，installed 保持安装；下面附 Home Repo 的 AGENTS.md 草案（短引言 + “Other Repos” 每仓一行；需要时加提示，如“先读它的 AGENTS.md”；超过约 20 仓按业务域拆文件）；等主人批准。
4. **Step 4：执行**——创建 Home Repo 与 AGENTS.md（若 harness 加载别的文件名，加一行指向 AGENTS.md）；把 shared 项拷入（技能目录整体保留）；在**每个子仓库的新本地分支**删除已搬走的副本（repo-specific 保留）；在 Home Repo 提交（推送由人决定）；逐行报告结果、各子仓分支、跳过的项与原因。

### 4.4 Matt 自己的 Home Repo 实景（视频导览）[S2][S3][S6]

- **目录结构**：Home Repo 里有 `CLAUDE.md`/`AGENTS.md`（导航指针）、`.claude/skills/`（私有 skills，不公开发布，因为对其业务极敏感且“非常好”）、`settings.json`（变更全团队下次启动即生效）、`wiki/`（personal wiki）、以及一组自定义工具。
- **导航指针示例**：skills 在 `repos/skills`，热门仓库课程视频管理器、CO5 项目、AI coding crash course 等各有一行；加新仓库只需编辑 AGENTS.md。
- **Wiki**：他称 Home Repo 为 personal wiki，里面是 Karpathy 式 LLM wiki，大量 Markdown 文件保存对生意重要的数据，可查询、可抽取用于课程制作与内容创作。HXLoLi 引述其 `chief-of-staff` skill 的具体实践：`index.md` 列每页一句摘要；每页只讲一件事；来源只引用不复制；三个动作 ingest/query/lint；写历史不写“现在”（带日期/提交号，过时标旧）。[S6]
- **Tooling**：在 wiki 目录运行 `wiki help` 可见大量集成：Gmail、Slack、Discord、YouTube、GitHub、Google Calendar、AI Hero、Cold Turkey 屏蔽、发布一次性 HTML 报告、追加 buffer 等；他称采用 Home Repo 后“写工具胆子大了很多”，因为工具只需要在一个地方能被用上。示例：让 Agent 去 Discord 查一条消息，再去 crash course 仓库修 bug，最后用课程管理（CVM）skill 直接修改课程。
- **Monorepo 立场**：他在 Vercel 做过 Turborepo 开发者布道，很喜欢 monorepo；能合就合，不能合（公私混用、政治意愿）才用 Home Repo。视频称该模式可管 20–30–40 个仓库，400 个仓库需渐进披露。

## 五、第三方实践与反馈

### 5.1 Bilibili 中文搬运

ChHsich 搬运/翻译（约 8:54；注：不同快照显示 8:53/8:54；标题《Matt Pocock 讲解：让所有 Agent 都从同一个仓库启动丨home repo 模式》，字幕标注 AI 辅助转录+翻译并人工校对）与英文视频同源，中文简介概括了同一要点：把 skills/配置/wiki/工具放一个仓库，Agent 每次从这里启动；AGENTS.md 指向其他仓库路径；缺失则 clone；并发开 worktree；公有私有混合时 Home Repo 是现实做法；配套 prompt 在 `aihero.dev/the-home-repo-pattern`。**本项是翻译搬运，不是独立证据。**[S4]

### 5.2 01Coder（小木头）实测：Antigravity 上的两仓验证（二手视频，未在本机复现）[S7]

- 用 Pi 的 monorepo 举例说明：已有统一仓库根目录就不需要再建 Home；真正需要 Home 的是多个独立仓库且不适合合并的场景。
- 在自己的环境（`github-home` 独立 Git 仓库 + 视频工具仓库 `Boring Video Studio` + 博客内容仓库 `verysmallwoods`）实践：Home 保存共享原则、业务仓库导航与任务说明；两个业务仓库保留原位置，Home 通过导航联系起来；同一会话中跨仓库修改工具并在内容仓库验证。
- **关键限制**：在 Antigravity 中把业务目录加为文件夹资源后，**能访问业务目录并不代表业务仓库里的 skills 会自动进入会话**；不同工具/Agent 的 skill 发现规则不同，业务专属能力如何接入需按具体工具配置（是集中进 Home 还是保留在业务仓库选择性引用需自行选择）。
- 建议从两个常一起工作/共享规则与工具的仓库开始，写清“谁负责什么、改哪里、在哪里验证”，跑通小任务后再扩展；认为 Home Repo 不是颠覆式创新，而是已有规则/工具/导航的顺手的组织方式。

### 5.3 HXLoLi 的中文落地整理（含实践观察；二手整理，未在本机复现）[S6]

- 项目 HXLoLis 本身已是“半个 home repo”：根目录是 git 仓库，用 submodule 挂十个子仓，`.agents/skills` 放共用 skill；公私混合正好是 monorepo 合不了的情况。
- 观察到的真实漂移：`hx-agent-notes` 有五份副本，其中一份与根目录分叉（SKILL.md 少两段门禁报告规则，另有 9 个文件不同），且漏改不报错。
- 落地注意：HXLoLi 强调 Home Repo 应为私有仓库；子仓会被单独 clone 的地方（CI、别人只拉一个仓库）要单独想——删副本前先确认 CI 拿得到根目录那份；会话入口应映射到 Home 根而不是子仓，否则根目录的 skill 与 AGENTS.md 看不见；指针要写清“是什么”，需要时加“先读 AGENTS.md”。
- 文末还给出“Other Repos” 草稿示例：每行包含名称（描述/技术栈）、相对路径、缺失时 clone 的远端/URL、私有/先读 AGENTS.md 等提示。

### 5.4 productivitytech：Claude Code 上的变体与 141 个散落 worktree [S8]

- 作者把 Claude Code 启动在 `~/repositories` 以访问所有仓库，后来该目录积累 164 个 clone、141 个同级 worktree、71 个散文件、50 个非仓库目录，总计 54 GB。
- **Harness 特定限制（作者自注：来自工具文档、未端到端跑完整流程）**：Pocock 版本是“从 Home Repo 启动”，但在 Claude Code 中 `EnterWorktree` 只能切换到会话启动目录内嵌套仓库的 worktree，且 `cd` 到外部目录不会跨命令持久化；因此从 Home Repo 启动时，其他 clone 在启动目录之外不可达。作者改为：**仍从 `~/repositories` 启动，根目录放一个短的 CLAUDE.md 指向 Home Repo/指针文件**；Home Repo 保持“地图 + 共享规则”，worktree 放在各 clone 内部（`.claude/worktrees/task`）。
- 实践要点：指针文件按业务域生成并加 lint 防漂移；散文件放会话 scratchpad/`_inbox`/`_archive`，不放根目录；这是单一第三方报告，未在本机复现，作者亦未端到端跑完整流程，Claude Code 行为也可能随版本变化。

### 5.5 其他二手信息（仅作检索线索）

- 检索还见到 Nool 的对比文章（Home Repo vs Nool workspace）、Medium 实测文章、Facebook 转述等，均未作为本报告关键证据；核心事实以上述一手来源与可追溯实践为准。

## 六、分析：它为什么有效、什么时候不成立

### 6.1 为什么有效

1. **单一可信共享层**：共享 skills、规范、词表、工具在 Home Repo 只存一份并版本化；改一处 team/个人下次启动即生效，避免 30–40 份副本漂移。
2. **上下文成本低**：每仓一行指针只占少量 token，具体文档/代码跟过去才加载（progressive disclosure）；让 Agent 知道“还有什么、在哪里、何时值得看”，而不是把全部内容塞进 AGENTS.md。
3. **代码存储边界与 Agent 指挥边界解耦**：业务仓库原地保留历史/远端/issue/CI/发布；Home Repo 只做指挥入口与共享层，迁移成本低、无需组织同意合仓。
4. **工具与知识沉淀的入口**：固定启动点让 Wiki 与 CLI 工具容易有机生长（Matt 的 personal wiki + `wiki` 命令）；跨系统任务可在同一会话组合数据源与代码修改。
5. **对个人多项目也适用**：本机已有多工作区/多仓库、共享技能与知识库，Home Repo 可以把“散落在 home 目录的约定”收拢成可版本化的入口。

### 6.2 什么时候不成立/风险点

| 风险/限制 | 说明 | 缓解 |
|---|---|---|
| **不必要** | 单一仓库/单一 monorepo 已有统一根目录，不需要再套 Home Repo | 能合 monorepo 就合；仅多仓且合不了时用 |
| **敏感信息集中** | 私有 skills、工具 env、内部路径、wiki 敏感数据集中在一个仓库 | Home 推荐私有（S1 建议新私有仓，HXLoLi 强调）；报告方安全提醒：敏感密钥/token 不入库，`.env` 不读不提交，仅非敏感配置随仓版本化；控制访问与备份 |
| **工具集成权限集中** | Home 的 CLI 可集成 Gmail/Slack/Discord/GitHub/Calendar 等，能读到的业务数据与凭据集中 | 最小 OAuth scopes；token 安全存储/轮换/审计；只开放必要数据与工具；按需启用 [R1] |
| **单点与同步** | 改坏共享规则影响所有仓库；本地 clone/指针可能过期 | Git 版本控制 + review/测试；指针加“先 git pull”提示；定期复查；用 lint/check 校验指针路径存在 [R1] |
| **写边界/权限** | 各 harness 对启动目录外写入限制不同：如 Claude Code `EnterWorktree` 嵌套限制、OpenCode `external_directory` 权限、DSH 写边界固定等 | 选适配的 harness/启动目录；allowlist；把子仓 clone 到 Home 内并 gitignore；或采用“工作区根 CLAUDE.md 指向 Home”变体 |
| **技能发现差异** | 能访问业务目录不代表其 skills 自动加载；skills 受 harness 与启动目录/用户目录影响 | 共享 skills 放 Home 的 `.claude/skills` 或统一安装机制；业务专属 skills 明确按工具配置（01Coder 提醒） |
| **CI/单独 clone** | 子仓单独 clone 时可能拿不到 Home Repo 中的共享技能/规则（HXLoLi 提醒） | 删除子仓副本前确认 CI 依赖；必要保留精简副本或让 CI 可获取共享仓库 |
| **规模** | 仓库太多指针成为负担 | ≤20 平铺；几百按域拆文件；几千用 marketplace（20/400/几千均为经验值，非实测） |
| **纪律/维护** | worktree 堆积、文件散落、工具腐化 | 统一 worktree 位置与清理；松散文件入 inbox/archive；lint 指针与文档漂移 |
| **Harness 演进** | 第三方实践基于特定版本/工具，行为可能变化 | 小范围试点验证，不一次性全量迁移 |

## 七、针对本机当前环境的实践应用建议（2027-01-02 只读盘点）

### 7.1 本机现状（只读观测）

1. **Orca 工作区**：`orca repo list` 显示三个 repo/workspace：`oc_ws`（`/home/vince/work/oc_ws`）、`dsh_ws`（`/home/vince/work/dsh_ws`）、`my_trade_ws`（`/home/vince/work/my_trade_ws`）；它们根目录本身**不是 git 仓库**。
2. **实际 Git 仓库**（`~/work` 深度 4 内）：`oc_ws/Obsidian`（HEAD a2e6221）、`dsh_ws/Obsidian`（161d09e）、`my_trade_ws/Obsidian`（03d3e96）三个工作区克隆，remote 均为 `git@github.com:VinceChenPA/Obsidian.git`（三者当前 HEAD 不同，仅通过 `git pull --rebase`/`git push` 同步）；另有 `my_trade_ws/quant_trading`。**库内 `Obsidian/AGENTS.md` 仍写“三份副本：客户端主库 + OpenCode 副本 + DSH 副本”，未提 `my_trade_ws/Obsidian`**；Obsidian 客户端主库路径本次未核实，因此“3 个工作区克隆 + 客户端主库（另算）”的总数与库内“三份副本”规则本身已不一致，迁移/指针设计前需先厘清（M1）。
3. **共享规则**：`~/work/AGENTS.md`（约 3 KB，OpenCode 与 DSH 从 cwd 逐级向上查找读取）；另有各工作区/知识库自己的 AGENTS.md（例如 `Obsidian/AGENTS.md` 入库 schema、`quant_trading/AGENTS.md`、各 Bot 的 `SOUL.md`）。五样东西规则目前在多处重复出现。
4. **共享技能**：`~/.agents/skills/` 下约 57 项，包含 39 项 Matt Pocock skills 及 getnote/openspec 等；安装记录注明 OpenCode 与 DSH 都自动读取该目录（`~/.claude/skills` 与 `~/.config/opencode/skills` 在该主机不存在，2026-12-18 实测）。这正是 Matt 所说的“用户目录过渡方案”。
5. **知识库**：Obsidian vault 是独立 git 仓库，已有完整的 raw/wiki/schema 三层、MOC、`log.md`、`AGENTS.md` 入库流程与 lint；`oc_ws/Obsidian` 是主工作副本之一。
6. **工具**：`oc_ws/scripts/`（如 `orca-stack-update.sh`）、`oc_ws/research/`、`oc_ws/impl/`、`oc_ws/tools/`、`oc_ws/models/` 等位于非 git 的 `oc_ws` 根下（部分研究/实测文档与脚本未版本化）。
7. **写边界与权限约束（关键）**：
   - `~/work/AGENTS.md`：`oc_ws/` 只允许 OpenCode agent 写入；`dsh_ws/` 只允许 DSH agent 写入；同一项目/文件不要让两个 harness 同时写；禁止以 `$HOME` 作为 cwd/workspace 根；不要修改 harness 自身状态。
   - Obsidian 库 `AGENTS.md`：DSH 写入边界是建会话时记录的目录，会话内 `cd` 不会扩大它。
   - `~/.config/opencode/opencode.json`：permissions 里 `external_directory` 对 `*` 为 `ask`；`shell` 对 `sudo *`、`read` 对 SSH 私钥等有 deny，`git push *` 为 ask。
   - Orca Bot home 在 `~/.orca/bots/`（`SOUL.md`/`MEMORY.md` 等），由 Orca 管理；当前 5 个 Bot 分别为 Brain、Bot Designer、Trader、Researcher、Implementor。

### 7.2 契合度判断

**已有“半个 Home Repo”的零件**：

- 共享规则（`~/work/AGENTS.md`）+ 全局技能（`~/.agents/skills/`）+ 共享知识库（Obsidian vault）+ 自建工具（`oc_ws/scripts` 等）+ 并行隔离（Orca worktree/workspace）。
- 协作习惯（每次任务留五样东西、知识库 raw/wiki 分离、Bot 有 SOUL/MEMORY）与 Home Repo 的“shared steering + wiki + tooling”高度同构。

**缺口**：

- 没有统一的、私有的、**版本化的 Home Repo** 入口；`~/work/AGENTS.md`、`oc_ws/scripts`、`oc_ws/research` 等不在 Git 里；共享规则/技能分散在不同位置（用户目录、工作区根、Bot home、知识库）。
- 没有明确的“Other Repos”指针地图；新 Agent 会话仍从各工作区或 Bot home 启动，跨仓任务依赖人工在提示中给路径。
- 现有工作区/写入边界与 harness 限制使“从 Home Repo 启动去写其他仓库”不能照搬 Matt 的默认形态；必须先做权限/边界设计。
- 复制/重复项存在：五样东西规则多处重复；技能有全局安装与上游更新机制；知识库至少 3 个工作区克隆 + 客户端主库（且库内“三份副本”规则未覆盖 `my_trade_ws/Obsidian`，需先厘清）；Bot 规则也有副本。

### 7.3 定制方案建议（供主人决策，未执行）

#### 方案 A（推荐先考虑）：在 `oc_ws` 下建 OpenCode 拥有的 Home Repo

- 位置示例：`~/work/oc_ws/home/`（新建私有 Git 仓库，挂远程备份）；作为 Orca 的新 repo/workspace 或现有 `oc_ws` 下的子目录使用。
- 优点：目标位于 `oc_ws/` 内，写出不越现有写边界；OpenCode/worker 可直接作为主入口；不需要先改 `~/work/AGENTS.md` 边界规则。**此前提需先按 7.5 实测**：若从 `oc_ws/home` 独立 `.git` 启动 OpenCode 时项目根被识别为 home，则访问 `oc_ws/Obsidian`、`oc_ws/scripts` 也可能触发 `external_directory: ask`（M2）。
- 局限：DSH 不能写它（DSH 边界在 `dsh_ws/`），Codex/Bot 若需写也需授权；若要 DSH 也用，只能只读或按需要另克隆一份（避免两个 harness 同写同一份）。
- 适合先由 OpenCode/Brain 试点：共享规范、工具脚本、私有技能、跨仓指针（指向各工作区对应的 Obsidian 副本、quant_trading、dsh_ws 的文档/路径；指针需写清“先读其 AGENTS.md、只写当前副本”）。

#### 方案 B：新建 `~/work/home/` 顶层共享 Home Repo

- 优点：语义最干净，不隶属于某一个 harness 工作区；团队/多 harness 可各自 clone（类似 Obsidian 模式）。
- 前置：需要在 `~/work/AGENTS.md` 中新增例外与所有权规则（谁可写、是否多克隆同步、禁止双写），本质上是一次规则变更，需主人拍板。
- 局限：`$HOME` 仍不能作 cwd（`~/work/home` 可以）；OpenCode `external_directory` 与 DSH 边界仍需配置；运维成本略高。

#### 方案 C：不新建独立仓库，只把 `~/work` 变成“准 Home Repo”

- 做法：不迁移代码，只维护 `~/work/AGENTS.md` 的 Other Repos 指针 + 共享技能继续放 `~/.agents/skills`；`Obsidian/` 继续当 wiki。
- 优点：零迁移、立刻可用。
- 局限：没有 Git 版本化共享规则/工具，仍会漂移；`~/work` 不是仓库且被禁止作为 $HOME 替代/多 harness 共用，长期不满足 Home Repo 核心价值（单一可信共享层）。适合作为过渡。

#### 推荐：先 A 试点，验证后再评估 B

先以方案 A 做 2–3 个仓库的小试点（试点前先按 7.5 在 `/tmp/opencode` 或临时测试目录验证 OpenCode 项目根判定与 `external_directory: ask` 触发范围）；若跨 harness 协作确实需要同一 Home，再讨论方案 B 与规则例外。

### 7.4 内容分类建议（基于 Matt 的四桶法，初稿）

| 内容 | 建议桶 | 去向/说明 |
|---|---|---|
| `~/work/AGENTS.md` 中的五样东西规则、跨仓通用约定 | shared/duplicate | 抽成 Home Repo 的共享规范单一来源；各工作区/知识库/Bot 副本改为引用或在迁移时保留精简指针（注意 Bot SOUL.md 由 Orca 维护，修改需谨慎/主人确认） |
| Matt Pocock 39 项公开 skills、getnote、openspec 等已安装技能 | installed | 保持在现有安装/更新机制（`~/.agents/skills` 或上游插件），不复制进 Home；Home 只放私有/自研 skill |
| 自研/私有脚本（`orca-stack-update.sh`、本地模型封装、研究/实测辅助脚本等） | shared | 可迁入 Home Repo 的 `scripts/` 或 `tools/`；移除 `oc_ws` 中旧副本前先确认引用 |
| 共享文档：编码规范、术语表、系统级决策/ADR | shared | Home Repo 的 `docs/`；知识库可保留正式笔记并互相链接 |
| Obsidian 知识库（raw/wiki/MOC/log/附件；多个工作区克隆 + 客户端主库） | repo-specific/canonical wiki | **不复制进 Home**；Home AGENTS 指针指向本工作区对应的知识库路径并提示“先读其 AGENTS.md、只写当前副本”；继续 `git pull/push` 同步；先按 M1 厘清副本数量与 AGENTS 描述 |
| `my_trade_ws/quant_trading`、`oc_ws/research`、`impl` 等业务内容 | repo-specific（或独立 git 仓） | 代码/资料留在原处；Home 只加指针/描述；需要版本化的可先各自 git 化 |
| `~/.orca/bots/*`（SOUL/MEMORY） | harness 管理 | 不动；由 Orca 管理。若 Home 成为共享规则来源，可让 Bot 规则引用其路径 |
| `.env`、API key、SSH key、token、模型权重/大文件 | 禁止入 Home（报告方安全提醒） | 留原位或密钥管理；`.gitignore` 防误提交；Home 推荐私有（S1 建议新私有仓；敏感密钥不入库与 S1 允许非敏感 env 随仓区分） |

### 7.5 针对本机 Harness 的落地点与坑

1. **OpenCode / opencode2**：
   - 当前配置 `external_directory: ask`，但**是否触发取决于 OpenCode 对项目根的判定，需实测（M2）**：若从新建独立仓库 `~/work/oc_ws/home/` 启动时项目根被识别为 `home`，则 `~/work/oc_ws/Obsidian`、`~/work/oc_ws/scripts` 也在项目外，访问同样会触发 ask；自动化场景可能被卡住。不要预设“仅 `~/work/oc_ws/Obsidian` 之外”才触发。试点前先在 `/tmp/opencode` 或临时测试目录验证（不改全局配置），必要时加允许列表，或把目标子仓 clone 在 Home Repo 内部并 gitignore（Matt 视频提到的变体）。
   - `opencode.json` 是全局共享的，改动影响所有 opencode/opencode2 Bot；建议先用独立配置/测试目录验证（与 2026-12-27 本地模型接入研究结论一致）。
2. **DSH**：
   - 写入边界是建会话时记录的目录，`cd` 不会扩大；从 `dsh_ws` 启动无法直接写 `oc_ws/home` 或其他路径。若要让 DSH 使用 Home Repo，需在 `dsh_ws` 内放一份 Home 克隆（且避免与 OpenCode 双写同一份），或只在 Home 做只读导航/研究；不要把 DSH 当作跨仓写入口。
3. **Codex**：
   - 当前以 DeepSeek 配置运行；其沙箱/审批与可写目录需实际测试。可先让 Codex 在 Home Repo 只读/研究，或按需授权目录。
4. **Orca**：
   - `oc_ws`、`dsh_ws`、`my_trade_ws` 已作为 Orca repo 登记；Orca 的 worktree 机制与 Home Repo 的“每仓 clone 一次 + 每功能 worktree”天然契合，但 Home Repo 本身若要被 Orca 管理，需作为新的 repo/workspace 注册（或放在已有 repo 内）；Bot 绑定的 workspace/folder 与并行任务边界需一并设计。
   - Bot home 不是 git 仓库，不应作为 Home Repo；Bot 自己的 `SOUL.md`/`MEMORY.md` 由 Orca 管理。
   - 据 Bot 记忆记录（2026-12-23）worker 默认派到 `oc_ws`；该记录是历史记忆，是否仍为现行配置需确认；若仍成立，则与方案 A 的 Home Repo 位置一致，便于逐步试点。
5. **技能发现**：
   - OpenCode/DSH 自动读 `~/.agents/skills`；Home Repo 内的 `.claude/skills` 或 `.agents/skills` 是否能被所有 harness 自动发现需按工具验证（01Coder 提醒不同工具不同）。稳妥做法：公开技能继续走现有安装；私有共享技能先放 Home Repo，并按 harness 文档链接/安装到用户级目录（注意版本控制与同步）。
6. **知识库同步**：
   - 不要将 Obsidian vault 嵌入 Home Repo 作为子模块/副本，以免破坏各工作区克隆按库规则只通过 `git pull --rebase/push` 同步的做法（库内“三份副本”描述需先按 M1 校正）；Home 的 AGENTS.md 只写指针与“先读 AGENTS、只写当前副本”的提示。
7. **敏感信息**：
   - Home Repo 推荐私有；按报告方安全提醒，`.env`、token、SSH key、`service.json`、模型文件、大附件不入库（与 S1 允许非敏感 env 随仓的原文口径区分）；迁移前用 `git status`/`.gitignore` 检查，避免把 `~/.agents/skills` 中带凭据的配置带入。

### 7.6 建议的试点步骤（待主人授权后执行）

1. **定位置与所有权**：在方案 A/B 中选定；方案 A 先按 7.5 在临时目录验证 OpenCode 项目根判定与 `external_directory: ask`；如需新建顶层目录或修改 `~/work/AGENTS.md` 写边界，先由主人确认。
2. **只读盘点 + 出表**：用文章四步 prompt 的 Step 1/2 盘点现有仓库/共享材料/重复项，产出“现状→去向”表与 Home AGENTS.md 草案；此步不改文件；同时按 M1 核对 Obsidian 客户端主库路径与各工作区克隆，厘清“三份副本”规则。
3. **只做最小迁移**：建私有 Home Repo；写入 `AGENTS.md`（短引言 + Other Repos 指针：例如本工作区对应的 Obsidian 副本（先读其 AGENTS、只写当前副本）、`my_trade_ws/quant_trading` 等）；迁入 1–2 项真正共享的东西（如五样东西规则文档、1 个通用脚本或私有 skill）；公开技能保持 installed；Obsidian 不复制；指针写清“何时读/先读 AGENTS.md”，并配路径存在性检查与 `git pull` 提示。
4. **选 OpenCode 做小试点**：从 Home Repo 处理一个跨仓只读/有限修改任务（例如查知识库资料 + 改 `oc_ws` 中脚本），观察权限询问、项目根判定、上下文是否找对路径、是否需要 git pull 提示、worktree 是否干净；记录结果。
5. **评估是否扩大**：若顺畅，再考虑加 `my_trade_ws/quant_trading` 指针、把更多自研脚本迁入、增加 DSH/Codex 的只读或独立 clone 方案；若不顺，保留 `~/work/AGENTS.md` + `~/.agents/skills` 现状即可，不必为概念而迁移。
6. **安全与维护**：Home Repo 私有远程备份；加 `.gitignore`；指针与共享文档变更走提交记录；定期清理 worktree 与过期指针；子仓若有 CI 单独 clone，先确认共享技能副本策略；工具集成遵循最小 OAuth 权限、token 安全存储与审计。
7. **Todo 状态**：`todo.md` 中「学习 Matt Pocock 介绍的 home repo 理念并应用于实际项目」的“调研”部分由本报告覆盖；“应用”部分是否勾选/更新由主人确认，本报告不改 todo。

## 八、结论

1. **理念一句话**：Home Repo = 一个存共享 skills/AGENTS.md/共享文档/wiki/工具的独立 Git 仓库 + 每仓一行的路径指针；Agent 从这里启动、按需打开/克隆/开 worktree 操作其他仓库；业务代码原地不动。
2. **价值**：用极低迁移成本把“多仓共享规则/技能/工具/知识”变成单一、版本化、可共享的入口；通过指针与渐进披露控制上下文成本；特别适合公私混合、多客户端/多工具、不能合 monorepo 的多仓环境。
3. **边界**：能合 monorepo 就合；Home Repo 不是银弹；推荐私有仓库与密钥纪律（敏感密钥不入库，与 S1 允许非敏感 env 随仓区分）；harness 写边界/技能发现/CI 单独 clone/规模与维护是主要坑；指针只是提示词层指令，跨仓交付非原子；实践时需按具体 Agent 调整（如 Claude Code EnterWorktree、Antigravity 技能发现）。
4. **对主人本机**：已有共享规则、共享技能、Obsidian wiki、工具与 worktree 的雏形，适合做小范围试点；但现有写入边界（OpenCode 限 `oc_ws`、DSH 限 `dsh_ws` 且边界固定）、OpenCode `external_directory: ask`（触发范围需实测）、Obsidian 多个工作区克隆及库内“三份副本”规则与实际不一致，决定了不能照搬“从 Home 直接写所有仓库”。建议先用方案 A（`oc_ws/home/`，OpenCode 主入口）在验证项目根/权限后小试点，专注于真正 shared/duplicate 的少量内容；验证后视需要再讨论顶层 `~/work/home/` 与规则例外。

## 九、局限

- **时间为点状快照**：所有网页/视频/推文检索于 2027-01-02；Home Repo 概念/工具/第三方实践可能继续演进。
- **一手内容获取方式**：文章与词典词条由 Tavily extract 获取全文；YouTube 视频内容来自 Tavily 提取的英文 transcript（自动字幕可能有误，本报告只引用可读要点）；X 推文经 Tavily extract 仅得正文与元数据（本报告未依赖推文作为细节来源）；Bilibili 字幕/简介为第三方翻译，与原文可能存在细微差异。
- **第三方实践未独立复现**：01Coder、HXLoLi、productivitytech 等均为他人环境/文章报告；其对 Antigravity/Claude Code/CI 的行为描述未在本机验证，可能随版本变化（productivitytech 作者亦自注 EnterWorktree 限制来自工具文档、未端到端跑完整流程）。本报告未实际创建 Home Repo、未迁移任何文件、未测试跨仓写入。
- **本机盘点仅只读快照**：`orca repo list`、目录与 git 检查（`~/work` 三个工作区 Obsidian 克隆 HEAD 分别 a2e6221/161d09e/03d3e96）、`~/.agents/skills` 数量、配置文件权限等均为 2027-01-02 观测；未定位 Obsidian 客户端主库路径，因此实际副本总数只确认“至少 3 个工作区克隆 + AGENTS 所述主库”；OpenCode 从独立 Home 仓库启动时的项目根判定与 `external_directory: ask` 触发范围未实测；未读取任何密钥/凭据内容，未覆盖所有机器/其他副本（例如 Windows 主库或阿里云主机可能另有状态）。
- **复核与修订**：本报告初版由 Brain 编写（非 Researcher 正式研究产出）；2027-01-02 由 Researcher 只读复核，提出 M1–M4 必改项与优化项 [R1]；本版已按意见修订。Researcher 复核本身为只读抽查，未逐句核对全部二手原文、未在本机验证第三方 harness 行为。
- **未包含经济/效率量化**：未测算迁移成本、token 节省、维护收益，仅基于公开实践与现状判断。

## 十、来源清单（检索日期均为 2027-01-02）

**一手来源**

- [S1] Matt Pocock, "The Home Repo Pattern", AI Hero, 2026-11-12（推文/视频同日；页面含 setup prompt 与 FAQ）。https://aihero.dev/the-home-repo-pattern
- [S2] Matt Pocock, "The Home Repo: The effortless multi-repo agent setup", YouTube, 2026-11-12（约 8:53–8:54，不同快照略有差异；章节：too-simple technique goes viral / multi-repo agent problem / home repo solution / tour / scaling & monorepos / personal wiki & custom tooling）。https://www.youtube.com/watch?v=hWe-j78vNpc
- [S3] Matt Pocock (@mattpocockuk), X post, 2026-11-12T11:52:35Z（"Working with agents across multiple repos is a pain ... It's a pattern called the Home Repo."）。https://x.com/mattpocockuk/status/2120847219788308872
- [S5] AI Hero, "Home Repo" in AI Coding Dictionary（另引用同站 Context pointer、Progressive disclosure 词条）。https://www.aihero.dev/ai-coding-dictionary/home-repo ；https://www.aihero.dev/ai-coding-dictionary/context-pointer ；https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure

**中文搬运/第三方实践（二手，明确标注）**

- [S4] ChHsich，《Matt Pocock 讲解：让所有 Agent 都从同一个仓库启动丨home repo 模式》，Bilibili（BV1BuWZ6REZ5，原视频 2026-11-12，约 8:54，字幕 AI 辅助转录+翻译并人工校对；翻译搬运，不是独立证据）。https://www.bilibili.com/video/BV1BuWZ6REZ5
- [S6] HXLoLi，《Home Repo 模式: 让所有 Agent 从同一个仓库出发》，更新于 2026-12-07（中文整理；引用 Matt 视频、文章、AI Coding Dictionary、mattpocock/skills 提交 9d775f4，并记录 HXLoLis 落地观察）。https://hengxin666.github.io/HXLoLi/knowledge-base/%E5%B7%A5%E5%85%B7%E9%93%BE/Home-Repo%E6%A8%A1%E5%BC%8F-%E8%AE%A9Agent%E4%BB%8E%E4%B8%80%E4%B8%AA%E4%BB%93%E5%BA%93%E5%87%BA%E5%8F%91
- [S7] 01Coder（小木头）, "Trying Out Matt Pocock's Popular Home Repo Workflow", YouTube, 2026-11-23（Antigravity 两仓实测；技能发现边界）。https://www.youtube.com/watch?v=kwhlEbhhGHg
- [S8] productivitytech.io, "141 Stray Worktrees: The Home Repo Pattern for Claude Code"（Claude Code EnterWorktree 嵌套限制与变体；单一实践报告，作者自注该限制来自工具文档、未端到端跑完整流程）。https://productivitytech.io/claude-code-home-repo-pattern

**复核意见（本版修订依据）**

- [R1] Researcher，《复核意见：Home Repo 研究报告（raw + 提纯笔记）》，2027-01-02（只读复核；提出 M1–M4 必改项与优化建议：本机 Obsidian 克隆现状、OpenCode 项目根判定、工具/env 口径、证据边界、共享/专属规则冲突、指针边界、跨仓非原子、工具安全边界等）。

**本机只读检查（2027-01-02，CST）**

- [L1] `orca repo list`：`oc_ws`、`dsh_ws`、`my_trade_ws` 三个 repo/workspace。
- [L2] `find ~/work -maxdepth 4 -name .git -type d`：`oc_ws/Obsidian`（HEAD a2e6221）、`dsh_ws/Obsidian`（161d09e）、`my_trade_ws/Obsidian`（03d3e96）、`my_trade_ws/quant_trading`；三个 Obsidian 克隆 remote 均为 `git@github.com:VinceChenPA/Obsidian.git`。
- [L3] `~/work/AGENTS.md`（通用规则：工作区写入边界、任务隔离、目录职责、安全）；`Obsidian/AGENTS.md`（写“三份副本：客户端主库 + OpenCode 副本 + DSH 副本”，未覆盖 `my_trade_ws/Obsidian`；DSH 写入边界、三层结构、Ingest/Query/Lint、五样记录）。
- [L4] `ls ~/.agents/skills`（57 项目录）、`03.Engineering/Common_Area/AI/matt-pocock-skills-installation-notes.md`（2026-12-18 实测：39 项 Matt 技能 + getnote/openspec，OpenCode/DSH 自动读取）。
- [L5] `~/.config/opencode/opencode.json` 脱敏检查（permissions：`external_directory: ask`、`shell: sudo * deny`、`git push * ask` 等）；未读取或输出任何密钥值。
- [L6] 目录列表：`~/work/oc_ws/`（`.agents`、`impl`、`models`、`Obsidian`、`ollama-models`、`research`、`scripts`、`tools` 等）、`~/work/dsh_ws/`（`monitoring`、`Obsidian`）、`~/work/my_trade_ws/`（`Obsidian`、`quant_trading`、`daily_update.sh` 等）。
- [L7] `todo.md`（2027-01-02 前已有条目：「学习 Matt Pocock 介绍的 home repo 理念并应用于实际项目」。

## 任务完成记录

- **实现**：完成对 Matt Pocock Home Repo Pattern 的一手资料（文章/视频/推文/词典）与第三方实践（Bilibili 搬运、01Coder 实测、HXLoLi 整理、productivitytech 案例）检索、交叉核对与分析，形成含定义、机制、设置流程、实景、第三方反馈、风险、本机应用的完整研究报告；落盘 raw 文件并写提纯 wiki 笔记、更新 MOC、在 log.md 记录。2027-01-02 经 Researcher 只读复核后按意见修订（M1–M4 必改项 + 优化项：补共享/专属规则冲突、指针边界、跨仓非原子、工具安全边界、二手来源标注；修正本机克隆现状、OpenCode 权限范围推测、工具/env 原文口径与证据边界）。
- **决策**：以一手来源为主，第三方仅作实践补充并明确标注未独立复现/未端到端验证；本机应用建议仅做只读盘点与方案建议（A/B/C），未创建 Home Repo、未迁移文件、未改任何配置/规则、未勾选 todo；对主人环境特别考虑现有写边界、DSH 边界、OpenCode external_directory 需实测、Orca worktree 与 Obsidian 多工作区克隆/库内规则不一致；安全建议与 S1 原文口径分开标注。
- **测试**：交叉核对文章、视频 transcript、词典词条与第三方记录的一致点（定义、指针格式、四桶、20/400 规模、四步流程）；核对本机路径/Git 仓库 HEAD/Orca repo/skills 数量的只读观测；按 Researcher 复核意见逐项修正并检查 wikilink/source 路径与 Markdown 结构；git diff 检查后提交推送。
- **遗留**：未在本机实际试点 Home Repo（需主人选择位置/授权并处理写边界）；未定位 Obsidian 客户端主库路径、未厘清库内“三份副本”规则与 `my_trade_ws/Obsidian` 克隆的不一致；未实测 OpenCode 从独立 Home 仓库启动时的项目根判定与 `external_directory: ask` 触发范围、DSH/Codex 的跨目录权限、技能发现与 worktree 体验；未评估迁移收益量化；第三方实践中的 harness 行为未在本机复现；todo 的“应用”部分待主人决定。
- **交接**：若主人确认试点，建议按 wiki 笔记「6.5 试点步骤」：先定方案 A（`oc_ws/home/`）或 B（`~/work/home/` + 规则例外），方案 A 先在临时目录验证 OpenCode 项目根/权限（M2），并核对 Obsidian 主库与工作区克隆（M1）；用文章四步 prompt 做只读盘点与迁移表，再最小迁移 shared/duplicate 项、以 OpenCode 做 2–3 仓小任务验证；参考原始来源 [S1] 文章 setup prompt 与 [S5] 词典词条。
