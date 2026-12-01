# Customer Churn Prediction — Interconnect

**Data Science capstone | TripleTen | 2026**  
**Python · pandas · scikit-learn · CatBoost · Exploratory Data Analysis · Classification**

## Project overview

Interconnect, a telecommunications provider in this **educational case study**, wants to identify customers who may cancel their service. The objective was to explore cancellation patterns and compare binary classification models to help prioritize potential retention efforts.

> **Outcome (held-out test set):** AUC-ROC **0.8288**, recall **0.8102**, precision **0.5101**, accuracy **0.7431**. The selected model was a **class-weighted logistic regression (C = 10)**.

The project was completed as part of the TripleTen Data Science program. The analyses and metrics below come from the submitted notebook; **the models have not been rerun for this GitHub edition**, because the original training files are not included.

## Data and task

The training environment provided four related datasets:

| Source | Rows | Description |
| --- | ---: | --- |
| `contract.csv` | 7,043 | Contracts, billing and cancellation status |
| `personal.csv` | 7,043 | Customer attributes |
| `internet.csv` | 5,517 | Internet service details |
| `phone.csv` | 6,361 | Phone service details |

- Join key: `customerID`; `left` joins with one-to-one validation retained all **7,043** contracts.
- Target: `Churn` (0 = no recorded cancellation; 1 = cancellation recorded).
- Class balance: **5,174 retained (73.46%)** / **1,869 canceled (26.54%)**.
- Split: stratified **60% training / 20% validation / 20% test**.
- Missing service records were interpreted as no corresponding service. Eleven nonnumeric `TotalCharges` entries were investigated and imputed as zero.

## Approach

1. **Explore and integrate:** inspect data quality, duplicates, IDs and missing service rows; combine four tables while preserving customer coverage.
2. **Analyze:** compare cancellation patterns by contract type, internet service, monthly charges and payment method.
3. **Prepare for modeling:** exclude identifiers and fields that risk target leakage; use one-hot encoding for categorical variables and numeric scaling for logistic regression. Transformations are fit within scikit-learn pipelines.
4. **Compare models:** logistic regression, Random Forest, and CatBoost; tune regularization, class weights and tree depth on the validation set.
5. **Evaluate:** retrain the selected configuration on train + validation, then evaluate once on the held-out test set.

## Results

| Metric | Final test result |
| --- | ---: |
| AUC-ROC | **0.8288** |
| Recall (churn = 1) | **0.8102** |
| Precision (churn = 1) | **0.5101** |
| Accuracy | **0.7431** |

Test confusion matrix (n = 1,409): **303 true positives**, **71 false negatives**, **291 false positives**, **744 true negatives**.

Logistic regression with `class_weight='balanced'` and `C=10` was chosen primarily for its validation AUC-ROC (**0.8223**) compared with the best tuned CatBoost (**0.8193**). High recall was useful for finding at-risk customers, while precision shows that approximately half of flagged customers did not cancel.

### Visual analysis

![Exploratory charts: class distribution, monthly charges, and contract type](assets/exploratory_analysis.png)

*Exploratory plots from the saved notebook output.*

![Validation confusion matrix for balanced logistic regression](assets/validation_confusion_matrix.png)

*Validation confusion matrix, not the final test-set confusion matrix.*

### Exploratory findings

- Month-to-month contracts: **42.71%** observed churn.
- Fiber-optic customers: **41.89%** observed churn.
- Electronic-check payments: **45.29%** observed churn.

These are descriptive associations in this dataset; they do not prove causation.

## Limitations and next steps

- This is a **historical educational dataset**, not an operational retention system or a deployed production model.
- Some historical fields may not have been known before cancellation. A genuine forecasting use case would require a well-defined **prediction date**, leakage checks, and evaluation on later time periods.
- Consider reconstructing tenure using a consistent cutoff date rather than a cancellation date.
- Before deploying any retention campaign, analyze intervention costs, false positives, thresholds, and the incremental impact of offers in an experiment.

## Repository contents

```text
.
├── README.md
├── README_ES.md
├── notebooks/
│   └── interconnect_customer_churn.ipynb
├── assets/
│   ├── exploratory_analysis.png
│   └── validation_confusion_matrix.png
├── data/
│   └── README.md
├── requirements.txt
└── .gitignore
```

**[Open the notebook](notebooks/interconnect_customer_churn.ipynb)** — Original analysis in Spanish. This publication copy excludes instructor review annotations and saved outputs containing individual customer rows. **Model code, written analysis, and reported performance have not been changed.**

## Running the notebook

The original notebook reads data from the TripleTen training directory:

```text
/datasets/final_provider/contract.csv
/datasets/final_provider/personal.csv
/datasets/final_provider/internet.csv
/datasets/final_provider/phone.csv
```

The four CSV files **are not in this repository**. If you have authorized copies of the source datasets, install the libraries in `requirements.txt` and update those four paths in the notebook to point to your local files. Otherwise, you can still read the written methodology, saved aggregate results, and plots. Dependency versions were not frozen in the original environment; results can vary with different releases.

## Author

**Adrián Cantú Fernández** — Data Science graduate, TripleTen (2026).  
*Academic portfolio project; not affiliated with a deployed Interconnect system.*
