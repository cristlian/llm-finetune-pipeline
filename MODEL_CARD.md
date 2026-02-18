# Model Card: LoRA Fine-Tuned distilgpt2

## Model Details

- **Base model**: distilgpt2 (82M parameters)
- **Fine-tuning method**: LoRA (Low-Rank Adaptation)
- **LoRA config**: r=8, alpha=16, dropout=0.05, targets=c_attn+c_proj
- **Trainable parameters**: ~0.3M (0.4% of total)
- **Training framework**: Hugging Face Transformers + PEFT
- **License**: Apache 2.0 (inherits from distilgpt2)

## Intended Use

Educational reference for an end-to-end LLM fine-tuning pipeline. Demonstrates data cleaning, training, evaluation, and serving best practices. **Not intended for production use** — the base model is deliberately small.

## Training Data

- **Source**: Synthetically generated ML/AI educational text (see `DATA_CARD.md`)
- **Cleaning**: Deduplication, PII removal, HTML stripping, unicode normalization, length filtering, boilerplate removal
- **Split**: 80/10/10 train/val/test with deterministic seed
- **Records**: ~400 train, ~50 val, ~50 test (after cleaning)

## Training Procedure

- **Epochs**: 3
- **Batch size**: 4 (effective 8 with gradient accumulation)
- **Learning rate**: 5e-5 with warmup ratio 0.1
- **Optimizer**: AdamW (weight decay 0.01)
- **Sequence length**: 256 tokens
- **Hardware**: CPU (designed to run on minimal hardware)

## Evaluation

| Metric     | Value | Notes                            |
|------------|-------|----------------------------------|
| Perplexity | TBD   | Computed on test split           |
| ROUGE-1    | TBD   | Prompt-continuation evaluation   |
| ROUGE-L    | TBD   | Prompt-continuation evaluation   |
| Token F1   | TBD   | Token overlap with reference     |

*Run `python -m eval.metrics` after training to populate these values.*

## Limitations

- **Small base model**: distilgpt2 has limited capacity for complex reasoning.
- **Synthetic data**: Training data is generated, not naturally occurring text.
- **English only**: No multilingual capability.
- **No RLHF**: Model is not aligned via human feedback.
- **Potential memorization**: Small dataset increases risk of overfitting.

## Ethical Considerations

- PII was synthetically generated and removed during cleaning. No real PII in training data.
- Guardrails block prompt injection, hallucination traps, and harmful content requests.
- Model should not be deployed without additional safety review for any real-world application.

## How to Reproduce

```bash
python -m data.generate_dirty   # Step 1: Generate dirty data
python -m data.clean            # Step 2: Clean the data
python -m train.finetune        # Step 3: Fine-tune with LoRA
python -m eval.metrics          # Step 4: Run evaluation
```
