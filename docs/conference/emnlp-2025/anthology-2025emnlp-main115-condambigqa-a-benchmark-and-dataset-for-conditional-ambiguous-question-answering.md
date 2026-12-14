---
title: "CondAmbigQA: A Benchmark and Dataset for Conditional Ambiguous Question Answering"
title_zh: CondAmbigQA：面向条件性歧义问答的基准与数据集
authors: "Zongxi Li, Yang Li, Haoran Xie, S. Joe Qin"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.115.pdf"
tags: ["query:genai-llm"]
score: 7.0
evidence: 面向条件歧义问答与上下文对齐的基准
tldr: 针对大语言模型在问答中常假设与用户共享语境和意图、导致歧义查询和幻觉的问题，本文提出CondAmbigQA基准与数据集。该基准包含2000条歧义查询和条件感知评估指标，将条件作为显式上下文约束，并通过检索式标注识别隐含假设。研究为评估生成式语言模型的上下文对齐与歧义处理能力提供了系统化测试平台。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.115
canonical_id: "work:571b012cf0c012b82a937335"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main115/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 600, \"height\": 600}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main115/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main115/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 512, \"height\": 512}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main115/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 512, \"height\": 512}]"
motivation: 大语言模型常默认与用户共享语境，导致歧义问答和潜在幻觉。
method: 构建包含2000条歧义查询的基准，引入条件约束和条件感知评估指标。
result: 提供检索式标注流程以识别隐含假设，支持系统评估模型的语境对齐能力。
conclusion: 该基准推动生成式语言模型在上下文约束和歧义消解方面的评测研究。
---

## 摘要
用户常常假设大型语言模型（LLMs）与其在上下文和意图上具有相同的认知对齐，导致他们在问答（QA）中省略关键信息并产生歧义查询。基于未对齐假设的回答可能被视为幻觉。因此，识别可能的隐含假设在QA中至关重要。为应对这一根本挑战，我们提出条件歧义问答（CondAmbigQA），一个包含2,000条歧义查询和条件感知评估指标的基准。我们的研究率先将“条件”作为显式上下文约束，通过基于检索的标注解决QA任务中的歧义，其中检索到的维基百科片段有助于识别给定查询的可能解释并据此标注答案。实验表明，在回答前考虑条件的模型将答案准确率提高了11.75%，当显式提供条件时还可额外提升7.15%。这些结果突出表明，表观幻觉可能源于查询本身的歧义而非模型失败，并证明了条件推理在QA中的有效性，为研究者提供了严格评估的工具。

## Abstract
Users often assume that large language models (LLMs) share their cognitive alignment of context and intent, leading them to omit critical information in question-answering (QA) and produce ambiguous queries. Responses based on misaligned assumptions may be perceived as hallucinations. Therefore, identifying possible implicit assumptions is crucial in QA. To address this fundamental challenge, we propose Conditional Ambiguous Question-Answering (CondAmbigQA), a benchmark comprising 2,000 ambiguous queries and condition-aware evaluation metrics. Our study pioneers “conditions” as explicit contextual constraints that resolve ambiguities in QA tasks through retrieval-based annotation, where retrieved Wikipedia fragments help identify possible interpretations for a given query and annotate answers accordingly. Experiments demonstrate that models considering conditions before answering improve answer accuracy by 11.75%, with an additional 7.15% gain when conditions are explicitly provided. These results highlight that apparent hallucinations may stem from inherent query ambiguity rather than model failure, and demonstrate the effectiveness of condition reasoning in QA, providing researchers with tools for rigorous evaluation.