# 知识简报｜2026-11-23
## 切块后每段都失去上下文，Late Chunking 怎么补回来？

**Late Chunking 先让长文本经过嵌入模型，再按原有段落边界汇总 token 向量。** 每个小段仍可单独检索，但它的向量已包含模型从整段长文本中读到的上下文。它解决的是“短块离开上下文就难理解”的表示问题，不会自动找回检索阶段根本没召回的内容，也不意味着文档可以不切块。 [Günther 等，§1、§3](https://arxiv.org/abs/2409.04701)

### 关键变化是先编码，后汇总

常规做法先把文档切成段，再分别编码。若某段写着“该市人口继续增长”，单独编码时可能不知道“该市”指谁。Late Chunking 先将较长文本一次输入支持长上下文的嵌入模型，得到每个 token 的上下文表示，再按切块器产生的 token 边界，对每块内部的 token 向量做平均池化，形成可独立检索的块向量。它改变的是 pooling 的时机；切块边界仍然必要。 [Günther 等，§3](https://arxiv.org/abs/2409.04701)

```mermaid
flowchart LR
    A["长文档"] --> B["分词并保留块边界"]
    B --> C["长上下文模型编码整段文本"]
    C --> D["按边界汇总各块的 token 向量"]
    D --> E["保存每块向量并独立检索"]
```

[流程图源文件](images/late-chunking-flow.mmd)

### 它适合“局部文字依赖前文”的知识库

原论文用“Berlin”作示例：单独编码后续写着 “Its” 或 “The city” 的句子，向量不容易与查询 Berlin 对上；让模型先读整篇文章，再得到这些句子的块向量后，Berlin 查询的余弦相似度由 0.7084、0.7535 分别升到 0.8249、0.8498。这是论文示例，不代表所有语料都会有相同提升。 [Günther 等，§1](https://arxiv.org/abs/2409.04701)

论文在三个嵌入模型、四个 BEIR 数据集上的汇总中，Late Chunking 相对对应的普通分块，nDCG@10 平均绝对提升约 1.5–1.9 个百分点，具体数值随边界方法变化。长文档实验也显示，优势主要出现在较小块；一些阅读理解任务在较大块下普通分块更好。对于把一个短答案放在大量无关文本中的合成任务，纳入整篇无关上下文并无帮助。 [Günther 等，§4.1–4.2](https://arxiv.org/abs/2409.04701)

### 与给块补一段摘要的做法不同

| 做法 | 向量前处理 | 有用之处 | 需要留意 |
| --- | --- | --- | --- |
| 普通分块 | 每块单独编码 | 处理简单、可用短上下文模型 | 块中的代词或术语可能脱离来源文档 |
| Late Chunking | 长文本先编码，之后按块边界池化 | 直接利用模型生成的跨句 token 表示，不需另调生成模型 | 受嵌入模型上下文长度、分词边界映射和注意力范围制约 |
| Contextual Retrieval | 用生成模型为每块写简短背景，再与原文拼接后建向量及 BM25 索引 | 可显式补足实体、章节、时间等背景，也覆盖词法检索 | 需要额外生成与索引流程，生成成本和内容质量要评估 |

Anthropic 的 Contextual Retrieval 是另一条路径：用整篇文档为目标块生成通常 50–100 token 的说明，再把说明拼到原块前，建立向量与 BM25 索引。它的实验报告了 top-20 检索失败率下降，但这个结果来自 Anthropic 测试的领域、模型配置与问题集。Late Chunking 则从原文 token 表示构造块向量，没有生成一段可读的补充文字；两者解决问题相近，机制与工程代价不同。 [Anthropic，方法与评测](https://www.anthropic.com/research/contextual-retrieval) · [Günther 等，§2、§4.5](https://arxiv.org/abs/2409.04701)

### 用自己的问题集决定是否采用

对需要前文指代的查询、普通事实查询、以及文档中夹杂大量无关内容的查询分别留出标注样本。固定嵌入模型、块边界、候选数量和索引条件，仅切换普通分块与 Late Chunking；比较 Recall@k 或 nDCG@k，并抽查召回块能否独立支撑答案。若采用了支持上下文补写的方案，也可把它作为第三组。同步记录索引耗时、输入 token 量和查询延迟。这样能辨别收益是否来自上下文信息，还是测试集中某类问题比例较高。这是依据上述研究提出的评测建议，未在本地语料运行实验。

```mermaid
flowchart TD
    A["按问题类型分层的标注查询"] --> B["固定模型、块边界与 top-k"]
    B --> C["比较普通分块、Late Chunking 与可选上下文补写"]
    C --> D["统计 Recall@k 或 nDCG@k"]
    D --> E["抽查证据充分性并记录索引成本"]
    E --> F{"上下文依赖查询是否稳定改善？"}
    F -->|是| G["按语料范围部署并监控"]
    F -->|否| H["保留简单方案或缩小启用范围"]
```


[评测流程图源文件](images/late-chunking-evaluation.mmd)
Late Chunking 对超出模型上下文窗口的长文档需分成较大的编码窗口，并设置窗口重叠；跨窗口上下文只能通过重叠部分传播，不能视为完整全局注意力。论文对这类 long late chunking 另做了评估。部署时还要确认模型确实提供 token 级隐藏表示以及适配的池化方式；只支持整段单向量输出的接口，不能直接实现该流程。 [Günther 等，§3.1、§4.3](https://arxiv.org/abs/2409.04701)

### 来源

- Michael Günther、Isabelle Mohr、Daniel James Williams、Bo Wang、Han Xiao，2024 年 9 月 7 日首发，所读 v3。 [Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://arxiv.org/abs/2409.04701)
- Max Conti 等，EMNLP 2025。 [Context is Gold to find the Gold Passage: Evaluating and Training Contextual Document Embeddings](https://aclanthology.org/2025.emnlp-main.1150/)
- Anthropic，2024 年 9 月 19 日。 [Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval)
