# Loan Default Prediction — Academic baseline

**Author:** Jose M. Soler  
**Program:** MIT Professional Education — Applied AI and Data Science  
**Project:** Academic capstone, completed in 2026

## Provenance

This page summarizes the original academic project. The original assessed notebook, presentation and assessment records are preserved privately. The GitHub publication edition is a post-assessment documentation revision. The program office provided written permission to showcase completed project work, including original code, visualizations, slides and project summaries, while preserving the original code and results. Raw data, course materials and confidential assessment content are excluded.

## Business objective and original data

Identify applicants who may warrant additional human credit review using the historical HMEQ home equity loan dataset. The dataset contains 5,960 records, 12 predictors and the binary outcome BAD (default or severe delinquency). The stratified 80/20 split (random state 42) yields 4,768 training and 1,192 test records.

## Original analytical methodology

- Exploratory analysis and four hypothesis tests: Welch's t-test (LOAN), Mann–Whitney U (DEBTINC and DELINQ), and chi-square (REASON). The reported p-values are below 0.05. Association does not establish causation.
- Numerical median imputation and standardization, categorical most-frequent imputation and one-hot encoding, implemented within preprocessing and model pipelines.
- Seven configurations across Logistic Regression, Decision Tree, Random Forest and Gradient Boosting.
- Five-fold GridSearchCV with F1 scoring on training data. Decision Tree: 40 combinations (criterion gini/entropy, depth 3/5/7/10/None, minimum leaf size 1/5/10/20). Random Forest: 18 combinations (100/200 trees, depth None/10/20, minimum leaf size 1/2/5). Gradient Boosting: 16 combinations (100/200 estimators, learning rate 0.05/0.1, depth 2/3, minimum leaf size 1/5).
- Selected Random Forest: 100 trees, maximum depth 20, minimum leaf size 1, random state 42. Saved best grid-search F1: 0.7760.
- Threshold selection: five-fold out-of-fold training probabilities and pooled F1 across candidate thresholds. The highest pooled F1 is 0.8193 at 0.35.
- Predictive interpretation using impurity-based feature importance and TreeSHAP.

## Reported test results

| Metric | Threshold 0.50 | Threshold 0.35 |
|---|---:|---:|
| True negatives | 935 | 897 |
| False positives | 19 | 57 |
| False negatives | 86 | 44 |
| True positives | 152 | 194 |
| Accuracy | 91.19% | 91.53% |
| Precision | 88.89% | 77.29% |
| Recall | 63.87% | 81.51% |
| F1 | 74.33% | 79.35% |
| Flagged applications | 171 | 251 |

The proposed threshold identifies 42 additional defaults and adds 38 false positives, requiring 80 additional human reviews. The main threshold comparison uses a strict greater-than rule.

## Illustrative business simulation

Assumed benefit per true positive: $2,500. Assumed cost per false positive: $500. Estimated net benefit is $370,500 at 0.50 and $456,500 at 0.35, an illustrative $86,000 increase. These are hypothetical test-sample estimates and exclude other lending costs and consequences.

## Interpretation and limitations

The test set was previously examined during model and threshold development. Training threshold selection used previously selected hyperparameters, so the evaluation is neither fully nested nor independent external validation. Independent evaluation on newer data, calibration, fairness review, real cost validation and monitoring remain future work. The project proposes decision support with human review and has not been deployed.

See the [version history](version-history.md), [methodology](methodology.md) and [limitations](model-limitations.md). The publication edition does not claim a new academic assessment or institutional endorsement.
