---
title: "DCIS: Efficient Length Extrapolation of LLMs via Divide-and-Conquer Scaling Factor Search"
title_zh: DCIS：通过分治缩放因子搜索实现LLMs的高效长度外推
authors: "Lei Yang, Shaoyang Xu, Jianxiang Peng, Shaolin Zhu, Deyi Xiong (德意 熊)"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.767.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 通过RoPE缩放因子搜索扩展Transformer上下文窗口
tldr: 基于Transformer的大模型因训练成本高昂而上下文长度受限，现有通过调整RoPE缩放因子并微调来扩展窗口的方法又受困于初始化不佳，导致微调成本上升与目标长度性能下降。本文提出分治增量搜索（DCIS）算法，系统地确定更优的缩放因子，并据此进一步微调。实验表明该方法能更有效地扩展上下文长度。该框架为RoPE类长上下文扩展提供了新的调优思路。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.767
canonical_id: "work:71dab0b49afcf436fdcf703f"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main767/fig-001.webp\", \"caption\": \"\", \"page\": 6, \"index\": 1, \"width\": 784, \"height\": 334}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main767/fig-002.webp\", \"caption\": \"\", \"page\": 14, \"index\": 2, \"width\": 825, \"height\": 283}]"
motivation: Transformer大模型上下文长度受训练成本限制，且RoPE缩放因子初始化不佳会抬高微调成本并损害目标长度性能。
method: 提出分治增量搜索算法，策略性地确定更优的RoPE缩放因子，并据此进行后续微调。
result: 实验表明使用搜索到的缩放因子微调能更有效地扩展上下文长度并降低成本。
conclusion: 为基于RoPE的长上下文扩展提供了新的参数搜索与微调框架。
---

## 摘要
基于Transformer架构的大语言模型（LLMs）通常由于训练成本高昂而使其上下文长度受限。近期进展通过调整RoPE的缩放因子并进行微调来扩展上下文窗口。然而，这些因子的次优初始化会导致微调成本增加，并降低在目标长度上的性能。为应对这些挑战，我们提出了一种新颖的基于RoPE的微调框架，其有别于传统的缩放因子搜索。具体而言，我们提出了一种分治增量搜索（Divide-and-Conquer Incremental Search, DCIS）算法，能够策略性地确定更优的缩放因子。利用所确定的缩放因子进行进一步微调，可有效扩展LLMs的上下文窗口。实证结果表明，我们的方法不仅能够缓解在扩展目标长度上的性能衰减，还能使模型在短上下文上微调并泛化到长上下文，从而降低微调成本。通过DCIS获得的缩放因子甚至无需微调也能有效发挥作用。对搜索空间的进一步分析表明，与其他方法相比，DCIS实现了两倍的搜索效率。我们还考察了DCIS中所使用的非严格递增缩放因子的影响，并评估了LLMs在不同上下文长度下的通用能力。

## Abstract
Large language models (LLMs) based on the Transformer architecture usually have their context length limited due to the high training cost. Recent advancements extend the context window by adjusting the scaling factors of RoPE and fine-tuning. However, suboptimal initialization of these factors results in increased fine-tuning costs and reduced performance at target length. To address these challenges, we propose a novel RoPE-based fine-tuning framework that diverges from conventional scaling factors search. Specifically, we present a D ivide-and- C onquer I ncremental S earch (DCIS) algorithm that strategically determines the better scaling factors. Further fine-tuning with the identified scaling factors effectively extends the context window of LLMs. Empirical results demonstrate that our methodology not only mitigates performance decay at extended target lengths but also allows the model to fine-tune on short contexts and generalize to long contexts, thereby reducing the cost of fine-tuning. The scaling factors obtained through DCIS can even perform effectively without fine-tuning. Further analysis of the search space reveals that DCIS achieves twice the search efficiency compared to other methods. We also examine the impact of the non-strictly increasing scaling factors utilized in DCIS and evaluate the general capabilities of LLMs across various context lengths.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：Transformer 大模型因自注意力二次复杂度，预训练上下文通常受限（如 Llama2 为 4096 token）；推理超出训练长度时性能明显下降。
- **现有路线**：通过调整 RoPE 旋转频率的缩放因子（如 PI、YaRN、LongRoPE、CLEX）并配合微调来扩展上下文窗口。
- **核心痛点**：
  - 缩放因子初始化不佳，导致微调成本高；
  - 在目标长度上仍出现性能衰减；
  - 在短上下文微调后泛化到长上下文的能力不足；
  - 传统方法多假设缩放因子随频率降低而严格递增，可能限制搜索空间。
- **整体含义**：论文提出一种“先搜索更优 RoPE 缩放因子，再微调”的框架，试图以更低成本实现 LLM 长度外推，并让短上下文微调模型更好泛化到长上下文。

## 2. 方法论

- **核心思想**：不直接采用线性或严格递增的缩放因子，而是通过**分治增量搜索（DCIS）**在目标长度上迭代寻找更优的 RoPE 缩放因子；搜索得到的因子可用于微调，也可在无微调时直接推理。
- **问题建模**：将 RoPE 每个频率维度的缩放因子表示为序列 \([\lambda_0,\lambda_1,\dots,\lambda_{d/2-1}]\)，通过调整 \(\lambda_i\) 改变旋转频率，从改善长上下文建模。
- **DCIS 流程**：
  - 将缩放因子序列按维度分段，采用分治策略逐段优化；未被处理的段保持当前值。
  - 对当前段，在给定范围 \([l,r]\) 内均匀取 \(C\) 个增量值：  
    \(Values[k]=R_l+step\times k,\ step=(R_r-R_l)/(C-1)\)。
  - 将增量值加到当前段缩放因子上，计算目标长度下的 PPL；选择 PPL 最低的增量更新该段。
  - 用最低的 \(C/3\) 个增量值确定下一层搜索范围，并向外扩展一步以避免局部最优。
  - 若某增量导致 PPL 大于 100，则视为无效并丢弃。
  - 逐层缩小段长，直到完成所有缩放因子的细化搜索。
- **关键优化**：
  - 以 YaRN 的缩放因子作为搜索起点；
  - 优先更新高维/低频相关缩放因子，加快收敛；
  - 允许缩放因子**非严格递增**，形成自适应缩放因子（ASF），不强制预设单调路径。
- **微调阶段**：使用搜索得到的缩放因子初始化，再按 YaRN 类似协议微调，以扩展上下文窗口。
- **搜索效率**：论文给出的搜索空间为 \((d-2)\times C\)，Llama2-7B 默认约 \(126\times10=1260\)；LongRoPE 的进化搜索为 \(T\times P=40\times64=2560\)，约为其两倍搜索效率。

## 3. 实验设计

- **模型**：Llama2-7B、Llama3-8B、Mistral-7B-v0.1。
- **主要目标长度**：64k；另有无微调场景下的 128k 搜索实验。
- **数据集/评测**：
  - **Proof-pile**：10 个长度至少 128k 的样本，计算不同推理长度下的 PPL；
  - **Passkey**：每个长度 50 次测试，评估长上下文检索/召回；
  - **PG19**：用于无微调 PPL 评测及微调数据切分（4k/16k/64k）；
  - **LongBench**：长上下文下游任务，包括单文档 QA、多文档 QA、摘要、Few-shot、合成任务、代码等；
  - **Open LLM Leaderboard**：ARC-c、Hellaswag、MMLU、TruthfulQA，评估短上下文通用能力。
- **对比方法**：
  - PI、CodeLlama、YaRN、CLEX、LongRoPE；
  - 部分实验对比 InfLLM（基于检索/分块的长上下文方法）。
- **微调设置**：学习率 \(2\times10^{-5}\)，400 步；4k/16k/64k 的 batch size 分别为 512/64/32；DCIS 搜索初始范围 \([-5,5]\)，每段 \(C=10\)。
- **实验类型**：
  - 主实验：PPL 与 passkey；
  - 无微调实验：直接应用搜索到的缩放因子；
  - ASF 消融：将 LongRoPE 改为非严格递增；
  - 超参数敏感性：初始范围与 \(C\)；
  - 优化目标替换：PPL 替换为 LongPPL；
  - 微调步数对比：100/200/400 步；
  - 通用能力评测：LongBench 与 Open LLM Leaderboard。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、GPU 数量、总训练时长、搜索阶段实际耗时或能耗。
- 仅报告了微调相关超参数：学习率、batch size、400 步，以及不同长度对应的 batch size。
- 因此无法从文中准确评估实际算力开销；只能推断 DCIS 需要额外的目标长度推理搜索成本，但论文未量化该成本。

## 5. 实验数量与充分性

- **实验规模**：
  - 主 PPL 表覆盖 9 组方法/配置；
  - passkey 曲线覆盖 7 种模型配置；
  - 无微调 PPL 覆盖 Llama2 64k/128k、Llama3 64k、Mistral 64k 四类场景；
  - LongBench 对比 6 种方法；
  - Open LLM Leaderboard 对比 7 种配置；
  - 另有超参数敏感性、ASF、LongPPL、微调步数、短长度 PPL 等消融。
- **充分性**：
  - 覆盖多模型、多数据集、多评测维度，主实验和消融较丰富；
  - 对搜索效率、非严格递增因子、无微调泛化、通用能力均有考察。
- **局限**：
  - 并非所有基线都在所有模型上完整对比，部分实验仅基于 Llama2-7B；
  - 下游长上下文任务上不同方法互有胜负，DCIS 优势主要体现在 PPL 和 passkey，LongBench 上并非全面领先；
  - 不同方法的微调数据量/长度并不完全一致（如 CodeLlama 500B、CLEX 2.5B、YaRN/DCIS 0.4B/0.8B），严格等资源公平性有限；
  - 搜索开销、实际 wall-clock 效率未报告，搜索空间比较偏理论参数计数。

## 6. 主要结论与发现

- DCIS 搜索到的缩放因子可有效缓解模型在目标长度上的 PPL 和 passkey 性能衰减。
- 在短上下文（如 4k、16k）上微调后，DCIS 能较好泛化到 64k，降低长上下文微调的数据、内存和时间成本。
- 即使**不进行微调**，DCIS 搜索到的缩放因子在 64k、128k 等长度上仍能改善 PPL，并在 Llama2、Llama3、Mistral 上表现稳定。
- 非严格递增的缩放因子（ASF）优于严格单调递增约束；将 LongRoPE 改为 ASF 后 PPL 和 passkey 也有改善。
- DCIS 的搜索空间约为进化搜索的一半，论文称搜索效率约为两倍。
- 通用能力评测中未观察到明显退化，但不同方法在 LongBench 和 Open LLM Leaderboard 上差异不大，最优方法因任务而异。
- 超参数在合理范围内较鲁棒；将优化目标从 PPL 换成 LongPPL 也能得到有效缩放因子。

## 7. 优点

- **方法新颖性**：将分治、增量搜索与 RoPE 缩放因子优化结合，突破严格递增缩放因子的限制。
- **成本意识**：强调短上下文微调泛化到长上下文，并支持无微调直接使用搜索因子，具有实际部署价值。
- **搜索效率**：分治逐段搜索显著缩小搜索空间，且给出与进化搜索的对比。
- **实验较全面**：覆盖 PPL、passkey、LongBench、通用能力、无微调、ASF、超参数、优化目标替换等多个维度。
- **可扩展性**：搜索目标可替换为 LongPPL，框架具有一定通用性。
- **工程细节充分**：给出算法伪代码、分段策略、增量取值、范围更新和避免局部最优的具体做法。

## 8. 不足与局限

- **算力与成本报告不足**：未给出 GPU 型号/数量/时长、搜索阶段耗时和能耗，难以评估实际效率。
- **模型能力依赖**：附录指出在 Phi-3-mini-4k-instruct 上搜索 128k 时 PPL 仍约 70，说明搜索算法对模型自身外推能力有要求，不能一次性跨越过大缩放范围。
- **评测覆盖有限**：主实验集中在 7B/8B 模型和 64k 目标；128k 仅少量无微调实验，未充分验证更极端长度。
- **下游任务优势不绝对**：LongBench 上 DCIS 并非全面最优，部分子任务低于 YaRN/LongRoPE；通用能力评测差异也较小。
- **公平性风险**：不同基线微调数据量、微调长度不一致；DCIS 额外搜索成本未计入总成本比较。
- **理论分析较有限**：对为何非严格递增因子有效、搜索收敛性、PPL 与下游能力关系缺乏深入理论解释。
- **超参数敏感性实验信息量有限**：表 3/4 中 PPL 几乎相同，虽说明鲁棒，但也削弱了对参数影响的细致分析。
- **应用限制**：搜索依赖目标长度上的推理和 PPL 计算；对超长目标、不同架构或极小模型可能需要重新调整搜索范围与策略。

（完）
