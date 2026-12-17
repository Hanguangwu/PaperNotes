---
id: concept:digital-twin-satellite
type: concept
title: 数字孪生卫星（Digital Twin Satellite, DTS）
created: 2026-12-16
updated: 2026-12-16
status: seedling
layer: framework
tags: [type/concept, papers/digital-twin, papers/satellite, papers/aerospace]
cssclasses: [concept]
---

## 概念内容

数字孪生卫星是把数字孪生技术与卫星工程中的关键环节、关键场景、关键对象结合，基于模型与数据对物理空间的卫星工程做实时模拟、监控与反映，并借助算法、管理方法、专家知识与软件对其分析、评估、预测、管理与优化的框架。

它由两条正交的轴定义：

- **空间维度（对象）**：数字孪生卫星试验验证系统、总装车间、卫星产品、卫星网络四类对象，按单元级 / 系统级 / 复杂系统级分层，且同一对象在不同阶段层级可变（卫星产品在自身分析时是复杂系统级，在卫星网络中压缩为单元级）。
- **时间维度（线程）**：模型线程、数据线程、服务线程贯穿总体设计 → 详细设计 → 生产制造（AIT）→ 在轨管控 → 网络运维，负责各阶段模型、数据、服务的定义、转换、调用与关联。

各孪生按数字孪生五维模型（物理实体、虚拟实体、服务、孪生数据、连接）按需构建部分或全部组件。

关键辨析：**孪生的保真度上限由部署侧算力决定，而不是由建模能力决定**。数字孪生卫星为卫星产品刻意维护两种模型——地面侧的高保真复杂模型用于分析与管控，星上的简化模型用于在轨伴飞与实时决策；两者持续同步，随星上算力提升而趋同。这条「双保真度」设计是该框架最具工程迁移价值的部分。

## 在论文中的用法

- [[wiki/sources/2026-12/Digital_Twin_Satellite_Concept_Key_Technologies_and_Applications]]：概念原始出处，给出空间四对象、时间三线程、四大类关键技术（通用 / 设计与验证 / 智能 AIT / 在轨卫星与网络管控）与五类生命周期应用设想，并附总装车间与卫星网络仿真两项实践。

## 相关概念

- [[wiki/concepts/onboard-autonomy]]：在轨自主决定了星上「简化模型」能承担多少推理；孪生的双保真度分工与地面/星上决策边界划分是同一个问题的两面
- [[wiki/sources/2026-12/From_Human_Intent_to_In_Orbit_Action_A_Self_Learning_Large_Language_Model_Agent_for_6G_Satellite_Networks]]：把孪生从离线验证工具升级为运行时失败取证与反事实验证的场地
