---
title: "Memory OS of AI Agent"
alias: "MemoryOS：AI Agent 的记忆操作系统"
paper_id: arxiv:2506.06326
arxiv: 2506.06326
authors: [Jiazheng Kang, Mingming Ji, Zhe Zhao, Ting Bai]
institution: 北京邮电大学；腾讯 AI Lab
venue: arXiv preprint
year: 2025
paper_type: method
paper_url: https://arxiv.org/pdf/2506.06326
code: https://github.com/BAI-LAB/MemoryOS
created: 2026-12-16
updated: 2026-12-16
read_month: "2026-12"
month_status: "done"
tags: [papers/ai, papers/llm-agent, papers/memory]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> MemoryOS 把操作系统的分层存储与段页内存管理思想系统化地迁移到 LLM Agent 的长期对话记忆，通过 STM/MTM/LPM 三级存储、对话链 FIFO、热度驱逐与人格模块，在超长对话上显著提升连贯性与个性化回忆能力。

## 原文摘要（译）

大语言模型（LLM）面临固定上下文窗口与记忆管理不足的关键挑战，导致长期记忆能力严重不足，并限制了与 AI Agent 交互时的个性化体验。为解决这一问题，本文创新性地提出记忆操作系统 MemoryOS，为 AI Agent 提供全面且高效的记忆管理。受操作系统中内存管理原理启发，MemoryOS 设计了层次化存储架构，并包含四个核心模块：记忆存储（Storage）、更新（Updating）、检索（Retrieval）与生成（Generation）。具体而言，架构包含三级存储单元：短期记忆、中期记忆与长期个人记忆。

MemoryOS 的关键操作包括存储单元之间的动态更新：短期到中期更新遵循基于对话链的 FIFO 原则，中期到长期更新采用分段页组织策略。我们提出的 MemoryOS 实现了层次化记忆整合与动态更新。在 LoCoMo 基准上的大量实验表明，在 GPT-4o-mini 上相对基线平均提升 F1 49.11%、BLEU-1 46.18%，展现出长对话中的上下文连贯性与个性化记忆保持能力。实现代码已开源：https://github.com/BAI-LAB/MemoryOS

## 研究问题

LLM Agent 在真实长对话中受固定上下文窗口与碎片化记忆管理限制，难以在跨会话、大时间跨度下保持事实一致性与用户人格连续性。现有工作大致分为知识组织（如 TiM、A-Mem）、检索机制（如 MemoryBank、EmotionalRAG）与架构驱动（如 MemGPT、SCM）三类，但往往只优化存储、检索或更新中的某一维，缺乏统一、可系统演化的「记忆操作系统」。

核心问题可概括为：如何设计一套完整的记忆管理操作系统，使 Agent 在超长多轮对话中同时实现（1）层次化、可扩展的存储，（2）基于重要性的动态更新与驱逐，（3）语义一致的检索，以及（4）与用户/Agent 人格对齐的生成。

## 核心贡献

1. **首次把 OS 式内存管理引入 Agent 记忆**：将分层存储 + 段页式组织 + 热度驱逐组合成统一的 MemoryOS 框架，而非仅聚焦存储结构、检索或更新中的单一维度。

2. **三级层次存储**：短期记忆（STM，对话页 + 对话链）、中期记忆（MTM，主题段 + 页）、长期个人记忆（LPM，用户/Agent 画像与特质），并设计 STM→MTM 的 FIFO 与 MTM→LPM 的热度驱动更新。

3. **MTM 的段页式结构**：同主题对话页聚合为段，用语义 + 关键词相似度决定归属；检索采用「先段后页」的两阶段策略；热度公式综合访问次数、交互长度与时间衰减。

4. **LPM 显式维护人格**：同时维护 User Persona 与 Agent Persona（静态画像 + 动态 User KB / User Traits），支持偏好与事实的持续演化。

5. **系统性评测**：在 LoCoMo（超长对话，约 300 轮 / 9K tokens）与 GVD 上对比 TiM、MemoryBank、MemGPT、A-Mem，并给出消融与效率分析。

## 数据与任务定义

**数据集**

- **LoCoMo**（Maharana et al., 2024）：专为长期对话记忆设计的超长对话基准，平均约 300 轮、约 9K tokens/对话。问题类型分为 Single-hop、Multi-hop、Temporal、Open-domain，系统评估记忆能力。
- **GVD**：基于 MemoryBank 设定，15 个虚拟用户与助手在 10 天内的多轮对话模拟，每天至少两个主题。

**评估指标**

- GVD：Memory Retrieval Accuracy（0/1）、Response Correctness（0/0.5/1）、Contextual Coherence（0/0.5/1），由 DeepSeek-R1 自动打分。
- LoCoMo：标准 F1 与 BLEU-1。

**对比方法**

- TiM（Think-in-Memory）：存推理结果而非原始对话，LSH 检索 + 事后反思更新。
- MemoryBank：向量库 + 艾宾浩斯遗忘曲线 + 用户画像。
- MemGPT：主上下文 + 外部长期存储的双层 OS 风格分页。
- A-Mem：动态结构化笔记与互联知识网络；论文同时报告原文结果与同环境下的复现 A-Mem*。

**实现与关键超参（论文设定）**

- STM 对话页队列固定长度 7。
- MTM 段最大容量 200。
- User KB 与 Agent Traits 容量各 100（FIFO）。
- 热度阈值 $\tau = 5$（MTM→LPM）。
- 热度系数 $\alpha = \beta = \gamma = 1$。
- 检索：top-m 段 = 5；top-k 页在 GVD 上为 5、LoCoMo 上为 10。
- 段归属阈值 $\theta = 0.6$；时间常数 $\mu = 10^{7}$。
- 硬件：8×H20 GPU。

## 方法主线

### 机制流程

MemoryOS 由四个协同模块构成：**存储 → 更新 → 检索 → 生成**。

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261216190053845.png)

<!-- 待上图：图 1 整体架构（Query 进入 STM；FIFO 推入 MTM；按 Heat 更新/驱逐并写入 LPM；检索从 STM / 段页 MTM / LPM 取相关信息再生成回答，PDF 第 3 页） -->

1. **Memory Storage（三级层次）**
   - **STM（Short-Term Memory）**：实时对话，以 dialogue page 为单位，page = {Q, R, T}。通过 LLM 两步生成 meta：判断与前页语义是否连续以决定是否挂到对话链（dialogue chain），再对链内页面做摘要。对话链用于保持短时连续上下文。
   - **MTM（Mid-Term Memory）**：段页式。同主题页聚合为 segment；段内容由 LLM 基于相关页摘要。归属条件：$F_{\text{score}}(\text{page}, \text{segment}) > \theta$，其中

     $$
     F_{\text{score}} = \cos(e_s, e_p) + F_{\text{Jaccard}}(K_s, K_p)
     $$

   - **LPM（Long-term Persona Memory）**：
     - User Persona：静态 User Profile（性别、姓名、出生年等）+ 动态 User KB（事实）+ User Traits（兴趣/习惯/偏好，参考 90 维三类标签）。
     - Agent Persona：固定 Agent Profile + 动态 Agent Traits。

2. **Memory Updating**
   - **STM → MTM**：STM 为固定长度队列，FIFO：满时最旧页迁入 MTM。
   - **MTM 内部与 MTM → LPM**：段热度

     $$
     \text{Heat} = \alpha N_{\text{visit}} + \beta L_{\text{interaction}} + \gamma R_{\text{recency}},\qquad R_{\text{recency}} = \exp(-\Delta t / \mu)
     $$

     段数超容量时驱逐最低热度段；热度超过 $\tau$ 的段迁入 LPM，用于更新 User Traits / User KB / Agent Traits；迁移后将该段 $L_{\text{interaction}}$ 置零，使热度下降，避免冗余。

3. **Memory Retrieval**
   - STM：取全部当前页（最近上下文）。
   - MTM：两阶段——先按 $F_{\text{score}}$ 取 top-m 段，再在段内按语义相似度取 top-k 页；更新 $N_{\text{visit}}$ 与 recency。
   - LPM：User KB 与 Agent Traits 各取与 query 语义最相关的 top-10；User/Agent Profile 与 User Traits 全量使用。

4. **Response Generation**：将 STM、MTM、LPM 检索结果与当前 query 拼成最终 prompt，由 LLM 生成回复，兼顾近期上下文、历史细节与人格一致性。

### 设计动机与 OS 类比

论文明确对标操作系统的段页式内存管理（如 Multics）：逻辑段（主题）+ 物理页（对话页），用热度（访问频率、工作集规模、时间局部性）做驱逐与晋升，对应 OS 中的 working-set / LRU 思想，从而在「有限容量」下保留高价值记忆并控制碎片与噪声。

## 关键结果

**GVD（表 1）**

在 GPT-4o-mini 上，MemoryOS 达到 Acc. 93.3 / Corr. 91.2 / Cohe. 92.3，相对最强基线 A-Mem 分别提升约 3.2% / 5.4% / 1.0%。在 Qwen2.5-7B 上同样全面领先（91.8 / 82.3 / 90.5）。

**LoCoMo（表 2，GPT-4o-mini）**

| 类别 | Ours F1 | 相对改进（相对最强可对比基线） |
|------|---------|--------------------------------|
| Single-hop | 35.27 | 显著高于 MemGPT / A-Mem* |
| Multi-hop | 41.15 | 强于多数基线 |
| Temporal | 20.02 | 提升尤为突出（约 +118% 量级相对部分基线） |
| Open-domain | 48.62 | 最优 |
| 平均 | — | 论文报告相对基线平均 **F1 +49.11%，BLEU-1 +46.18%**；Avg. Rank 在 F1 与 BLEU-1 上均为 1.0 |

在 Qwen2.5-3B 上同样取得 Rank 1，单跳与开放域提升更大，说明框架对较弱骨干也有效。

**效率（表 3，LoCoMo）**

- MemoryOS：约 3,874 tokens，平均 4.9 次 LLM 调用，Avg. F1 36.23。
- 对比：MemGPT 约 16,977 tokens / 4.3 calls；A-Mem* 约 2,712 tokens 但 13.0 calls。即在显著更高 F1 下，调用次数远低于 A-Mem*，token 远低于 MemGPT。

**消融（图 2）**

去掉整套 MemoryOS 性能断崖；在 MemoryOS 内部，**MTM 贡献最大**，其次 LPM，对话链（Chain）相对最小但仍有正向作用。

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261216191248218.png)

<!-- 待上图：图 2 GVD 与 LoCoMo（F1）上的消融（-MTM / -LPM / -Chain / -MemoryOS，PDF 第 7 页） -->

**超参 k（图 3）**

MTM 检索页数 $k$ 从 5→40：性能先升后趋于饱和或略降，过大引入噪声；论文取 $k=10$ 作为性能与开销折中。

**案例（图 4）**

无 MemoryOS 时模型无法回忆数周前湿地公园、松鼠、跑步等细节，且无法在用户想吃汉堡时提醒「别忘了你想瘦下来」；有 MemoryOS 时可跨时段召回细节并做人格一致的主动提醒。

## 深度分析

**论证结构是否成立**

- 问题诊断清晰：固定窗口 + 单维度记忆方案 → 事实不一致与人格漂移。
- 方法与问题对齐：分层解决「容量与时效」，段页解决「主题一致性与细粒度召回」，热度解决「有限容量下的优先级」，LPM 解决「人格与事实持久化」。
- 实验设计覆盖「较易」的 GVD 与「很难」的 LoCoMo，并拆分问题类型，Temporal 上的大幅提升与「时间衰减 + 段页主题保持」的设计意图一致。
- 消融与效率表支撑了「不是堆更多 token / 更多调用就能赢」，而是结构与更新策略的收益。

**相对现有路线的位置**

- 相对 MemoryBank：不只做遗忘曲线与向量检索，而是显式主题段 + 页 + 热度晋升到人格层。
- 相对 MemGPT：不是扁平 FIFO 外存，而是主题对齐的段页与热度，减轻长对话中的主题混杂。
- 相对 A-Mem：避免重型多步建图与高调用次数，用更轻量的段归属与两阶段检索换取更高 F1 与更少 LLM 调用。
- 相对 TiM：保留原始对话页而非仅存「想法」，更利于事实与时间类问题。

**可复用的工程要点**

1. STM 用短队列 + 对话链（语义连续才接链）比纯滑动窗口更稳。
2. MTM 的「语义 + 关键词 Jaccard」归属阈值 $\theta$ 与 top-m / top-k 两阶段检索是可直接移植的模式。
3. 热度三维（visit / interaction length / recency）比单一遗忘曲线更贴近对话「工作集」。
4. LPM 把「静态画像 / 动态事实库 / 特质向量」分开，并在晋升时重置 interaction 计数，是控制人格层膨胀的实用技巧。
5. 效率上优先减少 LLM 调用次数（建链、摘要、特质抽取都要计成本）。

**证据边界**

- 主结论建立在自动指标（F1/BLEU、DeepSeek-R1 打分）与有限基线复现上；A-Mem 原文与 A-Mem* 差距提示实现细节敏感。
- 热度系数、$\tau$、$\theta$、$k$ 等多为固定设定，泛化到其他对话分布或非英文场景需再验证。
- 人格特质的 90 维构建依赖外部设定（Li et al., 2025），抽取质量未做独立人评。

## 局限

1. 论文未提供大规模真实用户多会话的人机评估或长期在线 A/B，主要依赖合成/基准对话。
2. 段归属与摘要均依赖 LLM，存在错误累积与主题漂移风险；消融显示 MTM 关键，但也意味着 MTM 质量是单点风险。
3. 热度公式中时间常数与系数未做系统敏感性分析；LPM 容量固定 FIFO 可能丢掉低频但关键的事实。
4. 与更新的检索增强生成（工具调用、外部知识库、多模态记忆）的结合未展开。
5. 安全与隐私：长期存储用户特质与对话页，部署时需考虑遗忘权、加密与访问控制（论文未讨论）。

## 我的笔记

- **值得保留的原因**：把 OS 内存管理讲成一套可实现的 Agent 记忆「内核」（存储/更新/检索/生成四模块 + 三级层次），比「再加一个向量库」或「再做一个笔记图」更完整，且在 LoCoMo 这种压测设定上有明确数字优势和调用效率优势。
- **落地时优先做的最小闭环**：STM 队列 + 对话链 → FIFO 进 MTM 段 → 两阶段检索 → 简单 LPM（事实队列 + 若干特质字段）；热度与人格 90 维可第二阶段再上。
- **复现注意**：A-Mem* 与原文差距大，复现时需统一骨干、检索库与调用预算；报告时同时给 token 与 LLM call。
- **后续问题**：
  1. 段边界错误时如何在线修正（合并/拆分段）？
  2. 热度是否可学习或按任务类型自适应？
  3. 多用户 / 多 Agent 共享记忆时的隔离与共享策略？
  4. 与 tool-use / 长期规划记忆（目标、承诺、待办）如何统一调度？

### 相关笔记

- [[wiki/sources/2026-12/Tangram_Accelerating_Serverless_LLM_Loading_through_GPU_Memory_Reuse_and_Affinity]]：管的是模型参数在 GPU 上的驻留与亲和，与本题「对话记忆的层次与热度」构成 Agent 侧「记什么」与服务侧「模型如何快速就绪」的对照。

## 引用

```bibtex
@article{Kang2025MemoryOS,
  title   = {Memory {OS} of {AI} Agent},
  author  = {Kang, Jiazheng and Ji, Mingming and Zhao, Zhe and Bai, Ting},
  journal = {arXiv preprint arXiv:2506.06326},
  year    = {2025},
  url     = {https://arxiv.org/abs/2506.06326}
}
```

- arXiv: https://arxiv.org/abs/2506.06326
- PDF: https://arxiv.org/pdf/2506.06326
- Code: https://github.com/BAI-LAB/MemoryOS
