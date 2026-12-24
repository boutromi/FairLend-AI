# FairLend AI | Beyond the Credit Score

**Mortgage loan default risk prediction, explainability, and borrower impact**  
Kean University — Integrative Data Analytics capstone | Group 1

> Academic research prototype. Not a validated underwriting system, credit eligibility tool, or compliance certification.

[Final report (PDF)](reports/Final_Capstone_Report.pdf) · [Final notebook](notebooks/04_final_capstone.ipynb) · [Executed HTML (download and open locally)](reports/final_capstone.html) · [Model card](docs/MODEL_CARD.md)

## Executive summary

FairLend AI investigates whether machine learning can identify recorded mortgage defaults while accounting for non-defaulting borrowers incorrectly classified as high-risk. We analyze 148,670 loan records, compare four classification approaches, refine XGBoost, and examine threshold trade-offs, probability reliability, demographic error rates, and individual model explanations. The primary objective is transparent, reproducible research rather than maximizing accuracy alone.

## Dataset and workflow

The [Loan Default Dataset on Kaggle](https://www.kaggle.com/datasets/yasserh/loan-default-dataset) contains 34 original columns, including the binary `Status` label (0 = recorded non-default; 1 = recorded default under the project convention). The original dataset contains 112,031 non-default and 36,639 default records. The final workflow splits the raw records into 60% training, 20% validation, and 20% reserved retrospective evaluation before fitting preprocessing. Imputation, IQR clipping, and one-hot encoding are learned within the training pipeline, including within each cross-validation fold. A targeted five-fold grid search compares three XGBoost settings. A validation-only threshold sweep selects 0.20 using an illustrative minimum 74% recall target. Gender and age are omitted from the selected model inputs and retained for subgroup diagnostics.

## Historical four-model benchmark

These are Milestone 3 results from the earlier cleaned dataset and 80/20 split. They motivated refinement, but must not be compared directly with the revised final experiment as though conditions were identical.

| Model | Accuracy | Recall | ROC-AUC | False-positive rate |
|---|---:|---:|---:|---:|
| Logistic Regression | 70.97% | 62.65% | 0.7421 | 26.31% |
| Random Forest | 75.30% | 70.16% | 0.8128 | 23.01% |
| MLP neural network | 75.73% | 73.57% | 0.8300 | 23.57% |
| XGBoost | 82.48% | 70.07% | 0.8595 | 13.47% |

## Final results

The following comparison uses the revised common reserved evaluation partition of 29,734 records. The initial configuration was retrained on the revised split; the final model excludes gender and age.

| Metric | Initial XGBoost (0.50) | Refined XGBoost (0.20) |
|---|---:|---:|
| Accuracy | 84.96% | 81.89% |
| Precision | 69.43% | 60.71% |
| Recall | 69.60% | 75.11% |
| F1 | 0.6952 | 0.6715 |
| ROC-AUC | 0.8720 | 0.8728 |
| False-positive rate | 10.02% | 15.90% |
| Brier score (lower is better) | 0.1214 | 0.0998 |
| True positives | 5,100 | 5,504 |
| False positives | 2,245 | 3,562 |

The refined model detects **404 additional recorded defaults** and incorrectly flags **1,317 additional non-defaults**. Its lower Brier score indicates improved probability prediction on this retrospective dataset. This is a trade-off, not an across-the-board improvement or a demonstrated reduction in overlooked borrowers. See [exact evaluation metrics](results/evaluation.csv) and the [threshold sweep](results/thresholds.csv).

![Validation threshold trade-offs](figures/threshold.png)

## PCA, explainability and reliability

Training-only PCA on the three continuous model inputs (loan amount, income, and DTI) finds that PC1 and PC2 account for **88.87%** of standardized variance. All three are required to reach 95%, so original variables are retained for XGBoost. Reliability plots, Brier scores, subgroup comparisons, and a synthetic-profile TreeSHAP explanation support interpretation; these are not causal findings or validated reasons for adverse action.

![PCA scree plot](figures/scree.png)

![Probability reliability](figures/calibration.png)

## Data-quality findings and limitations

Income and debt-to-income ratio (DTI) show unusual outcome-related reporting patterns. Removing both alongside gender and age reduces validation ROC-AUC from 0.8691 to 0.7315. This sensitivity is evidence for further investigation, not proof of leakage. The outcome horizon and application-time availability of all features have not been independently verified. Prior milestones examined the full dataset and the latest split reuses previously examined records; therefore the evaluation is retrospective, not independent external validation. Excluding demographic variables does not certify fairness or compliance. Further work requires verified data, external and temporal validation, subgroup uncertainty analysis and appropriate governance review.

## Repository guide

| Path | Purpose |
|---|---|
| [`notebooks/01_data_preprocessing.ipynb`](notebooks/01_data_preprocessing.ipynb) | Historical cleaning and outlier treatment |
| [`notebooks/02_exploratory_data_analysis.ipynb`](notebooks/02_exploratory_data_analysis.ipynb) | Historical EDA and target relationships |
| [`notebooks/03_initial_model_development.ipynb`](notebooks/03_initial_model_development.ipynb) | Historical four-model comparison |
| [`notebooks/04_final_capstone.ipynb`](notebooks/04_final_capstone.ipynb) | Final executed analysis and source of current results |
| [`reports/`](reports/) | Final report and executed HTML |
| [`results/`](results/) | Aggregate evaluation, PCA and sensitivity tables |
| [`figures/`](figures/) | Final analytical figures |
| [`docs/MODEL_CARD.md`](docs/MODEL_CARD.md) | Model scope, settings, limitations and appropriate use |
| [`data/README.md`](data/README.md) | Dataset source and local setup |

## Reproduce the final notebook

1. Obtain `Loan_Default.csv` from the linked dataset and save it locally in `notebooks/`. Do not commit it.
2. Create an environment using Python 3.13 (the final saved run used 3.13.5), then install the final notebook dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # macOS/Linux
   python -m pip install -r requirements.txt
   python -m jupyter nbconvert --to notebook --execute notebooks/04_final_capstone.ipynb --output 04_final_capstone_rerun.ipynb --ExecutePreprocessor.timeout=1800
   ```

   Alternatively, open the notebook in your preferred Jupyter environment and run all cells. The notebook writes local `capstone_outputs/` files; the committed `results/` and `figures/` preserve the reference run. Results can vary with software/platform changes. The historical notebooks additionally require `seaborn` (see `requirements-history.txt`), and should be run in milestone order to regenerate the local cleaned CSV. Their older preprocessing methodology is not used by the final notebook.

## Contributors and next steps

Group 1 (Michael Boutros, Dylan Christine, Mateo Graziani and Kevin Rivera), Kean University. Team contributions include Random Forest, XGBoost, Logistic Regression and MLP, alongside shared data preparation, EDA, report development and evaluation.

Future research: verify data provenance and outcomes, investigate alternative features, validate on independent mortgage data, and evaluate multi-model disagreement or ensembles under a shared protocol. No deployment or operational lending policy is claimed. Code licensing and permission for public release should be agreed by the team; the data are not redistributed in this repository.
