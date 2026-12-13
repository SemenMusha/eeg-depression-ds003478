# eeg-depression-ds003478
EEG features and classification for depression (OpenNeuro ds003478)
# Leakage-free ML pipeline for resting-state EEG classification (OpenNeuro ds003478)

Code for the paper:

> Mushta, S., & Popov, A. (2026). A Leakage-Free Machine Learning Pipeline for Resting-State EEG Classification: Comparison of Feature Representations and Graph Neural Networks on Depressive States Related to Emotional Burnout. *Electronics and Information Technologies*, 36.

## Dataset

OpenNeuro **ds003478** «EEG: Depression rest», version 1.1.0:
https://openneuro.org/datasets/ds003478 · https://doi.org/10.18112/openneuro.ds003478.v1.1.0

Only the resting-state run (`run-01`) is used, and within it only the eyes-closed blocks. 19 channels of the 10–20 system are taken; in the dataset's 10–10 names, T3/T4/T5/T6 are T7/T8/P7/P8.

## Class labels (Beck Depression Inventory, BDI)

| Label | BDI | Used in classification |
|---|---|---|
| 0 | 0–6 (minimal symptoms) | yes |
| 1 | ≥ 20 (moderate to severe symptoms) | yes |
| 2 | 13–19 (mild symptoms) | no |

## How to run

1. Download ds003478 from OpenNeuro.
2. Run the 13 feature notebooks (FAA, AB/TB, AA, RAI, FAI, Coh, SampEn, ApEn, MSE, HFD, PFD, DFA, LLE), in any order. Each one writes four feature tables, one per segment length (10, 30, 50 and 90 s): `{T}_triple_{FEATURE}_feature_table_depression_BDI.xlsx`. That makes 52 tables in total.
3. Run `Classification_Depression_BDI.ipynb`. It finds the 52 tables (`FEATURE_ROOTS`) and runs nested cross-validation (5 folds × 5 repeats outside, 3 folds inside) for 7 models: Majority, LogReg, SVM_RBF, RF, GB, MLP and GCN (the MLP and GCN are written in NumPy). It then runs the permutation test, the Mann–Whitney/FDR tests, the permutation importance and the corrected resampled t-test. Results are cached per table, and all random seeds are fixed (`SEED = 42`).

**Important:** the first cell of every notebook contains local Windows paths (`D:\...`). Replace them with your own paths: the folder with the dataset in the feature notebooks, and `FEATURE_ROOTS` / `OUT_DIR` in the classification notebook.

## Requirements

Python 3.10+ with:

    numpy  scipy  pandas  matplotlib  openpyxl  scikit-learn

Install them with:

    pip install numpy scipy pandas matplotlib openpyxl scikit-learn

TensorFlow and PyTorch are not needed.
