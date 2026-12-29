# Image classification and similarity search

Train a PyTorch CNN and retrieve visually similar validation images using cosine similarity between learned embeddings.

[Open the notebook](notebooks/image_similarity_recommender.ipynb) · [Setup and workflow](docs/README.md) · [Evaluation](docs/evaluation.md) · [License](LICENSE)

## How it works

The first CNN learns class labels. A second definition exposes `forward_features` and copies the trained state dictionary. The recommendation function compares the query vector against the validation embedding matrix.

```mermaid
flowchart TD
    N0["Image bytes"]
    N0 --> N1["Pillow and Torchvision transforms"]
    N1 --> N2["CNN training"]
    N2 --> N3["Transfer learned weights"]
    N3 --> N4["Validation embeddings"]
    N4 --> N5["Cosine ranking"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N5 result
```

## Start here

Read the train Parquet shards from [the image dataset](https://huggingface.co/datasets/blackhole-boys/recomendation-system-dataset-v1). Dask requests 40,000 rows with head. Check the actual count because the first partition may contain fewer.

From the repository root, follow the [environment instructions](docs/README.md) before running the notebook. Execute the two CNN definitions in order. After building embeddings, try `recommend(0, k=5)` with at least six validation images. Match neighbors to the validation subset using the recorded indices.

## Reading the results

Classification accuracy measures label prediction. It cannot establish retrieval quality. Exclude the query itself and check for duplicate images before evaluating neighbors.
