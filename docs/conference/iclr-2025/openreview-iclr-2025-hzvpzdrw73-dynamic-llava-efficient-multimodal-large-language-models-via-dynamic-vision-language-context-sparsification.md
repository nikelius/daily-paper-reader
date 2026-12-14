---
title: "Dynamic-LLaVA: Efficient Multimodal Large Language Models via Dynamic Vision-language Context Sparsification"
title_zh: Dynamic-LLaVA：通过动态视觉-语言上下文稀疏化实现高效多模态大语言模型
authors: "Wenxuan Huang, Zijie Zhai, Yunhang Shen, Shaosheng Cao, Fei Zhao, Xiangfeng Xu, Zheyu Ye, Shaohui Lin"
date: 2025-01-22
pdf: "https://proceedings.iclr.cc/paper_files/paper/2025/file/aeafb73dfed3007ec5299be1604d6f99-Paper-Conference.pdf"
tags: ["query:genai-llm"]
score: 7.0
evidence: 面向高效多模态大模型的动态视觉-语言上下文稀疏化
tldr: 多模态大模型在解码阶段推理计算和内存随输出增长，预填充阶段的视觉上下文压缩收益会逐渐消失。作者提出Dynamic-LLaVA动态视觉-语言上下文稀疏化框架，在预填充阶段动态削减视觉上下文冗余，并在解码阶段继续降低开销。实验显示该方法在维持理解与推理性能的同时提升了效率。这为高效多模态大模型的上下文管理提供了跨阶段方案。
source: ICLR-2025-Accepted
selection_source: topic_research
id: openreview-iclr-2025-hzvpzdrw73
canonical_id: "work:d2aee18a6f5b929777653b4d"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
official_pdf_url: "https://proceedings.iclr.cc/paper_files/paper/2025/file/aeafb73dfed3007ec5299be1604d6f99-Paper-Conference.pdf"
official_link: "https://proceedings.iclr.cc/paper_files/paper/2025/hash/aeafb73dfed3007ec5299be1604d6f99-Abstract-Conference.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 5659, \"height\": 1459}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-002.webp\", \"caption\": \"\", \"page\": 5, \"index\": 2, \"width\": 5816, \"height\": 2445}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-003.webp\", \"caption\": \"\", \"page\": 18, \"index\": 3, \"width\": 5750, \"height\": 5057}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-004.webp\", \"caption\": \"\", \"page\": 20, \"index\": 4, \"width\": 3302, \"height\": 3105}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-005.webp\", \"caption\": \"\", \"page\": 21, \"index\": 5, \"width\": 1952, \"height\": 990}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-006.webp\", \"caption\": \"\", \"page\": 26, \"index\": 6, \"width\": 2452, \"height\": 2982}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-007.webp\", \"caption\": \"\", \"page\": 27, \"index\": 7, \"width\": 2402, \"height\": 4158}, {\"url\": \"assets/figures/openreview/openreview-iclr-2025-hzvpzdrw73/fig-008.webp\", \"caption\": \"\", \"page\": 28, \"index\": 8, \"width\": 3850, \"height\": 5940}]"
motivation: 多模态大模型推理时视觉上下文冗余，导致计算与显存随解码过程不断增长。
method: 提出动态视觉-语言上下文稀疏化框架，在预填充与解码阶段分别动态削减冗余视觉上下文。
result: 实验表明该方法在保持多模态理解与推理性能的同时显著降低推理计算与内存开销。
conclusion: 为高效多模态大模型提供了跨阶段的上下文稀疏化管理方案。
---

## 摘要
多模态大语言模型（MLLMs）在视觉理解、推理和交互方面取得了显著成功。然而，在解码过程中，随着输出 token 的生成，推理计算量和内存占用逐步增加，直接影响 MLLMs 的效率。现有方法试图降低视觉上下文冗余以实现高效 MLLMs。遗憾的是，预填充阶段视觉上下文缩减带来的效率收益在解码阶段逐渐减弱。为解决该问题，我们提出了动态视觉-语言上下文稀疏化框架 Dynamic-LLaVA，该框架在预填充阶段动态降低视觉上下文冗余，并在解码阶段减少所生成语言上下文的内存与计算开销。Dynamic-LLaVA 针对不同推理模式（即预填充、无 KV 缓存解码与有 KV 缓存解码）设计了定制的稀疏化推理方案，以实现 MLLMs 的高效推理。在实践中，Dynamic-LLaVA 可将预填充阶段的计算消耗降低约 75%。同时，在 MLLMs 的整个生成过程中，得益于视觉-语言上下文稀疏化，Dynamic-LLaVA 在无 KV 缓存解码下降低约 50% 的计算消耗，而在有 KV 缓存解码时节省约 50% 的 GPU 内存开销。大量实验还表明，与全上下文推理基线相比，Dynamic-LLaVA 在理解与生成能力下降可忽略甚至性能提升的情况下，实现了 MLLMs 的高效推理。代码见 https://github.com/Osilly/dynamic_llava。

## Abstract
Multimodal Large Language Models (MLLMs) have achieved remarkable success in vision understanding, reasoning, and interaction. However, the inference computation and memory increase progressively with the generation of output tokens during decoding, directly affecting the efficacy of MLLMs. Existing methods attempt to reduce the vision context redundancy to achieve efficient MLLMs. Unfortunately, the efficiency benefits of the vision context reduction in the prefill stage gradually diminish during the decoding stage. To address this problem, we proposed a dynamic vision-language context sparsification framework Dynamic-LLaVA, which dynamically reduces the redundancy of vision context in the prefill stage and decreases the memory and computation overhead of the generated language context during decoding. Dynamic-LLaVA designs a tailored sparsification inference scheme for different inference modes, i.e., prefill, decoding with and without KV cache, to achieve efficient inference of MLLMs. In practice, Dynamic-LLaVA can reduce computation consumption by $\sim$75\% in the prefill stage. Meanwhile, throughout the entire generation process of MLLMs, Dynamic-LLaVA reduces the $\sim$50\% computation consumption under decoding without KV cache, while saving $\sim$50\% GPU memory overhead when decoding with KV cache, due to the vision-language context sparsification. Extensive experiments also demonstrate that Dynamic-LLaVA achieves efficient inference for MLLMs with negligible understanding and generation ability degradation or even performance gains compared to the full-context inference baselines. Code is available at https://github.com/Osilly/dynamic_llava.