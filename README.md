# Loan default prediction for human review

**Jose M. Soler** · Applied AI and Data Science capstone

[View the presentation (PDF)](presentation/Loan_Default_Prediction_Professional_Portfolio.pdf) · [Explore the Jupyter notebook](notebooks/Loan_Default_Prediction_V2_Professional_Portfolio.ipynb)

How many more risky loans could a bank identify if its loan officers had time to review 80 more applications?

On a test set of 1,192 home equity loans, lowering the tuned Random Forest threshold from **0.50 to 0.35** flagged **42 additional defaults** and **38 additional loans that did not default**. The proposed workflow sends flagged applications to a loan officer for review. Loan officers retain decision authority.

## What changes at the proposed threshold?

Of the 1,192 test loans, 238 ended in default or severe delinquency. The table uses “default” for either outcome.

| Test result | 0.50 comparison | 0.35 proposed |
|---|---:|---:|
| Applications flagged for review | 171 | 251 |
| Defaults detected | 152 | 194 |
| Defaults missed | 86 | 44 |
| False positives | 19 | 57 |
| Recall | 63.87% | 81.51% |
| Precision | 88.89% | 77.29% |
| F1 score | 74.33% | 79.35% |
| Accuracy | 91.19% | 91.53% |

![At 0.35, missed defaults fall from 86 to 44 and false positives rise from 19 to 57 compared with 0.50.](images/threshold-error-comparison.png)

The proposed threshold would increase the share of applications sent for review from 14.3% to 21.1%. A pilot should measure whether reviewers can handle that volume without delaying decisions for applicants.

## How I selected the model

I analyzed 5,960 HMEQ loan records, examined missing values and tested associations between borrower characteristics and loan outcomes. I compared seven model configurations across logistic regression, decision trees, random forests and gradient boosting.

At **0.50**, the tuned Random Forest had the highest test F1 score, narrowly ahead of the baseline Random Forest. Five-fold cross-validation on the training data selected **0.35** with an F1 score of **81.93%**. The test F1 score at **0.35** was **79.35%**. Earlier exploratory analysis had already examined the test set, so independent validation on newer loans remains an important next step.

[Loan outcomes](images/class-distribution.png) · [Correlations](images/correlation-heatmap.png) · [Threshold selection](images/threshold-cross-validation.png) · [Methodology](documentation/methodology.md)

## What influenced predictions?

Debt-to-income ratio, delinquent credit lines, age of the oldest credit line and negative credit reports were among the strongest contributors to the model’s predictions. SHAP explains how the model used these features. Establishing causality and assessing fairness require separate analyses.

![Global SHAP feature importance for the tuned Random Forest](images/shap-global-importance.png)

[Explore the SHAP beeswarm](images/shap-beeswarm.png) · [Compare Random Forest feature importance](images/feature-importance.png)

## Illustrative business impact

Assuming a benefit of $2,500 per detected default and a cost of $500 per false positive, the estimated net benefit rises from **$370,500 at 0.50** to **$456,500 at 0.35**. The difference is 42 × $2,500 minus 38 × $500, or **$86,000** across the test sample.

These estimates are hypothetical. Detecting a default does not guarantee a lender can prevent the loss. A pilot would need to measure actual loss reductions and the cost of reviewing all flagged applications.

[View the financial assumptions](images/illustrative-financial-benefit.png) · [Read the model limitations](documentation/model-limitations.md)

## Proposed validation and monitoring plan

| Owner | Responsibility |
|---|---|
| Data Science Lead | Validate the 0.35 threshold and check probability calibration against the 0.50 comparison. |
| Model Validation Team | Evaluate both thresholds on newer, previously unseen loans. |
| Compliance and Fair Lending Officer | Review disparities in flag rates and errors across relevant groups. |
| Finance Analyst | Validate loss assumptions and review costs. |
| Credit Risk Manager | Approve a limited pilot with loan officers and authorize any subsequent threshold changes. |
| ML Engineer | Track missed defaults, false positives, review volume and drift as outcomes become available. |

## Reviewing and running the project

The notebook includes saved results. The raw HMEQ dataset is excluded. To rerun the analysis, obtain an authorized copy of `hmeq.csv` and start the notebook with the file in the kernel’s working directory. The original code reads the filename directly.

[Data notes](data/README.md) · [Dependencies](requirements.txt) · [Reproduction guide](documentation/reproduction.md)

This portfolio edition preserves the academic model results. Post-assessment documentation clarifies the threshold comparison, limitations and proposed responsibilities. The workflow has not been deployed.

[Academic baseline](documentation/academic-baseline.md) · [Version history](documentation/version-history.md)
