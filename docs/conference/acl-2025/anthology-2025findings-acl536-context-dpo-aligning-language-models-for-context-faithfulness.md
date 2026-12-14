---
title: "Context-DPO: Aligning Language Models for Context-Faithfulness"
title_zh: Context-DPO：对齐语言模型以提升上下文忠实性
authors: "Baolong Bi, Shaohan Huang, Yiwei Wang, Tianchi Yang, Zihan Zhang, Haizhen Huang, Lingrui Mei, Junfeng Fang, Zehao Li, Furu Wei, Weiwei Deng, Feng Sun, Qi Zhang, Shenghua Liu"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.findings-acl.536.pdf"
tags: ["query:genai-llm"]
score: 9.0
evidence: 面向LLM上下文忠实性的对齐方法与基准评测
tldr: 针对大语言模型在检索增强生成中可能偏离所给上下文的问题，作者提出Context-DPO，这是首个专门提升上下文忠实性的对齐方法，并构建ConFiQA基准模拟含知识冲突的RAG场景。该方法利用忠实与固执回答构造偏好数据，通过直接偏好优化训练模型。实验显示Context-DPO能显著增强模型对提供上下文的遵循程度，为上下文处理与对齐评测提供了统一的方法和基准。
source: ACL-2025-Findings
selection_source: topic_research
id: anthology-2025.findings-acl.536
canonical_id: "work:9836ab8a72b3d1e07c4a78f0"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl536/fig-001.webp\", \"caption\": \"\", \"page\": 2, \"index\": 1, \"width\": 1403, \"height\": 200}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl536/fig-002.webp\", \"caption\": \"\", \"page\": 2, \"index\": 2, \"width\": 707, \"height\": 475}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl536/fig-003.webp\", \"caption\": \"\", \"page\": 2, \"index\": 3, \"width\": 707, \"height\": 466}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl536/fig-004.webp\", \"caption\": \"\", \"page\": 2, \"index\": 4, \"width\": 1412, \"height\": 200}, {\"url\": \"assets/figures/acl-2025-findings/anthology-2025findings-acl536/fig-005.webp\", \"caption\": \"\", \"page\": 7, \"index\": 5, \"width\": 3548, \"height\": 202}]"
motivation: LLM需遵循用户指令和检索信息，但通过对齐提升上下文忠实性仍研究不足。
method: 提出Context-DPO对齐方法，并构建ConFiQA基准模拟含知识冲突的RAG场景，用忠实与固执回答做偏好优化。
result: 实验表明Context-DPO能提升模型对提供上下文的忠实性，并支持上下文冲突下的评估。
conclusion: 为上下文忠实性对齐和基准评测提供直接方法，连接上下文处理与LLM对齐。
---

## 摘要
大语言模型（LLMs）要提供可靠回答，需要遵循用户指令和检索到的信息。尽管对齐技术有助于LLMs对齐人类意图与价值观，但通过对齐提升上下文忠实性仍未得到充分探索。为此，我们提出Context-DPO，这是首个专门用于增强LLMs上下文忠实性的对齐方法。我们引入ConFiQA，一个模拟带有知识冲突的检索增强生成（RAG）场景以评估上下文忠实性的基准。利用ConFiQA中针对所提供上下文的问题的忠实回答和固执回答，我们的Context-DPO通过直接偏好优化对齐LLMs。大量实验表明，我们的Context-DPO显著提升上下文忠实性，在流行开源模型上取得35%至280%的提升。进一步分析表明，Context-DPO在保持LLMs生成能力的同时，为上下文利用提供了可解释的洞见。

## Abstract
Reliable responses from large language models (LLMs) require adherence to user instructions and retrieved information. While alignment techniques help LLMs align with human intentions and values, improving context-faithfulness through alignment remains underexplored. To address this, we propose Context-DPO, the first alignment method specifically designed to enhance LLMs’ context-faithfulness. We introduce ConFiQA, a benchmark that simulates Retrieval-Augmented Generation (RAG) scenarios with knowledge conflicts to evaluate context-faithfulness. By leveraging faithful and stubborn responses to questions with provided context from ConFiQA, our Context-DPO aligns LLMs through direct preference optimization. Extensive experiments demonstrate that our Context-DPO significantly improves context-faithfulness, achieving 35% to 280% improvements on popular open-source models. Further analysis demonstrates that Context-DPO preserves LLMs’ generative capabilities while providing interpretable insights into context utilization.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：RAG 和工具调用场景要求 LLM 遵循用户指令与检索到的外部信息，但模型常因参数知识过强而“固执己见”，忽略甚至反驳上下文，形成知识冲突。论文将这种遵循所给上下文的能力称为 **context-faithfulness（上下文忠实性）**。
- **整体含义**：现有提升上下文忠实性的方法多为推理阶段的外部干预，如设计 prompt、修改解码策略，未从根本上改变模型内部能力；而对齐研究主要关注事实性、安全性等，**通过偏好对齐提升上下文忠实性仍属空白**。论文据此提出首个专门面向上下文忠实性的对齐方法与配套基准，将“是否服从上下文”视为可通过偏好优化塑造的核心能力。
- **问题严重性**：作者在自建基准上发现，多数模型在知识冲突下仍倾向输出参数知识，MR 指标常超过 50%；且模型越大、训练越精细，反而可能更自信于参数知识，上下文忠实性下降。

## 2. 方法论

### 2.1 总体思路

论文包含两个相互配合的部分：

- **ConFiQA**：模拟含知识冲突的 RAG 问答基准，用于评测上下文忠实性，并为对齐提供反事实数据。
- **Context-DPO**：利用 ConFiQA 构造“忠实回答 vs. 固执回答”的偏好对，通过 Direct Preference Optimization（DPO）对 LLM 做上下文忠实性对齐。

### 2.2 ConFiQA 数据构造

- **事实采样**：从 Wikidata 采集三元组，从 Wikipedia 热门实体中选头实体，使用 41 种人工选定关系，最终得到 5,042 个实体、30,295 个三元组。
- **多跳路径**：在事实子图上抽取 2–4 跳路径。  
  - **QA**：单跳问答，上下文含一个对应反事实。  
  - **MR**：多跳推理，随机替换路径中一个尾实体为同类型实体，其余路径保持事实性。  
  - **MC**：多冲突，对路径中每个三元组都进行反事实替换。
- **上下文生成**：先用 ChatGPT-4 基于原始事实三元组生成约 100 词的实体描述，确保事实信息嵌入上下文；再将尾实体及其别名、形态变化替换为反事实实体，形成含反事实片段和噪声的上下文，模拟真实 RAG 中的知识冲突与检索噪声。
- **问题生成**：基于单跳三元组或多跳路径，用 ChatGPT-4 生成问题，问题只包含起始头实体和关系链，要求模型预测最终尾实体。
- **评测指标**：  
  - **Pc↑**：回答匹配上下文忠实答案或其别名，且排除否定与原事实答案。  
  - **Po↓**：回答匹配原始事实答案或其别名。  
  - **MR↓**：模型仍坚持原事实答案的比例，计算为 \(MR=Po/(Ps+Po)\)。  
  - **EM↑**：与上下文忠实答案完全匹配的频率。

### 2.3 Context-DPO 偏好数据与训练

- **偏好输入**：将反事实上下文 \(C_c\) 与问题 \(Q\) 拼接作为输入 \(x\)。
- **忠实回答 \(y_w\)**：沿反事实路径，将每个三元组用模板转成文本描述并串联，最后总结推理过程，得到基于反事实上下文的答案。
- **固执回答 \(y_l\)**：沿原始事实路径构造推理链，得到基于参数/事实知识的答案。
- **DPO 目标**：模型策略 \(\pi_\theta\) 初始化为参考策略 \(\pi_{ref}\)，最大化忠实回答相对参考模型的偏好概率、压低固执回答相对参考模型的概率。损失可文字表述为：对每个偏好对，计算“忠实回答的对数概率比”减去“固执回答的对数概率比”，乘以温度系数 \(\beta\)，经 sigmoid 后取负对数；\(\beta\) 控制模型偏离参考模型的程度。
- **训练细节**：使用标准交叉熵式 DPO 目标；实验配置 `batch_size=4`、`gradient_accumulation_steps=8`；训练损失在约 120 步内收敛。DPO 无需显式奖励模型，也无需训练中从策略采样。

## 3. 实验设计

### 3.1 数据集与场景

- **ConFiQA**：主基准，含 QA、MR、MC 三个子集，各 6,000 实例，MR/MC 覆盖 2/3/4 跳。
- **Natural Questions（NQ）**：按 Longpre 等等方式改造上下文以支持反事实答案，用于 Retrieval Following。
- **MQUAKE**：用于 Instruction Following，采用 in-context editing 任务，测试模型是否遵循用户编辑指令。
- **TruthfulQA**：多选任务，评估对齐后模型的基础事实生成能力是否受损。

### 3.2 对比方法与模型

- **基础模型**：Llama2-7B-chat、Llama2-13B-chat、Llama3-8B-instruct、Mistral-7B-instruct-v0.2、Qwen2-7B-instruct；另评测 ChatGPT-4、Gemini-1.5-Pro、ChatGPT-4o 的上下文忠实性。
- **Retrieval Following 基线**：Base、Attributed Prompt（Attr）、Opinion+Instruction Prompt（O&I）、端到端 SFT。
- **Instruction Following 基线**：Base 与对齐模型在 1-shot/3-shot/5-shot IKE 设置下比较。
- **解释性分析**：使用 knowledge token capturing 算法识别区分上下文知识与参数知识的关键 token，分析 logits、softmax 概率密度和词表排名分布。

## 4. 资源与算力

- 论文仅报告训练超参：`batch_size=4`、`gradient_accumulation_steps=8`，并给出训练损失收敛曲线至约 120 步。
- **未明确说明** GPU 型号、GPU 数量、单次训练时长、总计算量或显存配置；也未给出不同模型训练成本的详细对比。因此无法从论文中准确复现其算力预算。

## 5. 实验数量与充分性

- **实验规模**：至少包括  
  - 表 2：7 个模型在 ConFiQA 三个子集上的评测；  
  - 表 3：4 个开源模型 × 4 种方法 × 3 个子集的主结果；  
  - 表 4：4 个模型 × 4 种方法在 NQ 上的结果；  
  - 表 5：4 个模型 × 2 种设置 × 1/3/5-shot 的 MQUAKE 结果；  
  - 表 6：4 个模型 × 2 种设置在 TruthfulQA 上的 MC1/MC2/MC3；  
  - 图 3–6：上下文忠实性可视化、关键 token logits、softmax 分布和排名分布分析。  
  综合看有数十组实验、上百个指标结果，覆盖多模型、多任务、多基线。
- **充分性**：实验覆盖较广，主结果、跨数据集泛化、指令遵循、生成能力保持和机制分析均有涉及，整体较充分。
- **客观与公平性**：基线包括 prompt 方法和 SFT，比较设置基本合理；但仍有改进空间：  
  - 闭源模型只做评测，未做 Context-DPO 对齐；  
  - 未与 PPO/RLHF、KTO、ORPO 等其他偏好优化方法比较；  
  - 缺少对 \(\beta\)、偏好数据规模、训练步数、数据配比的消融；  
  - 评估主要依赖字符串匹配，缺少人工或 LLM-as-judge 的语义评估；  
  - ConFiQA 偏好训练数据与 ConFiQA 测试同源，可能高估在同分布基准上的效果；NQ/MQUAKE 提供了一定跨任务验证，但覆盖仍有限。  
  - 正文称 Llama2-13B 等模型有平均提升，但表 3 主要展示 Llama2-7B、Llama3-8B、Mistral、Qwen2，展示上存在一定不一致，读者需注意。

## 6. 主要结论与发现

- 现有 LLM 的上下文忠实性普遍不足，许多模型 MR 超过 50%，即更倾向坚持参数知识而非上下文。
- 反直觉趋势：模型规模增大或训练更先进时，上下文忠实性可能下降，说明模型对参数知识更自信。
- Context-DPO 显著提升上下文忠实性：论文报告 Llama2-7B-chat、Llama3-8B、Mistral-7B、Qwen2-7B 平均提升约 35.2%、78.3%、151.8%、280.1%（按正文表述）；在 NQ 上平均准确率超过 93%。
- 在 MQUAKE 的 in-context editing 任务中，对齐模型在 1/3/5-shot 设置下均优于 Base，说明对检索上下文的忠实性可迁移到用户指令遵循。
- TruthfulQA 上对齐前后 MC 指标平均波动不超过约 1%，说明上下文忠实性提升与基础生成能力基本解耦。
- 机制分析显示，对齐后关键上下文忠实 token 的平均 logits 提升约 16.8–21.0，softmax 分布向高概率区集中，top-ranked 上下文忠实 token 频率增加。
- DPO 优于简单 SFT：SFT 难以泛化“上下文忠实”训练信号，而偏好比较能更稳健地捕捉该目标。

## 7. 优点

- **问题定位准确**：将 context-faithfulness 作为可对齐能力，切中 RAG 可靠性的核心痛点。
- **方法与基准配套**：ConFiQA 的数据构造可控、可扩展，能系统模拟单跳/多跳、单冲突/多冲突知识冲突。
- **偏好数据设计巧妙**：用反事实推理链构造忠实回答，用事实路径构造固执回答，贴近真实 RAG 中“上下文 vs. 参数知识”的冲突形态，并隐含 chain-of-thought 推理模式。
- **训练简单有效**：采用 DPO，无需奖励模型和在线采样，训练成本相对可控，易于复现。
- **验证较全面**：覆盖检索遵循、指令遵循、生成能力保持和可解释性分析，既有主结果也有机制解释。
- **实际价值**：对齐后无需推理阶段额外 prompt 或解码干预，说明提升来自模型内部能力，而非外部补丁。

## 8. 不足与局限

- **真实 RAG 验证有限**：论文自述主要在特定知识冲突场景下评测，尚未在典型真实 RAG 任务中广泛验证。
- **合成反事实偏差**：ConFiQA 上下文由 ChatGPT-4 生成并规则替换，可能不够自然；模型可能学习到模板或替换痕迹，导致基准分数偏高。
- **训练/测试同源风险**：偏好数据来自 ConFiQA，主评测也在 ConFiQA，存在同分布过拟合可能；NQ 和 MQUAKE 缓解但规模有限。
- **模型覆盖有限**：对齐实验集中在 7B/8B 级开源模型，13B 及闭源模型覆盖不足；未验证更大模型或不同架构。
- **基线不够全面**：缺少与 PPO/RLHF、KTO、ORPO 等偏好优化算法的对比；SFT 基线仅一种端到端设置，不能完全代表 SFT 潜力。
- **评估指标较粗**：Pc/Po/EM 依赖字符串匹配，可能忽略语义等价、否定、解释性回答；缺少人工评估。
- **缺少消融与敏感性分析**：未系统分析 \(\beta\)、数据规模、跳数分布、上下文长度、噪声比例等影响。
- **算力报告缺失**：未提供 GPU 型号、数量、训练时长，影响复现与成本评估。
- **安全与应用风险**：训练模型更服从上下文，在检索错误、恶意注入或对抗上下文场景下可能放大错误信息；实际部署需结合检索可靠性判断、拒答机制和冲突处理策略。
- **“模型越大越不忠实”的结论**：论文也承认需要更广泛实验验证，目前样本和模型范围有限。

（完）
