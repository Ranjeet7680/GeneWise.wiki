# 07. Explainable AI & TreeSHAP Factor Decomposition

Medical machine learning models must not operate as uninterpretable black boxes. MediPredict AI implements **TreeSHAP (SHapley Additive exPlanations)** to provide clinically intuitive, mathematically grounded attribution for every individual patient risk score.

---

## 1. TreeSHAP Attribution Architecture (Diagram 15)

```mermaid
flowchart LR
    INPUT["Patient Feature Vector<br/>(Age, Sex, Type 1 Diabetes, IgA, IgG, IgM, Symptoms)"] --> MODEL["Gradient Boosting Tree Ensemble"]
    
    MODEL --> SHAP_ENGINE["TreeSHAP Explainer Algorithm<br/>(Lundberg et al., Nature Machine Intelligence)"]
    
    subgraph Computation["Shapley Value Calculation"]
        BASE["Base Expected Value E(Y)<br/>(Population Background Prevalence = 0.12)"]
        COALITIONS["Feature Subset Permutations<br/>(Marginal Contribution of Each Marker)"]
        WEIGHTS["Efficiency, Symmetry & Additivity Axioms"]
    end
    
    SHAP_ENGINE --> Computation
    
    Computation --> FACTOR_DECOMP["Feature Attribution Breakdown (SHAP Values)"]
    
    FACTOR_DECOMP --> POSITIVE["Risk-Increasing Drivers (+phi)<br/>• Anti-tTG IgA > 10 (+0.34)<br/>• Type 1 Diabetes (+0.28)<br/>• Chronic Diarrhea (+0.12)"]
    FACTOR_DECOMP --> NEGATIVE["Risk-Decreasing Offsets (-phi)<br/>• Normal Total IgA (-0.08)<br/>• Negative Family History (-0.05)"]
    
    POSITIVE --> FINAL_UI["Clinician-Facing Explanatory Visualization"]
    NEGATIVE --> FINAL_UI
```

---

## 2. Dominant Feature Importance Distribution (Diagram 16)

```mermaid
xychart-beta
    title "Mean Absolute SHAP Value |phi| Across Celiac Validation Cohort"
    x-axis ["Total IgA", "Type 1 Diabetes", "Sticky Stool", "Diarrhea", "Serum IgG", "Abdominal Pain", "Age", "Weight Loss"]
    y-axis "Mean |SHAP Value| (Impact on Model Output)" 0.0 --> 0.40
    bar [0.36, 0.31, 0.22, 0.19, 0.15, 0.11, 0.08, 0.05]
```

---

## 3. Mathematical Formulation of TreeSHAP

For a patient instance \(x\), the prediction \(f(x)\) is decomposed as an additive sum of feature attributions:

\[
f(x) = \phi_0 + \sum_{i=1}^{M} \phi_i(x)
\]

Where:
- \(\phi_0 = \mathbb{E}[f(x)]\): Base expected probability across the training distribution.
- \(\phi_i(x)\): The Shapley value for feature \(i\), defined as:
  \[
  \phi_i(x) = \sum_{S \subseteq F \setminus \{i\}} \frac{|S|!(|F| - |S| - 1)!}{|F|!} \left[ f_{S \cup \{i\}}(x_{S \cup \{i\}}) - f_S(x_S) \right]
  \]
- \(F\): Total feature set; \(S\): Subset of features excluding \(i\).

---

## 4. Clinical Significance & Physician Trust

1. **Verification of Biochemical Logic**: Clinicians can immediately observe whether the model is making decisions based on medically sound drivers (e.g., immunoglobulin levels and autoimmune comorbidities) rather than spurious background correlations.
2. **Actionable Workup Direction**: If the primary driver is `Type 1 Diabetes (+0.28)` combined with borderline `IgA`, the system directs the attending physician to screen for celiac enteropathy in accordance with pediatric and adult endocrine guidelines.
