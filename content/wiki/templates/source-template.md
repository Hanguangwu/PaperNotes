---
title: "<英文原标题>"
alias: <中文译名>
paper_id: arxiv:<编号>            # 或 doi:<编号>
arxiv: <编号>                     # 无 arXiv 则省略，改用 doi: <DOI>
authors: [<作者1>, <作者2>]
institution: <机构；多个用逗号分隔>
venue: <发表渠道：会议/期刊；预印本写 arXiv preprint>
year: <YYYY>
paper_type: <benchmark | method | evaluation | dataset | ...>
paper_url: <论文 PDF 链接>
code: <代码仓库链接；无则省略>
created: <YYYY-MM-DD>
updated: <YYYY-MM-DD>
read_month: "<YYYY-MM>"           # 与所在月份目录一致
month_status: "done"              # 完成后写 done；仍在校订可写 reading
tags: [<主题标签>]
cssclasses: [paper]
---

> [!abstract]+ 一句话总结
>
> <用一句话概括这篇论文做了什么、结论是什么>

## 原文摘要（译）

<原文摘要的中文翻译，可分多段>

## 研究问题

<论文要解决的核心问题，背景与动机>

## 核心贡献

1. **贡献 1**：<说明>
2. **贡献 2**：<说明>

## 数据与任务定义

<数据集、任务、实验设置；方法类论文可改为「方法主线」：机制流程 + 关键组件说明>

## 关键结果

<主要实验结论，数值须标注出处（如「表 4」「论文第 4 节」）>

## 深度分析

<对方法定位、与既有工作对比、指标解读等的批判性分析>

## 局限

1. <局限 1>
2. <局限 2>

## 我的笔记

- <可复用的洞见、复现建议、后续研究方向>

## 引用

```bibtex
@inproceedings{<key>,
  title = {<标题>},
  author = {<作者>},
  booktitle = {<会议>},
  year = {<年>}
}
```

- arXiv: <https://arxiv.org/abs/xxxx.xxxxx>
- PDF: <论文 PDF 链接>
- Code: <代码仓库链接>
