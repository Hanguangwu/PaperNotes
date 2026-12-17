# 概念页

概念页把「多篇论文反复出现的机制」从笔记里抽出来，用双链把论文与概念织在一起。

## 何时新建

满足任一条件就建：

- 这个概念会出现在 2 篇及以上笔记里（如「星上自主」「递归自我改进」）。
- 本文提出的框架/机制是读者后续会反复引用的核心（如某个术语、损失、流程）。
- 已有概念页需要补上本文的用法。

不是概念：具体数据集名、具体模型名、单篇论文的内部变量。这类只在论文笔记里写。

## 文件与 frontmatter

位置：`content/wiki/concepts/<slug>.md`

- slug 用小写英文 + 连字符：`onboard-autonomy.md`、`layer-pipeline-mapping.md`。
- 一个概念一个文件，文件名即页面 URL。

```yaml
---
id: concept:onboard-autonomy
type: concept
title: 星上自主
aliases: [在轨自主, onboard autonomy]
created: 2026-11-25
updated: 2026-11-25
status: seedling
layer: mechanism            # atomic | framework | mechanism
tags: [type/concept, papers/satellite]
cssclasses: [concept]
---
```

- `id`：`concept:<slug>`，创建后不再改。
- `layer`：
  - `atomic`：跨多篇通用的基础词（如「世界模型」「奖励工程」）
  - `framework`：某篇论文独有的框架名
  - `mechanism`：跨 1–3 篇的中间机制层
- `status`：新建用 `seedling`，内容成熟后改 `growing`/`evergreen`。
- `tags`：`type/concept` 必有，再补 `papers/<主题>`，与相关论文的标签一致。

## 正文三节

```markdown
## 概念内容

<定义、关键辨析、与相邻概念的边界。2–4 段。>

## 在论文中的用法

- [[wiki/sources/2026-12/From_Human_Intent_to_In_Orbit_Action_A_Self_Learning_Large_Language_Model_Agent_for_6G_Satellite_Networks]]：该论文如何定义/使用这一概念，1–2 句。
- [[wiki/sources/2026-12/Onboard_Planning_and_Scheduling_for_Autonomous_Satellite_Operations_Towards_Multi-Agent_Cooperation]]：同上。

## 相关概念

- [[wiki/concepts/world-model|世界模型]]：关系说明（上位概念 / 与之对立 / 常被混淆）。
```

要求：

- 内容只来自已写的论文笔记；不引入笔记里没有的观点或外部知识。
- 定义要能区分「这个」与「相邻概念」，只写「是一种方法」不算定义。
- 「在论文中的用法」每条一句到两句，写清该论文对这一概念的具体用法差异，不要复制论文摘要。
- 双链必须写到完整路径；引用论文时**必须带 `<YYYY-MM>/` 月份目录**。

## 双向链接

- 概念页 → 论文：写在「在论文中的用法」。
- 论文 → 概念：写在论文笔记的「我的笔记 > 相关笔记」，格式 `[[wiki/concepts/<slug>]]：一句话关系`。
- 只建单向链接会让概念页孤立，构建后 Graph 里看不到关联，视为未完成。

## 更新已有概念页

1. 在「在论文中的用法」追加一条，指向新笔记。
2. 若新论文改变了概念边界或引入新变体，补进「概念内容」并在句末注明来源论文。
3. 更新 `updated`。
4. 回到新笔记确认反向链接存在。
