---
title: "ServerlessLLM: Low-Latency Serverless Inference for Large Language Models"
alias: "ServerlessLLM：面向大语言模型的低延迟无服务器推理"
paper_id: arxiv:2401.14351
arxiv: 2401.14351
authors: [Yao Fu, Leyang Xue, Yeqi Huang, Andrei-Octavian Brabete, Dmitrii Ustiugov, Yuvraj Patel, Luo Mai]
institution: University of Edinburgh；NTU Singapore
venue: MLSys 2024
year: 2024
paper_type: system
paper_url: https://arxiv.org/pdf/2401.14351v2
code: https://github.com/ServerlessLLM/ServerlessLLM
created: 2026-12-16
updated: 2026-12-16
read_month: "2026-12"
month_status: "done"
tags: [papers/ai, papers/llm-serving, papers/serverless-computing, papers/system]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> ServerlessLLM 是一个面向大语言模型（LLM）的低延迟 serverless 推理系统，它把 GPU 服务器上「容量大、带宽高但被闲置」的多层级本地存储（DRAM/SSD）用作本地 checkpoint 存储，配合加载优化 checkpoint 格式与多层级加载流水线、LLM 推理的 live migration、以及启动时间感知的模型调度，把模型冷启动压到亚秒级：checkpoint 加载比 PyTorch 快 3.6–8.2×（比 Safetensors 快 3.6–4.7×），端到端相对 KServe / Ray Serve 等 SOTA serverless 系统把延迟降低 10–200×（图 6、图 10、图 11）。

## 原文摘要（译）

本文提出 ServerlessLLM，一个为支持大语言模型低延迟 serverless 推理而设计的分布式系统。通过利用推理服务器上可观的近 GPU 存储与内存容量，ServerlessLLM 实现了高效的本地 checkpoint 存储，从而最小化远程 checkpoint 下载的需求，并保证高效的 checkpoint 加载。ServerlessLLM 的设计包含三项核心贡献：（i）快速多层级 checkpoint 加载，引入一种新的加载优化 checkpoint 格式与多层级加载系统，充分利用 GPU 服务器复杂存储层级的带宽；（ii）高效的 LLM 推理 live migration，使新启动的推理能够利用本地 checkpoint 存储，同时把用户中断降到最低；（iii）启动时间优化的模型调度，评估各服务器上 checkpoint 的局部性状态，把模型调度到能最小化推理启动时间的服务器上。

综合的评估（包括微基准与真实场景）表明，ServerlessLLM 在各种 LLM 推理工作负载下显著优于最先进的 serverless 系统，将延迟降低 10–200×。

## 研究问题

Serverless 推理（Amazon SageMaker、Azure、KServe、HuggingFace 等）让开发者上传 LLM checkpoint、按请求时长付费，避免昂贵的长期 GPU 预留，对负载突发、难以预测的 LLM 应用很有吸引力。但它带来严重的延迟开销，主因是**冷启动**：Azure Trace 显示，在 5 分钟 keep-alive 窗口内，超过 40% 的函数冷启动率超过 25%，约 25% 的函数冷启动率超过 60%（第 2.3 节）；Bloomberg 等厂商也公开承认初始化 SOTA LLM 常达数十秒。

冷启动之所以对 LLM 格外严重，有两个直接原因：

1. **checkpoint 体积大，下载慢**。LLM checkpoint 动辄几百 GB（Grok-1 超 600 GB、DBRX 250 GB、Mixtral-8x22B 约 280 GB，均为 float16 口径）。即使本地有 5 GB/s 的快速网络，从 S3/blob 拉取 130 GB 的 LLaMA-2-70B 也至少要 26 秒（第 2.3 节）。
2. **加载本身耗时长**。即便 checkpoint 已在本机 NVMe SSD 上，加载仍要经历模型初始化、GPU 内存分配、张量创建与数据拷贝，通常耗时数十秒：PyTorch 把 OPT-30B 装入 4 张 GPU 需 34 秒，把 LLaMA-2-70B 装入 8 张 GPU 需 84 秒——远超单 token 生成通常不到 100 ms 的量级（第 2.3 节）。

现有方案各有缺口（第 2.4 节）：**超额订阅 GPU**（如 AWS Serverless Inference 维持预热实例，即 keep-alive 一类策略）对小模型有效，但 LLM 需要的 GPU 资源太贵，无法常态预热；**主机内存缓存**（如 FaasSwap、Direct-Host-Access 一类）只能容纳几 GB 的小模型，几百 GB 的 LLM 会频繁缓存未命中；**额外部署存储服务器**即便走 100 Gbps NIC，模型下载仍可超 20 秒，且网络优化型缓存服务器成本可高达 100% 溢价（用 $16.3/h 的 cache.c7gn.16xlarge 支撑 70B 模型，与一台 8-GPU g5.48xlarge 同价）。

论文的出发点是一个简单观察：GPU 推理服务器本身就有庞大且未充分利用的存储层级——一台 8-GPU 服务器可支撑 4 TB 主存、64 TB NVMe SSD、192 TB SATA SSD；PCIe 5.0 下主机内存到 GPU 的聚合带宽可达 512 GB/s，NVMe RAID 0 到主存约 60 GB/s（第 3.1 节）。与其花钱加存储服务器，不如把服务器内这些闲置容量和带宽拿来做本地 checkpoint 存储。于是核心问题变成：**如何在复杂的多层级存储上最快地加载 checkpoint、如何在保持局部性时不打断正在跑的推理、以及如何在整个集群里选对服务器来最小化启动时间。**

## 核心贡献

1. **快速多层级 checkpoint 加载**：提出加载优化 checkpoint 格式（按 GPU 分区、顺序 chunk 读取 + 张量索引文件实现直接内存寻址），以及一个多层级加载子系统（chunk 内存池、直接 IO + pinned memory 的免拷贝数据通路、多阶段加载流水线），最大化 GPU 服务器存储带宽利用率（第 4 节）。
2. **高效的 LLM 推理 live migration**：首次在 serverless 推理系统中实现 LLM live migration，以支撑局部性驱动的推理。源服务器只迁移 token（10–100s KB）而非大 KV-cache（1–10s GB），目标服务器用 token 快速重算 KV-cache，从而在让出局部性资源时几乎不打断用户（第 5 节）。
3. **启动时间优化的模型调度**：在控制器里集成加载时间估计器与迁移时间估计器，评估每台服务器上 checkpoint 的局部性状态，用动态规划选出让模型启动时间最小的服务器，并以可靠 KV 存储（etcd/ZooKeeper）维护状态、支持故障恢复（第 6 节）。

## 数据与任务定义

**实验环境（第 7.1 节）**

- 测试床（i）：1 台服务器，8× NVIDIA A5000、1 TB DDR4、2× EPYC 7453，2× PCIe 4.0 NVMe 4TB SSD（RAID 0）+ 2× SATA 3.0 4TB SSD（RAID 0），经 1 Gbps 网络连接部署 MinIO（S3 兼容对象存储）的存储服务器。
- 测试床（ii）：4 台服务器经 10 Gbps 以太网互联的 GPU 集群，每台 4× A40、512 GB DDR4、1× PCIe 4.0 NVMe 2TB SSD。

**模型与数据集**：OPT、LLaMA-2、Falcon 多种尺寸；集群评估中把 OPT-6.7B/13B/30B 各复制成 32/16/8 个实例当作不同模型。输入用 GSM8K 与 ShareGPT，截断到 2048 context，各随机采样 4K 样本构造混合负载。工作负载基于 Azure Serverless Trace，用 Gamma 分布生成突发请求（CV=8，沿用 AlpaServe 方法），再缩放到目标 RPS。主要指标是**模型启动延迟**（启用迁移/抢占时加上暂停延迟）。

| 基线 | 定位 | 说明 |
|---|---|---|
| PyTorch | 逐张量读取加载 | torch.load 读入主存再拷到 GPU |
| Safetensors | mmap 映射加载 | 依赖系统缓存，冷启动大量 page fault（LLaMA-2-7B 达 112K） |
| Serverless 调度器 | 随机选可用 GPU | 不做加载时间优化 |
| Shepherd\* | 局部性感知 + 抢占 | 用 ServerlessLLM 的加载估计选 GPU，但依赖抢占 |
| Ray Serve（2.7.0） | SOTA 分布式推理 | 扩展到 serverless 场景 |
| Ray Serve w/ Cache | Ray Serve + 本地 SSD 缓存 | LRU 策略，避免重复下载 |
| KServe（0.10.2） | SOTA K8s serverless 推理 | 八卡服务器模拟四节点 |

## 方法主线

### 设计直觉：为什么用本地存储而不是远程下载

论文的核心经济判断是（第 3.1 节）：本地存储复用成本低、可扩展（容量带宽随服务器数量线性增加）、长期可行（Grace-Hopper 每卡 1 TB 片上 DRAM + 900 GB/s C2C 链路）。远程下载的代价被反复量化：LLaMA-2-70B 从 S3 下载至少 26 秒（5 GB/s），经优化管线的本地存储服务器下载仍超 20 秒（100 Gbps NIC）。而把 checkpoint 放回本机 DRAM/SSD 后，剩下的瓶颈就是「如何读得快」——这正是加载优化格式和流水线要解决的。

<!-- 待上图：图 1 ServerlessLLM 系统总览（控制器 + 三块设计，PDF 第 3 页） -->

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261216210415076.png)

### 多层级 checkpoint 加载 + 加载优化格式（第 4 节）

训练期 checkpoint 是「写得多、读得少」，而 serverless 场景是「写一次、读多次」，因此值得转换格式。加载优化 checkpoint 有两个关键特性：**顺序 chunk 读取**——按 GPU 分区组织，文件只含参数二进制、剥离张量形状等元数据，便于大 chunk 连续读；**直接张量寻址**——张量索引文件把「张量名 → (GPU id, offset, size)」映射起来，张量按内存字长对齐，可直接算内存地址。加载与推理进程解耦：model manager 负责分配 GPU 内存、经加载子系统搬二进制数据，推理进程只初始化模型对象并为每个张量设数据指针（base + offset），最后同步。

多层级加载子系统叠加五层优化（图 7 的消融）：bulk 读取（1.2×，避免读小张量）、direct IO（2.1×，绕过内核 cache 与拷贝，替代 Safetensors 的 mmap）、多线程（2.3×，并发打 SSD 多通道）、pinned memory（1.4×，GPU DMA 免 CPU 拷贝）、流水线（1.5×，避免各层同步等待）。这保证「可预测」：direct IO 不依赖系统 cache，性能稳定，而 mmap 冷启动下大量 page fault 不可控。

### live migration（第 5 节）

局部性驱动的调度会碰上一个两难（图 3）：可用性调度无视局部性导致启动慢；纯局部性调度要么排队等（局部性模型正在被用），要么抢占造成长时间中断。论文用「live-migration 支撑的局部性调度」解耦二者：先把模型 A 预加载到空闲服务器、迁移其推理状态、无缝续跑，再在原来那台起模型 B。

实现上抓两个关键点：**迁移最小状态**——只迁 token（10–100s KB）不迁 KV-cache（1–10s GB），因为目标 GPU 重算 KV-cache 通常比网络传脏状态更快；**快速收敛**——重算 KV-cache 比等量生成新 token 快一个数量级（重算 1000 token 的 KV-cache ≈ 生成约 100 个新 token 的时间，据 [70]），于是多轮 token 迁移逐轮收敛。迁移过程（图 4）是多轮的：源服务器持续生成，目标服务器用中间 token 重算，gap 足够小后源停止并把全部 token 交回，router 更新路由表继续推理。对「推理完成」和「服务器故障」两类边界都做了专门处理（第 5.4 节）。

### 启动时间优化的调度（第 6 节）

调度器（controller）用两个估计器做服务器选择：**加载时间估计**按 $q + n/b$（排队时间 + 模型大小/带宽）计算，对 Remote-SSD 与 SSD-DRAM 路径采用顺序加载以降低带宽争用、让估计更准；**迁移时间估计**聚焦在模型 resume 时间（$a \times (t_{in} + t_{out}) + b$，秒级，远大于 token 传输的毫秒级），其中 $t_{out}$ 由推理时长 $d$ 与单 token 时间 $t$ 推得 $t_{out}=d/t$，避免频繁向服务器查询。最终用动态规划选迁移成本最低的服务器；状态写入可靠 KV 存储，支持调度器故障恢复与异步扩展（单机可处理每秒数千加载任务）。

## 关键结果

**微基准：checkpoint 加载（图 6a、图 7，第 7.2 节）**

- 在 RAID0-NVMe（12 GB/s）上、FP16 口径：最小模型 OPT-2.7B，ServerlessLLM 平均 0.5 s，比 PyTorch（3.0 s）快 6×、比 Safetensors（1.8 s）快 3.6×；最大模型 LLaMA-2-70B，ServerlessLLM 10.3 s，比 PyTorch（84.0 s）快 8.2×、比 Safetensors（48.0 s）快 4.7×。中间如 OPT-30B：34.0 s（PyTorch）→ 18.5 s（Safetensors）→ 4.5 s（ServerlessLLM）。
- LoRA 适配器：对 LLaMA-70B 的 rank=32、1 GB 适配器，ServerlessLLM 加载 83.5 ms，比 Safetensors 的 370 ms 快 4.4×（第 7.2 节）。
- 带宽利用率（图 6b）：ServerlessLLM 在从 MinIO 到 RAID0-NVMe 的所有介质上归一化吞吐约 1.00（饱和）；PyTorch/Safetensors 在快速介质上明显退化（RAID0-NVMe 上仅 0.27 / 0.32），说明既有加载器不适应更快的新存储。

**调度器（图 8、图 9，第 7.3 节）**

- GSM8K RPS=1.4 时，ServerlessLLM 的 P99 延迟比 Shepherd\* 与 Serverless 调度器分别低 1.27× 和 1.95×（共 925 个请求，9 次抢占 vs 53 次迁移）；ShareGPT RPS=0.8 时 Shepherd\* 因抢占导致 P99 高出 2×（513 个请求中 114 次迁移 vs 40 次抢占）。
- 大模型（图 9）：OPT-30B ShareGPT 下模型 66 GB、主存只放得下两个模型，ServerlessLLM 仍比 Serverless 与 Shepherd\* 分别低 35% 和 45% 的 P99。
- 估计器精度：GPU 加载误差 ≤5 ms、SSD 误差 ≤40 ms；但迁移时 GPU 状态清理（`torch.cuda.empty_cache()`）会导致估计低估，平均 25.78 ms、最大 623 ms（119 次迁移中出现 1 次）。

**端到端（图 10、图 11、图 12，第 7.4 节）**

- OPT-6.7B GSM8K：ServerlessLLM 平均 0.8 s 启动，Ray Serve 12.1 s、Ray Serve w/ Cache 8.2 s，改善超 10×；即便给 Ray Serve 换上 100 Gbps 网络降到 3.8 s，仍比 ServerlessLLM 慢 4.7×。
- OPT-30B GSM8K：ServerlessLLM 7.5 s vs Ray Serve 213 s、Ray Serve w/ Cache 199.2 s，即 28×；ServerlessLLM 能在 300 s 超时内满足 89% 请求，而 Ray Serve w/ Cache 仅 26%。
- ShareGPT（推理时长约为 GSM8K 的 3.7×）：6.7B/13B 上 ServerlessLLM 平均 0.8 s/1.6 s，而 Ray Serve 达 182.2 s；OPT-30B 受 GPU 资源上限约束升到 89.9 s，但仍好于 Ray Serve w/ Cache 的 261.8 s。
- RPS 扫描（图 11）：ShareGPT 下 ServerlessLLM 在 RPS 0.2–1.1 区间相对 Ray Serve 系列最高快 212×——这是「10–200×」上限的来源。
- 资源效率（图 12）：每节点仅 1 张 GPU 时 ServerlessLLM 就有 4 s 延迟，而 Ray Serve w/ Cache 需至少 4 张 GPU 才能到 12 s；模型数增多时差距进一步拉大。
- KServe：OPT-6.7B 首 token 延迟 128 s（其中 114 s 花在 1 Gbps 网络下载 checkpoint），增强后降到 28 s，仍远高于 ServerlessLLM 的亚秒级。

## 深度分析

### 与相关系统的定位

这篇论文解决的是 serverless LLM 里被忽略的「模型就绪」问题，与既有的吞吐/延迟优化是互补而非竞争：vLLM（PagedAttention）、Orca（continuous batching）、SplitWise（phase splitting）、AlpaServe（model parallelism）都在优化「已加载模型」的推理效率，ServerlessLLM 补的是「模型还没进来」这一段。相对同赛道：Safetensors 用 mmap 加速加载但冷启动 page fault 多、且不适应快速 SSD；HuggingFace Accelerate 只是加载入口而非存储调度；DeepSpeed-inference 与 FlexGen 用存储 offload 缓解显存不足，但并不针对多模型复用的冷启动；ClockWork / Shepherd 做 locality-aware 调度，但前者依赖精确的推理时长预测、后者靠抢占，都不适配「交互式、时长不可预测」的 LLM。论文对 KServe / Ray Serve 的比较最有说服力——它直接把问题定位在「下载 + 加载」这两段，并逐段量化了收益。

### 动机—方法链条是否成立

链条是扎实的：冷启动被 Azure Trace 证明是高频事件 → 大头在下载与加载 → 下载可通过本地存储消除 → 剩下的加载用格式 + 流水线优化 → 局部性引入排队/抢占，用 live migration 解耦 → 集群级选择用估计器 + 动态规划。每一步都有对应的实验（图 6 到图 12）支撑。最漂亮的论证是「为什么不在 GPU 里缓存」（Tangram 的路子）与「为什么不在 DRAM 里缓存」的边界：本文明确说主存缓存对小模型够用、对几百 GB 的 LLM 会频繁 miss（第 2.4 节、第 7.4 节），所以把重心放在「把本地多层级存储读得又快又可预测」。

### 可复用的工程要点

最可迁移的是三件事：一是「加载优化 checkpoint 格式」——把训练期「写多读少」的格式转换成「写一次读多次」的按分区、无元数据、可寻址格式，思路和 Tangram 的张量指纹复用互补（Tangram 走 GPU 内参数驻留，ServerlessLLM 走存储层级加载）；二是 direct IO + pinned memory 替代 mmap，换取「可预测」的性能，这对做低延迟系统的普适性强；三是「迁移 token 而非 KV-cache + 目标端重算」的代价模型，可复用到任何需要让出 GPU 的调度场景。

### 证据边界

需要清醒的是：端到端的「10–200×」是在「1 Gbps 网络 + 相对小的集群（4 节点） + 模型落在 SSD/远端」这一对下载极为不利的设定下测得的，Ray Serve 基线把下载时间按独占 10 Gbps 网络乐观估计，仍慢一个量级，这固然说明下载确实是瓶颈，但「200×」的上限来自 ShareGPT 高 RPS 下 Ray Serve 因资源短缺而雪崩（图 11b），并非单纯的加载速度对比。此外，checkpoint 放置（placement）被明确排除在本文之外，集群越大、放置越不优，ServerlessLLM 的相对优势与绝对延迟都会受影响；估计器的低估（最大 623 ms）在真实生产里可能被放大。

## 局限

论文自述的局限：

1. 资源公平性：当前对所有模型同等对待、I/O 路径采用顺序加载，并发加载 + 公平保证留作未来工作。
2. checkpoint 放置是独立问题，本文未处理；分布式调度的横向扩展也「预留给未来」。
3. 估计器精度受 CUDA 驱动调用的不稳定性影响（GPU 状态清理导致平均 25.78 ms 低估）。

笔记补充的批判（非论文原文）：

4. **绝对性能依赖极端网络假设**：KServe 的 128 s 首 token 里有 114 s 来自 1 Gbps 下载，这是一个对生产（通常有更快的对象存储/镜像加速）偏保守的设定；「10–200×」部分来自对比基线的资源雪崩而非纯加载收益。
5. **未测多租户安全隔离**：本地 checkpoint 池在多模型、多租户下如何防止侧信道或越权读取，论文未讨论（与 Tangram 共享同一盲点）。
6. **迁移与调度是单模型粒度**：LoRA 只是作为加载对象测了一下，多个 LoRA/量化/自适应模型的驻留与迁移策略没有展开。
7. **无端到端吞吐/SLO 对照**：主要报告启动延迟，缺少「给定 SLO 下能撑多高 RPS」这类与成本直接挂钩的指标，资源节省的推论（图 12）据此偏间接。

## 我的笔记

### 可复用的设计模式

- **本地多层级存储当 checkpoint 缓存**：把「未充分利用的 DRAM/SSD 容量 + PCIe/NVMe 带宽」变成冷启动加速器，代价模型就是「容量 + 带宽 + 局部性」，比额外部署存储服务器便宜一个量级。
- **加载优化格式 = 按分区 + 剥元数据 + 张量索引 + 字长对齐**：读路径只做顺序大 chunk 读和地址计算，避免逐张量反序列化。
- **direct IO + pinned memory > mmap**：可预测性优先于峰值吞吐，尤其针对冷启动这种对 tail 敏感的场景。
- **迁移最小状态 + 目标端重算**：迁 token 不迁 KV-cache，重算比等量生成快一个数量级——这是「让出资源」类系统的通用技巧。
- **调度闭环**：加载/迁移时间估计 → 选服务器 → 监控反馈修正估计 → 写可靠 KV 存储，形成可恢复、可扩展的控制面。

### 复现最小检查清单

- 把 checkpoint 转成加载优化格式（分区 + 张量索引），先量「同尺寸不同模型」加载时间是否只与体积相关。
- 加载路径依次叠 bulk / direct IO / 多线程 / pinned / 流水线，逐层测吞吐贡献（图 7 的消融模板）。
- 实现迁移最小集：源迁 token → 目标重算 KV-cache → 多轮收敛 → router 改路由表；处理「推理完成」与「源/目标故障」两条边界。
- 调度器先做 $q + n/b$ 加载估计与 $a(t_{in}+t_{out})+b$ 迁移估计，再上动态规划选服务器。
- 用 Azure Trace + Gamma(CV=8) 复现突发负载，报告启动延迟（而非只看吞吐）。

### 后续值得追问的问题

- 把 checkpoint 放置纳入联合优化后，「本地存储 + 加载优化」的收益还剩多少？放置差会不会吃掉格式优化的红利？
- 估计器低估（最大 623 ms）在更大集群、更高并发下如何放大，是否需要显式的安全余量？
- 与 GPU 内参数驻留（Tangram 路线）叠加后，两级缓存（GPU 内 → 本地存储 → 远端）的驱逐与迁移策略如何统一？
- live migration 在 prefix cache / 多 LoRA / 量化权重下是否仍成立？重算 KV-cache 的代价模型要不要重标定？

### 相关笔记

- [[wiki/sources/2026-12/Tangram_Accelerating_Serverless_LLM_Loading_through_GPU_Memory_Reuse_and_Affinity]]：Tangram 在 GPU 内做张量级参数驻留与复用，ServerlessLLM 在存储层级做快速加载——二者分别回答「模型已经在 GPU 里怎么留住」与「模型不在 GPU 里怎么最快搬进来」，可以视为同一冷启动问题的相邻两层。
- [[wiki/concepts/serverless-llm]]：本笔记与上述 Tangram 同属的 serverless LLM 冷启动概念页。

## 引用

```bibtex
@inproceedings{fu2024serverlessllm,
  title     = {ServerlessLLM: Low-Latency Serverless Inference for Large Language Models},
  author    = {Fu, Yao and Xue, Leyang and Huang, Yeqi and Brabete, Andrei-Octavian and Ustiugov, Dmitrii and Patel, Yuvraj and Mai, Luo},
  booktitle = {Proceedings of the 7th Annual Conference on Machine Learning and Systems (MLSys)},
  year      = {2024},
  url       = {https://arxiv.org/abs/2401.14351}
}
```

- 论文页面：https://arxiv.org/abs/2401.14351
- PDF：https://arxiv.org/pdf/2401.14351v2
- Code：https://github.com/ServerlessLLM/ServerlessLLM
