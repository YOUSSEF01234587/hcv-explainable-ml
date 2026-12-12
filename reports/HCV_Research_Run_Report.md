# HCV Explainable Machine Learning — Run Report

**Generated (UTC):** 2026-12-11T14:09:03.429055+00:00

## Data sources
- UCI HCV Data, ID 571, DOI: 10.24432/C5D612.
- UCI HCV for Egyptian Patients, ID 503, DOI: 10.24432/C5989V.
- Optional CDC NHANES HEPC_L (2021–2023), used as a separate epidemiological extension only.

## Track A — UCI 571
- Records: 615
- Target classes: 5
- Selected candidate by hold-out macro-F1: SVM-RBF
- Accuracy=0.948; Balanced accuracy=0.826; Macro-F1=0.802; Weighted-F1=0.952; MCC=0.819
- Bootstrap 95% interval for macro-F1: [0.575, 0.949]

## Track B — Egyptian UCI 503
- Records: 1385
- Target classes: 4
- Primary predictors: baseline clinical variables; follow-up variables excluded.
- Selected candidate by hold-out macro-F1: KNN
- Accuracy=0.274; Balanced accuracy=0.273; Macro-F1=0.273; Weighted-F1=0.274; MCC=0.032
- Bootstrap 95% interval for macro-F1: [0.218, 0.325]
- Ordinal error summary: {'exact_stage_accuracy': 0.2743682310469314, 'within_one_stage': 0.6606498194945848, 'two_or_more_stage_error': 0.33935018050541516, 'mean_absolute_stage_error': 1.184115523465704, 'n_test': 277}

## Interpretation
These are retrospective benchmark results from public datasets. A random hold-out split is not external validation. Minority-class performance, confidence intervals, and dataset limitations must be considered before drawing conclusions. The models are not intended for clinical diagnosis or treatment decisions.

## Saved outputs
See `figures/`, `tables/`, `models/`, `predictions/`, `data/`, and `logs/` under the project directory.
