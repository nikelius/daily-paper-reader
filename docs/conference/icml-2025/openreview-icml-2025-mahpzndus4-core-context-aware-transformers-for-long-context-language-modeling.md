---
title: Core Context Aware Transformers for Long Context Language Modeling
title_zh: 用于长上下文语言建模的核心上下文感知Transformer
authors: "Yaofo Chen, Zeng You, Shuhai Zhang, Haokun Li, Yirui Li, Yaowei Wang, Mingkui Tan"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/chen25cg/chen25cg.pdf"
tags: ["query:genai-llm"]
score: 9.0
evidence: 面向长上下文窗口的核心上下文感知注意力机制
tldr: 针对长上下文大语言模型中冗余上下文既损害表示性能又带来额外计算与存储开销的问题，论文提出即插即用的核心上下文感知注意力机制。该方法包含全局感知池化与动态压缩两个互补模块，对输入令牌分组并压缩冗余信息，从而高效建模长上下文。实验表明其在长上下文语言建模上取得更优表现并降低开销，为Transformer长上下文窗口管理提供了可复用方案。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-mahpzndus4
canonical_id: "work:710928d26d275f46390c071f"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/chen25cg/chen25cg.pdf"
official_link: "https://proceedings.mlr.press/v267/chen25cg.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-mahpzndus4/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 493, \"height\": 391}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-mahpzndus4/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 499, \"height\": 402}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-mahpzndus4/fig-003.webp\", \"caption\": \"\", \"page\": 18, \"index\": 3, \"width\": 6240, \"height\": 2738}]"
motivation: 上下文长度增至128K时冗余信息增多，损害表示性能并带来不必要的计算与存储开销。
method: 提出即插即用的核心上下文感知注意力，含全局感知池化分组令牌与动态压缩两个互补模块。
result: 在长上下文语言建模任务上提升表示效果，同时减少冗余带来的计算与存储负担。
conclusion: 为Transformer长上下文建模提供了一种高效可插拔的上下文压缩与窗口管理思路。
---

## 摘要
基于Transformer的大型语言模型（LLMs）在大量任务中取得了显著成功，这主要归功于自注意力机制，该机制要求一个token将所有前序token视为其上下文来计算注意力。然而，当上下文长度L变得非常大（例如128K）时，上下文中潜在冗余信息的数量往往会增加。冗余上下文不仅会妨碍建模表示性能，还会带来不必要的计算和存储开销。本文提出一种即插即用的核心上下文感知（CCA）注意力用于高效长上下文建模，包含两个互补模块：1）全局性感知池化模块将输入token分组，并依据其重要性动态地将每组压缩为一个核心token。通过这种方式，我们的方法在学习过程中自动聚焦并强化核心上下文，同时减少冗余，从而实现有效的长期依赖建模。2）局部性保持模块引入相邻token以保留局部上下文，用于细节表示。值得注意的是，我们的CCA-Attention能够以极小的微调成本替换现有LLM中的自注意力模块。大量实验结果表明，我们的方法在长上下文建模和计算效率方面均优于最先进方法。

## Abstract
Transformer-based Large Language Models (LLMs) have exhibited remarkable success in extensive tasks primarily attributed to self-attention mechanism, which requires a token to consider all preceding tokens as its context to compute attention. However, when the context length L becomes very large (e.g., 128K), the amount of potentially redundant information in the context tends to increase. The redundant context not only hampers the modeling representation performance but also incurs unnecessary computational and storage overhead. In this paper, we propose a plug-and-play Core Context Aware (CCA) Attention for efficient long-context modeling, comprising two complementary modules: 1) Globality-aware pooling module groups input tokens and dynamically compresses each group into one core token based on their significance. In this way, our method automatically focuses and strengthens core context while diminishing redundancy during the learning process, leading to effective long-term dependency modeling. 2) Locality-preserving module incorporates neighboring tokens to preserve local context for detailed representation. Notably, our CCA-Attention is able to replace the self-attention module in existing LLMs with minimal fine-tuning cost. Extensive experimental results show the superiority of our method in both long-context modeling and computational efficiency over state-of-the-art methods.

---

## 论文详细总结（自动生成）

## 1. 核心问题与研究动机

- **长上下文自注意力的根本瓶颈**：Transformer LLM 的自注意力要求每个 token 关注全部前序 token，计算与存储复杂度随上下文长度 \(L\) 呈二次或线性缓存增长。当 \(L\) 达到 128K 时，全注意力在预填充延迟、KV cache 内存和吞吐上代价极高。
- **上下文冗余问题**：论文指出自然语言长上下文中并非所有 token 对当前 token 的表示同等重要。注意力分数通常高度稀疏，少数“核心上下文”获得高注意力，大量“冗余上下文”贡献较小，却仍参与计算和存储。
- **现有高效注意力方法的不足**：StreamingLLM、LM-Infinite 等只保留初始/末尾或局部 token；MInference 等使用预定义稀疏模式。这些方法可能丢弃任意位置的关键信息，难以保证每个 token 都能与所有前序 token 进行信息交换。
- **论文目标**：提出一种即插即用的 **Core Context Aware Attention（CCA-Attention）**，在降低冗余和计算开销的同时，尽量保持长上下文中的全局信息交换能力，并能以较小微调成本替换现有 LLM 的自注意力模块。

## 2. 方法论

### 2.1 核心思想

CCA-Attention 由两个互补模块组成：

1. **Globality-aware pooling module（全局性感知池化模块）**：将输入 token 分组，并根据组内重要性动态压缩为少量“核心 token”，用核心 token 进行全局注意力计算，从而降低冗余和计算量。
2. **Locality-preserving module（局部性保持模块）**：保留每个 query 附近若干 token 的细粒度局部注意力，弥补全局池化对局部细节的损失。
3. **可微分融合**：将全局核心 token 的 key/value 与局部邻居 token 的 key/value 拼接后共同做 softmax 注意力，使输出同时包含全局粗粒度和局部细粒度信息。

### 2.2 关键技术细节与公式流程

- 输入序列 \(X=[x_1;\dots;x_L]\in\mathbb{R}^{L\times d}\)，分组大小为 \(g\)，组数 \(m=\lfloor L/g\rfloor\)。
- 第 \(i\) 组为 \(X^G_{I_i}\in\mathbb{R}^{g\times d}\)。使用组内最后一个 token 的 query \(Q_{ig}\) 评估组内各 token 重要性，生成一个核心 token：
  \[
  c_i=\mathrm{softmax}\left(\frac{Q_{ig}K'^{\top}_{I_i}}{\sqrt{d}}\right)X^G_{I_i}
  \]
  其中 \(K'_{I_i}=X^G_{I_i}W_K\)。所有核心 token 构成 \(C=[c_1;\dots;c_m]\in\mathbb{R}^{m\times d}\)。
- 全局模块使用核心 token 生成 key/value：
  \[
  K_G=CW_K,\quad V_G=CW_V
  \]
  对第 \(i\) 个 query，只取到 \(j=\max(0,\lfloor(i-s)/g\rfloor)\) 的核心 token，其中 \(s\) 为局部窗口大小。
- 局部模块对每个 query 保留最近至少 \(s\) 个 token，并做窗口对齐：
  \[
  k=\max(1,i-s-((i-s)\bmod g))
  \]
  局部 key/value 为 \(K_L=XW_K,\ V_L=XW_V\)，取 \([K_{L,k};\dots;K_{L,i}]\) 和对应 value。
- 最终注意力：
  \[
  \mathrm{Att}_i=\mathrm{softmax}\left(\frac{Q_i[\tilde K_{G,T_i};\tilde K_{L,U_i}]^\top}{\sqrt{d}}\right)
  [\tilde V_{G,T_i};\tilde V_{L,U_i}]
  \]
  即将全局核心 token 与局部邻居 token 的 key/value 拼接后统一注意力。
- **参数共享**：全局与局部模块共享 \(W_Q,W_K,W_V\)，不引入额外投影参数，因此可直接替换原自注意力。
- **训练策略**：支持从零训练、全参数微调、仅微调 \(W_Q,W_K,W_V\) 的局部微调。论文默认采用连续预训练/全参数微调，并指出局部微调也可取得接近效果。
- **复杂度**：
  - 固定长度任务：\(O(Lm+Ls)\)，当 \(m\) 为常数时近似线性。
  - 自回归生成：\(O(L^2/g+Ls)\)。
  - KV cache：由全注意力的 \(O(L)\) 降为 \(O(L/g+s)\)。
- **理论性质**：补充材料 Proposition 1 说明 CCA-Attention 在因果掩码下仍满足“前序 token 到后续 token 的可达性”，即每个 token 可通过核心 token 或局部 token 访问所有前序信息。

## 3. 实验设计

### 3.1 数据集与 Benchmark

- **训练数据**：SlimPajama，用于将 LLaMA2-7B 等模型连续预训练/微调到 32K、80K 等长上下文。
- **LongBench-E**：双语、多任务长上下文理解 benchmark，覆盖单文档 QA、多文档 QA、摘要、Few-shot Learning、合成任务、代码等 6 大类；LongBench-E 对长度分布做了更均衡采样，但文中说明 95% 测试样本长度小于 31K。
- **多文档 QA EM Score**：基于 Lost in the Middle 的多文档问答设置，测试 4K、8K、16K、32K、64K、128K 长度下的精确匹配分数。
- **RULER**：补充实验，测试 8K、16K、32K、64K 长上下文建模能力。
- **MMLU**：5-shot 多选 QA，评估通用知识/推理能力。
- **Proof-pile PPL**：补充实验中的长上下文语言建模困惑度评估。
- **效率指标**：首 token 延迟 FTL、解码阶段 token 间延迟 ITL、KV cache 内存占用。

### 3.2 对比方法

- **Vanilla Self-Attention**：原始全注意力模型。
- **StreamingLLM**：保留 attention sink 与近期 token 的流式注意力。
- **LM-Infinite**：局部窗口加全局 token 的免训练长度外推方法。
- **MInference**：基于动态稀疏模式的预填充加速方法。
- **LongLoRA / S2-Attention**：补充实验中与训练型高效注意力方法比较。
- **消融对比**：mean pooling、max pooling、不同 group size \(g\)、不同 local window size \(s\)、部分微调 vs 全参数微调。

### 3.3 主要实验设置

- 主模型：LLaMA2-7B-32K、LLaMA2-7B-80K、LLaMA3.1-8B-Instruct-128K、Qwen2.5-7B-128K。
- 将原模型中的全自注意力替换为 CCA-Attention，并进行连续预训练/微调。
- 基线方法尽量使用官方实现与官方推荐设置，例如 StreamingLLM 的 attention sink=4、context size=2000；LM-Infinite 的 local branch=1024、global branch=16；MInference 使用官方配置。

## 4. 资源与算力

- 论文明确提到训练使用 **8×A800 GPU**，micro-batch size 为 1，梯度累积为 8，共训练 **1000 steps**。
- 训练 token 量：32K 上下文约需 **2.10B tokens**，80K 上下文约需 **5B tokens**。
- 效率测试主要在 **单张 A800 GPU** 上进行；128K 上下文的首 token 延迟测试使用 **两张 A800 GPU**。
- 论文未明确报告总 GPU 小时数、总能耗、完整训练 wall-clock 时间，也未给出不同模型规模下的详细算力预算。

## 5. 实验数量与充分性

- **实验组数较多**：包括 LongBench-E 上两组模型族对比、4K–128K 多文档 EM、RULER 8–64K、MMLU、LongLoRA 对比、效率测试、推理灵活性实验、池化策略消融、group size 消融、local window 消融、微调策略消融、训练收敛曲线等，约十余组主实验与消融实验。
- **覆盖较全面**：同时评估了长上下文理解、多文档检索式 QA、通用多选 QA、语言建模 PPL、预填充延迟、解码延迟和 KV cache 内存。
- **客观性较好之处**：基线多采用官方实现和公开配置；效率与精度同时报告；消融实验覆盖了关键超参数和池化策略。
- **公平性需注意**：
  - CCA-LLM 需要额外的连续预训练/微调，而 StreamingLLM、LM-Infinite、MInference 主要是免训练推理方法；因此精度对比并非完全同等训练预算下的比较。
  - 论文虽然与 LongLoRA 这一训练型方法做了补充比较，但训练型高效注意力基线仍较少。
  - 多数结果未报告多次运行的均值/方差或统计显著性检验。
  - LongBench-E 多数样本短于 31K，真正 128K 的评估主要依赖多文档 EM；RULER 仅到 64K。
- **总体判断**：实验在 7B/8B 规模和多任务、多长度上较充分，能支持“优于现有高效注意力基线且显著加速”的结论；但对更大模型、更多训练型基线、生成质量和统计稳健性的覆盖仍有限。

## 6. 主要结论与发现

- CCA-Attention 能作为即插即用模块替换现有 LLM 的自注意力，并以较小微调成本适配长上下文。
- 在 LongBench-E 上，CCA-LLM 在高效注意力方法中表现领先；与全注意力相比平均分接近或略低，但在部分任务和极长上下文场景中更优。
- 在 128K 多文档 QA 上，CCA-LLM 的 EM 为 32.0，高于全注意力 30.3 和 MInference 28.9，说明压缩冗余有助于极长上下文检索。
- 效率提升显著：128K 上下文预填充延迟从全注意力 124.85s 降至 15.89s，约 **7.9× 加速**；KV cache 显著降低。
- 消融表明：基于注意力的加权池化优于 mean/max pooling；group size 越小精度越高但延迟越大；local window 越大 PPL 越低但计算更高；全参数微调优于仅微调投影参数。
- 推理时可通过调整 \(g\) 和 \(s\) 在延迟与精度之间动态折中，适合不同流量场景。

## 7. 优点

- **即插即用**：输入输出维度和参数维度与原自注意力兼容，不引入额外投影参数，便于替换现有 LLM。
- **兼顾全局与局部**：全局池化压缩冗余，局部窗口保留细粒度信息，避免单纯稀疏模式丢弃关键 token。
- **动态重要性池化**：用组内注意力权重聚合核心 token，比固定稀疏模式或 mean/max pooling 更灵活。
- **理论支撑**：给出可达性分析，说明压缩后仍保持前序 token 信息可达。
- **效率收益全面**：同时降低预填充延迟、解码延迟和 KV cache 内存，而不仅是加速预填充。
- **推理灵活**：训练一次后可通过调整 \(g,s\) 生成不同延迟—精度折中的模型变体。
- **实验较扎实**：覆盖多个模型族、多个长上下文 benchmark、多种长度和关键消融。

## 8. 不足与局限

- **训练成本与比较公平性**：CCA 需要额外连续预训练/微调，而多数高效注意力基线为免训练方法；精度对比不完全等价于相同训练预算下的比较。
- **模型规模覆盖有限**：主要验证 7B/8B 模型，13B 仅用于 MMLU 补充实验，未验证 70B 或更大模型上的可扩展性。
- **长上下文评估仍有缺口**：LongBench-E 多数样本小于 31K；128K 仅用多文档 EM 评估；RULER 只到 64K；缺少多轮对话、长文生成、代码长文、复杂推理等更全面的 128K 任务。
- **方法假设风险**：用组内最后一个 token 的注意力评估组内重要性，可能在部分任务或位置分布下产生偏差；固定分组和局部窗口对某些结构或任务未必最优。
- **信息损失风险**：核心 token 压缩和局部窗口之外的信息仍可能被弱化，对需要精确检索或细粒度对齐的任务存在风险。
- **实现依赖**：效率优势依赖 Triton 自定义算子实现；实际部署吞吐还受 batch、硬件和 kernel 优化影响，论文未给出完整 serving 场景评测。
- **统计稳健性不足**：未报告多次运行方差

、置信区间或显著性检验，导致部分小幅领先的稳定性难以判断；同时缺少失败案例与误差分析，难以定位方法在哪些样本或任务上失效。
- **超参数与部署敏感性**：group size \(g\)、local window \(s\) 的最优取值依赖任务长度、数据分布和硬件条件；论文虽给出折中曲线，但未系统分析不同 batch size、并发量、序列长度分布下的 serving 吞吐、显存碎片和尾延迟。
- **基线覆盖仍可扩展**：未与 FlashAttention/FlashDecoding 等纯 kernel 加速方法、其他可训练稀疏/线性注意力、检索增强或外部记忆机制进行系统比较；免训练基线与训练型方法混比时，需更明确标注训练预算与调参预算。
- **评测污染与外推风险**：长上下文 benchmark 可能存在训练数据重叠；128K 外推能力、位置编码适配、跨领域鲁棒性以及多轮对话中的长程一致性验证仍不足。
- **方法细节的潜在偏差**：核心 token 由组内最后一个 query 的注意力权重决定，若组内语义异质或关键 token 位于组首/组中，池化可能产生偏置；固定分组边界也可能割裂跨组实体、指代或结构化片段。
- **可复现性门槛**：效率优势依赖自定义 Triton 算子与特定训练配置；若 kernel、数据配比和训练细节未完全开源，复现精度与加速比存在工程门槛。

## 9. 总体评价与适用性

- **贡献定位**：论文的核心贡献不是提出全新的注意力范式，而是给出一种低侵入、可训练、兼顾全局压缩与局部精度的长上下文注意力替换方案；其工程价值与可部署性较强。
- **证据强度**：在 7B/8B 规模、多类长上下文任务和效率指标上，实验足以支持“CCA 在精度接近全注意力的同时显著降低 128K 预填充延迟与 KV cache”的主要主张；但对更大模型、训练型基线公平比较、统计显著性和完整 serving 场景的证据仍偏中等。
- **适用场景**：适合需要将现有 LLaMA/Qwen 类模型低成本扩展到 32K–128K、且对预填充延迟和显存敏感的场景，如长文档问答、多文档检索式 QA、长上下文摘要；对需要精确逐 token 对齐、长文生成一致性或极细粒度检索的任务，应谨慎评估压缩带来的信息损失。
- **实践建议**：部署时可先按目标长度和流量选择 \(g,s\) 的折中配置；若算力允许，优先全参数连续预训练，若追求低成本可仅微调 QKV 投影；上线前应在目标领域数据上做长度分层评测，并监控 128K 附近的精度衰减。
- **研究启示**：后续工作可进一步探索自适应分组/动态窗口、跨层共享核心 token、与 FlashAttention 类 kernel 的联合优化，以及在 70B 以上模型和真实 serving 并发下的系统评测。

（完）
