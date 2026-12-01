PADERBORN BEARING PREDICTIVE MAINTENANCE
=========================================

STAGE 1 — BINARY HEALTH CLASSIFICATION
=========================================

Purpose
-------
Classify a bearing as:

0 = Healthy
1 = Unhealthy

Unhealthy includes:
- Outer Race
- Inner Race
- Combined Fault

Model
-----
RBF Support Vector Machine (SVM)

Pipeline
--------
1. Median imputation
2. StandardScaler
3. RBF SVM

The complete preprocessing + model pipeline is stored in:

stage1_svm_pipeline.joblib

Features
--------
35 SES squared-envelope / order-domain features.

The exact feature order is stored in:

stage1_feature_list.json

Training data
-------------
Windows: 17913
Bearings: 32
Healthy windows: 3360
Unhealthy windows: 14553

Operating conditions
--------------------
['N09_M07_F10', 'N15_M01_F10', 'N15_M07_F04', 'N15_M07_F10']

Class balancing
---------------
None.

Important validation
--------------------
LOBO (Leave-One-Bearing-Out)

32 bearings were independently hidden.
Each hidden bearing was completely excluded from
training and model selection.

Reconstructed result:
27 / 32 bearings correctly classified

Bearing accuracy:
84.375%

Failure cases:
K002
K004
K005
KA22
KI05

These five bearings were retained as failure-analysis
cases rather than being used for additional tuning.

Important distinction
---------------------
The LOBO experiment consisted of 32 separate models.

The model saved here is the FINAL FULL-DATA STAGE 1 MODEL.
It is retrained using all available labeled windows after
the unseen-bearing validation benchmark was completed.

This model is intended to be the Stage 1 model used
before proceeding to Stage 2.

Files
-----
stage1_svm_pipeline.joblib
    Complete preprocessing + SVM pipeline.

stage1_feature_list.json
    Exact 35-feature order.

stage1_label_map.json
    Stage 1 label definitions.

stage1_model_config.json
    Model and preprocessing configuration.

stage1_dataset_summary.json
    Training dataset summary.

training_sanity_metrics.json
    Training-set sanity metrics.
    NOT a held-out performance estimate.

stage1_bearing_labels.csv
    Bearing-level Stage 1 labels.

stage1_lobo_benchmark.json
    LOBO benchmark summary.

lobo_failure_cases.csv
    Five LOBO failure cases.

LOBO CSV files
    Original validation results retained for reproducibility.