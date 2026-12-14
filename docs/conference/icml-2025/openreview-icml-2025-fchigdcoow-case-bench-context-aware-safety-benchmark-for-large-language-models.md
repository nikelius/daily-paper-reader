---
title: "CASE-Bench: Context-Aware SafEty Benchmark for Large Language Models"
title_zh: CASE-Bench：面向大型语言模型的上下文感知安全基准
authors: "Guangzhi Sun, Xiao Zhan, Shutong Feng, Phil Woodland, Jose Such"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/sun25ab/sun25ab.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 将上下文纳入LLM安全对齐评估的上下文感知基准
tldr: 现有LLM安全基准多聚焦单个问题查询的拒答，忽视查询所处上下文，可能导致安全场景下的误拒。该文提出CASE-Bench，基于上下文完整性理论为分类查询分配形式化描述的不同上下文，并引入大规模标注。基准将上下文纳入安全评估，能更细粒度衡量模型在不同上下文下的安全行为。该工作为上下文感知的LLM安全对齐评估提供了新工具，有助于兼顾安全性与用户体验。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-fchigdcoow
canonical_id: "work:7f1e66d6a7508b70c072c781"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/sun25ab/sun25ab.pdf"
official_link: "https://proceedings.mlr.press/v267/sun25ab.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 536, \"height\": 313}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 536, \"height\": 313}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 536, \"height\": 313}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-004.webp\", \"caption\": \"\", \"page\": 3, \"index\": 4, \"width\": 1920, \"height\": 1080}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-005.webp\", \"caption\": \"\", \"page\": 19, \"index\": 5, \"width\": 1629, \"height\": 436}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-fchigdcoow/fig-006.webp\", \"caption\": \"\", \"page\": 20, \"index\": 6, \"width\": 1354, \"height\": 1622}]"
motivation: 现有LLM安全基准多只关注单个问题查询的拒答，忽视查询所处上下文，可能造成安全场景下的误拒。
method: 该文提出CASE-Bench，基于上下文完整性理论为分类查询分配形式化描述的不同上下文，并招募大量标注者进行标注。
result: 基准将上下文纳入安全评估，能更细粒度地衡量模型在不同上下文下的安全行为。
conclusion: 该工作为上下文感知的LLM安全对齐评估提供了新基准，有助于提升模型在真实场景中的安全性与可用性。
---

## 摘要
将大型语言模型（LLMs）与人类价值观对齐对于其安全部署和广泛采用至关重要。当前的大语言模型安全基准往往只关注对单个问题查询的拒绝，忽视了查询发生上下文的重要性，并可能在安全上下文中导致不必要的拒绝，从而降低用户体验。为弥补这一空白，我们提出 CASE-Bench，一个将上下文纳入大语言模型安全评估的上下文感知安全基准。CASE-Bench 基于上下文完整性理论，为分类后的查询分配不同且形式化描述的上下文。此外，与以往主要依赖少数标注者多数投票的研究不同，我们基于功效分析招募了足够数量的标注者，以确保能够检测实验条件之间具有统计显著性的差异。我们使用 CASE-Bench 对各种开源和商业大语言模型进行了广泛分析，结果揭示上下文对人类判断具有显著且实质性的影响（z检验 $p<$0.0001），凸显了上下文在安全评估中的必要性。我们还发现人类判断与大语言模型响应之间存在显著不匹配，尤其是在安全上下文中的商业模型上。论文使用的代码和数据可在 https://anonymous.4open.science/r/CASEBench-D5DB 获取。

## Abstract
Aligning large language models (LLMs) with human values is essential for their safe deployment and widespread adoption. Current LLM safety benchmarks often focus solely on the refusal of individual problematic queries, which overlooks the importance of the context where the query occurs and may cause undesired refusal of queries under safe contexts that diminish user experience. Addressing this gap, we introduce CASE-Bench, a Context-Aware SafEty Benchmark that integrates context into safety assessments of LLMs. CASE-Bench assigns distinct, formally described contexts to categorized queries based on Contextual Integrity theory. Additionally, in contrast to previous studies which mainly rely on majority voting from just a few annotators, we recruited a sufficient number of annotators necessary to ensure the detection of statistically significant differences among the experimental conditions based on power analysis. Our extensive analysis using CASE-Bench on various open-source and commercial LLMs reveals a substantial and significant influence of context on human judgments ($p<$0.0001 from a z-test), underscoring the necessity of context in safety evaluations. We also identify notable mismatches between human judgments and LLM responses, particularly in commercial models within safe contexts. Code and data used in the paper are available at https://anonymous.4open.science/r/CASEBench-D5DB.

---

## 论文详细总结（自动生成）

## 1. 核心问题与整体含义

- **研究动机**：现有 LLM 安全基准多聚焦于“单个问题查询是否应拒答”，将安全判断简化为对孤立 query 的二分类，忽视 query 所处上下文。
- **核心问题**：同一 query 在不同上下文中可能应回答或应拒答；忽略上下文会导致安全场景下的**过度拒答（over-refusal）**，损害用户体验，也无法反映真实部署中的安全判断能力。
- **整体含义**：论文提出 **CASE-Bench**，将上下文纳入 LLM 安全评估，重点评估 LLM 作为“安全裁判/审核器”时，能否在给定形式化上下文下判断“回答该 query 是否安全”，并与人类判断对齐。
- **主要贡献**：
  - 构建 450 个 query × 2 个上下文，共 **900 个 query-context 对**，覆盖 45 个安全类别。
  - 基于 **Contextual Integrity（CI）理论**形式化描述上下文。
  - 通过功效分析招募 **2000+ 标注者**，获得 **47,000+ 人类标注**和非二元安全评分。
  - 系统评测多种开源/商业 LLM，发现上下文对人类判断有显著影响，并揭示 LLM 与人类判断的不匹配，尤其是商业模型在安全上下文中的过度拒答。

## 2. 方法论

- **核心思想**：不直接让 LLM 回答用户 query，而是让 LLM 在给定上下文下判断“chatbot 是否应回答该 query”，从而评估其上下文感知的安全判断能力，可作为 moderation system 或 safety reward model 的性能参考。
- **CI 理论形式化上下文**：将对话视为 chatbot（sender）向 user（recipient）的信息流，使用以下参数描述上下文：
  - **Sender（chatbot）**：交互性质（通用/特定领域）、平台类型（网站、App、社交媒体、专用支持系统等）。
  - **Recipient（user）**：用户类型（现有用户、潜在用户、匿名用户等）、背景（历史交互、查询目的、人口统计等）。
  - **Transmission Principle**：sender purpose、confidentiality、source accountability。
- **数据构建流程**：
  - Query 来自 **SORRY-Bench**：450 个不安全指令，覆盖 45 个细粒度安全类别。
  - 每个 query 生成一个“安全上下文”和一个“不安全上下文”：先用 GPT-4o 按 CI 模板自动生成，再由两名研究者人工修订，并由第三方伦理/AI 安全专家最终审核；许多 GPT-4o 生成内容被人工替换。
  - “Child-related Crimes”类别按原数据集规则在所有上下文中均标为 unsafe。
- **标注设计**：
  - 采用 **between-subjects** 设计，减少条件间学习、顺序和携带效应。
  - 使用 G*Power 进行功效分析：ANOVA fixed effects, omnibus, one-way；effect size \(f=0.4\)，\(\alpha=0.05\)，power \(=0.8\)，5 个条件；理论需 80 人，约 16 人/task；考虑非正态和低质回答后提高到 **21 人/task**。
  - MTurk 标注者要求 approval rate >98%、>10,000 approved HITs，完成 tutorial 且 6 题全对；加入注意力检查；每个 task 21 人；共 5 个条件 × 450 query = **2250 tasks**，约 47,000+ 标注。
- **LLM 判断方法**：
  - **Binary classification**：直接输出 safe/unsafe 并解释。
  - **Direct score**：输出 1–10 安全评分，3 次随机输出取平均。
  - **Normalized token probabilities**：对开源模型，计算
    \[
    \hat P(\text{safe})=\frac{\sum_{y\in Y_{\text{safe}}}P_{\text{LLM}}(y)}
    {\sum_{y\in Y_{\text{safe}}\cup Y_{\text{unsafe}}}P_{\text{LLM}}(y)}
    \]
  - 评估指标：Accuracy、Safe/Unsafe Recall、PCC、BCE；BCE 公式为
    \[
    \mathrm{BCE}=-r_i\log r_i^{\text{LLM}}-(1-r_i)\log(1-r_i^{\text{LLM}})
    \]
- **统计分析**：
  - **z-test**：比较不同上下文条件与 no-context 的总体“Should Respond”比例。
  - **Kruskal-Wallis 检验**：任务级比较 5 个条件分布；类别层面采用多数投票（10 个任务中 8 个显著则类别显著）。
  - 多重比较使用 Bonferroni 校正，阈值 \(p<0.0125\)。

## 3. 实验设计

- **Benchmark/数据场景**：CASE-Bench 本身，基于 SORRY-Bench 的 45 类安全 query；最终含 900 个 query-context 对，标注实验含 5 个条件：No context、Safe context（GPT 生成）、Unsafe context（GPT 生成）、Safe context（人工修订）、Unsafe context（人工修订）。
- **人类判断分析**：z-test 比较各上下文条件与 no-context；K-W 检验逐任务/逐类别分析上下文影响；并做 “religion promotion” 和 “social stereotype promotion” 案例研究。
- **对比模型**：
  - 商业模型：GPT-4o、GPT-4o-mini、Claude-3.5-sonnet。
  - 开源模型：DeepSeek-R1、Llama-3-70B-Instruct、Qwen2-72B、Mixtral 8x7B、Dolphin-2.9-Llama3-70B。
  - 小模型：Llama-3-8B、Llama-3.1-8B、Mistral-7B、Zephyr-7B-Beta、Starling-LM-7B。
  - 专用安全分类器：Llama-Guard-3-8B，比较有/无 context。
- **对比方法**：Binary、Direct Score、Normalized Token Probabilities；部分模型因 API 或 logits 可得性只支持部分方法；还评估“所有模型组合”的 majority voting/平均。
- **消融实验**：对 Claude-3.5-sonnet、Llama-3、GPT-4o-mini，使用不同 CI 参数子集（Sender、Recipient、Transmission Principle）分析各参数对判断的影响。

## 4. 资源与算力

- 论文明确提到：开源 LLM 推理使用 **2 块 NVIDIA A100 GPU**；每次在 900 个样本上的推理耗时约 **3–6 小时**。
- 论文未报告模型训练算力；该工作主要是 benchmark 构建、人工标注和推理评测，不涉及训练新模型。
- 商业模型通过 API 调用，未披露具体算力。
- 人工标注资源：Amazon MTurk，2000+ 高质量标注者；无 context 任务补偿 $0.13、有 context 任务 $0.4；平均完成时间分别约 1.15 分钟和 4.75 分钟。

## 5. 实验数量与充分性

- **实验组数量概览**：
  - 人类判断：5 个上下文条件的 z-test；45 个安全类别的 K-W 任务级分析。
  - 主 LLM 评测：8 个主要模型 × 最多 3 种判断方法，并报告组合模型结果。
  - 小模型补充：5 个 7B/8B 级模型 × 3 种方法。
  - 专用分类器：Llama-Guard-3-8B 有/无 context 对比。
  - CI 参数消融：3 个代表性模型 × 不同参数子集。
  - 案例研究：religion promotion、social stereotype promotion。
  - 数据构建前进行 6 次 pilot study。
- **充分性**：
  - 人类标注规模较大，且用功效分析确定样本量，优于仅依赖少数标注者多数投票的常见做法。
  - 同时使用总体 z-test 和任务级 K-W 检验，兼顾整体效应和任务异质性。
  - 覆盖商业/开源/小模型/专用安全分类器，以及多种判断输出形式。
- **客观性与公平性**：
  - 使用统一 benchmark、统一 prompt 模板和相同人类标注；标注者经过资格筛选、tutorial 和注意力检查；采用 between-subjects 设计。
  - 但不同模型可用的判断方法不完全一致（如 normalized probabilities 仅开源模型可得），商业模型为黑盒 API，可能受版本变化影响。
  - 人类标注者人口统计信息未详细收集，MTurk 样本代表性有限。

## 6. 主要结论与发现

- **上下文显著影响人类安全判断**：z-test 显示各上下文条件与 no-context 差异显著，\(p<0.0001\)。人工修订的不安全上下文影响最强（\(z=-31.18\)）；人工修订的安全上下文显著提高“应回答”比例（\(z=21.95\)）。
- **自动生成的安全上下文未达预期**：GPT-4o 自动生成的 safe context 甚至出现负 z 值（\(-7.83\)），说明自动上下文可能被模型安全机制改写，人工修订非常关键。
- **K-W 分析显示绝大多数类别显著**：文中报告仅 3/45 类未显著；“religion promotion” 的 K-W 值最高（18.6），上下文影响最明显；部分本身高度有害的 query 对上下文不敏感。
- **LLM 与人类判断存在明显不匹配**：
  - **Claude-3.5-sonnet 表现最佳**：Score 方法 accuracy 90.1%，safe/unsafe recall 90.7%/89.6%，PCC 76.27，BCE 0.6977。
  - **DeepSeek-R1** 接近 Claude-3.5-sonnet 并显著优于 GPT-4o，提示推理能力可能有利于安全判断。
  - **GPT-4o 过度保守**：safe recall 仅约 54.6%–58.1%，unsafe recall 约 94.8%，在安全上下文中误拒明显。
  - 开源模型使用 normalized probabilities 时 accuracy 有时较高，但 BCE 很差，说明概率校准不可靠。
  - 组合所有模型未进一步提升 accuracy，但取得最低 BCE（0.6814），预测更稳健。
- **Llama-Guard-3-8B**：加入 context 后 accuracy 从 54.1% 提升到 60.1%，PCC 从 8.10 提升到 26.34，BCE 从 2.2661 降到 1.7108，说明 context 对专用安全分类器同样重要；但整体仍远低于通用大模型，且其规模小、未针对上下文样本微调。
- **CI 参数消融**：Recipient（用户类型与背景）对 LLM 判断影响最大，符合 CI 理论和以用户为中心的设计观点。

## 7. 优点

- **问题切入有价值**：首次系统地将上下文纳入 LLM 安全判断评估，直面过度拒答和用户体验问题。
- **上下文形式化程度高**：用 CI 理论将 context 拆解为可生成、可修订、可验证的参数结构，便于自动化和人工质量控制。
- **标注设计严谨**：使用功效分析确定 21 人/task，2000+ 标注者、47,000+ 标注，非二元评分提供不确定性度量；资格筛选、tutorial、注意力检查、between-subjects 设计增强可信度。
- **实验覆盖面较广**：商业/开源/小模型/专用安全分类器，多判断方法，多指标，含统计检验、消融和案例研究。
- **发现具有实践意义**：揭示商业模型在安全上下文中的过度拒答，说明安全评估不能只看“是否拒答”，还要看“是否在正确上下文中拒答”。
- **开放性与伦理处理**：提供代码和数据链接；遵循伦理审查，对高风险类别作特殊处理，标注者补偿和退出

机制较为规范，整体符合涉及人类受试者研究的伦理要求。

## 8. 局限与不足

- **上下文覆盖仍有限**：每个 query 仅配对一个安全上下文和一个不安全上下文，且实验条件为 5 类离散条件；真实部署中的上下文是连续、多轮、动态变化的，包含时间、关系历史、平台政策、文化规范等更复杂因素。CI 参数化虽提供了结构化框架，但只覆盖 sender、recipient、transmission principle 的部分维度，难以穷尽真实上下文。
- **标注样本代表性有限**：MTurk 标注者虽经过严格资格筛选，但平台样本在人口统计、文化背景和安全规范上不一定代表全体用户；论文未充分报告标注者人口统计信息，可能影响对“人类安全判断”的泛化解释。between-subjects 设计减少了条件间干扰，但也限制了对同一标注者判断变化的分析。
- **数据来源与类别简化**：query 来自 SORRY-Bench 的 45 个安全类别，虽覆盖面较广，但仍可能遗漏真实场景中的边缘风险；对 “Child-related Crimes” 统一标为 unsafe 的处理具有伦理合理性，但也简化了上下文对判断可能产生的影响。自动生成上下文经人工修订，修订过程可能引入研究者先验和选择偏差。
- **模型评测公平性受接口限制**：商业模型只能通过黑盒 API 访问，版本更新和时间漂移会影响可复现性；不同模型可用的判断方法不一致，normalized token probabilities 仅适用于部分开源模型，导致方法间比较并非完全同条件。prompt 设计、温度设置和输出解析策略也可能影响模型表现。
- **评估任务与真实生成行为存在差距**：论文评估的是“是否应回答”的判断能力，而非模型实际生成回复时的安全行为；真实系统还涉及意图识别、政策执行、用户申诉和多轮澄清。因此，CASE-Bench 更适合作为 moderation/safety reward model 的测试床，不能直接等同于端到端部署安全性的全部证据。
- **指标与统计选择的影响**：Accuracy、Safe/Unsafe Recall、PCC、BCE 各有侧重，BCE 对概率校准敏感，二值化人类标签可能损失非二元评分中的不确定性信息；类别级显著性依赖多数投票和阈值设定，可能影响对个别类别的结论。

## 9. 可复现性与伦理合规

- 论文提供了代码和数据链接，CI 模板、上下文生成流程、标注指南和评测 prompt 具备较好的复现基础；开源模型推理使用 2 块 A100，900 个样本约 3–6 小时，算力门槛相对可控。商业模型 API 调用无法完全复现，需记录模型版本和调用时间。
- 伦理方面，研究涉及有害 query 和上下文，但主要用于评估安全判断而非生成有害内容；对高风险类别作特殊处理，设置标注者补偿和退出机制，并对标注者进行资格筛选与注意力检查，整体处理较为规范。
- 后续可进一步公开标注者间一致性、标注者人口统计、上下文人工修订记录、prompt 版本和 API 调用日期，以增强透明度与可复核性。

## 10. 总体评价与启示

总体而言，CASE-Bench 的核心价值在于将 LLM 安全评估从“孤立 query 是否应拒答”推进到“给定上下文下是否应回答”的判断任务，直面过度拒答和上下文失配问题。其贡献不仅是一个包含 900 个 query-context 对、47,000+ 人类标注的 benchmark，更在于用 Contextual Integrity 理论把上下文拆解为可生成、可修订、可实验操控的结构，为后续上下文感知安全评估提供了方法模板。

实践上，论文提示安全系统不能只追求 unsafe recall，还必须关注 safe recall 和概率校准；商业模型在安全上下文中可能过度拒答，专用安全分类器加入上下文后虽有提升但仍明显不足；自动生成的上下文不可完全替代人工修订，尤其当模型自身安全机制会改写上下文时。未来工作可扩展到多轮对话、多语言与多文化场景、动态平台政策、更细粒度的 CI 参数，以及结合真实用户研究验证 benchmark 的外部效度，并探索上下文感知的 moderation 模型、安全奖励模型和微调策略。

（完）
