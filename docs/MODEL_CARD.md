# Model card — FairLend AI academic release

## Intended use
Retrospective mortgage default classification research and educational interpretation of model behavior. Not for loan approval, rejection, credit pricing, adverse-action notices, or regulatory certification.

## Selected model
XGBoost; 500 trees, maximum depth 6, learning rate 0.03, minimum child weight 3, subsample 0.9, column subsample 0.8, seed 42. Natural class prevalence. The model omits gender and age, IDs, constant year, selected interest/fee fields, property value, LTV, credit type and credit score. Remaining variables including income and DTI have unresolved provenance concerns. Training-only imputation, IQR clipping and categorical encoding are fitted inside the pipeline. Five stratified folds, three configurations, mean best CV ROC-AUC 0.87238. Classification threshold 0.20 was selected on validation with an illustrative 74% recall target.

## Evaluation
89,202 training; 29,734 validation; 29,734 reserved retrospective evaluation records. Evaluation accuracy 81.886%, precision 60.710%, recall 75.109%, F1 0.67147, ROC-AUC 0.87285, FPR 15.898%, Brier 0.09984. Confusion matrix: TN 18,844; FP 3,562; FN 1,824; TP 5,504. The initial retrained oversampled XGBoost at 0.50 identified 5,100 defaults and flagged 2,245 non-defaults. The selected model changes both the training configuration and threshold, so the error differences cannot be attributed to tuning alone. See exact tables in `../results/`.

## Risks and limitations
- Dataset provenance, outcome horizon, and predictor availability at application are not independently confirmed; `Status` is interpreted using the project convention.
- The current evaluation partition has historical dataset exposure; external and temporal validation are missing.
- Removing income and DTI materially reduces predictive discrimination. Outcome-linked missingness could inflate apparent performance.
- Demographic exclusion does not prove fair lending. Subgroup error rates vary; very small groups and undefined metrics need caution.
- Calibration is evaluated, not guaranteed. Feature contributions explain model output, not causes or approved adverse-action reasons.
- The threshold is a research choice, not an operational policy. The model has not been tested for lending decisions or deployed.

## Reproducibility and maintenance
See `../README.md` and `../notebooks/04_final_capstone.ipynb`. No model binary, individual data file, or real applicant scoring service is distributed. Independent validation and team approval are prerequisites to any wider research release.
