---
title: "$\\text{D}_{2}\\text{O}$: Dynamic Discriminative Operations for Efficient Long-Context Inference of Large Language Models"
title_zh: "$\\text{D}_{2}\\text{O}$：用于大语言模型高效长上下文推理的动态判别操作"
authors: "Zhongwei Wan, Xinjian Wu, Yu Zhang, Yi Xin, Chaofan Tao, Zhihong Zhu, Xin Wang, Siqi Luo, Jing Xiong, Longyue Wang, Mi Zhang"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/d862f7f5445255090de13b825b880d59-Paper-Conference.pdf"
tags: ["query:genai-llm"]
score: 9.0
evidence: 动态压缩KV缓存并保留关键长上下文，无需微调
tldr: 长序列生成推理时键值缓存显存需求急剧增长，而传统按注意力分数驱逐缓存对的策略容易造成上下文丢失与幻觉。论文提出D2O方法，在层级别与token级别动态且判别性地调整KV缓存规模，无需微调即可保留关键上下文信息。实验显示该方法在显著压缩缓存的同时保持甚至提升长上下文生成质量。该工作为大模型长上下文推理中的上下文管理提供了通用且高效的解决方案。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-hzbfoudjht
canonical_id: "work:82cee595feed01f29ec525ae"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/d862f7f5445255090de13b825b880d59-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzbfoudjht/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 3193, \"height\": 636}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzbfoudjht/fig-002.webp\", \"caption\": \"\", \"page\": 21, \"index\": 2, \"width\": 3193, \"height\": 636}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzbfoudjht/fig-003.webp\", \"caption\": \"\", \"page\": 21, \"index\": 3, \"width\": 3193, \"height\": 636}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzbfoudjht/fig-004.webp\", \"caption\": \"\", \"page\": 21, \"index\": 4, \"width\": 3193, \"height\": 636}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzbfoudjht/fig-005.webp\", \"caption\": \"\", \"page\": 21, \"index\": 5, \"width\": 3193, \"height\": 636}]"
motivation: 长上下文推理时KV缓存显存需求激增，传统驱逐策略导致上下文丢失与幻觉。
method: 提出D2O，在层级别与token级别动态、判别性地调整KV缓存规模且无需微调。
result: 在保留关键上下文的前提下显著压缩缓存，生成质量优于传统驱逐策略。
conclusion: 为长上下文推理提供免训练的上下文管理手段，兼顾效率与质量。
---

## 摘要
大语言模型（LLMs）中高效的生成式推理受到键值（KV）缓存内存需求不断增长的阻碍，尤其是在更长序列下。传统的 KV 缓存逐出策略基于注意力分数丢弃较不关键的 KV 对，往往会降低生成质量，导致上下文丢失或幻觉等问题。为解决这一问题，我们引入了动态判别操作（$\mathbf{D_2 O}$），这是一种新颖方法，可在两个层面动态且判别式地优化 KV 缓存大小，无需微调，同时保留关键上下文。在层级别，通过观察浅层与深层之间注意力权重的密度变化，我们通过提出的动态分配策略动态确定哪些层应避免过度逐出，以最小化信息损失。在词元级别，对于每一层的逐出策略，$\mathbf{D_2 O}$ 创新性地引入了一种补偿机制，该机制维护一个相似度阈值，以重新判别当前被丢弃词元的重要性，确定它们是否应被召回并与相似词元合并。在各种基准和 LLM 架构上的大量实验表明，$\mathbf{D_2 O}$ 不仅实现了显著的内存节省并将推理吞吐量提高 3 倍以上，而且还保持了高质量的长文本生成。

## Abstract
Efficient generative inference in Large Language Models (LLMs) is impeded by the growing memory demands of Key-Value (KV) cache, especially for longer sequences. Traditional KV Cache eviction strategies, which discard less critical KV-pairs based on attention scores, often degrade generation quality, leading to issues such as context loss or hallucinations. To address this, we introduce **D**ynamic **D**iscriminative **O**perations ($\mathbf{D_2 O}$), a novel method that optimizes KV cache size dynamically and discriminatively at two levels without fine-tuning, while preserving essential context. At **layer-level**, by observing the varying densities of attention weights between shallow and deep layers, we dynamically determine which layers should avoid excessive eviction via our proposed ***dynamic allocation strategy*** to minimize information loss. At **token-level**, for the eviction strategy in each layer, $\mathbf{D_2 O}$ innovatively incorporates a ***compensation mechanism*** that maintains a similarity threshold to re-discriminate the importance of currently discarded tokens, determining whether they should be recalled and merged with similar tokens. Extensive experiments on various benchmarks and LLM architectures have shown that $\mathbf{D_2 O}$ not only achieves significant memory savings and enhances inference throughput by more than 3$\times$ but also maintains high-quality long-text generation.

---

## 论文详细总结（自动生成）

## 论文总结：D₂O：用于大语言模型高效长上下文推理的动态判别操作

以下总结基于论文正文与附录。论文为 ICLR 2025 会议论文。

### 1. 核心问题与整体含义

- **研究背景**：LLM 长上下文生成推理中，KV cache 随序列长度和批量线性增长，成为显存与吞吐瓶颈。论文举例：30B 模型、1024 token 输入、batch size 128 时 KV cache 可达 180 GB。
- **核心问题**：现有 KV cache 逐出方法通常按注意力分数丢弃“不重要”KV 对，但逐出不可逆，且难以准确预测未来生成所需信息，容易造成上下文丢失、幻觉和长上下文一致性下降。
- **具体缺陷**：
  - **层级别**：现有方法对所有层采用统一逐出比例，但浅层注意力密集、深层注意力稀疏，统一策略会损失关键信息。
  - **token 级别**：直接丢弃被逐出 token 会丢失潜在有用信息，缺少补偿机制。
- **整体含义**：论文提出一种免微调、即插即用的 KV cache 压缩方法，在层级别和 token 级别同时进行动态、判别式操作，在压缩缓存的同时尽量保留长上下文关键信息，提升长文本生成质量与推理吞吐。

### 2. 方法论

#### 核心思想
D₂O 在两个层面动态调整 KV cache：
- **层级别**：根据每层注意力权重密度动态分配缓存预算，避免对浅层等密集注意力层过度逐出。
- **token 级别**：在逐出基础上引入补偿机制，对被逐出 token 与保留 token 做相似度匹配，满足阈值则召回并加权合并，否则永久丢弃。

#### 层级别动态分配
- 对每层 prompt encoding 的注意力矩阵 \(A_p^l=\mathrm{Softmax}(Q_p^l K_p^{l\top}/\sqrt{D})\) 按列求和，得到累计注意力序列。
- 用该序列的方差 \(F_v^l=\mathrm{Var}(\sum_i A_p^l[i,:])\) 衡量注意力密度：方差小表示注意力密集，方差大表示稀疏。
- 观察发现浅层/中层方差小、注意力密集；深层方差大、注意力稀疏。
- 动态分配缓存大小：
  \[
  S^l=\alpha^l S,\quad
  \alpha^l=\frac{\exp(-F_v^l)}{\sum_{l=1}^L \exp(-F_v^l)}\cdot L\cdot \rho
  \]
  其中 \(\rho\) 为压缩比，\(S\) 为原始每层缓存大小，\(L\) 为层数。方差越大分配越少，方差越小分配越多，总预算约束为 \(\sum_l S^l=S\cdot L\cdot \rho\)。

#### token 级别逐出
- 基于累积注意力分数选择保留 token。
- 保留三类 token：初始 \(T\) 个 attention sink token、最近窗口 \(M\) 个 token、其余按累积注意力分数选 top \(N\) 个重要 token。
- 缓存大小为 \(S=T+N+M\)。
- prompt 阶段累积注意力为 \(\sum_i A_p[i,:]\)；生成阶段为当前注意力 \(\mathrm{Softmax}(qK^\top/\sqrt{D})\) 加历史累积注意力。
- 保留形式为 \(K_c=[K[:T],K[I],K[-M:]]\)，\(V_c\) 同理，\(I=\mathrm{TopN}(\mathrm{AttnScore}[T:-M],N)\)。

#### token 级别动态合并与补偿
- 对被逐出 token 集合 \(K_e\) 与保留 token 集合 \(K_c\) 计算余弦相似度矩阵 \(U\)，为每个被逐出 token 找最相似的保留 token。
- 只对 key 计算相似度，并将相似度和合并权重共享给 value，以降低开销并保持 KV 对齐。
- 使用 EMA 阈值判断是否召回：
  - prompt 阶段阈值取被逐出 token 与保留集最大相似度的平均值；
  - 生成阶段 \(\tau_t=\beta\max(U_t)+(1-\beta)\tau_{t-1}\)。
- 若某被逐出 token 的最大相似度低于阈值，则永久丢弃；否则按相似度加权合并到最相似保留 token。
- 加权合并采用类似 GAT 的权重：保留 token 自身权重较高，被逐出 token 按相似度分配权重；key 和 value 使用相同合并权重。
- 方法无需训练，属于 plug-and-play，可与任意 token 逐出策略兼容。

### 3. 实验设计

#### 数据集与场景
- **标准上下文推理**：LM-Eval 中的 CoQA（EM）、GSM8K（EM）、TruthfulQA（BLEU）。
- **长上下文任务**：LongBench，覆盖 Single-Document QA、Multi-Document QA、Summarization、Synthetic、Code Completion 等 16 个子任务。
- **长上下文事实检索**：Needle-in-a-Haystack，上下文长度 50k、100k，缓存预算 4096、8192。
- **长序列语言建模**：PG-19，报告累计平均负对数似然/NLL 或困惑度。
- **多轮对话**：MT-bench，附录中展示生成样例。
- **超长上下文**：InfiniteBench、RULER，100K+ token 场景。
- **其他**：LongBench code 任务、InfiniteBench 的 longbook_sum_eng、不同 LongBench 设置（KV size 64/2048）。

#### 模型
- Llama-1-7B、Llama-2-7B、Llama-2-13B、Llama-3-8B、Falcon-7B、Mistral-7B、Code-Llama-34B、Llama-3.1-8B-Instruct（128K）；延迟分析还涉及 70B 模型。

#### 对比方法
- Full Cache、Local Window、StreamingLLM、H2O、RoCo、CaM。
- 附加对比：SnapKV、PyramidKV、PyramidInfer、SirLLMs、LoCoCo。
- 吞吐对比主要与 Full Model 和 H2O 比较。

#### 评估指标
- 推理任务：EM、BLEU、LongBench 各任务官方指标。
- 检索：平均准确率。
- 语言建模：NLL/PPL。
- 效率：最大 batch size、tokens/s、推理时长、prompt encoding 时间占比。

### 4. 资源与算力

- 论文明确使用 **NVIDIA A100 80GB GPU** 进行实验。
- 附录说明：
  - 8B 和 13B 模型使用单张 A100 80GB；
  - 34B 模型使用两张 A100 80GB；
  - 70B 模型使用四张 A100 80GB；
  - InfiniteBench、RULER、longbook_sum_eng 等附加实验使用四张 A100 80GB。
- 论文给出部分推理时长，例如 Needle-in-a-Haystack 中 Full Model 在 50k/100k 下的推理时间，以及 longbook_sum_eng 的推理时间。
- **未明确报告**总 GPU 小时、总能耗或完整实验运行时长。由于 D₂O 无需微调，训练算力为 0；算力主要用于推理评估。

### 5. 实验数量与充分性

- 实验规模较大，覆盖：
  - 多个模型家族与规模：Llama-1/2/3、Falcon、Mistral、Code-Llama、Llama-3.1；
  - 多类任务：推理、长文档 QA、摘要、代码、事实检索、语言建模、多轮对话、100K+ 超长上下文；
  - 多压缩比：20%、40%、60%、80%、100% 等；
  - 多组消融：层级别操作、EMA 阈值、特征选择（K/V/KV）、平均合并 vs 加权合并、N:M 比例、β 超参数、缓存分配策略、组件消融；
  - 效率实验：吞吐、最大 batch size、prompt encoding 开销、不同模型规模延迟。
- **充分性**：整体较充分，能支撑“多模型、多任务、多预算下优于逐出类基线”的结论；消融实验也较系统地验证了各组件贡献。
- **客观性与公平性**：
  - 多数主实验在相同 KV cache 预算下比较，使用官方 benchmark 和统一指标，较公平。
  - 但部分附加基线结果直接引用其他论文（如 PyramidKV 设置下的部分对比），未完全统一复现。
  - 部分附加实验样本较少，例如 longbook_sum_eng 仅测试前 20 个样本。
  - 未报告多次运行的均值/方差或统计显著性检验。
  - 任务以英文 benchmark 为主，未系统覆盖多语言、安全性、事实一致性等维度。

### 6. 主要结论与发现

- 在相同压缩预算下，D₂O 在 CoQA、GSM8K、TruthfulQA 等推理任务上通常优于 StreamingLLM、H2O、RoCo 等基线，尤其在低预算下优势明显。
- 在 LongBench 20% KV cache 预算下，D₂O 在多数任务上接近 Full Model，并优于逐出类基线；在 Llama-3-8B 等模型上提升较明显。
- 在 Needle-in-a-Haystack 中，D₂O 显著优于 StreamingLLM、H2O、SnapKV、CaM，缩小了与 Full Model 的差距；缓存预算 8192 时 50k/100k 平均准确率分别达 94.48/91.88。
- 在 PG-19 长序列建模中，D₂O 取得比逐出类方法更低的 NLL/PPL，说明能更好利用长距离依赖。
- 吞吐方面，D₂O 支持更大 batch size，在 2048+8192 设置下达到 Full Model 的约 3.04× 吞吐；与 H2O 吞吐接近，但生成质量更好。
- 消融表明层级别动态分配、EMA 阈值、加权合并均有效；去掉任一组件性能下降，去掉两者后仍略优于纯逐出的 H2O。
- TruthfulQA 上 D₂O 有时超过 Full Cache，作者解释为压缩和合并可去除无关 token，减少干扰。

### 7. 优点

- **两级动态压缩思路清晰**：层级别按注意力密度分配预算，token 级别逐出加补偿，针对现有方法两个信息损失来源。
- **免训练、即插即用**：无需微调，适合不同 LLM 架构和下游任务，部署成本较低。
- **兼容性强**：token 逐出部分可与任意逐出策略结合；只对 key 计算相似度并共享给 value，计算开销较小。
- **补偿机制设计较细**：EMA 阈值动态判断是否召回，加权合并避免平均合并的特征分散，减少误合并噪声。
- **实验覆盖较广**：多模型、多任务、多压缩比、多消融，并包含 100K+ 超长上下文和吞吐分析。
- **效率与质量兼顾**：在显著压缩 KV cache 的同时保持较高生成质量，吞吐提升最高约 3×。
- **提供理论分析**：附录用信息论和拉格朗日乘子说明动态分配优于统一压缩，尽管依赖一定假设。

### 8. 不足与局限

- **层级别假设的泛化风险**：方法基于“浅层注意力密集、深层稀疏”的观察，但不同任务、模型、层数下该模式可能变化；使用 prompt 阶段方差分配缓存，生成阶段注意力分布变化时未必最优。
- **合并可能引入语义噪声**：相似度高的 token 不一定语义可合并，错误合并可能影响事实性或推理；EMA 阈值和 β、N:M 比例需要调参。
- **额外开销**：虽然论文显示相似度计算和合并开销较小，但仍比纯逐出方法多计算；短序列或低压缩比下收益可能有限。
- **评估覆盖限制**：以英文 benchmark 为主，未系统评估多语言、安全性、事实一致性、对抗输入等；部分附加实验样本少，缺少误差棒和统计显著性。
- **基线公平性部分受限**：部分附加对比直接引用其他论文结果，未全部在统一环境下复现；不同实现的 kernel、批处理策略可能影响吞吐比较。
- **理论分析假设较强**：信息保留函数形式、熵与方差关系、边际信息增益平衡等均为建模假设，实际模型未必完全满足。
- **未与量化、蒸馏、高效注意力等正交压缩技术组合实验**：论文在结论中将其列为未来工作。
- **资源报告不完整**：未给出总 GPU 小时、能耗和完整实验运行成本，难以评估实际部署总成本。

（完）
