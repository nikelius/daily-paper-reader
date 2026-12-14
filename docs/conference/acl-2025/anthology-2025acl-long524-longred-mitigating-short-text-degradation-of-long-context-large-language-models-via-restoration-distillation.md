---
title: "LongReD: Mitigating Short-Text Degradation of Long-Context Large Language Models via Restoration Distillation"
title_zh: LongReD：通过恢复蒸馏缓解长上下文大语言模型的短文本性能退化
authors: "Zican Dong, Junyi Li, Jinhao Jiang, Mingyu Xu, Wayne Xin Zhao, Bingning Wang, Weipeng Chen"
date: 2025-07-01
pdf: "https://aclanthology.org/2025.acl-long.524.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 扩展大模型上下文窗口并缓解短文本性能退化
tldr: 大模型通过缩放位置编码和轻量持续预训练扩展上下文窗口，却导致短文本任务性能下降且原因不明。本文指出隐藏状态与注意力分布漂移及持续预训练中的灾难性遗忘是两大主因，并提出长上下文预训练与恢复蒸馏LongReD，通过最小化扩展模型与原模型的分布差异缓解退化。实验表明该方法在保持长上下文能力的同时恢复了短文本性能，对上下文窗口管理具有直接意义。
source: ACL-2025-Long
selection_source: topic_research
id: anthology-2025.acl-long.524
canonical_id: "work:81b4e2bba3cd095d8f656f5c"
publication_date: 2025
publication_date_precision: year
publication_date_source: conference year only; exact release date unverified
publication_date_kind: unknown
conference_acceptance_status: accepted
motivation: 扩展上下文窗口的持续预训练会使大模型在短文本任务上性能退化，其原因尚未被充分探究。
method: 提出恢复蒸馏LongReD，在长上下文预训练中最小化扩展模型与原模型之间的分布差异。
result: 实验表明该方法能缓解隐藏状态漂移与灾难性遗忘，恢复短文本任务表现。
conclusion: 长上下文扩展需兼顾短文本能力，恢复蒸馏提供了一种有效缓解手段。
---

## 摘要
大语言模型（LLMs）通过扩展位置编码和轻量级持续预训练获得了更长的上下文窗口。然而，这往往会导致短文本任务性能下降，而该退化现象的原因尚未得到充分探索。在本工作中，我们识别出导致该问题的两个主要因素：隐藏状态和注意力分数的分布漂移，以及持续预训练过程中的灾难性遗忘。为应对这些挑战，我们提出 Long Context Pre-training with Restoration Distillation（LongReD），一种通过最小化扩展模型与原始模型之间的分布差异来缓解短文本性能退化的新方法。除长文本训练外，LongReD 还在短文本上蒸馏原始模型所选层的隐藏状态。此外，LongReD 还引入短到长蒸馏，利用跳过的位置索引使短文本上的输出分布与长文本上的输出分布对齐。在常用基准上的实验表明，LongReD 有效保持了模型的短文本性能，同时维持甚至增强了其长上下文能力。

## Abstract
Large language models (LLMs) have gained extended context windows through scaling positional encodings and lightweight continual pre-training. However, this often leads to degraded performance on short-text tasks, while the reasons for this degradation remain insufficiently explored. In this work, we identify two primary factors contributing to this issue: distribution drift in hidden states and attention scores, and catastrophic forgetting during continual pre-training. To address these challenges, we propose Long Context Pre-training with Restoration Distillation (LongReD), a novel approach designed to mitigate short-text performance degradation through minimizing the distribution discrepancy between the extended and original models. Besides training on long texts, LongReD distills the hidden state of selected layers from the original model on short texts. Additionally, LongReD also introduces a short-to-long distillation, aligning the output distribution on short texts with that on long texts by leveraging skipped positional indices. Experiments on common benchmarks demonstrate that LongReD effectively preserves the model’s short-text performance while maintaining or even enhancing its long-context abilities.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究背景**：大语言模型通常通过缩放位置编码（如 ABF、PI）并配合轻量级持续预训练来扩展上下文窗口，从而支持 32K、128K 甚至更长输入。
- **核心问题**：这种长上下文扩展往往以短文本任务性能下降为代价，但退化原因和缓解方法尚未被系统研究。
- **论文定位**：作者通过经验分析指出两个主因：
  - **分布漂移**：扩展模型在隐藏状态和注意力分数上偏离原始模型，持续预训练只能部分恢复。
  - **灾难性遗忘**：长文本持续预训练过程中，短文本能力先短暂恢复，随后随训练步数增加而下降。
- **整体含义**：长上下文扩展不应只追求长文本能力，还需显式保持原始模型的短文本能力；论文提出通用训练框架 LongReD 来缓解该退化。

## 2. 方法论：LongReD

- **核心思想**：让扩展后的模型在短文本上尽量模拟扩展前原始模型的内部表示和输出分布，同时通过短到长蒸馏把短文本能力迁移到长位置建模中。
- **三个训练目标**：
  1. **长文本训练**：在长文本数据集 \(D_1\) 上按目标长度 \(T_l\) 做标准自回归交叉熵训练，使模型适应扩展上下文。
  2. **短文本蒸馏**：以原始模型为教师、扩展模型为学生，在短文本 \(D_2\) 上使用正常位置索引，蒸馏所选层的隐藏状态。损失为所选层隐藏状态余弦相似度的负和：
     \[
     L_{short}=-\sum_{x\in D_2}\sum_{i=1}^{M}\mathrm{Sim}(H_{l_i;p,\Theta_e},H_{l_i;p,\Theta_o})
     \]
     选层策略：先计算扩展模型与原始模型注意力分布的 KL 散度，选择 KL 较大的层，并加入最后一层；蒸馏层数 \(M\) 在 Llama-3-8B 128K 设置下为 3，其他设置为 6。
  3. **短到长蒸馏**：对长度为原上下文 \(T\) 的短文本使用“跳过位置索引”模拟长位置。将位置分为头、中、尾三段，头部不变，尾部映射到目标长上下文末端，中段用均匀采样或 CREAM 确定偏移。教师使用正常位置，学生使用修改后的位置，仅蒸馏最后一层输出：
     \[
     L_{s2l}=-\sum_{x\in D_3}\mathrm{Sim}(H_{L;\hat p,\Theta_e},H_{L;p,\Theta_o})
     \]
     仅蒸馏最后一层，以避免中间层潜在位置信息被扰动。
- **联合训练**：
  \[
  L_{final}=L_{long}+\alpha_1 L_{short}+\alpha_2 L_{s2l}
  \]
  三数据集按固定比例采样，论文使用约 4:3:1 的 token 比例，总训练约 1B tokens；32K 设置取 \(\alpha_1=5,\alpha_2=10\)，128K 设置取 \(\alpha_1=2,\alpha_2=15\)。
- **经验依据**：论文先测量隐藏状态相似度和注意力 KL 散度，发现持续预训练能改善但无法完全恢复原始分布；同时训练步数增加会导致短文本性能下降，而回放短文本可缓解遗忘。

## 3. 实验设计

- **基座模型与扩展设置**：
  - Llama-3-8B：扩展到 32K（ABF、PI）和 128K（ABF）。
  - Mistral-7B-v0.3：扩展到 128K（ABF）。
- **训练数据**：
  - \(D_1\) 和 \(D_3\) 主要从 SlimPajama 按比例采样。
  - \(D_2\) 使用较高质量短文本数据，包括 Fineweb-Edu、Stack-v2、数学数据、Proof-Pile-2、PG19、Arxiv、Wikipedia 及部分指令数据。
- **评估 benchmark**：
  - 短文本共 17 个基准，覆盖 5 类能力：通用（MMLU、BBH、LAMBADA）、代码（HumanEval、MBPP）、数学（MATH、GSM8K）、阅读理解（SQuADv2、QuAC、TriviaQA、DROP、BoolQ）、常识问答（OpenBookQA、CommonsenseQA、ARC-C、SIQA、PIQA）。
  - 长文本使用 RULER。
  - 评估指标包括 Probability、PPL、pass@1、EM、F1、Accuracy 等，主要使用 LLMBox 和 OpenCompass。
- **对比方法**：
  - **Long+CPT**：仅在长文本上持续预训练。
  - **Mix+CPT**：在长、短、短到长混合数据上持续预训练，训练数据与 LongReD 相同。
  - **LongReD-C / LongReD-U**：分别使用 CREAM 和均匀采样构造跳过位置索引。
  - 额外对比：模型合并（Merging）、参数高效微调（PET）、普通 CPT。
- **消融与分析**：
  - 去除短文本蒸馏或短到长蒸馏。
  - 调整 \(\alpha_1,\alpha_2\)。
  - 蒸馏层选择：KL(6)、Uniform(6)、All、Last。
  - 蒸馏长度：1024、2048、8192。
  - 经验分析：分布漂移测量、训练步数影响、长短数据混合影响、MMLU 保留率与隐藏状态相似度关系。

## 4. 资源与算力

- 论文明确说明训练使用 **8 张 A800 GPU**，采用 ring flash attention 和 EasyContext 框架。
- 训练配置：学习率 \(2e-5\)、无 warmup、AdamW、weight decay 0.1、\(\beta_1=0.9,\beta_2=0.95\)，每批约 2M tokens，训练 512 步，约 1B tokens。
- 训练时长示例：
  - Llama-3-8B 32K：Long CPT 22.4h，Mix CPT 19.9h，LongReD 22.4h。
  - Llama-3-8B 128K：Long CPT 42.8h，Mix CPT 30.4h，LongReD 33.4h。
- 论文称相比同数据仅持续预训练约多 10% 计算；与仅长文本训练相比，32K 耗时相近，128K 约节省 20% 计算。
- 未报告全部实验的总 GPU 小时、能耗或精确总算力。

## 5. 实验数量与充分性

- **实验规模**：包括主实验（2 个基座模型、多种上下文长度和位置编码方法、2 种 LongReD 变体）、17 个短文本基准分组平均与 RULER 长文本评估、附录逐数据集结果、多组消融和额外对比，整体实验数量较多。
- **充分性**：
  - 覆盖多个模型、扩展方法、目标长度和短文本能力类别，且同时评估长文本，较全面。
  - 消融覆盖两个蒸馏目标、超参、层选择、蒸馏长度和持续学习方法，能较好支撑方法有效性。
  - 经验分析部分对“分布漂移”和“灾难性遗忘”做了定量验证，与动机衔接紧密。
- **客观与公平性**：
  - Mix+CPT 与 LongReD 使用相同训练数据，控制较好；训练 token 量和步数基本一致。
  - 但多数结果似乎为单次训练，未报告方差或统计显著性；部分 Mix+CPT 阅读理解指标异常低，可能受数据配比或训练稳定性影响，解读时需谨慎。
  - 训练仅约 1B tokens，属于轻量持续预训练，与工业级百亿 token 级扩展仍有差距。

## 6. 主要结论与发现

- 长上下文扩展后的短文本退化与**隐藏状态/注意力分布漂移**显著相关；扩展模型与原始模型越相似，短文本性能保留越好。
- 持续预训练无法完全恢复原始分布；训练步数增加会引发灾难性遗忘，混合短文本数据可部分缓解。
- LongReD 能显著恢复短文本性能：
  - Llama-3-8B 32K ABF 下，LongReD-C 短文本平均 54.85，接近原始 55.16，而 Long CPT 为 51.00；RULER 为 84.98，高于 Long CPT 的 82.80。
  - Llama-3-8B 128K 下，LongReD 短文本平均约 54，高于 Long CPT 的 50.14；RULER 与基线可比或略低。
  - Mistral-7B-v0.3 128K 下，LongReD-U 短文本平均 47.69，高于 Long CPT 的 40.68；RULER 53.60，高于 44.63。
- 短文本蒸馏主要保短文本，短到长蒸馏主要保长文本；去掉任一目标都会造成对应能力下降。
- 基于注意力 KL 选层优于均匀选层、全层蒸馏或仅最后一层；蒸馏长度 1024 较优，增大到 8192 会损害长文本能力。
- CREAM 在较小扩展比下较好，128K 下均匀采样更稳；ABF 与 LongReD 结合整体优于 PI。

## 7. 优点

- **问题分析系统**：首次较系统地拆解长上下文扩展导致短文本退化的两个原因，并用隐藏状态相似度、注意力 KL、训练步数和数据混合实验支撑。
- **方法通用**：LongReD 可与 ABF、PI 等不同位置编码扩展方法结合，不绑定单一扩展策略。
- **三目标设计合理**：长文本训练、短文本蒸馏、短到长蒸馏分别对应长文本适应、短文本保持和长短桥接，消融结果支持各组件必要性。
- **实验较全面**：覆盖两个基座模型、多种上下文长度、17 个短文本基准和 RULER，并包含层选择、蒸馏长度、超参和持续学习对比。
- **成本可控**：相比仅长文本持续预训练，额外计算有限，128K 设置下甚至报告节省约 20% 训练时间。
- **开源代码**，便于复现和后续研究。

## 8. 不足与局限

- **训练规模有限**：仅约 1B tokens 的轻量持续预训练；作者也指出，工业级 100B+ token 训练下短文本能力可能受影响较小，结论的外推需谨慎。
- **模型覆盖有限**：仅验证 Llama-3-8B 和 Mistral-7B-v0.3，未覆盖更大模型、其他架构或更多语言。
- **长文本评估较单一**：主要使用 RULER，缺少更多生成式长文本任务、长文档问答或多模态长上下文评估。
- **超参敏感**：蒸馏层数、蒸馏长度、\(\alpha_1,\alpha_2\) 均需调节；α 过大时长文本性能会明显下降。
- **方法依赖教师模型**：训练时需保留原始模型并同时前向，增加显存和工程复杂度；短文本蒸馏还依赖较高质量数据。
- **位置索引模拟的适用性**：短到长蒸馏依赖跳过位置索引和 CREAM/均匀采样，对不同位置编码机制和更长扩展比的普适性仍需验证。
- **公平性与稳健性**：部分基线结果异常偏低，且未报告多次运行方差；常见 benchmark 可能存在数据污染风险，论文未详细讨论去污染。
- **应用限制**：方法主要面向上下文窗口扩展阶段，不能替代大规模预训练；对已经扩展完成、无法获得原始教师模型的场景不直接适用。

（完）
