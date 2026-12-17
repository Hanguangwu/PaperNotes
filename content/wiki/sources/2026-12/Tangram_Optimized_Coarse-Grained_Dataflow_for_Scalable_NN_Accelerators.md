---
title: "Tangram: Optimized Coarse-Grained Dataflow for Scalable NN Accelerators"
alias: "Tangram：面向可扩展神经网络加速器的优化粗粒度数据流"
paper_id: doi:10.1145/3297858.3304014
doi: 10.1145/3297858.3304014
authors: [Mingyu Gao, Xuan Yang, Jing Pu, Mark Horowitz, Christos Kozyrakis]
institution: Stanford University；Google
venue: ASPLOS 2019
year: 2019
paper_type: method
paper_url: https://doi.org/10.1145/3297858.3304014
created: 2026-12-16
updated: 2026-12-16
read_month: "2026-12"
month_status: "done"
tags: [papers/computer-architecture, papers/dnn-accelerator, papers/dataflow, papers/pipelining]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> Tangram 在**相同的 tiled 硬件资源**上，用两套纯软件的数据流优化改造粗粒度并行：面向层内并行提出 buffer sharing dataflow（BSD），把各 tile 分散的 SRAM 汇成一个「理想化共享缓冲」，消除共享数据重复；面向层间流水提出 alternate layer loop ordering（ALLO），用更细粒度、更及时的中间 fmap 转发降低缓冲需求与流水填充/排空延迟，并把层间流水扩展到 GoogLeNet/ResNet/LSTM 等复杂 DAG。相对同样 tiled 的基线，平均性能提升 2.0×、能耗降低 45%（图 11），达到 6107.4 GOPS 与 439.8 GOPS/W，相当于两个工艺节点的能效收益。

## 原文摘要（译）

越来越庞大、越来越复杂的神经网络，使得扩展加速器的能力与效率成为关键。tiled 架构提供了一种直观的扩展方案，可同时支持神经网络中的两类粗粒度并行：层内并行（所有 tile 共同处理单个层）与层间流水（多层跨 tile 以流水方式执行）。

本文提出数据流优化，以解决 tiled 神经网络加速器现有并行数据流技术的不足。针对层内并行，我们开发了 buffer sharing dataflow，把分布式缓冲转化为理想化的共享缓冲，消除过度的数据重复与访存开销；针对层间流水，我们开发了 alternate layer loop ordering，以更细粒度、更及时的方式转发中间数据，降低缓冲需求与流水延迟。我们还使层间流水适用于具有复杂 DAG 结构的神经网络。这些优化将 tiled 神经网络加速器的性能提升 2×，并在多种神经网络上降低 45% 的能耗；优化效果还随网络规模与复杂度的增加而增强。

## 研究问题

深度、卷积与循环神经网络规模持续扩大：近年网络可多达数百层，单层数据可达数 MB（论文第 1 节）。单块（monolithic）引擎靠堆 PE（processing elements） 数扩展并不高效——小层无法填满大 PE 阵列、大数据多播（multicast）在长总线上延迟与能耗剧增、共享缓冲与 PE 距离越拉越远，且刚性互连无法支持层间流水（论文第 2.3 节）。于是业界转向 tiled 架构：每个 tile 是一个带小 2D PE 阵列与本地 SRAM 的 NN 引擎（如 Eyeriss），经 NoC （network-on-chip）互连。粗粒度并行成为决定可扩展性能的关键，但现有技术存在明显低效：

1. **层内并行导致数据重复（data duplication）**：无论 batch、fmap、output 还是 input 并行，表 1 显示四种方案中至少有一类数据（ifmap/ofmap/weight）被多个引擎共享、必须逐 tile 复制。例如把 64 kB 的共享数据在 16×16 个 tile 上复制，将浪费 16 MB 缓冲空间（论文第 2.4 节）。重复压缩了有效缓冲容量，破坏层内与跨层的复用机会，并显著放大芯片面积。

2. **层间流水面临缓冲压力与流水延迟**：直接转发中间 fmap 需要整份 fmap 驻留片上并双缓冲以支持相邻层并发读写，折算成数十到数百 MB 的 SRAM（表 2）；而切段（segment）切换时的填充/排空开销又使硬件利用率骤降。更早的层间流水工作（ISAAC、PipeLayer、ScaleDeep 等）都假设把整个网络映射到单芯片或整机，无法扩展到数百层的网络（论文第 2.4 节）。

3. **既有数据流技术的覆盖盲区**：Eyeriss 的 row-stationary 与 Yang 等人的 loop blocking 只优化**单引擎内部**的细粒度数据流；TPU 这类 systolic 阵列解决的是 PE 级空间映射；TETRIS 的 hybrid 划分、ScaleDeep 的写回/转发只给出粗粒度划分规则，未消除重复与流水延迟，且都只支持线性链式网络，无法处理 ResNet 残差、GoogLeNet inception、LSTM 门控这类复杂 DAG。

Tangram 的出发点因此是：**不换硬件，只换粗粒度数据流**，同时解决层内重复、层间缓冲/延迟与 DAG 三件事。

## 核心贡献

1. **Buffer Sharing Dataflow（BSD）**：通过「计算偏斜（skew）+ 数据轮转（rotation）」把各引擎的私有 SRAM 变成一个等价于「聚合容量、零重复」的理想共享缓冲，等价于最优 NUCA 缓存的行为（论文第 3.1 节）。

2. **Alternate Layer Loop Ordering（ALLO）**：让流水段内相邻层以交替的 ifmap/ofmap 循环顺序、匹配的 blocking 因子访问共享中间 fmap，把流水填充/排空延迟与缓冲需求各降低一个因子 $t$（论文第 3.2 节）。

3. **复杂 DAG 的层间流水**：提出 2D zig-zag 区域分配、segment 选择与 region 映射启发式，把层间流水从线性链推广到 GoogLeNet/ResNet/LSTM 等分叉、合并、门控结构，并给出训练场景的扩展路径（论文第 3.3、3.4 节）。

4. **编译器 + 设计空间搜索工具**：以 loop transformation 模型把 BSD/ALLO 静态可分析化，配动态规划 + beam search 的搜索工具与代码生成器（开源 nn_dataflow），在**不改变引擎内部工作方式**的前提下可重定向到不同引擎（论文第 4 节）。

## 数据与任务定义

- **工作负载（表 2）**：四个 ImageNet ILSVRC CNN（AlexNet、VGGNet、GoogLeNet、ResNet）+ 两个 MLP（-M/-L）+ 两个 LSTM（-M/-L）。fmap/weight 规模以 16-bit 定点、batch 64 统计：例如 VGGNet 最大层 fmap 392.0 MB / 全网 1841.7 MB；ResNet 有 155 个 CONV 层、全网 fmap 达 4318.5 MB；MLP/LSTM 以 FC 为主、规模由权重主导。默认 batch 64，另测 1～256。

- **仿真与模型（论文第 5 节）**：以 Eyeriss 为单引擎原型，28 nm、500 MHz；每个 16-bit MAC 按 0.004 mm² / 1 pJ 估算；用 McPAT 1.3 建模寄存器堆与 SRAM 面积功耗及总线特性；NoC 功耗按 0.61 pJ/bit/hop；性能模型已用 zsim + DRAMSim2 的 cycle 级访存 trace 校验。

- **硬件参数**：默认引擎为 8×8 PE 阵列、每 PE 64 B 寄存器堆、32 kB 共享 SRAM；整芯片 100 mm² 面积预算、16×16 引擎（共 16384 个 PE、8 MB 片上 SRAM）；4 条 LPDDR4-3200 通道，总 24 Gb、25.6 GBps。

- **指标**：性能 GOPS（同时反映 PE 利用率与片外访存影响）与能效 GOPS/W；并建模 SRAM→PE 的多播延迟。

- **基线**（同为 16384 PE、8 MB SRAM）：

| 系统 | 结构 | 数据流 |
|---|---|---|
| Monolithic（M） | 单 128×128 阵列 + 8 MB 高 bank 全局缓冲 | row-stationary + loop blocking，不支持模型 pinning |
| Baseline tiled（B） | 16×16 tile | TETRIS hybrid output/fmap 并行 + ScaleDeep 写回/转发 + 层间切段 |
| Tangram（T） | 16×16 tile（同硬件） | BSD + ALLO + DAG 流水 |

## 方法主线

### Tiled 背景与 Layer-Pipeline 的定位

粗粒度并行分为两种：层内并行（多引擎处理同一层，表 1 列出的 batch/fmap/output/input 四种划分）与层间流水（把网络 DAG 在空间上映射到引擎上，逐段执行）。Tangram 把「层间流水 + 层内并行」作为一个整体 LP（layer-pipeline）映射问题处理，用统一的 loop transformation 框架表示，使编译器能静态分析并运行时管理硬件（论文第 3 节）。这正是后来 Gemini 等框架沿用并改进的 LP 映射基线的雏形。

### Buffer Sharing Dataflow（BSD）

以 output 并行共享 ifmap 为例（图 5a）：每个引擎各取一份 ofmap 子集与对应权重，但同一组 ifmap 在所有引擎缓冲中被复制 $p_o$ 份。BSD 的做法是「计算偏斜 + 数据轮转」：先把各引擎的起始 ifmap 子集错开（engine 0 取 $I[:][0:3]$、engine 1 取 $I[:][3:6]$…），利用 ofmap 累加的交换律保证精度不变；每轮处理完后把共享数据在相邻引擎间轮转一圈，直至所有共享数据都流经并被每个引擎本地处理完（图 5b）。对 fmap/batch 并行的权重共享、以及 hybrid 的二维共享，轮转也相应在二维进行（图 6：先垂直轮转权重、再水平轮转 ifmap）。

BSD 可写成 loop transformation 模型（图 7）：设 $N$ 份数据被 $p$ 个引擎共享，每引擎缓冲存 $1/t$ 的共享数据，轮转总轮数 $r$ 由外层循环因子决定，则第 $x$ 个引擎在时刻 $T$ 的共享数据子集下标为

$$
i_0 = \left\lfloor \frac{T}{rp} \right\rfloor \times p + \left( x + T \bmod p \right) \bmod p,\quad 0 \le T < \left\lceil \frac{t}{p} \right\rceil \times r \times p
$$

其效果：ofmap 的片外抓取次数由 $t_i$ 次降为 $t_i/p_o$ 次（每次用 $p_o$ 倍多的 ifmap 更新）；跨层切换时，只要中间 fmap 能装进全部引擎缓冲之和，就可直接复用上一层的缓冲数据、省去片外写回与重读。作者强调 BSD 等价于「一个容量等于所有引擎缓冲之和、且零重复的大缓冲」，故达到最大片上复用；轮转发生在相邻引擎间，NoC 跳数最少（论文第 3.1 节）。

### Alternate Layer Loop Ordering（ALLO）

层间流水最痛的是：下一层必须等上一层产出**整份**中间 fmap，导致双缓冲占满、且填充/排空延迟长。先拆分 batch（每层最外层按相同因子 $t_b$ 阻塞）能把二者各降 $1/t_b$，但 $t_b$ 受 batch 大小约束（推理时很小），且权重要抓 $t_b$ 次、牺牲权重复用，故只能取 4～8 的中等值（论文第 3.2 节）。

ALLO 在拆分 batch 之上更进一步：让相邻两层的中间 fmap 访问模式「同序同粒度」，使下一层只需等**一个 fmap** 而非整份 fmap 就能开工（图 8、图 9）。具体是把 i/ofmap 循环放到外层（紧跟 batch 循环之后），并要求相邻层**交替**使用 ifmap 外置 / ofmap 外置、且 blocking 因子匹配：上一层每产出 $1/t$ 的 ofmap 立即转发给下一层消费。若相邻层匹配的外层 i/ofmap 循环阻塞因子为 $t$，则流水填充/排空延迟与中间 fmap 缓冲需求都降为 $1/t$。由于 CONV/FC 的 ifmap 与 ofmap 无法同时顺序访问，ALLO 只能作用于流水段中**交替的相邻层对**：段内有 $\ell$ 层、$\ell-1$ 份中间数据时，仍有 $\lfloor (\ell-1)/2 \rfloor$ 份中间数据必须整份延迟与缓冲；两层段是特例，可完全消除延迟与缓冲。ALLO 与 BSD 兼容——ALLO 调度层间、BSD 作用于层内，且 BSD 恰好最帮到「用不上 ALLO」的那一半层（论文第 3.2 节）。

### 复杂 DAG 的层间流水

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261217131648760.png)

早期工作的静态 1D 列式分配无法处理分叉/合并/门控的转发模式。Tangram 改用 **2D zig-zag 区域分配**（图 10a）：区域在本行放不下就折到下一行，好处一是更细粒度地按层计算量定尺寸、均衡各级延迟，二是把非相邻区域间的转发距离缩短。随后给出两套剪枝启发式：**segment 选择**（按 DAG 拓扑序切段；一个层只有与其他层共享数据依赖——要么接收段内输出、要么共享同一份片外输入——才并入该段；GoogLeNet inception 四路共享输入因此可在单片上只抓一次输入）；**region 映射**（把 ACT/POOL/逐元素层并入其前一 CONV/FC 区域；线性依赖链合并到单区域；每个区域至多允许一个来自邻居区域的输入依赖，以避免冲突时序导致流水停顿，LSTM 门控结构放宽为「至多一个消费层跨段」）（论文第 3.3 节）。

## 关键结果

- **总收益（图 11、论文第 6.1 节）**：相对 monolithic 与 tiled 基线，Tangram 平均性能提升 7.2× 与 2.0×，系统能耗分别节省 41% 与 45%；维持 6107.4 GOPS（28 nm、88 mm²）与 439.8 GOPS/W（含片外存储；仅芯片为 936.4 GOPS/W），与 14 nm 的 ScaleDeep 相当，即纯软件数据流优化换来约两个工艺节点的能效。

- **能耗去向**：monolithic 引擎花在阵列总线上的能量高达 20%，且性能受长总线多播延迟制约；tiled 基线则因数据重复的缓冲压力与流水填充/排空延迟，在片外存储与 NoC 上多花大量能量，尤其对中间 fmap 大的 CNN（论文第 6.1 节）。

- **分项消融（图 12、论文第 6.2 节）**：BSD 对大 fmap 的 CNN 收益显著，也帮 MLP-L、LSTM-M 因缓冲压力下降而改用更优的层内数据流；ALLO 对 AlexNet、GoogLeNet、ResNet 与两个 LSTM 节省最多，尤其「同时流水 LSTM-M 全部层」使能模型 pinning，能耗省 4.6×；VGGNet 与两个 MLP 因拓扑接近线性而收益有限。

- **规模与 batch 敏感性（图 13、论文第 6.3 节）**：引擎数从 16 扩到 1024（65536 PE）时，Tangram 相对基线的能耗节省最高达 67%；batch 越大收益越高（基线在大 batch 下甚至不如 monolithic）；batch=1 时仍有收益，如 AlexNet 能效提升约 10%，GoogLeNet 因段内多路共享输入、LSTM-M 因模型 pinning 而更显著。

## 深度分析

**定位**：Tangram 是「tiled NN 加速器粗粒度数据流」这条线的承上启下之作。向前看，它把 DaDianNao（有 tile 但数据流未优化）、Neurocube（简单划分启发式）、TETRIS（hybrid 划分但仍重复数据）、ScaleDeep（整网映射、写回/转发仍低效）这些前作共同的弱点——数据重复与流水延迟——显式建模为基线并逐个击破（论文第 7 节）；向后看，它贡献的 **LP 映射**（层内并行 + 层间流水 + DAG 切段的联合空间映射）成为后续 Chiplet 时代工作的标准基线：本仓库的 [[wiki/sources/2026-11/Gemini_Mapping_and_Architecture_Co_exploration_for_Large_scale_DNN_Chiplet_Accelerators]] 明确把「SOTA Tangram LP 映射」作为对照基线，Gemini 相对它再拿 1.98×/1.41×。也就是说，Tangram 的价值已从「一篇文章的结果」沉淀为「一个领域默认的映射范式」，这也正是它至今仍被引用的原因。概念页见 [[wiki/concepts/layer-pipeline-mapping]]。

**「2× / 45%」究竟在测什么**：这是 Tangram 相对**已经优化过、且硬件完全相同**的 tiled 基线（同 16384 PE、8 MB SRAM、同 row-stationary + loop blocking）的增量，因此它测的是**纯数据流优化**的边际收益，而非架构本身的绝对性能。这是论文最干净的论证点：变量只有数据流。但也意味着收益高度依赖基线是否真的够好——若基线把 TETRIS/ScaleDeep 的启发式实现得越充分，Tangram 的增量就越诚实。

**仿真证据的强度**：结论全部来自性能/能耗模型（虽用 zsim + DRAMSim2 校验过访存模型），无硅片或 FPGA 实现支撑。对「BSD 等价最优 NUCA」「ALLO 降 $t$ 倍延迟」这类静态可分析的命题，模型论证相当可信；但 NoC 能耗（0.61 pJ/bit/hop）、数据轮转的同步开销、MEMTRACK 原语的时序开销都来自估算，真实实现可能吃掉一部分收益。论文把「编译器可静态管理硬件、无动态调度」当作简化硬件设计的卖点，但也意味着这套收益依赖一个完整、正确的编译与同步栈，而文中只给出了工具存在性，未给出端到端开销。

## 局限

论文自述的局限：

1. Tangram 面向**稠密**神经网络；稀疏性主要影响引擎内部细粒度数据流，粗粒度并行形态类似，但作者明确列为 future work（论文第 7 节）。
2. 主要面向**推理**；训练的前向/反向可被形式化为新的 CONV/FC 层从而复用 BSD/ALLO，但未给出训练评测（论文第 3.4 节）。
3. 复杂 DAG 的映射依赖一系列启发式（segment/region），其最优性未作系统比较。

笔记补充的批判（非论文原文）：

4. **纯仿真、无硅片**：所有收益来自模型，BSD 的数据轮转同步与 MEMTRACK 开销、NoC 能耗均为估算，真实实现能否兑现 2×/45% 待验证。
5. **DAG 通用性存疑**：region 映射「每区域至多一个邻居依赖」的约束对高度并行的 DAG（如 DenseNet 级密集连接）是否仍成立、会否退化为大量片外写回，论文未讨论。
6. **Buffer sharing 的面积/功耗代价未单独计入**：让引擎缓冲控制器能访问其他引擎缓冲、并加轮转控制逻辑与同步，这部分硬件开销没有从「硬件不变」的叙述中分离出来量化。
7. **编译栈只给存在性证明**：搜索工具 + 编译器被描述为可用（开源 nn_dataflow），但端到端从网络到 tile 的执行开销、搜索时间、对非 CNN/FC/LSTM 拓扑的覆盖都未评估。

## 我的笔记

**可复用的设计模式**

- **用 loop transformation 统一表达粗粒度数据流**：把 BSD 的「偏斜 + 轮转」、ALLO 的「交替循环序 + 匹配 blocking」都写进嵌套循环结构，编译器即可静态分析、运行时全静态调度。这是 Tangram 最可迁移的方法论，比「改硬件」便宜得多。
- **重复是层内并行的第一杀手**：任何划分方案（batch/fmap/output/input）都至少有一类数据被复制（表 1 是很好的 checklist）；先把「哪类数据被复制」想清楚，再决定用轮转还是接受复制。
- **流水的延迟与缓冲是同一个因子**：ALLO 的核心洞察是「把中间 fmap 的访问粒度对齐」，一个 $t$ 同时降延迟与缓冲；而「相邻层只能交替优化」这一限制（$\lfloor(\ell-1)/2\rfloor$）是设计流水段时必须记住的边界。
- **BSD 与 ALLO 正交且互补**：层间调度（ALLO）+ 层内去重（BSD），且 BSD 恰好补足用不上 ALLO 的那一半层。借用 LP 映射时，应同时给两层优化留位置，而非二选一。
- **DAG 的 segment 选择 = 依赖闭包**：把「共享输入 / 接收输出」作为并段的判据，等价于求依赖闭包后做资源约束打包；GoogLeNet 四路共享输入、LSTM 门控的「至多一个跨段消费」是现成的剪枝模板。

**开放问题**

- BSD 的轮转同步在真实 NoC 上的代价到底多大？能否用更稀疏的轮转拓扑（环 vs 网格）逼近最优 NUCA？
- 「每区域一个邻居依赖」的约束对超密集 DAG 的通用性；能否放宽为加权依赖下的时序松弛？
- 把 BSD/ALLO 从推理推广到训练的量化收益，以及稀疏/动态 shape 下轮转策略的退化情况。

## 引用

```bibtex
@inproceedings{Gao2019Tangram,
  title     = {Tangram: Optimized Coarse-Grained Dataflow for Scalable {NN} Accelerators},
  author    = {Gao, Mingyu and Yang, Xuan and Pu, Jing and Horowitz, Mark and Kozyrakis, Christos},
  booktitle = {Proceedings of the Twenty-Fourth International Conference on Architectural Support for Programming Languages and Operating Systems (ASPLOS '19)},
  pages     = {807--820},
  address   = {New York, NY, USA},
  publisher = {ACM},
  year      = {2019},
  doi       = {10.1145/3297858.3304014}
}
```

- 论文页面：https://doi.org/10.1145/3297858.3304014
- PDF: raw/3297858.3304014.pdf
