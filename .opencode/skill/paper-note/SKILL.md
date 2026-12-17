---
name: paper-note
description: 为单篇论文撰写中文深度阅读笔记并写入 PaperNotes（Quartz 5）站点。支持本地 PDF 路径、arXiv 编号或链接、DOI、论文页面 URL。按仓库现有的 frontmatter 字段与固定章节结构产出笔记、概念页与图床配图占位，写入后执行 Quartz 构建验证。当用户要求「写论文笔记」「精读这篇论文」「把这篇文章/PDF 整理进笔记库」时使用。
---

# 论文阅读笔记（PaperNotes）

一次处理一篇论文，把它写成仓库里的中文精读笔记：元信息进 frontmatter，正文按固定章节讲清「问题 → 方法 → 证据 → 局限 → 可复用洞见」，配图、概念页、构建验证一并收尾。

本 skill 只描述**流程与写作规范**，不运行 Python 流水线、不产生中间契约文件。仓库内的权威来源依次是：

1. `AGENTS.md`（本仓库维护约定）
2. `content/wiki/templates/source-template.md` 与 `concept-template.md`（结构模板）
3. `content/wiki/sources/` 下最近月份的既有笔记（真实写法样例）

三者与本文冲突时，以仓库内的文件和用户当次的明确要求为准，并在最终报告里说明取舍。

## 输入与边界

支持的输入：

- 本地 PDF 路径（首选，直接读全文）
- arXiv 编号、`arxiv.org/abs|pdf` 链接
- DOI 或出版社/会议页面链接
- 用户直接粘贴的论文正文或截图

硬边界：

- 一次一篇，不做多篇综述。
- 全文不可得就不写。只有摘要、只有 landing page、或扫描件没有文字层时，停下来要 PDF 或可复制版本；不要用摘要拼出一篇「深度笔记」。
- 不编造作者、机构、年份、指标、数字、引用；未知字段整行省略，正文里宁可不写也不猜。

## 流程

每步都有完成条件，未达成就不进入下一步。

### 1. 认领输入与查重

解析用户给的路径或链接，确认是哪篇论文。然后在 `content/wiki/sources/` 里查重：

```bash
grep -rn "paper_id: arxiv:<编号>" content/wiki/sources
grep -rni "<标题关键词>" content/wiki/sources
```

- 命中同一篇：报告已有笔记路径，问用户是「更新现有笔记」还是「新建」。
- `paper_id` 一旦存在就不可修改；更新时只改内容与 `updated`。

**完成条件**：确定论文身份、目标文件路径、是新建还是更新。

### 2. 取全文

- 本地 PDF：优先直接用 `read` 读；若当前模型不支持 PDF 输入，先用 PyMuPDF 抽文本（保留页码标记），再读 .txt：

  ```bash
  python -c "import pymupdf,sys; d=pymupdf.open(sys.argv[1]); open(sys.argv[2],'w',encoding='utf-8').write(''.join(f'\n===== PAGE {i+1} =====\n'+p.get_text() for i,p in enumerate(d)))" <pdf> <out.txt>
  ```

- 远程链接：先 `curl -L -o <临时目录>/<slug>.pdf <url>` 下载再读；arXiv 用 `https://arxiv.org/pdf/<id>`。
- 元数据补充可用 arXiv abs 页面、Semantic Scholar、OpenAlex；正文事实一律以 PDF 为准。

**完成条件**：全文可读，且至少读到实验设置与主结果表。

### 3. 抽取元数据

从首页、arXiv 页面与正文中取：`title`、`alias`（自拟中文译名）、`paper_id`、`arxiv` 或 `doi`、`authors`、`institution`、`venue`、`year`、`paper_type`、`paper_url`、`code`（有则写）。

- `paper_type` 从 `benchmark | method | evaluation | dataset | system | survey` 中选一个，决定正文用「方法主线」还是「数据与任务定义」。
- `read_month` = 创建当月的 `YYYY-MM`，同时决定目录 `content/wiki/sources/<YYYY-MM>/`。
- 字段细节见 `references/note-structure.md`。

**完成条件**：所有已知字段齐备，未知字段整行省略。

### 4. 精读并建证据表

通读全文，边读边记一张内部证据表（不必写进笔记文件）：

| 结论 | 出处 | 备注 |
|---|---|---|
| 切换成功率 55% → 95% | 图 6、4.2 节 | 摘要说 95%，正文写 90%，需标注口径差异 |

规则：

- 至少覆盖：核心机制、关键公式、实验设置、主结果、消融、作者自述局限。
- 每个要写进「关键结果」的数字都要能指到图号、表号或节号。
- 发现摘要与正文数字不一致、指标定义含糊、对照不公平时，记进「深度分析」和「局限」。

**完成条件**：能不看 PDF 复述论文的故事线与证据链。

### 5. 写正文

按 `references/note-structure.md` 的章节顺序与每节要求写；语言与硬性规范见 `references/writing-rules.md`。

要点速览：

- 不写 H1，不写「核心信息」区块（元信息只在 frontmatter）。
- 首段是 `> [!abstract]+ 一句话总结` 可折叠 callout，给结论与最强定量证据。
- 「原文摘要（译）」只翻译不评价；评价放到「深度分析」。
- 方法类论文把「数据与任务定义」改为「方法主线」，用 `###`/`####` 拆模块。
- 「关键结果」每条带图/表出处；三项以上对比改成 Markdown 表格。
- 「局限」分「论文自述」与「笔记补充的批判（非论文原文）」两块。
- 「我的笔记」含可复用模式、实现检查清单、后续追问、相关笔记。
- 结尾「引用」是 BibTeX 代码块 + 链接列表，URL 行尾不加全角标点。

**完成条件**：草稿章节齐全、无占位段落（图占位除外）、数值均有出处。

### 6. 配图

按 `references/figures.md` 处理：正文先留占位注释，标明图号与 PDF 页码；用户把截图上传图床后替换为 `![](CDN 链接)`。表格一律用 Markdown 重排，不截图。

**完成条件**：每张需要的图都有占位或真实链接；报告里列出待上传清单。

### 7. 概念页

若笔记引入了跨论文复用的核心概念（或本文独有但后续会反复引用的框架），按 `references/concept-pages.md` 新建或更新 `content/wiki/concepts/<slug>.md`，并在笔记「我的笔记 > 相关笔记」里双链过去。

**完成条件**：新概念有页面，且双向链接都指向存在的文件。

### 8. 验证与报告

```bash
npx quartz build
```

- 必须 exit 0；本地构建会清空并重建 `public/`，属预期行为。
- 检查输出里的 `Warning`：文件数、非法日期、slug 冲突、未解析链接。
- 公式页抽查 `public/` 生成的 HTML 里是否有 `class="katex"`，正文无残留 `\\(`。
- 不改 `quartz/`、`quartz.ts`、`quartz.config.yaml`、`package.json` 依赖，不手改 `public/`。

最终报告给用户：

1. 笔记文件路径与所在月份目录
2. 章节清单（一句话总结 / 摘要译 / 研究问题 … / 引用）
3. 图占位待上传清单（图号 + PDF 页码）
4. 新建或更新的概念页
5. 构建结果（exit code、warning 摘要）
6. 需要用户自行补充的部分（如「我的笔记」里的个人判断）

## 停下来的条件

- 身份不确定：多篇同名论文、链接失效、arXiv 编号与标题不符 → 问用户要 DOI/编号/PDF。
- 无全文：只能拿到摘要或 landing page → 要 PDF。
- 扫描件无文字层：要可复制版本或 OCR 结果；重跑读不出来的文件没有意义。
- 证据不足以支撑「深度分析」：如实说明，退化为「摘要译 + 研究问题 + 关键结果」并标注为**部分笔记**，不要伪装成精读。

## 常见错误

- 把摘要改写成「深度分析」——不读正文就动笔。
- 在正文重复作者/机构/链接（应只在 frontmatter）。
- 数值没有出处，或把摘要口径当成正文口径。
- 用 `\( ... \)` 写公式（本仓库不渲染），或把 `$` 当普通符号。
- 双链漏掉月份目录，写成 `[[wiki/sources/<文件名>]]`。
- URL 行尾带全角句号，被 Quartz 并进链接。
- 图片写成 HTML `<img>` 或 base64。
- 忘记更新 `updated`，或改了已有 `paper_id`。
