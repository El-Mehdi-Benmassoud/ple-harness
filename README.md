# ple-engineer — PLE harness entry (Kaggle: Agent Harness on Physical-Engineering's Last Exam)

Entry for https://www.kaggle.com/competitions/physical-engineerings-last-exam
(benchmark: https://ple-bench.com, kit: https://github.com/google-research/ple).

- `submission.yaml`: `name: ple-engineer`, `model_api: google-cloud/gemini-4-neon` (Google-sponsored; the evaluator injects the key — this repo holds none).
- `serve.py`: custom harness. Per task it runs plan → work → verify → fix phases over the competition WebSocket protocol (`taskbridge.py`), with streaming model calls, retries with backoff, context compaction, deadline-aware wrap-up, MCP tool discovery, and Claude prompt-cache marks. Based on the kit's `custom-openai` sample (Apache-2.0) with a `plan-verify`-style phase orchestration and engineering-tuned prompts.
- `artifacts/`: dev-set outputs exported by `eval/run.py` (committed unpacked).
- License: Apache-2.0 (see LICENSE).

Local checks (kit root): `uv run python -m kit check <this repo>` and `uv run python eval/run.py <this repo>`.
