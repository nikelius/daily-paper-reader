---
title: "LaCache: Ladder-Shaped KV Caching for Efficient Long-Context Modeling of Large Language Models"
title_zh: LaCache：用于大语言模型高效长上下文建模的阶梯形KV缓存
authors: "Dachuan Shi, Yonggan Fu, Xiangchi Yuan, Zhongzhi Yu, Haoran You, Sixu Li, Xin Dong, Jan Kautz, Pavlo Molchanov, Yingyan Celine Lin"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/shi25b/shi25b.pdf"
tags: ["query:genai-llm"]
score: 9.0
evidence: 面向长上下文LLM推理的免训练KV缓存优化与上下文窗口管理
tldr: 针对大语言模型处理长输入时长上下文KV缓存急剧膨胀、易导致显存溢出的问题，作者提出免训练的阶梯形KV缓存优化方法LaCache，对长上下文中的键值对进行分层压缩与管理。该方法旨在同时维持稳健的长程建模能力和连续生成能力，实验表明其能降低长上下文推理的显存压力并提升效率，为Transformer大模型的上下文窗口管理提供了实用方案。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-sdjztxdo35
canonical_id: "work:fafad849a583791e3f82f842"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/shi25b/shi25b.pdf"
official_link: "https://proceedings.mlr.press/v267/shi25b.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 1884, \"height\": 1402}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-002.webp\", \"caption\": \"\", \"page\": 6, \"index\": 2, \"width\": 3233, \"height\": 2349}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-003.webp\", \"caption\": \"\", \"page\": 6, \"index\": 3, \"width\": 3250, \"height\": 2349}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 7975, \"height\": 3604}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-005.webp\", \"caption\": \"\", \"page\": 8, \"index\": 5, \"width\": 8540, \"height\": 4920}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 8540, \"height\": 4920}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sdjztxdo35/fig-007.webp\", \"caption\": \"\", \"page\": 9, \"index\": 7, \"width\": 1327, \"height\": 1474}]"
motivation: 长上下文LLM中KV缓存随序列增长导致显存和效率瓶颈，需要兼顾长程能力与连续生成。
method: 提出免训练LaCache阶梯形KV缓存优化，压缩和管理长上下文中的键值对以降低显存占用。
result: 使LLM在长上下文生成中同时保持长程建模能力并避免显存溢出，提高推理效率。
conclusion: 为长上下文建模提供可直接用于Transformer LLM的上下文窗口管理方法。
---

## 摘要
近年来，大语言模型（LLMs）的进展激发了人们对众多需要强大长程能力的应用的兴趣，这些能力对于处理大量输入上下文并持续生成扩展输出至关重要。随着序列长度增加，LLMs中的键值（KV）对数量急剧上升，造成显著的效率瓶颈。
本文提出一种新的KV缓存优化范式LaCache，这是一种无需训练的方法，用于LLMs高效且准确的生成式推理。LaCache使LLMs能够同时应对长程建模中的两个关键挑战：强大的长程能力，以及在不耗尽内存（OOM）的情况下持续生成。具体而言，LaCache融合了两项关键创新：（1）一种阶梯形KV缓存模式，不仅按顺序存储KV对（每层内从左到右），还跨层存储（从浅层到深层），在固定存储预算下为捕获长程依赖提供扩展跨度，从而提升长程能力；（2）一种迭代压缩机制，逐步压缩较旧的缓存，在固定缓存大小内为新token释放空间。这种基于token距离的动态压缩可在受限缓存预算下实现更有效的持续生成。
在多种任务、基准和LLM模型上的实验一致验证了LaCache在增强LLMs长程能力方面的有效性。我们的代码可在 https://github.com/GATECH-EIC/LaCache 获取。

## Abstract
Recent advancements in Large Language Models (LLMs) have spurred interest in numerous applications requiring robust long-range capabilities, essential for processing extensive input contexts and continuously generating extended outputs. As sequence lengths increase, the number of Key-Value (KV) pairs in LLMs escalates, creating a significant efficiency bottleneck.
In this paper, we propose a new KV cache optimization paradigm called LaCache, a training-free method for efficient and accurate generative inference of LLMs. LaCache enables LLMs to simultaneously address both of the critical challenges in long-range modeling: robust long-range capabilities and continuous generation without running out-of-memory (OOM). Specifically, LaCache integrates two key innovations: (1) a ladder-shaped KV cache pattern that stores KV pairs not only sequentially (left-to-right within each layer) but also across layers (from shallow to deep), providing an extended span for capturing long-range dependencies under a fixed storage budget, thereby boosting long-range capabilities; and (2) an iterative compaction mechanism that progressively compresses older caches, freeing up space for new tokens within a fixed cache size. This token distance-based dynamic compression enables more effective continuous generation under constrained cache budgets.
Experiments across various tasks, benchmarks, and LLM models consistently validate LaCache's effectiveness in enhancing LLMs' long-range capabilities. Our code is available at https://github.com/GATECH-EIC/LaCache.

---

## 论文详细总结（自动生成）

# LaCache 论文结构化总结

## 1. 核心问题与整体含义

- **研究背景**：大语言模型在长上下文建模、长文档理解、持续生成等场景中，KV 缓存随序列长度线性增长，成为显存与推理效率的核心瓶颈，长序列下容易触发 OOM。
- **现有方法的两难**：
  - 基于“近期性”的方法如 StreamingLLM：固定窗口、O(1) 缓存，可无限生成，但长程能力弱、长上下文准确率下降明显。
  - 基于“检索/全缓存”的方法如 Quest：保留完整 KV 并动态检索，准确率高，但 O(T) 存储，长序列仍会 OOM。
  - 基于注意力重要性的方法如 H2O：内存和精度有一定折中，但依赖注意力图，难以兼容 FlashAttention，实际吞吐受限。
- **论文目标**：提出一种**免训练**的 KV 缓存优化框架 LaCache，使 LLM 同时具备：
  - 较强的长程建模能力；
  - 在固定缓存预算下持续生成而不 OOM；
  - 与 FlashAttention 等高效推理框架兼容。

## 2. 方法论

### 2.1 核心思想

- 不再像 StreamingLLM 那样在所有层中保留同一组“最近 token”的 KV，而是让**不同层保留不同 token 集合的 KV**。
- 形成“阶梯形”缓存模式：浅层更多保留早期 token，深层逐步转向较晚 token，从而在固定缓存预算下覆盖更长的 token 跨度。
- 关键假设：近期 token 对生成重要，但不必由所有层都完整保存；不同层可分工保存不同历史片段。

### 2.2 阶梯形 KV 缓存模式

- 在每层内仍按从左到右的顺序存储 KV，但跨层形成从浅到深的阶梯式偏移。
- 保留的 KV 片段具有**部分重叠**，使旧 token 信息平滑淡出，避免突变式丢失。
- 实现上：丢弃阶梯模式之外的 KV，将原始二维 KV 缓存压缩为更紧凑结构；为避免边界“空洞”，在阶梯开头和结尾略多保留少量位置。
- 两个关键超参数：
  - **Span S**：连续多少层用于保存同一 token 的 KV，S 越大上下文保留越好但存储成本越高。
  - **Overlap O**：每层保留的 token 数/重叠范围，O 越大记录更准确但存储效率降低。
- 设计依据：
  - 尽可能均匀地给各层分配覆盖范围，可提升最坏情况下信息保留下界；
  - 自然语言相邻 token 语义相关，部分重叠的平滑过渡有助于稳定保留信息。
- 论文随机采样 1500 多个 KV 缓存模式，显示阶梯形模式位于 PPL-缓存大小的 Pareto 前沿。

### 2.3 迭代压缩机制

- 当 KV 缓存达到预设容量时，对**已经压缩过的缓存**再次应用 LaCache 阶梯模式。
- 效果：较旧 token 被更激进地压缩，较新 token 压缩更少，从而释放空间给新 token。
- 该机制使缓存大小保持恒定，支持无限长度持续生成而不 OOM。
- 与近期性方法的原则一致：优先保留近期信息，但通过跨层阶梯模式保留更多长程信息。

### 2.4 超参数设置

- 长上下文理解任务：Span S 约等于“模型层数 × 总体压缩率”，例如 50% 缓存预算下 S 取层数的一半。
- 语言建模任务：S 取模型层数的 1/4；Overlap O 取 S/2 以增强语义连续性。
- 长上下文理解中 O 依任务调整：较大 O 有利于需要全局信息的合成任务，较小 O 有利于答案窗口较窄的 QA 任务。

## 3. 实验设计

### 3.1 任务与数据集

- **长上下文建模**：
  - Wikitext-2-raw-v1：拼接后做 token-by-token 生成，解码长度 1K–16K。
  - PG19：拼接书籍数据，评估 600K token 及完整约 1000 万 token 的极长输入。
- **长上下文理解**：
  - LongBench：21 个双语长上下文数据集，覆盖 QA、摘要、少样本学习、合成任务、代码补全等。
  - Needle-In-A-Haystack：最高 128K 上下文，测试长文本中检索特定信息。
  - RULER：16K 上下文，包含检索、多跳追踪、聚合、QA 等 13 个任务。

### 3.2 模型

- Llama2-7B/13B、Llama3-8B；
- Llama2-7B/13B-Chat；
- Llama3.2-3B-Instruct；
- SmolLM2-1.7B-Instruct；
- LongChat-7b-v1.5。

### 3.3 对比基线

- Full KV cache（100% 缓存）；
- StreamingLLM；
- H2O、TOVA、PyramidInfer、SnapKV（主要用于吞吐-精度折中对比）；
- Quest 主要在动机部分作为检索式方法代表讨论，未作为主要实验基线全面对比。

### 3.4 评估指标与设置

- 指标：困惑度 PPL、LongBench 任务分数、NIAH 准确率、RULER 准确率、吞吐-分数折中。
- 设置：batch size 为 1；LongBench 保留前 128 token 不变；NIAH 每个测试单元 50 次重复；RULER 每个测试单元 100 次重复。
- 缓存预算：常见 512、256、50%、25%，以及极小预算 80 token。

## 4. 资源与算力

- LaCache 是**免训练方法**，因此没有报告训练 GPU 小时、训练集规模或微调成本。
- 文中明确提到的硬件包括：
  - 单张 NVIDIA A100 GPU：用于说明 full cache 在约 160K 输入时发生 OOM；
  - 单张 H200 GPU：用于 LongBench 上的吞吐-分数折中实验。
- 论文**未明确说明**实验总共使用了多少张 GPU、总 GPU 时长、显存配置或完整实验集群规模。

## 5. 实验数量与充分性

- 实验覆盖面较广，大致包括：
  - Wikitext-2：4 个模型 × 2 个缓存预算 × 5 个解码长度，另有 full cache 对照；
  - PG19：600K 和约 10M token 两个极长场景；
  - 极小缓存预算：Llama3-8B-8K 在 80 token 缓存下测试 1K–128K 共 8 个长度；
  - LongBench：21 个数据集 × 多个模型 × 50%/25% 缓存预算；
  - NIAH：2 个模型、不同缓存预算；
  - RULER：LongChat-7b-v1.5 上 13 个任务；
  - 吞吐对比：StreamingLLM、H2O、TOVA、PyramidInfer、SnapKV 等；
  - 消融：Span S、Overlap O，以及 1500 多个随机缓存模式的 Pareto 分析。
- **充分性**：整体较充分，覆盖语言建模、长上下文理解、检索、合成任务、不同模型规模和缓存预算，且多数对比在相同缓存预算下进行。
- **客观与公平性**：
  - 优点：相同缓存预算、相同前 128 token 设置、NIAH/RULER 多次重复，比较口径较清晰。
  - 注意点：并非所有基线都在所有 benchmark 上完整对比；吞吐实验主要在 Llama2-7B-Chat 和 H200 上进行；超参数按任务类型设置，可能带来一定调参优势；H2O 等方法因依赖注意力图而与 FlashAttention 不兼容，吞吐比较对其不完全有利但也反映实际部署差异。

## 6. 主要结论与发现

- **语言建模**：相同缓存预算下，LaCache 的 PPL 一致低于 StreamingLLM，并更接近 full cache。
  - 例：Llama2-7B-Chat、512 缓存、1K 输入时，LaCache 相对 full cache 的 PPL 退化约 5%，StreamingLLM 约 35%。
- **极长生成**：full cache 在 PG19 约 160K 输入时 OOM；LaCache 可支持约 600K 连续生成，并在约 10M token 的 PG19 上优于 StreamingLLM。
- **极小缓存**：在仅 80 token 缓存下，LaCache 仍比 StreamingLLM 和 full cache 在相同解码长度下具有更低 PPL。
- **LongBench**：50% 缓存预算下，LaCache 将平均性能退化从 StreamingLLM 的 2.4 降至 1.5（Llama2-13B-Chat）、2.5 降至 1.7（Llama2-7B-Chat）、1.5 降至 1.0（SmolLM2-1.7B-Instruct）。
- **NIAH**：LaCache 在相同缓存预算下接近翻倍提升检索准确率，例如 Llama3.2-3B-Instruct-128k 上从 54.54% 提升到 99.16%，LongChat-7b-v1.5-32k 上从 33.40% 提升到 65.30%。
- **RULER**：LongChat-7b-v1.5-32k、50% 缓存下，LaCache 平均准确率比 StreamingLLM 高 5.06%，在 vt、cwe 等任务上提升明显。
- **吞吐-精度折中**：LaCache 比注意力重要性方法具有更好的吞吐，比 StreamingLLM 具有更高分数，整体处于更优折中位置。
- **消融**：Span 和 Overlap 存在精度-存储折中；较大 Overlap 有利于全局/合成任务，较小 Overlap 有利于局部 QA；阶梯模式在随机模式中位于 Pareto 前沿。

## 7. 优点

- **免训练、易部署**：无需微调或额外训练，可直接用于现有 Transformer LLM 推理。
- **跨层 KV 分工新颖**：利用不同层保存不同历史片段，在固定缓存预算下扩展有效上下文跨度。
- **兼容 FlashAttention**：不依赖注意力图，避免与高效注意力实现冲突，实际吞吐优势更明显。
- **支持无限持续生成**：迭代压缩机制保持缓存大小恒定，适合流式/持续生成场景。
- **实验较全面**：覆盖多模型、多任务、多缓存预算、极长序列和极小缓存，并与多种 KV 驱逐方法比较。
- **有经验性 Pareto 验证**：通过 1500 多个随机模式说明阶梯形设计的合理性。
- **任务适配性较好**：通过 Span/Overlap 调节，可在全局信息与局部信息任务间折中。

## 8. 不足与局限

- **模式未必全局最优**：作者承认阶梯形模式不一定适合所有场景，替代 KV 存储模式仍值得探索。
- **理论保证有限**：论文强调提升信息保留下界，但主要依赖经验分析与随机模式对比，缺少更强的形式化保证。
- **超参数依赖任务**：Span 和 Overlap 需按任务类型设置；LongBench 与语言建模设置不同，实际部署可能需要调参。
- **静态、非输入自适应**：不依赖注意力重要性，虽然兼容 FlashAttention，但也意味着不能根据输入内容动态选择最重要 token，对高度非均匀的重要性分布可能次优。
- **旧信息会持续丢失**：迭代压缩会反复压缩旧缓存，极长生成中可能出现信息漂移或远距离精确召回下降。
- **实验覆盖仍有空白**：
  - Quest 未作为主要实验基线全面对比；
  - 吞吐实验主要在单一模型和 H200 上进行；
  - batch size 为 1，未充分展示生产级批处理、多 GPU 服务场景；
  - 未报告完整算力规模与端到端延迟。
- **资源报告不完整**：仅提到 A100、H200 单卡场景，未说明总 GPU 数、实验时长等。
- **应用限制**：方法基于“近期 token 更重要、不同层可分工保存历史”的假设；对需要均匀精确回忆所有位置的任务，压缩仍可能带来不可忽视的精度损失。极小缓存下虽然优于基线，但绝对 PPL 仍较高。

（完）
