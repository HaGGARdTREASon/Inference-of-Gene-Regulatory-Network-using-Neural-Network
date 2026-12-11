# Data

This folder contains the benchmark data for the GRN project.

```text
data/
├── raw/          original archives and extracted source files
├── processed/    train/validation/test splits + gold-standard networks
└── README.md     this file
```

## Quick start

```python
from src.data import load_network

net = load_network("DREAM4", 10, "insilico_size10_1")
X_train = net["train"]["X"]       # normalized, (3, 21, 10)
X_val = net["val"]["X"]           # (1, 21, 10)
X_test = net["test"]["X"]         # (1, 21, 10)
A = net["goldstandard"]["A"]      # (10, 10), A[target, regulator]
```

## What was prepared

| Dataset | Networks | Genes | Time points | Replicates | Gold standard |
|---|---:|---:|---:|---:|---|
| DREAM4 size 10 | 5 | 10 | 21 | 5 | Yes |
| DREAM4 size 100 | 5 | 100 | 21 | 10 | Yes |
| DREAM3 size 10 | 5 | 10 | 21 | 4 | Yes |
| DREAM3 size 50 | 5 | 50 | 21 | 23 | Yes |
| DREAM3 size 100 | 5 | 100 | 21 | 46 | Yes |
| IRMA (real yeast) | 1 | 5 | 24 | 2 | Yes |

Total: **26 network datasets**.

## Documentation

- **Processed data, splits, NPZ keys, caveats:** [`processed/README.md`](processed/README.md)
- **Raw sources, URLs, checksums, licenses:** [`raw/SOURCES.md`](raw/SOURCES.md)
- **Machine-readable index:** [`processed/index.csv`](processed/index.csv)

## Rebuild and verify

```bash
python scripts/prepare_datasets.py
python scripts/verify_datasets.py
```

## Conventions

- `A[target, regulator] = 1`; `edges` columns are `[source, target]`.
- `X_norm` is z-scored per gene using the training split only.
- Test data is never used for normalization, early stopping, threshold selection, or SA fitness.
