---
title: "Human-level play in the game of Diplomacy by combining language models with strategic reasoning"
alias: "结合语言模型与战略推理在 Diplomacy 游戏中实现人类水平表现"
paper_id: doi:10.1126/science.ade9097
doi: 10.1126/science.ade9097
authors: [Anton Bakhtin, Noam Brown, Emily Dinan, Gabriele Farina, Colin Flaherty, Daniel Fried, Andrew Goff, Jonathan Gray, Hengyuan Hu, Athul Paul Jacob, Mojtaba Komeili, Karthik Konath, Minae Kwon, Adam Lerer, Mike Lewis, Alexander H. Miller, Sasha Mitts, Adithya Renduchintala, Stephen Roller, Dirk Rowe, Weiyan Shi, Joe Spisak, Alexander Wei, David Wu, Hugh Zhang, Markus Zijlstra]
institution: Meta AI（FAIR）；合作单位包括 CMU、MIT、Stanford、Columbia、UC Berkeley、Harvard 等
venue: Science
year: 2022
paper_type: method
paper_url: https://www.science.org/doi/10.1126/science.ade9097
code: https://github.com/facebookresearch/diplomacy_cicero
created: 2026-11-30
updated: 2026-12-10
read_month: "2026-11"
month_status: "done"
tags: [papers/multi-agent, papers/language-models, papers/games]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> Cicero 通过“对话条件意图建模 + 规划/RL 战略引擎 + 可控自然语言生成”的闭环，首次在需要自然语言协商的复杂混合动机博弈 *Diplomacy* 中达到并超越人类平均水平，同时保持高度拟人。

## 原文摘要（译）

尽管在训练 AI 系统模仿人类语言方面已有大量进展，但构建能在交互环境中有意图地使用语言与人类沟通的智能体仍是重大挑战。我们提出 **Cicero**——首个在 *Diplomacy* 中达到人类水平表现的 AI 智能体。*Diplomacy* 是一款同时包含合作与竞争的战略游戏，强调七名玩家之间的自然语言协商与战术协同。Cicero 将语言模型与规划及强化学习算法相结合：它从对话中推断其他玩家的信念与意图，并生成服务于自身计划的对话。在匿名在线 *Diplomacy* 联赛的 40 局对局中，Cicero 的得分超过人类玩家平均分的两倍以上，并在参与超过一局的玩家中排名前 10%。

## 研究问题

核心问题：如何构建一个能在**合作与竞争并存、信息不完全、且必须使用自然语言协商**的环境中，与人类进行有意图、可协调、可信任沟通的 AI 智能体？

具体子问题：

- 纯自对弈（self-play）在合作场景下会收敛到与人类规范不兼容的策略与语言，如何利用人类数据与 self-play 的优势同时保持人类兼容性？
- 如何让对话生成真正服务于战略目标，而不是脱离行动的“闲聊”？
- 如何从冗长对话历史中推断其他玩家的真实意图与可能行动，并据此规划联合行动？
- 在真实人类玩家环境中，智能体能否既取得高分又不被识别为 AI？

## 核心贡献

1. **首次在完整自然语言版 Diplomacy 中达到人类水平**：此前 AI 突破主要集中在纯对抗或无对话（no-press）设定；完整 press 版本要求精确的自然语言协调，此前无人达到人类水平。
2. **将可控对话模块与战略推理引擎深度耦合**：不是简单地把 LM 当作“聊天接口”，而是让对话生成服务于规划出的行动意图，同时让规划条件于对话历史。
3. **从对话中显式建模信念与意图**：通过对话条件动作预测模型（在“诚实”子集上训练）和受限对话历史，解决“对话与行动可能不一致”以及“需要预测未来对话影响”的问题。
4. **在真实人类匿名联赛中通过“人类检测”**：40 局、82 名不同人类玩家、5277 条消息，游戏内几乎无人识别出其为 AI。

## 数据与任务定义

### 游戏设定（Diplomacy）

- 7 名玩家，每人控制一个欧洲强国。
- 每回合包含私有自然语言协商阶段 + 同时行动阶段。
- 目标是控制最多的供给中心（supply centers）；游戏可因协商而形成联盟、背刺、协同进攻等。
- 信息不完全（私有对话），行动同时进行，策略空间极大（联合动作空间可达 $10^{64}$ 量级）。

### 评估协议

- 在 webDiplomacy 匿名联赛中进行 **40 局** 对局（2022 年 8 月 19 日–10 月 13 日）。
- 总对局时间约 72 小时，发送 **5277** 条消息。
- 面对 **82** 名不同人类玩家。
- 主要指标：供给中心得分、在参与 >1 局玩家中的排名、是否被识别为 AI。

### 训练数据

- 大量人类对局记录（含对话与行动）。
- 用于训练对话条件动作预测模型、意图模型、以及可控对话生成模型。
- 规划组件使用 RL 训练的价值/策略模型，并与人类数据正则化结合（避免纯 self-play 的不兼容问题）。

## 方法主线

### 整体架构

Cicero 的核心是**可控对话模块 + 战略推理引擎**的闭环：

1. **对话条件动作预测**：根据当前棋盘状态 + 对话历史，预测每个玩家最可能采取的行动。
2. **规划**：在预测的他人行动分布基础上，使用基于 RL 的规划算法（含 piKL 风格与 bilateral / correlated planning 组件）搜索对自身有利、同时考虑合作可能性的联合计划。
3. **意图到语言映射**：将规划得到的行动意图映射为自然语言消息，生成服务于计划的对话。
4. **反馈**：新消息进入对话历史，下一回合重新预测与规划。

> ![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261210194626298.png)
>
> **图 1. Cicero 架构**：Cicero 根据棋盘状态与对话预测各玩家可能行动，以此作为规划算法的起点，再将计划映射为自然语言消息。

### 关键技术点

**1. 解决对话与行动不一致**

- 在“诚实”对话子集上训练动作预测模型（过滤可能欺骗性对话），使预测更贴近真实意图。
- 对意图模型限制可见对话历史到当前消息为止，避免模型“看到未来”而产生不一致。

**2. 规划与人类兼容性**

- 纯 self-play 在合作场景下会学到人类无法理解或配合的策略与语言。
- Cicero 将 RL 规划与人类示范数据结合（human-regularized），使策略保持在人类可理解的行动与沟通空间内。

**3. 可控对话生成**

- 对话模型被条件于规划输出的意图/计划，从而生成“有目的”的消息，而不是无目标的模仿。
- 需要处理长对话历史、假设性棋盘状态、以及精确的战术协调语言。

### 机制流程

```
当前状态 + 对话历史
        ↓
对话条件动作预测模型（含诚实子集训练）
        ↓
他人可能行动分布
        ↓
规划引擎（RL 价值模型 + bilateral/correlated search）
        ↓
自身目标行动 + 期望的联合计划
        ↓
可控对话生成（条件于计划意图）
        ↓
发出消息 → 更新对话历史 → 进入下一回合
```

## 关键结果

| 指标 | 数值 | 说明 |
|------|------|------|
| 对局数 | 40 | 匿名在线联赛 |
| 人类玩家数 | 82 | 不同对手 |
| 消息总数 | 5277 | 约 72 小时对局 |
| 得分 | > 人类平均的 2 倍 | 供给中心得分 |
| 排名 | 前 10% | 在参与超过 1 局的玩家中 |
| 被识别为 AI | 几乎无 | 游戏内无明确识别消息；仅 1 人在赛后聊天中怀疑某账号可能是 bot |

- Cicero 在匿名条件下通过了人类玩家的“自然性”检验。
- 示例协调与谈判成功案例见原文图示（协同进攻、背刺时机判断等）。

## 深度分析

### 为什么这个架构有效？

1. **分离“想做什么”与“怎么说”**：规划负责战略正确性，对话模块负责语言自然性与说服力，两者通过意图接口耦合，避免了端到端语言模型直接“既规划又说话”带来的不稳定性与不可解释性。
2. **人类数据作为兼容性锚点**：在混合动机游戏中，self-play alone 不够；人类示范提供了“可被人类理解与配合”的行为先验。
3. **意图建模是沟通闭环的关键**：没有可靠的意图推断，生成的对话就会与行动脱节，导致人类失去信任并转而与他人合作。

### 与先前工作的定位

- 棋类/围棋/扑克：纯对抗或零和，自对弈即可；语言无价值。
- 早期 no-press Diplomacy 智能体：已达到较强水平，但不涉及自然语言。
- 先前战略对话系统：多为单人伙伴、短对话、简单策略；Diplomacy 的长历史、七人、精确战术协调显著更难。
- Cicero 把“战略搜索/RL 的强度”与“大规模语言模型的生成能力”结合，填补了这一空白。

### 工程与复现启示

- 可控生成 + 规划接口比端到端更易调试与约束。
- “诚实子集”过滤与对话历史截断是处理欺骗与时序一致性的实用技巧。
- 匿名真实人类评估比纯模拟或自对弈更能暴露社会智能缺陷。

## 局限

1. **评估格式限制**：实验主要在有时间压力的速度局中进行；更长协商时间的格式会带来更复杂、更深入的谈判，对当前系统构成更大挑战。
2. **欺骗与说服能力**：后续工作（如 2024 年对 Cicero 的评估）指出，其胜利更多依赖战略优势，沟通与说服层面仍有明显不足；人类在得知可能存在 AI 后识别率上升。
3. **对人类数据与专用组件的依赖**：需要大规模人类对局数据与专门设计的规划模块，迁移到新领域的成本较高。
4. **偶发战术失误**：虽然时间压力下人类也会犯错，但系统仍会在复杂局面中出现不一致或次优行动。
5. **伦理与安全边界**：论文主要关注能力展示；在真实混合动机场景中，强大的谈判与可能的欺骗能力需要额外的对齐与透明度机制。

## 我的笔记

**可复用 takeaway**

- 在混合动机、需要自然语言的多智能体任务中，**“规划引擎 + 条件于计划的可控对话”** 是比纯端到端更稳健的架构选择。
- 意图推断应成为沟通系统的一等公民：没有可靠意图模型，语言就无法真正服务于协调。
- 人类示范数据不仅用于模仿，更用于**正则化** self-play，使其停留在人类可兼容的策略空间。
- 真实匿名人类评估是检验“社会智能”的金标准，值得在其他领域推广。

**后续可追问**

1. 各规划组件（unilateral / bilateral / correlated）的消融贡献分别是多少？
2. 在更长协商窗口或更高欺骗成本的环境中，性能如何衰减？
3. 意图模型能否被显式用于减少有害欺骗或提高可解释性？
4. 该架构迁移到其他需要谈判的领域（如商业谈判、多方协作工具）时，数据与规划模块需要如何改造？

**个人评价**

这是 2022 年多智能体 + 语言模型交叉领域的标志性工作。它清晰证明了“语言能力”与“战略规划能力”必须深度耦合才能产生真正有意图的沟通，而不是简单拼接。对后续合作式 AI、谈判智能体、以及人机混合团队研究都有直接参考价值。

## 引用

```bibtex
@article{bakhtin2022cicero,
  title     = {Human-level play in the game of {Diplomacy} by combining language models with strategic reasoning},
  author    = {{Meta Fundamental AI Research Diplomacy Team (FAIR)} and Bakhtin, Anton and Brown, Noam and Dinan, Emily and Farina, Gabriele and Flaherty, Colin and Fried, Daniel and Goff, Andrew and Gray, Jonathan and Hu, Hengyuan and Jacob, Athul Paul and Komeili, Mojtaba and Konath, Karthik and Kwon, Minae and Lerer, Adam and Lewis, Mike and Miller, Alexander H. and Mitts, Sasha and Renduchintala, Adithya and Roller, Stephen and Rowe, Dirk and Shi, Weiyan and Spisak, Joe and Wei, Alexander and Wu, David and Zhang, Hugh and Zijlstra, Markus},
  journal   = {Science},
  volume    = {378},
  number    = {6624},
  pages     = {1067--1074},
  year      = {2022},
  doi       = {10.1126/science.ade9097}
}
```

- 论文页面: https://www.science.org/doi/10.1126/science.ade9097
- DOI: https://doi.org/10.1126/science.ade9097
- Code: https://github.com/facebookresearch/diplomacy_cicero
