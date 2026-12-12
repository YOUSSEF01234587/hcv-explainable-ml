# Explainable Machine Learning for Hepatitis C Classification and Liver Fibrosis Severity Assessment

A comparative study using two public UCI datasets and a separate CDC NHANES extension.
Course project: Machine Learning Research Project, Faculty of Artificial Intelligence, Delta University for Science and Technology.

> **Research prototype only.** Nothing in this repository is suitable for clinical diagnosis, staging, triage, or treatment decisions.

## Study design

| | Track A | Track B |
|---|---|---|
| Dataset | UCI HCV Data (ID 571) | UCI HCV for Egyptian Patients (ID 503) |
| Records | 615 | 1,385 |
| Target | 5 diagnostic categories | 4 baseline histological stages |
| Selected hold-out model | SVM-RBF | KNN |
| Hold-out Macro-F1 | 0.802 | 0.273 |
| MCC | 0.819 | 0.032 |

The two datasets are analysed independently and are never pooled. The CDC NHANES 2021-2023 HEPC_L file was only inspected and is not used for training or validation.

## Repository contents

| Path | Description |
|---|---|
| `HCV_Explainable_Machine_Learning_Research.ipynb` | Full analysis notebook (run in Google Colab) |
| `figures/` | Plots used in the manuscript (300 dpi PNG) |
| `tables/` | Result tables (cross-validation, hold-out, ordinal errors, permutation importance) |
| `predictions/` | Hold-out predictions for each track |
| `models/` | Fitted model artifacts (joblib) and model selection summary |
| `logs/` | Environment information of the run |
| `reports/` | Generated run report |
| `data/` | Feature and target tables retrieved from UCI, plus the NHANES HEPC_L file |
| `requirements.txt` | Python dependencies |

## How to reproduce

1. Open the notebook in Google Colab (or a local Jupyter environment).
2. Install the dependencies: `pip install -r requirements.txt`
3. Run all cells. The UCI datasets are downloaded automatically with `ucimlrepo` (IDs 571 and 503).
4. The random seed is fixed at 42.

The numbers reported in the manuscript come from the Google Colab run recorded in the notebook (Python 3.13, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1; run timestamp 11 December 2026, 14:09 UTC). Different library versions may produce slightly different values.

## Data sources

- Lichtinghagen, R., Klawonn, F., & Hoffmann, G. (2020). HCV data [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5D612
- Kamal, S., ElEleimy, M., Hegazy, D., & Nasr, M. (2017). Hepatitis C Virus (HCV) for Egyptian patients [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5989V
- CDC/NCHS. NHANES August 2021-August 2023, Hepatitis C (HEPC_L). https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2021/DataFiles/HEPC_L.htm

Both UCI datasets are distributed under CC BY 4.0.

## Author

Youssef Mohamed Elsayed Talaat, Department of Artificial Intelligence, Faculty of Artificial Intelligence, Delta University for Science and Technology.

## License

Code is released under the MIT License (see `LICENSE`). The datasets keep their original CC BY 4.0 licenses.
