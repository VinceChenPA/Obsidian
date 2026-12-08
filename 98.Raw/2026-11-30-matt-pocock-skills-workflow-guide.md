> 来源：https://mp.weixin.qq.com/s/NGbcxLaw3xga1Jsrekqfsw
> 作者：微信公众号「AI时代的呐喊与彷徨」｜发布：2026-11-30 11:10｜抓取：2026-12-08
> 性质：原文为 8 张图片（微信「图片消息」），正文只有下方这段导语；卡片文字由 LLM 从图片转写，未删改、按图序逐张记录。原图存 `99.Attachments/matt-pocock-flow-01.webp` … `-08.webp`（1086×1448，WebP）。
> 标题：Matt Pocock Skills 工作流指南

## 公众号正文（原文照录）

01–03 是新项目怎么起步，从聊清需求到做出第一版。
04–06 是已有项目怎么继续做，包括加功能、修 bug、处理反馈和交接。
07 单独讲会话，什么时候接着聊，什么时候另开。
08 是场景速查，想找某个技能可以直接翻最后一张。

参考资料：
https://ricardosendes.com/posts/matt-pocock-skills/
https://github.com/mattpocock/skills
https://skills.sh/mattpocock/skills
https://www.aihero.dev/ai-coding-dictionary/smart-zone

---

## 图 01 · 从想法到交付

（图题：Matt Pocock Skills 工作流指南）

- 想法
- → `grill-with-docs` 讨论需求
- 虚线圈「需验证」：`grill-with-docs` ⇄ `prototype`（双向虚线，验证后回到需求讨论）
- → 判断菱形：**一次会话能做完？**
  - 能 → `implement`
  - 不能 → `to-spec` → `to-tickets` → 逐项或并行实现
- → `code-review`
- → `retro` 复盘
- 底部术语卡：Spec 规格 ／ Ticket 任务单 ／ Issue tracker 任务跟踪系统

## 图 02 · 从空仓库到需求清晰

- 创建 Git 仓库
- → `setup-matt-pocock-skills` 配置项目（三个要素：任务位置、分诊标签、文档位置）
- → `grill-with-docs` 讨论需求（产出：`GLOSSARY.md` 术语表、ADR 决策记录）
- → 判断菱形：**需要试过才能决定**
  - 可选回路（虚线）：`handoff` 写下问题 → 新会话 `prototype` 验证 → `handoff` 带回结论 → 返回需求讨论

## 图 03 · 从规格到第一版

- 讨论结论
- → `to-spec` 需求规格（三要素：问题、方案、验证）
- → `to-tickets` 任务单（要求：可独立验证、注明依赖）
- → 两条实施路径：
  - `implement`：每次一张任务单，各开新会话（T1 → T2 → …）
  - `implement-spec`：按依赖并行实施（T1 → T2、T3 → T4，汇入集成分支）
- → `tdd` 测试驱动 → `code-review` 审查 → `retro` 复盘

## 图 04 · 已有项目，从哪里开始？

| 工作类型 | 入口 | 下一步 |
|---|---|---|
| 新功能 | `grill-with-docs` | 判断「任务大小？」：小任务 → `implement`；大任务 → 写规格、拆任务 |
| 明确的小改动 | `tdd` | → `code-review` |
| 疑难故障 | `diagnosing-bugs` | → 修复 → `retro` |
| 外部反馈 | `triage` | → `implement` |

底部：`/pr` · 写 PR 描述——当 AI 助手创建 PR 时，会自动使用这个技能。要求：用小图展示改动 ／ 用前后对比证明改动有效 ／ 说明是否容易撤销。

## 图 05 · 四类专项工作流

- **故障诊断** `diagnosing-bugs`：可靠复现 → 修复 → 回归测试
- **外部反馈** `triage`：核实 → 分诊 →（补信息 ／ 代理处理 ／ 人工处理 ／ 不处理）
- **方向模糊** `wayfinder`：列出待决问题 → 逐个决策 → `to-spec`
- **代码维护** `improve-codebase-architecture`：扫描结构 → 选择改进点 → `grill-with-docs`

## 图 06 · 卡住时，你缺什么？

| 缺什么 | 技能 | 产出 |
|---|---|---|
| 缺资料 | `research` | 带来源的研究笔记 |
| 需要问别人 | `to-questionnaire` | 问卷 |
| 需要手动操作 | `wizard` | 交互式向导 |
| 没听懂 | `wait-what` | 通俗解释 |
| 要交接工作 | `handoff` | 交接文件 |
| 需要持续学习 | `teach` | 跨会话学习与练习 |

## 图 07 · 继续聊，还是开新会话？

判断入口：**下一步需要哪些信息？**

| 情况 | 做法 |
|---|---|
| 沿用刚才的讨论 | 继续当前会话 |
| 任务单已自足 | 开新会话 |
| 仍需前文但会话过长 | 压缩上下文（如支持） |
| 换目录、工具或协作者 | `handoff` 交接 |
| 只需独立调查的结果 | 委派子代理（如支持） |

底部：Claude Code 对应命令——`/clear` 清空上下文 · `/compact` 压缩上下文。

## 图 08 · 情境与技能速查

| 情境 | 技能 |
|---|---|
| 首次配置 | `setup-matt-pocock-skills` |
| 讨论想法 | `grill-with-docs` |
| 原型验证 | `prototype` |
| 写规格 | `to-spec` |
| 拆任务 | `to-tickets` |
| 做一张任务单 | `implement` |
| 实施整份规格 | `implement-spec` |
| 测试驱动开发 | `tdd` |
| 审查分支 | `code-review` |
| 开发复盘 | `retro` |
| 诊断故障 | `diagnosing-bugs` |
| 分诊反馈 | `triage` |
| 探索大型项目 | `wayfinder` |
| 改善代码结构 | `improve-codebase-architecture` |
| 选择下一步 | `ask-matt` |

（图 08 左侧另有一条竖向流程图装饰：开始 → 检查清单 → 判断分支 → 代码/测试 → 审查 → 齿轮 → 完成，仅为版式元素，无独立信息。）
