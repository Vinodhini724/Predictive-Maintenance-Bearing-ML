# Reproducibility Guide

## What is reproducible from this repository package?

The stage review notebooks reproduce tabular summaries and plots from the frozen result artifacts supplied with the project. The integrated notebook performs inference from saved estimators and precomputed feature tables.

## What is not reproduced here?

The original end-to-end training and preprocessing workflows are not reconstructed by the stage review notebooks. They do not rerun the LOBO training folds. The package contains frozen models, configuration/metadata, and selected result artifacts, but not all original raw data or the complete original training notebooks/scripts.

## Suggested execution order

1. Review Stage 1: `01_Stage1_Health_Detection_Review.ipynb`.
2. Review Stage 2: `02_Stage2_Fault_Classification_Review.ipynb`.
3. Review Stage 3: `03_Stage3_PCA_Health_Index_Review.ipynb`.
4. Review Stage 4: `04_Stage4_Maintenance_Decision_Review.ipynb`.
5. Configure data/model folders and run `05_Integrated_Bearing_Pipeline.ipynb`.

Run the stage review notebooks with the repository root as the working directory or retain the `../results/...` relative paths by launching Jupyter from `notebooks/`.

## Final pipeline inputs

The integrated notebook searches recursively in `/kaggle/input` and `/kaggle/working`. It expects the following exact filenames:

- `stage1_svm_pipeline.joblib`
- `stage1_model_config.json`
- `stage2_2A_multiclass_logistic_regression.pkl`
- `STAGE2_FINAL_MODEL_METADATA.json`
- `final_xjtu_health_index_models.joblib`
- `paderborn_bearing_summary.csv`
- `cell22_squared_envelope_features.csv`
- `metadata.csv`
- `paderborn_extracted_features.csv`

The optional `stage1_bearing_labels.csv` is used only for training-overlap reporting. The Stage 1/2 features CSV and metadata CSV must have matching row counts and row order.

## Validation interpretation

The reported stage-wise LOBO results must not be described as end-to-end cascade performance. The final inference notebook can demonstrate the cascade logic, but a separate end-to-end held-out evaluation is required to estimate full-system performance.
