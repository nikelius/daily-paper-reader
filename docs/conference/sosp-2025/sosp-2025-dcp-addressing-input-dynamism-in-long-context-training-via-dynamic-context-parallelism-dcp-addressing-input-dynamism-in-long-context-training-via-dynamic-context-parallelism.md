---
title: "DCP: Addressing Input Dynamism In Long-Context Training via Dynamic Context Parallelism"
title_zh: DCP：通过动态上下文并行应对长上下文训练中的输入动态性
authors: "Chenyu Jiang, Zhenkun Cai, Ye Tian, Yida Wang, Chuan Wu"
date: 2025-10-12
pdf: "https://dl.acm.org/doi/pdf/10.1145/3731569.3764849"
tags: ["query:genai-llm"]
score: 8.0
evidence: 面向生成式AI长上下文训练的动态上下文并行框架
tldr: 长上下文训练是当前生成式大模型的重要趋势，但已有上下文并行方法采用静态切分配置，忽视了样本序列长度与注意力模式的动态差异，导致通信开销和计算不均衡。本文提出DCP动态上下文并行框架，对数据和计算进行细粒度分块并灵活映射到设备。实验表明该方法能有效降低通信开销并改善负载均衡，为高效长上下文训练提供了系统级支持。
source: SOSP-2025-ACM
selection_source: topic_research
id: sosp-2025-dcp-addressing-input-dynamism-in-long-context-training-via-dynamic-context-parallelism
canonical_id: "doi:10.1145/3731569.3764849"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 现有上下文并行采用静态配置，无法适应长上下文训练数据的序列长度与注意力模式动态变化。
method: 提出DCP框架，对数据与计算做细粒度分块并灵活映射到设备，实现动态上下文并行。
result: 实验表明DCP减少冗余通信开销并缓解计算不均衡，提升长上下文训练效率。
conclusion: 动态、细粒度的上下文并行配置可更好支撑现代大模型的长上下文训练。
---

## 摘要
上下文并行已成为支持长上下文训练的一项关键技术，而长上下文训练是现代大型模型生成式 AI 中日益增长的趋势。然而，现有上下文并行方法依赖于静态并行化配置，忽略了训练数据的动态特性，具体而言，即不同样本间序列长度和 token 关系（即注意力模式）的可变性。因此，这些方法常常遭受不必要的通信开销和计算不均衡。本文提出 DCP，一种动态上下文并行训练框架，它引入了对数据和计算的细粒度分块划分。通过支持将数据块和计算块灵活映射到设备，DCP 能够适应不同的序列特征，有效减少通信并改善内存与计算平衡。微基准测试表明，DCP 在因果掩码下将注意力加速 1.19x~2.45x，在稀疏注意力模式下加速 2.15x~3.77x。此外，我们观察到在因果掩码下端到端训练最高加速 0.94x~1.16x，在稀疏掩码下最高加速 1.00x~1.46x。

## Abstract
Context parallelism has emerged as a key technique to support long-context training, a growing trend in generative AI for modern large models. However, existing context parallel methods rely on static parallelization configurations that overlook the dynamic nature of training data, specifically, the variability in sequence lengths and token relationships (i.e., attention patterns) across samples. As a result, these methods often suffer from unnecessary communication overhead and imbalanced computation. In this paper, we present DCP, a dynamic context parallel training framework that introduces fine-grained blockwise partitioning of both data and computation. By enabling flexible mapping of data and computation blocks to devices, DCP can adapt to varying sequence characteristics, effectively reducing communication and improving memory and computation balance. Micro-benchmarks demonstrate that DCP accelerates attention by 1.19x~2.45x under causal masks and 2.15x~3.77x under sparse attention patterns. Additionally, we observe up to 0.94x~1.16x end-to-end training speed-up for causal masks, and 1.00x~1.46x for sparse masks.