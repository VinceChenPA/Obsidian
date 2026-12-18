---
tags:
  - type/note
created: 2026-06-29
updated: 2026-12-18
status: done
source:
---
# Matt Pocock Skills - 安装记录

首次安装: 2026-06-29(仅 3 项)
全量同步: 2026-09-06(对齐上游 v1.2.3)
后续变化: 2026-12-18 复核上游正式版 **v1.3.2**（2026-10-29）/ main `349eb10`：正式插件 27 项（新增 `retro`/`implement-spec`/`pr`，v1.3.0 移除 `resolving-merge-conflicts`、`CONTEXT.md`→`GLOSSARY.md`）；`misc/` 3 项（移除 `setup-pre-commit`）、`in-progress/` 9 项（新增 `software-factory`/`perfect-docs`，`chief-of-staff`→`ea`）。下方 v1.2.3 记录保留作历史快照
环境: opencode (Windows 主机 2026-09-06 快照 + 阿里云服务器记录；Linux 个人主机 2026-12-18 实测见下)
安装路径: `~/.agents/skills/` (Windows 快照记录为 opencode + Claude Code 共享；Linux 个人主机本机实测只有此路径)

## 2026-12-18 复核补充

- **上游口径（2026-12-18，main `349eb10`）**：正式版 `v1.3.2`（2026-10-29，tag `85cbec9`）。`engineering/` 20 + `productivity/` 7 = **27 项正式插件**；`misc/` 3 + `in-progress/` 9 = 仓库共 39 项 Matt skills。`deprecated/` 空。
- **当前分发命令（上游 README）**：Claude Code `claude plugin install mattpocock-skills@claude-plugins-official`（旧 `claude plugins install mattpocock-skills` 已更新）；Codex `codex plugin marketplace add mattpocock/skills` + `codex plugin add mattpocock-skills@mattpocock`；GitHub Copilot `copilot plugin marketplace add mattpocock/skills` + `copilot plugin install mattpocock-skills@mattpocock`；Gemini CLI `gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering`（及 `productivity`）；其他代理 `npx skills@latest add mattpocock/skills -a <agent>`。
- **Linux 个人主机 `vince`（oc_ws 副本，2026-12-18 实测）**：`~/.agents/skills/` 下共 39 项 Matt Pocock skills（与上游 main 的 27 正式 + 3 misc + 9 in-progress 一一对应；目录内另含 getnote/openspec 等非 Matt 技能，合计 51 个 `SKILL.md`）；`~/.claude/skills/` 与 `~/.config/opencode/skills/` 在该主机不存在。此为单一主机观测，不覆盖下方 2026-09-06 Windows 快照或阿里云记录。
- **上游仓库细节**：main 2026-12-11 起根指令文件为 `AGENTS.md`，不再保留 `CLAUDE.md` symlink；每个技能仍含 `agents/openai.yaml` Codex 元数据。

## 首次安装(2026-06-29,仅 3 项)

| 技能 | 文件 | 类型 | 说明 |
|------|------|------|------|
| `grill-me` | `.agents/skills/grill-me/SKILL.md` | user-invoked | 盘问入口，`disable-model-invocation: true`，委托给 `/grilling` |
| `grilling` | `.agents/skills/grilling/SKILL.md` | model-invoked | 实际盘问逻辑，逐个问问题+提供推荐答案 |
| `domain-modeling` | `.agents/skills/domain-modeling/SKILL.md` | model-invoked | 主动打磨领域模型，维护 CONTEXT.md 和 ADR（v1.3.0 起为 GLOSSARY.md） |

## 全量同步(v1.2.3,2026-09-06；Windows 主机历史快照)

按上游 **v1.2.3** 目录结构补齐 **19 项**(仓库技能,另有 `find-skills` 为本仓库外技能,合计 20),`~/.agents/skills/` 与 `~/.claude/skills/` 同步:

| 桶 | 技能 |
|---|---|
| engineering · user-invoked | `grill-with-docs`、`to-spec`、`to-tickets`、`implement`、`triage`、`wayfinder`、`improve-codebase-architecture` |
| engineering · model-invoked | `tdd`、`code-review`、`codebase-design`、`domain-modeling`、`diagnosing-bugs`、`prototype`、`research` |
| productivity · user-invoked | `grill-me`、`handoff`、`teach`、`to-questionnaire` |
| productivity · model-invoked | `grilling` |

> 注:未装(上游仍发布、本机未取):`ask-matt`、`setup-matt-pocock-skills`、`resolving-merge-conflicts`、`wizard`、`wait-what`、`writing-for-agents`;misc/ 与 in-progress/ 桶不随 Claude Code 插件发布,按需单独取;`~/.config/opencode/skills/` 为本机 opencode 侧子集。（2026-12-18 复核：`resolving-merge-conflicts` 已于 v1.3.0 移除，不再属于上游发布项。）

## 来源

上游仓库源码镜像(2026-09-06 拉至 v1.2.3 tag):
- 原始仓库:https://github.com/mattpocock/skills
- 本地镜像:`D:\Sources\skills`(对应 v1.2.3 tag,git worktree 检出验证)
- 官方安装:v1.2 起 Claude Code 用插件 `claude plugins install mattpocock-skills`(托管只读；2026-12-18 上游 README 已改为 `claude plugin install mattpocock-skills@claude-plugins-official`，Codex/Copilot 也有原生插件);skills.sh `npx skills@latest add mattpocock/skills -a <agent>` 为其他代理/可编辑副本路径
- 分类:engineering/(代码)、productivity/(非代码)、misc/、in-progress/(beta)、deprecated/(空；v1.3.2/main 仍空)
- 每技能含 `agents/openai.yaml`(Codex 元数据);`AGENTS.md` 为 `CLAUDE.md` 的 symlink（2026-12-18 复核：main 2026-12-11 起根指令为 `AGENTS.md`、移除 `CLAUDE.md` symlink）

## 使用方法

opencode 重启后自动发现,用户说"盘问我"/"grill me" 或 "domain modeling"/"领域建模" 即可触发;完整流程技能(to-spec → to-tickets → implement → code-review)见 [[03.Engineering/Common_Area/AI/matt-pocock-skills|方法论]]。
