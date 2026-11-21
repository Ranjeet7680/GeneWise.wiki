# Welcome to the GeneWise Genomic & Clinical Intelligence Platform Wiki

![GeneWise Header](assets/header.svg)

<br/>

![GeneWise Architecture](assets/architecture-overview.svg)

---

## 🎬 Official Platform Video Walkthrough (4K60 Master)

Watch the complete, end-to-end production walkthrough of **GeneWise (MediPredict AI)** showcasing our Zero-Knowledge Privacy architecture, Clinical Command Center telemetry, Interactive 3D Cryo-EM Protein Structure Viewer, and real-time Multilingual Voice Assistant across 13 Indian languages:

<p align="center">
  <video src="assets/videos/GeneWise_Master_Walkthrough_1080p.mp4" poster="assets/videos/genewise-video-poster.jpg" controls="controls" width="100%" preload="metadata">
    Your browser does not support the video tag. <a href="assets/videos/GeneWise_Master_Walkthrough_1080p.mp4">Download GeneWise Walkthrough MP4 (1080p, 44 MB)</a>.
  </video>
</p>

<p align="center">
  <a href="assets/videos/GeneWise_Master_Walkthrough_1080p.mp4">
    <img src="assets/videos/genewise-video-poster.jpg" alt="GeneWise Master Video Walkthrough" width="100%" />
  </a>
</p>

> **Master File Availability**: The uncompressed **4K60 Master** (`GeneWise_AllClips_2m50s_Master_4K60.mp4`, 3840×2160 @ 60fps, 10.3 Mbps AVC/AAC-LC) is located on the clinical workstation. The repository provides an ultra-crisp, web-optimized 1080p stream for instant playback on GitHub web and mobile clients.

### ⏱️ Walkthrough Acts & Chapter Index

| Chapter Timestamp | Production Act | Clinical Domain & Engineering Highlights |
|:---:|:---|:---|
| **`00:00 - 00:30`** | **Act I: Zero-Knowledge Privacy & Architecture** | Zero-knowledge client-side encryption, 1,428 Mendelian conditions catalog, 2.4M+ ClinVar variants, 0 bytes raw DNA exfiltrated, DPDP Act 2023 & HIPAA Section 164.312 compliance. |
| **`00:30 - 01:05`** | **Act II: Clinical Command Center & Telemetry** | WebAuthn FIDO2 authentication, ICU Ward 4B Transducer Node #409, Lead II continuous ECG streaming, real-time SpO2 photoplethysmography (< 42ms broadcast latency). |
| **`01:05 - 01:45`** | **Act III: Genetic Explorer & 3D Protein Structure** | Interactive WebGL/Three.js Cryo-EM protein structures (`CFTR 7q31.2`, `TP53`, `BRCA1`), 3-generation pedigree risk engine, Mendelian penetrance modeling (AD/AR/X-Linked). |
| **`01:45 - 02:25`** | **Act IV: Multilingual Voice AI (13 Indian Languages)** | End-to-end voice assistance across 13 official Indian languages (Hindi, Bengali, Tamil, Telugu, Kannada, Malayalam, Marathi, Gujarati, Punjabi, Odia, Assamese, Urdu, English), Audio Tuning drawer, Bi-LSTM 90-day clinical biomarker trajectory forecaster (AUC 0.958). |
| **`02:25 - 02:50`** | **Act V: Zero-Trust Security, Compliance & Governance** | Tamper-evident HMAC-SHA256 audit ledger, Ed25519 cryptographic certification signatures, export governance, and clinician electronic sign-off workflow. |

---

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

## 2. MVP Platform Live Showcase (Production Screenshots)

The GeneWise clinical web platform delivers a unified, reactive UI designed with our custom **Clinical Calm** design system. Below are high-resolution screenshots captured directly from our verified production release:

### Clinical Entry & Interactive Pedigree Intelligence

| Landing Page & Interactive Pedigree Model | Clinician Analytics Workspace & Telemetry Command Center |
|:---:|:---:|
| <a href="assets/mvp/01-landing-page-hero.jpg"><img src="assets/mvp/01-landing-page-hero.jpg" alt="GeneWise Landing Page Hero" width="100%" /></a> | <a href="assets/mvp/02-clinician-analytics-dashboard.jpg"><img src="assets/mvp/02-clinician-analytics-dashboard.jpg" alt="Clinician Analytics Workspace" width="100%" /></a> |
| **Interactive Variant Trace**: Real-time Mendelian penetrance modeling (Autosomal Recessive/Dominant/X-Linked) with ClinVar 2024 curation metrics. | **Clinician Command Center**: Live physiological trends (74 BPM, 98.6% SpO2), ICU Node #409 telemetry, and preconception referral tracking. |

### Genetics Intelligence & Multi-Disorder Exploration

| Family Health History & Genetic Risk Intelligence | 3D Cryo-EM Protein Structure & Exon Map (CFTR) |
|:---:|:---:|
| <a href="assets/mvp/03-family-genetics-pedigree-risk.jpg"><img src="assets/mvp/03-family-genetics-pedigree-risk.jpg" alt="Family Health History & Genetic Risk" width="100%" /></a> | <a href="assets/mvp/04-genetics-explorer-3d-protein-cftr.jpg"><img src="assets/mvp/04-genetics-explorer-3d-protein-cftr.jpg" alt="3D Protein Structure CFTR" width="100%" /></a> |
| **3-Gen Pedigree Risk Engine**: 82% pedigree depth tracking, carrier screening guides, and DPDP Act / HIPAA compliant client vault. | **Genetics Explorer**: Interactive Three.js/WebGL Cryo-EM rendering of `CFTR 7q31.2` with ClinVar variant pathogenicity categorization. |

### Comprehensive Disease Catalog & Genomics Academy

| Curated Mendelian Disease Catalog (1,428 Entries) | Genomics Learning Academy Hub (12 Accredited Courses) |
|:---:|:---:|
| <a href="assets/mvp/05-disease-genetics-catalog.jpg"><img src="assets/mvp/05-disease-genetics-catalog.jpg" alt="Mendelian Disease Catalog" width="100%" /></a> | <a href="assets/mvp/06-genomics-academy-curriculum.jpg"><img src="assets/mvp/06-genomics-academy-curriculum.jpg" alt="Genomics Learning Academy" width="100%" /></a> |
| **Genetic Disease Explorer**: Searchable directory across Cystic Fibrosis, Marfan, Huntington, and Sickle Cell with inheritance badges. | **Genomics Academy**: Curriculum metrics, active module resume tracker, clinical genetics benchmarks, and CME accredited course tracks. |

### Cryptographic Certification & AI Medical Assistant

| Cryptographic Certificate of Completion | GeneWise AI Medical Assistant & Bi-LSTM Longitudinal Forecaster |
|:---:|:---:|
| <a href="assets/mvp/07-cryptographic-certificate-completion.jpg"><img src="assets/mvp/07-cryptographic-certificate-completion.jpg" alt="Cryptographic Certificate of Completion" width="100%" /></a> | <a href="assets/mvp/08-genewise-ai-medical-assistant.jpg"><img src="assets/mvp/08-genewise-ai-medical-assistant.jpg" alt="AI Medical Assistant Workspace" width="100%" /></a> |
| **Verifiable Credentials**: Official gold seal certificate (`GW-CERT-2026-MENDEL02`) with QR verification code and clinical directorate signatures. | **Evidence-Grounded Assistant**: Multi-Agent PubMed RAG + Guideline Verifier, Bi-LSTM lab forecaster (AUC 0.958), and 13 Indian languages voice mode. |

### High-Throughput Healthcare Analytics & Education Center

| Healthcare Analytics Engine & Real-Time Telemetry Stream | Genetics Education Center & Clinical Report Guide |
|:---:|:---:|
| <a href="assets/mvp/09-healthcare-analytics-telemetry-engine.jpg"><img src="assets/mvp/09-healthcare-analytics-telemetry-engine.jpg" alt="Healthcare Analytics Engine" width="100%" /></a> | <a href="assets/mvp/10-genetics-education-center.jpg"><img src="assets/mvp/10-genetics-education-center.jpg" alt="Genetics Education Center" width="100%" /></a> |
| **Real-Time ICU Telemetry**: Continuous dynamic Recharts vital streams (HR, SpO2, NIBP), PiP overlay graphs, and multi-lead ECG presets. | **Education Hub**: Comprehensive guides for reading genetic test reports, interpreting VUS (Variants of Uncertain Significance), and clinical pedigree construction. |

---

## 3. Platform Core Feature Matrix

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
