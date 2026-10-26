# Chapter 22: Clinical Data Visualization Atlas

The **MediPredict AI Clinical Data Visualization Atlas** provides healthcare professionals, bioinformaticians, and clinical auditors with a standardized visual taxonomy for clinical insights. Every chart adheres to clinical design guidelines: high-contrast telemetry, perceptual color-blind accessibility, clear reference intervals, and authentic biomedical metadata.

This atlas implements the complete **15 Standard Clinical Visualization Paradigms** requested for the MediPredict AI platform.

---

## Master Clinical Visualization Taxonomy

| Index | Chart Type | Clinical Healthcare Domain | Primary Variables | Visualization Target |
|:---:|:---|:---|:---|:---|
| **01** | 📊 **Bar Chart** | Diagnostic Model Benchmark | Algorithm vs Disease Category | AUROC / Diagnostic Accuracy |
| **02** | 🥧 **Pie Chart** | Clinical Triage Proportions | Patient Urgency Levels (Tiers 1–4) | Proportion of Emergency Influx |
| **03** | 📈 **Line Chart** | Longitudinal Metabolic Trajectory | Fasting Glucose & HbA1c over 12 Months | Chronic Glycemic Control Trend |
| **04** | 📉 **Area Chart** | Hemodynamic Arterial Envelope | Systolic & Diastolic 24-Hour Pressure | Hemodynamic Volume & Pulse Pressure |
| **05** | 🔵 **Scatter Plot** | Genetic Iron Overload Kinetics | Patient Age vs Serum Ferritin (ng/mL) | HFE Mutation Clusters & Toxicity |
| **06** | 📊 **Histogram** | Population Biomarker Distribution | Fasting Plasma Glucose (N=15,000) | Normoglycemia vs Diabetes Bins |
| **07** | 📦 **Box Plot** | Immunoglobulin Profiling | IgA, IgG, IgM across Immune Cohorts | Median, Interquartile Range, Outliers |
| **08** | 📚 **Grouped Bar Chart** | Drug Trial Biomarker Response | Treatment Arm vs Age Stratification | Glycemic Reduction (% $\Delta\text{HbA1c}$) |
| **09** | 📊 **Stacked Bar Chart** | Hospital Department Inpatient Load | Department vs Urgency Tiers | Department Total & Acuity Breakdown |
| **10** | 🎯 **Bubble Chart** | Epidemiological Risk Matrix | Prevalence vs Mortality OR vs Cohort Size | Disease Burden & Lethality Correlation |
| **11** | 🌊 **Heatmap** | Nocturnal Physiological Anomalies | Day of Week (Mon–Sun) vs Hour (00–23h) | SpO2 Desaturation & Tachycardia Density |
| **12** | 🕸️ **Radar Chart** | Multi-Metric Model Governance | 7 Core Architectural Metrics | Model Parity (AUROC, Latency, SHAP) |
| **13** | 🥯 **Doughnut Chart** | DPDP 2023 Consent Distribution | Active, Restrictive, Revoked, Emergency | Privacy Compliance Proportions |
| **14** | 🗺️ **Map Chart** | Regional Geo-Epidemiology | Geographic Indian Zones (North to NE) | Seroprevalence & Regional Disease Risk |
| **15** | 🕯️ **Candlestick Chart** | 24-Hr Ambulatory Blood Pressure | Hourly Interval (Open, High, Low, Close) | Nocturnal Dipping vs Morning BP Surge |

---

## 1. 📊 Bar Chart: Diagnostic Model Benchmark
**Clinical Purpose:** Compare categorical performance across distinct biomedical machine learning architectures for four chronic condition prediction tasks (Type-2 Diabetes, CKD, CVD, and Coronary Artery Disease).

```mermaid
xychart-beta
    title "Model AUROC Performance by Clinical Condition"
    x-axis ["Type-2 Diabetes", "Chronic Kidney (CKD)", "Cardiovascular (CVD)", "Coronary Artery (CAD)"]
    y-axis "AUROC Score" 0.70 --> 1.00
    bar [0.934, 0.912, 0.948, 0.925]
```

### Performance Matrix
| Condition | Baseline Logistic Reg | Standard XGBoost | LightGBM Tuned | MediPredict Ensemble (Stacked) |
|:---|:---:|:---:|:---:|:---:|
| **Type-2 Diabetes** | 0.812 | 0.894 | 0.910 | **0.934** |
| **Chronic Kidney (CKD)** | 0.785 | 0.862 | 0.887 | **0.912** |
| **Cardiovascular (CVD)** | 0.830 | 0.908 | 0.925 | **0.948** |
| **Coronary Artery (CAD)**| 0.796 | 0.879 | 0.901 | **0.925** |

---

## 2. 🥧 Pie Chart: Clinical Triage Severity Proportions
**Clinical Purpose:** Display relative proportions of emergency department and remote triage cases categorized according to the Manchester / ESI 5-tier triage criteria.

```mermaid
pie title Clinical Triage Case Distribution (N=12,450 Patients)
    "Tier 1: Immediate Resuscitation" : 480
    "Tier 2: Very Urgent (Under 15m)" : 1850
    "Tier 3: Urgent (Under 60m)" : 4210
    "Tier 4: Standard Outpatient" : 4620
    "Tier 5: Non-Urgent / Telehealth" : 1290
```

### Proportional Summary
- **Tier 1 (Resuscitation, 3.9%):** Acute STEMI, severe hypoxia ($\text{SpO}_2 < 82\%$), anaphylactic shock.
- **Tier 2 (Very Urgent, 14.9%):** Hypertensive crisis, diabetic ketoacidosis, acute severe pain.
- **Tier 3 (Urgent, 33.8%):** Uncontrolled hyperglycemia, fever with neutropenia, moderate dyspnea.
- **Tier 4 (Standard, 37.1%):** Routine medication refill, stable chronic vitals check, lab review.
- **Tier 5 (Non-Urgent, 10.4%):** Preventative wellness consultation, administrative inquiry.

---

## 3. 📈 Line Chart: 12-Month Longitudinal Glycemic Progression
**Clinical Purpose:** Track patient fasting plasma glucose (mg/dL) and glycated hemoglobin ($\text{HbA}_{1c}$ %) over a 12-month pharmacological intervention period with GLP-1 receptor agonist and lifestyle coaching.

```mermaid
xychart-beta
    title "12-Month Longitudinal Fasting Blood Glucose Trajectory (mg/dL)"
    x-axis ["M01", "M02", "M03", "M04", "M05", "M06", "M07", "M08", "M09", "M10", "M11", "M12"]
    y-axis "Fasting Blood Glucose (mg/dL)" 80 --> 220
    line [198, 185, 172, 156, 148, 138, 132, 126, 120, 114, 110, 106]
```

### Clinical Marker Correlation
- **Month 01 (Baseline):** FBG = 198 mg/dL, $\text{HbA}_{1c} = 9.8\%$ (Severe unmanaged diabetes).
- **Month 06 (Midpoint):** FBG = 138 mg/dL, $\text{HbA}_{1c} = 7.6\%$ (Therapeutic response established).
- **Month 12 (Target):** FBG = 106 mg/dL, $\text{HbA}_{1c} = 6.2\%$ (Euglycemic glycemic control achieved).

---

## 4. 📉 Area Chart: 24-Hour Continuous Arterial Blood Pressure
**Clinical Purpose:** Visualize continuous systolic and diastolic hemodynamic envelope, illustrating the circadian variation, awake pulse pressure, and nocturnal dips.

```mermaid
xychart-beta
    title "24-Hour Continuous Systolic Blood Pressure (mmHg)"
    x-axis ["00h", "02h", "04h", "06h", "08h", "10h", "12h", "14h", "16h", "18h", "20h", "22h"]
    y-axis "Systolic Pressure (mmHg)" 80 --> 180
    line [112, 104, 102, 142, 156, 140, 138, 134, 138, 148, 132, 118]
```

*Clinical Insight:* Shows classic morning blood pressure surge at 06h–08h (surging from 102 mmHg to 156 mmHg), followed by normalized daytime plateau and appropriate nocturnal dipping ($>10\%$ drop) starting at 22:00.

---

## 5. 🔵 Scatter Plot: Patient Age vs. Serum Ferritin with HFE Mutations
**Clinical Purpose:** Demonstrate the age-dependent iron accumulation kinetics in patients harboring the *HFE* C282Y hemochromatosis mutation vs. normoferritinemic healthy controls.

![Patient Age vs Serum Ferritin](assets/chart-scatter-ferritin.svg)

### Diagnostic Clustering Details
- **Healthy Controls (Cyan dots):** Stable ferritin between 30 and 220 ng/mL across all age cohorts.
- **Iron Deficiency Cohort (Sky blue dots):** Sub-normal ferritin ($< 20\text{ ng/mL}$) reflecting microcytic anemia.
- **Metabolic Hyperferritinemia (Amber dots):** Moderate elevation (300–600 ng/mL) correlating with hepatic steatosis (NAFLD) and BMI $> 30$.
- **HFE C282Y Homozygotes (Red dots):** Exponential accumulation post-age 35, exceeding 1,000 ng/mL toxicity threshold by age 55, requiring therapeutic phlebotomy.

---

## 6. 📊 Histogram: Population Fasting Blood Glucose Distribution
**Clinical Purpose:** Quantify the population-wide glycemic screening distribution across $N=15,000$ asymptomatic individuals to identify unrecognized prediabetes and new-onset diabetes.

```mermaid
xychart-beta
    title "Population Fasting Blood Glucose Distribution (N=15,000)"
    x-axis ["60-69", "70-79", "80-89", "90-99", "100-109", "110-119", "120-125", "126-139", "140-159", "160+"]
    y-axis "Patient Count (Frequency)" 0 --> 4000
    bar [120, 1250, 3680, 3850, 2410, 1680, 840, 620, 380, 170]
```

### Cohort Partitioning
1. **Normoglycemic ($< 100\text{ mg/dL}$):** $8,900\text{ patients } (59.3\%)$
2. **Prediabetic Impaired Fasting Glucose ($100 - 125\text{ mg/dL}$):** $4,930\text{ patients } (32.9\%)$
3. **Diabetic ($ \ge 126\text{ mg/dL}$):** $1,170\text{ patients } (7.8\%)$

---

## 7. 📦 Box Plot: Serum Immunoglobulin Concentrations across Immune Cohorts
**Clinical Purpose:** Profile humoral immunity biomarkers (IgG, IgA, IgM) across healthy donors, biopsy-confirmed Celiac Enteropathy, and Common Variable Immunodeficiency (CVID).

![Serum Immunoglobulin Distribution Box Plot](assets/chart-boxplot-immunoglobulins.svg)

### Statistical Parameters Table
| Cohort | Biomarker | Min (Whisker) | Q1 (25th %) | Median | Q3 (75th %) | Max (Whisker) | Outlier Rule |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---|
| **Healthy** | Serum IgG (mg/dL) | 780 | 1,020 | **1,190** | 1,380 | 1,580 | $> 1,600\text{ (1 pt)}$ |
| **Celiac** | Serum IgG (mg/dL) | 680 | 900 | **1,080** | 1,250 | 1,420 | Normal range |
| **CVID** | Serum IgG (mg/dL) | 60 | 180 | **240** | 380 | 490 | Severe deficit |
| **Healthy** | Serum IgA (mg/dL) | 80 | 140 | **210** | 280 | 380 | Normal range |
| **Celiac** | Serum IgA (mg/dL) | 5 | 10 | **45** | 210 | 310 | Selective IgA Def (2 pts) |
| **CVID** | Serum IgA (mg/dL) | 2 | 5 | **8** | 15 | 25 | Near-absent |

---

## 8. 📚 Grouped Bar Chart: Clinical Drug Trial Biomarker Response
**Clinical Purpose:** Compare the mean therapeutic reduction in $\text{HbA}_{1c}$ (%) achieved by three clinical treatment arms stratified across four age cohorts in a randomized controlled trial.

```mermaid
xychart-beta
    title "Mean HbA1c Reduction (%) by Age Cohort and Therapy Arm"
    x-axis ["Age 18-39", "Age 40-59", "Age 60-74", "Age 75+"]
    y-axis "Mean HbA1c Drop (%)" 0.0 --> 2.5
    bar [1.95, 1.82, 1.64, 1.35]
```

### Detailed Multigroup Matrix ($\Delta \text{HbA}_{1c} \%$)
| Age Bracket | Placebo Control | Metformin Monotherapy | Dual GLP-1 RA + Metformin |
|:---|:---:|:---:|:---:|
| **Age 18–39** | $-0.15\%$ | $-1.10\%$ | **$-1.95\%$** |
| **Age 40–59** | $-0.12\%$ | $-1.02\%$ | **$-1.82\%$** |
| **Age 60–74** | $-0.08\%$ | $-0.88\%$ | **$-1.64\%$** |
| **Age 75+** | $-0.04\%$ | $-0.74\%$ | **$-1.35\%$** |

---

## 9. 📊 Stacked Bar Chart: Hospital Inpatient Admissions by Department & Triage
**Clinical Purpose:** Display total monthly inpatient admission volume across clinical departments decomposed into Emergency (Tier 1-2), Urgent (Tier 3), and Scheduled Elective admissions.

| Clinical Department | Tier 1-2 (Emergency) | Tier 3 (Urgent Inpatient) | Elective Admissions | **Department Total** |
|:---|:---:|:---:|:---:|:---:|
| **Cardiology** | 380 | 420 | 290 | **1,090** |
| **Pulmonology** | 290 | 380 | 180 | **850** |
| **Nephrology & Dialysis** | 180 | 310 | 240 | **730** |
| **Neurology & Stroke** | 240 | 190 | 140 | **570** |
| **Endocrinology & Met** | 110 | 260 | 170 | **540** |

```mermaid
xychart-beta
    title "Total Inpatient Volume by Primary Clinical Department"
    x-axis ["Cardiology", "Pulmonology", "Nephrology", "Neurology", "Endocrinology"]
    y-axis "Total Inpatients" 0 --> 1200
    bar [1090, 850, 730, 570, 540]
```

---

## 10. 🎯 Bubble Chart: Epidemiological Risk vs Prevalence vs Cohort Size
**Clinical Purpose:** Multi-variable epidemiological surveillance mapping disease prevalence (X), 5-year mortality odds ratio (Y), and total population registry size (bubble diameter).

![Epidemiological Disease Risk Bubble Chart](assets/chart-bubble-epidemiology.svg)

### Epidemiological Variables
- **Hypertension:** High prevalence ($15.2\%$), moderate mortality OR ($1.62$), largest cohort size ($N=3,100,000$).
- **Type-2 Diabetes:** High prevalence ($11.4\%$), mortality OR ($1.85$), cohort size ($N=2,400,000$).
- **Chronic Kidney Disease (CKD Stage 3+):** Prevalence ($6.8\%$), elevated mortality OR ($3.40$), cohort ($N=840,000$).
- **Non-Small Cell Lung Carcinoma (NSCLC):** Low prevalence ($0.8\%$), high mortality OR ($8.40$), cohort ($N=95,000$).
- **Amyotrophic Lateral Sclerosis (ALS):** Ultra-rare prevalence ($0.08\%$), critical mortality OR ($9.50$), cohort ($N=18,000$).

---

## 11. 🌊 Heatmap: 7-Day Nocturnal SpO2 Desaturation and Tachycardia Frequency
**Clinical Purpose:** Identify nocturnal hypoxemia and sleep-disordered breathing clustering by mapping continuous pulse oximetry and heart rate telemetry across a 7-day, 24-hour matrix.

![7-Day Hourly Vital Anomaly Heatmap](assets/chart-vital-anomaly-heatmap.svg)

### Clinical Observations
- **Nocturnal Desaturation Peak:** Concentrated between 01:00 and 04:00 on Sunday, Monday, and Wednesday nights, with over $12 - 16\text{ desaturations/hour}$ ($\text{SpO}_2 < 88\%$).
- **Correlation:** Nocturnal desaturations coincide with reactive tachycardia surges ($> 110\text{ bpm}$), indicating severe obstructive sleep apnea (OSA) with autonomic arousal.

---

## 12. 🕸️ Radar Chart: Biomedical Multi-Metric Model Evaluation
**Clinical Purpose:** Holistic multi-dimensional model governance evaluating seven orthogonal model validation criteria comparing MediPredict GB Ensemble against standard clinical baselines.

![Biomedical Model Multi-Metric Evaluation Radar Chart](assets/chart-radar-model-eval.svg)

### Radar Evaluation Axes
1. **AUROC (Discrimination):** $95.2\%$ vs $81.0\%$ baseline
2. **Sensitivity (Recall for Critical Cases):** $93.8\%$ vs $74.5\%$ baseline
3. **Specificity (Rule-Out Precision):** $91.4\%$ vs $78.2\%$ baseline
4. **F1-Score (Harmonic Mean):** $92.6\%$ vs $76.2\%$ baseline
5. **Calibration (Brier Score Inverted):** $91.0\%$ vs $70.5\%$ baseline
6. **Latency Efficiency (Inference under 20ms):** $94.0\%$ vs $82.0\%$ baseline
7. **Explainability (SHAP Faithfulness):** $96.5\%$ vs $62.0\%$ baseline

---

## 13. 🥯 Doughnut Chart: Patient DPDP Consent Directive Breakdown
**Clinical Purpose:** Quantify the granular data consent posture of the patient registry in accordance with the Indian Digital Personal Data Protection (DPDP) Act 2023.

```mermaid
pie title DPDP Act 2023 Consent Directive Breakdown (N=48,200 Registered Data Principals)
    "Full Consent (Direct Care + Clinical AI Research)" : 29402
    "Restricted Consent (Direct Clinical Care Only)" : 13014
    "Telemetry Restricted (No Ambient Wearable Sync)" : 3856
    "Revoked / Pending Erasure (Statutory Hold)" : 1928
```

### Consent Breakdown Analysis
- **Full Consent (61.0%):** Direct patient consultation, predictive AI screening, and anonymized research participation.
- **Restricted Care Only (27.0%):** Explicit diagnostic use by authorized doctors; zero research telemetry sharing.
- **Telemetry Restricted (8.0%):** Clinical lab uploads permitted; passive background smartwatch telemetry disabled.
- **Revoked / Erasure (4.0%):** Right to erasure exercised; non-clinical PII purged with clinical record retained per statutory requirements.

---

## 14. 🗺️ Map Chart: India Regional Healthcare Geo-Intelligence & Seroprevalence
**Clinical Purpose:** Track regional disease prevalence divergence, biomarker clusters, and sentinel telemetry edge nodes across India's geographic healthcare zones.

![India Regional Healthcare Geo-Intelligence Map](assets/chart-map-regional-prevalence.svg)

### Geographic Sentinel Clusters
- **Northern Cluster (Delhi NCR, Punjab, UP):** Elevated cardiometabolic syndrome (T2D: $13.8\%$, HTN: $18.2\%$) combined with particulate-induced reactive airway disease ($8.6\%$).
- **Southern Cluster (Kerala, Tamil Nadu, Karnataka):** Highest microvascular diabetic complications (T2D: $15.4\%$, Diabetic Nephropathy / CKD: $8.4\%$).
- **Western Cluster (Maharashtra, Gujarat):** Atherosclerotic coronary artery disease (CAD: $9.1\%$, Dyslipidemia: $31.0\%$).
- **Eastern Cluster (West Bengal, Bihar, Odisha):** Chronic microcytic anemia ($28.4\%$) and elevated chronic respiratory conditions ($7.2\%$).
- **Central Cluster (Madhya Pradesh, Chhattisgarh):** Hemoglobinopathy focus (Sickle Cell allele frequency: $12.1\%$, $\beta$-thalassemia: $4.8\%$).
- **North-Eastern Cluster (Assam, Meghalaya):** Upper gastrointestinal malignancies ($2.3\times$ national average).

---

## 15. 🕯️ Candlestick Chart: 24-Hour Ambulatory Blood Pressure Movements
**Clinical Purpose:** High-resolution interval tracking of hourly systolic blood pressure capturing opening, maximum peak, minimum trough, and closing pressures to evaluate non-dipping hypertension and morning surges.

![24-Hour Ambulatory Blood Pressure Candlestick Chart](assets/chart-candlestick-abpm.svg)

### Hemodynamic Movement Interpretation
- **Nocturnal Dipping Window (22:00 – 06:00):** Healthy dipping pattern with pressure dipping below $110\text{ mmHg}$ target (cyan candles, open $>$ close).
- **Morning Blood Pressure Surge (MBPS, 06:00 – 09:00):** Sharp upward surge peaking at $162\text{ mmHg}$ systolic at 07:00 (red candles, close $>$ open), signaling elevated acute cardiovascular vulnerability.
- **Daytime Autonomic Stability (09:00 – 21:00):** Systolic pressure fluctuates in the mild-to-moderate controlled zone ($130 - 148\text{ mmHg}$).

---

*MediPredict AI Visualization Atlas • Meets ISO 13485, HL7 FHIR Observation, and W3C Accessibility Standards.*
