# Metric interpretation and historical audit

Stability and faithfulness proxies measure different properties. A stable explanation can consistently identify features with little effect under a particular masking intervention. A less stable explanation can identify alternatives with larger effects. Their rankings need not agree.

## Historical findings

The audit reconstructs stored metric arithmetic and replays original unmasked probabilities for 483 cases per tree model. It does not establish falsification. Exact historical masked-prediction replay is unavailable because the original rankings were not saved.

- Historical `comp_k*` values are remaining predicted-class probability: lower means a larger removal effect.
- Reported mean comprehensiveness is a probability drop: higher means a larger removal effect.
- Historical sufficiency retention is a ratio, can exceed one, and must not be confused with a conventional lower-is-better sufficiency gap.
- Within-model case associations and across-model rankings answer different questions.

## Current interpretation

Read random-adjusted masking effects together with their uncertainty and explanation coverage. Median or mean replacement can create unrealistic flows. Absolute feature rankings can include evidence opposing a prediction. Sensitivity variants are reported together, rather than selecting the variant with a desired sign.

LLM fluency and plausible feature names are not proof of faithfulness. Invalid explanations remain visible; masking checks on valid explanations must report their restricted coverage. None of these interventions establishes causal ground truth.

[Historical audit](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/audit/ANALYSIS.md) · [Masking sensitivity](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/xai/sensitivity/ANALYSIS.md)
