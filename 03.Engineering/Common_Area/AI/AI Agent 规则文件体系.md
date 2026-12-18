---
tags:
  - type/note
created: 2026-09-02
updated: 2026-12-18
status: done
source:
---
# AI Agent 规则文件体系（AGENTS.md / CONTEXT.md / CLAUDE.md …）

> 记录于 2026-09-02，基于 opencode 1.18.9 源码（`session/instruction.ts`、`fs-util.ts`）逐行核对，v1.18.9 与 main 分支实现完全一致。

> **2026-09-25 补充**：opencode 已升级到 V2（2.0.16），本文源码核对基于 V1 1.18.9。V2 官方说明规则文件的发现机制为：保留现有 `AGENTS.md`，发现全局 `~/.config/opencode/AGENTS.md` 以及从当前目录向上至 home 的 ambient `AGENTS.md`（home 之外的项目在项目根停止）；不再提供 `CLAUDE.md` 回退。详见 [[03.Engineering/Common_Area/Linux/opencode-v2-migration|opencode V1→V2 迁移记录]]。

## V2 规则文件的运行时机制（SystemContext）

> **约束分层提醒**：规则文件是工程约束体系的**最后一层**——能用架构、类型、Lint、测试表达的约束不该写进这里。见 [[03.Engineering/Common_Area/AI/Coding Agent Harness 工程约束体系|Coding Agent Harness 工程约束体系]]。

V2 把系统上下文（AGENTS.md、全局规则、`instructions`）建模为**可独立刷新的类型化源**（源码 `system-context/index.ts`）：

- 每个源有 `key` / `load` / `baseline`（首次渲染进模型的内容）/ `update`（变更时告知模型的增量文本）；
- 每个源的最新值持久化为结构化 **Snapshot**，并绑定 `baseline_seq` 序号——即 `context-epoch.ts` 所称的「**纪元**」；
- 会话重启时执行 **reconcile（对账）**：磁盘当前值与快照一致 → Unchanged（不浪费上下文）；不一致 → 生成 `ContextUpdated` 事件并**原子地推进基线**；
- **拒绝静默降级**：规则源暂时读不到 ≠ 移除——刷新保留已确认快照，替换宁可等待（`InitializationBlocked`），也不静默构造残缺基线。

> 含义：规则文件在 V2 中不是「每次会话顺手读一下」，而是**有版本、可对账、缺失即报错的系统输入**。这也解释了为什么 AGENTS.md 的改动会以「增量」形式告知模型，而不是重灌全文。
> 架构细节见 [[03.Engineering/Common_Area/AI/OpenCode-v2-架构深读|OpenCode v2 架构深读]]。

## 一、各工具约定文件一览

**规则/指令类（自动注入上下文）**

| 文件 | 工具 |
|---|---|
| `AGENTS.md` | opencode、Codex、Windsurf（2025 起生态主流） |
| `CLAUDE.md` | Claude Code |
| `.cursor/rules/*.mdc` / `.cursorrules` | Cursor |
| `.github/copilot-instructions.md` | GitHub Copilot |
| `GLOBAL_RULES.md`、`.windsurf/rules/*.md` | Windsurf |
| `CONVENTIONS.md` | aider（代码风格约束） |
| `CONTEXT.md` | 领域上下文（opencode 第三级回退，已 deprecated，见下文） |

**技能/方法类（按需调用）**
- `SKILL.md` — 技能定义，位于 `.opencode/skills/`、`.agents/skills/`、`.claude/skills/` 等
- 配套格式文档：`CONTEXT-FORMAT.md`、`ADR-FORMAT.md`、`GLOSSARY-FORMAT.md`

**文档类（AI 会主动读取）**
- `README.md`、`docs/adr/*.md`（架构决策记录）、`docs/glossary.md`

## 二、AGENTS.md 与 CONTEXT.md 的区别

- **AGENTS.md = 行为指南（怎么做）**：给 AI 的操作指令，记录项目目的、命令、偏好、坑；每次会话自动加载。
- **CONTEXT.md = 领域知识库（说什么）**：术语表/统一语言/实体关系/歧义裁定/ADR，由 grill-with-docs / domain-modeling 技能维护，人类与 AI 共用，保证讨论用词一致。
- 一句话：**AGENTS.md 告诉 AI 怎么干活，CONTEXT.md 告诉所有人话该怎么说**。
- **2026-12-18 注**：Matt Pocock skills 自 v1.3.0 起把其领域词典文件更名为 **`GLOSSARY.md`**（多上下文用 `GLOSSARY-MAP.md`，旧 `CONTEXT.md`/`CONTEXT-MAP.md` 可由 setup `git mv`）；这与本页所说 opencode 已 deprecated 的 `CONTEXT.md` 规则回退是两回事，别混淆。

## 三、opencode 加载顺序机制（多 repo / 嵌套工作区）

> **适用范围**：以下 §3 全部来自 **V1（1.18.9）源码实测**。V2 已改变的行为见文首提示与 [[03.Engineering/Common_Area/Linux/opencode-v2-migration|opencode V1→V2 迁移记录]]；§3.2 的 `CLAUDE.md` 回退链属 V1 结论。

### 3.1 判定基准（InstanceState.context）
- `ctx.directory`：会话工作目录（cwd，最深）
- `ctx.worktree`：workspace root（项目根 / git 根）；非 git 项目且全局会话时 = `"/"`
- 注：worktree 首次打开项目时解析，之后固化在 ProjectTable；后续从子目录打开只作为 sandbox 追加，不改变 worktree

### 3.2 系统提示注入（每次会话，`systemPaths()`）
1. **全局**：`~/.config/opencode/AGENTS.md`；不存在则回退 `~/.claude/CLAUDE.md`（二选一，不叠加）
2. **项目级**：按文件类型优先级 `AGENTS.md → CLAUDE.md → CONTEXT.md`，**第一种有匹配的类型生效，其余类型不查**（避免跨类型堆叠）
3. `findUp(file, start=ctx.directory, stop=ctx.worktree)`：从会话目录逐级向上**直到 workspace root（含）**，收集**每一层**该文件——嵌套 repo 中从子目录启动，会同时注入子 repo 与父 workspace 各层的全部同名文件（从近到远）

### 3.3 动态加载（`resolve()`，按需）
- AI 用 Read 读取某文件时，从该文件所在目录向上 walk 到项目根，为每一层附加最近的规则文件（每层只取最近一个，per-message 只附加一次）
- 效果：多 repo workspace 中，即使会话不在子 repo 根目录，只要读到子 repo 内文件，就会自动带上该 repo 的规则

### 3.4 补充规则来源（`config.instructions`）
- `opencode.json` 的 `instructions` 字段可追加任意 md：支持 glob（`packages/*/AGENTS.md`）、`~/` 展开、绝对路径、远程 URL（5s 超时）
- 所有指令文件与 AGENTS.md 合并注入

### 3.5 对多 repo workspace 的实用结论
1. **每个子 repo 放自己的 AGENTS.md**（如 `github_repos/obsidian/`、`github_repos/skills/`）→ 从该目录打开会话时两者都会注入
2. 在 workspace 根（如 `/home/vince/oc_ws`）打开 → 只注入根级文件；子 repo 规则在 AI 读取其中文件时按需动态加载
3. **类型勿混用**：某层放 `AGENTS.md`、另一层放 `CLAUDE.md`，会因"第一种类型赢"导致父/子层某些文件被跳过——全链路保持一致用 `AGENTS.md`
4. 同级 `AGENTS.md` 优先于 `CLAUDE.md`，`CLAUDE.md` 优先于 `CONTEXT.md`（deprecated）
5. Claude Code 兼容模式可用环境变量关闭：`OPENCODE_DISABLE_CLAUDE_CODE*`

## 参考资料
- opencode Rules 文档：https://opencode.ai/docs/rules/
- 源码：`packages/opencode/src/session/instruction.ts`（v1.18.9 与 main 一致）、`packages/core/src/fs-util.ts`（findUp/globUp）

## 附：CONTEXT.md 支持状态确认（2026-09-02，非源码渠道核实）

- **当前仍受支持**：仅当项目树中既无 AGENTS.md 也无 CLAUDE.md 时，作为第三级回退被查找；行为正常
- **官方文档已不收录**：最新 rules 文档（opencode.ai/docs/rules/）只提 AGENTS.md 与 CLAUDE.md（兼容回退），全文未出现 CONTEXT.md
- **官方规格明确标注 deprecated**：仓库 specs/v2/session.md 的 V2 对照清单写明 "Decide whether V2 also discovers legacy CLAUDE.md and deprecated CONTEXT.md"——V2 架构下是否继续支持仍未决定，地位不保
- **无移除时间表**：GitHub 无正式移除公告；"will be removed" 仅见第三方 OCX 文档转述
- 官方自己根目录也放 CONTEXT.md，但用于存领域模型术语（人类/被阅读），非注入规则

**结论**：新项目勿用 CONTEXT.md 承载规则，统一 AGENTS.md；需自动注入的自定义 md 用 `opencode.json` 的 `instructions` 字段，不受 deprecated 影响。
