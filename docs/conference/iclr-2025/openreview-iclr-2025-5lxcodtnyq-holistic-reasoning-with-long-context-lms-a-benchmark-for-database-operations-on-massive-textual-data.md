---
title: "Holistic Reasoning with Long-Context LMs: A Benchmark for Database Operations on Massive Textual Data"
title_zh: 长上下文语言模型的整体推理：面向海量文本数据的数据库操作基准
authors: "Seiji Maekawa, Hayate Iso, Nikita Bhutani"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/c2f75bb334e1592a3da55589af75161a-Paper-Conference.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 长上下文语言模型整体推理基准
tldr: 针对长上下文语言模型在处理海量文档时整体推理能力尚不明确的问题，本文提出HoloBench基准框架。该框架将数据库推理操作引入文本上下文，系统评估模型跨多文档聚合与推理的能力。研究填补了长上下文模型在复杂整体推理任务上的评测空白，为上下文管理和长窗口利用提供了可复用的测试方法。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-5lxcodtnyq
canonical_id: "work:70c8f3cd6261d38e355d4942"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/c2f75bb334e1592a3da55589af75161a-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/c2f75bb334e1592a3da55589af75161a-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-5lxcodtnyq/fig-001.webp\", \"caption\": \"\", \"page\": 4, \"index\": 1, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-5lxcodtnyq/fig-002.webp\", \"caption\": \"\", \"page\": 4, \"index\": 2, \"width\": 512, \"height\": 512}]"
motivation: 长上下文语言模型在跨文档整体推理方面的能力缺乏系统评估。
method: 提出HoloBench，将数据库操作映射为文本上下文任务以评测长上下文推理。
result: 构建可系统检验长上下文模型聚合与推理能力的基准框架。
conclusion: 该基准为长上下文语言模型的上下文管理与利用研究提供评测基础。
---

## 摘要
文本信息的快速增长意味着我们需要更高效的方法来筛选、组织和理解所有这些信息。检索增强生成（RAG）模型在从大型文档集合中获取信息方面表现出色，但在需要跨多个文档对信息进行聚合与推理的复杂任务上仍存在困难——我们将这种能力称为整体推理。长上下文语言模型（LCLM）在管理大规模文档方面具有巨大潜力，但其整体推理能力仍不明确。在本工作中，我们提出 HoloBench，这是一个新颖的框架，将数据库推理操作引入基于文本的上下文，从而更系统地评估 LCLM 如何处理跨大型文档的整体推理。我们的方法调整上下文长度、信息密度、信息分布和查询复杂度等关键因素，以全面评估 LCLM。

实验表明，上下文中的信息量对 LCLM 性能的影响大于实际上下文长度。此外，查询的复杂度比信息量对性能的影响更大，尤其是对于不同类型的查询。有趣的是，涉及查找最大值或最小值的查询对 LCLM 而言更容易，且受上下文长度影响较小，尽管这类查询对 RAG 系统构成挑战。然而，需要聚合多条信息的任务会随着上下文长度增加而出现明显的准确率下降。此外，我们发现，对相关信息进行分组通常能提升性能，但最佳放置位置因模型而异。我们的发现既揭示了在实现长上下文整体理解方面的进展，也揭示了持续存在的挑战。这些结果可为 LCLM 的未来发展提供指导，并为构建面向实际应用的更稳健语言模型奠定基础。

## Abstract
The rapid increase in textual information means we need more efficient methods to sift through, organize, and understand it all. While retrieval-augmented generation (RAG) models excel in accessing information from large document collections, they struggle with complex tasks that require aggregation and reasoning over information spanning across multiple documents--what we call  \textit{holistic reasoning}. Long-context language models (LCLMs) have great potential for managing large-scale documents, but their holistic reasoning capabilities remain unclear.  In this work, we introduce HoloBench, a novel framework that brings database reasoning operations into text-based contexts, making it easier to systematically evaluate how LCLMs handle holistic reasoning across large documents. Our approach adjusts key factors such as context length, information density, distribution of information, and query complexity to evaluate LCLMs comprehensively. 

Our experiments show that the amount of information in the context has a bigger influence on LCLM performance than the actual context length. Furthermore, the complexity of queries affects performance more than the amount of information, particularly for different types of queries. Interestingly, queries that involve finding maximum or minimum values are easier for LCLMs and are less affected by context length, even though they pose challenges for RAG systems. However, tasks requiring the aggregation of multiple pieces of information show a noticeable drop in accuracy as context length increases.  Additionally, we find that while grouping relevant information generally improves performance, the optimal positioning varies across models. Our findings surface both the advancements and the ongoing challenges in achieving a holistic understanding of long contexts. These can guide future developments in LCLMs and set the stage for creating more robust language models for real-world applications.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：文本数据规模快速增长，RAG 擅长从大规模文档中检索局部信息，但在需要跨多文档进行聚合、比较、归纳和推理的任务上存在明显局限。
- **核心概念**：论文将这种“跨大量文档综合、聚合和推理”的能力称为 **整体推理（holistic reasoning）**。例如“哪家公司雇佣人数最多”需要比较所有相关实体，而不仅是检索单条事实。
- **核心问题**：长上下文语言模型（LCLMs）虽可处理数十万 token，但其整体推理能力缺乏系统评估；现有长上下文基准多聚焦“大海捞针”、局部检索或摘要，较少同时控制上下文长度、信息量、信息位置和查询复杂度。
- **整体含义**：论文提出 **HoloBench**，将数据库推理操作引入文本上下文，以自动化、可验证的方式评估 LCLMs 在海量文本上的整体推理能力，填补现有基准在复杂跨文档聚合任务上的空白。

## 2. 方法论

- **核心思想**：利用 text-to-SQL 基准中的数据库、SQL 查询和自然语言问题，将结构化表行“文本化”为长上下文，并通过执行 SQL 自动生成 gold answer，从而系统控制评测变量。
- **基准构造流程**：
  1. **识别相关表**：根据 SQL 查询 \(q_{SQL}\) 将数据库 \(D\) 分为相关表集合 \(D_q\) 和非相关表集合 \(D_{\neg q}\)。
  2. **行级文本化**：使用模板将表中每一行转化为自然语言句子，分别构造相关上下文 \(c_q\) 和非相关上下文 \(c_{\neg q}\)。
  3. **按参数合并上下文**：依据目标上下文长度、信息密度和信息位置参数，将 \(c_q\) 与 \(c_{\neg q}\) 合并为最终上下文 \(c\)。
  4. **执行 SQL 得到 gold answer**：在相关子表上执行 SQL，得到结构化答案 \(y\)，用于评估模型输出 \(\hat{y}\)。
- **可控评测因素**：
  - 上下文长度：4k、8k、16k、32k、64k tokens。
  - 信息量设置：恒定信息量（固定 2k 相关 token）与恒定信息密度（50% 相关）。
  - 信息位置：Uniform、Beginning、Middle、End、Bimodal 五种策略。
  - 查询类型：Aggregation、Max/Min、Join、Comparison、Ranking。
  - 查询难度：Easy、Medium、Hard，依据 SQL 组件数量和复杂度自动划分。
- **评估方式**：将模型自然语言输出与结构化 gold answer 逐行比较，用 GPT-4o-mini 判定 Exact Match / Partial Match / No Match，分别计 100%、50%、0%，计算面向召回的平均准确率；人工抽查 20 题，与模型评估一致率 93.8%。

## 3. 实验设计

- **数据集 / 场景**：基于 Spider 数据集中的 5 个数据库：`wine_1`、`college_2`、`flight_4`、`soccer_1`、`store_1`，覆盖不同领域和规模。每个数据库按 3 个难度各写 6 个问题，共 **90 个问题**，覆盖 5 类查询。
- **Benchmark**：HoloBench，动态生成不同长度、密度、位置下的文本上下文与可验证答案。
- **对比模型**：共 14 个 LCLMs，包括 Llama-3.1-8B/70B/405B、GPT-4o、GPT-4o-mini、o1-mini、o3-mini、Claude-3.5-Sonnet、Gemini-1.5 Flash/Pro、Gemini-2.0 Flash/Flash-Thinking、DeepSeek-V3/R1。
- **对比方法 / 设置**：
  - LCLM 直接长上下文推理 vs. RAG：使用 `BAAI/bge-large-en-v1.5` 检索 top 2k tokens。
  - 默认 Chain-of-Thought（CoT）vs. 无 CoT 直接回答。
  - 不同信息位置策略比较。
  - 不同查询类型和难度下的性能比较。
  - 检索 token 数消融：2k、4k、8k、16k、32k、64k。
- **评估指标**：逐行 Exact/Partial/No Match 的召回型准确率，并报告 Avg.、随长度递增加权 wAvg.(inc)、递减加权 wAvg.(dec)。

## 4. 资源与算力

- 论文**未明确报告**训练或推理所用的 GPU 型号、数量、训练时长或总算力。
- 实验主要通过调用闭源 API 和开源模型进行推理；文中说明所有模型温度设为 0.0 以保证确定性。
- 由于缺少算力与推理成本说明，无法评估其计算开销和可复现实验成本。

## 5. 实验数量与充分性

- **实验规模**：
  - 主实验覆盖 14 个模型 × 5 种上下文长度 × 2 种信息设置，形成大量配置。
  - 信息位置：主文比较 2 个最佳模型 × 5 种位置，附录补充 3 个较小模型。
  - 查询类型：主文 2 个模型 × 5 类查询，附录补充 7 个模型。
  - 查询难度：主文 2 个模型 × 3 个难度，附录补充 7 个模型。
  - RAG 对比：3 个模型 × 5 种长度；另有检索大小消融和定性案例分析。
  - CoT 对比：GPT-4o 在 5 类查询 × 5 种长度下比较。
- **充分性**：多模型、多长度、多位置、多查询类型和难度的覆盖较全面，且 gold answer 由 SQL 自动执行生成，具备可验证性和可扩展性。
- **公平性**：统一 prompt、温度 0.0、统一评估流程，模型间比较基本公平；但闭源模型版本固定、API 行为不可完全复现，自动 LLM judge 可能引入偏差。
- **局限**：仅 5 个数据库、90 个问题，题目由作者人工编写，规模和领域覆盖仍有限；RAG 对比只使用单一检索器和有限检索设置。

## 6. 主要结论与发现

- **信息量比上下文长度影响更大**：上下文中的相关 token 数量增加对性能的负面影响，通常大于单纯增加上下文长度。
- **查询复杂度影响显著**：Hard 查询在各长度下均最差，且随上下文增长下降更明显；多条件查询中模型难以逐条件检索并综合。
- **Max/Min 查询相对容易**：模型在最大值/最小值任务上表现稳定，受上下文长度影响较小；相反，Aggregation 查询在长上下文中明显下降，模型可能漏检、误计数或跳过详细分析。
- **信息位置有影响且因模型而异**：分组相关信息通常有益，但最佳位置不同；Llama-3.1-405B 对位置较稳健，GPT-4o 更偏好信息位于末尾或双峰分布。
- **大模型在长上下文下优于 RAG**：当上下文超过 4k 时，大型 LCLM 通常优于 RAG；小模型在长上下文下可受益于检索，说明 RAG 可缓解弱模型的长上下文能力不足。
- **CoT 显著提升整体推理**：尤其在聚合和多信息源推理任务上，无 CoT 时聚合类查询几乎难以解决。
- **推理型模型并不天然适合长上下文**：o1-mini、o3-mini、Gemini-2.0 Flash Thinking、DeepSeek-R1 在短上下文表现强，但长上下文下退化明显。

## 7. 优点

- **任务设计新颖**：将数据库操作映射为文本整体推理任务，能系统测试聚合、比较、连接、排序等能力。
- **自动可扩展**：SQL 执行生成 gold answer，避免昂贵人工标注，并支持随参数动态生成实例。
- **多因素联合控制**：同时控制上下文长度、信息量、信息密度、信息位置和查询复杂度，较现有基准更全面。
- **模型覆盖广**：涵盖开源/闭源、通用/推理型、不同规模模型，结论具有较好参考价值。
- **发现具有实践意义**：揭示“信息量比长度更关键”“聚合任务随长度退化”“CoT 必要”“RAG 与 LCLM 各有适用场景”等对系统设计有指导性的结论。
- **可复现意识较强**：公开代码与数据集链接，统一 prompt 和温度设置，并提供评估 prompt 与人工一致性检验。

## 8. 不足与局限

- **数据规模与领域有限**：仅 5 个 Spider 数据库、90 个问题，领域和查询分布有限，结论外推需谨慎。
- **文本形式较模板化**：表行通过固定模板 verbalize，与真实网页、报告、邮件等非结构化长文档存在分布差异。
- **题目人工构造可能引入偏差**：虽然经过作者审核，但问题设计和难度划分仍可能带有主观性。
- **评估依赖 LLM judge**：使用 GPT-4o-mini 判分，虽人工一致率较高，但仅抽查 20 题，仍可能存在系统性偏差。
- **闭源模型不可完全复现**：API 模型版本和行为可能变化，温度 0.0 也不能保证跨时间完全一致。
- **RAG 对比有限**：仅使用一种嵌入检索器和固定 top-k 设置，未充分比较不同检索器、重排器和自适应检索策略。
- **长上下文上限有限**：虽然模型支持更长窗口，但实验最多到 64k，未覆盖 128k 或更长场景。
- **未报告算力与成本**：缺少推理开销、token 消耗和计算资源说明，不利于实际部署评估。
- **应用限制**：基准主要面向英文结构化数据库文本化场景，对多语言、多模态、噪声文档和真实开放域整体推理的覆盖不足。

（完）
