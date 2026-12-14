---
title: "AIM: Let Any Multimodal Large Language Models Embrace Efficient In-Context Learning"
title_zh: AIM：让任意多模态大语言模型拥抱高效的上下文学习
authors: "Jun Gao, Qian Qiao, Tianxiang Wu, Zili Wang, Ziqiang Cao, Wenjie Li"
date: 2025-04-11
pdf: "https://ojs.aaai.org/index.php/AAAI/article/download/32316/34471"
tags: ["query:genai-llm"]
score: 7.0
evidence: 在视觉token压力下实现高效多模态上下文学习，与多模态上下文建模相关
tldr: 针对多模态大语言模型难以利用多图像示例、且视觉token随示例增加而严重挑战硬件的问题，作者提出通用轻量框架AIM。该方法基于内部LLM在生成时更关注语言模态的观察，对多模态示例进行高效压缩与适配，使任意MLLM能够执行多模态上下文学习。实验表明AIM可在控制视觉token开销的同时保持ICL性能，为多模态长上下文和上下文示例管理提供了可迁移方案。
source: AAAI-2025-Accepted
selection_source: topic_research
id: aaai-2025-32316
canonical_id: "work:a07b7788a60cf1c5670d286f"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 多模态大模型做上下文学习时受单图训练限制，且大量视觉token挑战硬件并降低ICL性能。
method: 提出轻量通用框架AIM，利用内部LLM更关注语言模态的发现，压缩或重排多模态示例以支持高效ICL。
result: 使任意MLLM能读取多模态示例并在增加示例时保持可接受的硬件开销和ICL性能。
conclusion: 为多模态上下文学习和长视觉上下文管理提供可迁移方法，但非上下文OS。
---

## 摘要
上下文学习（ICL）推动大语言模型（LLMs）在不更新数十亿参数的情况下，在下游任务上展现出涌现能力。然而，在多模态大语言模型（MLLMs）领域，两个问题阻碍了多模态 ICL 的应用：（1）大多数主流 MLLMs 仅在单图像数据集上训练，使其无法读取额外的多模态示例。（2）随着示例增多，数千个视觉 token 对硬件构成很大挑战，并降低 ICL 性能。在初步探索中，我们发现内部 LLM 在生成过程中更关注多模态示例中的语言模态。因此，我们提出一种通用且轻量的框架 AIM，通过将多模态示例的图像信息聚合到对应文本标签的潜在空间来解决上述问题。聚合后，AIM 用生成的融合虚拟 token 替换每个示例，其长度被缩减至与其文本相同。除了缩短输入长度外，AIM 进一步升级在图像-文本对预训练的 MLLMs 以支持多模态 ICL，因为示例中的图像被忽略。此外，受益于独立聚合不同示例，AIM 配置了示例库（Demonstration Bank，DB）以避免重复聚合，从而显著提升模型效率。我们在 QWen-VL 和 LLaVA-Next 上构建 AIM，并在图像描述、VQA 和仇恨言论检测上对 AIM 进行全面评估。出色的结果表明，AIM 为升级 MLLMs 以支持多模态 ICL 提供了一种高效且有效的解决方案。

## Abstract
In-context learning (ICL) advances Large Language Models (LLMs) exhibiting emergent ability on downstream tasks without updating billions of parameters. However, in the area of multimodal Large Language Models (MLLMs), two problems hinder the application of multimodal ICL: (1) Most primary MLLMs are only trained on single-image datasets, making them unable to read extra multimodal demonstrations. (2) With the demonstrations increasing, thousands of visual tokens highly challenge hardware and degrade ICL performance. During preliminary explorations, we discovered that the inner LLM focuses more on the linguistic modality within multimodal demonstrations during generation. Therefore, we propose a general and lightweight framework AIM to tackle the mentioned problems through Aggregating Image information of Multimodal demonstrations to the latent space of the corresponding textual labels. After aggregation, AIM substitutes each demonstration with generated fused virtual tokens whose length is reduced to the same as its texts. Except for shortening input length, AIM further upgrades MLLMs pre-trained on image-text pairs to support multimodal ICL, as images from demonstrations are disregarded. Furthermore, benefiting from aggregating different demonstrations independently, AIM configures Demonstration Bank (DB) to avoid repeated aggregation, which significantly boosts model efficiency. We build AIM upon QWen-VL and LLaVA-Next, and AIM is comprehensively evaluated on image caption, VQA, and hateful speech detection. Outstanding results reveal that AIM provides an efficient and effective solution in upgrading MLLMs for multimodal ICL.