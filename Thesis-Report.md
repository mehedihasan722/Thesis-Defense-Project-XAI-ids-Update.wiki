# Revised thesis report

Published in repository commit `52dc9cf` on 22 September 2026.

- [Revised PDF](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/output/pdf/thesis_xai_ids.pdf)
- [Editable Markdown manuscript](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/thesis/manuscript.md)
- [Revision and reproduction notes](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/docs/THESIS_REVISION.md)
- [Verification record](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/report/verification.json)
- [Report figures](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/report/README.md)

The 50-page report follows the supplied IIUC reference format and incorporates all 84 detector configurations, 126 evaluation cells, RQ3 transfer analysis, three completed LLM runs, calibration, imbalance and masking sensitivity. Twenty tables are generated from saved evidence; nine figures are sized for thesis printing.

Negative findings remain explicit: all three local LLMs produce constant-class predictions under this protocol, and explanation validity coverage is limited. Stability is not treated as proof of faithfulness. Historical arithmetic and unmasked-probability replay are distinguished from unavailable exact historical masks.

Validation: 25 local regression tests passed, 37 local figure links and three immutable model pins checked, 37 report input hashes verified, structural PDF checks passed, and all 50 rendered pages visually inspected. GitHub CI status is available in Actions; local success is not a claim that a still-running remote check has passed.

Author signatures, dates and supervisor certification remain for human review. The report does not claim causal explanation correctness, deployment certification or an analyst study.

The optional Ponytail, Graphifyy and RTK development tools are installed separately from the study environment. See [tool setup](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/docs/DEVELOPMENT_TOOLS.md).
