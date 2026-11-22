# 知识简报｜2026-11-22
## RRF 怎样合并关键词和向量检索的结果？

**RRF 把每路检索中的名次转换成分数，再为同一候选累加贡献。** 这让关键词检索和向量检索可以按各自的排序参与融合。一个在多路排名靠前的候选，可能超过只在单路排名第一的候选。 [Cormack 等，§1](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)

### 从名次计算融合分数

对候选 d，设其在第 i 路中的名次为 rank_i(d)，从 1 开始。使用平滑常数 c，计算

`RRF(d) = Σ 1 / (c + rank_i(d))`

求和覆盖出现该候选的结果列表，未出现的列表贡献为 0。原论文将这个常数记为 k，在预实验中选定 60，并在后续验证中保持固定。本文记为 c，便于与每路取多少候选的数量参数区分。 [Cormack 等，§1](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf) · [Microsoft Learn，RRF 排序过程](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)

以下为计算示意，未运行检索实验。关键词结果依次为 A、B，向量结果依次为 C、B，取 c=60，两路等权。

| 候选 | 关键词名次 | 向量名次 | RRF 分数，约 |
| --- | --- | --- | --- |
| A | 1 | 未出现 | 1/61 = 0.016393 |
| B | 2 | 2 | 1/62 + 1/62 = 0.032258 |
| C | 未出现 | 1 | 1/61 = 0.016393 |

B 因两路共同贡献而排在前面，A、C 在这组结果中同分。这里丢弃了原始分数之间的差距信息，例如第一名领先第二名多少，融合时统一由名次决定。 [Cormack 等，§2](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)

### 候选身份和检索路数也会改变结果

实现时需先确定融合单位。若 RAG 返回的是文本块，可以用稳定的文本块 ID 汇总各路名次，并确保同一路列表内同一候选只出现一次。同一文档的多个文本块如何处理，应与下游读取证据的方式一致。这是本文对实现的建议。

```mermaid
flowchart TD
    A["同一问题"] --> B["关键词检索返回有序候选"]
    A --> C["向量检索返回有序候选"]
    B --> D["按统一候选 ID 汇总各路名次"]
    C --> D
    D --> E["累加每路的倒数排名贡献"]
    E --> F["按融合分数排序并选取前 N 个候选"]
    F --> G["用标注问题检查相关性与证据覆盖"]
```

[流程图源文件](images/rrf-ranking-fusion.mmd)

Microsoft 文档说明，融合更多查询时，候选可累加的分数上限也会上升。在等权、名次从 1 开始的公式下，m 路的理论上限为 m/(c+1)。因此改变查询数量后，原先的分数阈值需要重新验证。由公式也能看出，重复加入一份完全相同的排名，会额外增加该路贡献。 [Microsoft Learn，混合检索分数](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)

### 用问题集检查融合收益

验证时可固定索引和问题集，对比关键词、向量及融合结果在相同输出数量 N 下的表现，检查前 N 个候选是否包含作答所需证据。同时记录每路候选数量、c、权重和延迟。RRF 根据已有候选排序，任何一路都未召回的证据仍需从召回环节寻找原因。

原论文在其 TREC 与 LETOR 实验中报告了融合收益。具体知识库是否受益，要结合自己的问题、文档切分和相关性标注检验。 [Cormack 等，§1–2](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)

### 来源

- Gordon V. Cormack、Charles L. A. Clarke、Stefan Büttcher，SIGIR 2009，2009 年 7 月。 [Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)
- Microsoft Learn，页面更新于 2026 年 11 月 17 日，本次读取于 2026 年 11 月 22 日。 [Relevance scoring in hybrid search using Reciprocal Rank Fusion](https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking)
