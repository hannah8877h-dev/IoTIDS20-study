# Lightweight ML Intrusion Detection on IoTID20 — Audited & Reproducible Results

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-3.12.10-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.9.1-F7931E">
  <img alt="XGBoost" src="https://img.shields.io/badge/XGBoost-3.4.1-red">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-2.15.0_CPU-EE4C2C?logo=pytorch&logoColor=white">
  <img alt="Audit" src="https://img.shields.io/badge/consistency_audit-PASS-brightgreen">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-green">
</p>

**English** | [**فارسی**](README.fa.md)

> One notebook, one audited run, one source of truth. Every number and every figure in this
> repository comes from a **single fully executed run** of `IoTID20_Results_Run_seedfix.ipynb`
> on the real [IoTID20](https://ieee-dataport.org/open-access/iot-network-intrusion-dataset)
> dataset (625,783 flows × 86 columns) — and each model's MCC is recomputed from its own
> confusion matrix as an internal consistency check (`consistency_audit: PASS`, see
> [`RUN_INFO.txt`](RUN_INFO.txt)).

Three lightweight models are compared under an identical, leak-free protocol:
**Logistic Regression** (linear reference), **XGBoost** (gradient-boosted trees) and a
**small feed-forward neural network** (128–64, PyTorch CPU). The notebook's narrative and
comments are in **Persian**; all code identifiers and outputs are in English.

---

## TL;DR

| Question | Answer |
|---|---|
| Dataset | IoTID20 — 625,783 flows × 86 columns; 4 attack families + Normal |
| Models | Logistic Regression · XGBoost · small FFNN |
| Best model | XGBoost — **MCC 0.9623** (baseline run, seed 42, n_test = 115,487) |
| Seed stability | XGB **0.9644 ± 0.0012** over 10 re-splits (leak-free per-split preprocessing) |
| Temporal split 70/30 | XGB 0.9686, NN 0.9628 — no collapse (majority-class MCC = 0) |
| Data audit | **26.18% exact duplicates**, family-dependent (32.3% Mirai → ≈0% DoS); **zero** label conflicts |
| Efficiency | NN: 70 KB, 75 µs/flow (p50), ≈5.5M flows/s on CPU |
| Cost tuning | Validation-only threshold cuts alert cost by up to **94.5%** (LR) |

---

## Why this repository exists

Published IDS accuracies are often optimistic because quality problems in the data, label
leakage, and fragile evaluation protocols go unreported. This project treats **data auditing,
leakage control and a single source of truth** as first-class deliverables:

1. **Three-method data audit** — (A) a bit-exact SHA-1 record hash whose serialization mirrors
   pandas equality semantics, (B) an independent duplicate count that must agree with A, and
   (C) a near-duplicate scan at three tolerance levels (τ ∈ {0, 10⁻⁶, 0.01}) with label-conflict
   detection. All three agree: **163,840 exact duplicates (26.18%)**, **zero** label-conflicting
   duplicates, **zero** missing labels.
2. **Leakage control by design** — label columns (`Label`, `Cat`, `Sub_Cat`) are targets only;
   5 identifier columns (`Flow_ID`, `Src_IP`, `Dst_IP`, `Src_Port`, `Timestamp`) and 11
   zero-variance columns are dropped, leaving **68 legitimate flow features**. In the
   multi-seed study every re-split refits its own scaler / median imputer — no statistic
   crosses splits.
3. **Generalization battery** — 10 random re-splits, exact McNemar tests, bootstrap CIs,
   a chronological 70/30 split, Gaussian noise stress (σ ≤ 0.3), FGSM/PGD probes, and a
   cost-sensitive threshold tuned **only on validation**.
4. **Single source of truth** — `results/results_summary.json` (mirrored by 12 CSVs and
   12 figures) is written by the notebook itself; the internal consistency audit recomputes
   every MCC from its confusion matrix.

### Duplicate rate is family-dependent (method A)

| Family | Duplicates | Flows | Rate | Unique |
|---|---:|---:|---:|---:|
| Mirai | 134,328 | 415,677 | 32.32% | 281,349 |
| MITM ARP Spoofing | 9,515 | 35,377 | 26.90% | 25,862 |
| Scan | 18,521 | 75,265 | 24.61% | 56,744 |
| Normal | 1,475 | 40,073 | 3.68% | 38,598 |
| DoS | 1 | 59,391 | ≈0.00% | 59,390 |
| **Total** | **163,840** | **625,783** | **26.18%** | **461,943** |

---

## Repository layout

```
IoTID20-IDS-Evaluation/
├── IoTID20_Results_Run_seedfix.ipynb   # the full pipeline (Persian narrative, 55 cells)
├── RUN_INFO.txt                        # exact environment of the reference run
├── requirements.txt                    # pinned dependencies
├── data/                               # put the official IoTID20 CSVs here (not included)
│   └── README.md
├── figures/                            # 12 figures produced by the run
├── results/                            # 12 CSV tables + results_summary.json (SSOT)
├── CITATION.cff
├── LICENSE
└── README.md / README.fa.md
```

---

## Getting started

**1. Get the dataset** — IoTID20 is distributed via
[IEEE DataPort](https://ieee-dataport.org/open-access/iot-network-intrusion-dataset)
(free account required). The archive expands to CSV flow files; **the data is not
redistributed in this repository**.

**2. Place the data** — either create a `data/` folder next to the notebook and put the CSVs
there, or point the environment variable `IOTID20_PATH` to the folder that contains them.

**3. Install dependencies**

```bash
pip install -r requirements.txt        # pinned to the reference-run versions
pip install jupyterlab                 # runtime
```

**4. Run** — open the notebook with Jupyter/VS Code and execute all cells. The notebook
recreates `results/` and `figures/` in place, so a re-run reproduces (or overwrites) the
committed artifacts with the same protocol. A **demo mode** synthesizes a small IoTID20-like
dataset so the full pipeline can be smoke-tested without the real data (see Section 0 of
the notebook).

---

## Experimental protocol

| Setting | Value |
|---|---|
| Master seed / re-split seeds | 42 / 0–9 |
| Random split (stratified) | 60 / 15 / 25 (train 277,165 · val 69,291 · test 115,487) |
| Temporal split | first 70% train → last 30% test (all 5 families present in test) |
| XGBoost | 600 trees, depth 6, lr 0.1, subsample 0.9, colsample 0.9, hist, early stopping 50 |
| Neural network | 128–64, dropout 0.1, AdamW (lr 1e-3, wd 1e-4), batch 1024, ≤120 epochs, patience 15 |
| Logistic Regression | C = 1.0, lbfgs, class_weight = balanced |
| Noise stress | σ ∈ {0.05, 0.1, 0.2, 0.3} on standardized features (scenarios A & B) |
| Adversarial probe | FGSM & PGD (10 steps) on XGBoost, 2,000 attack + 60 background flows, ε ∈ {0.01, 0.05, 0.1, 0.2} |
| Cost model | C_FP = 1, C_FN = 10 (sensitivity grid C_FN ∈ {2, 5, 10, 20, 50}) |

---

## Results

### 1. Baseline — stratified 60/15/25, seed 42, n_test = 115,487

| Model | MCC | Balanced Acc | F1 | ROC-AUC | PR-AUC | Brier | TN | FP | FN | TP | Fit (s) | Size |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.6243 | 0.9139 | 0.9486 | 0.9721 | 0.9972 | 0.0658 | 8,867 | 782 | 9,648 | 96,190 | 12.0 | 1.4 KB |
| **XGBoost** | **0.9623** | **0.9837** | **0.9968** | **0.9976** | **0.9998** | 0.0055 | 9,370 | 279 | 392 | 105,446 | 14.3 | 1.6 MB |
| Neural Network | 0.9468 | 0.9734 | 0.9956 | 0.9943 | 0.9994 | 0.0088 | 9,178 | 471 | 470 | 105,368 | 31.4 | 70 KB |

Every MCC in this table was recomputed from the confusion matrix in the same row by the
notebook's consistency audit.

### 2. Stability — 10 random re-splits (leak-free per-split preprocessing)

| Model | MCC (mean ± std) | Bootstrap 95% CI (baseline run) |
|---|---|---|
| **XGBoost** | **0.9644 ± 0.0012** | [0.9595, 0.9652] |
| Neural Network | 0.9540 ± 0.0075 | [0.9436, 0.9502] |
| Logistic Regression | 0.6244 ± 0.0035 | [0.6185, 0.6304] |

Ranking never flips. Exact McNemar on paired test predictions: XGB vs NN **p = 1.9×10⁻¹⁷**;
pairs involving LR **p ≈ 0**. Wilcoxon over the re-splits (p = 0.00195) is reported as a
*descriptive* stability indicator only — the re-splits share data and are not independent.

### 3. Noise robustness — MCC under Gaussian feature noise (scenario A; B nearly identical)

| σ | LR | XGBoost | NN |
|---:|---:|---:|---:|
| 0.00 | 0.6275 | 0.9629 | 0.9413 |
| 0.05 | 0.5092 | 0.3930 | **0.8496** |
| 0.10 | 0.3744 | 0.2235 | **0.6892** |
| 0.20 | 0.2383 | 0.1204 | **0.4902** |
| 0.30 | 0.1819 | 0.0847 | **0.3829** |

The neural network is the most noise-robust; XGBoost is the most brittle.

### 4. Temporal generalization — first 70% train → last 30% test

| Model | MCC | Note |
|---|---:|---|
| **XGBoost** | **0.9686** | no collapse |
| Neural Network | 0.9628 | no collapse |
| Logistic Regression | 0.6902 | no collapse |
| Majority baseline | 0.0000 | predicting all-attack |

### 5. Adversarial sensitivity (XGBoost, feature space — read with care)

| ε | FGSM MCC | PGD MCC | FGSM TPR | PGD TPR |
|---:|---:|---:|---:|---:|
| 0.01 | 0.8536 | 0.8508 | 0.971 | 0.971 |
| 0.05 | 0.1204 | 0.0434 | 0.705 | 0.649 |
| 0.10 | −0.4745 | −0.5347 | 0.549 | 0.499 |
| 0.20 | −0.6400 | −0.6570 | 0.417 | 0.397 |

Clean subset: TPR 0.997, MCC 0.9500. This is a **sensitivity measurement in feature space**:
perturbed flows are not guaranteed to be network-valid, so these numbers must not be read as
proof of practical IDS compromise.

### 6. Cost-sensitive threshold — tuned on validation only, applied unchanged on test

| Model | τ* | Cost reduction | TPR after |
|---|---:|---:|---:|
| Logistic Regression | 0.0256 | **−94.5%** | 0.9997 |
| XGBoost | 0.0310 | −85.7% | 0.9998 |
| Neural Network | 0.0260 | −68.8% | 0.9999 |

(Sensitivity grid: LR 77.8% → 98.7%, XGB 56.9% → 93.3%, NN 30.3% → 92.1% for C_FN = 2 → 50.
The trade-off is explicit: optimized thresholds raise FPR.)

### 7. Operational efficiency (CPU, single machine)

| Model | Size | Latency p50 | Latency p95 | Throughput | Params | Tier |
|---|---:|---:|---:|---:|---:|---|
| Logistic Regression | 1.4 KB | 83.9 µs | 103.7 µs | ≈11.5M flows/s | 69 | Edge |
| Neural Network | 70 KB | **75.0 µs** | **95.2 µs** | ≈5.5M flows/s | 17,153 | Edge-Nano |
| XGBoost | 1.6 MB | 373.3 µs | 509.0 µs | ≈0.56M flows/s | — | Server |

### 8. Feature importance & top-k

`Dst_Port` (ΔMCC = 0.358) and `Flow_Duration` (ΔMCC = 0.247) dominate both permutation
importance and SHAP. The **top-5 features alone reach MCC 0.9607** — ≈99.8% of the full
model's MCC (0.9623). Top-5 SHAP (XGBoost): `Dst_Port`, `Flow_Duration`,
`Init_Bwd_Win_Byts`, `ACK_Flag_Cnt`, `Flow_Pkts/s`.

---

## Figures

| | |
|---|---|
| ![multi-seed](figures/fig_multi_seed.png) | ![confusion](figures/fig_confusion_single_run.png) |
| *Multi-seed stability (10 re-splits)* | *Confusion matrices, baseline run* |
| ![roc-pr](figures/fig_roc_pr_single_run.png) | ![dup](figures/fig_dup_rate_by_family.png) |
| *ROC & PR curves, baseline run* | *Duplicate rate by attack family* |
| ![noise](figures/fig_noise_3models.png) | ![temporal](figures/fig_temporal.png) |
| *Noise robustness, three models* | *Temporal split 70/30* |
| ![adv](figures/fig_adversarial_nn.png) | ![cost](figures/fig_cost_curve.png) |
| *FGSM/PGD sensitivity (feature space)* | *Cost-sensitive threshold* |
| ![eff](figures/fig_efficiency.png) | ![perm](figures/fig_perm_importance.png) |
| *Operational efficiency* | *Permutation importance* |
| ![topk](figures/fig_topk.png) | ![shap](figures/fig_shap_summary.png) |
| *Top-k features vs MCC* | *SHAP summary (XGBoost)* |

All figures live in [`figures/`](figures) at full resolution.

---

## Results inventory

| File | Content |
|---|---|
| `results/table2_baseline_single_run.csv` | baseline metrics + confusion counts (§1) |
| `results/table3_multi_seed.csv` | per-seed MCCs + mean/std (§2) |
| `results/table4_bootstrap_ci.csv` | bootstrap 95% CIs (§2) |
| `results/table5_per_family.csv` | XGBoost per-family precision/recall/F1 (attack families 0.992–1.000; `Normal` is the negative class, hence 0) |
| `results/table6_efficiency.csv` | size / latency / throughput (§7) |
| `results/adversarial_nn.csv` | FGSM/PGD grid incl. raw-unit ε mapping (§5) |
| `results/cost_threshold.csv` / `cost_sensitivity.csv` | τ* and the C_FN grid (§6) |
| `results/mcnemar.csv` / `wilcoxon.csv` | statistical tests (§2) |
| `results/noise_robustness.csv` | scenarios A & B (§3) |
| `results/temporal_split.csv` | chronological split incl. collapse diagnostics (§4) |
| `results/results_summary.json` | **single source of truth** — audit, splits, config, environment |

---

## Reproducibility statement

The reference run used **Python 3.12.10** with numpy 2.5.4, pandas 3.1.1, scipy 1.18.1,
scikit-learn 1.9.1, matplotlib 3.11.2, seaborn 0.13.2, xgboost 3.4.1,
torch 2.15.0 (CPU), shap 0.54.1, joblib 1.6.0, psutil 7.2.2 — pinned in
[`requirements.txt`](requirements.txt) and recorded in [`RUN_INFO.txt`](RUN_INFO.txt)
(`generated_at: 2026-11-22`, `consistency_audit: PASS`). All hyperparameters live in one
`CFG` dictionary at the top of the notebook; changing the protocol requires changing only
that dictionary.

## Citation

If this repository or the accompanying study helps your work, please cite it:

```bibtex
@misc{shabestani2026iotid20,
  title  = {Lightweight Machine Learning Models for IoT Intrusion Detection on IoTID20:
            Audited and Reproducible Results},
  author = {Shabestani, Hananeh},
  year   = {2026},
  note   = {GitHub repository with audited notebook, results and figures},
  url    = {https://github.com/hannah8877h-dev/IoTID20-IDS-Evaluation}
}
```

Machine-readable metadata: [`CITATION.cff`](CITATION.cff).

## License

Released under the [MIT License](LICENSE). The IoTID20 dataset itself is subject to the
terms of its distributor ([IEEE DataPort](https://ieee-dataport.org/open-access/iot-network-intrusion-dataset)).

## Author

**Hananeh Shabestani (حنانه شبستانی)** — Faculty of Electrical and Computer Engineering,
Hamedan, Iran.
