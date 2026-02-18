# LLM Fine-Tuning Pipeline

End-to-end reference implementation that takes a raw, deliberately dirty text dataset through cleaning, LoRA fine-tuning, evaluation, safety guardrails, and API serving — with CI/CD and structured logging throughout.

## Architecture

```
dirty_data.jsonl
       │
       ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  data/       │     │  train/      │     │  eval/       │
│  clean.py    │────▶│  finetune.py │────▶│  metrics.py  │
│  (PII, HTML, │     │  (LoRA +     │     │  (PPL, ROUGE,│
│   dedup)     │     │   distilgpt2)│     │   F1, rubric)│
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                     │
       ▼                    ▼                     ▼
  processed/           outputs/final         results.json
  ├─ train.jsonl       ├─ model files
  ├─ val.jsonl         └─ train_logs.json
  ├─ test.jsonl
  └─ manifest.json
                            │
                            ▼
                    ┌──────────────┐
                    │  serve/      │
                    │  app.py      │◀── guardrails.py
                    │  POST /gen   │    (injection, PII,
                    │  GET /health │     hallucination)
                    └──────────────┘
                            │
                            ▼
                    ┌──────────────┐
                    │  tests/      │     .github/workflows/
                    │  test_clean  │     ci.yml
                    │  test_api    │     (lint → test → docker)
                    └──────────────┘
```

## Quick Start

```bash
# 1. Install
pip install -r requirements.txt

# 2. Generate dirty data → clean → train → evaluate
python -m data.generate_dirty
python -m data.clean
python -m train.finetune
python -m eval.metrics

# 3. Serve
uvicorn serve.app:app --host 0.0.0.0 --port 8000
```

Or with Docker:

```bash
docker build -t llm-pipeline .
docker run -p 8000:8000 llm-pipeline
```

## Data Cleaning Results

| Metric              | Count  |
|---------------------|--------|
| Input records       | 645    |
| Removed (duplicate) | ~60    |
| Removed (HTML)      | ~20    |
| Removed (unicode)   | ~15    |
| Removed (PII)       | ~25    |
| Removed (length)    | ~12    |
| Removed (boilerplate)| ~15   |
| **Output records**  | ~498   |
| Reduction           | ~22.8% |

*Exact counts depend on seed. Run `python -m data.clean` to reproduce.*

## Evaluation Metrics

| Metric     | Description                         |
|------------|-------------------------------------|
| Perplexity | Language modeling fit (lower=better) |
| ROUGE-1/2/L| Overlap with reference continuations|
| Token F1   | Token-level precision/recall        |

Human evaluation uses 10 curated prompts scored on correctness (1-5), helpfulness (1-5), and hallucination detection (1-5). See `eval/human_eval_rubric.yaml`.

## API Usage

```bash
# Generate text
curl -X POST http://localhost:8000/generate \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Explain LoRA fine-tuning.", "max_tokens": 100, "safe_mode": true}'

# Health check
curl http://localhost:8000/health
```

## Known Limitations

| Limitation | Mitigation |
|---|---|
| distilgpt2 is a toy model | Config-driven swap to larger models via `train/config.json` |
| In-memory rate limiting | Replace with Redis/token bucket for production |
| No GPU inference in Docker | Mount NVIDIA runtime; set `device` env var |
| PII regex is not exhaustive | Add NER-based PII detection (e.g., Presidio) |
| No auth on API | Add API key middleware or OAuth2 |
| Single-node serving | Add load balancer + horizontal scaling |
| Hallucination detection is pattern-based | Integrate factual grounding or retrieval layer |

## Project Structure

```
├── data/
│   ├── clean.py              # Cleaning pipeline (dedup, PII, HTML, length)
│   └── generate_dirty.py     # Synthetic dirty data generator
├── train/
│   ├── finetune.py           # LoRA fine-tuning with HF Trainer
│   └── config.json           # Hyperparameters and model config
├── eval/
│   ├── metrics.py            # Perplexity, ROUGE, token F1
│   └── human_eval_rubric.yaml # 10-prompt human eval template
├── serve/
│   ├── app.py                # FastAPI service with structured logging
│   └── guardrails.py         # Input/output safety checks
├── tests/
│   ├── test_clean.py         # Data cleaning unit tests
│   └── test_api.py           # API contract + guardrail tests
├── .github/workflows/ci.yml  # Lint → Test → Docker build
├── Dockerfile
├── MODEL_CARD.md
├── DATA_CARD.md
├── requirements.txt
└── pyproject.toml
```

## Next Steps (Production Roadmap)

- **Data**: Add NER-based PII detection (Presidio), language detection filtering, and data versioning (DVC).
- **Training**: Multi-GPU with DeepSpeed/FSDP, experiment tracking (W&B/MLflow), hyperparameter sweep.
- **Evaluation**: Automated regression testing on the human eval rubric, LLM-as-judge scoring.
- **Safety**: Integrate a dedicated content moderation API, add watermarking to outputs.
- **Serving**: Migrate to vLLM/TGI for optimized inference, add streaming responses, A/B testing.
- **Monitoring**: Prometheus metrics, drift detection on input distributions, alert on latency/error spikes.
- **Infrastructure**: Kubernetes deployment, model registry (MLflow), blue-green deployments.
