\# Reproducibility and Validation Status



\## Current Status



The repository contains separate Stage 1–3 experiment notebooks, frozen model artifacts, and an integrated four-stage inference notebook. The integrated notebook starts directly from raw Paderborn MATLAB recordings and does not require pre-extracted feature CSVs or a precomputed Paderborn Stage 3 summary CSV.



\*\*Clean Kaggle execution: Completed successfully.\*\*



The integrated notebook was run successfully from a clean Kaggle session using the raw Paderborn MATLAB recordings and the frozen model bundle. It completed the full Stage 1–4 workflow and generated the expected output files under `/kaggle/working`, including the final output archive.



The supplied `final\_integrated\_pipeline\_outputs.zip` contains the results from a 32-bearing execution. These include bearing-level predictions, Stage 1 and Stage 2 confusion matrices, the four-class cascade confusion matrix, class-wise classification reports, and maintenance decisions.



The accompanying `PIPELINE\_README.txt` also records the training and evaluation cohort details: all 32 evaluated bearings are represented in the Stage 1 training cohort, and all 26 unhealthy bearings are represented in the Stage 2 training cohort. The integrated results therefore demonstrate the complete workflow on the available bearing cohort, while the separate LOBO experiments provide the bearing-wise validation results.



\## Reported Experiment Results



| Experiment | Reported result | Validation scope |

|---|---:|---|

| Stage 1 binary health classification | 27/32 = 84.38% | Bearing-level Leave-One-Bearing-Out benchmark |

| Stage 2 2A multiclass fault classification | 21/26 = 80.77% | 26 known unhealthy bearings |

| Stage 2 2B dominant fault | 25/26 = 96.15% | 26 known unhealthy bearings |

| Stage 2 2C multilabel exact match | 20/26 = 76.92% | 26 known unhealthy bearings |

| Stage 3 horizontal HI | Median Spearman = 0.88415 | XJTU-SY bearing-wise trend evaluation |

| Stage 3 vertical HI | Median Spearman = 0.88683 | XJTU-SY bearing-wise trend evaluation |



The integrated notebook execution is reported separately from the model-development benchmarks. Each stage has its own evaluation scope, and the individual stage scores are presented independently.



\## Full-Cohort Integrated Execution



The supplied output archive reports the following results from the integrated execution:



| Measure | Result | Evaluation scope |

|---|---:|---|

| Stage 1 bearing screening | 31/32 = 96.875% | Full 32-bearing cohort |

| Stage 2 conditional fault classification | 25/26 = 96.154% | 26 unhealthy bearings |

| Four-class cascade | 30/32 = 93.75% | Complete integrated workflow |



These results show how the four-stage pipeline performs when applied across the available 32-bearing cohort. The cohort overlap with model training is recorded in the output archive and should be considered when interpreting these results alongside the separate LOBO benchmarks.



\### Stage 2 Demonstration Confusion Matrix



\*True classes are rows; predicted classes are columns.\*



| True / Predicted | Outer Race | Inner Race | Combined Fault |

|---|---:|---:|---:|

| Outer Race | 12 | 0 | 0 |

| Inner Race | 0 | 11 | 0 |

| Combined Fault | 1 | 0 | 2 |



\*\*Class-wise demonstration metrics:\*\*



\- Outer Race: Precision = 0.923, Recall = 1.000 (n = 12)

\- Inner Race: Precision = 1.000, Recall = 1.000 (n = 11)

\- Combined Fault: Precision = 1.000, Recall = 0.667 (n = 3)



These metrics describe Stage 2 performance within the integrated full-cohort execution. The separate Stage 2 LOBO benchmark results remain 2A = 21/26, 2B = 25/26, and 2C exact match = 20/26.



\## Clean Kaggle Execution



To reproduce the integrated workflow:



1\. Attach the intended Paderborn dataset containing the raw `.mat` recordings.

2\. Attach the frozen model bundle.

3\. Avoid duplicate raw dataset inputs, since the Stage 3 reference cohort is rebuilt by recursively discovering `.mat` files.

4\. Run all notebook cells from top to bottom.



The notebook performs Stage 1 and Stage 2 feature extraction, builds the separate Stage 3 feature path, executes the integrated Stage 1–4 workflow, and saves the result files under `/kaggle/working`, including the integrated output archive.



The successful execution confirms that the complete notebook workflow can be reproduced in Kaggle using the specified inputs.



\## Reproduction Notes



\- The integrated notebook rebuilds its Stage 3 Paderborn reference cohort from all `.mat` files discovered recursively under `/kaggle/input`. The dataset attached during execution therefore determines the reference distribution and the resulting percentiles.

\- The known corrupted file `N15\_M01\_F10\_KA08\_2.mat`, corresponding to bearing `KA08`, is excluded during processing.

\- Stage 1 uses the frozen model trained on the Paderborn bearing dataset. The separate LOBO benchmark provides the bearing-wise evaluation, while the integrated execution demonstrates the complete screening and routing workflow.

\- Stage 3 applies the XJTU-SY Health Index approach to Paderborn data to examine cross-dataset transfer and provide an additional view of bearing condition.

\- Stage 4 converts condition-deviation percentiles into predefined reassessment intervals: 720 hours, 336 hours, 168 hours, and 24 hours. These intervals provide a rule-based schedule for maintenance planning and reassessment.



The four stages together provide a complete workflow covering health screening, fault identification, condition assessment, and maintenance decision support.

