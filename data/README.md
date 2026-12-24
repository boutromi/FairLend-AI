# Dataset setup

Source: [Loan Default Dataset — Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset).

The course analysis used `Loan_Default.csv` (148,670 rows, 34 columns) and produced `cleaned_dataset.csv` (148,670 rows, 70 columns) during Milestone 1. Neither is redistributed. Obtain the dataset directly from its source, verify the applicable terms, and place the raw CSV in `notebooks/` for local execution. The historical preprocessing notebook generates `cleaned_dataset.csv` locally; the final notebook reads the original raw CSV and refits preprocessing independently.

The target is interpreted as recorded default (1) and recorded non-default (0) under the project convention. The precise observation window, source data collection method, and timing of some fields remain unverified. Do not upload records, identifiers, or row-level prediction exports to GitHub.
