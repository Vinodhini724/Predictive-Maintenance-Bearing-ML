# Model Inventory

| Stage | Artifact | Role | Key metadata |
|---|---|---|---|
| 1 | `stage1_svm_pipeline.joblib` | Healthy/unhealthy screening | Median imputation, StandardScaler, RBF SVC; 35 SES features |
| 2A | `stage2_2A_multiclass_logistic_regression.pkl` | Outer / Inner / Combined classification | Selected integrated model; 35 SES features |
| 2B | `stage2_2B_dominant_logistic_regression.pkl` | Dominant-fault comparison | Alternative formulation |
| 2B | `stage2_2B_dominant_svm.pkl` | Dominant-fault comparison | Alternative formulation |
| 2C | `stage2_2C_multilabel_logistic_regression.pkl` | Outer + Inner multilabel comparison | Alternative formulation |
| 2C | `stage2_2C_multilabel_svm.pkl` | Outer + Inner multilabel comparison | Alternative formulation |
| 3 | `final_xjtu_health_index_models.joblib` | Horizontal and vertical PCA HI models | Separate axis-specific frozen models |
| 4 | No trained model | Rule-based maintenance decision support | Uses Stage 1/2/3 outputs and fixed reassessment policy |

## Validation facts recorded in the artifacts

- Stage 1: 27/32 LOBO bearings correctly classified (84.375%).
- Stage 2 2A: 21/26 bearing accuracy (80.7692%); 2B Logistic Regression: 25/26 (96.1538%); 2C Logistic Regression exact-match: 20/26 (76.9231%). These are different target formulations and should not be treated as directly interchangeable tasks.
- Stage 3 PCA LOBO median Spearman: horizontal 0.88415; vertical 0.88683, each across 15 XJTU bearings.

Stage 4 intervals (720, 336, 168 and 24 operating hours) are fixed policy values, not model outputs.
