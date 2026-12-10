---
title: "Mixture-of-Loops Transformer"
alias: "混合循环 Transformer"
paper_id: arxiv:2611.34923
arxiv: 2611.34923
authors: [Lianghui Zhu, Shijie Wang, Xinggang Wang, Jinze Bai, Bo Wang, Xiang Bai]
institution: Huazhong University of Science & Technology; ByteDance Seed; University of Toronto
venue: arXiv preprint
year: 2026
paper_type: method
paper_url: https://arxiv.org/abs/2611.34923
code: https://github.com/hustvl/MoLT
created: 2026-11-30
updated: 2026-12-10
read_month: "2026-11"
month_status: "done"
tags: [papers/transformer, papers/llm-architecture, papers/looped-transformer]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> MoLT 用跨循环可选择的键值记忆替代纯残差传递，配合 U 形分离与单遍历解码，在大规模预训练中相对 OLMo3 同时提升质量与验证交叉熵词元效率，并在推理时延上可与非循环模型持平。

## 原文摘要（译）

循环变换器通过在多个循环中复用共享层来提升表达力，但会牺牲效率。要推进表达力与效率的边界，需要重新思考相邻循环之间应传递什么。我们提出混合循环 Transformer（简称 MoLT），其混合循环注意力把键与值当作可在深度与循环间选择性复用的记忆。在循环残差设定下，残差变体保留残差流并跨循环读取本地键值，以增强表达力；在循环键值设定下，键值变体从词嵌入重新启动，结合当前循环本地键值与更早位置的前序循环记忆键值，以提升效率。键值变体消除了同位置跨循环依赖，再配合用于并行训练的循环强制，即可实现超出训练循环视野的单遍历混合循环解码。为平衡效率与质量，我们提出 U 形结构：将记忆构建与预测读出分离，并可在不改变预测的前提下跳过未使用的解码器遍历。在约四千亿词元的预训练中，该 U 形模型在约七亿、十五亿稠密与三十亿混合专家规模上均优于对照基线，在约七亿规模上达到约一点七倍验证交叉熵词元效率，并将三十亿混合专家模型的十个领域困惑度改善零点七五、十项任务准确率提高二点一个百分点。在对某零点八亿基座模型约一千亿词元的持续预训练中，该适配在全部十一个领域降低了交叉熵，平均词元效率约一点四倍。推理时，采用二级混合策略的 U 形模型在约一亿参数规模上达到与非循环对照相当的时延（约九百九十七毫秒对一千毫秒）。

![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261210195231627.png)

## 研究问题

Looped Transformer 用参数复用换取更强表达力，但标准做法是把上一循环输出直接喂给下一循环（循环残差）。这带来两个结构性问题：

1. **信息稀释**：反复把计算压缩进单一 残差流，跨层、跨循环信息容易退化。
2. **同位置跨循环依赖**：每个词元在第 r 次循环时依赖自身第 r−1 次输出，自回归推理必须按循环串行，时延近似随循环数线性放大。

核心设计问题因此变成：**当 Transformer 循环时，应该传递什么？** 本文的回答是：传递计算得到的 keys/values 作为记忆，让后续深度与循环可以选择性复用，而不是只依赖一条 residual 流。

## 核心贡献

1. **把“循环时传递什么”从残差流转向 KV 记忆**：标准 残差循环 把上一循环输出压缩进单一残差流，既造成跨层/跨循环信息稀释，又使每个词元依赖自身前一循环输出，推理只能串行跑完所有循环。MoLT 用 KV 作为可选择复用的记忆，让表达力与效率同时可调。
2. **Mixture-of-Loops Attention（MoLA）**：每一层可联合 attend 当前循环本地 KV 与前序循环记忆 KV（跨 depth 与跨 loop），形成“混合循环”注意力，而不是只能看到单一 recurrent 状态。
3. **两条反馈路径：MoLT-R 与 MoLT-KV**：
   - MoLT-R：保留循环残差，并直接读取当前与前序循环的本地键值，偏表达力。
   - MoLT-KV：每循环从 embedding 重启，读取当前循环本地键值 + 更早位置的前序循环记忆键值，消除同位置跨循环依赖，偏效率，并为单遍历解码铺路。
4. **Loop forcing + 单遍历 MoL decoding / MoL-Hybrid**：训练时用循环强制并行化；推理时可用单遍历 MoL 解码，或 k-loop 并行 prefill + 单遍历 decode 的 Hybrid，使固定多循环时延可降到接近单循环非 loop 模型。
5. **U-MoLT：记忆构建与预测读出分离**：Encoder 用 loop-KV 构建记忆，Decoder 做因果、cross-only 读出，并可跳过未使用的 decoder 遍历而不改变预测，在质量与推理成本之间取得更稳的折中。

## 数据与任务定义

- **主预训练**：约 400B token，对比 OLMo3 风格骨干；规模包括 700M / 1.5B dense 与 3B MoE。
- **验证**：多 domain 验证困惑度（文中报告 10-domain 等）。
- **下游**：一组标准十项任务准确率（含常识推理、阅读理解与多选知识等常见评测集合）。
- **持续预训练**：Qwen3.5-0.8B-Base 上约 100B token，对比匹配基线，关注 11 个 domain 的 CE。
- **推理基准**：S-size（约 113M）模型，4096-token prefill + 64 步单步解码 的总时延（ms）。
- **消融**：S-size 上对 MoLA 布局、反馈形式、循环强制、U 形划分等组件进行对照。

任务本质是语言建模预训练 + 标准零样本/少样本下游评测；没有单独的新数据集，重点在架构与训练/推理协议的公平对比。

## 方法主线

### 机制流程

1. **输入**：将词元序列送入模型，从词嵌入得到初始表示。
2. **编码（记忆构建）**：在共享层堆栈中用混合循环注意力计算当前循环本地键值，并与前序循环更早位置的记忆键值融合；循环强制使训练阶段可并行更新。
3. **解码（预测读出）**：U 形结构下，解码器仅通过交叉注意力查询编码器记忆并解码下一词分布；未使用的解码器遍历可跳过且预测保持不变。
4. **输出**：语言模型头生成下一词概率；推理可采用 k 次并行预填充后接单次解码的混合策略，使总时延接近非循环单遍基线。

> ![](https://cdn.jsdelivr.net/gh/Hanguangwu/MyImageBed01/img/20261210195443080.png)
>
> **图 4（U-MoLT 架构）**：U-MoLT 将记忆构建与预测读出分离的整体架构示意。

**MoLA 要点**

- 查询向量来自当前层、当前循环的表示。
- 键值池包含：当前循环、当前位置及之前的本地键值，以及前序循环在更早位置上的记忆键值。
- 归一化在“其他词元 + 同一词元不同深度”上统一进行，从而把深度维与序列维一起纳入注意力。

**为何能单遍历解码**

MoLT-KV 与 U-MoLT 编码器 消除了“同一词元位置必须等自己上一循环算完”的依赖；循环之间的信息通过因果的、仅指向更早位置的 记忆键值 流动。因此在词元顺序上展开后，一次前向即可得到与多循环展开等价的结果（在 循环强制 与因果设计成立的前提下）。

**训练**

Loop forcing 让多个循环在训练时可以并行或按预定 schedule 强制，避免纯串行 BPTT 式的循环依赖，从而能在较大 N 下仍可训练。

## 关键结果

**400B-token 预训练（相对 OLMo3）**

- 700M dense：U-MoLT 达到约 **1.7× 验证交叉熵 词元效率**。
- 3B MoE：10-domain 困惑度改善约 **0.75**，10-task 准确率提升约 **2.1 个百分点**。
- 700M / 1.5B dense 与 3B MoE 上，U-MoLT 整体优于对应 OLMo3。

**Qwen3.5-0.8B-Base 持续预训练（100B token）**

- 全部 11 个 domain 的 CE 均低于匹配基线。
- 平均约 **1.4× 词元效率**。

**推理时延（S-size ≈113M，4096 prefill + 64 decode）**

| 配置 | 总时延 (ms) |
|------|-------------|
| OLMo3 · Fixed 1-loop | 1000.6 |
| Loop OLMo3 · Fixed 2-loop | 1974.3 |
| MoLT-R / MoLT-KV · Fixed 2-loop | ~1977–1980 |
| MoLT-KV · MoL-Hybrid-1 | 989.5 |
| MoLT-KV · MoL-Hybrid-2 | 1006.6 |
| U-MoLT · Fixed 2-loop | 1467.5 |
| U-MoLT · MoL-Hybrid-1 | 989.5 |
| U-MoLT · MoL-Hybrid-2 | **996.6** |

MoL-Hybrid 把固定 2-loop 的近 2× 时延拉回到与非循环 1-loop 相当的水平。

**消融与变体**

- All-layer MoLA 作为参考架构；组件消融支持“KV 记忆 + 合适反馈形式”的收益。
- MoLT-R 更偏表达力，固定多循环时延高；MoLT-KV / U-MoLT 更利于单遍历与 Hybrid 推理。
- U-MoLT 相对纯 MoLT-KV 在验证 CE 上更好，作者将其部分归因于记忆构建与预测读出的解耦。

**成本备注**

训练每词元浮点运算量 约为非循环基线的约 **2.01倍**；论文强调的效率主要体现在 验证交叉熵的词元效率 与推理时延，而非训练算力本身。

## 深度分析

**机制为什么有效**

纯 残差循环 把所有历史计算压进一条流，深度增加时稀释更明显。MoLA 把历史以键值形式保留，并允许按查询向量选择性读取，相当于在循环维上做了一次“软路由”的记忆访问。MoLT-KV 进一步切断同位置依赖，使“深度”可以沿序列方向铺开，而不是卡在每个词元 的串行循环上——这是单遍历解码成立的关键。

**与相关 looped 工作的定位**

文中对比了残差反馈、层混合记忆、共享顶层键值、层输出键值、窗口或门控残差、YOCO 式自注意力与交叉分离、以及编码器–解码器式全局记忆等路线。MoLT 的差异在于：

- 明确把 **跨 loop 的 KV 记忆** 作为一等公民；
- 同时给出 **表达力路径（MoLT-R）** 与 **可单遍历路径（MoLT-KV / U-MoLT）**；
- 用 循环强制 + MoL-Hybrid 把训练并行性与推理时延一起解决。

**结果边界**

- 主结果锚定在 OLMo3 风格骨干与给定数据混合；缺少与最强同期 looped 架构在同预算下的大规模头对头。
- 下游是常见 10-task 集合，长上下文与重推理基准覆盖有限。
- 单遍历正确性依赖因果 记忆键值 与 forcing 协议；换骨干、更大 N 或不同位置编码时需重新验证。
- 训练 FLOPs 近似翻倍，若目标是“同等训练算力下的最优质量”，需要另做 iso-FLOP 曲线，而不是只看 iso-token。

**工程含义**

- 若服务侧强约束 decode 时延，优先 U-MoLT + MoL-Hybrid-1/2。
- 若已有非 loop 预训练权重，可参考 Qwen 持续预训练设定做 U-MoLT 适配，并重点盯 domain CE 与 词元效率。
- 实现复杂度主要在 KV 的跨循环组织、forcing 的训练图，以及 Hybrid 的 prefill/decode 调度，而不是新的算子数学。

## 局限

1. **训练算力**：每词元约 2 倍浮点运算量，效率叙事主要落在 交叉熵词元效率 与推理，而非训练成本。
2. **对比公平性**：大规模主结果相对 OLMo3；与 PLT、LPT、其他强 looped 基线的同规模对比不足。
3. **任务覆盖**：下游以标准短上下文任务为主，长上下文、工具使用、复杂多步推理等未充分展开。
4. **可扩展性**：更大 N-loop、更深 Encoder、不同注意力变体（如滑动窗口 + 全局）下的行为，以及与 MoE 路由/推测解码的系统集成，仍需更多证据。
5. **U-MoLT 的 decoder 假设**：cross-only 读出对骨干 sequence layers 的依赖在消融中有所体现，换架构时可能需要重调划分比例。

## 我的笔记

**复现优先顺序**

1. 先在 S-size 上复现 MoLT-KV + 循环强制 与 MoL-Hybrid 时延曲线，确认单遍历路径与非循环基线时延对齐。
2. 再实现 U-MoLT 的 Encoder/Decoder 划分与“跳过未用 decoder 遍历”，核对预测一致性。
3. 最后在 700M 量级对照 OLMo3 风格设置看 CE 与下游，再考虑 3B MoE 与持续预训练适配。

**可迁移设计决策**

- 把“跨循环该传什么”从 residual 改为 KV 记忆，是比单纯加循环次数更干净的杠杆。
- 训练并行（forcing）与推理单遍历应成对设计，否则循环数一加，服务时延就回去。
- U 形分离让“记忆容量”和“预测计算”可以分开扩，比整栈统一加 loop 更灵活。

**后续问题**

- 更大 N 时 记忆键值 的容量与驱逐策略？
- MoL decoding 如何接入 continuous batching / speculative decoding？
- 在长上下文与 agent 式多步任务上，有效深度优势是否还在？
- 与 MoE、线性注意力、跨层连接的正交组合空间有多大？

## 引用

```bibtex
@misc{zhu2026molt,
  title  = {Mixture-of-Loops Transformer},
  author = {Zhu, Lianghui and Wang, Shijie and Wang, Xinggang and Bai, Jinze and Wang, Bo and Bai, Xiang},
  year   = {2026},
  eprint = {2611.34923},
  archivePrefix = {arXiv}
}
```

- arXiv: https://arxiv.org/abs/2611.34923
- PDF: https://arxiv.org/pdf/2611.34923
- Code: https://github.com/hustvl/MoLT

相关脉络（文中定位用）：looped Transformers / 残差循环 基线、MoDA、LCKV、Recurrent Transformer、LPT、PLT、YOCO、DeepSeek CED 等跨层与循环记忆设计。
