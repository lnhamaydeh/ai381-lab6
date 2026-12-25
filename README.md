# AI381 Lab 6: LLM serving, agent, tracing, evaluation and cost

A small RAG agent for a fictional telecom company. It answers in English and Arabic from `llm/docs/`,
and calls my churn model (`/predict`, from Lab 5) as a tool. Built on top of my Lab 5 repository.

| Part | Where |
|---|---|
| Model server, gateway and benchmark | `llm/docker-compose.yml`, `llm/gateway.py`, `llm/benchmark.py` |
| LLM image (Option B, GHCR) | `llm/Dockerfile`, `.github/workflows/llm-image.yml` |
| Agent and MLflow tracing | `llm/agent.py`, `llm/retrieval.py` |
| Golden set and CI quality gate | `llm/eval/golden.jsonl`, `.github/workflows/llm-eval.yml` |
| Guardrails and tests | `llm/guardrails.py`, `llm/tests/` |
| Token and latency panels | `monitoring/dashboard.json`, `monitoring/values-llm.yaml` |
| Benchmark and cost | `COST.md` |

## Run it

    python3 -m venv .venv && source .venv/bin/activate
    pip install -r requirements-dev.txt -r requirements-llm.txt
    python -m pytest llm/tests -q
    python -m llm.choose_model
    python -m llm.agent "How much does the Fiber 100 plan cost per month?"
    python -m llm.eval.run_eval

`choose_model` prints the docker compose command for your hardware. Run that command before the agent.
