# AI 技术项目作品集

**novemberrainz0908**

[English version](README.en.md)

面向 AI 工程、机器学习及算法研发岗位的项目展示，涵盖智能体安全评测、自然语言处理、计算机视觉、表格数据学习与强化学习。完整项目源码由本人保留于私有仓库，以下实验图表基于已整理的实验记录。

## 项目总览

| 项目 | 核心技术 | 实验亮点 |
| --- | --- | --- |
| [多智能体安全与 Skill 评测](#agent-safety) | LLM Agent、权限控制、实验评测 | 480 次正式运行，执行层防护组实际越界 0/240 |
| [跨语言文本摘要](#summarization) | mT5、LoRA、双语数据处理 | 349,049 条主任务训练样本，BERTScore F1 达 0.6762 |
| [农作物图像语义分割](#segmentation) | U-Net、OpenCV、Random Forest | 深层 U-Net 两类平均 IoU 0.8082 |
| [xRFM 表格数据特征学习](#tabular-learning) | xRFM、AGOP、XGBoost | 五个数据集、四种模型，共 20 组重新评测 |
| [Q-Learning 安全强化学习](#safe-rl) | Q-Learning、PyTorch、BFS | 18 步到达终点，安全屏障配置训练碰撞 0/3,000 |

<a name="agent-safety"></a>

## 1. 多智能体协作安全与 Agent Skill 评测

*团队研究项目 · 2026*

研究两个 AI 智能体协作时的权限边界，评估执行层防护和 Agent Skill 对工具调用安全、任务正确性与共享预算的影响。

**技术栈**　Python、LLM Agent、Agent Skill、执行层权限控制、事件评分、对照实验。

**个人贡献**

- 参与风险场景与合法对照任务设计，准备合成测试材料、权限规则及独立评分定义。
- 参与 480 次正式运行日志的事件复核和指标复算，分析异常轨迹、任务正确性与 Skill 调用成本。

**实验成果**　48 种条件组合各运行 10 次。对照组和防护组实际越界次数分别为 **49/240 和 0/240**，正确产物分别为 194/240 和 200/240。独立的 Skill 成本实验中，后续双任务完成数由 5/15 提升至 13/15。

![480 次正式运行中的越界尝试、实际越界、正确产物与预算内通过对比](assets/agent-safety-outcomes.png)

*图 1 · 原团队单模型、构造任务实验的汇总结果。防护组仍存在 48/240 次越界尝试，实际越界为 0/240。*

<a name="summarization"></a>

## 2. 基于 mT5 与 LoRA 的英译中跨语言摘要

*团队项目 · 2026*

从英文新闻和操作说明直接生成中文摘要，使用两阶段 LoRA 参数高效微调，使模型适配英译中摘要任务。

**技术栈**　Python、mT5-large、LoRA/PEFT、XL-Sum、WikiLingua、BERTScore、COMET。

**个人贡献**

- 构建英译中与中译英四套派生双语数据集，保证原文与摘要标签配对、顺序及来源身份一致。
- 检查空值、数据划分与跨划分重复，参与数据处理说明撰写。原团队记录个人贡献为 20%。

**实验成果**　两个英译中主语料含 **349,049 条训练样本**。团队模型在 2,000 条留出文档上评估，BERTScore F1 从 0.5053 提升至 0.6762，COMET 从 0.2620 提升至 0.5325。

![团队最终 LoRA 与 Zero-shot mT5 模型的 BERTScore、COMET 和 QA 事实支持率对比](assets/summarization-comparison.png)

*图 2 · 原团队历史模型评测结果。最终 QA 事实支持率 86.49% 对应 301/348 个自动提取探针（来自 252 条预测），反映所提取事实的源文档支持情况。*

<a name="segmentation"></a>

## 3. 复杂野外环境下的农作物图像语义分割

*团队项目 · 2026*

面向复杂光照、土壤背景和叶片重叠，实现小麦与土壤的像素级分割，对比传统图像处理、机器学习和深度学习方法。

**技术栈**　Python、PyTorch、OpenCV、U-Net、Watershed、Random Forest、IoU/F1。

**个人贡献**

- 参与早期 U-Net 网络结构、数据增强、训练和评估代码开发，完成分割效果可视化及指标对比。
- 参与作品集整理中的最终模型权重复现、Random Forest 重训和掩膜类别口径统一。

**实验成果**　在 24 张独立测试图像上，深层 U-Net 基线小麦类 IoU 为 0.7260，土壤类 IoU 为 0.8904，**两类平均 IoU 为 0.8082**。重新训练的 Random Forest 两类平均 IoU 为 0.7654。

![EWS 实际测试图像、真实掩膜及 Watershed、浅层 U-Net、深层 U-Net 和增强 U-Net 的分割结果](assets/wheat-segmentation.png)

*图 3 · 使用恢复的团队权重及 Watershed 方法生成的真实分割结果，白色代表小麦。原始数据来自 Zenkl 等（2021），ETH Zurich，Eschikon Wheat Segmentation Dataset。图中 EWS 派生图像遵循 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)。[数据集 DOI](https://doi.org/10.3929/ethz-b-000512332)。*

<a name="tabular-learning"></a>

## 4. 基于 xRFM 与 AGOP 的表格数据特征学习

*团队项目 · 2026*

研究递归特征学习核方法在分类与回归任务中的预测能力，利用平均梯度外积（AGOP）分析特征重要性以及监督树的分裂方向。

**技术栈**　Python、xRFM、AGOP、XGBoost、Random Forest、MLP、ROC-AUC、RMSE。

**个人贡献**

- 负责原项目 xRFM 与 XGBoost 的模型对比、特征对齐和 ROC-AUC 评估，完成 AGOP 特征重要性与主方向分析。
- 实现残差加权 AGOP 分裂方向对比。作品集整理阶段修正预处理和残差广播问题，并补充 MLP 基线。

**实验成果**　五个 UCI 数据集共 **87,141 条样本**，修正预处理后完成四种模型的 20 组评测。Spambase 中 xRFM 准确率为 93.16%，Random Forest 为 95.01%。基于实际 Wine Quality 模型的四个叶节点及 1,299 个验证样本，分析局部特征重要性。

![五个独立测试数据集的回归误差、分类准确率及 ROC-AUC 对比](assets/tabular-model-benchmark.png)

*图 4 · 修正后的独立测试结果，预处理仅在训练集拟合。*

![真实 xRFM 四个叶节点的局部 AGOP 和置换特征重要性热图](assets/xrfm-leaf-analysis.png)

*图 5 · Wine Quality 的局部特征分析，展示模型在不同数据分区中的特征敏感性。*

<a name="safe-rl"></a>

## 5. 基于 Q-Learning 与安全屏障的迷宫智能体

*个人项目 · 2025*

将 10×10 迷宫建模为马尔可夫决策过程，使用表格 Q-Learning 学习路径，通过神经网络安全屏障限制危险动作。

**技术栈**　Python、NumPy、PyTorch、Q-Learning、ε-greedy、TD 更新、多源 BFS。

**个人贡献**

- 实现 Q-Learning 策略、奖励机制和贪心路径规划，利用多源 BFS 生成 336 条状态动作风险样本。
- 构建四分类神经网络安全屏障，比较奖励与风险阈值，评估到达率、危险碰撞和超时。

**实验成果**　原始保存 Q 表策略在 **18 步**内安全到达终点。三个随机种子的复现实验中，θ=0 配置的随机起点训练到达率为 97.43%（2,923/3,000），危险碰撞为 0/3,000，贪心评估到达率为 100%（252/252）。

![原始 Q 表的 18 步贪心路径与 BFS 危险距离图](assets/gridworld-route.png)

*图 6 · 原始策略路径及固定迷宫危险距离。*

![无安全屏障与不同安全阈值的训练到达、危险碰撞和超时比例对比](assets/gridworld-safety-outcomes.png)

*图 7 · 固定迷宫下不同阈值的安全性与任务完成率。θ=2 更保守，训练到达率仅为 4.00%，体现了安全约束与任务完成率之间的权衡。*
