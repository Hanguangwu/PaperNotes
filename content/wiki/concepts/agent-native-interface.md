---
id: concept:agent-native-interface
type: concept
title: 智能体原生接口（agent-native interface）
aliases: [agent-native contract, 面向智能体的软件契约]
created: 2026-12-11
updated: 2026-12-11
status: seedling
layer: framework
tags: [type/concept, papers/llm-agent, papers/computer-use]
cssclasses: [concept]
---

## 概念内容

智能体原生接口指在真实软件后端之上、专门为智能体设计的控制契约：不要求智能体看截图、点坐标，而是暴露结构化命令、显式状态与确定性反馈。CLI-Anything 把它形式化为六元组 $H=(S,C,I,R,V,D)$——持久状态空间 $S$、命令词汇 $C$、检查面 $I$、渲染/导出关系 $R$、验证层 $V$、发现层 $D$；并给出六条不变量：显式状态、类型化动作、廉价检查、后端真理、可编程验证、可发现性。

关键辨析有三条。第一，它与 GUI 智能体不是替代关系而是分层关系：GUI 仍是人类界面与兜底控制面，契约只接管那些「工件可结构化检查」的任务。第二，它不等于「给软件包一层 CLI」：薄包装器只转发进程调用，智能体原生接口必须自带会话状态、撤销/重做、JSON 检查与工件级验证。第三，它与工具协议层（如 MCP）分工不同：MCP 规定工具与上下文的暴露方式，智能体原生接口规定**应用如何被抬升**为可执行、可验证的契约；前者是协议，后者是软件改造方法论。

成立条件同样明确：状态可命名、命令可映射到原生操作、渲染可在无头模式执行、结果可在文件/包边界被编程检查。任一条件不成立，就需要进程内桥接（把边界插到状态旁边），或退回 accessibility / GUI 控制。

## 在论文中的用法

- [[wiki/sources/2026-12/CLI-Anything_Towards_Agent-Native_Computer_Use]]：概念的主来源。论文用 Blender（已有成熟后端，直接抬升）与 Slay the Spire II（状态活在运行时，先插进程内桥）两个案例，说明契约的两种增长模式，并以「验证/执行对称」与预览包协议作为配套设计。

## 相关概念

- [[wiki/concepts/agent-rxiv]]：同为「给智能体补环境层」的工作——AgentRxiv 补共享研究记忆，智能体原生接口补软件控制面。
- [[wiki/concepts/code-intelligence]]：接口可供性对智能体表现的影响，最早在代码智能体（SWE-agent）上被系统验证，本概念把该经验推广到非代码软件。
