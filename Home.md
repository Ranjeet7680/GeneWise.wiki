# Welcome to the GeneWise Genomic & Clinical Intelligence Platform Wiki

![GeneWise Header](assets/header.svg)

<br/>

![GeneWise Architecture](assets/architecture-overview.svg)

**GeneWise** is an enterprise-grade medical science, clinical artificial intelligence, and healthcare decision-support platform designed for patients, attending physicians, and clinical research teams.

The platform integrates:
- **Family Health History & Genetic Risk Intelligence** with 3-generation pedigree tree mapping, educational AD/AR/X-linked risk detection, carrier screening guides, preconception planning, and certified counselor referrals.
- **Clinical Decision Support (CDS)** with STAT triage prioritization and electronic physician sign-offs.
- **Multilingual Voice AI** supporting 13 Indian languages with zero-delay emergency symptom triage.
- **Laboratory Report Intelligence** with OCR parsing, panic threshold evaluation, and longitudinal biomarker tracking.
- **Explainable Machine Learning** with Bayesian-calibrated Gradient Boosting models and TreeSHAP factor decomposition.
- **Enterprise Healthcare Security** enforcing PostgreSQL Row-Level Security (RLS) across 28+ tables, Relationship-Based Access Control (ReBAC), and HMAC-SHA256 tamper-evident regulatory audit trails.

---

## 1. High-Level System Architecture Diagram (Diagram 1)

```mermaid
flowchart TD
    subgraph Clients["Patient & Clinician Interfaces"]
        WEB["Next.js 14 Web Application<br/>(Clinical Calm Design System - 30 Routes)"]
        GENETICS_UI["Family Health & Genetics Hub<br/>(3-Gen Pedigree, Carrier, Preconception)"]
        VOICE_UI["Voice Assistant Portal<br/>(13 Indian Languages)"]
        CLINIC_UI["Clinician Decision Workspace<br/>(STAT Triage & Audit Trail)"]
    end

    subgraph Gateway["Vercel Edge & API Gateway"]
        GATEWAY["Serverless API Gateway<br/>/api/v1/[[...slug]]"]
        REWRITE["Dynamic Proxy / Fallback Engine"]
    end

    subgraph Core["Core Backend Services (FastAPI 3.11)"]
        AUTH_SVC["Auth & ReBAC Service<br/>(Dual Token HS256 + Supabase)"]
        GENETICS_SVC["Family Genetics & Pedigree Engine<br/>(3-Gen Tree, Risk & Carrier Modules)"]
        REPORT_SVC["Document Processing Engine<br/>(Magic-Byte Inspection & OCR)"]
        ML_SVC["Predictive ML Lab<br/>(Celiac GB AUC 0.962 + SHAP)"]
        VOICE_SVC["Voice AI Orchestrator<br/>(Streaming VAD & Emergency Triage)"]
        AUDIT_SVC["Tamper-Evident Audit Service<br/>(HMAC-SHA256 Cryptographic Checksum)"]
    end

    subgraph Storage["Data & Knowledge Stores"]
        PG["PostgreSQL Database<br/>(28+ Tables with Forced RLS)"]
        SUPA_STORAGE["Private Storage Bucket<br/>(Short-Lived 300s Signed URLs)"]
        RAG_DB["Medical Knowledge Vector Base<br/>(PubMed & Clinical Guidelines)"]
    end

    Clients --> GATEWAY
    GATEWAY --> REWRITE
    REWRITE --> Core
    Core --> Storage
```

---

## 2. Platform Core Feature Matrix

| Functional Module | Primary Capability | Key Technologies | Clinical Safety Mechanism |
|---|---|---|---|
| **Family Health & Genetics** | 3-Gen pedigree mapping, educational AD/AR/X-linked risk detection, carrier screening guides, preconception workspace, and specialist referral | Next.js 14, SVG Pedigree Canvas, Pydantic v2, FastAPI, Multilingual TTS | Non-diagnostic educational classification; mandatory explicit consent before specialist data sharing |
| **Explainable AI (9 Modules)** | 6-dimensional clinical XAI dossier, 4-step intake wizard, >10-year outdated literature detector, and IEEE 2801 evaluation | Next.js 14 XAI Modal, FastAPI ExplainableEngine, Exa & PubMed RAG | 0.0% Hallucinations, 98.4% benchmark score, explicit uncertainty calibration |
| **Advanced AI Medical Assistant & Symptom Checker** | 4-tier clinical symptom triage, emergency red-flag interception, clinical pharmacology monographs, user biomarker verification, and consent-gated specialist referrals | Next.js 14, Web Speech API, Whisper ASR, PubMed Central RAG, HMAC-SHA256 | Non-diagnostic educational classification, instant 112/911/999 SOS hotlines, strict non-prescribing policy |
| **Multilingual Voice AI** | Real-time speech-to-speech interaction in 13 Indian languages with Hinglish support | Web Audio API, VAD, Whisper / Cloud ASR, Speech Synthesis | Automatic dialect detection, mixed-language (Hinglish) support |
| **Laboratory Intelligence** | Automated optical & rule-based biomarker parsing | Python-multipart, PyMuPDF, Scikit-Learn, Regex Parser | Panic threshold alert flags, manual clinician validation requirement |
| **Clinician Queue** | Decision support triage and verified electronic sign-offs | React, Tailwind CSS, ReBAC Verification, Audit Trail | Non-bypassable physician review for critical biomarkers |
| **ML Research Lab** | Biomedical model training, benchmarking, and inference | Scikit-Learn, TreeSHAP, Platt Scaling, MLflow Registry | Model cards, cohort limitations, AUROC provenance metrics |
| **IoT Sensors & Wearables** | Continuous SpO2, ECG, and blood glucose streaming | MQTT, BLE Gateway, WebSocket, Time-Series Ingestion | Anti-replay timestamp barriers, duplicate packet suppression |
| **Genomics Explorer** | Curated HLA and HFE variant risk mapping | Genomic Knowledge Base, Clinical Phenotype Mapping | Scientific disclaimer: incomplete penetrance notification |
| **Compliance Engine** | Regulatory privacy, erasure, and tamper-evident audit trails | HMAC-SHA256, PostgreSQL RLS, DPDP Act 2023 Sec 6/11/12 | Append-only audit table, 300s signed URL expiration |

---

## 3. Telemetry & Model Performance Benchmarks (Diagram 2)

```mermaid
xychart-beta
    title "Model Benchmark Comparison (ROC-AUC Across Medical Validation Cohorts)"
    x-axis ["Baseline Logistic", "Random Forest", "XGBoost", "GeneWise Celiac GB v1.0", "GeneWise Ensemble v2.0"]
    y-axis "AUROC Score" 0.70 --> 1.00
    bar [0.782, 0.864, 0.912, 0.941, 0.962]
```

---

## 4. Medical Pipelines (PIP) & Visualization Atlas

GeneWise features standardized end-to-end clinical data pipelines and an extensive clinical visualization atlas:

- **[Chapter 21: Medical Data Pipelines (10 PIP Architecture)](21-Medical-Data-Pipelines-PIP-Architecture)**: Comprehensive process flowcharts covering document parsing, multilingual voice streaming, ML training & provenance, IoT anti-replay ingress, clinical RAG, ReBAC zero-trust auth, HMAC audit logging, DPDP 2023 compliance, wearable arrhythmia detection, and CDS triage escalation.
- **[Chapter 22: Clinical Data Visualization Atlas (15 Standard Charts)](22-Clinical-Data-Visualization-Atlas)**: 15 clinical visualization paradigms including Bar Charts (AUROC), Pie Charts (Triage), Line Charts (12-Mo Glycemic Trend), Area Charts (24-Hr BP Envelope), Scatter Plots (Age vs Ferritin HFE Clusters), Histograms (Glucose Distribution), Box Plots (Immunoglobulins), Grouped Bars (Trial Efficacy), Stacked Bars (Inpatient Admissions), Bubble Charts (Epidemiology), Heatmaps (Nocturnal Desaturations), Radar Charts (Model Evaluation), Doughnut Charts (DPDP Directives), Map Charts (India Regional Seroprevalence), and Candlestick Charts (24-Hr ABPM Movements).

---

## 5. Platform Quick Links

- [01. System Architecture](01-System-Architecture)
- [02. Clinical Decision Support & Review Queue](02-Clinical-Decision-Support)
- [03. Laboratory Intelligence Engine](03-Laboratory-Intelligence-Engine)
- [04. Multilingual Voice AI Architecture](04-Multilingual-Voice-AI)
- [11. Family Health & Genetics Intelligence](11-Genetics-Genomics-Intelligence)
- [13. Enterprise Healthcare Security & RLS](13-Enterprise-Healthcare-Security)
- [17. Full-Stack Deployment Guide](17-Full-Stack-Deployment-Vercel-Render)
- [18. REST API Specification](18-REST-API-Specification)
- [19. Automated Testing & Verification](19-Testing-Clinical-Verification)
- [21. Medical Data Pipelines (10 PIP Architecture)](21-Medical-Data-Pipelines-PIP-Architecture)
- [22. Clinical Data Visualization Atlas (15 Charts)](22-Clinical-Data-Visualization-Atlas)
- [23. Explainable Healthcare AI & Evaluation Suite](23-Explainable-Healthcare-AI-Intelligence-Engine)
- [24. Advanced AI Medical Assistant & Symptom Checker](24-Advanced-AI-Medical-Assistant-Symptom-Checker-Intelligence)
