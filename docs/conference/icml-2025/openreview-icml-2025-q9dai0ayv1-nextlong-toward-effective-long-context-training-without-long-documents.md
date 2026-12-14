---
title: "NExtLong: Toward Effective Long-Context Training without Long Documents"
title_zh: NExtLong：面向无需长文档的有效长上下文训练
authors: "Chaochen Gao, Xing W, Zijia Lin, Debing Zhang, Songlin Hu"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/gao25n/gao25n.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 面向扩展上下文窗口的长上下文训练数据合成
tldr: 针对大语言模型长上下文训练受限于长文档稀缺、现有合成数据缺乏强化长程依赖机制的问题，论文提出NExtLong框架。该方法将文档分解为多个元块，并从预训练语料中检索难负例干扰项交错插入以扩展上下文，迫使模型区分真正的长程依赖与干扰内容。实验表明该数据合成策略显著增强模型的长程依赖建模能力。该工作为无需真实长文档的长上下文训练提供了可复用的数据构造方法。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-q9dai0ayv1
canonical_id: "work:519e73bfb71d158d34cd33be"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/gao25n/gao25n.pdf"
official_link: "https://proceedings.mlr.press/v267/gao25n.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-001.webp\", \"caption\": \"\", \"page\": 1, \"index\": 1, \"width\": 1190, \"height\": 1034}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 1928, \"height\": 1010}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-003.webp\", \"caption\": \"\", \"page\": 5, \"index\": 3, \"width\": 4500, \"height\": 5400}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-004.webp\", \"caption\": \"\", \"page\": 6, \"index\": 4, \"width\": 5310, \"height\": 1588}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 2968, \"height\": 2367}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-006.webp\", \"caption\": \"\", \"page\": 8, \"index\": 6, \"width\": 3600, \"height\": 2400}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-007.webp\", \"caption\": \"\", \"page\": 8, \"index\": 7, \"width\": 2948, \"height\": 2367}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-008.webp\", \"caption\": \"\", \"page\": 15, \"index\": 8, \"width\": 1734, \"height\": 814}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-q9dai0ayv1/fig-009.webp\", \"caption\": \"\", \"page\": 16, \"index\": 9, \"width\": 2968, \"height\": 2367}]"
motivation: 长上下文训练受限于长文档稀缺，而现有合成数据缺乏强化长程依赖建模的清晰机制。
method: 提出NExtLong，将文档拆为元块并插入从预训练语料检索的难负例干扰项来扩展上下文。
result: 实验表明该方法迫使模型区分长程依赖与干扰内容，显著提升长上下文建模能力。
conclusion: 为无真实长文档条件下的长上下文训练提供了数据合成新思路。
---

## 摘要
具有扩展上下文窗口的大语言模型（LLMs）已取得显著进展，但由于长文档稀缺，仍面临挑战。现有方法倾向于合成长上下文数据，但缺乏强化长程依赖建模的明确机制。为解决这一局限，我们提出 NExtLong，一种通过负向文档扩展（Negative document Extension）合成长上下文数据的新框架。NExtLong 将文档分解为多个元块（meta-chunks），并通过交错插入从预训练语料中检索到的难负例干扰项（hard negative distractors）来扩展上下文。该方法迫使模型区分长程相关上下文与干扰内容，从而增强其建模长程依赖的能力。大量实验表明，与现有长上下文合成方法以及在非合成长文档上训练的领先模型相比，NExtLong 在 HELMET 和 RULER 基准上取得了显著的性能提升。这些发现凸显了 NExtLong 降低对非合成长文档依赖的能力，使其成为开发先进长上下文 LLMs 的有效框架。

## Abstract
Large language models (LLMs) with extended context windows have made significant strides yet remain a challenge due to the scarcity of long documents. Existing methods tend to synthesize long-context data but lack a clear mechanism to reinforce the long-range dependency modeling. To address this limitation, we propose NExtLong, a novel framework for synthesizing long-context data through Negative document Extension. NExtLong decomposes a document into multiple meta-chunks and extends the context by interleaving hard negative distractors retrieved from pretraining corpora. This approach compels the model to discriminate long-range dependent context from distracting content, enhancing its ability to model long-range dependencies. Extensive experiments demonstrate that NExtLong achieves significant performance improvements on the HELMET and RULER benchmarks compared to existing long-context synthesis approaches and leading models, which are trained on non-synthetic long documents. These findings highlight NExtLong's ability to reduce reliance on non-synthetic long documents, making it an effective framework for developing advanced long-context LLMs.

---

## 论文详细总结（自动生成）

## 一、核心问题与研究动机

- **背景**：大语言模型上下文窗口快速扩展（如 Llama 2 的 4K 到 Llama 3.1 的 128K），但高质量、达到目标长度的真实长文档在许多领域仍然稀缺，且目标长度越长越难获取。
- **现有做法及局限**：
  - 随机拼接短文档：简单但缺乏连贯性和长程依赖。
  - KNN/相似度拼接：聚合语义相似文档，但主要按相似度排序，未显式强化长程依赖。
  - ICLM、Quest 等：试图平衡相关性与多样性，但仍缺乏明确的机制让模型学习“远距离片段之间的依赖”。
  - 直接在依赖片段间插入文本可把短依赖变成长依赖，但 LLM 容易被无关上下文干扰，上下文越长干扰越严重。
- **核心问题**：在没有充足真实长文档的条件下，如何合成长上下文训练数据，并显式增强模型从大量干扰内容中识别长程依赖信息的能力？
- **整体含义**：论文提出 **NExtLong**，将对比学习中的“难负例”思想迁移到长上下文数据合成：用语义相似但内容不同的干扰文本扩展文档，迫使模型区分真正相关的长程依赖与干扰内容，从而减少对非合成真实长文档的依赖。

## 二、方法论：核心思想与关键技术细节

### 2.1 核心思想

- 将原始文档拆成多个 **元块（meta-chunks）**。
- 对每个元块，从预训练语料中检索语义相似但不复制其内容的 **难负例（hard negatives）**。
- 将难负例交错插入元块之间，使原本较短的依赖关系被“拉长”，同时引入干扰噪声。
- 模型在扩展后的长文档上继续做下一词预测，必须跨越大量干扰内容定位相关信息，从而强化长程依赖建模。

### 2.2 算法流程

1. **文档分块**：对训练文档按换行符先分段，再顺序拼接段落，直到达到最大块长 \(s\)，形成元块序列 \(\{m_1,\dots,m_p\}\)，以尽量保持句子/段落完整性。
2. **预训练语料分块与索引**：对预训练语料中的每篇文档也按相同粒度 \(s\) 切块，计算 embedding 并构建 FAISS 索引。
3. **难负例挖掘**：对每个元块 \(m_i\)，检索 top-\(k\) 个最相似块作为难负例 \(n_{i1},\dots,n_{ik}\)。
4. **构造扩展块**：将元块放在难负例之前，形成扩展块  
   \(l_i=[m_i,n_{i1},\dots,n_{ik}]\)。附录实验显示“元块在头部”优于尾部或随机插入。
5. **拼成长文档**：将所有扩展块拼接为合成长文档 \(t=[l_1,\dots,l_p]\)，达到目标长度后用于训练。
6. **训练目标**：沿用下一词预测损失：
   \[
   \text{Loss}=-\sum_{t=1}^{T}\log P(x_{t+1}\mid x_1,\dots,x_t)
   \]
   但训练样本中混入了难负例，使模型必须区分元块与干扰块。
7. **负例数量 \(k\)**：根据目标长度 \(T\)、tokenizer 编码率 \(E\)、调节因子 \(w=1.5\)、元文档字符数 \(S\)、元块数 \(p\) 和块粒度 \(s\) 自适应计算，约为  
   \[
   k=\frac{T\cdot E\cdot w-S}{p\cdot s}
   \]
   并尽量避免同一难负例在多个元块间重复使用。

## 三、实验设计

### 3.1 数据集与场景

- **训练数据来源**：Cosmopedia v2 与 FineWeb-Edu，二者主要由短文档组成。附录显示 Cosmopedia v2 全部文档不超过 8K，FineWeb-Edu 约 99.19% 不超过 8K。
- **目标上下文长度**：主实验扩展到 128K；进一步训练 512K 模型并在 128K 上评测（train-long, test-short）。
- **评测基准**：
  - **HELMET**：覆盖 synthetic recall、RAG、many-shot ICL、passage re-ranking、long-document QA 五类任务，共 17 个子任务。
  - **RULER**：13 个合成子任务。
  - 额外使用 **LongBench v2** 评测 SFT 后模型；**Needle-in-a-Haystack** 评测 512K 模型；短文本基准包括 HellaSwag、Lambada、ARC-Challenge、ARC-Easy、PIQA、WinoGrande、Logiqa。
- 评测长度覆盖 8K、16K、32K、64K、128K，结果取平均。

### 3.2 对比方法

- **数据合成基线**：Standard 随机拼接、KNN、ICLM、Quest。
- **开源长上下文模型**：Yarn-Llama-2-7b-128K、DeepSeek-V2-Lite、Yi-9B-200K、Qwen2.5-7B、Mistral-Nemo-Base、Llama-3-8B-ProLong-512K-Base、Llama-3.1-8B。
- **闭源模型**：GPT-4o-mini、GPT-4o、Gemini-1.5-Pro、Claude-3.5-sonnet。
- **SFT 对比**：Llama-3-8B-ProLong-512K-Instruct 与 Llama-3-8B-NExtLong-512K-Instruct。

## 四、资源与算力

论文明确给出了训练配置：

- **128K 模型训练**：
  - 初始模型：Meta-Llama-3-8B-base。
  - GPU：**64 张 H100**。
  - 训练时长：**约 15 小时**。
  - 训练步数：1000 步；序列长度 131072；batch size 为 4M tokens；学习率 \(4e^{-5}\)；RoPE base 从 500,000 提升至 200,000,000。
- **512K 模型训练**：
  - 初始模型：**Llama-3-8B-ProLong-64k-Base**。
  - GPU：**128 张 H100**。
  - 训练时长：**约 20 小时**。
  - 训练步数：500 步；序列长度 524288；学习率 \(1e^{-5}\)；RoPE base 128,000,000。
- 512K 训练混合 NExtLong-512K 与 NExtLong-64K 数据，比例约 1:2，并对 64K 文档使用 intra-document attention 限制信息流。

## 五、实验数量与充分性

### 5.1 实验规模

- **主对比实验**：在 HELMET + RULER 上比较 5 种数据合成方法，覆盖 5 个上下文长度、17 个 HELMET 子任务和 13 个 RULER 子任务。
- **SOTA 对比**：与 8 个开源模型和 4 个闭源模型比较。
- **SFT 实验**：在 LongBench v2 上比较 ProLong-Instruct 与 NExtLong-Instruct。
- **ICL 分析**：在 5 个 HELMET ICL 任务上与 GPT-4o 对比不同 shot 数。
- **消融与分析**：
  - 块粒度 \(s\)：512、1024、2048、8192、32768 五组。
  - 负例选择策略：Self-Repeat、Top-k、RandomR、Tail-k、RandomD 五组。
  - 元块插入位置：Head、Tail、Random 三组。
  - 数据集选择：Cosmopedia、FineWeb-Edu、二者混合三组。
  - 短文本性能：7 个基准。
  - 长程依赖探针与近端文本依赖分析。
  - NIAH 长上下文检索实验。

### 5.2 充分性与公平性评价

- **优点**：实验覆盖多个 benchmark、多个上下文长度、多个任务类型，并包含较系统的消融，能较好支撑“难负例是关键”的结论。
- **公平性**：主实验中各合成方法使用相同训练配置，对比相对公平；512K 实验采用与 ProLong 相同的“长训练、短评测”策略。
- **需注意的局限**：
  - 主实验主要基于单一基座 **Llama-3-8B**，未验证不同模型规模、架构和语言。
  - 512K 模型从 **Llama-3-8B-ProLong-64k-Base** 初始化，与部分基线并非完全从同一初始状态出发，比较时需考虑前期训练影响。
  - 部分开源模型结果由作者自行评测（表中标记 ♣），闭源模型结果多引用已有评测。
  - 未见多次随机种子、方差或显著性检验报告。
  - 训练步数相对有限（1000/500 步），结论主要针对该训练预算。

## 六、主要结论与发现

- NExtLong 在 HELMET 和 RULER 上显著优于现有长上下文数据合成方法。表 1 中平均分 **62.58**，比 Quest 的 **55.25** 高 **7.33** 分；Recall 提升 **13.43**，Re-rank 提升 **9.12**。
- 随上下文长度增加，NExtLong 相对优势更明显，说明其长程依赖建模能力更强。
- 512K 训练的 Llama-3-8B-NExtLong-512K-Base 平均分 **65.76**，超过 Llama-3-8B-ProLong-512K-Base 的 **60.34**（+5.42）和 Llama-3.1-8B 的 **61.07**（+4.69），说明合成数据可匹配甚至超过真实长文档训练效果。
- 在 many-shot ICL 中，NExtLong 在 5 个任务中的 4 个超过 GPT-4o，在 Banking77 上与其相当。
- SFT 后，NExtLong-Instruct 在 LongBench v2 上总体 **30.4**，优于 ProLong-Instruct 的 **27.2**，尤其在 Long 子集上优势明显（26.9 vs 15.7）。
- 长程依赖探针显示：模型对上下文前 1/3 的注意力权重与 LongQA 性能正相关；NExtLong 降低了对近端文本的依赖。
- 短文本基准上相对原始 Llama-3-8B-base 无显著退化。
- 512K 模型在 Needle-in-a-Haystack 上达到 **100%** 准确率。

## 七、优点与亮点

- **方法简单且机制清晰**：将难负例对比学习思想自然迁移到长上下文数据合成，明确针对“长程依赖建模”而非仅追求长度。
- **不依赖真实长文档**：可从大量短文档合成超长训练样本，缓解长文档稀缺瓶颈，具备扩展到更长上下文的潜力。
- **难负例设计合理**：语义相似但内容不重复的干扰项比随机负例更难，能提升模型区分相关与干扰信息的能力。
- **实验较系统**：覆盖多 benchmark、多长度、多任务，并对块粒度、负例选择、插入位置、数据来源等关键因素做了消融。
- **与下游 SFT 兼容**：改进的 base 模型在 SFT 后仍带来收益，说明方法具有实际训练流程价值。
- **短文本能力保持较好**：未因长上下文训练明显损害通用短文本性能。
- **开源代码**：提供代码链接，便于复现和后续研究。

## 八、不足与局限

- **模型覆盖有限**：主要验证 Llama-3-8B 系列，未系统验证更大模型、MoE 架构、多语言或多领域模型，结论外推需谨慎。
- **检索依赖较强**：效果依赖 embedding、FAISS 检索质量和预训练语料分布；难负例可能引入假负例或噪声，重复元块作为负例会明显损害性能。
- **512K 实验初始化不完全独立**：使用 ProLong-64k-Base 作为初始模型，与 ProLong 基线共享部分前期训练，公平性存在一定解释空间。
- **训练预算有限**：128K 仅 1000 步、512K 仅 500 步，未探索更长训练或不同数据规模下的缩放规律。
- **评测以英文合成/学术 benchmark 为主**：对真实业务长文档、多语言、多模态场景覆盖不足；部分基线结果来自引用或作者自评。
- **缺少统计显著性分析**：未报告多次运行方差、置信区间或显著性检验。
- **潜在偏差与安全风险**：合成数据继承预训练语料的偏差；难负例可能包含有害或敏感内容，论文未深入讨论数据过滤与安全影响。
- **方法仍有改进空间**：当前难负例主要来自检索，作者也提出未来可探索生成式、更多样且更难的干扰项。

（完）
