---
title: "Tangram: Accelerating Serverless LLM Loading through GPU Memory Reuse and Affinity"
alias: "Tangram：通过 GPU 内存复用与亲和性加速 Serverless LLM 加载"
paper_id: arxiv:2512.01357
arxiv: 2512.01357
authors: [Wenbin Zhu, Zhaoyan Shen, Zili Shao, Hongjun Dai, Feng Chen]
institution: 山东大学；香港中文大学；Indiana University Bloomington
venue: arXiv preprint（cs.DC）
year: 2025
paper_type: system
paper_url: https://arxiv.org/pdf/2512.01357v1
created: 2026-12-16
updated: 2026-12-16
read_month: "2026-12"
month_status: "done"
tags: [papers/ai, papers/llm-serving, papers/serverless-computing]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> Tangram 通过张量级 GPU 参数驻留与统一内存池、按需 KV 分配和亲和调度，把 Serverless LLM 冷启动中随模型规模线性恶化的 Load 阶段压下去，最高约 6.2× 加速加载、TTFT 降低约 23%–55%。

## 原文摘要（译）

Serverless 大语言模型（LLM）通过 GPU 资源共享实现「按需付费」定价，已成为部署 AI 服务的经济方案。然而冷启动延迟——尤其是模型加载阶段——已成为关键性能瓶颈：该阶段随模型规模近似线性增长，严重制约大规模 LLM 服务的实际部署。

本文提出 Tangram，一种通过高效 GPU 内存复用加速 Serverless LLM 加载的新系统。Tangram 利用空闲 GPU 内存保留模型参数，显著降低模型传输时间与冷启动延迟。其设计包含三个关键组件：统一 GPU 内存池（支持跨模型的张量级参数共享）、按需 KV cache 分配（实现动态内存管理），以及 GPU 亲和感知调度（最大化资源利用率）。这些技术共同应对 Serverless LLM 平台中内存利用低效与冷启动问题。作者实现了完整原型，实验表明 Tangram 相对先进方法可实现最高约 6.2× 的加载加速，并将冷启动阶段的 Time-To-First-Token（TTFT）降低 23%–55%。

## 研究问题

Serverless LLM（如 Vertex AI、Bedrock、PAI-EAS 等）通过多租户共享 GPU 降低成本，但每次模型切换会经历 Init → Load → Profile → Prefill，其中 **Load（把参数搬进 GPU）随模型规模近似线性增长**。在 Init/Profile 被 CRIU、离线 materialization 等技术优化后，Load 成为 TTFT 的主要瓶颈（文中对 GPT-20B，Load 可占 TTFT 的约 72%）。

现有平台默认假设：一旦模型实例被调度到某 GPU，就在其服务生命周期内独占该 GPU 内存；剩余空间被预留给 KV cache。实际 KV 需求随序列长度与 batch 剧烈变化，导致大量预留内存闲置；实例结束后参数被全部丢弃，即使后续很快再次请求同一模型也无法复用。

核心问题：如何在不破坏 GPU 内核合并访问与现有推理引擎的前提下，把空闲 GPU 内存变成可跨模型复用的参数缓存，并配合调度与 KV 管理，系统性地降低冷启动 Load 延迟。

## 核心贡献

1. **资源模型转变**：把 Serverless LLM 从「单模型独占 GPU」转为「多模型共享 GPU 内存」，在张量（tensor）粒度保留与复用参数，而非整模加载/释放。

2. **统一 GPU 内存池 + 张量级指纹映射**：在 worker 侧维护 Reuse Store，支持跨模型张量查找、分配与驱逐。

3. **分配/整理问题形式化**：将张量分配与碎片整理建模为 Multi-Choice Multi-Dimensional Knapsack Problem（MCMDKP），并用两阶段启发式（最小代价驱逐 + Partitioned-Gain Packing）在可接受时间内做决策。

4. **按需 KV cache（ODKV）**：与 ElasticKV / E-Attention 结合，运行时按实际需要从统一池分配 KV 块，避免为最坏情况预留大块内存，从而腾出更多可复用参数空间。

5. **GPU 亲和感知调度**：根据各 GPU 上已驻留的可复用张量估计加载时间，将请求调度到「期望加载代价最低」的 GPU。

## 数据与任务定义

**实验环境**

- 单节点：NVIDIA L40（45 GB）、224-core Xeon Platinum 8480+、1 TB 内存等。
- 多 GPU 扩展：8× RTX 4090（各 24 GB），Ray 分布式（1 controller + 8 workers）。
- 软件栈：Python 3.10、CUDA 12.3、PyTorch 2.5.0、Ray 2.10.0；原型基于 SLLM + vLLM。

**模型分布（贴近多模型服务平台）**

- 约 30%：1–3B；60%：4–13B；10%：14–30B。覆盖 OPT、LLaMA、Qwen、Yi、GPT 等。

**工作负载**

- 基于 Azure serverless trace，结合模型列表生成请求；到达过程用 Gamma 分布，通过调整 CV 与连续请求比例构造不同局部性：
  - L1：CV=0.25，无连续请求（局部性最差）
  - L2：CV=0.5
  - L3：CV=1（原始）
  - L4：CV=2（局部性更好）
- 输入数据：ShareGPT、GSM8K、Alpaca、HumanEval。

**对比基线**

- **SLLM**：CPU 侧模型缓存 + 分块并行加载。
- **SLLM-C**：SLLM + CRIU 检查点，压缩 Init。
- **SLLM-CM**：SLLM-C + Medusa 式离线 Profile，消除 Profile 延迟。

实验假设 CPU 内存充足，缺失张量均从 CPU 缓存加载，以隔离 GPU 加载效果。

**主要指标**

- TTFT 及分阶段分解（Init / Load / Profile / Prefill）
- 加载加速比
- 解码吞吐（token/s）
- 多 GPU 场景下的尾延迟

## 方法主线

### 机制流程

<!-- 待上图：图 5 Tangram 架构（Controller 侧亲和调度；Worker 侧 Reuse Store + Unified Memory Pool，PDF 第 4 页） -->

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261217132032200.png)

Tangram 围绕三个目标展开：

1. **尽量少搬参数**：利用时间局部性，在合适粒度保留可复用张量。
2. **高效管内存**：优先保留高价值参数、控制碎片、支持按需 KV。
3. **利用 GPU 亲和**：把请求派到「已有相关张量最多 / 期望加载最快」的 GPU。

**（1）张量级复用与加载（第 3.1 节）**

- 粒度选择：整模太粗，页级太细且破坏 coalesced access、管理开销大。**张量**是 LLM 计算与调度的基本单位，保持张量连续即可兼容现有内核，粒度也适中。
- 每个 worker 的 Reuse Store 为每个 GPU 维护：**Unified Memory Pool**（可复用区域链）与 **Tensor Mapping**（张量指纹 → GPU 地址的哈希表）。
- 模型切换时：先查映射表；命中则直接复用；未命中则从池中分配并从 CPU Model Cache / 持久存储加载；空间不足时按策略驱逐「非活跃但驻留」模型的张量；完成后回写映射并交给推理引擎。

**（2）可复用内存管理（第 3.2 节）**

- 池内按物理布局串联 region（空闲或已分配）。best-fit + LRU 驱逐易产生大量小碎片，总空闲够但装不下连续张量。
- 建模为 **MCMDKP**：决策对新张量分配、对旧张量驱逐或移动合并，目标最小化驱逐代价 + 合并代价（式 1）。
- 驱逐代价（式 2）考虑：所属模型的 miss 概率、张量大小、加载带宽、模型延迟敏感度 $\alpha$（用户注册时可设，默认 1）。
- **两阶段启发式**：
  - Stage 1：最小代价驱逐，使空闲总量够装新张量。
  - Stage 2：Partitioned-Gain Packing（图 6），在尽量少移动的前提下把空闲区整理到能容纳新张量。

<!-- 待上图：图 6 Partitioned-Gain Packing 示意（PDF 第 6 页） -->

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261217132106080.png)

**（3）按需 KV Cache 分配（第 3.3 节）**

传统做法在 Profile 后按最大可能预留 KV，挤占可复用参数空间。Tangram 将 KV 块也纳入统一池，结合 ElasticKV 与 E-Attention，在 decode 过程中按实际需要动态分配，使更多内存可用于参数驻留；batch 变大时优势更明显。

<!-- 待上图：图 7 On-demand KV cache 与统一池协作（PDF 第 7 页） -->

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261217132127272.png)

**（4）GPU 亲和感知调度（第 3.4 节）**

Controller 从各 worker 的 Reuse Store 获取实时可复用张量规模，估计在各 GPU 上的加载时间，选择期望加载代价最低的 GPU，从而把亲和性转化为端到端 TTFT 收益。

## 关键结果

**总体 TTFT（图 8 等）**

- SLLM-C / SLLM-CM 显著压低 Init 与 Profile 后，**Load 成为主导**（大模型上可达 TTFT 的约 72%）。
- Tangram 通过参数复用：**加载最高约 1.8×–6.2× 加速**，整体 TTFT 相对先进方法约 **降低 14%–60%**（摘要区间 23%–55%，正文在不同设定下给出更宽范围）。

**吞吐（表 1）**

- 各基线共享同一推理引擎，吞吐接近。
- Tangram 的 ODKV 带来的解码吞吐损失 **小于 3.2%**，可忽略。

**分解（图 9）**

- 仅「+Reuse」（在 SLLM 上加 Reuse Store）：batch=1 时加载约 **2.3×–7.6×** 加速；但若仍预分配大 KV，大模型（如 GPT-20B）可能装不全，部分张量反复从 CPU 加载。
- 「+ODKV」进一步释放空间：相对「+Reuse」再 **1.16×–2.6×**，相对 SLLM 约 **1.9×–4×**；batch 增大时更稳。

**策略与敏感性**

- 加载策略对比（图 10）：张量级复用 + 代价感知分配优于粗粒度或朴素策略。
- 局部性（L1–L4）与模型池容量：局部性越高、池越大，复用收益越大；最差局部性下仍有收益。
- 多 GPU（图 13）：亲和调度降低 99 分位尾延迟，扩展性良好。

**结论性数字（与摘要一致）**

- 加载：最高约 **6.2×** 更快。
- 冷启动 TTFT：约 **23%–55%** 降低（相对 SOTA）。
- 解码吞吐开销：很小（小于 3.2%）。

## 深度分析

**问题—方法对齐是否扎实**

- 动机实验把 Init/Profile 优化后仍突出 Load 的线性扩展，论证「下一刀该砍在参数传输」有说服力。
- 选择张量粒度是工程上的关键折中：比 model 细、比 page 粗，且保留连续性，避免大改 kernel——这是可落地性的核心。
- 把碎片与驱逐写成 MCMDKP 并给两阶段启发式，比单纯 LRU / best-fit 更贴合「既要腾空间又要少伤热点模型」的目标；$\alpha$ 暴露给用户也符合多租户差异化 SLA。
- ODKV 直接打在「预留 KV 浪费」这一痛点上，与统一池闭环，解释了为何大 batch 下增益更明显。
- 亲和调度把「内存里已有什么」反馈到 Controller，形成闭环，而不是只做本地缓存。

**与相关路线的位置**

- 相对 SLLM：从 CPU 缓存 + 并行 PCIe 进一步走到 **GPU 侧跨模型驻留**。
- 相对 CRIU / Medusa / Tidal：它们主要砍 Init/Profile/Prefill；Tangram 专注仍在恶化的 Load，可与之叠加（实验也以 SLLM-CM 为强基线）。
- 相对通用 GPU 共享（MPS / MIG）：面向的是「多模型参数级复用 + 推理引擎兼容」，而非仅算力切分。

**可复用工程要点**

1. 复用粒度优先选 **tensor**，并维护指纹 → 地址映射。
2. KV 不要按 worst-case 永久预留；与参数池统一管理、按需分配。
3. 驱逐代价应编码「再 miss 的代价 × 延迟敏感度」，而非纯 LRU。
4. 调度侧必须看见各 GPU 的可复用集合，否则本地缓存收益会被盲目调度抵消。
5. 报告时同时给 **加载加速、TTFT 分解、吞吐损失、局部性敏感性**，避免只报最佳 case。

**证据边界**

- 主结果在「CPU 内存充足、缺失张量从 CPU 加载」假设下隔离 GPU 效果；真实磁盘/网络冷路径可能不同。
- 工作负载由 Azure trace + 合成局部性控制生成，非完整生产多租户 trace 的全貌。
- 大模型（20B 级）在 24 GB 卡上的行为与 45 GB L40 不同，多 GPU 实验主要用 4090，外推需谨慎。
- 启发式求解 MCMDKP，最优性与最坏延迟未给出严格界。

## 局限

1. 未充分讨论多租户安全隔离：共享池上的张量驻留是否引入侧信道或越权读取风险。
2. 与量化、LoRA、专家混合（MoE）等「参数子集动态变化」场景的结合未展开。
3. 碎片整理与驱逐的最坏延迟、对在线请求尾延迟的影响仍可更系统量化。
4. 代码开源引用为 [37]，外部可复现性取决于仓库完整度与版本对齐。
5. 主要优化 Load；端到端 SLA 仍受调度队列、网络、存储带宽等影响。

## 我的笔记

- **值得保留的原因**：在 Serverless LLM 路线里，把「GPU 空闲内存当跨模型参数缓存」讲成完整系统（粒度、池、碎片、KV、调度），而不是再加一个 CPU 缓存层；数字与消融结构清楚，和 SLLM-CM 的叠加关系明确。
- **落地最小集**：Reuse Store（张量指纹表 + 统一池）→ 简单 miss 代价驱逐 → 按需 KV → 调度时带上「可复用字节数」。Partitioned-Gain 与完整 MCMDKP 可第二阶段再上。
- **后续问题**：
  1. 张量指纹在 LoRA / 量化权重下的失效与增量更新策略？
  2. 亲和调度与集群级自动扩缩容如何联合优化？
  3. 共享池下的租户隔离与审计如何做？
  4. 与前缀缓存（prefix cache）/ 多 LoRA 并发的统一内存规划？

### 相关笔记

- [[wiki/sources/2026-12/ServerlessLLM_Low-Latency_Serverless_Inference_for_Large_Language_Models]]：同一冷启动问题的相邻一层——ServerlessLLM 用本地存储层级把参数**更快搬进来**，Tangram 用 GPU 空闲显存把参数**留在里面**；两者可叠加为「远端 → 本地存储 → GPU 驻留」的两级缓存。
- [[wiki/sources/2026-12/Memory_OS_of_AI_Agent]]：MemoryOS 管的是对话记忆的层次与热度；Tangram 管的是模型参数在 GPU 上的驻留与亲和，二者分别对应 Agent 侧「记什么」与 Serving 侧「模型怎么快速就绪」。
- [[wiki/concepts/serverless-llm]]：本笔记所属概念的汇总页。

## 引用

```bibtex
@article{Zhu2025Tangram,
  title   = {Tangram: Accelerating Serverless {LLM} Loading through {GPU} Memory Reuse and Affinity},
  author  = {Zhu, Wenbin and Shen, Zhaoyan and Shao, Zili and Dai, Hongjun and Chen, Feng},
  journal = {arXiv preprint arXiv:2512.01357},
  year    = {2025},
  url     = {https://arxiv.org/abs/2512.01357}
}
```

- arXiv: https://arxiv.org/abs/2512.01357
- PDF: https://arxiv.org/pdf/2512.01357v1
