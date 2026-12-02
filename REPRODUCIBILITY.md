# Reproducibility and Validation Status

## Current status

The repository contains separate Stage 1–3 experiment notebooks, frozen model artifacts, and an integrated four-stage inference notebook. The latest integrated notebook starts from raw Paderborn MATLAB recordings and does not depend on pre-extracted feature CSVs or a precomputed Paderborn Stage 3 summary CSV.

**End-to-end status: To be verified.** The latest integrated notebook has been checked for notebook structure and Python syntax, but it has not yet been executed end-to-end against the raw Paderborn dataset in a clean environment. Do not report this as an independently reproduced run until that test is completed.

## Reported experiment results

| Experiment | Reported result | Validation scope |
|---|---:|---|
| Stage 1 binary health classification | 27/32 = 84.38% | Bearing-level Leave-One-Bearing-Out benchmark |
| Stage 2 2A multiclass fault classification | 21/26 = 80.77% | 26 known unhealthy bearings |
| Stage 2 2B dominant fault | 25/26 = 96.15% | 26 known unhealthy bearings |
| Stage 2 2C multilabel exact match | 20/26 = 76.92% | 26 known unhealthy bearings |
| Stage 3 horizontal HI | Median Spearman = 0.88415 | XJTU-SY bearing-wise trend evaluation |
| Stage 3 vertical HI | Median Spearman = 0.88683 | XJTU-SY bearing-wise trend evaluation |

These values are reported experiment results, not a newly reproduced result from a fresh environment. Stage-wise scores must not be combined or presented as end-to-end cascade accuracy.

## Integrated notebook validation checklist

Complete this checklist after running from a clean Kaggle session:

- [ ] Attach one intended Paderborn raw MAT dataset.
- [ ] Attach `FINAL_BEARING_PIPELINE_MODELS.zip`.
- [ ] Confirm all six model/config files are discovered.
- [ ] Confirm exactly five selected bearing IDs are found.
- [ ] Review the number of extracted Stage 1/2 windows.
- [ ] Review the number of extracted Stage 3 windows.
- [ ] Review the number of bearings in the rebuilt Stage 3 reference cohort.
- [ ] Investigate every skipped or failed MAT recording.
- [ ] Confirm all expected output CSVs and the output ZIP are created.
- [ ] Record Python, NumPy, SciPy, pandas and scikit-learn versions.
- [ ] Compare outputs with the reported experiment results where the evaluation procedures are equivalent.

## Reproduction cautions

1. The integrated notebook's Stage 3 Paderborn reference cohort is rebuilt from every `.mat` file discovered recursively under `/kaggle/input`. Attaching duplicate or unrelated MAT datasets can change the reference distribution and percentiles.
2. The notebook excludes the known corrupted file `N15_M01_F10_KA08_2.mat` for bearing `KA08`.
3. Stage 1's final model was trained using Paderborn bearings represented in the dataset. Predictions on those same bearings are not independent unseen-bearing test performance.
4. Stage 3 Paderborn transfer is exploratory. The transferred HI is not a validated failure probability, damage percentage, alarm threshold, or RUL estimate.
5. Stage 4 reassessment intervals are predefined policy settings, not learned time-to-failure estimates.
