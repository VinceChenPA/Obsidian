# 使用Multi-Agent是不是真的利大于弊?

- 作者：张抗抗​
​
- 时间：发布于2026-12-18 09:23
・日本
- 链接：https://www.zhihu.com/question/649960946/answer/2117188203589517926

我用开源工具 Orca，让反重力（Antigravity）指挥起了 Codex。先直接看最直观的一组对比：同一个提示词——用 Three.js 做一款 3D 复古胶片相机展示页，我让两家 AI 互换“主管”和“干活的”角色各跑了一遍。

第一轮，反重力指挥 Codex。两个 AI 自己来回交接、验收，足足磨了 45 分 55 秒，交出来的 AURELIA R-74 暗调棚拍光影细腻，还能调光圈、焦距、按快门、切多视角【图1】。

第二轮，反过来让 Codex 指挥反重力。协调会话跑到 22 分 20 秒直接报错中断，留下的 NOCTE 35 质感明显发平，也没什么交互可玩性【图2】。

同样两个顶级 AI，谁当主管、谁当主力，交出来的东西完全不是一个档次。

之前我发过，Gemini 4 像高情商秘书，Codex（GPT-6.2）像脾气乖僻但特别能干硬活的老教授。那很多人可能会问：这跟反重力自带的 /swarm 有啥区别？【图3】

实测下来有两个硬边界：

/swarm 始终锁在 Antigravity 自己的框架里，主管必然是反重力这边的 Neon，没法反过来让 Codex 当主管；
单家工具里切模型，本质是换模型不换 Harness（外壳调度与工具链）；就算在终端硬调 codex exec，也只是一次性单向黑盒外包，缺持久多轮会话和双向验收流。

Orca（官网 onorca.dev，GitHub 搜 stablyai/orca）是一个中立的多 Agent 司令室，底层用原生 Git Worktree 做隔离、用 orca-cli 把交接和内置浏览器开放给 AI 自己调，让两套完整 Agent 平级挂在一起干活【图4】。

除了 3D 相机，我还测了两个日常玩法：

写代码前先让俩 AI “红蓝对抗”吵一架，做习惯管理网站时，强游戏化派和轻量化派吵完，硬是收敛出「标准完成推等级 + 状态不好可轻量完成 + 缓冲恢复」的折中方案，很像成熟产品经理拍的板【图5】；

做咖啡店经营看板时，反重力不仅逐行审 Codex 代码，还自己开 Orca 内置浏览器截图验交互，列了 4 条具体问题发 Handoff 打回去让 Codex 返工【图6】。

最后说句大实话：对普通人来说，日常写内容、做调研、做小工具，如果你本来主力就在用 Antigravity，自带的 /swarm 更轻更稳、其实就够用了，没必要多叠一层工具。

Orca 真正适合的是更重、偏大型一点的编程项目，或者同时养着多家 Agent 想让它们平级组队干重活的开发者。

以前选模型只看单兵跑分，往后可能还得看一个新维度：它跟别的 AI 配合起来怎么样？手里不止一个 AI 的朋友，真可以试试让最懂你的当主管，让最能干的当主力。

## 图片
![图1](https://pica.zhimg.com/50/v2-e960c63b5f53ac0911e9588002ec871b_720w.jpg?source=2c26e567)
![图2](https://picx.zhimg.com/v2-694e294a6bc12e2987210c30c656f552_r.jpg?source=2c26e567)
![图3](https://pica.zhimg.com/v2-0c5721dbf2569925957f69dec9b879df_r.jpg?source=2c26e567)
![图4](https://pica.zhimg.com/v2-3da9cef58f99bdb9f7cded319f13622b_r.jpg?source=2c26e567)
![图5](https://picx.zhimg.com/v2-2a04ddc031cede5cb4c3b99ea7b612dd_r.jpg?source=2c26e567)
![图6](https://pic1.zhimg.com/v2-10bdf4f769a7842b7ad25230dfb75ca5_r.jpg?source=2c26e567)