> 用途：核实知乎专栏《驾驭工程（Harness Engineering）：AI 时代软件工程的新范式》所引三篇一手来源。**本文件是元信息记录，不是原文**（原文见同目录 `2026-12-06-zhihu-harness-engineering-overview.md`）。
> 抓取：2026-12-06（web_fetch）

# 一手来源核实记录

## 来源与抓取状态

| 来源 | URL | 抓取状态 | 结论 |
|---|---|---|---|
| Ryan Lopopolo / OpenAI，2026-02-11《Harness engineering: leveraging Codex in an agent-first world》 | <https://openai.com/index/harness-engineering/> | ❌ 直接抓取返回 404（DeepSeek fetch 端点拒绝），仅见第三方摘要 | 数字大体成立，但团队规模被简化：**3 人起步、后增至 7 人**（知乎只写 3 名工程师）；其余（5 个月、0 行手写、约 100 万行、约 1500 PR）与摘要一致 |
| Birgitta Böckeler，2026-04-02《Harness engineering for coding agent users》，martinfowler.com | <https://martinfowler.com/articles/harness-engineering.html> | ✅ HTTP 200 全文抓到 | **作者是 Birgitta Böckeler（Thoughtworks），不是 Martin Fowler**；三个调节维度、双层 harness、行为 harness 判断成立；但「信任链根本性缺陷」属夸大 |
| Addy Osmani，2026-04-19《Agent Harness Engineering》 | <https://addyosmani.com/blog/agent-harness-engineering/> | ✅ HTTP 200 全文抓到 | 术语由 **Viv Trivedy 创造**（Addy 原文 "Viv Trivedy coined the term harness engineering"）；棘轮原文是「失败后加、冗余时移除」，**不是「只加不减」**；Top 30→Top 5 是 **Viv 的团队**；文中**没有**五层架构、没有 98.4% 数据 |

## 关键差异清单（知乎文 vs 一手来源）

1. **术语命名者**：一手来源（Addy 2026-04-19）明确是 **Viv Trivedy** 创造 "harness engineering" 一词；Mitchell Hashimoto 提出的是「Agent 每次犯错就工程化一个让它不再犯的解法」这条**原则**（Addy 也以此开篇），不是命名者。知乎写「Mitchell 提出原则，社区命名为 Harness Engineering」——原则归属对，命名归属错。
2. **棘轮（Ratchet）**：Addy 原文——「You only add constraints when you've seen a real failure. You only remove them when a capable model has made them redundant. Every line in a good AGENTS.md should be traceable back to a specific thing that went wrong.」即 **失败后加、模型升级使其冗余时移除**。知乎转述为「只加不减，直到某约束因模型能力提升而变得冗余」——「只加不减」与原文的「冗余时可移除」相抵，属误述。
3. **Fowler 文章作者**：martinfowler.com 上的《Harness engineering for coding agent users》作者是 **Birgitta Böckeler**（Thoughtworks Distinguished Engineer）。知乎参考文献 [3] 归给 Martin Fowler 是错的。
4. **Top 30 → Top 5**：Addy 原文「Viv's team moved a coding agent from Top 30 to Top 5 by changing only the harness」；知乎写成「LangChain 团队仅通过改进 Harness……」并把 Opus 4.6 在 Claude Code 内得分低归为「Addy 的分析」。归属可再考（Viv 确在 LangChain），但一手来源只写 "Viv's team"。
5. **五层架构（记忆/工具/权限/钩子/可观测）**：三篇一手来源中均无此分类。Addy 列的是六类（system prompts/AGENTS.md/skills、tools/MCP、bundled infrastructure、orchestration logic、hooks & middleware、observability）；Böckeler 用 feedforward/feedback × computational/inferential。**该五层是知乎作者的整合**（可能参考 Claude Code 架构分解，如 Fareed Khan），不能记为「一手来源定义」。
6. **98.4% harness / 1.6% AI 逻辑**：**泄露事件本身已证实**——CNET（2026-03-31）报道 Anthropic 在 npm 发布 Claude Code **2.1.88** 时误带 `cli.js.map`，暴露 50 多万行、近 2,000 个文件，安全研究员 Chaofan Shou 将存档链接发到 X（浏览 2,700 万+），Anthropic 确认属人为错误、无客户数据泄露；独立核验（kolsetu，2026-03-31）实测：source map 内 4,756 个 entry，排除 node_modules 后仍有 1,906 个 Anthropic 文件、约 515,000 行（1,888 个 `.ts`/`.tsx`）。**但 1.6% / 98.4% 是社区估算，不是 Anthropic 官方数字**（约 8,000 行决策逻辑 vs 约 504,000 行基础设施；有课程材料明确称其为 community estimate）。Cobus Greyling 的 Substack 是传播者之一而非原始分析；Addy 文中也把 Fareed Khan 的分解标为 estimated。
7. **行为 Harness 的措辞**：Böckeler 原文是「this approach puts a lot of faith into the AI-generated tests, that's not good enough yet」+「we still have a lot to do」；知乎写成「信任链存在根本性缺陷」。方向一致，强度被放大。
8. **OpenAI 团队规模**：第三方摘要写明 team grew from three to seven engineers；知乎只写「3 名工程师」。
9. **AGENTS.md 「只加不减」的市场传播**：Addy 同时强调 AGENTS.md 要**短**（HumanLayer 保持在 60 行以内）、「每行要挣得」（traceable to failure）；与「无限追加」相反。知乎的棘轮表述强化了后者，丢掉了「短」这一面。

## 一手来源中知乎未覆盖、但值得吸收的内容

- **Guides / Sensors × Computational / Inferential**（Böckeler）：只有前馈没有反馈 = 反复犯同样的错；只有反馈没有前馈 = 规则是否生效永远不知道。
- **Keep quality left**（Böckeler）：按成本/速度/关键性把检查分布到生命周期，越靠左越便宜。
- **Harnessability（可驾驭性）**（Böckeler）：强类型、清晰模块边界、框架抽象提升可驾驭性；greenfield 可先天设计，legacy 的最需要 harness 却最难建。
- **Harness templates**（Böckeler）：服务模板 → harness 模板（一组 guides + sensors 套在拓扑上）。
- **人不该被完全消除**（Böckeler）：「A good harness should not necessarily aim to fully eliminate human input, but to direct it to where our input is most important.」
- **Harness 不缩小，只移动**（Addy 引 Anthropic）：「every component in a harness encodes an assumption about what the model can't do on its own」——模型变强后组件应移除或迁移。
- **模型-harness 协同训练导致过拟合**（Addy 引 Viv）：换 harness 可能触发奇怪回归；「best harness 不是模型被训练时所在的那个，而是为你的任务设计的那个」。
- **Ralph Loop / hooks 拦截退出**（Addy）：hook 拦截模型退出并重注入原始 prompt，让单会话变多会话。
- **success is silent, failures are verbose**（Addy 引 HumanLayer）：通过时静默，失败时把错误文本注入循环。
- **MCP 描述即可信文本**（Addy）：工具描述每轮进 prompt，装的 MCP 可对 Agent 做提示注入。
