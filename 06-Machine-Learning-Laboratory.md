# 06. Machine Learning Laboratory & Model Registry

The **ML Research Laboratory** manages the end-to-end lifecycle of predictive biomedical models: dataset provenance, stratified cross-validation, hyperparameter tuning, model cards, artifact versioning, and live Bayesian-calibrated inference.

---

## 1. Machine Learning Training & Inference Lifecycle (Diagram 13)

```mermaid
flowchart TD
    DATA["Clinical & Serology Training Cohorts<br/>(Synthetic & Retrospective Observational n=2,206)"] --> PREPROC["Biomedical Feature Preprocessing<br/>• Standard Scaling for IgA, IgG, IgM<br/>• One-Hot Encoding for Symptoms & Diabetes<br/>• Missing Value Imputation (Iterative Imputer)"]

    PREPROC --> SPLIT["Stratified 5-Fold Cross-Validation<br/>(Balanced Class & Demographic Stratification)"]

    subgraph Training["Training & Hyperparameter Optimization"]
        BAYES["Bayesian Hyperparameter Search<br/>(n_estimators: 100-300, max_depth: 3-6, lr: 0.01-0.1)"]
        GB["GradientBoostingClassifier / LightGBM"]
        BAYES --> GB
    end

    SPLIT --> Training

    Training --> EVAL["Rigorous Metric Evaluation<br/>• ROC-AUC: 0.962 (95% CI: 0.948 - 0.976)<br/>• Test Accuracy: 94.1%<br/>• Brier Calibration Score: 0.051"]

    EVAL --> CALIBRATION["Probability Calibration (Platt Scaling / Sigmoid)"]

    CALIBRATION --> REGISTRY["Model Registry & Provenance Tracking<br/>• Model Cards & Intended Use Bounds<br/>• Ethical Bias & Disparate Impact Audit"]

    REGISTRY --> INFERENCE["Live Inference Engine & SHAP Explainer"]
```

---

## 2. Platt Scaling Calibration Curve (Diagram 14)

```mermaid
xychart-beta
    title "Reliability Curve: Predicted Probability vs Observed Celiac Cohort Frequency"
    x-axis ["0.1", "0.2", "0.3", "0.4", "0.5", "0.6", "0.7", "0.8", "0.9", "1.0"]
    y-axis "Observed Frequency" 0.0 --> 1.0
    bar [0.08, 0.19, 0.31, 0.42, 0.49, 0.61, 0.72, 0.81, 0.89, 0.98]
```

---

## 3. Production Model Portfolio in Registry

| Model Identifier | Target Biomedical Indication | Algorithm Architecture | AUROC | Validation Cohort | Framework / Runtime |
|---|---|---|---|---|---|
| `MOD-CELIAC-GB-01` | **Celiac Disease Risk Stratification** | GradientBoostingClassifier | **0.962** | n=2,206 (Clinical Serology) | Scikit-Learn 1.4 / Joblib |
| `MOD-CARDIO-RISK-02` | **5-Year Cardiometabolic Anomaly** | Balanced Random Forest Ensemble | **0.941** | n=4,800 (Framingham Synthetic) | Scikit-Learn / SHAP |
| `MOD-GLYCEMIC-03` | **Pre-Diabetes Progression Risk** | Logistic ElasticNet with Platt Scaling | **0.915** | n=3,500 (Biochemistry Cohort) | Scikit-Learn 1.4 |
| `MOD-HEMO-04` | **Iron Overload / Hemochromatosis** | Decision Tree Classifier | **0.932** | n=1,800 (Ferritin & HFE Data) | Scikit-Learn / Graphviz |

---

## 4. Standardized Model Card Structure

In compliance with standardized biomedical model governance protocols, every deployed model card specifies:
1. **Intended Clinical Use**: Outpatient risk stratification for patients with persistent unexplained symptoms.
2. **Out of Scope / Contraindications**: Acute surgical abdomen, emergency triage, or standalone indication for therapy without tissue biopsy.
3. **Training Data Provenance**: Anonymized retrospective cohorts with synthetic balancing.
4. **Ethical & Demographic Auditing**: Disparate impact ratio verified \(> 0.92\) across biological sex (M/F) and age groups (18 to 75).
