# Data Card: ML/AI Educational Text Dataset

## Dataset Description

Synthetically generated English-language text about machine learning and AI concepts. The raw dataset is deliberately "dirty" to demonstrate production data engineering skills.

## Source

- **Generator**: `data/generate_dirty.py`
- **Method**: Deterministic generation from curated text pools with injected noise
- **Seed**: 42 (reproducible)

## Raw Dataset Composition

| Category    | Count | Description                              |
|-------------|-------|------------------------------------------|
| Clean       | 500   | Curated ML/AI educational sentences      |
| Duplicates  | 60    | Exact copies of clean records            |
| HTML        | 20    | Records containing HTML tags/entities    |
| Unicode     | 15    | Records with broken unicode sequences    |
| PII         | 25    | Records with fake emails, SSNs, phones   |
| Long        | 10    | Records exceeding 2000 char limit        |
| Boilerplate | 15    | Legal/disclaimer text with 2+ signals    |
| **Total**   | **645** |                                       |

## Cleaning Pipeline

Implemented in `data/clean.py` (version 1.0.0):

1. **Deduplication**: MD5 hash of text content
2. **Unicode normalization**: NFC normalization, control character removal
3. **HTML removal**: Reject records with tags or entities
4. **PII filtering**: Regex detection of email, SSN, phone, credit card, DOB, MRN
5. **Length filtering**: Remove records < 20 or > 2000 characters
6. **Boilerplate detection**: Remove records matching 2+ boilerplate signals

## Cleaned Dataset

| Split  | Approximate Count | Purpose              |
|--------|-------------------|----------------------|
| Train  | ~400              | Model fine-tuning    |
| Val    | ~50               | Hyperparameter tuning|
| Test   | ~50               | Final evaluation     |

*Exact counts depend on seed. See `data/processed/manifest.json` after running the pipeline.*

## Data Format

Each split is stored as JSONL with one field:

```json
{"text": "Machine learning models require careful evaluation to ensure they generalize well."}
```

## Manifest

`data/processed/manifest.json` contains:
- `cleaning_rules_version`: Semver of the cleaning pipeline
- `split_seed`: Random seed used for train/val/test split
- `dataset_hash`: SHA-256 hash (first 16 chars) of cleaned data
- `input_file`: Path to the raw input
- `stats`: Full breakdown of records removed per rule

## Limitations

- **Synthetic**: Text is generated, not from real-world corpora.
- **English only**: No multilingual content.
- **Narrow domain**: Only covers ML/AI topics.
- **PII is fake**: Generated PII patterns are realistic but not real.
- **Small scale**: ~500 clean records; real pipelines need orders of magnitude more.

## Ethical Considerations

- No real PII is present in any stage of the pipeline.
- All "PII" is synthetically generated using pattern templates.
- The dataset is intended for educational and demonstration purposes only.
- The boilerplate text is fictional and does not represent real legal agreements.

## License

This dataset is generated code output and is released under the same license as the repository (Apache 2.0).
