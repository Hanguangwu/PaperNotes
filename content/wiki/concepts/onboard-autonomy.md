---
id: concept:onboard-autonomy
type: concept
title: 星上自主运行（Onboard Autonomy）
aliases: [Onboard Autonomy, 在轨自主, 星上自主]
created: 2026-12-08
updated: 2026-12-08
status: seedling
layer: atomic
tags: [type/concept, papers/satellite, papers/autonomous-systems]
cssclasses: [concept]
---

## 概念内容

星上自主运行指卫星在不依赖地面逐指令规划的前提下，利用星上算力与实时遥测完成感知、规划、调度与控制决策。它的关键不是「把地面软件搬到星上」，而是重新划分地面与星上的决策边界：哪些推理必须留在地面（如大语言模型、数字孪生、进化搜索），哪些控制必须留在星上（如姿态、资源、链路与任务执行）。

关键辨析：星上自主不等于完全自主。三篇笔记给出三种不同的边界：ALMOND 把 LLM 推理、知识图谱与数字孪生留在地面，星上只执行 ≤50K 参数的蒸馏策略与静态选择器；MARL 工作把训练放在仿真/地面，星上做去中心化执行；星上规划工作则把 STNU 规划器与条件化规程直接部署到星上，强调实时重规划。自主性的核心张力在于算力、功耗、通信窗口与可认证性之间的权衡。

## 在论文中的用法

- [[wiki/sources/2026-12/From_Human_Intent_to_In_Orbit_Action_A_Self_Learning_Large_Language_Model_Agent_for_6G_Satellite_Networks]]：以地面为中心的意图—行动闭环；星上只跑蒸馏策略与静态选择器，突出「重推理在地面、轻执行在星上」的边界。
- [[wiki/sources/2026-12/Multi_Agent_Reinforcement_Learning_for_Autonomous_Multi_Satellite_Earth_Observation_A_Realistic_Case_Study]]：用 POMDP/Dec-POMDP 建模单星与多星 EO，CTDE 训练、去中心化执行，强调资源约束与多智能体非平稳性。
- [[wiki/sources/2026-12/Onboard_Planning_and_Scheduling_for_Autonomous_Satellite_Operations_Towards_Multi-Agent_Cooperation]]：把 STNU 规划器与条件化规程引擎放到星上，与载荷处理、健康监控、轨道维持、协同任务分配联动。

## 相关概念

- [[wiki/concepts/llm]]：ALMOND 的意图翻译与约束挖掘依赖地面 LLM；星上自主的关键边界之一就是「LLM 不上星」。
- [[wiki/concepts/agent-lab]]：多智能体协作的一般框架；卫星场景把协作约束换成通信窗口、算力与轨道动力学，可作为对照。
