# 02. Clinical Decision Support & Physician Review Queue

The **Clinical Decision Support (CDS)** module in GeneWise provides attending physicians, medical officers, and specialist consultants with a structured, verified workspace to review extracted laboratory measurements, evaluate acute abnormal thresholds, and record regulatory electronic sign-offs.

---

## 1. Clinical Review State Transition Workflow (Diagram 5)

```mermaid
stateDiagram-v2
    [*] --> Ingested: Laboratory Document Uploaded & Parsed
    
    Ingested --> TriagePending: AI Triaging Evaluates Abnormal Biomarkers
    
    state TriagePending {
        [*] --> Routine: Abnormal count = 0
        [*] --> Urgent: Abnormal count > 0 (Non-panic)
        [*] --> StatCritical: Critical panic flag (e.g. Glucose > 180, ALT > 200)
    }

    TriagePending --> InReview: Licensed Clinician Opens Case in CDS Queue
    
    state InReview {
        ReviewBiomarkers: Inspect numerical values & reference ranges
        ComparePaper: Verify against physical laboratory document
        AssessRisk: Check AI automated triaging advisory summary
    }

    InReview --> Approved: Attending Physician Signs Off (No escalation required)
    InReview --> Escalated: Attending Physician Dispatches to Specialist MDT

    state Escalated {
        SelectDept: Choose Endocrinology, Cardiology, Nephrology, etc.
        SelectReason: Document panic threshold or conflicting variance
        AppendNotes: Add specific clinical instructions
    }

    Approved --> ImmutableAudit: Generate HMAC-Signed Audit Record
    Escalated --> ImmutableAudit: Generate Specialist Escalation Record
    
    ImmutableAudit --> [*]: Case Closed in Queue
```

---

## 2. STAT Triage Prioritization Decision Logic (Diagram 6)

```mermaid
flowchart TD
    START(["Incoming Laboratory Report"]) --> PARSE["Extract Biomarkers (Value, Unit, Reference)"]
    PARSE --> CHECK_CRIT{"Any Value in Critical Panic Zone?<br/>(e.g. Glucose >= 180, HbA1c >= 8.5, tTG > 100)"}

    CHECK_CRIT -- "Yes" --> STAT["Assign: STAT CRITICAL (Red Flag)<br/>• Double-pulse radar ring<br/>• Placed at top of Clinician Queue<br/>• Immediate SMS/Push Alert"]
    CHECK_CRIT -- "No" --> CHECK_ABN{"Any Value Exceeds Normal Reference Range?<br/>(High or Low Flag)"}

    CHECK_ABN -- "Yes" --> URGENT["Assign: URGENT (Amber Flag)<br/>• Single-pulse badge<br/>• Priority clinical review within 24 hours"]
    CHECK_ABN -- "No" --> ROUTINE["Assign: ROUTINE (Teal Flag)<br/>• All biomarkers within reference intervals<br/>• Standard outpatient review"]

    STAT --> QUEUE["Clinician Review Queue"]
    URGENT --> QUEUE
    ROUTINE --> QUEUE
```

---

## 3. Specialist Escalation Routing Directory

When a patient case presents multi-morbidity or panic laboratory anomalies, the attending clinician can dispatch the case directly to specialized multi-disciplinary teams (MDT):

| Specialist Department | Primary Escalation Indicators | Sample Diagnostic Scenario |
|---|---|---|
| **Endocrinology & Diabetes Clinic** | HbA1c > 8.5%, Fasting Glucose > 180 mg/dL, elevated cortisol | Decompensated glycemic control with microvascular risk |
| **Gastroenterology & Celiac Service** | Anti-tTG IgA > 100 U/mL, EMA positive, severe hypoalbuminemia | Suspected Marsh 3 villous atrophy requiring duodenal biopsy |
| **Cardiology Acute Care** | Highly elevated cardiac troponin, NT-proBNP, severe dyslipidemia | Acute coronary syndrome risk or decompensated heart failure |
| **Hematology & Oncology** | Severe anemia (Hb < 7 g/dL), leukocytosis, abnormal ferritin | Suspected myeloproliferative disorder or hemochromatosis |
| **Nephrology & Renal Dialysis** | Serum Creatinine > 2.5 mg/dL, eGFR < 30 mL/min, proteinuria | Acute kidney injury (AKI) or progressive chronic kidney disease |
| **Internal Medicine MDT** | Complex presentation with multi-organ biochemical variance | Unexplained systemic inflammatory syndromes |

---

## 4. Regulatory Audit Records for Electronic Sign-Offs

In accordance with Section 11 of the **Digital Personal Data Protection (DPDP) Act 2023** and **HIPAA 45 CFR § 164.312(b)**:
- Every electronic approval records:
  1. Attending Clinician ID and verified identity (`attending_physician`).
  2. Timestamp (UTC) normalized across distributed clinical nodes (`signed_off_at`).
  3. Action code: `CLINICAL_SIGN_OFF` or `SPECIALIST_ESCALATION`.
  4. Exact JSON state of validated biomarkers at the instant of signature.
  5. Cryptographic HMAC-SHA256 checksum verifying record immutability (`AUDIT-REV-<uuid>` or `ESCALATE-REF-<uuid>`).

---

## 5. Dynamic Biomarker Count Guarantee

In previous iterations, case cards occasionally rendered `Biomarkers: 0` despite containing valid extracted tests due to static fallback fields.
In GeneWise AI v3.4+, biomarker counts are strictly computed dynamically from real database records:
$$\text{BiomarkerCount} = \text{len}(\text{report.measurements})$$
And on the frontend:
```typescript
const biomarkerCount = rep.measurement_count ?? (rep.measurements ? rep.measurements.length : 0);
```
This mathematical guarantee ensures that cases with extracted laboratory values (e.g. 4 serology tests for Rajesh Kumar MRN-92041) always display their genuine test volume across both list cards and detailed review panels.

---

## 6. Genetic Counselor Clinical Referral & Discovery Integration

Under the Clinical Support Network, attending clinicians and patients can seamlessly bridge acute decision-support with licensed genetics professionals:
- **Direct Portal Route**: `/clinical-support/find-counselor`
- **Verified Board Accreditations**: ABGC, NSGC, BGCI, GCRB, EBMG certified specialists.
- **Gene Loci Triaging**: Automatic matching by actionable genomic targets (`BRCA1`, `BRCA2`, `CFTR`, `LDLR`, `FBN1`, `HFE`, `GAA`, `G6PD`, `HTT`, `SMN1`, `DPYD`).
- **5-Step Doctor Preparation Brief**: Transmits a synthesized consultation guide covering 3-generation pedigrees, diagnostic panels, and top high-yield questions under zero raw DNA disclosure.
- **Protected Telehealth Appointments**: Direct booking of virtual consultations with encrypted WebRTC rooms (`meet.genewise.ai/telehealth/cgc-...`) and HMAC-verified audit tokens.
