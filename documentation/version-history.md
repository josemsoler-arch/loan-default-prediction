# Version history and provenance

**Author:** Jose M. Soler  
**Publication revision:** December 2026

## V1 — Original academic capstone

The assessed project contains the original analytical workflow, statistical tests, model comparison, threshold analysis, SHAP interpretation and illustrative cost-benefit results. Original submissions and assessment records remain private and unchanged.

## V2 — Professional master

The professional master revises the narrative after assessment. It retains all 91 code cells in their original order. A prior comparison against the final academic HTML export found 89 code inputs identical after whitespace normalization and two comment-only changes. All 23 saved PNG figures matched byte for byte in that comparison. Complete rich-output equivalence was not independently established.

V2 clarifies the 0.50 comparison threshold and proposed 0.35 operating threshold, acknowledges previous test-set exploration, explains limitations and assigns proposed stakeholder responsibilities. It is a documentation revision and has not undergone a separate academic assessment.

## V2 — GitHub publication edition

| Artifact | Publication change |
|---|---|
| [Notebook](../notebooks/Loan_Default_Prediction_V2_Professional_Portfolio.ipynb) | Preserves all 91 code cells verbatim relative to the professional master and retains the historical aggregate results. Omits the saved individual-record preview, local model-file path, and individual-borrower SHAP result and visualization. Retains 22 of the 23 original saved PNG outputs. |
| [Figures](../images/) | Eight original aggregate PNGs, each byte-identical to an embedded figure in the publication notebook. |
| [Presentation](../presentation/Loan_Default_Prediction_Professional_Portfolio.pdf) | Separate nine-slide professional PDF derived from the supplied speaker-notes PowerPoint. Clarifies thresholds, assumptions and proposed ownership. Exact equivalence of the source presentation to the graded presentation has not been independently established. |
| [README](../README.md) and supporting documentation | Summarizes model performance, trade-offs, limitations and the proposed human-reviewed workflow. |

## Preservation and publication scope

Written permission from the program office allows showcasing completed project work with original code and results preserved. Raw datasets, restricted course materials, confidential assessment content and original academic submissions remain outside this repository. Detailed grading records are kept private.

Reported performance remains tied to the historical test sample of 1,192 loans. The tuned Random Forest achieved F1 of 74.33% at 0.50 and 79.35% at 0.35. Recall was 63.87% at 0.50 and 81.51% at 0.35. The illustrative net benefit was $370,500 and $456,500 respectively. The figures are hypothetical, and the test set had been explored during development.

No new training or external validation was performed to prepare the publication edition. Clean-environment reproduction is unverified. The publication audit examined the supplied files rather than authenticating them against the academic portal.
