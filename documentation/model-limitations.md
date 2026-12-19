# Model limitations and responsible AI
This is a post-assessment discussion of the original prototype, not new validation.

- **Validation:** EDA uses the full dataset and model configurations and thresholds were examined on the test sample. The selected threshold uses training out-of-fold F1, but model hyperparameters were selected beforehand. The evaluation is not a fully nested or untouched external estimate. No fresh-data validation or confidence intervals are established here.
- **Data:** Historical HMEQ records do not establish representativeness of present-day applicants or changes in lending policies. Missingness, selection bias and historical practices can affect predictions.
- **Calibration and fairness:** A score of 0.35 is not necessarily a calibrated 35% probability. Calibration and fairness remain unvalidated. SHAP explains predictive contributions, not causality, fairness or regulatory compliance.
- **Reporting and implementation:** Some summary tables and charts use manually entered results (V2 cells 160, 169, 185). Main threshold comparison uses > 0.35; the SHAP example uses >= 0.35. The exported joblib pipeline does not include the operating threshold. These original implementation details are retained in the publication notebook. Resolve them in a separately identified future technical extension.
- **Business assumptions:** Hypothetical cost-benefit figures omit other lending consequences, review capacity and actual loss/recovery data. They are not realized savings.
- **Deployment:** Research only. Do not use for automated approvals, denials or adverse actions. Newer data, independent model validation, compliance review, human oversight and monitoring would be needed before any operational pilot.
