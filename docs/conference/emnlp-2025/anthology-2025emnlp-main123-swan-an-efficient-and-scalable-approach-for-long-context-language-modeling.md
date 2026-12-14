---
title: "SWAN: An Efficient and Scalable Approach for Long-Context Language Modeling"
title_zh: SWAN：一种高效且可扩展的长上下文语言建模方法
authors: "Krishna C Puvvada, Faisal Ladhak, Santiago Akle Serano, Cheng-Ping Hsieh, Shantanu Acharya, Somshubra Majumdar, Fei Jia, Samuel Kriman, Simeng Sun, Dima Rekesh, Boris Ginsburg"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.123.pdf"
tags: ["query:genai-llm"]
score: 7.0
evidence: 面向长上下文语言建模的因果Transformer架构
tldr: 长上下文建模通常需要在超长序列上额外训练，代价高昂。本文提出SWAN，一种解码器式因果Transformer架构，交替堆叠无位置编码层与带旋转位置编码的滑动窗口注意力层，并在推理时动态缩放注意力分数。实验表明SWAN无需额外长上下文训练即可实现强长度外推，且训练成本更低、推理吞吐更高，为可扩展的长上下文处理提供了架构方案。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.123
canonical_id: "work:b11e5d27a7a05c59a5d332dd"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 595, \"height\": 450}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 615, \"height\": 452}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-003.webp\", \"caption\": \"\", \"page\": 4, \"index\": 3, \"width\": 846, \"height\": 433}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-004.webp\", \"caption\": \"\", \"page\": 4, \"index\": 4, \"width\": 846, \"height\": 433}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-005.webp\", \"caption\": \"\", \"page\": 5, \"index\": 5, \"width\": 4154, \"height\": 2353}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-006.webp\", \"caption\": \"\", \"page\": 14, \"index\": 6, \"width\": 4153, \"height\": 2353}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-007.webp\", \"caption\": \"\", \"page\": 15, \"index\": 7, \"width\": 3600, \"height\": 2100}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main123/fig-008.webp\", \"caption\": \"\", \"page\": 15, \"index\": 8, \"width\": 4483, \"height\": 2221}]"
motivation: 现有长上下文建模往往依赖额外长序列训练，计算成本高且外推能力有限。
method: 提出SWAN架构，交替使用无位置编码层与带旋转位置编码的滑动窗口注意力，并动态缩放注意力分数。
result: 实验表明其无需额外长上下文训练即可实现强长度外推，且训练更省、推理吞吐更高。
conclusion: SWAN为高效可扩展的长上下文语言建模提供了新的Transformer架构设计。
---

## 摘要
我们提出 SWAN，一种仅解码器风格的因果 Transformer 架构，能够稳健地泛化到显著长于训练时所见序列长度的序列。SWAN 交替使用无位置编码（NoPE）的层和配备旋转位置编码的滑动窗口注意力层（SWA-RoPE），并在推理期间对注意力分数应用动态缩放机制。实验表明，SWAN 无需额外的长上下文训练即可实现较强的长度外推。此外，SWAN 比标准 Transformer 架构具有更高的计算效率，从而降低训练成本并提高推理吞吐量。我们进一步证明，现有的预训练仅解码器模型可以通过极少的持续训练适配到 SWAN 架构，从而支持扩展上下文。总体而言，我们的工作提出了一种稳健且高效地将语言模型扩展到更长上下文的有效方法。

## Abstract
We present SWAN, a causal Transformer architecture in the decoder-only style that generalizes robustly to sequence lengths substantially longer than those seen during training. SWAN interleaves layers without positional encodings (NoPE) and sliding-window attention layers equipped with rotary positional encodings (SWA-RoPE), and applies a dynamic scaling mechanism for attention scores during inference. Experiments demonstrate that SWAN achieves strong length extrapolation without requiring additional long-context training. In addition, SWAN is more computationally efficient than the standard Transformer architecture, resulting in lower training cost and higher inference throughput. We further demonstrate that existing pre-trained decoder-only models can be adapted to the SWAN architecture with minimal continued training, enabling extended contexts. Overall, our work presents an effective approach for scaling language models to longer contexts in a robust and efficient manner.