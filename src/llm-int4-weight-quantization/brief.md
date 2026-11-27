# 知识简报｜2026-11-27
## INT4 量化为何省显存，却不保证等比例提速？

**把模型权重从 16 位压到 4 位，原始权重数据大约缩到四分之一；整台推理服务的内存和速度却不会自动变成四分之一或四倍。** 量化元数据、运行时工作区和 KV 缓存仍占空间；速度还取决于任务是否受权重带宽限制，以及推理内核是否能高效读取 4 位权重。 [GPTQ 论文](https://arxiv.org/abs/2210.17323) · [NVIDIA TensorRT-LLM 量化说明](https://github.com/NVIDIA/TensorRT-LLM/blob/main/docs/source/blogs/quantization-in-TRT-LLM.md)

### 先算权重，不把它误当成总显存

权重参数量为 P、每个权重 b 位时，不含量化元数据的原始载荷约为 `P × b / 8` 字节。以 70 亿参数模型为示意：FP16 每个权重 2 字节，约需 14 GB；INT4 每个权重 0.5 字节，约需 3.5 GB。数字使用十进制 GB，未计分组 scale、对齐、未量化层和框架开销。

实际运行内存还包括 KV 缓存、临时激活、算子工作区和运行时占用。权重量化主要压缩权重；KV 缓存取决于层数、KV 头数、上下文长度和缓存精度，单独计算。可与[前期 KV 缓存容量简报](../kv-cache-capacity-and-gqa/brief.md)对照：二者解决的是不同的内存项，可以叠加，不能互相替代。

### 4-bit 不等于把所有计算都改成 4-bit

常见权重专用格式写作 W4A16：权重存成 4 位，激活仍以 16 位参与矩阵乘法。读取时，推理内核需要解包或动态反量化权重；若内核融合和硬件支持良好，减少内存搬运的收益可以大于额外转换成本。若框架先展开成高精度权重再计算，或者缺少对应内核，理论上的小模型文件未必带来实际提速。 [GPTQ 论文，§5](https://arxiv.org/abs/2210.17323) · [NVIDIA TensorRT，INT4 方案](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/quantized-types-schemes.html)

GPTQ 和 AWQ 都是训练后权重量化，但保留信息的办法不同：GPTQ 使用近似二阶信息，逐步量化并补偿量化误差；AWQ 根据校准样本中的激活幅度找出更重要的通道，通过缩放保护这些通道，而不保留一小部分高精度权重。两种方法都要通过实际任务验证，不能只看量化算法名称或权重位数。 [GPTQ 论文](https://arxiv.org/abs/2210.17323) · [AWQ，MLSys 2024](https://proceedings.mlsys.org/paper_files/paper/2024/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf)

| 场景 | 常见瓶颈 | INT4 权重量化的可能收益 | 验收重点 |
| --- | --- | --- | --- |
| 小批量逐 token 解码 | 每步读取整模型权重，常受显存带宽限制 | 更少权重字节可降低延迟、增加可部署模型尺寸 | 每秒生成 token 数、首 token 延迟、输出质量 |
| 大批量并发服务 | 矩阵计算吞吐与带宽共同限制 | 只量化权重的收益可能变小；权重和激活共同量化有时更合适 | 目标并发下的总吞吐、延迟分位数、质量 |
| 长上下文或多轮对话 | KV 缓存可能成为主要显存项 | 权重变小不直接缩小 KV 缓存 | 权重、KV、工作区分别占用多少 |

NVIDIA 对其测试的 10 多个常见模型总结称，批量不超过 4 时，权重专用 INT4 通常能带来较明显的性能收益；批量至少 16 时，收益偏低，权重与激活同时量化的方案可能更有帮助。该结论来自特定模型、硬件和 TensorRT-LLM 实现，不能直接当成其他运行时的保证。 [NVIDIA TensorRT-LLM 量化说明](https://github.com/NVIDIA/TensorRT-LLM/blob/main/docs/source/blogs/quantization-in-TRT-LLM.md)

### 选量化方案时做同条件对照

```mermaid
flowchart TD
    A["固定模型、任务集和目标设备"] --> B["建立原始精度基线"]
    B --> C["生成候选 W4A16 权重：如 AWQ、GPTQ"]
    C --> D["在目标推理内核加载并确认实际显存"]
    D --> E["按目标批量测解码速度与首 token 延迟"]
    E --> F["用业务样本检查质量退化"]
    F --> G{"质量、速度和容量都达标？"}
    G -->|是| H["按部署流量上线并持续监控"]
    G -->|否| I["调整量化方法、精度或运行时"]
```

[验收流程图源文件](images/int4-quantization-evaluation.mmd)

量化对照应固定模型版本、tokenizer、采样设置、推理后端和设备。对代码模型检查任务通过率与编译/测试结果；对问答模型抽查领域事实和拒答边界；同时记录目标批量下的 tokens/s、首 token 延迟、峰值显存和 KV 占用。只有权重文件变小而吞吐未变，说明容量收益已经实现，速度收益还受其他瓶颈限制；若质量下降，则不能用“4-bit”本身判断模型仍可用。这是基于上述论文与部署文档提出的验收方法，本期未运行模型量化实验。

### 来源

- Elias Frantar、Saleh Ashkboos、Torsten Hoefler、Dan Alistarh，2022 年 10 月 31 日首发。 [GPTQ: Accurate Post-Training Quantization for Generative Pre-trained Transformers](https://arxiv.org/abs/2210.17323)
- Ji Lin 等，MLSys 2024。 [AWQ: Activation-aware Weight Quantization for LLM Compression and Acceleration](https://proceedings.mlsys.org/paper_files/paper/2024/file/42a452cbafa9dd64e9ba4aa95cc1ef21-Paper-Conference.pdf)
- NVIDIA，TensorRT-LLM 量化实践说明，在线仓库版本，本次读取于 2026 年 11 月 27 日。 [Quantization in TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/blob/main/docs/source/blogs/quantization-in-TRT-LLM.md)
- NVIDIA TensorRT，量化类型与分组 scale 说明，本次读取于 2026 年 11 月 27 日。 [Quantization Schemes](https://docs.nvidia.com/deeplearning/tensorrt/latest/inference-library/quantized-types-schemes.html)