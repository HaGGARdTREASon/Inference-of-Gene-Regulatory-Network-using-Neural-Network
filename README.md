# Inference of Gene Regulatory Network using Neural Network

A reproducible study of gene-regulatory-network (GRN) inference on the DREAM3 *in silico*
benchmarks, combining dynamical evidence ensembles, metaheuristic fusion (PSO, GWO, DE, SA), and
residual LSTM forecasting.

**Main deliverable:** [`data/GRN_Reconstruction_LSTM_RNN_v2.ipynb`](data/GRN_Reconstruction_LSTM_RNN_v2.ipynb)
- 24 cells (11 code), executed end-to-end, all outputs saved.

---

## Overview

The project asks a direct question: **can a neural network recover the true regulatory network from
expression time series?** The experiments give a two-part answer:

- **As an edge detector, no.** The LSTM's internal skip matrix and permutation-importance matrix are
  close to chance as network estimates (mean AUROC 0.50-0.52 and 0.43-0.51 across sizes).
- **As a forecaster, yes.** A residual LSTM with a linear skip connection predicts the next state
  with R² >= 0.997 at every size, and a validation-selected blend gives the best multi-step rollout.

The pipeline therefore separates the two tasks:

1. **Structure** is inferred from seven unsupervised dynamical evidence matrices per network,
   row-normalised per target, combined by equal-weight consensus or by metaheuristic fusion learned
   under leave-one-network-out (LONO) validation.
2. **Dynamics** are modelled by the residual LSTM and compared against persistence and a linear
   dynamical baseline at one-step and 20-step rollout horizons.

All 15 networks are evaluated separately (Size 10 / 50 / 100 x Ecoli1/2, Yeast1/2/3), so dataset
differences stay visible instead of being averaged away.

---

## Highlights

- **Dataset-specific results.** Consensus AUROC spans **0.483** (Size10 Yeast1) to **0.818**
  (Size100 Ecoli1); size means are **0.621 / 0.694 / 0.709**.
- **Metaheuristics help where data support them.** Learned fusion improves mean AUROC at Size50
  (0.694 -> 0.707) and Size100 (0.709 -> 0.722), but slightly overfits Size10 (0.621 -> 0.609),
  where gold standards have only 10-25 edges. This is reported as-is, not hidden.
- **Gold-standard metrics, not only MSE.** AUROC, AUPRC, AUPRC lift, F1@K, and signed-edge accuracy
  are reported per network.
- **Leakage-controlled forecasting.** Whole trajectories are split into train/validation/test; test
  trajectories are never used for fitting, early stopping, or calibration.
- **Honest negative result.** The LSTM structure diagnostic is part of the notebook, not an
  afterthought: it shows why recurrent weights are not used for edge ranking.

---

## Results

### Per-network consensus metrics

Equal-weight consensus of the seven core evidence sources; scores are global rankings after
per-target row normalisation.

| Size | Network | Gold edges | AUROC | AUPRC | F1@K | Sign acc. |
|---:|---|---:|---:|---:|---:|---:|
| 10 | Ecoli1 | 11 | 0.687 | 0.263 | 0.182 | 0.545 |
| 10 | Ecoli2 | 15 | 0.502 | 0.202 | 0.133 | 0.867 |
| 10 | Yeast1 | 10 | 0.483 | 0.152 | 0.200 | 0.800 |
| 10 | Yeast2 | 25 | 0.717 | 0.450 | 0.480 | 0.760 |
| 10 | Yeast3 | 22 | 0.716 | 0.414 | 0.364 | 0.636 |
| 50 | Ecoli1 | 62 | 0.735 | 0.149 | 0.177 | 0.758 |
| 50 | Ecoli2 | 82 | 0.784 | 0.148 | 0.171 | 0.780 |
| 50 | Yeast1 | 77 | 0.655 | 0.150 | 0.221 | 0.701 |
| 50 | Yeast2 | 160 | 0.628 | 0.137 | 0.188 | 0.575 |
| 50 | Yeast3 | 173 | 0.670 | 0.222 | 0.283 | 0.740 |
| 100 | Ecoli1 | 125 | 0.818 | 0.142 | 0.176 | 0.816 |
| 100 | Ecoli2 | 119 | 0.776 | 0.223 | 0.269 | 0.739 |
| 100 | Yeast1 | 166 | 0.706 | 0.172 | 0.223 | 0.759 |
| 100 | Yeast2 | 389 | 0.637 | 0.137 | 0.167 | 0.663 |
| 100 | Yeast3 | 551 | 0.609 | 0.121 | 0.160 | 0.564 |

**Size means**

| Size | AUROC | AUPRC | AUPRC lift | F1@K | Sign acc. |
|---:|---:|---:|---:|---:|---:|
| 10 | 0.621 | 0.296 | 1.61 | 0.272 | 0.722 |
| 50 | 0.694 | 0.161 | 4.07 | 0.208 | 0.711 |
| 100 | 0.709 | 0.159 | 9.15 | 0.199 | 0.708 |

AUPRC falls with network size because edge prevalence falls; AUPRC lift (AUPRC / prevalence) rises
from 1.6x at Size10 to 9.2x at Size100 and is the fairer cross-size comparison.

### Metaheuristic fusion under LONO

For each size, one network is held out, the fusion rule is optimised on the other four networks,
and the frozen rule scores the held-out network. `meta_avg` averages the four learned predictions.

| Size | Equal | Best single | PSO | GWO | DE | SA | meta_avg |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | **0.621** | 0.574 | 0.611 | 0.594 | 0.594 | 0.613 | 0.609 |
| 50 | 0.694 | 0.676 | 0.708 | 0.707 | 0.706 | 0.702 | **0.707** |
| 100 | 0.709 | 0.702 | 0.722 | **0.723** | 0.720 | 0.716 | 0.722 |

### Forecasting

One-step metrics are evaluated on held-out test trajectories. Rollout predicts 20 steps
autoregressively from the first test time point. `blend` mixes LSTM and linear rollout with a
coefficient selected on validation trajectories.

| Size | LSTM one-step R² | Persistence rollout R² | Linear rollout R² | LSTM rollout R² | Blend rollout R² | LSTM skip AUROC | Perm. importance AUROC |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 10 | 0.9968 | 0.0758 | 0.5761 | 0.0924 | 0.5765 | 0.523 | 0.435 |
| 50 | 0.9988 | -0.0505 | 0.5337 | 0.1767 | **0.5843** | 0.517 | 0.513 |
| 100 | 0.9993 | 0.0013 | 0.6163 | 0.4670 | **0.6754** | 0.503 | 0.486 |

Persistence and a one-step ridge are also near R² = 0.998, which is expected at dt = 10 on smooth
noiseless trajectories. The meaningful comparison is the rollout, where the LSTM alone drifts but
the validation-selected blend is consistently the strongest.

---

## Method

### 1. Data audit

Each cleaned dataset is loaded from `Data without noise/InSilicoSize{S}-{net}-nonoise-trajectories.tsv`
and checked for shape, gene order, time grid, and gold-standard consistency. Files are block TSVs
containing many trajectories; the loader converts them to `(trajectories, genes, time)` tensors.

| Size | Networks | Genes | Trajectories | Time points | Train/Val/Test | Gold edges |
|---:|---:|---:|---:|---:|---:|---:|
| 10 | 5 | 10 | 4 | 21 (0-200, dt=10) | 2/1/1 | 10-25 |
| 50 | 5 | 50 | 23 | 21 | 13/5/5 | 62-173 |
| 100 | 5 | 100 | 46 | 21 | 28/9/9 | 119-551 |

Gold standards are directed binary matrices with `W[target, source] = 1`; signed networks use
`source target +/-` and match the binary edge set exactly.

### 2. Evidence matrices

Eight candidate sources are computed per network:

| Source | What it captures |
|---|---|
| `ridge_delta` | one-step ridge regression of expression differences on current levels |
| `ridge_central` | ridge on central differences, less sensitive to single-step noise |
| `ridge_log` | ridge on log-expression differences, multiplicative dynamics |
| `partial` | partial correlation, direct association after conditioning on other genes |
| `et_delta` | ExtraTrees importance for predicting expression differences |
| `et_levels` | ExtraTrees importance on expression levels (steady-state structure) |
| `lag_corr` | lagged correlation, temporal precedence |
| `protein` | protein -> mRNA evidence, optional eighth source for learned fusion |

Each matrix is **row-normalised per target** before global ranking, so targets with different
dynamic ranges contribute fairly to AUROC/AUPRC.

### 3. Consensus and metaheuristic fusion

The learned rule is a non-negative weighted power mean:

$$
S_{ij} = \sum_{m=1}^{M} w_m \, E^{(m)}_{ij}^{\,p_m},
\qquad w_m \ge 0, \quad \sum_m w_m = 1, \quad p_m \in [0.25, 4].
$$

Weights and exponents are optimised by four metaheuristics with different search behaviour
(PSO: population + velocity; GWO: leadership hierarchy; DE: mutation + crossover; SA:
single-solution stochastic search) under LONO evaluation. A mild regulariser pulls weights toward
equal and exponents toward 1, because small gold standards cannot support very flexible rules.
Comparators are equal weights, the best single source chosen on training networks, and `meta_avg`.

### 4. Signed edges

Edge signs are inferred separately with a signed one-step ridge on expression differences. Sign
accuracy is reported only on true edges and ranges from 0.545 to 0.867 per network
(0.722 / 0.711 / 0.708 by size).

### 5. Residual LSTM forecasting

The model is a linear skip plus an LSTM correction:

$$
\hat{x}_{t+1} = W_{\text{skip}} x_t + \text{LSTM}(x_t).
$$

It is trained on train trajectories, early-stopped on validation trajectories, and evaluated on
test trajectories only. Baselines are persistence and a one-step linear dynamical model.

### 6. LSTM structure diagnostic

The LSTM skip matrix and a permutation-importance matrix are scored against the gold standard as
if they were network estimates. Both are near chance on average, which is the empirical reason the
pipeline does not read structure off recurrent weights.

---

## Protocol and leakage control

- **Whole-trajectory splits.** Trajectories, not time points, are split into train/validation/test.
- **Structure evidence is label-free.** It uses all trajectories of a network but never gold-standard
  labels. This is **transductive** with respect to the trajectory split and is stated explicitly;
  an inductive train/validation-only variant is noisier, especially at Size10.
- **Fusion is supervised only by other networks.** LONO means held-out gold edges never influence
  the weights that score them.
- **Forecasting is strictly inductive.** Test trajectories are used for reporting only.
- **Sign inference** uses the same label-free trajectory set as structure evidence.

---

## Repository layout

```text
.
|-- data/
|   |-- GRN_Reconstruction_LSTM_RNN_v2.ipynb    # main deliverable (executed)
|   |-- GRN_Reconstruction_LSTM_RNN.ipynb       # previous version (reference only)
|   |-- Size10_cleaned/Size10/                  # 5 networks, gold standards, signed edges
|   |-- Size50_cleaned/Size50/
|   `-- Size100_cleaned/Size100/
|-- scripts/
|   `-- build_grn_v2_notebook.py                # source of truth for the notebook cells
|-- src/
|   |-- data.py                                 # dataset loading and splits
|   |-- metrics.py                              # AUROC/AUPRC/F1/R2/MSE
|   |-- lstm_sa.py                              # reference mask-aware encoders and metaheuristics
|   |-- baselines.py                            # persistence / linear baselines
|   `-- pipeline.py                             # PipelineConfig and run_one protocol
|-- outputs/
|   `-- grn_v2/                                 # metrics, figures, fusion configs, evidence cache
|-- requirements.txt
`-- README.md
```

MATLAB files (`BSA.m`, `calc_Error.m`) and the PDFs/DOCX files are reference material only; the
pipeline is pure Python.

The notebook is generated from `scripts/build_grn_v2_notebook.py`. Edit the generator, not the
`.ipynb`, when changing code, so the notebook stays reproducible.

---

## Getting started

### Requirements

```bash
python -m pip install -r requirements.txt
```

Tested with Python 3.12, PyTorch 2.15 (CPU), NumPy 2.5, pandas 3.1, scikit-learn 1.3+,
matplotlib 3.8+. No GPU is required.

### Run the notebook

```bash
jupyter lab "data/GRN_Reconstruction_LSTM_RNN_v2.ipynb"
```

Or execute it headlessly:

```python
import nbformat
from nbclient import NotebookClient

path = "data/GRN_Reconstruction_LSTM_RNN_v2.ipynb"
nb = nbformat.read(path, as_version=4)
NotebookClient(
    nb,
    timeout=3600,
    kernel_name="python3",
    resources={"metadata": {"path": "."}},
).execute()
nbformat.write(nb, path)
```

Expected runtime is about **10 minutes on CPU**. The evidence step dominates and is cached in
`outputs/grn_v2/evidence_cache_alltraj.pkl`; delete that file to force a rebuild.

### Regenerate the notebook

```bash
python scripts/build_grn_v2_notebook.py
```

This rewrites `data/GRN_Reconstruction_LSTM_RNN_v2.ipynb` from the generator. Re-execute it to
refresh outputs and artifacts.

---

## Outputs

Everything is written to `outputs/grn_v2/`:

| File | Contents |
|---|---|
| `audit.csv` | shapes, gene counts, time grid, split sizes, gold-edge counts per network |
| `source_auroc.csv` | AUROC of every evidence source on every network |
| `consensus_metrics.csv` | equal-weight consensus AUROC/AUPRC/lift/F1/sign per network |
| `fusion_lono_metrics.csv` | LONO scores for equal, best-single, PSO, GWO, DE, SA, meta_avg |
| `fusion_configs.json` | learned weights/exponents for every size, fold, and optimiser |
| `sign_metrics.csv` | signed-edge accuracy |
| `lstm_forecast_metrics.csv` | one-step and rollout MSE/R², baselines, blend coefficient |
| `final_metrics.csv` | combined per-network table used by the summary cell |
| `results_summary.json` | size-level headline numbers |
| `fig01_data_overview.png` | dataset sizes, densities, trajectory counts |
| `fig02_source_auroc.png` | per-source AUROC by size |
| `fig03_consensus_metrics.png` | per-network consensus metrics |
| `fig04_fusion_lono.png` | equal vs learned fusion under LONO |
| `fig05_lstm_forecast.png` | one-step vs rollout R² |
| `fig06_lstm_structure.png` | LSTM skip/permutation AUROC vs evidence-based structure |
| `evidence_cache_alltraj.pkl` | cached evidence tensors for all 15 networks |

---

## Limitations

- **Noiseless simulations.** All results are on DREAM3 *in silico* data without noise; noise
  robustness is a separate experiment.
- **Correlational structure.** High AUROC does not prove causal direction. The signed ridge gives
  signs, not interventions.
- **Transductive structure step.** Evidence uses all trajectories of a network (but no gold
  labels). This is a deliberate accuracy/inductiveness trade-off.
- **Small gold standards at Size10.** With 10-25 edges, fusion weights overfit; equal weights are
  the stronger choice there.
- **Rollout drift.** The LSTM alone degrades over 20 autoregressive steps; the blend is the
  practical forecaster, and persistence remains a strong baseline on smooth trajectories.

---

## References

- Prill RJ, Marbach D, Saez-Rodriguez J, Sorger PK, Alexopoulos LG, Xue X, Clarke ND,
  Altan-Bonnet G, Stolovitzky G. *Towards a rigorous assessment of systems biology models: the
  DREAM3 challenges.* PLoS ONE 5(2): e9202, 2010.
- Marbach D, Prill RJ, Schaffter T, Mattiussi C, Floreano D, Stolovitzky G. *Revealing strengths
  and weaknesses of methods for gene network inference.* PNAS 107(14): 6286-6291, 2010.
- Marbach D, Costello JC, Kuffner R, et al. *Wisdom of crowds for robust gene network inference.*
  Nature Methods 9(8): 796-804, 2012.
