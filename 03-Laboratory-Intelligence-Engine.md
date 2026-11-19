# 03. Laboratory Intelligence & Biomarker Extraction Engine

The **Laboratory Intelligence Engine** ingests physical or digital laboratory test reports (PDF, PNG, JPG, CSV), extracts individual biomarker names, observed values, measurement units, and reference ranges, and calculates statistical anomaly flags against physiological standard baselines.

---

## 1. Laboratory Ingestion & Extraction Pipeline (Diagram 7)

```mermaid
flowchart TD
    FILE["Uploaded Laboratory Document<br/>(PDF, PNG, JPG, CSV, Text)"] --> MAGIC["Magic-Byte Signature Inspection<br/>(Rejects MZ, ELF, Script, Non-Image)"]
    
    MAGIC --> VIRUS["Size & Path Traversal Validation<br/>(Max 15MB, UUIDv4 storage key)"]
    
    VIRUS --> OCR["Optical Character Recognition & Text Layer Extraction<br/>(PyMuPDF / Tesseract OCR)"]
    
    OCR --> NORMALIZER["Biomedical Text Normalizer<br/>(Tokenization, Case Unification, Whitespace Scrubbing)"]
    
    NORMALIZER --> REGEX["Biomarker Pattern Extraction<br/>Regex & Named Entity Recognition (NER)"]
    
    subgraph Parsing["Entity Extraction"]
        T_NAME["Test Name<br/>(e.g. Fasting Blood Glucose)"]
        T_VAL["Observed Numerical Value<br/>(e.g. 186.4)"]
        T_UNIT["Measurement Unit<br/>(e.g. mg/dL, g/L, %)"]
        T_REF["Reference Interval<br/>(e.g. 70.0 - 99.0 mg/dL)"]
    end
    
    REGEX --> Parsing
    
    Parsing --> VALIDATE["Clinical Range Normalization & Evaluation"]
    
    VALIDATE --> CALC_CONF["Extraction Confidence Calculation<br/>Score = F(Token Match, Unit Validity, Range Structure)"]
    
    CALC_CONF --> FLAG_ENGINE["Anomaly & Panic Threshold Engine"]
    
    FLAG_ENGINE --> STORAGE["Persist in DB with RLS Isolation<br/>(Table: laboratory_measurements)"]
```

---

## 2. Supported Biomarker Categories & Reference Ranges

| Category | Representative Biomarkers | Standard Reference Interval | Clinical Panic / Abnormal Threshold |
|---|---|---|---|
| **Metabolic & Glycemic** | Fasting Blood Glucose | 70.0 – 99.0 mg/dL | < 50 mg/dL (Hypoglycemia) or > 180 mg/dL |
| | Hemoglobin A1c (HbA1c) | 4.0 – 5.6 % | > 8.5 % (Severe Hyperglycemia) |
| **Renal Function** | Serum Creatinine | 0.6 – 1.2 mg/dL | > 2.0 mg/dL (Acute Renal Dysfunction) |
| | Blood Urea Nitrogen (BUN) | 7.0 – 20.0 mg/dL | > 40.0 mg/dL |
| | Estimated GFR (eGFR) | > 90 mL/min/1.73m² | < 30 mL/min/1.73m² (Stage 4/5 CKD) |
| **Hepatic Function** | Alanine Aminotransferase (ALT) | 7 – 56 U/L | > 150 U/L (Marked Transaminitis) |
| | Aspartate Aminotransferase (AST) | 10 – 40 U/L | > 120 U/L |
| | Total Bilirubin | 0.1 – 1.2 mg/dL | > 2.5 mg/dL (Jaundice Threshold) |
| **Serology & Immunology** | Anti-Tissue Transglutaminase (tTG-IgA) | 0.0 – 10.0 U/mL | > 100.0 U/mL (>10x Upper Limit of Normal) |
| | Total Serum Immunoglobulin A (IgA) | 0.8 – 3.0 g/L | < 0.2 g/L (Selective IgA Deficiency) |
| **Iron Studies** | Serum Ferritin | 30 – 300 ng/mL | > 800 ng/mL (Iron Overload / Hemochromatosis) |
| | Transferrin Saturation Index | 20 – 50 % | > 60 % |

---

## 3. Fasting Glucose Reference Distribution Chart (Diagram 8)

```mermaid
xychart-beta
    title "Fasting Plasma Glucose (mg/dL) Risk Stratification Tiers"
    x-axis ["Severe Hypo", "Physiological Normal", "Pre-Diabetes (IFG)", "Clinical Diabetes", "Panic Hyperglycemia"]
    y-axis "Observed Blood Glucose Level (mg/dL)" 40 --> 220
    bar [45, 88, 114, 142, 195]
```

---

## 5. Biomarker Verification & Correction Audit Trail

When laboratory reports are parsed, the system records immutable provenance for each biomarker:
- **`original_value` & `original_unit`**: Preserves the exact machine-extracted OCR result regardless of subsequent clinician corrections.
- **`previous_value` & `change_pct` ($\Delta\%$)**: Automatically looked up against patient's prior laboratory records in PostgreSQL. Velocity deltas are calculated as:
  $$\Delta\% = \frac{\text{Value}_{\text{current}} - \text{Value}_{\text{previous}}}{\text{Value}_{\text{previous}}} \times 100\%$$
- **Verification States**: `pending`, `verified`, `corrected`, `uncertain`, and `rejected`.
- **Audit Trail**: Every modification captures `verified_by`, `verified_at` (UTC ISO-8601), and optional clinical calibration notes.

---

## 6. Longitudinal Trajectory & Clinical Guideline Grounding

The engine provides multi-interval longitudinal trajectory visualization (30D, 3M, 6M, 12M, ALL) with:
1. **Shaded Physiological Reference Intervals**: Target zones visually bounded by `reference_low` and `reference_high`.
2. **Velocity Badges**: Trend indicators showing increasing, decreasing, or stable trajectories.
3. **Grounded Medical Evidence Sources**:
   - **ACG 2023 Guidelines** (PMID: 36637387): Celiac Disease Serology & Endoscopic Duodenal Biopsy protocols.
   - **ADA 2024 Standards** (PMID: 38078580): Glycemic thresholds for prediabetes and diabetes.
   - **AHA/ACC 2019 Guidelines** (PMID: 30423393): Primary and secondary lipid prevention thresholds.
   - **KDIGO 2024 Guidelines** (PMID: 38490803): Chronic Kidney Disease eGFR stratification.
   - **CAP 2022 Standards** (PMID: 29194215): Laboratory accreditation and reference interval verification.
