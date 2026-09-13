# Setup and reproduction

Use Python 3.11 and run commands from the repository root. The current experiments use CPU PyTorch and a separate `.venv-study` environment. Raw datasets, model weights and large fitted artifacts are excluded from Git.

```powershell
python -m venv .venv-study
.venv-study/Scripts/python.exe -m pip install --extra-index-url https://download.pytorch.org/whl/cpu -r study/requirements.lock.txt
.venv-study/Scripts/python.exe -m pip check
.venv-study/Scripts/python.exe -m unittest discover -s study -p 'test_*.py' -v
.venv-study/Scripts/python.exe -m unittest discover -s tests -v
.venv-study/Scripts/python.exe scripts/check_repository.py
```

These tests do not download datasets or train the full study. GitHub Actions runs the same core checks on Linux. Current local execution uses Windows; the commands above use Windows virtual-environment paths.

For a fresh reproduction, follow [the execution workflow](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/thesis/study/WORKFLOW.md) and inspect [the configuration](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/study/config.json) before starting downloads and long jobs. Dataset preparation precedes training; frozen detector results precede RQ3 and detector-grounded LLM checks. Completed runs and checkpoints are reused. Do not start a second runner while an existing one is active.

[Locked dependencies](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/study/requirements.lock.txt) · [Immutable LLM revisions](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/study/model_revisions.json) · [Data manifest](https://github.com/mehedihasan722/Thesis-Defense-Project-XAI-ids-Update/blob/main/results/study/data_manifest.json)

Full experiments require substantial local storage and CPU time. Runtime measurements from concurrently running jobs are operational observations, not controlled speed benchmarks.
