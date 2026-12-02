# Predictive Maintenance for Industrial Bearings Using Machine Learning

A four-stage bearing-monitoring workflow combining vibration-signal feature extraction, machine-learning classification, PCA-based Health Index (HI) assessment, and rule-based maintenance decision support.

**Repository:** https://github.com/Vinodhini724/Predictive-Maintenance-Bearing-ML

> **Current integrated inference notebook:** `notebooks/05_Integrated_Bearing_Pipeline.ipynb` (use the latest raw-data version supplied with this documentation update). It starts from raw Paderborn `.mat` recordings. It does not require pre-extracted Stage 1/2 or Stage 3 feature CSVs, and it does not retrain the frozen models.

## 1. Project workflow

1. **Stage 1 — Health screening:** a frozen RBF-SVM classifies vibration windows as Healthy or Unhealthy. Bearing-level status is derived from the window predictions.
2. **Stage 2 — Fault classification:** Stage-1-unhealthy windows are passed to the selected 2A Logistic Regression model, which predicts Outer Race, Inner Race, or Combined Fault.
3. **Stage 3 — Health Index assessment:** the healthy branch is evaluated using frozen PCA-based models trained on XJTU-SY features. The current integrated notebook extracts the required features from Paderborn raw vibration recordings and rebuilds the Paderborn reference distribution at runtime.
4. **Stage 4 — Maintenance decision support:** transparent rules combine the preceding outputs to provide fault-specific inspection guidance or a reassessment interval.

The reassessment intervals are predefined policy settings. They are **not** learned remaining-useful-life (RUL) predictions or time-to-failure estimates.

## 2. Repository structure

Keep the repository organised along these lines. Preserve any existing folders that already serve the same purpose; do not create duplicate copies of the same artifacts.

```text
Predictive-Maintenance-Bearing-ML/
├── README.md
├── requirements.txt
├── UPLOAD_NOTES.txt
├── REPRODUCIBILITY.md
├── notebooks/
│   ├── 01_Stage1_Training.ipynb
│   ├── 02_Stage2_Training.ipynb
│   ├── 03_Stage3_Health_Index.ipynb
│   └── 05_Integrated_Bearing_Pipeline.ipynb
├── models/
│   └── FINAL_BEARING_PIPELINE_MODELS.zip
├── docs/
│   ├── DATA_PREPARATION.md
│   ├── MODEL_INVENTORY.md
│   └── STAGE4_RULES.md
└── results/
    ├── stage1/
    ├── stage2/
    └── stage3/
```

The unified model ZIP contains the stage-specific model files and metadata. It is acceptable to keep it as one ZIP for the integrated notebook; do not also commit duplicate extracted copies unless there is a clear need. Raw Paderborn and XJTU-SY datasets should not be committed to this repository.

## 3. Required files for the integrated notebook

### Raw data

- The original Paderborn University bearing dataset, with its MATLAB `.mat` recordings.
- The notebook recursively searches for `.mat` files under `/kaggle/input`. Attach one intended Paderborn dataset input to the Kaggle notebook. Avoid attaching duplicate copies of the same dataset because every discovered `.mat` file is considered when rebuilding the Stage 3 reference cohort.

### Frozen model bundle

Attach `FINAL_BEARING_PIPELINE_MODELS.zip` as a separate Kaggle input. The archive must contain these exact paths and filenames:

| Archive path | Purpose |
|---|---|
| `stage1/stage1_svm_pipeline.joblib` | Frozen Stage 1 RBF-SVM pipeline |
| `stage1/stage1_model_config.json` | Stage 1 feature order and model configuration |
| `stage1/stage1_bearing_labels.csv` | Optional Stage 1 training-bearing overlap audit |
| `stage2/stage2_2A_multiclass_logistic_regression.pkl` | Selected Stage 2 2A Logistic Regression model |
| `stage2/STAGE2_FINAL_MODEL_METADATA.json` | Stage 2 feature order, target and training metadata |
| `stage3/final_xjtu_health_index_models.joblib` | Frozen horizontal and vertical PCA-HI models |

The notebook searches recursively for these filenames under `/kaggle/input` and `/kaggle/working`. Keep the filenames unchanged. The model ZIP is not a dataset and does not contain the raw Paderborn recordings.

**No longer required by the current integrated notebook:** `cell22_squared_envelope_features.csv`, `metadata.csv`, `paderborn_extracted_features.csv`, or `paderborn_bearing_summary.csv`. These were dependencies of earlier feature-table-based versions. The current notebook extracts features from raw MAT files and rebuilds the Stage 3 Paderborn reference distribution during execution.

## 4. Data and feature preparation

### Paderborn — Stages 1 and 2

- Original recordings are processed from raw MATLAB `.mat` files (nominal original sampling frequency: 64 kHz).
- The vibration and two phase-current channels are resampled from 64 kHz to 16 kHz using polyphase resampling (`scipy.signal.resample_poly`, ratio 1/4).
- Stage 1/2 feature windows are 16,000 samples (1 second) with an 8,000-sample stride (0.5 second; 50% overlap).
- The feature extractor computes the 35 SES/order-domain features expected by the frozen Stage 1 and Stage 2 model schemas. The signal processing includes a 500–7,500 Hz band-pass stage, Hilbert-envelope calculation, squared-envelope spectrum, and order-domain descriptors.
- The integrated notebook uses the saved Stage 1 and Stage 2 feature-column definitions and checks that their order matches.
- The known corrupted recording `N15_M01_F10_KA08_2.mat` for bearing `KA08` is excluded, consistent with the existing preprocessing workflow.

### Paderborn — Stage 3 transfer/reference

- The `vibration_1` channel is independently resampled from 64 kHz to 25.6 kHz (ratio 2/5).
- Features are calculated from 32,768-sample windows (1.28 seconds) with a 32,768-sample stride (non-overlapping windows).
- The notebook extracts the feature definitions required by the frozen horizontal and vertical HI models; no precomputed Stage 3 feature/HI CSV is loaded.
- The Stage 3 Paderborn reference distribution is rebuilt from **all discovered raw Paderborn MAT recordings**, not just the five selected bearings. Per-bearing median HI values form the reference distribution used for relative percentile comparisons.
- Keep the same intended Paderborn reference cohort between runs for comparable percentiles. Since discovery is recursive under `/kaggle/input`, do not attach duplicate or unrelated `.mat` datasets. Files that fail reference extraction are reported and skipped; check the printed reference-bearing count.

### XJTU-SY — Stage 3 model development

The frozen Stage 3 PCA-HI models were developed using XJTU-SY feature data. The Stage 3 training notebook requires the XJTU-SY feature input used in the experiment; it is not required by the integrated inference notebook when the frozen Stage 3 model bundle is supplied. See `docs/DATA_PREPARATION.md` for the training-data notes and known assumptions.

## 5. Run the integrated pipeline in Kaggle

1. Clone or download this repository, or upload `notebooks/05_Integrated_Bearing_Pipeline.ipynb` to Kaggle.
2. Attach the raw Paderborn dataset as a Kaggle input.
3. Attach `models/FINAL_BEARING_PIPELINE_MODELS.zip` as another Kaggle input.
4. Open the notebook and confirm the raw data is visible under `/kaggle/input`. The notebook auto-discovers the model files inside the attached ZIP. If auto-discovery fails, check that the ZIP is attached and that the archive paths listed above are intact.
5. Edit `BEARING_IDS_TO_RUN` near the top of the notebook. It must contain **exactly five distinct bearing IDs** present in the raw dataset. The values in the notebook are examples; replace them if those IDs are not available in your dataset.
6. Run the notebook cell from top to bottom.
7. Inspect the printed Stage 3 reference cohort size and all extraction warnings. Do not ignore missing files or skipped recordings.
8. Download the output ZIP from `/kaggle/working/final_integrated_pipeline_outputs.zip`.

### Main outputs

The output folder is `/kaggle/working/final_integrated_pipeline_output/`. It includes:

- `stage1_bearing_screening.csv`
- `stage1_window_predictions.csv`
- `stage2_bearing_faults.csv`
- `stage2_routed_window_predictions.csv`
- `stage3_healthy_bearing_condition_summary.csv`
- `stage3_healthy_bearing_window_HI.csv`
- `stage3_paderborn_reference_rebuilt.csv`
- `final_bearing_business_decisions.csv`
- `PIPELINE_README.txt`

The notebook also creates `/kaggle/working/final_integrated_pipeline_outputs.zip`.

## 6. Run the training/experiment notebooks

The Stage 1–3 notebooks are for model development and evaluation, not required for ordinary inference with the frozen model bundle.

- **Stage 1:** requires the raw Paderborn recordings and builds/evaluates the binary health classifier.
- **Stage 2:** requires the raw Paderborn recordings and performs the fault-classification experiments (2A, 2B and 2C); the integrated pipeline uses 2A.
- **Stage 3:** requires the XJTU-SY feature dataset for PCA-HI development and uses Paderborn for exploratory transfer analysis.

Run each training notebook independently from top to bottom in its documented environment. Do not assume that running the integrated inference notebook retrains or validates the models.

## 7. Reported evaluation results and interpretation

The reported stage-wise results are:

| Component | Reported result | Scope |
|---|---:|---|
| Stage 1 | 27/32 (84.38%) | Bearing-level LOBO benchmark |
| Stage 2 2A | 21/26 (80.77%) | Multiclass fault classification on known unhealthy bearings |
| Stage 2 2B | 25/26 (96.15%) | Dominant-fault formulation |
| Stage 2 2C | 20/26 (76.92%) exact match | Multilabel formulation |
| Stage 3 horizontal HI | Median Spearman 0.88415 | XJTU-SY bearing-wise trend evaluation |
| Stage 3 vertical HI | Median Spearman 0.88683 | XJTU-SY bearing-wise trend evaluation |

These are separate experiment results, not a single end-to-end cascade accuracy. Stage 2 was evaluated on 26 known unhealthy bearings. Stage 3 Paderborn transfer is exploratory and must not be described as validated Paderborn degradation prediction.

## 8. Important limitations

- The final Stage 1 model was trained using Paderborn bearings represented in the dataset. Predictions on those same bearings are an inference/workflow demonstration, not independent unseen-bearing test performance.
- Stage 1 and Stage 2 metrics are stage-wise. They are not an independently measured end-to-end cascade score.
- Stage 3 is exploratory cross-dataset transfer from XJTU-SY-derived models. The horizontal and vertical model outputs are alternative mappings of the same Paderborn `vibration_1` channel in this transfer workflow, not two independent physical sensor axes.
- A transferred HI score or its reference percentile is not a damage percentage, failure probability, validated alarm threshold, or RUL estimate.
- Stage 4 reassessment intervals are predefined policy values and have not been validated against industrial maintenance records, downtime, or cost data.
- The current raw-data integrated notebook has been syntax/structure checked but has not been executed end-to-end against the raw Paderborn dataset in this environment. Verify a complete Kaggle run before claiming full reproduction.

## 9. Data use

The raw Paderborn and XJTU-SY datasets are not included. Obtain them from their official research dataset providers and follow their access, citation, and redistribution conditions. Do not commit raw recordings to GitHub unless the dataset terms explicitly permit redistribution.
