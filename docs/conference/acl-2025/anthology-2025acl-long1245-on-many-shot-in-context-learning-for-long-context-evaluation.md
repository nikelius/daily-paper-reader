---
title: On Many-Shot In-Context Learning for Long-Context Evaluation
title_zh: 论用于长上下文评估的多示例上下文学习
authors: "Kaijian Zou, Muhammad Khalifa, Lu Wang"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.1245.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 通过多示例上下文学习评估长上下文处理能力
tldr: 针对长上下文语言模型缺乏针对性评估的问题，本文以多示例上下文学习为测试场景，分析不同ICL任务从额外示例中的受益程度，并构建指标区分相似样本检索与全局上下文理解。研究发现分类和摘要任务随示例增加而提升，翻译和推理任务则无清晰趋势，说明任务对长上下文的需求存在差异。该工作为长上下文模型的评测设计提供了任务分类依据和可复用的分析框架。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.1245
canonical_id: "work:b457e944a6835c0fccdf9ff5"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-001.webp\", \"caption\": \"\", \"page\": 6, \"index\": 1, \"width\": 3180, \"height\": 1180}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-002.webp\", \"caption\": \"\", \"page\": 16, \"index\": 2, \"width\": 1979, \"height\": 1180}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-003.webp\", \"caption\": \"\", \"page\": 17, \"index\": 3, \"width\": 1979, \"height\": 1180}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-004.webp\", \"caption\": \"\", \"page\": 18, \"index\": 4, \"width\": 1968, \"height\": 1180}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-005.webp\", \"caption\": \"\", \"page\": 20, \"index\": 5, \"width\": 2247, \"height\": 2038}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-006.webp\", \"caption\": \"\", \"page\": 20, \"index\": 6, \"width\": 2247, \"height\": 2038}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-007.webp\", \"caption\": \"\", \"page\": 20, \"index\": 7, \"width\": 2247, \"height\": 2038}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-008.webp\", \"caption\": \"\", \"page\": 20, \"index\": 8, \"width\": 800, \"height\": 600}, {\"url\": \"assets/figures/acl-2025-long/anthology-2025acl-long1245/fig-009.webp\", \"caption\": \"\", \"page\": 20, \"index\": 9, \"width\": 800, \"height\": 600}]"
motivation: 长上下文语言模型能力需要有效评估，多示例ICL可作为测试长上下文处理的独特设置。
method: 系统分析多示例ICL中不同任务对额外示例的受益，并设计指标区分检索式与全局上下文理解。
result: 分类和摘要任务随示例增加而提升，翻译和推理任务趋势不明显，揭示任务对长上下文依赖差异。
conclusion: 为长上下文模型评估提供基于多示例ICL的任务分类和评测视角。
---

## 摘要
多示例上下文学习（ICL）已成为一种独特的设置，既可用来利用也可用来测试大语言模型处理长上下文的能力。本文通过多示例 ICL 深入探讨长上下文语言模型（LCLM）的评估。我们首先提出：哪些类型的 ICL 任务会从额外示例中受益，以及它们在评估 LCLM 时效果如何？我们发现，分类和摘要任务在增加示例后性能有所提升，而翻译和推理任务则没有表现出明显趋势。接下来，我们研究不同任务在多大程度上依赖检索与全局上下文理解。我们开发指标将 ICL 任务分为两类：（i）相似样本学习（SSL）：检索最相似示例即足以获得良好性能的任务；（ii）全样本学习（ASL）：需要对提示中所有示例进行更深层理解的任务。最后，我们基于现有 ICL 任务提出了一个新的多示例 ICL 基准 MANYICLBENCH，以刻画模型在这两方面的能力，并使用 MANYICLBENCH 对 12 个 LCLM 进行基准测试。我们发现，尽管最先进的模型在 SSL 任务中直到 64k 词元仍表现良好，但许多模型在 ASL 任务中仅到 16k 词元就出现显著性能下降。

## Abstract
Many-shot in-context learning (ICL) has emerged as a unique setup to both utilize and test the ability of large language models to handle long context. This paper delves into long-context language model (LCLM) evaluation through many-shot ICL. We first ask: what types of ICL tasks benefit from additional demonstrations, and how effective are they in evaluating LCLMs? We find that classification and summarization tasks show performance improvements with additional demonstrations, while translation and reasoning tasks do not exhibit clear trends. Next, we investigate the extent to which different tasks necessitate retrieval versus global context understanding. We develop metrics to categorize ICL tasks into two groups: (i) similar-sample learning (SSL): tasks where retrieval of the most similar examples is sufficient for good performance, and (ii) all-sample learning (ASL): tasks that necessitate a deeper comprehension of all examples in the prompt. Lastly, we introduce a new many-shot ICL benchmark built on existing ICL tasks, MANYICLBENCH, to characterize model’s ability on both fronts and benchmark 12 LCLMs using MANYICLBENCH. We find that while state-of-the-art models demonstrate good performance up to 64k tokens in SSL tasks, many models experience significant performance drops at only 16k tokens in ASL tasks.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：长上下文语言模型（LCLM）的上下文窗口已从 2K 扩展到 128K 甚至 1M 词元，但现有长上下文评测主要考察“检索能力”，如 Needle-in-a-Haystack、RULER 等，对模型是否能理解并利用**完整上下文/全局信息**评估不足。
- **背景缺口**：已有许多工作用多示例上下文学习（many-shot ICL）评估长上下文，但多集中于分类任务（如 LongICLBench），难以区分任务到底考察“检索相似示例”还是“理解全部示例”；Agarwal 等虽研究非分类任务，但主要限于 Gemini-1.5 Pro。
- **核心问题**：
  1. 哪些 ICL 任务会随示例数量增加而受益，适合用于评估 LCLM？
  2. 不同 ICL 任务在多大程度上依赖“检索最相似示例”与“理解全部示例”？
- **整体含义**：论文将 many-shot ICL 作为同时“利用”和“测试”长上下文能力的实验场，提出任务分类框架与新基准，试图让长上下文评测从单一检索测试扩展到“检索能力 + 全局上下文理解”的双维度评估。

## 2. 方法论

- **总体思路**：
  - 先系统分析分类、摘要、翻译、数学、科学、符号推理等任务在 1K–128K 上下文下的性能趋势。
  - 再提出指标区分任务所需能力，将任务划分为**相似样本学习（SSL）**与**全样本学习（ASL）**。
  - 最后构建 **MANYICLBENCH**，用多示例 ICL 同时评估模型的检索技能与全局上下文理解能力。
- **关键指标 1：Sample Learning Ratio（SLR）**：
  - 对每个任务、每个上下文长度 \(l\)，构造两个变体：删除 10% 最相似示例、删除 10% 最不相似示例；相似度用 BM25 计算。
  - 记删除最相似示例后的性能为 \(Perf^{(l)}_{most}\)，删除最不相似示例后的性能为 \(Perf^{(l)}_{least}\)。
  - 计算  
    \[
    SLR=\frac{1}{7}\sum_{l=1k}^{64k}\frac{Perf^{(l)}_{least}}{Perf^{(l)}_{most}}
    \]
  - 直觉：若任务依赖检索相似示例，删除相似示例会显著掉分，SLR 明显大于 1；若两类删除影响接近，SLR 接近 1。
  - 论文还用“用同标签但最不相似示例替换相似示例”的设定，以及 SBERT 检索器做稳健性检查。
- **关键指标 2：Global Context Index（GCI）**：
  - 对 ASL 任务，从 1K 示例出发，构造“不断加入唯一新示例”和“重复 1K 示例”的两个变体。
  - 计算  
    \[
    GCI=\frac{1}{6}\sum_{l=2k}^{64k}\left(1-\frac{Perf^{(l)}_{duplicate}}{Perf^{(l)}_{unique}}\right)
    \]
  - 若唯一示例优于重复示例，GCI 为正，说明任务受益于多样化示例和全局理解，而非仅利用格式或虚假相关。
- **任务分类与基准构建**：
  - **SSL 任务**：BANKING77、DialogRE、TREC50、CLINC150、BBH-geometric_shapes。
  - **ASL 任务**：所有数学任务、XLSUM 摘要、GPQA-CoT、ARC-Challenge，以及除 geometric_shapes 外的 BBH 任务。
  - 进一步根据 GCI 去掉 ARC-Challenge 和 BBH-word_sorting，形成 **Strong ASL** 任务集。
- **提示构造**：
  - 每个任务随机采样 200 个测试点；上下文从 1K 逐步扩展到 128K。
  - 通过增量加入训练示例构造长提示；示例不足时重复训练样本。
  - 随机化示例顺序，并保证不同上下文长度使用同一组示例；仅给最少任务指令。
  - 所有模型使用 greedy decoding，每个实验跑 3 个随机种子。

## 3. 实验设计

- **数据集与任务**：
  - 共 **12 个数据集、21 个子任务**，覆盖分类、摘要、翻译、数学推理、科学推理、符号推理。
  - 分类：BANKING77、GoEmotions、DialogRE、TREC、CLINC150。
  - 摘要：XLSUM。
  - 翻译：FLORES-200（Tamil/Chinese/Spanish 到 English 等）。
  - 推理：MATH 四个子域、GSM8K、BBH 四个子任务、GPQA、ARC。
- **评估指标**：
  - 分类：Macro-F1。
  - 摘要：ROUGE-L。
  - 翻译：ChrF。
  - 数学/科学/符号推理：Accuracy。
- **模型**：
  - 12 个 LCLM：Llama-3.1 8B/70B、GLM-4-9B-Chat、Mistral Nemo 12B、Mistral Large 123B、Qwen2 7B/72B、Phi-3 mini/small/medium、Jamba-1.5-Mini、Gemini-1.5-Pro。
  - 开源模型使用 instruction-tuned 版本；>50B 模型使用量化版本，附录中比较了量化与非量化趋势。
- **对比/分析设置**：
  - 初步研究比较六类任务在 1K–128K 下的性能及上下文长度与性能的 Pearson 相关性。
  - SLR 分析选取部分模型，比较删除最相似/最不相似示例、同标签替换、BM25 与 SBERT 检索器。
  - MANYICLBENCH 上评估 12 个模型在 SSL 与 ASL 任务上的表现。
  - 错误分析聚焦 Llama-3.1-70B 与 Qwen2-72B，在 MATH、BBH、XLSUM 上比较 16K 与 128K 输出。
  - 附录还分析生成长度、ASL 任务间相关性、量化影响等。

## 4. 资源与算力

- 论文**未明确报告** GPU 型号、GPU 数量、训练时长或总计算量。
- 该工作主要是推理/评测型研究，不涉及从头训练模型；使用开源模型和 Gemini-1.5-Pro 商业模型。
- 文中仅说明：对参数量超过 50B 的开源模型使用量化版本运行，并在附录中验证量化与非量化模型趋势大致一致。
- 因此，无法从论文中准确总结具体算力开销；这是论文报告不够充分的一点。

## 5. 实验数量与充分性

- **实验规模较大**：
  - 12 个数据集、21 个子任务、8 个上下文长度（1K、2K、4K、8K、16K、32K、64K、128K）。
  - 12 个模型参与基准评测；初步趋势分析覆盖 11 个开源模型。
  - 每个任务 200 个测试样本、3 个随机种子。
  - 包含主实验、SLR 分析、替换/检索器稳健性分析、GCI 分析、Strong ASL 分析、量化对比、错误分析和大量定性案例。
- **充分性**：
  - 覆盖面较广，横跨任务类型、模型家族、模型规模和上下文长度，能支撑“任务受益程度不同”和“SSL/ASL 能力差异”的主要结论。
  - 通过同标签替换、BM25/SBERT 双检索器、量化/非量化对比等方式增强了稳健性。
- **客观与公平性**：
  - 使用相同测试样本、相同示例集合、随机化顺序和多种子，减少提示顺序与样本选择偏差。
  - 但仍有潜在偏差：部分大模型使用量化版本；不同模型 tokenizer 与长上下文训练策略不同；SLR 只在部分模型上计算；未报告显著性检验或置信区间。
- **总体判断**：实验设计较系统，足以支持论文主张；但不是穷尽式评估，部分结论依赖任务选择和模型子集。

## 6. 主要结论与发现

- **哪些任务受益于更多示例**：
  - 分类任务性能随示例数增加稳定提升，且上下文长度与性能强正相关。
  - 摘要任务总体有提升，但收益递减，小模型利用长上下文能力较弱。
  - 翻译任务没有清晰提升趋势，且不同语言/模型差异较大。
  - 科学与符号推理趋势不一致；数学任务只在强模型且提供逐步解/CoT 时明显受益。
- **任务能力分类**：
  - 分类任务普遍具有高 SLR，说明其高度依赖检索相似示例；BBH-geometric_shapes 也类似分类任务。
  - 数学、摘要、Dyck 语言、翻译错误检测、GPQA-CoT 等 SLR 接近 1，属于 ASL 任务，更依赖全局上下文理解。
  - 分类任务的高 SLR 也解释了其与上下文长度的强正相关。
- **MANYICLBENCH 评测发现**：
  - SSL 任务：多数模型在 16K 前稳步提升，32K 后开始下降；部分模型到 64K 后明显退化。
  - ASL 任务：更具挑战性，许多模型在 2K/4K 已表现不佳，16K 后显著下降；32K–128K 几乎所有模型都退化。
  - Gemini-1.5-Pro 在 ASL 上显著优于开源模型，并在 128K 保持较强稳定性；Qwen2-72B、GLM-4 也相对稳健。
  - **模型规模悖论**：更大模型不一定长上下文更稳；Mistral-Large 123B 在 32K 后剧烈下降，Llama-3.1-70B 在 128K 明显退化，甚至弱于小模型。
- **机制分析**：
  - SSL 任务中，仅使用 10% 最相似示例即可接近全量示例性能；删除最相似 10% 会显著掉分，说明 SSL 本质是检索主导。
  - ASL 任务没有检索捷径，需要综合全部示例；重复示例在强 ASL 任务上通常劣于唯一示例。
  - 错误分析显示 Llama-3.1-70B 在 128K 出现重复推理、计算错误、指令遵循变差和生成过长；Qwen2-72B 相对稳定。

## 7. 优点

- **问题定位清晰**：指出现有长上下文评测偏重检索，提出用 many-shot ICL 同时测检索与全局理解，切中评测缺口。
- **指标设计简洁有效**：SLR 用“删除最相似/最不相似示例”的操作化方式区分任务能力，直观且可复用；GCI 进一步区分“多样示例学习”与“重复模式利用”。
- **基准构建有依据**：MANYICLBENCH 不是简单堆数据集，而是基于 SLR/GCI 分析筛选任务，区分 SSL/ASL，并剔除主观性强或受多语言能力干扰的任务。
- **实验覆盖面广**：12 个模型、21 个子任务、1K–128K 多长度、多种子，包含量化对比、检索器替换、错误分析等，结论较有说服力。
- **发现具有实践价值**：揭示“模型大不等于长上下文强”、ASL 任务在 16K 即暴露瓶颈、SSL 可被少量相似示例满足等，对模型选型和评测设计有启发。
- **可复现性较好**：公开数据与代码，提示构造和评测指标描述较清楚。

## 8. 不足与局限

- **任务与语言覆盖有限**：仅限英文 ICL 任务；未覆盖多语言、检索增强生成（RAG）、多轮对话、代码库理解等其他长上下文场景。
- **数据污染未分析**：论文承认未研究预训练数据污染；虽然作者认为额外示例应提升而非损害性能，但污染仍可能影响结论解释。
- **模型与量化混杂**：大模型使用量化版本，虽附录显示趋势一致，但仍可能影响绝对性能和长上下文稳定性判断。
- **SLR 分析模型子集有限**：仅选取部分模型计算 SLR，且依赖 BM25/SBERT 相似度；检索相似度不等于模型内部注意力或语义相关性。
- **任务筛选有主观性**：排除 GoEmotions、翻译任务，以及 Strong ASL 去掉 ARC-Challenge 和 word_sorting，虽有理据，但会影响基准覆盖面与结论泛化。
- **评测规模与统计性**：每任务 200 个测试点、3 个种子，未报告显著性检验；不同模型 tokenizer、提示模板和长上下文训练策略可能带来混杂。
- **结论时效性**：LCLM 发展迅速，论文结论可能不适用于更新模型；性能下降也可能反映 SFT 长数据不足，而非架构根本缺陷。
- **算力报告缺失**：未提供 GPU 型号、数量、推理时长等资源信息，降低复现和成本评估的完整性。

（完）
