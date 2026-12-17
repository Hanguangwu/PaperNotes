---
id: concept:serverless-llm
type: concept
title: Serverless LLM 与冷启动（Serverless LLM cold start）
created: 2026-12-16
updated: 2026-12-16
status: seedling
layer: framework
tags: [type/concept, papers/ai, papers/llm-serving, papers/serverless-computing]
cssclasses: [concept]
---

## 概念内容

Serverless LLM 指以「按请求付费、GPU 资源共享、多模型多租户共池」的方式部署大语言模型推理，使负载突发的应用不必长期预留昂贵 GPU。其代价是**冷启动**：请求到达时若目标模型尚未就绪，需依次经历 Init（运行时/进程初始化，CRIU、检查点可压缩）→ Load（把 checkpoint 搬进 GPU 显存）→ Profile（显存预分配、capture、预热）→ Prefill（首个请求的预填充），其中 **Load 随模型规模近似线性增长**，在大模型上可占 TTFT 的绝大部分。

关键辨析：冷启动优化有两类互不替代的路线，区别在于「参数最终停在哪里」。

1. **把参数更快搬进来（存储层级路线）**：利用 GPU 服务器本地 DRAM/NVMe 的多层级容量与带宽，用加载优化格式（按分区、剥元数据、张量索引、字长对齐）、direct IO、pinned memory 与多阶段流水线把读路径做快、做可预测。
2. **让参数不要走（GPU 驻留路线）**：把空闲 GPU 显存当作跨模型的参数缓存，以张量粒度保留与复用、配按需 KV 分配与亲和调度，使热模型切换几乎不搬数据。

两条路线共享同一个盲点：多租户共享参数池/缓存带来的隔离与侧信道风险，以及量化、LoRA、MoE 等「参数子集动态变化」场景下的指纹/格式失效。

## 在论文中的用法

- [[wiki/sources/2026-12/ServerlessLLM_Low-Latency_Serverless_Inference_for_Large_Language_Models]]：存储层级路线的代表。本地多层级 checkpoint 存储 + 加载优化格式与流水线 + live migration（迁 token 而非 KV-cache，目标端重算）+ 启动时间感知调度，checkpoint 加载比 PyTorch 快 3.6–8.2×，端到端相对 KServe/Ray Serve 降 10–200×。
- [[wiki/sources/2026-12/Tangram_Accelerating_Serverless_LLM_Loading_through_GPU_Memory_Reuse_and_Affinity]]：GPU 驻留路线的代表。统一 GPU 内存池做张量级跨模型复用、按需 KV 分配、亲和感知调度，加载最高约 6.2×、TTFT 降低 23%–55%。

## 相关概念

- [[wiki/concepts/llm]]：被服务的模型对象本身；冷启动成本随参数规模线性增长是其直接后果
- [[wiki/sources/2026-12/Memory_OS_of_AI_Agent]]：Agent 侧的「记忆分层与热度驱逐」与服务侧的「参数分层与驻留驱逐」是同构问题，可互相借鉴驱逐代价建模
