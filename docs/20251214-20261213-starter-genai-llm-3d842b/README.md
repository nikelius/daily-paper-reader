# genai-llm · 入门导读

<div class="dpr-topic-result-actions"><button type="button" class="arxiv-tool-btn" data-topic-copy="docs/20251214-20261213-starter-genai-llm-3d842b/papers.md">复制完整清单</button> <a class="arxiv-tool-btn" href="docs/20251214-20261213-starter-genai-llm-3d842b/papers.md" download data-no-router>下载 Markdown 清单</a></div>

- **研究方向**：生成式人工智能和大语言模型相关论文 原始语义意图（必须保留已有的全部限定，仅在原需求内收窄）： research papers on generative artificial intelligence studies and papers on large language models transformer architecture for language models multimodal large language models and generative artificial intelligence evaluation benchmarks for generative language models Survey research on generative artificial intelligence and large language models Methods for training and aligning large language models Evaluation and benchmarking of generative language models 本次研究限定（具体研究问题）：Context OS 请生成符合原始语义意图及本次限定的英文检索词和语义查询，关键词最多4个，应体现正向限定条件，不要仅重复原来的宽泛方向，也不得丢掉原有范围限定。排除要求保留为评审语义，不宣称执行关键词NOT过滤。
- **本次细化**：Context OS
- **覆盖范围**：arXiv 2025-12-14 ~ 2026-12-13；顶会近 24 个月（2024-12-14 ~ 2026-12-13）
- **精选论文**：共 50 篇（精读 30 篇 · 速读 20 篇）

> 说明：导读基于窗口内精选论文的标题、摘要与速览整理，不代表完整领域史，关键结论请结合原文核验。

## 方向概览

“Context OS”方向关注如何把大语言模型的上下文从被动的扁平输入序列，升级为可显式建模、分层存储、动态调度与治理的系统对象。当前技术脉络大致分为三条：一是以操作系统隐喻设计记忆层级与上下文编排中间件（MemoryOS、llmovoice、Context Cartography）；二是以架构与推理优化手段压缩或扩展上下文窗口（KV 缓存管理、上下文压缩、位置编码外推）；三是以对齐与基准评测衡量模型对上下文的忠实性、依从性与长程推理能力（Context-DPO、CASE-Bench、NoLiMa 等）。关键挑战在于：上下文空间存在显著性不对称与熵累积，压缩与扩展往往以牺牲忠实性或短文本能力为代价，且缺乏统一的形式化治理语言与跨场景评测标准。

**核心代表论文：**

- [Memory OS of AI Agent](/conference/emnlp-2025/anthology-2025emnlp-main1318-memory-os-of-ai-agent)（`EMNLP25` · 9.0分） — AI Agent 的记忆操作系统
- [Scalable Context Orchestration for Serving LLMs Over Voice](/conference/sosp-2026/sosp-2026-scalable-context-orchestration-for-serving-llms-over-voice-scalable-context-orchestration-for-serving-llms-over-voice)（`SOSP26` · 9.0分） — 面向语音场景服务大语言模型的可扩展上下文编排
- [Context Cartography: Toward Structured Governance of Contextual Space in Large Language Model Systems](/20251214-20261213-starter-genai-llm-3d842b/2603.20578v1-context-cartography-toward-structured-governance-of-contextual-space-in-large-language-model-systems)（`Arxiv2603` · 9.0分） — 上下文制图学：迈向大语言模型系统中上下文空间的结构化治理
- [Context-DPO: Aligning Language Models for Context-Faithfulness](/conference/acl-2025/anthology-2025findings-acl536-context-dpo-aligning-language-models-for-context-faithfulness)（`ACL25` · 9.0分） — Context-DPO：对齐语言模型以提升上下文忠实性
- [LaCache: Ladder-Shaped KV Caching for Efficient Long-Context Modeling of Large Language Models](/conference/icml-2025/openreview-icml-2025-sdjztxdo35-lacache-ladder-shaped-kv-caching-for-efficient-long-context-modeling-of-large-language-models)（`ICML25` · 9.0分） — LaCache：用于大语言模型高效长上下文建模的阶梯形KV缓存
- [NoLiMa: Long-Context Evaluation Beyond Literal Matching](/conference/icml-2025/openreview-icml-2025-0oshx1hisa-nolima-long-context-evaluation-beyond-literal-matching)（`ICML25` · 7.0分） — NoLiMa：超越字面匹配的长上下文评估

## 1. 上下文操作系统与记忆治理范式

这一路线把上下文视为需要被操作系统式管理的资源，而非一次性拼接的提示。MemoryOS 借鉴操作系统内存管理，设计短期、中期、长期个人记忆三级存储与动态更新策略，为智能体长期对话提供分层记忆调度；llmovoice 将同一思想落地到语音服务，显式建模语速、噪声、丢包等语音特定上下文，并在每轮构造有界上下文以控制成本；Context Cartography 则更进一步，提出黑雾、灰雾、可见场三元分区与七类制图算子，为上下文空间的结构化治理提供形式化语言。三者思路差异在于：MemoryOS 与 llmovoice 是工程系统实现，强调存储层级与运行时编排；Context Cartography 是概念框架，强调对上下文变换操作的分类与可检验预测。适用边界上，前两者面向具体交互场景，后者更适合作为设计诊断与基准构造的元语言。

**相关论文：**

- [Memory OS of AI Agent](/conference/emnlp-2025/anthology-2025emnlp-main1318-memory-os-of-ai-agent)（`EMNLP25` · 9.0分） — AI Agent 的记忆操作系统
- [Scalable Context Orchestration for Serving LLMs Over Voice](/conference/sosp-2026/sosp-2026-scalable-context-orchestration-for-serving-llms-over-voice-scalable-context-orchestration-for-serving-llms-over-voice)（`SOSP26` · 9.0分） — 面向语音场景服务大语言模型的可扩展上下文编排
- [Context Cartography: Toward Structured Governance of Contextual Space in Large Language Model Systems](/20251214-20261213-starter-genai-llm-3d842b/2603.20578v1-context-cartography-toward-structured-governance-of-contextual-space-in-large-language-model-systems)（`Arxiv2603` · 9.0分） — 上下文制图学：迈向大语言模型系统中上下文空间的结构化治理

## 2. 长上下文窗口的压缩、缓存与架构扩展

该子方向聚焦 Transformer 在长上下文下的效率瓶颈：KV 缓存线性增长与自注意力二次复杂度。LaCache 以阶梯形 KV 缓存模式跨层存储键值对，并用迭代压缩机制为新生 token 腾出空间；D2O 在层级别与 token 级别动态判别缓存重要性，引入补偿机制召回被误删 token；Latent-Condensed Attention 则在多头潜在注意力的压缩潜在空间中直接聚合语义向量并保留位置键，实现缓存与计算的联合优化。三者分别代表“跨层布局”“动态驱逐与补偿”“潜在空间浓缩”三种技术路线。其共同边界是：压缩率越高，长程依赖与细节召回的风险越大，需在固定预算下权衡生成质量。Core Context Aware Transformer 与 SharedLLM 则从注意力模块与模型堆叠角度提供即插即用的长上下文建模替代方案。

**相关论文：**

- [LaCache: Ladder-Shaped KV Caching for Efficient Long-Context Modeling of Large Language Models](/conference/icml-2025/openreview-icml-2025-sdjztxdo35-lacache-ladder-shaped-kv-caching-for-efficient-long-context-modeling-of-large-language-models)（`ICML25` · 9.0分） — LaCache：用于大语言模型高效长上下文建模的阶梯形KV缓存
- [&#36;&#92;text{D}_{2}&#92;text{O}&#36;: Dynamic Discriminative Operations for Efficient Long-Context Inference of Large Language Models](/conference/iclr-2025/openreview-iclr-2025-hzbfoudjht-textd2texto-dynamic-discriminative-operations-for-efficient-long-context-inference-of-large-language-models)（`ICLR25` · 9.0分） — &#36;&#92;text{D}_{2}&#92;text{O}&#36;：用于大语言模型高效长上下文推理的动态判别操作
- [Latent-Condensed Transformer for Efficient Long Context Modeling](/20251214-20261213-starter-genai-llm-3d842b/2604.12452v2-latent-condensed-transformer-for-efficient-long-context-modeling)（`Arxiv2604` · 9.0分） — 面向高效长上下文建模的潜在压缩Transformer
- [Core Context Aware Transformers for Long Context Language Modeling](/conference/icml-2025/openreview-icml-2025-mahpzndus4-core-context-aware-transformers-for-long-context-language-modeling)（`ICML25` · 9.0分） — 用于长上下文语言建模的核心上下文感知Transformer
- [Stacked from One: Multi-Scale Self-Injection for Context Window Extension](/20251214-20261213-starter-genai-llm-3d842b/2603.04759v2-stacked-from-one-multi-scale-self-injection-for-context-window-extension)（`Arxiv2603` · 9.0分） — 同源堆叠：面向上下文窗口扩展的多尺度自注入

## 3. 上下文忠实性对齐与安全评估

当模型被要求遵循检索内容或系统约束时，上下文忠实性成为对齐的核心问题。Context-DPO 是首个专门针对上下文忠实性的偏好优化方法，并构建 ConFiQA 模拟含知识冲突的 RAG 场景，用忠实与固执回答构造偏好对；CASE-Bench 则从安全角度切入，基于上下文完整性理论为查询分配形式化上下文，揭示同一查询在不同语境下应被区别对待，避免安全场景下的误拒。两者共同表明：上下文不仅是信息载体，也是对齐与安全判断的构成性条件。其差异在于 Context-DPO 关注模型输出对上下文的遵循，CASE-Bench 关注评估框架本身是否把上下文纳入判断。适用边界上，前者依赖偏好数据构造质量，后者依赖标注规模与语境形式化程度。

**相关论文：**

- [Context-DPO: Aligning Language Models for Context-Faithfulness](/conference/acl-2025/anthology-2025findings-acl536-context-dpo-aligning-language-models-for-context-faithfulness)（`ACL25` · 9.0分） — Context-DPO：对齐语言模型以提升上下文忠实性
- [CASE-Bench: Context-Aware SafEty Benchmark for Large Language Models](/conference/icml-2025/openreview-icml-2025-fchigdcoow-case-bench-context-aware-safety-benchmark-for-large-language-models)（`ICML25` · 8.0分） — CASE-Bench：面向大型语言模型的上下文感知安全基准

## 4. 长上下文与上下文依从性的评测基准

评测是 Context OS 方向从概念走向可比较研究的关键。NoLiMa 指出传统大海捞针式评测可利用字面匹配走捷径，因而设计词面重叠极小的样本迫使模型推断潜在关联；Many-shot ICL 分析则区分“相似样本检索”与“全样本理解”两类任务，发现模型在需要全局理解的任务上更早出现性能骤降；HoloBench 把数据库聚合操作引入文本上下文，系统评估跨文档整体推理。三者从不同角度揭示：上下文长度本身不是能力指标，信息密度、任务对检索与聚合的需求、以及是否存在字面捷径，才是决定评测有效性的关键变量。这一组工作为设计上下文操作系统的诊断基准提供了任务分类与指标构造的直接参考。

**相关论文：**

- [NoLiMa: Long-Context Evaluation Beyond Literal Matching](/conference/icml-2025/openreview-icml-2025-0oshx1hisa-nolima-long-context-evaluation-beyond-literal-matching)（`ICML25` · 7.0分） — NoLiMa：超越字面匹配的长上下文评估
- [On Many-Shot In-Context Learning for Long-Context Evaluation](/conference/acl-2025/anthology-2025acl-long1245-on-many-shot-in-context-learning-for-long-context-evaluation)（`ACL25` · 8.0分） — 论用于长上下文评估的多示例上下文学习
- [Holistic Reasoning with Long-Context LMs: A Benchmark for Database Operations on Massive Textual Data](/conference/iclr-2025/openreview-iclr-2025-5lxcodtnyq-holistic-reasoning-with-long-context-lms-a-benchmark-for-database-operations-on-massive-textual-data)（`ICLR25` · 8.0分） — 长上下文语言模型的整体推理：面向海量文本数据的数据库操作基准

## 5. 多模态上下文建模与跨阶段稀疏化

多模态场景把上下文问题从文本序列扩展到图文交错、视觉证据与语言先验的竞争。Dynamic-LLaVA 在预填充阶段压缩视觉上下文冗余，并在解码阶段继续稀疏化生成的语言上下文，解决预填充收益在解码中衰减的问题；TASM 以免训练方式做任务向量引导的结构化记忆压缩，用二部图匹配合并 token 以保持视觉语义流形；SymDPO 则从对齐角度出发，用符号替换文本答案迫使模型真正理解示范图像，提升多模态上下文学习的示范利用率。三者分别对应推理效率、记忆结构与偏好对齐三条路径。其共同边界是：视觉 token 的语义结构比文本更易被破坏性压缩损伤，因此结构保持与可动态检索比单纯削减 token 数更重要。

**相关论文：**

- [Dynamic-LLaVA: Efficient Multimodal Large Language Models via Dynamic Vision-language Context Sparsification](/conference/iclr-2025/openreview-iclr-2025-hzvpzdrw73-dynamic-llava-efficient-multimodal-large-language-models-via-dynamic-vision-language-context-sparsification)（`ICLR25` · 7.0分） — Dynamic-LLaVA：通过动态视觉-语言上下文稀疏化实现高效多模态大语言模型
- [Task-Aware Structured Memory for Dynamic Multi-modal In-Context Learning](/20251214-20261213-starter-genai-llm-3d842b/2606.11853v1-task-aware-structured-memory-for-dynamic-multi-modal-in-context-learning)（`Arxiv2606` · 8.0分） — 面向动态多模态上下文学习的任务感知结构化记忆
- [SymDPO: Boosting In-Context Learning of Large Multimodal Models with Symbol Demonstration Direct Preference Optimization](/conference/cvpr-2025/cvpr-2025-jia-symdpo-boosting-in-context-learning-of-large-multimodal-models-with-symbol-cvpr-2025-paper-symdpo-boosting-in-context-learning-of-large-multimodal-models-with-symbol-demonstration-direct-preference-optimization)（`CVPR25` · 7.0分） — SymDPO：利用符号演示直接偏好优化提升大型多模态模型的上下文学习能力

## 6. 上下文参数化与跨模型复用

这一前沿路线试图让上下文不再每次调用都被重新编码，而是内化为参数或可迁移的缓存状态。CLIK 用带交叉注意力的 Transformer 编码器把给定上下文一次前向映射为 LoRA 参数，插入冻结基座后即可仅凭查询作答，实现“一次编码、多次回答”；PLUME 针对上下文持续演化场景，构造全局更新表示并在解码时自适应整合记忆证据，处理更新吸收与未受影响信息保持的张力；跨模型 KV 共享与 Mixture-of-Translators 则把 KV 缓存视为可翻译的计算表示，在异构模型间复用同一上下文的预填充结果。三者共同指向“上下文流动性”这一系统抽象，但成熟度不同：CLIK 与 PLUME 仍受限于内化质量与静态假设，跨模型缓存翻译则在模型规模、架构与分词器差异下存在残余误差与失败模式。

**相关论文：**

- [Encode Once, Answer Many: Internalizing Context via Parametric Flow](/20251214-20261213-starter-genai-llm-3d842b/2610.38356v1-encode-once-answer-many-internalizing-context-via-parametric-flow)（`Arxiv2610` · 9.0分） — 一次编码，多次回答：通过参数化流内化上下文
- [Towards Evolving Context Parameterization for Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2609.14168v1-towards-evolving-context-parameterization-for-large-language-models)（`Arxiv2609` · 7.0分） — 面向大型语言模型的演化上下文参数化
- [A Universal Context-Reuse Layer for Cross-Model KV Sharing](/20251214-20261213-starter-genai-llm-3d842b/2608.30963v1-a-universal-context-reuse-layer-for-cross-model-kv-sharing)（`Arxiv2608` · 7.0分） — 面向跨模型 KV 共享的通用上下文复用层
- [Mixture-of-Translators: Translating KV Caches Across Heterogeneous Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2607.28979v1-mixture-of-translators-translating-kv-caches-across-heterogeneous-large-language-models)（`Arxiv2607` · 7.0分） — Mixture-of-Translators：跨异构大语言模型的 KV 缓存翻译

## 建议阅读路线

按「入门 → 进阶 → 专题」由浅入深编排，点击标题可直接进入站内精读/速读页。

### 第一阶段 · 入门必读

1. [Context Cartography: Toward Structured Governance of Contextual Space in Large Language Model Systems](/20251214-20261213-starter-genai-llm-3d842b/2603.20578v1-context-cartography-toward-structured-governance-of-contextual-space-in-large-language-model-systems)（上下文制图学：迈向大语言模型系统中上下文空间的结构化治理）
   - **推荐理由**：先读 Context Cartography，建立“上下文空间可被结构化治理”的整体概念框架与算子语言，为后续系统与算法工作提供共同词汇。
   - **信息与链接**：`Arxiv2603` · 2026-03-21 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2603.20578v1)

2. [Memory OS of AI Agent](/conference/emnlp-2025/anthology-2025emnlp-main1318-memory-os-of-ai-agent)（AI Agent 的记忆操作系统）
   - **推荐理由**：MemoryOS 是上下文操作系统隐喻最完整的系统实现，读它能理解分层存储、更新与检索如何落地为智能体记忆架构。
   - **信息与链接**：`EMNLP25` · 2025 · 评分 9.0 · [PDF](https://aclanthology.org/2025.emnlp-main.1318.pdf) / [原文](https://aclanthology.org/2025.emnlp-main.1318/)

3. [Scalable Context Orchestration for Serving LLMs Over Voice](/conference/sosp-2026/sosp-2026-scalable-context-orchestration-for-serving-llms-over-voice-scalable-context-orchestration-for-serving-llms-over-voice)（面向语音场景服务大语言模型的可扩展上下文编排）
   - **推荐理由**：llmovoice 展示同一思想在语音服务中的工程化，重点看它如何构造有界上下文并量化成本与对齐收益。
   - **信息与链接**：`SOSP26` · 2026-09-28 · 评分 9.0 · [PDF](https://dl.acm.org/doi/pdf/10.1145/3830418.3843860) / [原文](https://dl.acm.org/doi/10.1145/3830418.3843860)

### 第二阶段 · 进阶精读

4. [LaCache: Ladder-Shaped KV Caching for Efficient Long-Context Modeling of Large Language Models](/conference/icml-2025/openreview-icml-2025-sdjztxdo35-lacache-ladder-shaped-kv-caching-for-efficient-long-context-modeling-of-large-language-models)（LaCache：用于大语言模型高效长上下文建模的阶梯形KV缓存）
   - **推荐理由**：进入效率主线，LaCache 的阶梯形 KV 缓存是理解长上下文存储预算与跨层布局的清晰起点。
   - **信息与链接**：`ICML25` · 2025-10-06 · 评分 9.0 · [官方论文集](https://proceedings.mlr.press/v267/shi25b.html) / [原文](https://openreview.net/forum?id=SDjZtxDo35)

5. [&#36;&#92;text{D}_{2}&#92;text{O}&#36;: Dynamic Discriminative Operations for Efficient Long-Context Inference of Large Language Models](/conference/iclr-2025/openreview-iclr-2025-hzbfoudjht-textd2texto-dynamic-discriminative-operations-for-efficient-long-context-inference-of-large-language-models)（&#36;&#92;text{D}_{2}&#92;text{O}&#36;：用于大语言模型高效长上下文推理的动态判别操作）
   - **推荐理由**：D2O 补充动态驱逐与补偿机制，与 LaCache 形成“布局 vs 驱逐”的对照，理解压缩策略的质量风险。
   - **信息与链接**：`ICLR25` · 2025 · 评分 9.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d862f7f5445255090de13b825b880d59-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=HzBfoUdjHt)

6. [Latent-Condensed Transformer for Efficient Long Context Modeling](/20251214-20261213-starter-genai-llm-3d842b/2604.12452v2-latent-condensed-transformer-for-efficient-long-context-modeling)（面向高效长上下文建模的潜在压缩Transformer）
   - **推荐理由**：Latent-Condensed Attention 把压缩推进到潜在空间，适合在掌握缓存管理后理解联合优化缓存与计算的前沿思路。
   - **信息与链接**：`Arxiv2604` · 2026-04-14 · 评分 9.0 · [PDF](https://arxiv.org/pdf/2604.12452v2) / [PDF](https://aclanthology.org/2026.acl-long.1176.pdf) / [原文](https://aclanthology.org/2026.acl-long.1176/)

7. [Context-DPO: Aligning Language Models for Context-Faithfulness](/conference/acl-2025/anthology-2025findings-acl536-context-dpo-aligning-language-models-for-context-faithfulness)（Context-DPO：对齐语言模型以提升上下文忠实性）
   - **推荐理由**：Context-DPO 把上下文忠实性转化为对齐目标，是连接“上下文处理”与“对齐训练”的关键节点。
   - **信息与链接**：`ACL25` · 2025 · 评分 9.0 · [PDF](https://aclanthology.org/2025.findings-acl.536.pdf) / [原文](https://aclanthology.org/2025.findings-acl.536/)

8. [CASE-Bench: Context-Aware SafEty Benchmark for Large Language Models](/conference/icml-2025/openreview-icml-2025-fchigdcoow-case-bench-context-aware-safety-benchmark-for-large-language-models)（CASE-Bench：面向大型语言模型的上下文感知安全基准）
   - **推荐理由**：CASE-Bench 从安全评估角度说明上下文如何改变判断标准，与 Context-DPO 互补，形成对齐与评测的双视角。
   - **信息与链接**：`ICML25` · 2025-10-06 · 评分 8.0 · [官方论文集](https://proceedings.mlr.press/v267/sun25ab.html) / [原文](https://openreview.net/forum?id=FCHIGDCoow)

9. [NoLiMa: Long-Context Evaluation Beyond Literal Matching](/conference/icml-2025/openreview-icml-2025-0oshx1hisa-nolima-long-context-evaluation-beyond-literal-matching)（NoLiMa：超越字面匹配的长上下文评估）
   - **推荐理由**：NoLiMa 揭示长上下文评测中的字面匹配捷径，是设计或解读任何上下文基准前必须理解的评测陷阱。
   - **信息与链接**：`ICML25` · 2025-10-06 · 评分 7.0 · [官方论文集](https://proceedings.mlr.press/v267/modarressi25a.html) / [原文](https://openreview.net/forum?id=0OshX1hiSa)

### 第三阶段 · 专题拓展

10. [On Many-Shot In-Context Learning for Long-Context Evaluation](/conference/acl-2025/anthology-2025acl-long1245-on-many-shot-in-context-learning-for-long-context-evaluation)（论用于长上下文评估的多示例上下文学习）
   - **推荐理由**：Many-shot ICL 分析提供任务分类视角，帮助区分检索型与全局理解型上下文需求，指导基准选择。
   - **信息与链接**：`ACL25` · 2025 · 评分 8.0 · [PDF](https://aclanthology.org/2025.acl-long.1245.pdf) / [原文](https://aclanthology.org/2025.acl-long.1245/)

11. [Holistic Reasoning with Long-Context LMs: A Benchmark for Database Operations on Massive Textual Data](/conference/iclr-2025/openreview-iclr-2025-5lxcodtnyq-holistic-reasoning-with-long-context-lms-a-benchmark-for-database-operations-on-massive-textual-data)（长上下文语言模型的整体推理：面向海量文本数据的数据库操作基准）
   - **推荐理由**：HoloBench 把数据库聚合操作引入评测，适合研究跨文档整体推理与上下文信息密度效应的读者。
   - **信息与链接**：`ICLR25` · 2025 · 评分 8.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/c2f75bb334e1592a3da55589af75161a-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=5LXcoDtNyq)

12. [Dynamic-LLaVA: Efficient Multimodal Large Language Models via Dynamic Vision-language Context Sparsification](/conference/iclr-2025/openreview-iclr-2025-hzvpzdrw73-dynamic-llava-efficient-multimodal-large-language-models-via-dynamic-vision-language-context-sparsification)（Dynamic-LLaVA：通过动态视觉-语言上下文稀疏化实现高效多模态大语言模型）
   - **推荐理由**：Dynamic-LLaVA 是理解多模态上下文跨阶段稀疏化的代表工作，适合从文本效率转向多模态效率的读者。
   - **信息与链接**：`ICLR25` · 2025 · 评分 7.0 · [官方论文集](https://proceedings.iclr.cc/paper_files/paper/2025/hash/aeafb73dfed3007ec5299be1604d6f99-Abstract-Conference.html) / [原文](https://openreview.net/forum?id=hzVpZDrW73)

13. [Task-Aware Structured Memory for Dynamic Multi-modal In-Context Learning](/20251214-20261213-starter-genai-llm-3d842b/2606.11853v1-task-aware-structured-memory-for-dynamic-multi-modal-in-context-learning)（面向动态多模态上下文学习的任务感知结构化记忆）
   - **推荐理由**：TASM 展示免训练、结构保持的多模态记忆压缩，与 Dynamic-LLaVA 对照可理解“削减 token”与“保持流形”的取舍。
   - **信息与链接**：`Arxiv2606` · 2026-06-10 · 评分 8.0 · [PDF](https://arxiv.org/pdf/2606.11853v1) / [PDF](https://openreview.net/pdf/96382e95c2832b0d208490515796b8831d5f3dde.pdf) / [原文](https://openreview.net/forum?id=1yTbhxUGef)

14. [Encode Once, Answer Many: Internalizing Context via Parametric Flow](/20251214-20261213-starter-genai-llm-3d842b/2610.38356v1-encode-once-answer-many-internalizing-context-via-parametric-flow)（一次编码，多次回答：通过参数化流内化上下文）
   - **推荐理由**：CLIK 代表上下文参数化的激进路线，适合在掌握压缩与缓存后思考“上下文内化为参数”的可行性与边界。
   - **信息与链接**：`Arxiv2610` · 2026-10-28 · 评分 9.0 · [原文](https://arxiv.org/pdf/2610.38356v1)

15. [A Universal Context-Reuse Layer for Cross-Model KV Sharing](/20251214-20261213-starter-genai-llm-3d842b/2608.30963v1-a-universal-context-reuse-layer-for-cross-model-kv-sharing)（面向跨模型 KV 共享的通用上下文复用层）
   - **推荐理由**：跨模型 KV 共享把上下文复用提升为系统抽象，适合研究多模型服务与上下文流动性的读者作为收尾。
   - **信息与链接**：`Arxiv2608` · 2026-08-31 · 评分 7.0 · [原文](https://arxiv.org/pdf/2608.30963v1)

---

## 完整论文目录

> 缺失会议库存：eccv 2025、emnlp 2026

### 精读区（30 篇）

1. [Core Context Aware Transformers for Long Context Language Modeling](/conference/icml-2025/openreview-icml-2025-mahpzndus4-core-context-aware-transformers-for-long-context-language-modeling)（`ICML25` · 9.0分）
   - 用于长上下文语言建模的核心上下文感知Transformer
   - 面向长上下文窗口的核心上下文感知注意力机制
2. [LaCache: Ladder-Shaped KV Caching for Efficient Long-Context Modeling of Large Language Models](/conference/icml-2025/openreview-icml-2025-sdjztxdo35-lacache-ladder-shaped-kv-caching-for-efficient-long-context-modeling-of-large-language-models)（`ICML25` · 9.0分）
   - LaCache：用于大语言模型高效长上下文建模的阶梯形KV缓存
   - 面向长上下文LLM推理的免训练KV缓存优化与上下文窗口管理
3. [Context-DPO: Aligning Language Models for Context-Faithfulness](/conference/acl-2025/anthology-2025findings-acl536-context-dpo-aligning-language-models-for-context-faithfulness)（`ACL25` · 9.0分）
   - Context-DPO：对齐语言模型以提升上下文忠实性
   - 面向LLM上下文忠实性的对齐方法与基准评测
4. [Memory OS of AI Agent](/conference/emnlp-2025/anthology-2025emnlp-main1318-memory-os-of-ai-agent)（`EMNLP25` · 9.0分）
   - AI Agent 的记忆操作系统
   - MemoryOS：面向大模型智能体的操作系统式记忆管理
5. [&#36;&#92;text{D}_{2}&#92;text{O}&#36;: Dynamic Discriminative Operations for Efficient Long-Context Inference of Large Language Models](/conference/iclr-2025/openreview-iclr-2025-hzbfoudjht-textd2texto-dynamic-discriminative-operations-for-efficient-long-context-inference-of-large-language-models)（`ICLR25` · 9.0分）
   - &#36;&#92;text{D}_{2}&#92;text{O}&#36;：用于大语言模型高效长上下文推理的动态判别操作
   - 动态压缩KV缓存并保留关键长上下文，无需微调
6. [Encode Once, Answer Many: Internalizing Context via Parametric Flow](/20251214-20261213-starter-genai-llm-3d842b/2610.38356v1-encode-once-answer-many-internalizing-context-via-parametric-flow)（`Arxiv2610` · 9.0分）
   - 一次编码，多次回答：通过参数化流内化上下文
   - 将上下文内化为LoRA参数而无需保留输入上下文
7. [Latent-Condensed Transformer for Efficient Long Context Modeling](/20251214-20261213-starter-genai-llm-3d842b/2604.12452v2-latent-condensed-transformer-for-efficient-long-context-modeling)（`Arxiv2604` · 9.0分）
   - 面向高效长上下文建模的潜在压缩Transformer
   - 面向Transformer LLM高效长上下文建模的潜在上下文压缩
8. [Context Cartography: Toward Structured Governance of Contextual Space in Large Language Model Systems](/20251214-20261213-starter-genai-llm-3d842b/2603.20578v1-context-cartography-toward-structured-governance-of-contextual-space-in-large-language-model-systems)（`Arxiv2603` · 9.0分）
   - 上下文制图学：迈向大语言模型系统中上下文空间的结构化治理
   - 面向大模型系统上下文空间结构化治理的形式化框架
9. [Stacked from One: Multi-Scale Self-Injection for Context Window Extension](/20251214-20261213-starter-genai-llm-3d842b/2603.04759v2-stacked-from-one-multi-scale-self-injection-for-context-window-extension)（`Arxiv2603` · 9.0分）
   - 同源堆叠：面向上下文窗口扩展的多尺度自注入
   - 通过多粒度上下文压缩扩展大模型上下文窗口
10. [CoMeT: Collaborative Memory Transformer for Efficient Long Context Modeling](/20251214-20261213-starter-genai-llm-3d842b/2602.01766v2-comet-collaborative-memory-transformer-for-efficient-long-context-modeling)（`Arxiv2602` · 9.0分）
   - CoMeT：面向高效长上下文建模的协作记忆Transformer
   - 面向高效长上下文管理的双记忆Transformer架构
11. [MemCtrl: Using MLLMs as Active Memory Controllers on Embodied Agents](/20251214-20261213-starter-genai-llm-3d842b/2601.20831v1-memctrl-using-mllms-as-active-memory-controllers-on-embodied-agents)（`Arxiv2601` · 9.0分）
   - MemCtrl：将MLLMs用作具身智能体上的主动记忆控制器
   - 面向多模态大模型的在线记忆修剪与上下文窗口管理
12. [CASE-Bench: Context-Aware SafEty Benchmark for Large Language Models](/conference/icml-2025/openreview-icml-2025-fchigdcoow-case-bench-context-aware-safety-benchmark-for-large-language-models)（`ICML25` · 8.0分）
   - CASE-Bench：面向大型语言模型的上下文感知安全基准
   - 将上下文纳入LLM安全对齐评估的上下文感知基准
13. [Long-Short Alignment for Effective Long-Context Modeling in LLMs](/conference/icml-2025/openreview-icml-2025-sxl3irchez-long-short-alignment-for-effective-long-context-modeling-in-llms)（`ICML25` · 8.0分）
   - 用于LLMs有效长上下文建模的长短对齐
   - 长上下文建模与Transformer上下文窗口限制
14. [NExtLong: Toward Effective Long-Context Training without Long Documents](/conference/icml-2025/openreview-icml-2025-q9dai0ayv1-nextlong-toward-effective-long-context-training-without-long-documents)（`ICML25` · 8.0分）
   - NExtLong：面向无需长文档的有效长上下文训练
   - 面向扩展上下文窗口的长上下文训练数据合成
15. [LongReD: Mitigating Short-Text Degradation of Long-Context Large Language Models via Restoration Distillation](/conference/acl-2025/anthology-2025acl-long524-longred-mitigating-short-text-degradation-of-long-context-large-language-models-via-restoration-distillation)（`ACL25` · 8.0分）
   - LongReD：通过恢复蒸馏缓解长上下文大语言模型的短文本性能退化
   - 扩展大模型上下文窗口并缓解短文本性能退化
16. [On Many-Shot In-Context Learning for Long-Context Evaluation](/conference/acl-2025/anthology-2025acl-long1245-on-many-shot-in-context-learning-for-long-context-evaluation)（`ACL25` · 8.0分）
   - 论用于长上下文评估的多示例上下文学习
   - 通过多示例上下文学习评估长上下文处理能力
17. [Pretraining Context Compressor for Large Language Models with Embedding-Based Memory](/conference/acl-2025/anthology-2025acl-long1394-pretraining-context-compressor-for-large-language-models-with-embedding-based-memory)（`ACL25` · 8.0分）
   - 基于嵌入记忆的大语言模型上下文压缩器预训练
   - 面向大模型长上下文推理的嵌入式上下文压缩方法
18. [DCIS: Efficient Length Extrapolation of LLMs via Divide-and-Conquer Scaling Factor Search](/conference/emnlp-2025/anthology-2025emnlp-main767-dcis-efficient-length-extrapolation-of-llms-via-divide-and-conquer-scaling-factor-search)（`EMNLP25` · 8.0分）
   - DCIS：通过分治缩放因子搜索实现LLMs的高效长度外推
   - 通过RoPE缩放因子搜索扩展Transformer上下文窗口
19. [Holistic Reasoning with Long-Context LMs: A Benchmark for Database Operations on Massive Textual Data](/conference/iclr-2025/openreview-iclr-2025-5lxcodtnyq-holistic-reasoning-with-long-context-lms-a-benchmark-for-database-operations-on-massive-textual-data)（`ICLR25` · 8.0分）
   - 长上下文语言模型的整体推理：面向海量文本数据的数据库操作基准
   - 长上下文语言模型整体推理基准
20. [Context operations to architecture modelling output from large language models and evaluation criteria for their use in systems engineering design](/20251214-20261213-starter-genai-llm-3d842b/2609.10132v1-context-operations-to-architecture-modelling-output-from-large-language-models-and-evaluation-criteria-for-their-use-in-systems-engineering-design)（`Arxiv2609` · 8.0分）
   - 面向大语言模型体系架构建模输出的上下文操作及其在系统工程设计中应用的评价标准
   - 面向LLM设计的形式化上下文操作框架与模块化上下文组装
21. [MMOOC: A Comprehensive Benchmark for Out-of-Context Evaluation in Multimodal Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2607.27637v2-mmooc-a-comprehensive-benchmark-for-out-of-context-evaluation-in-multimodal-large-language-models)（`Arxiv2607` · 8.0分）
   - MMOOC：多模态大语言模型上下文外评估的综合基准
   - 评估多模态大模型上下文处理与鲁棒性的基准
22. [Extending LLM Context via Associative Recurrent Memory](/20251214-20261213-starter-genai-llm-3d842b/2607.11614v1-extending-llm-context-via-associative-recurrent-memory)（`Arxiv2607` · 8.0分）
   - 通过联想循环记忆扩展大语言模型上下文
   - 面向Transformer大模型的联想循环记忆长上下文扩展
23. [Task-Aware Structured Memory for Dynamic Multi-modal In-Context Learning](/20251214-20261213-starter-genai-llm-3d842b/2606.11853v1-task-aware-structured-memory-for-dynamic-multi-modal-in-context-learning)（`Arxiv2606` · 8.0分）
   - 面向动态多模态上下文学习的任务感知结构化记忆
   - 通过记忆压缩缓解多模态大模型有限上下文窗口
24. [TopoClaw: A Human-Centric and Topology-Aware Agent Operating System](/20251214-20261213-starter-genai-llm-3d842b/2605.15556v1-topoclaw-a-human-centric-and-topology-aware-agent-operating-system)（`Arxiv2605` · 8.0分）
   - TopoClaw：一个以人为中心且拓扑感知的智能体操作系统
   - 面向LLM智能体的操作系统，管理上下文与记忆
25. [EndPrompt: Efficient Long-Context Extension via Terminal Anchoring](/20251214-20261213-starter-genai-llm-3d842b/2605.14589v3-endprompt-efficient-long-context-extension-via-terminal-anchoring)（`Arxiv2605` · 8.0分）
   - EndPrompt：基于末端锚定的高效长上下文扩展
   - 用短训练序列实现高效长上下文窗口扩展
26. [Training-Inference Consistent Segmented Execution for Long-Context LLMs](/20251214-20261213-starter-genai-llm-3d842b/2605.11744v1-training-inference-consistent-segmented-execution-for-long-context-llms)（`Arxiv2605` · 8.0分）
   - 长上下文大语言模型的训练-推理一致分段执行
   - 长上下文大模型执行与上下文窗口可扩展性
27. [SinkTrack: Attention Sink based Context Anchoring for Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2604.10027v2-sinktrack-attention-sink-based-context-anchoring-for-large-language-models)（`Arxiv2604` · 8.0分）
   - SinkTrack：基于注意力汇的大语言模型上下文锚定方法
   - 利用注意力汇进行上下文锚定以缓解大模型上下文遗忘
28. [Short Data, Long Context: Distilling Positional Knowledge in Transformers](/20251214-20261213-starter-genai-llm-3d842b/2604.06070v1-short-data-long-context-distilling-positional-knowledge-in-transformers)（`Arxiv2604` · 8.0分）
   - 短数据，长上下文：在 Transformer 中蒸馏位置知识
   - 扩展Transformer大模型上下文窗口与长上下文检索
29. [Context Discipline and Performance Correlation: Analyzing LLM Performance and Quality Degradation Under Varying Context Lengths](/20251214-20261213-starter-genai-llm-3d842b/2601.11564v1-context-discipline-and-performance-correlation-analyzing-llm-performance-and-quality-degradation-under-varying-context-lengths)（`Arxiv2601` · 8.0分）
   - 上下文纪律与性能相关性：分析不同上下文长度下LLM性能与质量退化
   - 分析不同上下文长度与KV缓存增长下LLM的质量退化
30. [Memory Bear AI A Breakthrough from Memory to Cognition Toward Artificial General Intelligence](/20251214-20261213-starter-genai-llm-3d842b/2512.20651v2-memory-bear-ai-a-breakthrough-from-memory-to-cognition-toward-artificial-general-intelligence)（`Arxiv2512` · 8.0分）
   - Memory Bear AI：从记忆到认知、迈向通用人工智能的突破
   - 类人记忆架构缓解大语言模型上下文窗口限制

### 速读区（20 篇）

1. [Scalable Context Orchestration for Serving LLMs Over Voice](/conference/sosp-2026/sosp-2026-scalable-context-orchestration-for-serving-llms-over-voice-scalable-context-orchestration-for-serving-llms-over-voice)（`SOSP26` · 9.0分）
   - 面向语音场景服务大语言模型的可扩展上下文编排
   - 面向语音服务大模型的可扩展上下文编排系统
2. [DCP: Addressing Input Dynamism In Long-Context Training via Dynamic Context Parallelism](/conference/sosp-2025/sosp-2025-dcp-addressing-input-dynamism-in-long-context-training-via-dynamic-context-parallelism-dcp-addressing-input-dynamism-in-long-context-training-via-dynamic-context-parallelism)（`SOSP25` · 8.0分）
   - DCP：通过动态上下文并行应对长上下文训练中的输入动态性
   - 面向生成式AI长上下文训练的动态上下文并行框架
3. [NoLiMa: Long-Context Evaluation Beyond Literal Matching](/conference/icml-2025/openreview-icml-2025-0oshx1hisa-nolima-long-context-evaluation-beyond-literal-matching)（`ICML25` · 7.0分）
   - NoLiMa：超越字面匹配的长上下文评估
   - 要求潜在关联推理而非字面匹配的长上下文基准
4. [SymDPO: Boosting In-Context Learning of Large Multimodal Models with Symbol Demonstration Direct Preference Optimization](/conference/cvpr-2025/cvpr-2025-jia-symdpo-boosting-in-context-learning-of-large-multimodal-models-with-symbol-cvpr-2025-paper-symdpo-boosting-in-context-learning-of-large-multimodal-models-with-symbol-demonstration-direct-preference-optimization)（`CVPR25` · 7.0分）
   - SymDPO：利用符号演示直接偏好优化提升大型多模态模型的上下文学习能力
   - 通过示范偏好优化对齐多模态上下文学习
5. [AIM: Let Any Multimodal Large Language Models Embrace Efficient In-Context Learning](/conference/aaai-2025/aaai-2025-32316-aim-let-any-multimodal-large-language-models-embrace-efficient-in-context-learning)（`AAAI25` · 7.0分）
   - AIM：让任意多模态大语言模型拥抱高效的上下文学习
   - 在视觉token压力下实现高效多模态上下文学习，与多模态上下文建模相关
6. [Exploiting Contextual Knowledge in LLMs through 𝒱-usable Information based Layer Enhancement](/conference/acl-2025/anthology-2025acl-long1531-exploiting-contextual-knowledge-in-llms-through--usable-information-based-layer-enhancement)（`ACL25` · 7.0分）
   - 通过基于𝒱可用信息的层增强来利用LLMs中的上下文知识
   - 增强大模型内部表示对上下文知识的利用
7. [CondAmbigQA: A Benchmark and Dataset for Conditional Ambiguous Question Answering](/conference/emnlp-2025/anthology-2025emnlp-main115-condambigqa-a-benchmark-and-dataset-for-conditional-ambiguous-question-answering)（`EMNLP25` · 7.0分）
   - CondAmbigQA：面向条件性歧义问答的基准与数据集
   - 面向条件歧义问答与上下文对齐的基准
8. [SWAN: An Efficient and Scalable Approach for Long-Context Language Modeling](/conference/emnlp-2025/anthology-2025emnlp-main123-swan-an-efficient-and-scalable-approach-for-long-context-language-modeling)（`EMNLP25` · 7.0分）
   - SWAN：一种高效且可扩展的长上下文语言建模方法
   - 面向长上下文语言建模的因果Transformer架构
9. [Dynamic-LLaVA: Efficient Multimodal Large Language Models via Dynamic Vision-language Context Sparsification](/conference/iclr-2025/openreview-iclr-2025-hzvpzdrw73-dynamic-llava-efficient-multimodal-large-language-models-via-dynamic-vision-language-context-sparsification)（`ICLR25` · 7.0分）
   - Dynamic-LLaVA：通过动态视觉-语言上下文稀疏化实现高效多模态大语言模型
   - 面向高效多模态大模型的动态视觉-语言上下文稀疏化
10. [Position IDs Matter: An Enhanced Position Layout for Efficient Context Compression in Large Language Models](/conference/emnlp-2025/anthology-2025findings-emnlp962-position-ids-matter-an-enhanced-position-layout-for-efficient-context-compression-in-large-language-models)（`EMNLP25` · 7.0分）
   - 位置 ID 至关重要：一种用于大语言模型高效上下文压缩的增强位置布局
   - 通过位置ID布局改进大模型上下文压缩
11. [Towards Evolving Context Parameterization for Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2609.14168v1-towards-evolving-context-parameterization-for-large-language-models)（`Arxiv2609` · 7.0分）
   - 面向大型语言模型的演化上下文参数化
   - 序列演化下的上下文参数化与记忆更新，并构建MUSE-bench
12. [A Universal Context-Reuse Layer for Cross-Model KV Sharing](/20251214-20261213-starter-genai-llm-3d842b/2608.30963v1-a-universal-context-reuse-layer-for-cross-model-kv-sharing)（`Arxiv2608` · 7.0分）
   - 面向跨模型 KV 共享的通用上下文复用层
   - 跨模型KV共享在不同大模型间复用上下文状态
13. [Generated Context versus Governed State: Functional Conditions for Accountable Longitudinal Clinical Reasoning](/20251214-20261213-starter-genai-llm-3d842b/2608.14804v1-generated-context-versus-governed-state-functional-conditions-for-accountable-longitudinal-clinical-reasoning)（`Arxiv2608` · 7.0分）
   - 生成式上下文与受治理状态：可问责纵向临床推理的功能条件
   - 跨上下文窗口的受治理持久状态与生成上下文之别
14. [Mixture-of-Translators: Translating KV Caches Across Heterogeneous Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2607.28979v1-mixture-of-translators-translating-kv-caches-across-heterogeneous-large-language-models)（`Arxiv2607` · 7.0分）
   - Mixture-of-Translators：跨异构大语言模型的 KV 缓存翻译
   - 跨异构大模型翻译KV缓存以复用共享上下文
15. [Seeing or Knowing? Visual Context Sensitivity in Multimodal Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2607.26326v2-seeing-or-knowing-visual-context-sensitivity-in-multimodal-large-language-models)（`Arxiv2607` · 7.0分）
   - 看见还是知道？多模态大语言模型中的视觉上下文敏感性
   - 用新基准诊断多模态大模型的视觉上下文敏感性
16. [BCMT: Blockwise Causal Memory Transformer](/20251214-20261213-starter-genai-llm-3d842b/2608.13578v1-bcmt-blockwise-causal-memory-transformer)（`Arxiv2608` · 7.0分）
   - BCMT：分块因果记忆 Transformer
   - 面向长上下文传播的分块因果记忆Transformer
17. [Compliance, Capability, and Conflict: Benchmarking Multimodal LLMs under System Messages](/20251214-20261213-starter-genai-llm-3d842b/2608.19207v1-compliance-capability-and-conflict-benchmarking-multimodal-llms-under-system-messages)（`Arxiv2608` · 7.0分）
   - 合规性、能力与冲突：系统消息下的多模态大语言模型基准评测
   - 面向多模态大模型系统消息上下文遵循的基准
18. [COHERENCE: Benchmarking Fine-Grained Image-Text Alignment in Interleaved Multimodal Contexts](/20251214-20261213-starter-genai-llm-3d842b/2604.27389v2-coherence-benchmarking-fine-grained-image-text-alignment-in-interleaved-multimodal-contexts)（`Arxiv2604` · 7.0分）
   - COHERENCE：交错多模态上下文中的细粒度图文对齐基准评测
   - 交错多模态上下文中细粒度图文对齐的基准
19. [When Does Context Help? Error Dynamics of Contextual Information in Large Language Models](/20251214-20261213-starter-genai-llm-3d842b/2602.08294v1-when-does-context-help-error-dynamics-of-contextual-information-in-large-language-models)（`Arxiv2602` · 7.0分）
   - 上下文何时有帮助？大语言模型中上下文信息的误差动力学
   - 通过误差动力学理论分析推理时上下文对Transformer LLM的影响
20. [Structured Context Engineering for File-Native Agentic Systems: Evaluating Schema Accuracy, Format Effectiveness, and Multi-File Navigation at Scale](/20251214-20261213-starter-genai-llm-3d842b/2602.05447v2-structured-context-engineering-for-file-native-agentic-systems-evaluating-schema-accuracy-format-effectiveness-and-multi-file-navigation-at-scale)（`Arxiv2602` · 7.0分）
   - 面向文件原生智能体系统的结构化上下文工程：评估模式准确性、格式有效性与大规模多文件导航
   - 系统研究LLM智能体所消费上下文的结构化组织方式
