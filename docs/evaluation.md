# Evaluating Image classification and similarity search

[Setup](README.md) · [Implementation](../notebooks/image_similarity_recommender.ipynb)

## Interpretation

Classification accuracy measures label prediction. It cannot establish retrieval quality. Exclude the query itself and check for duplicate images before evaluating neighbors.

## Verification checklist

- Record the validation indices
- Verify weight transfer
- Inspect five neighbors per query
- Calculate same-class precision at five

## Run record

Keep a separate record for each experiment. Use the same split and preprocessing for any baseline comparison.

| Evidence | What to save |
| --- | --- |
| Source | Git revision, data revision and row or file counts |
| Environment | Python version, accelerator and output of `python -m pip freeze` |
| Protocol | Seed, split membership, transformations, settings and selection rule |
| Result | Metric definition, sample count, aggregate and failure cases |
| Reuse | Model and preprocessing artifacts from the same run |

Stored notebook output is historical. A new run must establish its own results.
