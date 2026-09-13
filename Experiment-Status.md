# Experiment status

**Snapshot: 13 September 2026, 23:18 Asia/Dhaka. This page is not a live monitor.** Consult [repository progress](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/PROGRESS.md) and current run manifests for later changes.

| Work | Verified state at this snapshot |
| --- | --- |
| Detector training | Complete: 84 configurations, 126 independently checked evaluation cells |
| RQ3 | Complete: 14 frozen model pilots with source/target explanations |
| Extensions | Calibration, imbalance, domain shift and masking sensitivity complete |
| Qwen full benchmark | Active process verified; 225 of 400 cases saved |
| TinyLlama full benchmark | Queued after Qwen |
| SmolLM2 full benchmark | Queued after TinyLlama |
| Finalization | Waiting for LLM runs; masking checks, matched summaries, figures, tests and Git publishing follow |
| Thesis manuscript | Deferred until evidence and analysis are complete |

The runner is sequential to fit local CPU/RAM constraints. Completion time is not promised: generation speed varies, and interrupted jobs resume checkpoints. A status file saying “running” is not sufficient alone; this snapshot also checked active processes and the case log.

GitHub protocol CI passed for repository commit `1224ff6`: [verified run](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/actions/runs/34770755481). Passing CI checks code and artifact consistency; it does not certify scientific conclusions or completion of long experiments.
