---
title: Memory OS of AI Agent
title_zh: AI Agent 的记忆操作系统
authors: "Jiazheng Kang, Mingming Ji, Zhe Zhao, Ting Bai"
date: 2025-11-01
pdf: "https://aclanthology.org/2025.emnlp-main.1318.pdf"
tags: ["query:genai-llm"]
score: 9.0
evidence: MemoryOS：面向大模型智能体的操作系统式记忆管理
tldr: 大语言模型受限于固定上下文窗口与不足的记忆管理，导致长期记忆能力欠缺、智能体交互个性化不足。本文提出记忆操作系统MemoryOS，借鉴操作系统内存管理原理，设计分层存储架构，包含短期、中期与长期个人记忆三级单元，以及存储、更新、检索、生成四个关键模块。系统通过动态调度实现全面高效的记忆管理。该工作为AI智能体的长期记忆与上下文管理提供了系统化范式。
source: EMNLP-2025-Main
selection_source: topic_research
id: anthology-2025.emnlp-main.1318
canonical_id: "work:03902d46441d73c39666fc18"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-001.webp\", \"caption\": \"\", \"page\": 7, \"index\": 1, \"width\": 568, \"height\": 352}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-002.webp\", \"caption\": \"\", \"page\": 7, \"index\": 2, \"width\": 712, \"height\": 422}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-003.webp\", \"caption\": \"\", \"page\": 7, \"index\": 3, \"width\": 636, \"height\": 388}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-004.webp\", \"caption\": \"\", \"page\": 7, \"index\": 4, \"width\": 636, \"height\": 388}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 637, \"height\": 388}, {\"url\": \"assets/figures/emnlp-2025-main/anthology-2025emnlp-main1318/fig-006.webp\", \"caption\": \"\", \"page\": 7, \"index\": 6, \"width\": 636, \"height\": 388}]"
motivation: 大模型受固定上下文窗口与记忆管理不足制约，长期记忆能力弱、智能体交互个性化有限。
method: 借鉴操作系统内存管理，设计含短期、中期、长期个人记忆的分层存储架构与存储、更新、检索、生成四模块。
result: MemoryOS实现全面高效的记忆管理，并通过动态调度支持长期记忆与个性化交互。
conclusion: 该工作为面向AI智能体的上下文与记忆操作系统提供了系统化范式。
---

## 摘要
大语言模型（LLMs）面临固定上下文窗口和记忆管理不足的关键挑战，导致长期记忆能力严重不足，并且在与 AI 智能体的交互体验中个性化受限。为克服这一挑战，我们创新性地提出记忆操作系统，即 MemoryOS，以实现面向 AI 智能体的全面且高效的记忆管理。受操作系统中记忆管理原理的启发，MemoryOS 设计了分层存储架构，并包含四个关键模块：记忆存储、更新、检索和生成。具体而言，该架构包括三级存储单元：短期记忆、中期记忆和长期个人记忆。MemoryOS 中的关键操作包括存储单元之间的动态更新：短期到中期的更新遵循基于对话链的 FIFO 原则，而中期到长期的更新采用分段页组织策略。我们开创性的 MemoryOS 实现了分层记忆集成与动态更新。在 LoCoMo 基准上的大量实验表明，在 GPT-4o-mini 上相较于基线，F1 平均提升 48.36%，BLEU-1 平均提升 46.18%，在长对话中展现出上下文连贯性和个性化记忆保持能力。

## Abstract
Large Language Models (LLMs) face a crucial challenge from fixed context windows and inadequate memory management, leading to a severe shortage of long-term memory capabilities and limited personalization in the interactive experience with AI agents. To overcome this challenge, we innovatively propose a Memory Operating System, i.e., MemoryOS, to achieve comprehensive and efficient memory management for AI agents. Inspired by the memory management principles in operating systems, MemoryOS designs a hierarchical storage architecture and consists of four key modules: memory Storage, Updating, Retrieval, and Generation. Specifically, the architecture comprises three levels of storage units: short-term memory, mid-term memory, and long-term personal memory. Key operations within MemoryOS include dynamic updates between storage units: short-term to mid-term updates follow a dialogue-chain-based FIFO principle, while mid-term to long-term updates use a segmented page organization strategy. Our pioneering MemoryOS enables hierarchical memory integration and dynamic updating. Extensive experiments on the LoCoMo benchmark show an average improvement of 48.36% on F1 and 46.18% on BLEU-1 over the baselines on GPT-4o-mini, showing contextual coherence and personalized memory retention in long conversations.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：大语言模型依赖固定长度上下文窗口，难以在长对话、跨会话和时间间隔较大的交互中保持连续记忆，容易出现事实不一致、上下文断裂和个性化不足。
- **背景问题**：现有 LLM Agent 记忆方法大致分为三类：知识组织型（如 A-Mem、TiM）、检索机制型（如 MemoryBank）、架构驱动型（如 MemGPT）。这些方法多聚焦单一维度，缺乏统一的“操作系统式”记忆管理框架。
- **整体含义**：论文借鉴操作系统中的分层存储、段页式管理、FIFO、热度和淘汰机制，提出 MemoryOS，将短期记忆、中期记忆和长期个人记忆统一组织，并通过存储、更新、检索、生成四个模块协同，为 AI Agent 提供长期对话连贯性和用户个性化记忆保持能力。

## 2. 方法论

### 2.1 核心思想

- 将 AI Agent 的记忆管理类比为操作系统内存管理：
  - **STM（短期记忆）**：保存实时对话页，维持当前上下文。
  - **MTM（中期记忆）**：按主题组织为“段—页”结构，保存阶段性对话摘要和细节。
  - **LPM（长期个人记忆）**：保存用户画像、用户知识库、用户特质以及 Agent 画像和 Agent 特质。
- 四个核心模块：**记忆存储、记忆更新、记忆检索、响应生成**。

### 2.2 记忆存储

- **STM**：每个对话页包含用户查询 Q、模型响应 R、时间戳 T，并附带由 LLM 生成的对话链元信息。系统判断新页与历史页的语义连续性，决定是否链接到已有对话链，并总结链元信息。
- **MTM**：采用段页式结构，同一主题的对话页归入同一 segment。归并依据相似度：
  - **Fscore = 段与页的嵌入余弦相似度 + 关键词 Jaccard 相似度**。
  - 当 Fscore 超过阈值 θ 时，将对话页并入对应段。
- **LPM**：
  - **User Persona**：静态 User Profile（性别、姓名、出生年等）、动态 User KB（事实信息，FIFO 容量 100）、User Traits（90 维偏好/兴趣/习惯等）。
  - **Agent Persona**：固定 Agent Profile 和动态 Agent Traits（FIFO 容量 100）。

### 2.3 记忆更新

- **STM→MTM**：STM 是固定长度队列，按 FIFO 原则更新；队列满时，最旧对话页迁移至 MTM。实验中 STM 队列长度为 7。
- **MTM 内部更新**：基于段热度进行淘汰和迁移。热度定义为：
  - **Heat = α·访问次数 + β·段内对话页数 + γ·时间衰减因子**。
  - 时间衰减因子 **Rrecency = exp(-Δt/μ)**，其中 Δt 为距上次访问的时间，μ 为时间常数（实验中为 1e+7 秒）。
  - 当 MTM 容量超限时，淘汰热度最低的段。
- **MTM→LPM**：热度超过阈值 τ（实验中为 5）的段迁移至 LPM，并用段及其对话页更新 User Traits、User KB 和 Agent Traits；迁移后段内页数计数重置，以降低热度、避免冗余。

### 2.4 记忆检索与生成

- **STM 检索**：直接取当前短期记忆中的对话页，提供最近上下文。
- **MTM 检索**：两阶段检索：
  1. 先用匹配分数选择 top-m 个候选段（实验中 m=5）；
  2. 再在候选段内按语义相似度选择 top-k 个对话页（GVD 中 k=5，LoCoMo 中 k=10）。
  - 检索后更新段的访问计数和最近访问时间。
- **LPM 检索**：User KB 和 Agent Traits 各取与查询语义最相关的前 10 条；User Profile、Agent Profile、User Traits 全部使用。
- **响应生成**：将 STM、MTM、LPM 的检索结果与用户查询拼接为最终提示词，交给 LLM 生成回答。

## 3. 实验设计

- **数据集/场景**：
  - **GVD**：15 个虚拟用户与助手在 10 天内进行多轮对话，每天至少覆盖两个主题，用于评估记忆检索、响应正确性和上下文连贯性。
  - **LoCoMo**：面向长期对话记忆的基准，平均约 300 轮、约 9K tokens 的超长对话；问题类型包括 Single-hop、Multi-hop、Temporal 和 Open-domain。
- **评价指标**：
  - GVD：Memory Retrieval Accuracy、Response Correctness、Contextual Coherence，均由 DeepSeek-R1 自动评分。
  - LoCoMo：标准 F1 和 BLEU-1。
- **对比方法**：TiM、MemoryBank、MemGPT、A-Mem；其中 A-Mem* 为作者在相同实验环境下复现的版本。
- **基础模型**：
  - GVD：GPT-4o-mini、Qwen2.5-7B。
  - LoCoMo：GPT-4o-mini、Qwen2.5-3B。
- **主要实验类型**：
  - 主实验：两个数据集、两个模型组合下的整体性能对比。
  - 消融实验：移除 MTM、移除 LPM、移除对话页 Chain、移除整个 MemoryOS。
  - 超参数分析：LoCoMo 上分析 MTM 检索页数 k 的影响（k=5,10,20,30,40）。
  - 效率分析：统计 LLM 调用次数、召回 token 数和平均 F1。
  - 案例研究：展示长期记忆召回和个性化提醒效果。

## 4. 资源与算力

- 论文明确提到实验使用 **8 张 H20 GPU**。
- 未明确说明 GPU 总使用时长、推理总成本、能耗或具体训练时长。
- 从方法描述看，MemoryOS 主要是推理阶段的记忆管理与检索框架，论文未描述模型训练过程；因此“训练时长”不适用或未报告。

## 5. 实验数量与充分性

- **实验规模大致包括**：
  - 2 个数据集上的主实验，覆盖 2 个基础模型，共 4 组主要模型—数据集对比。
  - 2 个数据集上的消融实验（主要在 GPT-4o-mini 上），每组约 4 个消融变体。
  - LoCoMo 上 5 个 k 值、4 类问题的超参数分析。
  - LoCoMo 上 5 种方法的效率对比。
  - 1 组定性案例研究。
- **充分性判断**：
  - 覆盖了主性能、消融、超参数、效率和案例，整体较完整，能够支撑核心主张。
  - 但实验仍偏中等规模：仅两个 benchmark，且 GVD 为模拟数据；消融主要在 GPT-4o-mini 上进行；未报告多次运行的方差、置信区间或显著性检验。
- **客观性与公平性**：
  - 作者对 A-Mem 进行了同环境复现（A-Mem*），并同时列出原论文结果，公平性意识较好。
  - GVD 使用 DeepSeek-R1 自动评分，可能引入评分模型偏差；LoCoMo 使用 F1/BLEU-1，指标标准但 BLEU 对长文本和多样性回答的衡量有限。
  - 缺少人类评估和更多真实应用场景验证。

## 6. 主要结论与发现

- MemoryOS 在 GVD 和 LoCoMo 上整体优于 TiM、MemoryBank、MemGPT 和 A-Mem 等基线。
- 在 GVD 上，GPT-4o-mini 下 MemoryOS 相对最强基线 A-Mem 在准确率、正确性和连贯性上分别提升约 3.2%、5.4%、1.0%；Qwen2.5-7B 下分别提升约 5.3%、3.5%、3.1%。
- 在 LoCoMo 上，MemoryOS 在多个问题类别上取得最佳平均排名；论文正文报告 GPT-4o-mini 上平均 F1 提升 49.11%、BLEU-1 提升 46.18%。
- 消融显示：MTM 贡献最大，LPM 次之，对话页 Chain 影响相对最小；移除整个 MemoryOS 后性能显著下降。
- 超参数分析显示：增大检索页数 k 初期能提升性能，但过大可能引入噪声；论文选择 k=10 以平衡效果和开销。
- 效率方面：MemoryOS 的 LLM 调用次数显著少于 A-Mem*（4.9 对 13.0），token 消耗显著低于 MemGPT（3,874 对 16,977）。
- 案例研究表明，MemoryOS 能回忆数周前的对话细节，并结合用户“想变瘦”的长期目标进行个性化提醒。

## 7. 优点

- **系统化视角**：首次较完整地将操作系统记忆管理思想迁移到 AI Agent 记忆管理，形成存储—更新—检索—生成闭环。
- **三级分层架构**：STM/MTM/LPM 分别对应即时上下文、主题阶段记忆和长期个性化记忆，职责清晰。
- **段页式与热度机制结合**：MTM 用主题分段和页内细节兼顾语义组织与检索粒度；热度公式综合访问频率、交互量和时间衰减，具有可解释性。
- **个性化设计突出**：LPM 同时建模用户和 Agent 的静态画像、动态知识库与特质，支持长期人格一致性。
- **实验较全面**：包含主实验、消融、超参数、效率分析和案例研究，并开源代码。
- **效率意识**：不仅比较效果，还比较 token 消耗和 LLM 调用次数，关注实际部署成本。

## 8. 不足与局限

- **参数依赖经验设定**：STM 长度、MTM 容量、LPM 队列大小、热度阈值等主要靠经验设置，缺乏认知模型或理论推导。
- **主题组织依赖 LLM**：MTM 的主题提取和段归并依赖 LLM 能力，缺少动态合并机制来处理主题重叠、演化或冗余。
- **实验覆盖有限**：仅两个 benchmark，GVD 为模拟数据；未覆盖更多真实长期对话、多模态、多语言或多用户场景。
- **统计严谨性不足**：未报告重复实验、方差、显著性检验；消融主要在单一基础模型上完成。
- **评估偏差风险**：GVD 使用 DeepSeek-R1 自动评分，可能受评分模型偏好影响；LoCoMo 的 F1/BLEU-1 对个性化长回答的覆盖有限，缺少人类评估。
- **效率分析范围有限**：效率对比主要在 LoCoMo 上进行，未系统报告端到端延迟、存储开销和长期运行成本。
- **论文内部数字不一致**：PDF 摘要和正文报告 LoCoMo 上 GPT-4o-mini 的 F1 平均提升为 **49.11%**，而元数据中的中英文摘要写为 **48.36%**；引用时需核对。
- **应用限制**：系统依赖多次 LLM 调用进行链判断、主题总结和特质抽取，长期部署时可能带来成本、延迟和隐私风险；LPM 中的用户画像和偏好信息也需考虑隐私保护与可控性。

（完）
