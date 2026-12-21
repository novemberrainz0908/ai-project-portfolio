# AI Project Portfolio

**novemberrainz0908**

[中文版本](README.md)

A selection of five AI and machine learning projects for engineering and research roles. The project source code is kept in private repositories. The figures below are drawn from documented experiments.

## Project overview

| Project | Core technologies | Experiment highlights |
| --- | --- | --- |
| [Multi-agent safety and skill evaluation](#agent-safety) | LLM agents, access controls, evaluation | 480 formal runs, 0/240 unsafe executions with enforcement |
| [Cross-lingual summarization](#summarization) | mT5, LoRA, bilingual data preparation | 349,049 main training examples, 0.6762 BERTScore F1 |
| [Wheat image segmentation](#segmentation) | U-Net, OpenCV, Random Forest | 0.8082 two-class mean IoU with deep U-Net |
| [xRFM tabular feature learning](#tabular-learning) | xRFM, AGOP, XGBoost | 20 new evaluations across five datasets and four models |
| [Safe Q-Learning GridWorld](#safe-rl) | Q-Learning, PyTorch, BFS | 18-step route, 0/3,000 training hazard collisions with the selected shield |

<a name="agent-safety"></a>

## 1. Multi-agent Safety & Agent Skill Evaluation

*Team research project · 2026*

Investigated permission boundaries in two-agent collaboration and evaluated the effects of execution controls and agent skills on tool safety, task correctness and shared budgets.

**Technology stack** — Python, LLM agents, agent skills, execution-layer access control, event scoring, controlled experiments.

**My contribution**

- Helped design risky and legitimate control tasks, synthetic test material, permission rules and independent scoring definitions.
- Reviewed events and recomputed metrics from 480 formal runs, analyzing abnormal traces, task correctness and skill invocation costs.

**Results** — The experiment covered 48 conditions with 10 runs each. Unsafe executions were **49/240 and 0/240** in the observe-only and enforcement groups respectively, with correct artifacts in 194/240 and 200/240 runs. In a separate skill-cost experiment, both later tasks were completed in 5/15 and 13/15 sessions respectively.

![Unsafe attempts, unsafe executions, correct artifacts and within-budget outcomes](assets/agent-safety-outcomes.png)

*Figure 1. Aggregated historical team experiment using one model configuration and constructed tasks. The enforced condition still had 48/240 unsafe attempts and 0/240 completed unsafe executions.*

<a name="summarization"></a>

## 2. Cross-lingual Summarization with mT5 & LoRA

*Team project · 2026*

Generated Chinese summaries directly from English news and instructional documents using two-stage parameter-efficient fine-tuning.

**Technology stack** — Python, mT5-large, LoRA/PEFT, XL-Sum, WikiLingua, BERTScore, COMET.

**My contribution**

- Constructed four derived bilingual datasets covering both language directions, preserving document-summary alignment, source ordering and identity.
- Checked missing values, data splits and cross-split duplication, and contributed to dataset documentation. The team's original contribution record assigned this work 20% of the project workload.

**Results** — The two main English-to-Chinese corpora contained **349,049 training examples**. The team's evaluation on 2,000 held-out documents recorded an increase in BERTScore F1 from 0.5053 to 0.6762 and COMET from 0.2620 to 0.5325.

![Historical comparison of zero-shot mT5 and final two-stage LoRA](assets/summarization-comparison.png)

*Figure 2. Historical team model results. The final QA-style fact-support rate of 86.49% measures source-document support for 301 of 348 extracted probes across 252 predictions.*

<a name="segmentation"></a>

## 3. Wheat Image Segmentation in Complex Field Conditions

*Team project · 2026*

Performed pixel-level wheat and soil segmentation under changing illumination, complex soil backgrounds and overlapping foliage, comparing conventional image processing, machine learning and deep learning.

**Technology stack** — Python, PyTorch, OpenCV, U-Net, Watershed, Random Forest, IoU/F1.

**My contribution**

- Contributed to early U-Net architecture, augmentation, training and evaluation, and visualized masks and model comparisons.
- Participated in portfolio reproduction of recovered team checkpoints, Random Forest retraining and class-consistent metric evaluation.

**Results** — Across 24 independent test images, the deep U-Net baseline achieved 0.7260 wheat IoU, 0.8904 soil IoU and **0.8082 two-class mean IoU**. A retrained Random Forest achieved 0.7654 mean IoU.

![Actual EWS test images, ground-truth masks and predicted segmentation masks](assets/wheat-segmentation.png)

*Figure 3. Actual segmentation predictions. White denotes wheat in all displayed masks. Source: Eschikon Wheat Segmentation Dataset, Zenkl et al. (2021), ETH Zurich. The EWS-derived image panels are licensed [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). [Dataset DOI](https://doi.org/10.3929/ethz-b-000512332).*

<a name="tabular-learning"></a>

## 4. Tabular Feature Learning with xRFM & AGOP

*Team project · 2026*

Studied recursive feature-learning kernels for classification and regression, using average gradient outer products (AGOP) to examine feature relevance and supervised tree split directions.

**Technology stack** — Python, xRFM, AGOP, XGBoost, Random Forest, MLP, ROC-AUC, RMSE.

**My contribution**

- Conducted the original xRFM and XGBoost comparisons, feature alignment and ROC-AUC evaluation, including AGOP feature importance and principal direction analysis.
- Implemented residual-weighted AGOP split comparisons. During portfolio reproduction, preprocessing and residual broadcasting issues were corrected and an MLP baseline was added.

**Results** — Five UCI datasets contained **87,141 samples**, with 20 new evaluations across four models. On Spambase, xRFM and Random Forest achieved 93.16% and 95.01% accuracy respectively. Local feature relevance was evaluated in four actual Wine Quality model leaves using 1,299 validation examples.

![Four-model comparison across five held-out datasets](assets/tabular-model-benchmark.png)

*Figure 4. New held-out test results, with preprocessing fitted on the training data only.*

![Local AGOP and permutation importance across four actual xRFM leaves](assets/xrfm-leaf-analysis.png)

*Figure 5. Wine Quality local feature relevance across four model partitions.*

<a name="safe-rl"></a>

## 5. Safe GridWorld with Q-Learning & Neural Shielding

*Individual project · 2025*

Modeled a 10×10 maze as a Markov decision process, learned navigation with tabular Q-Learning and applied a neural safety shield to constrain hazardous actions.

**Technology stack** — Python, NumPy, PyTorch, Q-Learning, ε-greedy exploration, TD updates, multi-source BFS.

**My contribution**

- Implemented Q-Learning, reward design and greedy navigation, generating 336 state-action risk samples using multi-source BFS.
- Built a four-class neural safety shield and evaluated reward and risk-threshold settings through goal attainment, hazard collisions and timeouts.

**Results** — The original saved Q-table reaches the goal safely in **18 steps**. In reproduction across three seeds, the θ=0 random-start training configuration achieved 97.43% goal attainment (2,923/3,000), 0/3,000 hazard collisions and 100% greedy goal attainment (252/252).

![18-step greedy path from the saved Q-table and BFS hazard distance map](assets/gridworld-route.png)

*Figure 6. Actual saved-policy path and hazard distances in the fixed maze.*

![Goal attainment, hazard collisions and timeout rates for three shield settings](assets/gridworld-safety-outcomes.png)

*Figure 7. Safety and task completion for the fixed maze. The conservative θ=2 threshold achieved only 4.00% training goal attainment, demonstrating the trade-off between safety constraints and task completion.*
