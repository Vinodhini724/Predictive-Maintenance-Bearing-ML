# Four-stage bearing project notebooks

This pack contains the four stage-specific notebooks requested by the reviewer, plus the Stage 3 source script.

## Notebook order

1. `01\_Stage1\_Final\_Training\_LOBO.ipynb` — final Stage 1 training and bearing-disjoint LOBO evaluation, extracted from the original 84-cell `bearing-2-model.ipynb`.
2. `02\_Stage2\_Final\_Comparison\_LOBO.ipynb` — Stage 2 formulations 2A/2B/2C and LOBO comparison, extracted from the same original experiment notebook.
3. `03\_Stage3\_Final\_PCA\_Health\_Index.ipynb` — XJTU-SY PCA Health Index development and exploratory Paderborn transfer. `stage3\_final\_experiment\_source.py` is the source used by this notebook.
4. `04\_Stage4\_Rule\_Based\_Maintenance\_Decision.ipynb` — implemented deterministic maintenance decision logic with branch tests. This is not a trained model.

## Required preprocessing / inputs

* Stage 1 and Stage 2 expect `cell22\_squared\_envelope\_features.csv` and a row-aligned `metadata.csv`. Generate these from the Paderborn raw MAT files using the repository's Paderborn feature-input generator. Keep the row order identical between the two CSV files.
* Stage 3 requires the XJTU-SY feature handoff and Paderborn raw MAT data in the folder structure expected by `stage3\_final\_experiment\_source.py`. See the source script and notebook setup cells; update the dataset paths for your machine.
* Public datasets are not included in this pack. Obtain them from their official research sources and comply with their access terms.
* Stage 4 runs independently and requires only Python and pandas.

## Reported frozen results 

* Stage 1: **27/32 = 84.375%** in the frozen benchmark artifact.
* Stage 2: 2A Logistic Regression 21/26 = 80.77%; 2B and 2C results are documented in the Stage 2 notebook.
* Stage 3: horizontal PCA HI median Spearman 0.88415; vertical 0.88683 on XJTU-SY. Paderborn transfer is exploratory.
* Stage 4: rule-based; no predictive accuracy metric applies.

## Reproducibility status — important

The integrated raw-data notebook has been run successfully from a clean Kaggle session. It starts from the raw Paderborn `.mat` recordings, uses the frozen model bundle, executes the integrated workflow, and generates the expected output artifacts. This confirms that the integrated notebook runs end-to-end in Kaggle. The separate Stage 1–3 experiment notebooks remain research/training workflows with their own dataset and generated-input requirements; the clean integrated inference run does not imply that every model-development experiment was rerun.

Stage 2 LOBO results are evaluated on known unhealthy bearings and are not an end-to-end Stage 1→Stage 2 cascade score. The Stage 2 confusion matrix in the supplied integrated output archive is from the full-cohort demonstration, not the LOBO evaluation. Stage 3 applies the developed Health Index framework to Paderborn data to explore cross-dataset transfer and condition assessment, while Stage 4 translates condition-deviation levels into predefined, policy-based reassessment intervals to support maintenance planning.

