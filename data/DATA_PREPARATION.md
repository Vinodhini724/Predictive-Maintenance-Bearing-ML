# Data Preparation and Input Contract

## Stage 1 and Stage 2

Both stages consume the Paderborn squared-envelope Statistical Energy Spectrum (SES) feature table generated in the earlier preprocessing workflow.

Required integrated-pipeline files:
- `cell22_squared_envelope_features.csv`
- `metadata.csv`

The two tables must be row-aligned. `metadata.csv` must include `bearing_id`; the feature table must contain the exact 35 SES columns recorded in `stage1_model_config.json` and `STAGE2_FINAL_MODEL_METADATA.json`.

Stage 1 labels are `0 = Healthy`, `1 = Unhealthy`. Stage 2's selected 2A formulation uses `0 = Outer Race`, `1 = Inner Race`, `2 = Combined`.

## Stage 3

The Stage 3 frozen XJTU PCA models are applied in the integrated notebook to the supplied Paderborn extracted feature table:
- `paderborn_extracted_features.csv`
- reference distribution: `paderborn_bearing_summary.csv`

The feature table must contain `bearing_id` and the vibration feature columns expected by the frozen horizontal and vertical models. The integrated code maps the Paderborn `vibration_...` columns to each model's corresponding selected XJTU feature names.

The frozen experiment summary records 32,768 samples per window, a target sampling frequency of 25,600 Hz, and a 1.28-second window duration for the Paderborn extraction workflow.

## Dataset provenance and limits

The Stage 3 experiment summary records 9,216 XJTU-SY feature rows across 15 bearings and 7,677 extracted Paderborn windows across 32 bearings. One Paderborn source file failed extraction. The original raw datasets are not bundled in this documentation package; users must obtain them from their respective dataset sources and comply with dataset terms.

XJTU recording order is used as progress for HI trend evaluation, not RUL. Paderborn transfer is exploratory and should not be interpreted as a validated degradation label, failure probability, or RUL estimate.
