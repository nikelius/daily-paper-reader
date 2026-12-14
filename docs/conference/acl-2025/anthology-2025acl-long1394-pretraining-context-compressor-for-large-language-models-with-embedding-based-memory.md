---
title: Pretraining Context Compressor for Large Language Models with Embedding-Based Memory
title_zh: 基于嵌入记忆的大语言模型上下文压缩器预训练
authors: "Yuhong Dai, Jianxun Lian, Yitian Huang, Wei Zhang, Mingyang Zhou, Mingqi Wu, Xing Xie, Hao Liao"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.1394.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 面向大模型长上下文推理的嵌入式上下文压缩方法
tldr: 长上下文处理对大模型应用至关重要，但在边缘计算等资源受限环境中推理成本高昂。本文提出解耦的压缩器-大模型框架，通过文本重建与补全任务预训练上下文压缩器，将长上下文浓缩为紧凑嵌入表示，同时保持下游模型配置不变。实验系统考察了预训练、压缩率、效率与跨模型适应性，表明该方法能在显著降低成本的同时保留关键上下文信息，为上下文管理提供了实用方案。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.1394
canonical_id: "work:e1f2c2303559749d6cf55cc4"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1394/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 461, \"height\": 527}]"
motivation: 长上下文推理在资源受限环境下成本高昂，需要在不改动下游模型的前提下压缩上下文。
method: 提出解耦的压缩器-大模型框架，用重建与补全任务预训练嵌入式上下文压缩器。
result: 实验考察预训练、压缩率与效率，表明可在降低成本的同时保留关键上下文信息。
conclusion: 为高效长上下文处理与上下文管理提供了可迁移的压缩方案。
---

## 摘要
大语言模型（LLMs）中长上下文的高效处理对于检索增强生成和上下文学习等实际应用至关重要，尤其是在边缘计算等资源受限环境中。本文探索基于嵌入的上下文压缩，以降低推理成本，同时保持下游 LLM 配置不变。我们提出了一种解耦的压缩器-LLM 框架，在文本重建和补全任务上进行预训练，旨在在浓缩的嵌入表示中有效保留关键上下文信息。我们的大量实验研究了预训练、模型配置、压缩率、跨任务效率以及对各种 LLM 的适应性。结果表明，我们的方法在三个领域和八个数据集上优于有竞争力的基线，同时可适应不同的下游 LLM。我们发现，充分的预训练和精心选择的压缩率（如 4 倍和 16 倍）使轻量级压缩器能够在准确性和速度之间取得良好平衡。这些发现凸显了基于嵌入的压缩在提升 LLM 效率方面的潜力，并推动了该领域的进一步研究。

## Abstract
Efficient processing of long contexts in large language models (LLMs) is essential for real-world applications like retrieval-augmented generation and in-context learning, especially in resource-constrained environments such as edge computing. This paper explores the embedding-based context compression to reduce inference costs while preserving the downstream LLM configurations. We propose a decoupled compressor-LLM framework, pretrained on text reconstruction and completion tasks, designed to effectively preserve essential contextual information within condensed embedding representations. Our extensive experiments investigate pretraining, model configurations, compression rates, efficiency across tasks, and adaptability to various LLMs. Results demonstrate that our approach outperforms competitive baselines in three domains and across eight datasets while being adaptable to different downstream LLMs. We find that thorough pretraining and carefully selected compression rates, such as 4x and 16x, enable a lightweight compressor to achieve a good balance between accuracy and speed. These findings underscore the potential of embedding-based compression to enhance LLM efficiency and motivate further research in this area.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义
- **研究动机**：LLM 处理长上下文在 RAG、上下文学习、长期记忆/角色扮演等场景中很重要，但推理计算成本随序列长度近似二次增长，对边缘设备等资源受限环境不友好。
- **技术背景**：现有上下文压缩分两类：显式压缩（删除冗余 token，如 Selective Context、LLMLingua-2）和隐式压缩（将上下文压成稠密嵌入/记忆槽，如 AutoCompressor、xRAG、ICAE）。隐式压缩有潜力实现更高压缩率。
- **核心问题**：能否构建**通用、轻量、与下游 LLM 解耦**的上下文压缩器，使其适配多种下游 LLM，并系统回答预训练、压缩率、模型规模等关键设计问题。
- **整体含义**：论文提出 PCC（Pretraining Context Compressor），将长上下文压缩为嵌入式记忆，保持下游 LLM 冻结，以降低推理成本并保留关键信息。

## 2. 方法论
- **核心思想**：采用**解耦的压缩器-LLM 框架**。压缩器由编码器和转换器组成，下游 LLM 不修改；压缩器可远轻于下游 LLM。
- **压缩表示**：给定 token 序列 \(x=(x_1,\dots,x_t)\)，压缩器输出稠密记忆 \(e_h=f_{\text{comp}}(x_1,\dots,x_t)=(h_1,\dots,h_m)\)，压缩率 \(r=t/m\)。下游生成写作 \(f_{\text{llm}}:(e_h,\text{prompt})\to X\)。
- **记忆编码器**：采用 decoder-only Transformer 作为骨干；在输入末尾追加 \(m\) 个特殊 memory token，取其最后一层隐状态作为记忆槽。实验中 \(t=256\)，以探索最高 256x 压缩；更长上下文分段压缩。
- **记忆转换器**：两层 MLP，含 RMSNorm 和 GELU，用于调整记忆嵌入的维度与语义，使其兼容不同下游 LLM 解码器。
- **预训练任务**：同时使用两类任务：
  - **文本补全**（自回归）：用前缀记忆预测后续 token，损失为  
    \(L_{TC}=-\frac{1}{n-k}\sum_{i=k+1}^{n}\log f_{\text{llm}}(x_i|e_h,x_k,\dots,x_{i-1})\)。
  - **文本重建**（自编码）：在记忆后加 `<AE>` token，让 LLM 重建原文，损失为  
    \(L_{TR}=-\frac{1}{n}\sum_{i=1}^{n}\log f_{\text{llm}}(x_i|e_h,\langle AE\rangle,x_1,\dots,x_{i-1})\)。
  - 总损失 \(L=\lambda L_{TC}+(1-\lambda)L_{TR}\)，主阶段设 \(\lambda=0.5\)。
- **两阶段预训练**：第一阶段 warm-up：128 token 段、4x 压缩、仅文本重建、32M tokens；第二阶段：5B tokens、256 token 段、重建与补全同时训练。
- **记忆边界**：每段记忆槽用 `<MEM>` 和 `</MEM>` 包裹，以区分不同上下文段落的记忆边界。
- **微调**：在领域级数据上微调压缩器（非逐数据集），下游 LLM 冻结；大压缩器使用 LoRA（\(r=64\)）。

## 3. 实验设计
- **预训练数据**：FineWeb，使用 5B tokens；另有 32M tokens warm-up。
- **微调数据**：SQuAD（86,821 训练/5,928 测试）、GSM8K（6,725/748）、HPD 哈利波特对话（987/110）。
- **下游场景与 benchmark**：
  - **RAG 问答**：SQuAD、HotPotQA、AdversarialQA、NQ；指标 F1、EM。PCC 仅在 SQuAD 上微调，测试跨数据集泛化。
  - **上下文学习（ICL）**：GSM8K、SST-2、WSC；指标 Accuracy；对比 zero-shot、150/750 token 显式 ICL、PCC 4x/16x 压缩的 750/1500 token 示例。
  - **角色扮演**：HPD；指标 PPL；对比 zero-shot、750/1500 token 显式上下文、SFT、PCC Lite 4x/16x。
  - **跨 LLM 适配**：Mistral-7B、Qwen2.5-7B、Phi-3.5-mini、Llama-3-8B；RAG QA 平均 F1/EM。
  - **效率与困惑度**：不同输入长度/压缩率下的 PPL、预填充/解码时间、显存占用。
- **对比方法**：AutoCompressor、xRAG、COCOM-Lite（4x/16x/128x）、ICAE、LLMLingua-2（显式压缩）；参考设置包括无上下文、全上下文。
- **消融实验**：去掉整个预训练阶段、去掉文本重建任务、去掉文本补全任务、去掉多特殊 token 包裹；并分析不同压缩率和 Lite/Large 压缩器。

## 4. 资源与算力
- **模型规模**：轻量压缩器基于 GPT2-Large，全参数训练；大压缩器基于 Llama-3-8B-Instruct，使用 LoRA（\(r=64,\alpha=32\)，dropout 0.1）。
- **训练算力**：文中报告 PCC Lite 预训练 123 小时（4×A100 80GB），PCC Large 预训练 204 小时（4×A100 80GB）；附录表 A4 另列 67 小时（8×H100 80GB）配置。
- **推理测试硬件**：AMD EPYC 7V13 64 核 CPU、A100 80GB PCIe GPU、216GB RAM；软件为 Python 3.11、PyTorch 2.7.0、Transformers 4.41.2、CUDA 12.6。
- **未明确项**：未报告总能耗、碳排放或精确总 GPU 小时数；训练成本仍较高。

## 5. 实验数量与充分性
- **实验规模较大**：包括预训练动态（5 种压缩率 × Lite/Large × 重建/补全任务）、RAG QA（4 数据集 × 多基线 × 多压缩率）、ICL（3 数据集 × 多设置）、角色扮演、4 种下游 LLM、4 项消融、PPL 评估、推理效率测试和 2 个案例研究。
- **充分性**：覆盖多任务、多数据集、多压缩率、多下游模型和效率分析，整体较充分；消融能支持“预训练关键、双任务协同”的结论。
- **客观与公平性**：采用 F1/EM/Accuracy/PPL 等标准指标，并公开代码；但基线解码器/配置不完全一致，作者补充了替代解码器结果。PCC 仅用 SQuAD 微调，而部分基线（如 xRAG）在多个下游数据上微调，比较存在一定有利/不利偏差风险。部分小数据集（WSC、HPD）方差也需谨慎。

## 6. 主要结论与发现
- **预训练至关重要**：去掉预训练阶段后 16x 压缩 RAG 平均 F1 从 49.78 降至 23.51；文本重建与文本补全具有协同作用，缺一不可。
- **推荐 4x/16x 压缩率**：4x 可近乎完美重建原文并接近全上下文性能；16x 在速度与信息保留间平衡较好；64x 以上重建质量明显下降，128x/256x 仍含信息但损失较大且预训练更难收敛。
- **更大压缩器通常更好**：Large 压缩器生成的记忆质量更高，但提升幅度受压缩率影响。
- **特殊 token 边界有效**：多段长上下文需用 `<MEM></MEM>` 包裹每段记忆，去掉后性能下降。
- **跨 LLM 适应性强**：PCC 在 Mistral、Qwen、Phi、Llama 上均显著优于无上下文设置。
- **下游任务有效**：RAG QA 中 PCC 多数设置优于 AutoCompressor、xRAG、COCOM、ICAE、LLMLingua-2；ICL 中 4x 压缩可接近甚至超过 750 token 显式示例；角色扮演中 4x 效果较好，接近 SFT 但略降。
- **效率提升明显**：压缩显著降低预填充时间和显存占用，记忆缓存可进一步加速。

## 7. 优点
- **解耦设计**：压缩器与下游 LLM 分离，下游模型冻结，便于适配多种 LLM，符合边缘/低资源部署需求。
- **双任务预训练**：文本重建保证记忆召回原文，文本补全保证记忆服务生成，二者互补。
- **系统性强**：系统研究预训练、压缩率、模型规模、特殊 token、跨模型适配和推理效率，提供可操作的最佳实践。
- **实验覆盖较广**：三类下游任务、八个数据集、多种基线和四种下游 LLM，兼顾质量与效率。
- **工程细节完整**：给出两阶段预训练、LoRA、超参数、推理硬件和缓存加速分析，代码开源。

## 8. 不足与局限
- **规模上限有限**：受算力限制，压缩器最大仅到 8B，未探索 70B 等更大压缩器的上限，高压缩率下的信息损失可能仍受模型容量制约。
- **均匀压缩非最优**：当前对每个文本段采用相同压缩率，未考虑不同段落的信息密度与冗余度；未来需动态压缩。
- **适配仍不够轻量**：适配新下游 LLM 仍需更新压缩器编码器和转换器，尚未做到仅微调转换器、冻结编码器。
- **高压缩率损失明显**：128x/256x 虽保留部分信息，但性能显著下降，预训练收敛困难。
- **比较公平性风险**：基线解码器/微调数据配置不完全一致；部分基线在更多下游数据上微调，PCC 仅用 SQuAD 微调，需谨慎解读绝对排名。
- **覆盖限制**：主要评估英文 QA/ICL/角色扮演数据集，未充分覆盖多语言、超长跨段依赖、安全隐私等实际部署问题。
- **训练成本仍高**：5B token 预训练和数百 GPU 小时对普通研究者不低；未报告能耗与碳排放。

（完）
