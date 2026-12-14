---
title: Scalable Context Orchestration for Serving LLMs Over Voice
title_zh: 面向语音场景服务大语言模型的可扩展上下文编排
authors: "Linyi Jiang, Silvery D. Fu, Yifei Zhu"
date: 2026-09-28
pdf: "https://dl.acm.org/doi/pdf/10.1145/3830418.3843860"
tags: ["query:genai-llm"]
score: 9.0
evidence: 面向语音服务大模型的可扩展上下文编排系统
tldr: 论文针对现有大语言模型系统将对话上下文表示为扁平且不断增长的消息序列，忽略语速、背景噪声和丢包等语音特定上下文的问题，提出可扩展上下文编排系统llmovoice。该系统显式建模语音交互中的多模态上下文，以提升回复与用户偏好的一致性、恶劣环境下的交互质量并降低长会话成本。研究将上下文操作系统思想落地到语音服务场景，为生成式AI的上下文管理提供了系统级方案。
source: SOSP-2026-ACM
selection_source: topic_research
id: sosp-2026-scalable-context-orchestration-for-serving-llms-over-voice
canonical_id: "doi:10.1145/3830418.3843860"
publication_date: 2026-09-28
publication_date_precision: day
publication_date_source: "https://api.crossref.org/works/10.1145/3830418.3843867"
publication_date_kind: proceedings
conference_acceptance_status: accepted
motivation: 语音AI服务需要理解用户如何说及音频环境，但现有系统把上下文压成扁平消息序列。
method: 提出llmovoice上下文编排系统，显式表示语速、噪声、丢包等语音特定上下文。
result: 该系统有望提升回复对齐、恶劣环境鲁棒性并降低长语音会话成本。
conclusion: 将上下文操作系统理念应用于LLM语音服务，是上下文编排的系统级实践。
---

## 摘要
随着大语言模型（LLMs）的进展使口语交互更加自然和易用，语音AI应用日益普及。为这些应用提供服务不仅需要考虑用户说了什么，还需要考虑用户如何说（如语速）以及音频采集和传输的条件（如背景噪声和丢包）。然而，现有LLM系统将对话上下文表示为扁平且不断增长的消息序列，使语音特定上下文隐含在音频中。因此，它们可能生成与用户偏好不一致的回复，在不利环境条件下降低交互质量，并在长时间语音会话中产生高成本。我们提出 llmovoice，一种上下文管理中间件，它显式建模语音上下文并编排其使用。在每一轮中，llmovoice 根据当前用户输入、相关交互历史以及显式的副语言和环境状态构建有界的语音上下文。然后，它使用服务中的LLM对该上下文进行推理，并生成指导系统如何响应的运行时指令。我们在真实语音应用和基准测试上评估 llmovoice。它将语速对齐误差降低52.4%，在丢包条件下将误打断率从46.0%降至0.9%，并将模型使用成本降低79.2%。对于长会话，llmovoice 将每轮成本最多降低24.9倍，同时保留高达98.7%的基线回答质量。

## Abstract
Voice AI applications are gaining popularity as advances in large language models (LLMs) enable more natural and accessible spoken interactions. Serving these applications requires accounting not only for what users say, but also for how they speak (e.g., speaking rate) and the conditions under which their audio is captured and transmitted (e.g., background noise and packet loss). However, existing LLM systems represent conversation context as a flat, growing sequence of messages, leaving voice-specific context implicit in the audio. As a result, they can generate responses that are poorly aligned with user preferences, degrade interaction quality under adverse environmental conditions, and incur high costs over long voice sessions. We present llmovoice, a context-management middleware that explicitly models voice context and orchestrates its use. At each turn, llmovoice constructs a bounded voice context from the current user input, relevant interaction history, and explicit paralinguistic and environmental states. It then uses the serving LLM to reason over this context and generate runtime directives that guide how the system responds. We evaluate llmovoice on real-world voice applications and benchmarks. It reduces speaking-rate alignment error by 52.4%, lowers the false-interruption rate from 46.0% to 0.9% under packet loss, and reduces model usage cost by 79.2%. For long sessions, llmovoice reduces per-turn cost by up to 24.9× while retaining up to 98.7% of baseline answer quality.