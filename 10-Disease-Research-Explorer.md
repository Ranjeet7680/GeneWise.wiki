# 10. Disease Research Explorer & Guideline Mapping

The **Disease Research Explorer** provides healthcare practitioners and patients with curated, evidence-backed summaries of human pathologies, etiology, diagnostic criteria, differential considerations, and international clinical guideline mapping.

---

## 1. Clinical Guideline & Pathology Knowledge Graph (Diagram 21)

```mermaid
flowchart TD
    DISEASE["Disease Pathology Profile<br/>(e.g. Celiac Disease / Enteropathy)"] --> ETIOLOGY["Etiology & Immunogenetics<br/>• Dietary Gluten Trigger (Gliadin peptides)<br/>• HLA-DQ2.5 & HLA-DQ8 Heterodimers"]

    DISEASE --> DIAGNOSTICS["Gold Standard Diagnostic Pathway"]

    subgraph Diagnostics["Diagnostic Protocol"]
        SEROLOGY["Step 1: Quantitative Anti-tTG IgA + Total IgA"]
        EMA["Step 2: Anti-Endomysial IgA (Confirmatory)"]
        BIOPSY["Step 3: Esophagogastroduodenoscopy (EGD)<br/>Duodenal Mucosal Biopsy (Marsh 1-3c)"]
        GENETICS["Step 4: HLA Genotyping (Rule-Out Utility)"]
        
        SEROLOGY --> EMA --> BIOPSY
        SEROLOGY -.-> GENETICS
    end

    DIAGNOSTICS --> Diagnostics

    DISEASE --> GUIDELINES["Mapped Clinical Society Guidelines"]

    subgraph Guidelines["International Practice Guidelines"]
        ACG["ACG 2023 Guidelines (Am J Gastroenterol)"]
        ESPGHAN["ESPGHAN Pediatric Criteria (J Pediatr Gastroenterol)"]
        NICE["NICE Guideline NG20 (UK National Guidance)"]
    end

    GUIDELINES --> Guidelines
```

---

## 2. Celiac vs Non-Celiac Gluten Sensitivity Differential (Diagram 22)

```mermaid
flowchart TD
    PATIENT(["Patient Presenting with Gluten-Related Symptoms"]) --> SCREEN["Perform Anti-tTG IgA + Total Serum IgA"]

    SCREEN --> RESULTS{"Serology Results"}

    RESULTS -- "tTG-IgA > 10x ULN" --> HIGH_POS["Highly Positive Serology<br/>• Confirm with EMA<br/>• Proceed to Duodenal Biopsy<br/>• Diagnosis: Celiac Disease"]

    RESULTS -- "tTG-IgA Normal + Total IgA Low (< 0.2 g/L)" --> IGA_DEF["Selective IgA Deficiency Detected<br/>• Order IgG-based Serology (tTG-IgG / DGP-IgG)<br/>• Rule out False-Negative Celiac"]

    RESULTS -- "tTG-IgA Normal + Total IgA Normal" --> SERO_NEG["Seronegative Pathway<br/>• Evaluate Wheat Allergy (Specific IgE / Prick Test)<br/>• Consider Non-Celiac Gluten Sensitivity (NCGS)<br/>• Evaluate Irritable Bowel Syndrome (IBS / FODMAPs)"]
```

---

## 3. Curated Disease Registry Categories

| Indication | Specialty | Hallmarking Biomarkers | Published Guideline Reference |
|---|---|---|---|
| **Celiac Disease** | Gastroenterology | Anti-tTG IgA, Total IgA, EMA-IgA | ACG 2023 (PMID: 36598285) |
| **Type 2 Diabetes Mellitus** | Endocrinology | Fasting Plasma Glucose, HbA1c | ADA Standards of Care 2024 (PMID: 38078580) |
| **Hereditary Hemochromatosis** | Hepatology / Genetics | Transferrin Saturation, Ferritin, HFE C282Y | AASLD Practice Guidance 2024 (PMID: 32924151) |
| **Hashimoto Thyroiditis** | Endocrinology | TSH, Free T4, Anti-TPO Antibodies | ATA Hypothyroidism Guidelines |
| **Chronic Kidney Disease (CKD)** | Nephrology | eGFR, Serum Creatinine, Urine Albumin-Creatinine Ratio (uACR) | KDIGO 2024 Clinical Practice Guideline |
| **Metabolic Dysfunction-Associated Steatohepatitis (MASH)** | Hepatology | ALT, AST, FIB-4 Index, Controlled Attenuation Parameter (CAP) | AASLD / EASL Consensus Guidelines |
