---
title: "NoLiMa: Long-Context Evaluation Beyond Literal Matching"
title_zh: NoLiMa：超越字面匹配的长上下文评估
authors: "Ali Modarressi, Hanieh Deilamsalehy, Franck Dernoncourt, Trung Bui, Ryan A. Rossi, Seunghyun Yoon, Hinrich Schuetze"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/modarressi25a/modarressi25a.pdf"
tags: ["query:genai-llm"]
score: 7.0
evidence: 要求潜在关联推理而非字面匹配的长上下文基准
tldr: 现有长上下文评测常用大海捞针式检索，但模型可利用问题与目标间的字面匹配走捷径。作者提出NoLiMa基准，精心设计词面重叠极小的测试样本，迫使模型推断潜在关联才能定位目标信息。基于该基准的评估更能反映模型真实的长上下文能力。这为长上下文与上下文处理能力的评测提供了更严格的标准。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-0oshx1hisa
canonical_id: "work:0bfe037e74e490b62b272e30"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/modarressi25a/modarressi25a.pdf"
official_link: "https://proceedings.mlr.press/v267/modarressi25a.html"
conference_acceptance_status: accepted
motivation: 现有长上下文评测可被词面匹配捷径简化，难以真实考察长上下文能力。
method: 构建NoLiMa基准，设计问题与目标信息词面重叠极小的测试集，要求模型推断潜在关联。
result: 在该基准上模型必须进行潜在关联推理，从而暴露其长上下文能力的真实水平。
conclusion: 为超越字面匹配的长上下文评测提供了更严格的基准。
---

## 摘要
近期大语言模型（LLMs）支持从128K到1M token的长上下文。评估这些能力的流行方法是“大海捞针”（needle-in-a-haystack, NIAH）测试，即从“草堆”（长无关上下文）中检索“针”（相关信息）。该方法的扩展包括增加干扰项、事实链和上下文内推理。然而，在这些基准中，模型可以利用针与草堆之间已有的字面匹配来简化任务。
为解决这一问题，我们提出 NoLiMa，一个扩展 NIAH 的基准，采用精心设计的针集合，其中问题与针之间的词汇重叠极少，要求模型推断潜在关联以在草堆中定位针。我们评估了13个声称支持至少128K token上下文的主流LLM。虽然它们在短上下文（<1K）中表现良好，但随着上下文长度增加，性能显著下降。例如在32K时，11个模型降至其强短长度基线的50%以下。即使GPT-4o这一表现最好的例外之一，也从近乎完美的基线99.3%下降到69.7%。我们的分析表明，这些下降源于当缺乏字面匹配时，注意力机制在更长上下文中面临更大困难，从而更难检索相关信息。
即使增强推理能力或使用CoT提示的模型，也难以在长上下文中保持性能。
我们在 https://github.com/adobe-research/NoLiMa 公开发布数据集和评估代码。

## Abstract
Recent large language models (LLMs) support long contexts ranging from 128K to 1M tokens. A popular method for evaluating these capabilities is the needle-in-a-haystack (NIAH) test, which involves retrieving a "needle" (relevant information) from a "haystack" (long irrelevant context). Extensions of this approach include increasing distractors, fact chaining, and in-context reasoning. However, in these benchmarks, models can exploit existing literal matches between the needle and haystack to simplify the task. 
To address this, we introduce NoLiMa, a benchmark extending NIAH with a carefully designed needle set, where questions and needles have minimal lexical overlap, requiring models to infer latent associations to locate the needle within the haystack. We evaluate 13 popular LLMs that claim to support contexts of at least 128K tokens. While they perform well in short contexts (<1K), performance degrades significantly as context length increases. At 32K, for instance, 11 models drop below 50% of their strong short-length baselines. Even GPT-4o, one of the top-performing exceptions, experiences a reduction from an almost-perfect baseline of 99.3% to 69.7%. Our analysis suggests these declines stem from the increased difficulty the attention mechanism faces in longer contexts when literal matches are absent, making it harder to retrieve relevant information. 
Even models enhanced with reasoning capabilities or CoT prompting struggle to maintain performance in long contexts.
We publicly release the dataset and evaluation code at https://github.com/adobe-research/NoLiMa.