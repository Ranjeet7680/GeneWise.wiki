# Chapter 25: Wireframes & Mock Diagrams of the Proposed Solution

This chapter provides the complete architectural wireframes, structural layout blueprints, user journey flowcharts, and production mock diagrams for **GeneWise (MediPredict AI)**. It details the human-centered, clinical-grade interface design engineered under our custom **Clinical Calm** design system to ensure zero cognitive overload during acute medical decision-making.

---

## 1. Executive UX Philosophy & Design Standards

| Design Pillar | Standard / Specification | Engineering Implementation |
|:---|:---|:---|
| **Design System** | **Clinical Calm v2.4** | Token-based theming (light `#f8fafc` / dark `#0c181f`), high-contrast clinical teal `#00635e`, slate neutrals, and glassmorphic telemetry cards. |
| **Accessibility Compliance** | **WCAG 2.1 Level AA** | Minimum 4.5:1 text contrast ratio, keyboard navigation trapping, ARIA live-regions for telemetry broadcasts, and screen-reader clinical semantics. |
| **Responsive Grid Topology** | 12-Column Fluid Fluidic Breakpoints | Mobile (390px–480px), Tablet (768px–1024px), Desktop / ICU Workstation (1440px–2560px). |
| **Cognitive Ergonomics** | Manchester & ESI Triage Color Coding | High-urgency physiological alerts (red/amber) constrained to dedicated telemetry HUDs to prevent alarm fatigue. |
| **Multilingual Typography** | Devanagari, Bengali, Tamil, Telugu, Gurmukhi | Unicode 15.0 font fallbacks (`Noto Sans`, `Inter`, `JetBrains Mono` for lab biomarker telemetry). |

---

## 2. Global Information Architecture & Screen Flow Diagram

The following mock flow diagram models the complete end-to-end user navigation journey across patient, clinician, and researcher roles:

```mermaid
flowchart TD
    subgraph Ingress["Ingress & Authentication"]
        A["Landing Page & Hero<br/>(Educational Pedigree Preview)"] --> B{"Authentication Portal"}
        B -->|Biometric WebAuthn / FIDO2| C["Clinician Command Workspace"]
        B -->|Patient Sign-In / Passkey| D["Patient Health Portal"]
    end

    subgraph ClinicianFlow["Clinician Command & Triage Architecture"]
        C --> C1["ICU Ward 4B Telemetry Hub<br/>(Real-Time ECG Node #409)"]
        C --> C2["STAT Decision Review Queue<br/>(Panic Lab Value Sign-Off)"]
        C --> C3["Preconception Specialist Referral Vault"]
    end

    subgraph PatientFlow["Patient & Family Genetics Suite"]
        D --> D1["3-Generation Interactive Pedigree Tree<br/>(AD/AR/X-Linked Risk Modeling)"]
        D --> D2["Clinical Lab Report AI Analyzer<br/>(PDF/OCR Biomarker Extractor)"]
        D --> D3["Multilingual Voice Assistant<br/>(13 Indian Languages + Bi-LSTM)"]
        D --> D4["Genomics Learning Academy<br/>(12 CME Accredited Tracks)"]
        D --> D5["3D Cryo-EM Protein Structure Viewer<br/>(CFTR 7q31.2 & TP53)"]
    end

    subgraph Governance["Zero-Trust Security & Governance"]
        C2 --> G1["HMAC-SHA256 Audit Trail"]
        D1 --> G2["DPDP Act 2023 Consent Vault"]
        D3 --> G3["Emergency Triage SOS Interceptor (112/108)"]
    end
```

---

## 3. High-Fidelity Blueprint Wireframes (ASCII Schematics)

### Wireframe 1: Clinician Analytics & Telemetry Command Center (Desktop 1440px)

```text
+-----------------------------------------------------------------------------------------------------------------------------+
| [GW LOGO] GeneWise Clinician Portal  |  Ward 4B: Transducer Node #409  |  [Status: LIVE STREAM]  |  Dr. V. Sharma (Cardio)  |
+-----------------------------------------------------------------------------------------------------------------------------+
| PATIENT BANNER: Rajesh Patel (48M) | MRN: #GW-8821-IN | Blood Group: B+ | Allergy: Penicillin | Triage: STAT / Priority 1   |
+-----------------------------------------------------------------------------------------------------------------------------+
|                                           |                                                           |                     |
|  REAL-TIME PHYSIOLOGICAL TELEMETRY HUD   |  CLINICAL LABORATORY & CDS TRIAGE                         |  GENOMIC RISK RAIL  |
|                                           |                                                           |                     |
|  +-------------------------------------+  |  +-----------------------------------------------------+  |  [Heredity Summary] |
|  | LEAD II CONTINUOUS ECG (Waveform)   |  |  | RECENT LAB REPORT: Comprehensive Metabolic (SMA-20) |  |  Pedigree Depth:    |
|  | ~~/--\~~~/--\~~~/--\~~~ 74 BPM      |  |  | Uploaded: Today 08:30 IST | Verified: Dr. Mehta     |  |  3 Generations      |
|  | ST Segment: Normal (0.08 mV)        |  |  +-----------------------------------------------------+  |  Carrier Flags:     |
|  +-------------------------------------+  |  | BIOMARKER       | RESULT    | REF RANGE  | STATUS    |  |  * HBB Beta-Thal    |
|                                           |  | HbA1c           | 8.4 %     | 4.0 - 5.6  | [HIGH]    |  |  * HLA-DQ2/8 Celiac |
|  +-------------------------------------+  |  | Fasting Glucose | 168 mg/dL | 70 - 99    | [HIGH]    |  |                     |
|  | PLETHYSMOGRAPHY & SpO2 MONITOR      |  |  | Serum Creatine  | 1.14 mg/dL| 0.7 - 1.2  | [NORMAL]  |  [Bi-LSTM Forecast] |
|  | ~~~^~~~^~~~^~~~^~~~ 98.6% Saturation|  |  | eGFR (Race-Free)| 82 mL/min | > 60       | [STAGE 2] |  | 90-Day Trajectory:  |
|  | Pulse Rate: 72 bpm | PI: 4.2%       |  |  +-----------------------------------------------------+  |  HbA1c Projected:   |
|  +-------------------------------------+  |                                                           |  7.6% (-0.8% with   |
|                                           |  [CDS ACTIONS]                                            |   Lifestyle Tier 1) |
|  +-------------------------------------+  |  [ Electronic Sign-off ]  [ Escalate to MDT ]  [ Print ]  |                     |
|  | NIBP BLOOD PRESSURE ENVELOPE        |  |                                                           |  [Counselor Match]  |
|  | 126 / 81 mmHg (MAP: 96 mmHg)       |  |  [AI GROUNDING] Grounded in ADA 2024 Standards of Care    |  14 Verified NSGC   |
|  | Historical Trend: Stable            |  |  PMID: 38078652 (PubMed Central Validated)                |  Counselors Nearby  |
|  +-------------------------------------+  |                                                           |  [ Book Consult ]   |
|                                           |                                                           |                     |
+-----------------------------------------------------------------------------------------------------------------------------+
| FOOTER: Indian DPDP Act 2023 Compliant | HIPAA Section 164.312 Verified | Cryptographic Audit Digest: 8f9b...a12c | Ping: 42ms |
+-----------------------------------------------------------------------------------------------------------------------------+
```

---

### Wireframe 2: 3-Generation Pedigree Tree & Genetic Risk Intelligence Studio

```text
+-----------------------------------------------------------------------------------------------------------------------------+
| [<- Back to Health Hub]  |  Family Pedigree Studio: 3-Generation Hereditary Map  |  [Save Tree]  [Export SVG]  [Referral]   |
+-----------------------------------------------------------------------------------------------------------------------------+
| TOOLBAR: [ + Add Parent ] [ + Add Sibling ] [ + Add Offspring ] [ Consanguinity Link ] [ Autosomal Mode ] [ Zoom: 100% ]   |
+-----------------------------------------------------------------------------------------------------------------------------+
|                                                                                                                             |
|   GEN I: GRANDPARENTS                                                                                                       |
|                 [ Maternal Grandfather ] ===================== ( Maternal Grandmother )                             |
|                 [ Age: 78 | Dec: T2D ]                          ( Age: 74 | Living: HTN )                           |
|                                         |                                                                                   |
|                                         +------------------------------------+                                              |
|                                                                              |                                              |
|   GEN II: PARENTS                                                            |                                              |
|                 [ Father (Paternal) ] ================================ ( Mother )                                           |
|                 [ Age: 52 | Healthy ]                                  ( Age: 50 | Beta-Thalassemia Carrier )               |
|                                        |                                                                                    |
|                        +---------------+---------------+                                                                    |
|                        |                               |                                                                    |
|   GEN III: PROBAND & SIBLINGS                          |                                                                    |
|                 [ Brother ]                     [* PROBAND (You) *]                   ( Sister )                            |
|                 [ Age: 26 ]                     [ Age: 24 | Male ]                    ( Age: 20 | Carrier )                 |
|                                                 [ Trait: Investigated ]                                                     |
|                                                                                                                             |
+-----------------------------------------------------------------------------------------------------------------------------+
| INLINE CLINICAL GENOMICS DOSSIER (Selected Node: Proband)                                                                   |
+-----------------------------------------------------------------------------------------------------------------------------+
| Mendelian Pattern: Autosomal Recessive (AR) | Penetrance Estimate: 82% | Risk Level: Moderate (Carrier Surveillance)         |
| Primary Genetic Marker: HBB (11p15.4) Variant c.92+5G>C | ClinVar ID: VCV000015421.4 | Pathogenicity: Likely Pathogenic     |
| Preconception Recommendation: Hemoglobin electrophoresis (HPLC) recommended for partner prior to pregnancy planning.        |
| Mandatory Statutory Notice: Educational non-diagnostic assessment. Confirmatory Sanger/NGS sequencing required.             |
+-----------------------------------------------------------------------------------------------------------------------------+
```

---

### Wireframe 3: Multilingual Voice AI Assistant & Bi-LSTM Trajectory Drawer

```text
+-----------------------------------------------------------------------------------------------------------------------------+
| [<- Hub]  |  GeneWise Multilingual Voice AI Assistant  |  [Audio Tuning: 1.0x Rate / 1.0 Pitch]  |  [Dialect: Auto-Detect]  |
+-----------------------------------------------------------------------------------------------------------------------------+
| LANGUAGE SELECTOR (13 Official Indian Languages):                                                                           |
| [ *हिन्दी* ] [ English ] [ বাংলা ] [ தமிழ் ] [ తెలుగు ] [ ಕನ್ನಡ ] [ മലയാളം ] [ मराठी ] [ ગુજરાતી ] [ ਪੰਜਾਬੀ ] [ ଓଡ଼ିଆ ] [ অসমীয়া ] [ اردو ]|
+-----------------------------------------------------------------------------------------------------------------------------+
|                                                                                                                             |
|                                             ((((  LIVE AUDIO ORB  ))))                                                      |
|                                            [ State: LISTENING / THINKING ]                                                  |
|                                          ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~                                                  |
|                                          REAL-TIME SPEECH SPECTRUM EQUALIZER                                                |
|                                                                                                                             |
|  DYNAMIC THREE-TIER SUBTITLES (Synchronized Speech Output):                                                                |
|  +-----------------------------------------------------------------------------------------------------------------------+  |
|  | Native Script : नमस्ते! आपका फास्टिंग ब्लड ग्लूकोज 114 mg/dL प्री-डायबिटीज की श्रेणी में आता है।                     |  |
|  | Romanized     : Namaste! Aapka fasting blood glucose 114 mg/dL pre-diabetes ki shreni me aata hai.                    |  |
|  | English Gloss : Hello! Your fasting blood glucose of 114 mg/dL falls into the pre-diabetes clinical category.         |  |
|  +-----------------------------------------------------------------------------------------------------------------------+  |
|                                                                                                                             |
|  BI-LSTM LONGITUDINAL TRAJECTORY FORECASTER (90-Day Sequence Projection):                                                   |
|  +-----------------------------------------------------------------------------------------------------------------------+  |
|  | Baseline Day 0: 114 mg/dL (HbA1c 5.9%) =======> Projected Day 90: 102 mg/dL (HbA1c 5.5% with Diet Protocol)         |  |
|  | Sequence Trajectory Model: Bidirectional LSTM | Historical Sequence Window: 180 Days | Model AUC: 0.958               |  |
|  +-----------------------------------------------------------------------------------------------------------------------+  |
|                                                                                                                             |
|  CONTEXT-AWARE CLINICAL INQUIRY CHIPS:                                                                                      |
|  [ Explain My Blood Report (CBC/Lipid) ]  [ Check ICU Vitals & BP ]  [ ADA 2024 Pre-Diabetes Diet ]  [ Emergency Sim (112) ]|
|                                                                                                                             |
+-----------------------------------------------------------------------------------------------------------------------------+
| [ (MIC) Push to Speak / Tap to End ]  |  [ Type Question...                                       ]  [ Consult Agent ]      |
+-----------------------------------------------------------------------------------------------------------------------------+
```

---

### Wireframe 4: Mobile Responsive Clinical Dock (390px Viewport)

```text
+-----------------------------------------+
| [=] GeneWise Mobile        [Bell] [User]|
+-----------------------------------------+
| Vitals Telemetry Node #409   [● LIVE]   |
| Heart Rate: 74 bpm    SpO2: 98.6%       |
| BP: 126/81 mmHg       eGFR: 82 mL/min   |
+-----------------------------------------+
| CARRIER SCREENING RISK ALERT            |
| [!] Moderate Risk: Beta-Thalassemia     |
| 3-Gen Depth: 82% | 1 Mutation Flagged   |
| [ Review Pedigree Tree ]                |
+-----------------------------------------+
| AI MEDICAL ASSISTANT                    |
| "नमस्ते! बोलने के लिए माइक पर टैप करें"  |
| [ ((●)) Launch Voice Mode (13 Lang) ]   |
+-----------------------------------------+
| QUICK LAB REPORT SCANNER                |
| [ + Drag or Camera Photo of Blood Lab ] |
+-----------------------------------------+
| FIXED MOBILE BOTTOM NAVIGATION DOCK     |
| [Home]  [AI Chat]  [ML Lab]  [Dna]  [Me]|
+-----------------------------------------+
```

---

## 4. Screen-by-Screen Solution Mocks (Production UI Gallery)

The proposed solution's validated screens are captured in high resolution below:

### 1. Clinical Entry & Interactive Pedigree Intelligence

| Landing Page Hero & Variant Model | Clinician Analytics Workspace & Telemetry Command Center |
|:---:|:---:|
| <a href="assets/mvp/01-landing-page-hero.jpg"><img src="assets/mvp/01-landing-page-hero.jpg" alt="GeneWise Landing Page Hero" width="100%" /></a> | <a href="assets/mvp/02-clinician-analytics-dashboard.jpg"><img src="assets/mvp/02-clinician-analytics-dashboard.jpg" alt="Clinician Analytics Workspace" width="100%" /></a> |
| **Figure 25.1: Landing Page Hero**: Hero wireframe showcasing live variant search, Mendelian inheritance calculators, and zero-knowledge privacy badges. | **Figure 25.2: Clinician Analytics Workspace**: Multi-lead telemetry stream (74 BPM, 98.6% SpO2), Ward 4B transducer node #409, and STAT review queue. |

---

### 2. Genetics Intelligence & Multi-Disorder Exploration

| Family Health History & Genetic Risk Intelligence | 3D Cryo-EM Protein Structure & Exon Map (CFTR) |
|:---:|:---:|
| <a href="assets/mvp/03-family-genetics-pedigree-risk.jpg"><img src="assets/mvp/03-family-genetics-pedigree-risk.jpg" alt="Family Health History & Genetic Risk" width="100%" /></a> | <a href="assets/mvp/04-genetics-explorer-3d-protein-cftr.jpg"><img src="assets/mvp/04-genetics-explorer-3d-protein-cftr.jpg" alt="3D Protein Structure CFTR" width="100%" /></a> |
| **Figure 25.3: Family Pedigree Intelligence**: 3-generation hereditary risk visualizer, consanguinity tracking, carrier detection, and specialist referrals. | **Figure 25.4: 3D Protein Structure Explorer**: Three.js Cryo-EM protein rendering of `CFTR 7q31.2` with interactive ClinVar pathogenic mutation hotspots. |

---

### 3. Comprehensive Disease Catalog & Genomics Academy

| Curated Mendelian Disease Catalog (1,428 Entries) | Genomics Learning Academy Hub (12 Accredited Courses) |
|:---:|:---:|
| <a href="assets/mvp/05-disease-genetics-catalog.jpg"><img src="assets/mvp/05-disease-genetics-catalog.jpg" alt="Mendelian Disease Catalog" width="100%" /></a> | <a href="assets/mvp/06-genomics-academy-curriculum.jpg"><img src="assets/mvp/06-genomics-academy-curriculum.jpg" alt="Genomics Learning Academy" width="100%" /></a> |
| **Figure 25.5: Mendelian Disease Catalog**: 1,428 disease directory filtered by inheritance pattern (AD, AR, X-Linked), penetrance, and clinical prevalence. | **Figure 25.6: Genomics Academy Curriculum**: Modular learning paths, interactive pedigree exercises, CME accreditation credits, and progress tracking. |

---

### 4. Cryptographic Certification & Multilingual AI Voice Assistant

| Cryptographic Certificate of Completion | GeneWise AI Medical Assistant & Bi-LSTM Longitudinal Forecaster |
|:---:|:---:|
| <a href="assets/mvp/07-cryptographic-certificate-completion.jpg"><img src="assets/mvp/07-cryptographic-certificate-completion.jpg" alt="Cryptographic Certificate of Completion" width="100%" /></a> | <a href="assets/mvp/08-genewise-ai-medical-assistant.jpg"><img src="assets/mvp/08-genewise-ai-medical-assistant.jpg" alt="AI Medical Assistant Workspace" width="100%" /></a> |
| **Figure 25.7: Cryptographic Certificate**: Gold-seal completion certificate (`GW-CERT-2026-MENDEL02`) signed with Ed25519 digest and instant QR code verification. | **Figure 25.8: Multilingual AI Medical Assistant**: Multi-agent conversational assistant with 13 Indian language speech recognition, Bi-LSTM trajectory forecasts, and PubMed RAG. |

---

### 5. High-Throughput Healthcare Analytics & Education Center

| Healthcare Analytics Engine & Real-Time Telemetry Stream | Genetics Education Center & Clinical Report Guide |
|:---:|:---:|
| <a href="assets/mvp/09-healthcare-analytics-telemetry-engine.jpg"><img src="assets/mvp/09-healthcare-analytics-telemetry-engine.jpg" alt="Healthcare Analytics Engine" width="100%" /></a> | <a href="assets/mvp/10-genetics-education-center.jpg"><img src="assets/mvp/10-genetics-education-center.jpg" alt="Genetics Education Center" width="100%" /></a> |
| **Figure 25.9: Healthcare Analytics Engine**: Recharts high-frequency physiological vital streams, blood pressure candlesticks, and real-time arrhythmia alarms. | **Figure 25.10: Genetics Education Center**: Patient-friendly guides for deciphering raw genetic reports, understanding VUS (Variants of Uncertain Significance), and genetic counseling ethics. |

---

## 5. UI Component Hierarchy & State Machine

```mermaid
stateDiagram-v2
    [*] --> IdleState: Page Loaded & Session Verified
    
    state "Pedigree Canvas Component" as Pedigree {
        IdleState --> NodeSelected: Clinician / Patient Clicks Relative
        NodeSelected --> EditPhenotype: Update Clinical Symptoms / Diagnosis
        EditPhenotype --> CalculateRisk: Trigger Mendelian Penetrance Model
        CalculateRisk --> DisplayDossier: Render ACMG Variant & Carrier Badge
        DisplayDossier --> IdleState: Deselect / Save
    }
    
    state "Multilingual Voice AI Component" as Voice {
        IdleState --> MicActive: Tap Microphone Orb
        MicActive --> VAD_Buffering: Capture 16kHz PCM Audio Stream
        VAD_Buffering --> SpeechTranscription: Web Speech API / Whisper
        SpeechTranscription --> EmergencyScan: Intercept Acute Red-Flags (Chest Pain, Stroke)
        EmergencyScan --> EmergencyModal: Keyword Detected -> Display 112 SOS Dispatch
        EmergencyScan --> RAG_Reasoning: Normal Health Query -> PubMed Central Search
        RAG_Reasoning --> SynthesizingAudio: 3-Tier Subtitles & Regional Accent Speech
        SynthesizingAudio --> IdleState: Audio Complete
    }
    
    state "Laboratory Report Analyzer Component" as LabOCR {
        IdleState --> FileDrop: Drop PDF / JPEG Blood Panel
        FileDrop --> OCR_Extract: Multi-Pass Tesseract & PyMuPDF
        OCR_Extract --> LOINC_Normalize: Map to LOINC 2.76 Standards
        LOINC_Normalize --> PanicCheck: Compare with Critical Physiological Bounds
        PanicCheck --> FlagAlert: Out-of-Bounds -> Trigger STAT Warning
        PanicCheck --> RenderTable: In-Bounds -> Display Interactive Bi-LSTM Table
        RenderTable --> IdleState: Confirmed
    }
```

---

## 6. Design System Specification & Token Architecture

The wireframes and production mock diagrams adhere strictly to the **GeneWise Clinical Calm** design tokens:

```json
{
  "theme": {
    "colors": {
      "primary": {
        "DEFAULT": "#00635e",
        "foreground": "#ffffff",
        "hover": "#004d49",
        "subtle": "rgba(0, 99, 94, 0.08)"
      },
      "secondary": {
        "DEFAULT": "#0284c7",
        "foreground": "#ffffff"
      },
      "surface": {
        "light": "#f8fafc",
        "dark": "#0c181f",
        "elevated": "#162732"
      },
      "status": {
        "critical": "#ef4444",
        "warning": "#f59e0b",
        "success": "#10b981",
        "info": "#3b82f6"
      }
    },
    "typography": {
      "fontFamily": {
        "sans": ["Inter", "-apple-system", "BlinkMacSystemFont", "Segoe UI", "sans-serif"],
        "mono": ["JetBrains Mono", "Fira Code", "monospace"],
        "regional": ["Noto Sans Devanagari", "Noto Sans Tamil", "Noto Sans Bengali"]
      }
    },
    "radii": {
      "card": "1rem",
      "pill": "9999px",
      "button": "0.75rem"
    }
  }
}
```

---

## 7. Verification & Statutory Clinical Notice

> **Mandatory Statutory Notice**: The wireframes, architectural mockups, and interaction workflows depicted in this chapter represent the clinical software design of **GeneWise (MediPredict AI)**. All genetic screening models, pedigree penetrance calculators, and AI voice responses are designed strictly for medical literacy, clinical decision support, and educational purposes. They do not constitute a standalone medical diagnosis or autonomous prescription engine. All patient care decisions must be validated by licensed medical geneticists and attending physicians.
