---
id: concept:layer-pipeline-mapping
type: concept
title: Layer-Pipeline（LP）映射
created: 2026-11-25
updated: 2026-12-03
status: seedling
layer: mechanism
tags: [type/concept, papers/dnn-accelerator, papers/computer-architecture]
cssclasses: [concept]
---

## 概念内容

Layer-Pipeline（LP）映射是把 DNN 的多层在空间上同时映射到加速器核心（spatial mapping）的范式，是学术界与工业界常用的大规模加速器映射手段。其核心决策是 Spatial Mapping（SPM）：「哪一层的哪一部分被分配到哪个核心」。

关键辨析：现有 LP SPM 大多依赖启发式规则，优化空间未被清晰定义与充分探索；Gemini 提出的 Layer-centric 编码把 SPM 从「启发式」提升为「可枚举/可搜索的表示」，使优化空间边界清晰。

## 在论文中的用法

- [[wiki/sources/2026-11/Gemini_Mapping_and_Architecture_Co_exploration_for_Large_scale_DNN_Chiplet_Accelerators]]：定义 LP 空间映射的 Layer-centric 编码，与可配置硬件模板联合搜索；基线采用 SOTA Tangram LP 映射。
- [[wiki/sources/2026-12/Tangram_Optimized_Coarse-Grained_Dataflow_for_Scalable_NN_Accelerators]]：LP 映射的原始出处。用 loop transformation 统一表达粗粒度数据流，层内以 buffer sharing dataflow 消除共享数据重复、层间以 alternate layer loop ordering 对齐中间 fmap 的访问粒度，并把层间流水扩展到复杂 DAG。

## 相关概念

- [[wiki/concepts/chiplet]]：LP 映射在 Chiplet 场景下必须主动减少跨 Die 通信
- [[wiki/concepts/die-to-die]]：D2D 约束决定了映射的可行空间
- [[wiki/concepts/monetary-cost]]：LP 映射与架构协同时把 MC 纳入搜索目标
