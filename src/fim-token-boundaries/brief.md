# 知识简报｜2026-12-30
## 代码补全能写对一整行，为什么接不住半个单词？

输入 `enu`，想让编辑器接上 `merate`，模型却给出 `emrate`，拼起来成了 `enuemrate`。这是 Code Llama 论文记录的错误。**只用整行挖空来挑补全格式，可能恰好选中更容易在单词中间出错的那一种。** [Code Llama 附录 E](https://arxiv.org/pdf/2308.12950#page=30)

### 同一模型，换一种挖空方式，结果就反过来

经典的中间填空训练（Fill in the Middle，FIM）把缺失片段移到训练序列末尾。模型仍然逐个预测下一个 token，生成缺失片段时已经看过光标两侧的代码。两侧谁先出现，有两种常见安排。[Bavarian 等 §3](https://arxiv.org/pdf/2207.14255#page=7)

| 序列顺序 | 挖掉一整行 | 随机挖掉一段字符 |
| --- | ---: | ---: |
| PSM，前缀 → 后缀 → 缺失片段 | 74.1% | 59.7% |
| SPM，后缀 → 前缀 → 缺失片段 | 83.3% | 39.0% |

数据取自[论文表 14](https://arxiv.org/pdf/2308.12950#page=31)中经过长上下文微调的 Code Llama 7B。采用贪心解码，将补全结果放回原程序，用 HumanEval 测试计算 pass@1。整行任务中 SPM 领先 9.2 个百分点，随机片段任务中却落后 20.7 个百分点。随机片段也可能跨行或落在完整 token 之间，不能把这 20.7 个百分点全算成拼写错误。

### 关键在于训练时怎样分词

token 是分词器处理文本的单位，一个标识符可能由多个 token 组成。假设光标恰好把一个 token 切成两半，编辑器只能把左半截作为前缀末尾交给模型。Code Llama 的两种训练格式对这种情况给出了不同的练习机会。[论文 §2.3](https://arxiv.org/pdf/2308.12950#page=4)

```mermaid
flowchart TD
    A["训练样本按字符选出缺失片段"] --> B["PSM 分别对前缀和缺失片段分词"]
    A --> C["SPM 先拼回前缀和缺失片段再分词"]
    B --> D["模型能练习从半个 token 接着写"]
    C --> E["分词器可以跨过切点保留完整 token"]
    E --> F["推理时只给左半截，模型缺少这类练习"]
```

作者将 SPM 的失分归因于这种训练与使用条件的差异。该实验没有采用 [token healing](https://guidance.readthedocs.io/en/latest/example_notebooks/tutorials/token_healing.html)，即回退到较早的分词位置，约束重新生成的内容保留用户已经输入的字符。表中结果无法说明加入这项处理后还会差多少。[论文 §3.2](https://arxiv.org/pdf/2308.12950#page=10) · [附录 E](https://arxiv.org/pdf/2308.12950#page=30)

### 怎样验证自己的编辑器有没有这个问题

建议从仓库中选取有测试的函数，对同一个标识符固定右端和后续代码，只移动补全起点。用实际模型的分词器对完整原文分词，标出哪些起点落在 token 内部。仅凭光标位于单词中间，无法判断它是否切开了 token。

在支持两种格式的模型上，让每个切点都跑一次 PSM 和 SPM，固定上下文范围与解码参数。按切点类型分别统计标识符还原率和测试通过率。若差距集中在 token 内部，优先检查分词和补全模板。若标识符已正确还原但测试仍失败，检查建议是否多插入了括号或重复了后缀。

### 来源

- Mohammad Bavarian 等，[Efficient Training of Language Models to Fill in the Middle](https://arxiv.org/abs/2207.14255)，2022-07-28。
- Baptiste Rozière 等，[Code Llama: Open Foundation Models for Code](https://arxiv.org/abs/2308.12950)，2023-08-24 首发，2024-01-31 修订。
- Guidance 项目，[Token healing](https://guidance.readthedocs.io/en/latest/example_notebooks/tutorials/token_healing.html)，发布日期未知。
