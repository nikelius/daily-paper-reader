---
title: Long-Short Alignment for Effective Long-Context Modeling in LLMs
title_zh: 用于LLMs有效长上下文建模的长短对齐
authors: "Tianqi Du, Haotian Huang, Yifei Wang, Yisen Wang"
date: 2025-05-01
pdf: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/du25a/du25a.pdf"
tags: ["query:genai-llm"]
score: 8.0
evidence: 长上下文建模与Transformer上下文窗口限制
tldr: 大语言模型受限于Transformer固定上下文窗口，难以泛化到训练时未见过的长序列。本文从输出分布角度重新审视长度泛化，提出长短期对齐概念，并通过合成任务案例揭示其对长上下文建模的关键作用。研究将关注点从位置编码等输入特征转向模型输出分布，为提升LLM长上下文能力提供了新思路。
source: ICML-2025-Accepted
selection_source: topic_research
id: openreview-icml-2025-sxl3irchez
canonical_id: "work:e2f9347b14f434a7bb663765"
publication_date: 2025-10-06
publication_date_precision: day
publication_date_source: "https://raw.githubusercontent.com/mlresearch/v267/gh-pages/_config.yml"
publication_date_kind: proceedings
official_pdf_url: "https://raw.githubusercontent.com/mlresearch/v267/main/assets/du25a/du25a.pdf"
official_link: "https://proceedings.mlr.press/v267/du25a.html"
conference_acceptance_status: accepted
figures_json: "[{\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-001.webp\", \"caption\": \"\", \"page\": 3, \"index\": 1, \"width\": 4520, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-002.webp\", \"caption\": \"\", \"page\": 3, \"index\": 2, \"width\": 4626, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-003.webp\", \"caption\": \"\", \"page\": 3, \"index\": 3, \"width\": 1200, \"height\": 885}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-004.webp\", \"caption\": \"\", \"page\": 18, \"index\": 4, \"width\": 4449, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-005.webp\", \"caption\": \"\", \"page\": 18, \"index\": 5, \"width\": 4520, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-006.webp\", \"caption\": \"\", \"page\": 19, \"index\": 6, \"width\": 4449, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-007.webp\", \"caption\": \"\", \"page\": 19, \"index\": 7, \"width\": 4449, \"height\": 3333}, {\"url\": \"assets/figures/openreview/openreview-icml-2025-sxl3irchez/fig-008.webp\", \"caption\": \"\", \"page\": 21, \"index\": 8, \"width\": 3840, \"height\": 2880}]"
motivation: 大语言模型受限于Transformer固定上下文窗口，长度泛化能力不足。
method: 从输出分布角度提出长短期对齐视角，并通过合成任务案例研究其作用。
result: 案例研究揭示长短期对齐对长上下文建模具有关键影响。
conclusion: 将长度泛化关注点从输入特征转向输出分布，为长上下文建模提供新方向。
---

## 摘要
大语言模型（LLMs）已展现出令人印象深刻的性能和出人意料的涌现特性。然而，其有效性仍受限于Transformer架构固定的上下文窗口，这给长上下文建模带来了挑战。在这些挑战中，长度泛化——即泛化到比训练时所见更长序列的能力——是一个经典且基础的问题。在本工作中，我们提出了一种关于长度泛化的新视角，将关注点从传统上对位置编码或数据结构等输入特征的强调，转向模型的输出分布。具体而言，通过对合成任务的案例研究，我们突出了**长短对齐**的关键作用——即不同长度序列上输出分布的一致性。将这一洞见扩展到自然语言任务，我们提出了一种称为长短失配度（Long-Short Misalignment）的指标来量化这一现象，并发现该指标与长度泛化性能之间存在强相关性。基于这些发现，我们设计了一个在训练期间促进长短对齐的正则项。大量实验验证了我们方法的有效性，为在LLMs中实现更有效的长上下文建模提供了新见解。代码见 https://github.com/PKU-ML/LongShortAlignment。

## Abstract
Large language models (LLMs) have exhibited impressive performance and surprising emergent properties. However, their effectiveness remains limited by the fixed context window of the transformer architecture, posing challenges for long-context modeling. Among these challenges, length generalization — the ability to generalize to sequences longer than those seen during training — is a classical and fundamental problem. In this work, we propose a fresh perspective on length generalization, shifting the focus from the conventional emphasis on input features such as positional encodings or data structures to the output distribution of the model. Specifically, through case studies on synthetic tasks, we highlight the critical role of **long-short alignment** — the consistency of output distributions across sequences of varying lengths. Extending this insight to natural language tasks, we propose a metric called Long-Short Misalignment to quantify this phenomenon, uncovering a strong correlation between the metric and length generalization performance. Building on these findings, we develop a regularization term that promotes long-short alignment during training. Extensive experiments validate the effectiveness of our approach, offering new insights for achieving more effective long-context modeling in LLMs. Code is available at https://github.com/PKU-ML/LongShortAlignment.

---

## 论文详细总结（自动生成）

# 《Long-Short Alignment for Effective Long-Context Modeling in LLMs》论文总结

## 1. 核心问题与整体含义（研究动机与背景）

- **背景**：LLM 在自然语言生成、阅读理解、代码合成等任务上表现优异，但受限于 Transformer 架构固定的上下文窗口，长上下文建模仍是瓶颈。更大上下文可带来更多 in-context 示例、更多推理步数与更长连贯文本，但直接训练长序列代价高昂（速度慢、显存大）。
- **核心问题**：**长度泛化（length generalization）**——从短训练序列泛化到更长测试序列的能力，是长上下文建模的经典且基础子问题，即便大规模 Transformer 也难以解决。
- **现有视角的局限**：已有研究主要沿两条路线：① 设计更好的位置编码（Alibi、RoPE、NoPE、随机位置编码等）；② 分析 Transformer 的内部机制（可模拟的算法、任务设计影响等）。作者指出，**模型的输出空间（output space）被长期忽视**。
- **本文主张**：输出行为在决定跨上下文长度泛化质量中起核心作用；提出 **长短期对齐（long-short alignment）** 概念，即不同长度序列上输出分布的一致性，认为输出分布失配是长度泛化差的根源。

## 2. 方法论

### 2.1 核心思想：从输入特征转向输出分布
- 通过对合成任务的案例研究，发现输出分布支撑集（support set）是否随输入长度漂移，决定了长度泛化好坏。
- 将该洞见推广到自然语言任务，提出可量化的失配指标，并作为正则项优化。

### 2.2 合成任务案例与理论分析
- **任务对比**：均值预测（预测二进制序列均值）vs. 长度预测（预测序列长度）。
  - 均值预测：输出始终落在固定区间 [0,1]，长度泛化好；
  - 长度预测：输出支撑集随长度变为单点集 {l}，长度泛化差（测试损失在超过训练长度 10 后急剧上升）。
- **理论结论（Theorem 3.1）**：长度预测的泛化损失满足 `E_length = O((l_test − l_train)²)`；均值预测满足 `E_mean = O(1)`，即损失有固定上界。
- **OutRep（输出重参数化）**：训练时用可逆函数 `f: R→R` 将不同长度输出分布的支撑集映射到更对齐的集合，在 `f(y(x))` 上训练，测试时用 `f⁻¹` 还原。尝试 `f(x)=√x`、`log(x)`、`1/√x`，均改善泛化，其中 `f(x)=1/√x` 在长度 ≤35 时近乎完美。
- 求和预测任务同样验证：输出空间随长度漂移导致泛化差，重参数化后显著改善。

### 2.3 自然语言任务的长短失配指标
- **动机**：自然语言输出是 |V| 维向量，难以直接套用支撑集分析；但同一序列的不同后缀（长度相近、重叠大）本应产生相近输出分布，泛化差的模型却给出远离的分布。
- **SCE 定义**：对两个预测 `y=gθ(x)`、`y'=gθ(x')`，
  `L_SCE(y, y') = −(⟨y', log y⟩ + ⟨y, log y'⟩)`。
- **长短失配度**：
  `L_misalign(gθ) = E_{x,l1,l2}[ L_SCE(gθ(x[−l1:]), gθ(x[−l2:])) ]`，
  其中 `l1, l2` 从 `[l_train/2, l_train]` 采样；值越低表示跨长度输出越一致。
- **理论支撑（Theorem 4.1）**：泛化误差上界为
  `E_gen ≤ C1(l_test)·L_misalign + C2(l_test)·L_train + C0(l_test)`，
  且 `C1/C2` 随测试长度增大而增大，说明长序列下对齐损失愈发关键。

### 2.4 正则化训练目标
- 新损失：`L*_train = L_train + α · L_misalign`。
- **高效实现**：采样 `l_extra ∈ [1, l_train/2]`，取长度 `l_train + l_extra` 的序列；前 `l_train` 个 token 为序列 1，后 `l_train` 个 token 为序列 2；两序列重叠 `l_train − l_extra` 个 token，在重叠位置计算 SCE。仅需两次前向传播，额外开销约 3%–5%/步。

## 3. 实验设计

### 3.1 数据集与场景
- **合成任务**：均值预测、长度预测、求和预测；训练长度 1–10，测试长度至 50；对比多种位置编码（可学习 PE、Alibi、RoPE、NoPE）。
- **自然语言任务**：
  - 训练语料：**RedPajama-Book**、**PG19**；
  - 评测：**LongBench-E**（平均任务长度 5k–32k）、8k/16k 长度验证集困惑度、**BABILong**（reasoning-in-a-haystack，4K/8K/16K）。
- **模型与调整策略**：基座 Llama2-7B；4k 训练用 **CLEX**；8k 训练用 **LongQLora** 与 **EABF** 两种长上下文微调策略。

### 3.2 对比方法与设置
- 基线：仅交叉熵损失 `L_train`；
- 本文：`L_train + α·L_misalign`，α 取 0.1、0.3、0.5、1.0 做消融；
- 另做**相同总计算时间**下的公平对比（基线 50/100/200 步 vs. 本文 47/95/190 步）。

## 4. 资源与算力

- 论文**未明确说明** GPU 型号、数量、总训练时长等硬件细节。
- 可获得的训练配置信息：batch size 64，最多 200 训练步；4k 实验上下文长度 4096，8k 实验 8192；额外计算开销约 3%–5%/步，并通过减少步数（47/95/190）实现等算力对比。
- 结论：算力披露不充分，无法据此评估复现成本与能耗。

## 5. 实验数量与充分性

- **实验组数概览**：
  - 合成任务：3 类任务 × 多种位置编码 × 3 种重参数化函数；
  - 指标相关性分析：7 个开源模型（GPT-J-6B、GPT-NeoX-20B、Llama2-7B、RandomPos、Yarn、Qwen-7B-8k、CLEX-LLaMA-4K）对比 `L_train` 与 `L_misalign`；
  - 自然语言主实验：4k 训练（2 数据集 × 3 步数 × 2 个 α）、8k 训练（2 种调整策略 × 3 步数 × 2 个 α）；
  - BABILong：3 个长度 + 事实位置（0/25/50/75%）分析；
  - 消融：α 系数（4 档）、采样范围（4 种配置）、等算力对比（2 张表）、均值预测非平凡数据设置补充实验。
- **充分性评价**：实验覆盖面较广，合成与真实任务结合、多数据集、多调整策略、多消融，整体较充分。
- **客观与公平性**：提供了等计算时间对比，较公平；但相关性分析仅 7 个模型，样本量偏小；自然语言实验训练步数较少（≤200 步），提升幅度有限（LongBench-E 最高约 +2.4%），统计显著性未报告。

## 6. 主要结论与发现

- **输出分布失配是长度泛化的关键因素**：合成任务中输出支撑集随长度漂移导致泛化差，显式重参数化可显著改善。
- **L_misalign 是强指标**：与长上下文性能的相关系数达 0.85（`L_train` 仅 0.62/−0.55），比训练损失更可靠地预测长度泛化能力。
- **正则项有效**：在 CLEX、LongQLora、EABF 多种策略下均提升 LongBench-E 与困惑度；BABILong 在 8K/16K 上分别提升 2.0%/2.2%，并缓解"lost in the middle"（中间位置事实检索提升明显）。
- **超参数敏感**：α 在 [0.1, 0.3] 最佳，过大（0.5/1.0）导致过正则化、性能显著下降；采样范围应适中，对齐长度差异过大的序列反而有害。
- **总体结论**：应重视输出空间设计，为长上下文建模提供新维度。

## 7. 优点

- **视角新颖**：将长度泛化研究从输入特征（位置编码）转向输出分布，填补了被忽视的维度。
- **合成—理论—真实任务闭环**：合成任务发现现象 → 理论证明（线性注意力下的损失阶数、泛化上界）→ 自然语言指标与正则化，逻辑链条完整。
- **高效实现**：利用重叠序列一次构造两次前向，额外开销仅 3%–5%，工程友好，并附 PyTorch 伪代码。
- **验证全面**：跨多种长上下文微调策略（CLEX/LongQLora/EABF）、多数据集、多评测基准验证，且做等算力公平对比。
- **可解释性**：BABILong 事实位置分析揭示方法对"中间信息丢失"的缓解作用，提供了机制层面的证据。

## 8. 不足与局限

- **算力信息缺失**：未报告 GPU 型号/数量/时长，复现成本不透明。
- **模型规模单一**：自然语言实验仅基于 Llama2-7B，未验证更大模型或其他架构的普适性。
- **训练规模有限**：自然语言微调最多 200 步，性能提升幅度较小（约 1–2.4 个百分点），长期训练下的收益与稳定性未知。
- **相关性证据有限**：Table 1 仅 7 个模型，且作者明确不主张因果关系，指标与性能的因果机制仍待更强验证。
- **理论假设较强**：理论基于线性注意力、输出/目标归一化、截断目标不变等简化假设，与真实 Transformer 存在差距。
- **超参数敏感**：α 与采样范围均需谨慎调节，过大即显著劣化，实际部署需额外调参成本。
- **数据与语言覆盖**：仅使用英文语料（RedPajama-Book、PG19），未涉及多语言或中文长上下文场景。
- **潜在偏差**：正则项鼓励模型忽略早期上下文以对齐输出，虽实验显示未损害首部事实检索，但理论上存在"弱化远距离依赖"的风险。

（完）
