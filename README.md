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

## The 13 EEG feature representations

Each notebook computes one representation from 19 channels for every segment length. Pair-based features use 8 homologous pairs: Fp1–Fp2, F3–F4, F7–F8, T3–T4, C3–C4, T5–T6, P3–P4, O1–O2. Fourteen bands are used: delta 1–4, theta1 4–6, theta2 6–7.5, alpha1 7.5–9.5, alpha2 9.5–11, alpha3 11–13, beta1 13–20, beta2 20–35, gammaLOW 35–50 and gammaHIGH 50–100 Hz, plus the broad bands theta 4–7.5, alpha 7.5–13, beta 13–35 and gamma 35–100 Hz.

| # | Representation | What it measures | Parameters | Features |
|---|---|---|---|---|
| 1 | **FAA** – frontal alpha asymmetry | ln P(right) − ln P(left) of alpha power | 3 frontal pairs × 4 alpha bands; Hann periodogram | 12 |
| 2 | **AB/TB** – alpha/beta and theta/beta ratios | balance of slow and fast rhythms | 19 channels × 2 ratios; Hann periodogram | 38 |
| 3 | **AA** – absolute interhemispheric asymmetry | \|ln P(right) − ln P(left)\| | 8 pairs × 14 bands; Welch PSD | 112 |
| 4 | **RAI** – relative asymmetry index | (P(right) − P(left)) / (P(right) + P(left)), in [−1, 1] | 8 pairs × 4 alpha bands; Welch PSD | 32 |
| 5 | **FAI** – frequency asymmetry index | difference of spectral peak frequencies, right − left | 8 pairs × 14 bands; Welch PSD, 0.25-Hz grid | 112 |
| 6 | **Coh** – interhemispheric coherence | magnitude-squared coherence averaged over the band | 8 pairs × 14 bands; Welch, 1024-sample window | 112 |
| 7 | **SampEn** – sample entropy | signal irregularity | m = 2, r = 0.2·SD | 19 |
| 8 | **ApEn** – approximate entropy | signal regularity (self-matches included) | m = 2, r = 0.2·SD | 19 |
| 9 | **MSE** – multiscale entropy | SampEn of the coarse-grained signal at 20 time scales | τ = 1…20, m = 2, r = 0.2 | 380 |
| 10 | **HFD** – Higuchi fractal dimension | waveform complexity | k_max = 10; 1–40 Hz, z-scored | 19 |
| 11 | **PFD** – Petrosian fractal dimension | fast binarised complexity estimate | sign changes of the first difference | 19 |
| 12 | **DFA** – detrended fluctuation analysis | long-range temporal correlations (scaling exponent α) | windows from 4 samples to 0.1·N, step factor 1.2 | 19 |
| 13 | **LLE** – largest Lyapunov exponent | divergence of nearby trajectories (Rosenstein method) | embedding m = 8, 20 steps, RANSAC fit | 19 |

In total there are 912 features per participant for each segment length. SampEn, ApEn, MSE and LLE use k-d-tree neighbour search instead of full distance matrices. On single-piece segments they reproduce the reference libraries (entropy, EntropyHub, nolds) to within 10⁻¹² (relative difference).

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
