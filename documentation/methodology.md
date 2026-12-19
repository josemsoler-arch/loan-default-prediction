# Original analytical methodology
Post-assessment documentation of the original academic project. No new experiments or model training are reported. Notebook cell references below are one-based positions in the GitHub publication edition (including both code and Markdown cells).

## Data exploration and statistical testing
HMEQ, 5,960 rows, 13 columns including BAD. The original workflow examines descriptive statistics, missingness, duplicates, univariate and bivariate distributions, correlations and IQR outlier boundaries. Hypothesis tests: Welch's t-test for LOAN, Mann–Whitney U for DEBTINC and DELINQ, chi-square for REASON. All reported p-values are below 0.05; these are associations, not causal claims. Missing DEBTINC and DELINQ are excluded for their respective tests. EDA precedes the modeling split.

## Preprocessing and partition
V2 cells 118–123: separate BAD; stratified 80/20 train-test split (seed 42). Numerical median imputation and StandardScaler; categorical most-frequent imputation and OneHotEncoder(handle_unknown='ignore'). ColumnTransformer is incorporated in model pipelines. Training size 4,768, test size 1,192.

## Model comparison and tuning
Logistic Regression, Decision Tree, Tuned Decision Tree, Random Forest, Tuned Random Forest, Gradient Boosting, Tuned Gradient Boosting. Five-fold GridSearchCV with F1 scoring on training records. Selected RF (V2 cell 148): 100 estimators, max_depth=20, min_samples_leaf=1, seed 42; best CV F1 0.776. The standard comparison uses 0.50. See academic baseline for the search spaces.

## Operating threshold
V2 cells 156–159: exploratory test-set sweep followed by five-fold cross_val_predict on training data using previously selected RF parameters. Candidate cutoffs 0.30, 0.35, 0.40, 0.45, 0.50; pooled F1 selects 0.35. The main rule is predicted probability strictly greater than threshold. The reported test confusion matrix at 0.35 is TN 897, FP 57, FN 44, TP 194. Prior test exploration and non-nested selection constrain the interpretation.

## Explainability
V2 cells 176–177 and 192–199: impurity-based importance and TreeSHAP using a sample of 100 test borrowers (seed 42), transformed to 18 features. Default-class explanations reconstruct predicted probabilities with saved maximum absolute discrepancy approximately 4.66e-15. This is an explanation consistency check, not an external validation or fairness test.

## Financial simulation
V2 cell 185 applies $2,500 per true positive and $500 per false positive. At 0.35: 194 × 2,500 − 57 × 500 = $456,500. At 0.50: $370,500. The simulation is illustrative only.

## Implementation proposal
Human-reviewed risk flags, validation on newer data, calibration and fairness checks, pilot and monitoring. The proposed owners and responsibilities are listed in the [project README](../README.md#proposed-validation-and-monitoring-plan). They are post-assessment recommendations. No deployment has taken place.
