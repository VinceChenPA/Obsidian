# AGENTS.md — Obsidian Vault

个人 Obsidian 知识库，Markdown 笔记，中文为主。本文件供 AI 代理读取，所有说明以此为准。

## 同步规则（重要）

- **修改前先 `git pull --ff-only`**，修改完成后 `git push`
- 本库 wikilink 使用**带路径形式**（如 `[[05.Health/中医/风寒|风寒]]`），**移动/重命名文件必须同步更新所有引用链接**（用 `git mv` 保留历史）
- 提交信息：英文小写短句（如 "update health moc"）
- 不确定笔记归属时先读 `Home.md` 与对应 `MOC.md`

## 双 harness 协作（OpenCode / DSH）

本库有三份副本，彼此只通过 git 同步：主库（Obsidian 客户端使用）、OpenCode 副本（其工作区内的克隆）、DSH 副本（其工作区内的克隆）。

- 只写**当前会话所在的那一份**；不要去写另一份副本或主库
- 开工前 `git pull --ff-only`，收尾 `git commit` → `git push`
- 推送被拒说明别处已有新提交：`git pull --rebase` 解决后再推；**永不 `git push --force`**
- `log.md` 只在文件末尾追加一行，不重排、不改历史条目；rebase 冲突时两条都保留
- `98.Raw/` 仍然只读；`quicknote.md` 由执行写操作的一方消化
- 只同步 git 跟踪的内容；`.obsidian/`、`.trash/` 不跨副本
- DSH 的写入边界是建会话时记录的目录，会话内 `cd` 不会扩大它；DSH 必须以自己的副本根为 cwd 建会话

## 目录结构

- `Home.md` — 全库导航入口（根级）
- `log.md` — 追加式操作日志（根级，格式：`## [YYYY-MM-DD] <操作> | <说明>`）
- `quicknote.md` — 全库收件箱（根级，`type/quicknote`、`status: unread` 待消化）
- `00.DailyLogs/` — 日期命名的日志（`YYYY-MM-DD.md`）
- `01.ReadingLogs/` — 读书/文章笔记，含 `MOC.md`
- `02.Domain/` — 领域知识（金融 BASEL 3 等），含 `MOC.md`
- `03.Engineering/` — 工程技术（Python/SQL/dbt/k8s/GCP/Linux/AI），子目录含 `MOC.md`
- `04.Career/` — 职业发展，含 `MOC.md`
- `05.Health/` — 健康医学（`心脏瓣膜病/` 与 `中医/` 两个子目录），含 `MOC.md`
- `06.Personal/` — 个人项目与思考，含 `MOC.md`
- `98.Raw/` — 原始来源层：文章 / 报告 / 转录等**不可变原文**（LLM 只读，规则见目录内 `README.md`）
- `99.Attachments/` — 附件（图片等）
- `Templates/` — 笔记模板（`generic_template.md` / `QuickNote_Template.md` / `todo_template.md`）

> **三层结构（LLM Wiki）**：原始来源 = `98.Raw/`（附件图片放 `99.Attachments/`）→ wiki = `00.`–`06.` 主题笔记 + 各 `MOC.md` → schema = 本文件。外部导入的原始材料先落 `98.Raw/`，消化后**原文保留**；会话内形成、值得归档的**完整答复同样先落 `98.Raw/`**，wiki 只放提纯版（原文与提纯版分离，`source` 指向 raw）；临时速记放根级 `quicknote.md`，消化后移除。三层必须闭合：**不允许 wiki 有提纯版而 `98.Raw/` 没有原文**。

每个主分类内都有 `MOC.md`（内容地图），先读对应 MOC 再操作。

## 约定

- **语言**：笔记以简体中文为主，技术名词可保留英文
- **新建笔记**：H1 用描述性标题（**鼓励与文件名一致，但不强制**；标题必须与内容相符、不误导）；主动链接相关已有笔记；健康类一律放 `05.Health/`
- **frontmatter**：统一使用 `tags` / `created` / `updated` / `status` / `source` 五键；tags 至少含一个 `type/*` 类型标签
- **tag 体系**：`type/note`（普通笔记）、`type/quicknote`（快速捕获，`status: unread` 待消化，统一暂存根级 `quicknote.md`）、`type/log`（日期日志）、`type/todo`（待办清单，`status: active` 进行中 / `done` 已清空）；其余为主题词
- **待办清单**：模板 `Templates/todo_template.md`；唯一活跃清单放根级 `todo.md`，项目型大任务才在 `06.Personal/` 下另建。条目行格式 `- [ ] 标题 ｜ P2 ｜ 截止 YYYY-MM-DD ｜ [[关联]]`（截止与关联可省略，优先级缺省 P2），状态由区块表达：`## 进行中`（doing）/ `## 待办`（todo）/ `## 归档`（done 勾选 `[x]`、dropped 标 `❌`）。不与 `00.DailyLogs/` 自动联动，需要时手动嵌入 `![[todo#待办]]`；完整流程见 `06.Personal/待办工作流.md`
- **tag 命名规范**：只允许字母（含中文）/ 数字 / `_` / `-` / `/`，**禁止空格**；多词标签用连字符连接（如 `DeepSeek-Harness`、`Matt-Pocock`）——含空格的标签 Obsidian 会报"不被允许的标签名"且不登记（2026-09-06 全库审计修复）
- **日志**：`00.DailyLogs/` 只放日期文件（`YYYY-MM-DD.md`），非日期内容请归入主题目录
- **矛盾保留**：新来源推翻旧结论时保留旧观点并标注「已被 XX 取代」，不要静默删除（LLM Wiki 最佳实践：矛盾显式标记）
- **原始来源不可变**：`98.Raw/` 下的文件 LLM 只读——不修改、不重命名、不删除，也不参与 frontmatter/tag 批量规范；需要更正就在 wiki 层笔记里标注
- **提纯与原文分离**：从会话分析归档时，完整原始答复先落 `98.Raw/YYYY-MM-DD-简短标题.md`（只读、不删改，保留当时的不确定标注与原文表述）；wiki 笔记只写提纯/决策版（决策表、阈值、清单、易错点优先，去掉论证过程），frontmatter `source` 填该 raw 路径。两者冲突以 raw 为准，并在 wiki 标注
- **无外部原文的会话笔记**：纯会话生成、或原始素材不可得（如正文为视频、网页已失效、当时会话未导出）的笔记，`source` 指向同目录 `98.Raw/YYYY-MM-DD-简短标题.meta.md` 溯源说明——写明生成/抓取日期、工具、可追溯信息与「原文不可得」的原因；**不得补写内容冒充原文**。若日后取得原文，补 `98.Raw/` 原文并把 `source` 改指向它，meta 保留为记录
- **法规引用**：条号以现行有效文本核对后写入；无法核实的条号不写，改标「不确定」。例：《网络安全法》2025 修正后，CIIO 境内存储为第 39 条（旧第 37 条已改为采购审查）
- 不确定放哪个目录时询问用户，不要自作主张

## AI 工作流

### 触发短语

| 用户说 | 执行 |
|---|---|
| "消化 XXX"、"XXX 整理入库"、"存进知识库" | Ingest 完整流程 |
| "清空 quicknote"、"清空收件箱" | 批量 Ingest 收件箱 unread 条目 |
| "把刚才的分析/结论归档" | Query 归档（原文落 raw + wiki 提纯版 + 更新引用 + 记 log） |
| 纯提问（如"讲了什么"） | 只回答不落库；有归档价值时询问，用户确认后走 Query 归档 |
| "检查/验证知识库" | Lint |

- 入库请求同时给素材 + 意图最明确；"只问问、不用存"则明确不落库
- 意图含糊时（如只贴内容无指令），先问一句是否入库

### Ingest（消化新内容）

来源：`98.Raw/` 下的原始来源、根级 `quicknote.md` 的速记、以及用户直接提供的材料。消化步骤：

1. 读取来源（`98.Raw/` 内的文件只读打开），与用户确认要点和归属
2. 在对应目录写主题笔记（读入类放 `01.ReadingLogs/`），并在 frontmatter 的 `source` 登记原始来源路径（如 `98.Raw/2026-10-09-llm-wiki.md`）
3. 更新对应 `MOC.md`，为新增笔记补一行摘要 + `[[wikilink]]`
4. 更新受影响的其他页面（交叉引用、相关笔记链接）
5. 处理来源本身：`98.Raw/` 的原始来源**保留不动**；`quicknote.md` 的速记条目消化后移除
6. 在根级 `log.md` 追加条目：`## [YYYY-MM-DD] ingest | <标题>`

一次 ingest 可触及多个页面，属正常。

### Query（问答归档）

对知识库提问得到的分析、对比、新连接，或对会话中已给出的结论，若值得保留，按下列步骤归档——**与 Ingest 一样必须闭合三层**：

1. 把**完整原始答复**落 `98.Raw/YYYY-MM-DD-简短标题.md`（只读、不删改；开头可加 `> 来源 / 生成 / 未删改` 三行溯源，正文保持原样）
2. 在对应目录写**提纯版**笔记（决策表、阈值、清单、易错点优先，去掉论证过程），frontmatter `source` 填该 raw 路径
3. 更新对应 `MOC.md` 与受影响页面的交叉引用
4. 在根级 `log.md` 追加 `## [YYYY-MM-DD] query | <主题>`

> 只写 wiki 而 `98.Raw/` 无原文 = 归档不完整。提纯版是"可用的摘要"，raw 才是"可追溯的真相来源"；后续发现原文有误，在提纯版标注「已被 XX 取代」，不改 raw。

### Lint（健康检查）

定期或用户要求时执行（可用全局 `vault-lint` skill；没有该 skill 的环境按下列清单手工扫描）。三层检查项：

- **内容层**：页面间矛盾、被新来源取代的过时断言、可用搜索补齐的数据缺口
- **结构层**：孤儿页（无入链；`00.DailyLogs/` 的日期日志无入链属正常，不要求进 MOC）、被反复提及但无独立页的概念、缺失交叉引用、死链、MOC 遗漏（新增笔记是否已进对应 MOC）、**`source` 指向的 `98.Raw/` 路径是否存在**（Query 归档最易漏原文层）
- **规范层**：frontmatter 五键（`tags`/`created`/`updated`/`status`/`source`）完整、tags 含 `type/*` 且无空格、wikilink 带路径形式、`00.DailyLogs/` 仅日期文件；`98.Raw/` 的原始来源**豁免**上述 frontmatter/tag 规范（只读层，不参与批量补全）

低风险项直接修复，内容判断项与用户确认，完成后在 `log.md` 追加 `## [YYYY-MM-DD] lint | <摘要>`。

## 环境

- **本库在 Windows 与 Linux 上都会使用，规则与笔记必须跨平台**：不写死某个系统的绝对路径、命令或大小写/路径分隔符假设；引用文件一律用**相对仓库根的路径**
- 库根目录 = 仓库根目录（`AGENTS.md`、`Home.md`、`log.md`、`quicknote.md` 均在此）
- 需要 shell 命令时按当前主机的 shell 改写，或并列给出 POSIX 与 PowerShell 两种写法
- Remote: `git@github.com:VinceChenPA/Obsidian.git`（SSH）
- 无构建/测试/lint 命令
