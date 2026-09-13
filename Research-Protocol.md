# Research protocol

| Component | Scope |
| --- | --- |
| Datasets | NF-UNSW-NB15-v2 and NF-CSE-CIC-IDS2018-v2 cleaned releases |
| Retained input | 39 shared numeric predictive features after ports and targets are removed |
| Detectors | DecisionTree, RandomForest, XGBoost, three-tree SoftVoting, ShallowMLP, DeepMLP, FeatureCNN |
| Repeated fits | Two datasets, binary and native multiclass tasks, three seeds: 84 configurations |
| Transfer | Binary evaluation in both source-to-target directions; native multiclass taxonomies remain separate |
| LLMs | Qwen2.5-0.5B-Instruct, TinyLlama-1.1B-Chat-v1.0, SmolLM2-1.7B-Instruct |

Globally consistent feature-group splits prevent the same encoded feature group appearing in different partitions across datasets. The shared signed-log float32 representation also groups raw values that become equal through encoding. Neural scaling is fitted on source training data only.

Per dataset/seed, uniform samples after group assignment are capped at 200,000 training, 40,000 validation and 80,000 test rows. This is not full-release training. Seeds are 42, 7 and 1337.

RQ3 uses 14 frozen seed-42 binary detectors, each examined on source and target cohorts of 20 class-balanced unique groups with three LIME seeds. Masking uses a fixed predicted class and random-feature controls. Calibration and imbalance extensions are source-validation-only and training-only respectively.

Each LLM is evaluated on 100 balanced cases per source/target combination: 400 cases per model. Own-decision and detector-grounded explanations are generated for 20 cases per combination. Invalid responses remain in coverage counts. These small local models do not represent frontier LLM performance.

[Full protocol and amendments](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/thesis/study/PROTOCOL.md) · [Research gaps and future work](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/thesis/study/RESEARCH_GAP_AND_FUTURE_WORK.md)
