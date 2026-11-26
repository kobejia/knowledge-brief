# 知识简报｜2026-11-26
## Prompt Caching 怎样才能真的省钱？

**Prompt Caching 复用的是模型已处理过的提示前缀的 KV 状态，不是上一次的回答。** 请求仍会生成新回答；前缀之后新增的问题、工具结果等内容仍需处理。是否划算，取决于稳定前缀能否在缓存有效期内重复命中，而不是单看提示词很长。 [OpenAI，Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)

### 先理解缓存边界

模型逐 token 处理输入时会生成 KV 状态，供后续 token 继续注意前文。Prompt Caching 把可复用前缀的 KV 状态留存，下次匹配时复用，避免重新计算这部分输入。它缓存的是计算状态，不是原始文本，也不会把问题和答案一起存成可直接返回的结果。 [OpenAI，缓存机制](https://developers.openai.com/api/docs/guides/prompt-caching)

```mermaid
flowchart LR
    A["稳定前缀：指令、工具定义、共享资料"] --> B{"前缀匹配且缓存可用？"}
    B -->|命中| C["复用前缀 KV 状态"]
    B -->|未命中| D["重新处理前缀并写入缓存"]
    C --> E["处理本次新增内容"]
    D --> E
    E --> F["生成本次回答"]
```

[缓存机制图源文件](images/prompt-cache-flow.mmd)

因此，把稳定的系统指令、工具定义和共享文档放前面，把每次变化的时间戳、用户问题和本轮工具结果放后面，有助于保留相同前缀。若在稳定内容前插入一个变化字段，后面的前缀就无法与旧记录匹配。模型、工具定义、部分生成设置也可能影响前缀；要以所用接口的规则和响应中的 usage 字段确认实际命中。 [OpenAI，前缀匹配](https://developers.openai.com/api/docs/guides/prompt-caching) · [Anthropic，缓存失效检查](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### 先算复用次数，再谈省下多少

以 OpenAI 文档当前列出的 GPT-5.6 及之后模型为例：30 分钟缓存写入按普通输入价格的 1.25 倍计，读取按 0.1 倍计；该系列的最小可缓存输入长度为 1,024 token（不计隐藏系统内容）。因此较短的稳定前缀不能直接套用下面的缓存账目。假设有 N 次请求，它们都复用同一段长度为 L 的前缀，首次写入一次，后续每次都在缓存可用时命中，则这段前缀的成本为 `L × [1.25 + (N − 1) × 0.1]`；不缓存则为 `N × L`。 [OpenAI，当前缓存计价](https://developers.openai.com/api/docs/guides/prompt-caching)

| 同一前缀请求次数 | 缓存：普通输入价格等价值 | 不缓存 | 仅此前缀的成本降幅 |
| --- | ---: | ---: | ---: |
| 2 次 | 1.35 × L | 2 × L | 32.5% |
| 10 次 | 2.15 × L | 10 × L | 78.5% |

这是以普通输入 token 价格为单位的计算示意，假设整段前缀都符合缓存条件且后续每次都命中；不含变化的后缀、输出 token 和其他费用。若请求很少、间隔超过有效期，或内容经常变化而反复写入，收益会变小，首次写入本身也比普通输入贵。OpenAI 文档称常见有效期为至少 30 分钟；Anthropic 的 API 默认是 5 分钟，每次使用会刷新，另有较长的 1 小时选项及不同写入价格。具体阈值和价格依模型、接口与日期而异。 [OpenAI 文档](https://developers.openai.com/api/docs/guides/prompt-caching) · [Anthropic 文档](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

### 记录真实命中，而不是假设自动生效

评估时按实际请求记录总输入 token、缓存读取 token、缓存写入 token、首 token 延迟和费用，并按用户、工作区或任务类型分组观察命中率。OpenAI 的 Responses API 在 usage 中提供缓存读取和写入 token；Anthropic 提供 `cache_read_input_tokens` 与 `cache_creation_input_tokens`。比较缓存启用前后的成本时，要把写入、读取、未命中重写、后缀和输出都计入账本。 [OpenAI，缓存观测](https://developers.openai.com/api/docs/guides/prompt-caching) · [Anthropic，跟踪缓存表现](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

缓存可以减少前缀重算和输入费用，也能缩短处理输入所花的时间；它不直接减少回答生成阶段的输出 token 或解码工作。业务上应同时看输入成本、首 token 延迟和完整回答耗时，避免把“缓存读取很多”误当成整体响应已经变快。 [OpenAI，Prompt caching benefits](https://developers.openai.com/api/docs/guides/prompt-caching)

### 来源

- OpenAI，Prompt caching 文档，本次读取于 2026 年 11 月 26 日。 [Prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching)
- Anthropic，Prompt caching 文档，本次读取于 2026 年 11 月 26 日。 [Prompt caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)