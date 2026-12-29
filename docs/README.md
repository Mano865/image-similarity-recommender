# Running Image classification and similarity search

[Project overview](../README.md) · [Source notebook](../notebooks/image_similarity_recommender.ipynb) · [Evaluation guide](evaluation.md)

## Environment

Start in the repository root with a fresh Python environment. Python 3.11 is a suggested starting point. The [dependency list](../requirements.txt) comes from the imports and is not a tested lockfile.

```sh
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# On macOS or Linux use: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
python -m jupyter lab notebooks/image_similarity_recommender.ipynb
```

Choose the kernel for that environment. Run `import os, sys; print(sys.executable, os.getcwd())` to check the interpreter and working directory. Relative paths below assume the kernel starts in `notebooks/`. Skip inline installers for packages already installed.

## Input contract

Read the train Parquet shards from [the image dataset](https://huggingface.co/datasets/blackhole-boys/recomendation-system-dataset-v1). Dask requests 40,000 rows with head. Check the actual count because the first partition may contain fewer.

## Notebook map

Cell positions count from 1 and include Markdown. Use the symbol names to navigate after inserting cells.

| Cell | Functions and classes |
| ---: | --- |
| 4 | `ImageDataset` |
| 6 | `CNN_Classifier` |
| 10 | `train_one_epoch` |
| 12 | `evaluate` |
| 16 | `get_embeddings`, `CNN_Classifier` |
| 18 | `recommend` |

## Execution

The first CNN learns class labels. A second definition exposes `forward_features` and copies the trained state dictionary. The recommendation function compares the query vector against the validation embedding matrix.

Execute the two CNN definitions in order. After building embeddings, try `recommend(0, k=5)` with at least six validation images. Match neighbors to the validation subset using the recorded indices.

```mermaid
flowchart TD
    N0["Record the validation indices"]
    N0 --> N1["Verify weight transfer"]
    N1 --> N2["Inspect five neighbors per query"]
    N2 --> N3["Calculate same-class precision at five"]
    classDef result fill:#123648,color:#e6f7ff,stroke:#39d0c3
    class N3 result
```

## Troubleshooting

If the kernel cannot import a dependency, compare its interpreter with `python -m pip --version` in the activated shell. If memory is limited, try a small representative subset first and record any changes to the run configuration. Restart the kernel before a full comparison.

## Project history

[Earlier project notes](https://github.com/Mano865/image-similarity-recommender/tree/8c93085cbee38ef8ee9accf6036165bec12ba545) preserve the initial write-up and historical output. Use the current notebook for file paths and methodology.
