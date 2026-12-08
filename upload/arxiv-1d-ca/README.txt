# arXiv 一维元胞自动机论文集合（含中文摘要）

## 内容

| 文件 / 目录 | 说明 |
|---|---|
| `论文清单.md` | 324 篇论文的主清单（表格）：arXiv ID、标题、年份、分类、50–100 字中文摘要、本地 PDF 路径 |
| `summaries.json` | 结构化摘要数据：`{"arXiv ID": "中文摘要"}`，324 条 |
| `summaries/part1–9.json` | 按批次拆分的摘要分片，内容与 `summaries.json` 一致 |
| `pdf/` | 已下载的 322 篇论文全文 PDF，文件名 `arXivID.pdf` |
| `selected.json` | 入选论文的完整元数据（标题、摘要原文、作者、分类、下载 ID） |
| `candidates.json` | 检索得到的 464 篇候选论文原始元数据 |
| `scripts/` | 可复现脚本：检索、筛选、合并摘要 |

## 检索与筛选

- 检索途径：arXiv 官方 API（`https://export.arxiv.org/api/query`）。
- 关键词：`"one-dimensional cellular automata"`、`"one-dimensional cellular automaton"`、`"elementary cellular automata"`、`"elementary cellular automaton"`、`"1D cellular automata"`、`"rule 110"`、`"Langton ant"`、`"Wolfram rule"`。
- 筛选标准：标题或摘要明确讨论一维（含初等）元胞自动机，包括初等 CA、rule 110/184、随机/概率 CA、可逆性、同构与可判定性、统计物理中的 CA 等；共入选 324 篇。
- 老式编号（如 `cond-mat/9406005`、`nlin/0303066`、`adap-org/9907007`）均已解析为正确的 arXiv 路径。

## 下载与校验

- PDF 均来自 arXiv，逐个与服务器返回的 `content-length` 比对大小，并检查 `%PDF` 文件头与 `%%EOF` 结尾。
- 322/324 篇成功下载；未获取 2 篇：
  - `1811.12387v2` —— 作者已撤稿，arXiv 已下架；
  - `nlin/0303066`（`0303066v1`）—— arXiv 无 PDF，返回 404。

## 摘要

- 每条 50–100 个汉字（只计汉字），实际 69–100 字，均值约 92.6 字。
- 依据 arXiv 官方摘要（缺失或异常时用 PDF 文本补充），说明研究对象、方法与主要结论。

## 说明

本目录为独立任务产出，位于 `~/upload/arxiv-1d-ca/`，未改动 `~/upload/` 下其他任务的目录与文件。
