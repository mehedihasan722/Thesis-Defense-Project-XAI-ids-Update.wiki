# Experiment status

**Snapshot: 2026-09-24. This page is not a live monitor.** Consult [repository progress](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/PROGRESS.md) for later changes.

| Work | Verified state at this snapshot |
| --- | --- |
| Detector training | Complete: 84 configurations, 126 independently checked evaluation cells |
| RQ3 | Complete: 14 frozen model pilots with source/target explanations |
| Extensions | Calibration, imbalance, domain shift and masking sensitivity complete |
| Qwen full benchmark | Complete: 400 unique cases and 80 paired explanations verified |
| TinyLlama full benchmark | Complete: 400 unique cases and 80 paired explanations verified |
| SmolLM2 full benchmark | Complete: 400 unique cases and 80 paired explanations; verified by finalizer |
| Finalization | Complete: masking checks, summaries, 13 figures, 25 tests and Git publishing; commit 1497e1e |
| Thesis manuscript | Original-preserving 109-page PDF/DOCX published in commit 33c62c0; 41 Word tables, 41 figure captions, 42 references and 23 separate added plots; see [[Thesis Report]]. Original reference [28] and final editorial reconciliation remain for author review. |

The user requested concurrent TinyLlama and SmolLM2 execution on 14 September. All three LLM runs and finalization completed successfully. Completion time is not promised: generation speed varies, and interrupted jobs resume checkpoints. A status file saying “running” is not sufficient alone; this snapshot also checked active processes and the case log.

GitHub protocol CI passed for repository commit `1224ff6`: [verified run](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/actions/runs/34770755481). Passing CI checks code and artifact consistency; it does not certify scientific conclusions or completion of long experiments.

## Dependency and capacity check

At 08:25 Asia/Dhaka on 14 September 2026, available physical RAM was 4.26 GiB out of 15.87 GiB. This is below SmolLM2 float32 weights alone (about 6.3 GiB), before inference overhead, so it was queued at that historical snapshot. Free memory changes with system activity.

The GitHub dependency graph is populated and its SPDX inventory is exported. Local pip consistency checks pass. Vulnerability-alert status remains unknown because API access returned 403. Monthly Python and GitHub Actions update proposals require review; the active runtime was not upgraded. See the [dependency audit](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/dependencies/ANALYSIS.md).


