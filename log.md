# Log

追加式操作日志（ingest / query / lint）。格式：`## [YYYY-MM-DD] <操作> | <说明>`。查最近 5 条（按当前 shell 任选其一）：POSIX `grep "^## \[" log.md | tail -5`；PowerShell `Select-String -Path log.md -Pattern '^## \[' | Select-Object -Last 5`。

## [2026-09-13] setup | 建立 AI 工作流：AGENTS.md 新增 Ingest/Query 章节，创建 log.md
## [2026-09-13] setup | 引入 vault-lint 健康检查工作流（skill + AGENTS.md）
## [2026-09-13] lint | 首轮全库检查：修 3 处 MOC 遗漏（llm-wiki/dbt 外部表/行程归档）、1 处简写 wikilink；frontmatter 历史欠账与 1 处死链待决
## [2026-09-13] lint | 批量规范：78 篇补齐 frontmatter（五键/type 标签，created/updated 取自 git 历史）、41 篇补 H1、清除最后 1 处死链
## [2026-09-13] ingest | LLM Wiki 中文实践指南（原文总结＋本库实践与真实例子），更新 AI/MOC
## [2026-09-13] setup | AGENTS.md 增加工作流触发短语约定
## [2026-09-13] setup | 触发短语表补齐 Query 归档触发（三工作流全覆盖）
## [2026-09-13] ingest | AI 工作流触发指南（触发方式/例子/技巧），更新 AI/MOC
## [2026-09-13] setup | quicknote.md 移至库根作为全库收件箱（更新 AGENTS/Home 引用）
## [2026-09-13] ingest | 清空收件箱：2 条旧条目（PR precheckers、pandas→polars）经确认后丢弃
## [2026-09-13] query | LLM Wiki 前后取用知识区别（对比表+本库实例），更新 AI/MOC
## [2026-09-17] ingest | Frontier Engineering（Kiro 10 条原则全文 drilldown），更新 AI/MOC
## [2026-09-25] lint | opencode webfetch 两篇笔记标注 V2 迁移现状（插件路径、注册方式、配置字段 providers、历史内容保留）
## [2026-09-25] lint | opencode V2 迁移同步：更新 version-log/web-setup/nginx-reverse-proxy 三篇至 V2 现状，新增 V2 迁移总纲笔记（含清理清单），AI 目录两篇研究补 V2 版本提示
## [2026-09-25] query | opencode 服务器资源优化归档：MCP 启动精简（去 npm exec 包装层，省 ~280MB）+ 启用 2GB swap（含资源基线）
## [2026-09-25] setup | 配置知乎 MCP（Douyh123/zhihu-mcp）：无头扫码登录改造 + opencode remote 接入（oauth:false），首次抓取文章验证成功
## [2026-09-25] ingest | 知乎翻译版《Frontier Engineering 十大原则》（与既有笔记同源）：仅补充中文翻译来源链接，清理移动端速记 未命名.md
## [2026-09-25] setup | dsh web profile 接入知乎 MCP（dsh-mcp-client + insert patch 语法），启动 dsh web 验证连接成功
## [2026-09-25] ingest | OpenCode 深读《把编码 agent 当数据库来设计》（知乎）：事件溯源四层架构/压缩交接协议/Effect/对照 Claude Code，含本机实践对照表，更新 AI 两级 MOC
## [2026-09-25] lint | 将 V2 架构视角回填：《AI Agent 规则文件体系》补 SystemContext 运行时机制（类型化源/快照/纪元/对账/拒绝静默降级），《V1→V2 迁移记录》补「现象-原因」对照表
## [2026-09-25] lint | zhihu-mcp 解析器改进回归验证（搜索 1→6 条、author/votes 填充、去重生效）：笔记补改进记录，本地 commit 2e3e4eb
## [2026-10-09] lint | LLM Wiki 模式符合性核对（三层架构＋Ingest/Query/Lint＋索引/日志全部到位）：修 AGENTS.md 环境漂移（Linux 单一平台→Windows/Linux 双平台）、Lint 死引用（被引用的 vault-lint skill 实际不存在，改为 schema 自带三层清单）、补「矛盾保留（已被 XX 取代）」约定；GEMINI.md 收敛为 AGENTS.md 指针（原小写 kebab-case 命名约定作废）；log.md 头部补 PowerShell 查询写法
## [2026-10-09] lint | 规则层改为彻底跨平台（取代上一条的"双平台并列"做法）：AGENTS.md 环境章节去掉 Windows 绝对路径与主机相关措辞，要求一律用相对仓库根路径、不写死系统假设、命令给 POSIX 与 PowerShell 两种写法；log.md 与《LLM Wiki 中文实践指南》的 log 查询示例同步并列
## [2026-10-09] setup | 建立原始来源层 `98.Raw/`（补齐 LLM Wiki 三层架构中缺失的 raw sources 层）：新增目录 README（只读/不批量规范化/更正写 wiki 层）；AGENTS.md 补三层映射、原始来源不可变约定、Ingest 改为从 raw 读取且**原文保留**（取代"不留原始导入目录"）、Lint 规范层标注 raw 豁免；Home.md 加入口与使用指引；实践指南三层架构表与 Web Clipper 行同步。存量原文按决定不迁移（只对新增来源生效）
## [2026-10-09] setup | 补建 `vault-lint` skill 并放入全局（`~/.config/opencode/skills/vault-lint/`）：三遍扫描（规范层/结构层/内容层）+ 修复分级（机械项直接修、含语义判断先问）+ log/commit 收尾 + 只读层与沙箱限制说明；AGENTS.md Lint 恢复引用该 skill 并保留清单兜底，实践指南的更正记录二次更新（原"skill 从未创建"已被取代）
## [2026-10-09] lint | `vault-lint` 首轮实战全库扫描：117 文件 / 90 笔记 / 9 MOC；规范层五键 100%、tag 违规 0、新增日期格式检查（2 处中文长日期已修）；结构层死链 0、MOC 遗漏 0、真孤儿 0（DailyLogs 无入链已在 AGENTS.md 写明豁免）；H1 与文件名不一致 45 处 → 决定**放宽规则**（H1 描述性即可，不强制等于文件名）；事实类内容错误 9 项已修（sed 删空行命令、grep 名称与 GREP_OPTIONS、TAVR 50.7% 时间口径、V1/V2 混淆 3 处、DSH skill 路径表述）；IJP 职位描述从日期日志移入 `98.Raw/`（git mv）。skill 检查器两类整批误报（路径分隔符、表格转义管道 `\|`）已回写进 skill 的 Scan mechanics
## [2026-10-09] query | 归档《LLM Wiki 实现现状》：模式组件逐项对照 + 证据、首轮 lint 基线、方法论教训、待办（行程矛盾待用户给事实）；更新 AI/MOC
## [2026-10-09] lint | 内容层问题清理（按用户逐项确认）：QMT 明文口令移除（只留账户 ID，口令改指密码管理器）；中医「风寒/风热」两页改为按恶寒发热孰重、口渴与否、痰涕颜色等鉴别要点重切，`风热vs风寒` 页补一句话区分；opencode 密码机制统一（V2 = `opencode service set password`，V1 环境变量标注历史，`OC_WEB_PASSWORD` 标待核实）；`opencode serve --service` 进程名与 V2 入口对齐
## [2026-10-09] lint | AI 笔记去重（子代理执行 D+E）：`AI Assisted Programming Workflow`、`AI Workflow 编排`、`Loop-Engineering`、`LLM-Wiki-取用知识前后对比` 各加「范围」引导，并把重复表格/论述改为指向权威页；所有独有内容（15 条核心观点、OpenSpec 转录步骤、五种 Loop 模式、四类故障模式等）保留。顺带发现并标注两处矛盾：Loop 构成要素计数（本页「六大」vs 原文「五件套 + 第 6 件事」）、`/loop --schedule` 与官方 `/loop [interval] [prompt]` 不符
## [2026-10-09] ingest | 新建 [[03.Engineering/Common_Area/AI/Claude Code|Claude Code]] 概念页（补上被 15+ 篇引用却无独立页的对照物）：`CLAUDE.md` 作用域与逐级载入、skills/agents 布局、本库引用过的命令核对表（`/loop` `/goal` `/compact` `/handoff` `/schedule` `/batch` `/code-review`）、与 opencode·DSH 四轴对照；来源含 2026-10-09 直连抓取的 6 篇官方文档（code.claude.com 本次可达，原本的"间接转述"限制因此解除），未证实项标「待核实」；更新 AI/MOC
## [2026-10-09] lint | 行程笔记事实校正（用户确认贵州线成行）：云南篇标「未采用」并 `git mv` 至 `06.Personal/行程归档/云南亲子自驾行程-未采用.md`；贵州篇标题「第三版（兴义深度版）」更正为「2026.7.22–7.31 实际成行」（其内容≈已归档 v2，仅 D10 抵达时间与末晚住宿不同）；`06.Personal/MOC` 同步
## [2026-11-07] ingest | 知乎回答《如何评价 DeepSeek Harness 发布的 super-agent 构想？》（cxuan）：提炼「多任务上限=人的注意力 3–5 个 Session」的核心论点，整理五块架构（Router/Worker 双层、事件驱动 Trigger/Thread + 双层降噪、Inline/Spill 上下文注入、异步 ReAct Loop、计算/状态/环境分离 + BYOM、Watchdog）及链式召回、投机执行两个补充机制；原文落 `98.Raw/2026-11-07-zhihu-dsh-super-agent.md`，新建 [[03.Engineering/Common_Area/AI/Super-Agent-架构（DSH）|Super-Agent 架构（DSH）]]，更新 AI/MOC 与 DSH 最佳实践交叉引用；标注「异步 ReAct 已实现未默认开启」等待核实项
## [2026-11-07] query | 新建 [[03.Engineering/Common_Area/AI/DSH Go 移动端接入|DSH Go 移动端接入]]：整理 App+插件架构（dshgo :3081 → 改写 loopback → dsh web :3080）、直连 3080 的三道限制（loopback 绑定/Host-Origin 栅栏/cookie authority）、插件安装与重启步骤、本机两个坑（两实例共用 profile 抢 3081、装后必须重启）、访问密码与 Tailscale 安全边界；来源 xiazhi88/dshgo 与本机排查；更新 AI/MOC
## [2026-11-11] template | 新增待办清单模板 `Templates/todo_template.md`（`type/todo`，三区：进行中/待办/归档，Templater 生成日期与标题，条目行 5 字段）：AGENTS.md 登记 `type/todo` 与待办清单约定（根级 `todo.md` 为唯一活跃清单），Home.md 补模板入口
## [2026-11-11] template | 建根级待办清单实例 `todo.md`（空清单，`type/todo`，按模板三区结构），Home.md「工具与模板」补入口
## [2026-11-11] query | 归档《[[06.Personal/待办工作流|待办工作流]]》：每日捕获/分诊/归档、每周复盘五步、溢出规则、文件边界、代理口令与反模式；更新 06.Personal/MOC 与 AGENTS.md 指针
## [2026-11-11] setup | 建 DSH 定时任务「待办清单周复盘」（每周日 20:00，target=new，dry-run 只读）；[[06.Personal/待办工作流]] 补「自动化」小节（节奏/模式/切换写模式条件），晨间分诊暂不建
## [2026-11-23] query | 新建 [[02.Domain/数据出境合规决策框架|数据出境合规决策框架]]：从"跨国银行财务数据→境外 GCP"场景分析提纯为可复用决策表——只规制重要数据+个人信息、CIIO/非 CIIO 分岔、10 万/100 万/1 万敏感三档、三条路径程序与阈值、去标识化 vs 匿名化举证、10 项待确认、4 个易错点（含网安法第 39 条取代旧第 37 条、评估有效期 2 年→3 年）；02.Domain/MOC 新增「合规」分区，Home 导航同步
## [2026-11-23] ingest | 补 raw 层闭环：完整答复原文落 `98.Raw/2026-11-23-数据出境合规-银行财务数据场景.md`（只读、未删改），[[02.Domain/数据出境合规决策框架]] 的 `source` 由会话描述改为该 raw 路径，三层结构（raw → wiki → schema）补齐
## [2026-11-23] setup | 把「Query 归档必须闭合三层」写进 AGENTS.md：三层结构说明补「会话答复同样先落 98.Raw」+「不允许 wiki 有提纯版而 raw 无原文」；约定新增「提纯与原文分离」「法规引用须核对现行条号」两条；Query 由一句话改为 4 步流程（原文落 raw→写提纯版→更新引用→记 log）；触发短语与 Lint 结构层同步（新增 `source` 路径存在性检查）。98.Raw/README.md 的「放什么」表仍按外部来源表述，因只读铁律未改，以 AGENTS.md 为准
## [2026-11-25] ingest | 知乎回答《大家是怎么构建用于编程的 harness 的？》（潘锦）：提炼为「Coding Agent Harness 三层体系」——投入优先级（架构/API > 静态检查 > 运行时与形式化验证 > 自然语言规则，AGENTS.md 应是改得最少的一层）、纠偏三问（能改 API→能写 Lint→才写规则）、代码库治理清单（直白目录+依赖阻断、清理解释型注释、日志作为运行时事实源）、验收清单（功能地图、CLI/MCP 工具、TLA+/Lean/属性测试平民化、告警闭环）、克制自动化外环；含 Lauren Tan 数据（3,000/11,000 PR 月、回滚率 0.5%）与对照团队的故障上升。原文落 `98.Raw/2026-11-25-zhihu-coding-harness.md`；新建 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]，更新 03.Engineering/MOC、AI/MOC，并在「AI Agent 规则文件体系」加约束分层提醒；保留反方观点（评论称好架构无需额外 harness，待验证）
## [2026-11-25] edit | 修正 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系]] 的「跨工具迁移」推论：原表述「只有 AGENTS.md 是工具相关资产」过窄，改为新增小节「跨工具迁移：为什么下沉同时解决可靠性与迁移成本」——寄存位置 × 强制力来源双轴对照表（换工具 vs 换技术栈）、明确第 4 层整层（AGENTS.md/Skills/命令/hooks/子代理/权限，MCP 为准标准）、漂移四类型（格式/预算/位置/语义）、判定三问、同坑三写法对照；易错点 1 补「用建议冒充法律」

## [2026-11-29] query | 新建 [[03.Engineering/Common_Area/Linux/Linux 发行版选型（个人开发主机）]]：从「个人本地主机跑 opencode/DSH」场景提纯出发行版决策表——Debian 13 为无独显+桌面+agent 宿主的默认解，Ubuntu 26.04 留给独显/本地模型，Fedora 44 条件与 SELinux/Playwright 代价，Arch 不作宿主；关键判断（Node 需 ≥24.9 须用户级、Playwright 依赖、landlock ≥6.2、agent 不塞 Docker 而裸跑 + landlock、桌面选 KDE 不选 GNOME）；原文落 `98.Raw/2026-11-29-linux主机选型与迁移.md`
## [2026-11-29] query | 新建 [[03.Engineering/Common_Area/Linux/Linux 主机落地清单（分区·固件·NTFS·迁移）]]：128G SSD 分区（1G EFI / 8G swap / 45G root / 剩余 home，≈40:60）、UEFI+GPT vs Legacy+MBR 判断与两套分区、保留 Windows NTFS 数据盘（ntfs3 挂载 + 三个坑 + restic 仓库可行性）、稳定性七层、公网只走 Tailscale 不开端口映射、Windows→Debian 六阶段迁移清单与三个「装完才后悔」点；同源 raw

## [2026-11-29] query | 新建 [[03.Engineering/Common_Area/Linux/LVM + ext4 安全配置]]：回答「使用整个硬盘并配置 LVM」的含义（PV/VG/LV 三层、优点与代价、单盘个人机应选 Manual）、装完能否重划 `/` 与 `/home`（ext4 裸分区相邻时等于备份+重建，LVM/btrfs 才容易改）、以及 LVM+ext4 安全配置三原则（VG 留 10–15% 空闲、扩缩顺序、变更前快照）与基础配置（fstab 用 `/dev/vg0/*`、fstrim.timer、`issue_discards`、备份 `/etc/lvm/backup`、initramfs 含 lvm）和三个坑（先 lvreduce 后缩 fs / thin pool / `/boot` 放 LVM）；原文落 `98.Raw/2026-11-29-lvm-ext4-安全配置.md`；落地清单分区节补 LVM 入口，03.Engineering/MOC 同步

## [2026-11-29] setup | 把本库设为 OpenCode / DSH 共享 workspace：AGENTS.md 新增「双 harness 协作」——单写者、`git pull --ff-only` → commit → push、推送被拒用 rebase、禁 force、log.md 只在末尾追加；新增 `.agents/skills/vault-lint/`（`.opencode/` 被 gitignore，`.agents/skills` 是两边 skill 发现的唯一交集，OpenCode project compatibility 与 DSH project-agents 均扫描）；配套 `~/work/AGENTS.md` 增「Obsidian 共享知识库」例外，OpenCode 全局配置放行 `~/work/Obsidian/*` 并对齐 `deepseek/deepseek-flash`
## [2026-11-30] setup | 改为三副本模型：主库（Obsidian 客户端）+ `oc_ws/` 与 `dsh_ws/` 下各一份 git 克隆；每个 harness 只写自己那份，三份仅通过 pull --ff-only / push 同步（被拒转 rebase，禁 force）；AGENTS.md「双 harness 协作」同步改写，并移除上一版"共享 workspace + 单写者"方案

## [2026-11-30] lint | 三副本模型后首次全库 lint：124 个 md / 99 篇 wiki 笔记；规范层五键 99/99、tag 违规 0；结构层死链 0（已复核表格转义管道）、MOC 遗漏 0、孤儿 0、source 路径缺失 0、raw 未引用 0；修复 1 处（grep.md 缺 H1）；待确认 1 处（MCP.md 的 status: placeholder）；历史 source 非 raw 按 98.Raw/README 豁免

## [2026-12-06] query | 归档知乎回答《Harness Engineering 的本质是什么？》（汉松）：提纯为 [[03.Engineering/Common_Area/AI/Harness-Engineering-自主迭代|Harness Engineering：让 Agent 自主迭代优化业务 Agent]]——人机分工五步（人定义问题+验收、Agent 执行 80%）、落地三关（研发工具必须可被 Agent 调用／长程四约束+父子 agent／reward hacking 与 champion-challenger 擂台）、实测 17h·16 轮·1 轮上线与 round4 +0.0192 晋升、易错点（评测集标准／评测环境稳定性／无银弹／短期被高估长期被低估）；原文落 `98.Raw/2026-12-06-zhihu-harness-engineering.md`；Loop-Engineering 四层次表加「Harness 广义/窄义口径注记」并补「评测驱动的闭环」小节，Coding Agent Harness 页加对照组互链，AI/MOC 同步

## [2026-12-06] query | 归档知乎专栏《驾驭工程（Harness Engineering）：AI 时代软件工程的新范式》（徐晓鹏）：提纯为 [[03.Engineering/Common_Area/AI/Harness-Engineering-五层架构与强制力|Harness Engineering：五层架构与强制力]]——演进三阶段与 Agent=Model+Harness 公式、五层架构（记忆/工具/权限/钩子/可观测）、强制力分级（AGENTS.md 是 Advice，只有 hooks 退出码 2 / permissions deny 强制）、Fowler 三个调节维度、双层 harness、传统文档转化表、四象限、三误解、OpenAI 百万行实验；并记录与潘锦《Coding Agent Harness 工程约束体系》的两处对立（棘轮 vs 纠偏三问；人工 review 存废）与 Frontier 原则 02 的任务粒度张力；原文落 `98.Raw/2026-12-06-zhihu-harness-engineering-overview.md`；Loop 页口径注记升级（补一手来源与时间线）、两篇 Harness 页互链、AI/MOC 同步

## [2026-12-06] verify | 核实《驾驭工程》所引三篇一手来源：Addy Osmani（2026-04-19）与 Birgitta Böckeler（2026-04-02，martinfowler.com）抓到全文，OpenAI 原站 404 仅据第三方摘要交叉印证。修正三处：harness engineering 术语由 Viv Trivedy 创造（非 Mitchell Hashimoto 命名）；棘轮原文为「失败后加、冗余时移除」（非「只加不减」）；martinfowler.com 文作者实为 Böckeler，非 Martin Fowler。另标两处未经一手证实：五层架构系该文整合、98.4% 来自二手 Substack。补 Böckeler 的 Guides/Sensors × Computational/Inferential 控制模型、harnessability 与「质量左移」，OpenAI 团队 3 人起步后增至 7 人。核实记录落 `98.Raw/2026-12-06-harness-engineering-primary-sources.meta.md`；同步总论页、Loop 注记、Coding 页对立表

## [2026-12-06] verify | 追核实 98.4% / Claude Code 2.1.88 源图泄露：事件已证实（CNET 2026-03-31：npm 包误带 cli.js.map，>50 万行、近 2000 文件，Chaofan Shou 发 X 浏览 2700 万+，Anthropic 确认人为错误）；独立核验（kolsetu：source map 4756 entry，排除 node_modules 后 1906 个 Anthropic 文件、约 515,000 行）。但 1.6%/98.4% 是社区估算、非官方数字（约 8000 行决策逻辑 vs 约 504,000 行基础设施，Addy 标 estimated）。Claude Code 页新增「代码构成」小节并登记两条 source；meta 第 6 条改为「事件已证实、比例属估算」；总论页核实块同步

## [2026-12-08] ingest | 微信公众号《Matt Pocock Skills 工作流指南》（8 张流程图）：提纯为 [[03.Engineering/Common_Area/AI/Matt-Pocock-Skills-工作流速查|Matt Pocock Skills 工作流速查]]——主链路唯一分叉（一次会话能否做完 → implement / to-spec→to-tickets）、新项目三件套（git → setup → grill-with-docs）、implement vs implement-spec 两条实施路径对照、已有项目四入口（新功能/小改动/疑难故障/外部反馈）、卡住时六种「缺什么→技能」、会话续/新五情形、16 行情境速查；核对本机上游镜像 `49dd158` 确认 retro / implement-spec / pr 三技能与 CONTEXT.md→GLOSSARY.md 改名，并在 v1.2.3 两篇旧笔记加版本注记（保留旧表述、不删）；原文转写落 `98.Raw/2026-11-30-matt-pocock-skills-workflow-guide.md`，8 张原图转 WebP 存 `99.Attachments/matt-pocock-flow-01..08.webp`；两处 MOC 同步

## [2026-12-08] ingest | 微信公众号《AI Native 组织·十大原则》（DAOING，15 张图）：提纯为 [[04.Career/AI-Native-组织十大原则|AI Native 组织十大原则（阿姆达尔标尺）]]——唯一标尺 S = 1/(1−P)（P=50/80/90% → 2/5/10 倍）与瓶颈在 1−P；三层依赖链（思维范式 1-3 信不信 → 基础设施 4-7 有没有条件 → 组织落地 8-10 敢不敢动，多数企业卡 4-7）；十条原则速查表（每条含关键动作与反例/自检）、用之前三句（别跳过 4-7 做文化／最易低估原则 9 因它动编制职级技能栈／结构性 1−P 买工具压不下去）、六条自检清单；并把原则 6 四件套（CLAUDE.md/Evals/Memory/渐进式披露）与库内 Harness 页对齐。原文转写落 `98.Raw/2026-12-05-ai-native-org-ten-principles.md`，15 张原图转 WebP 存 `99.Attachments/ai-native-org-01..15.webp`；04.Career MOC 新增「AI 与组织」分区

## [2026-12-09] query | 新建 [[03.Engineering/Common_Area/AI/Git Worktree 概念模型|Git Worktree 概念模型]]：把会话里两轮答复（应用 → 概念）提纯成决策版——一句话定义与 git 2.5 由来、共享/独立边界（common dir 的 objects·refs·config·hooks vs 每 worktree 的 HEAD·index·reflog，附实测 `--git-dir`/`--git-common-dir` 对照）、branch/worktree/clone 三概念对照、三条不变量（同分支互斥、仓库级操作全局生效、必须 `worktree remove` 而非 rm）、六场景应用决策表（明确 Obsidian 三副本为何必须 clone、worktree 会违反"只写当前副本"契约）、可抄配方与四种常用形态、本机四个环境坑（/tmp 一次性沙箱、写入边界、DSH/opencode 无原生原语、同分支互斥）；原文落 `98.Raw/2026-12-09-git-worktree-概念与应用.md`；更新 AI/MOC「Agent 循环与自动化」，并在 [[03.Engineering/Common_Area/AI/Loop-Engineering|Loop Engineering]] 与 [[03.Engineering/Common_Area/AI/Loop-Engineering-Opencode-Research|Opencode 研究报告]] 的相关笔记互链
## [2026-12-09] query | 新建 [[03.Engineering/Common_Area/Linux/DSH 沙箱 SSH 报 Bad owner or permissions|DSH 沙箱 SSH 报 Bad owner or permissions]]：排障记录——症状（沙箱内 git/ssh 报 `Bad owner or permissions on /etc/ssh/ssh_config.d/20-systemd-ssh-proxy.conf`，真实终端正常）；根因（bwrap userns `uid_map` 仅 `1000 0 1` 单行映射，未映射 id 落入 overflow 显示为 `nobody:nogroup`，ssh 属主校验拒绝）；真损坏 vs 映射假象三条判据（sudo/su setuid 仍 4755、`/etc/shadow` 显示 nogroup 但 shadow 组存在、整棵 /etc /usr 异常且根分区 ro）；绕过（`GIT_SSH_COMMAND='ssh -F /dev/null …'` 单次/会话/`~/.bashrc` 按 `DSH_SESSION_ID` 条件化，需 ProxyJump 时改 `-F ~/.ssh/config`）；三个不要（chown 只会 EROFS、勿固化 core.sshCommand、勿误改 sshd）：通用教训是先看 `uid_map` 与 setuid 再判断属主异常。原文落 `98.Raw/2026-12-09-dsh-sandbox-ssh-config-nobody.md`（保留初次误判 chown 的原文）；03.Engineering/MOC Linux 分区同步

## [2026-12-09] lint | 全库体检（137 个 md）：修复 16 个文件——9 个 MOC.md 补齐五键 frontmatter（created 取各文件首次提交日、status: active、source 留空）、6 篇旧笔记的 11 处 `![[图片名]]` 改为 `99.Attachments/` 带路径形式并同步 updated、`Templates/generic_template.md` 补 `status: active`；结构层死链 0（AGENTS/Home/模板/todo 中的 `[[关联]]`、`[[wikilink]]`、`[[分类目录/文件名]]` 为示例占位，豁免）、MOC 遗漏 0、孤儿 0、三层闭合 0（source 缺 raw 0、raw 未被引用 0）；规范层 tag 违规 0、H1 缺失 0、00.DailyLogs 命名 0；待确认 4 项：MCP.md 仍是占位稿且 `status: placeholder` 不在约定值内、Coding Agent Harness 页「三项基础约束」原文未展开待补、6 篇历史笔记 `source` 为散文而非 raw 路径（按 98.Raw/README 历史豁免口径未改）、3 篇旧笔记 `created` 带时分格式未统一
