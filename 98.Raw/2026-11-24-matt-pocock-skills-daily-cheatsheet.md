> 来源：微信公众号「会走的月亮井」《Matt Pocock Skills 日常速查图》，<https://mp.weixin.qq.com/s/Hh0ZtXfFkKj7oGOcMFWigQ>（2026-11-24 11:00 发布）
> 抓取：2026-12-10（页面 HTML 取元信息；正文为单张图，非客户端 UA 不返回正文区块，图片取自页面 CDN 原图）
> 未删改：本文是原图的逐字转写 + 原图；图内文字照录，版式压缩为列表。

# Matt Pocock Skills 日常速查图（v1.3.2）

原图标题：**Matt Pocock Skills 日常速查图**
副标题：v1.3.2 · 正式插件 27 个技能 · 看问题，选技能，顺箭头走

右上角两个全局路由：

- 首次配置项目 → `setup-matt-pocock-skills`
- 不知道该用哪个 → `ask-matt`

## 1. 先找入口：你现在遇到什么？

| 你遇到什么 | 技能 | 下一步 |
|---|---|---|
| 想做一个功能 | `grill-with-docs` | 把需求讨论清楚 |
| 项目很大，方向模糊 | `wayfinder` | 关键决策明确后 → `to-spec` |
| 代码难理解、难修改 | `improve-codebase-architecture` | 选定方案 → `grill-with-docs` |
| 收到反馈、需求或外部 PR | `triage` | 任务就绪 → `implement` |
| 遇到难查的故障 | `diagnosing-bugs` | 复现与修复 → `retro` |

## 2. 从需求到完成：下一步怎么走？

```
grill-with-docs（讨论需求）
   │ 需要先看界面 / 验证逻辑 → 【可选原型支线】
   │     handoff（整理待验证问题）→ prototype（新会话做原型）→ handoff（带回验证结论）→ 返回 → 讨论需求
   ↓ 已讨论清楚
任务有多大？
   ├─ 小任务 → implement（直接实现）
   └─ 跨多个会话的大任务 → to-spec（写需求规格）→ to-tickets（拆任务、标依赖）→ 二选一：
         · implement：逐项推进，每个任务用新会话
         · implement-spec：按依赖调度子代理
   ↓
实现中：tdd（测试驱动）· code-review（检查规范与需求）
   ↓
检查实际效果 → retro（复盘并改善下次工作方式） → 需要 PR 时 → pr（编写变更说明）
```

## 3. 随时按需用：卡在哪里，就查哪里

工程侧：

| 卡在哪里 | 技能 |
|---|---|
| 缺资料或技术事实 | `research` |
| 需要问客户 / 同事 | `to-questionnaire` |
| 必须由你手动操作 | `wizard` |
| 只聊想法，没有项目目录 | `grill-me` |
| 没听懂，让 AI 重讲 | `wait-what` |

方法与协作侧：

| 想要什么 | 技能 |
|---|---|
| 想系统学习与练习 | `teach` |
| 统一业务术语与决策 | `domain-modeling` |
| 设计模块接口与测试位置 | `codebase-design` |
| 深入追问的方法 | `grilling` |
| 编写技能与 AI 工作说明 | `writing-for-agents` |

页面底部注记：

- 换会话、目录或工具时，也可用 `handoff` 整理交接材料。
- 按情况选用，不必全部执行。仅含正式插件，不含 in-progress 与 misc。
- 图右下角水印：公众号「会走的月亮井」

## 技能清单（图中出现的 27 个）

`setup-matt-pocock-skills`、`ask-matt`、`grill-with-docs`、`wayfinder`、`improve-codebase-architecture`、`triage`、`diagnosing-bugs`、`implement`、`to-spec`、`to-tickets`、`implement-spec`、`tdd`、`code-review`、`retro`、`pr`、`handoff`、`prototype`、`research`、`to-questionnaire`、`wizard`、`grill-me`、`wait-what`、`teach`、`domain-modeling`、`codebase-design`、`grilling`、`writing-for-agents`

## 原图

![[99.Attachments/matt-pocock-daily-cheatsheet-v1.3.2.webp|Matt Pocock Skills 日常速查图 v1.3.2]]
