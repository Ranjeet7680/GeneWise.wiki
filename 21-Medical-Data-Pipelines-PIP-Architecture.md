# Chapter 21: Medical Data Pipelines (PIP) & Process Flow Architecture

GeneWise employs a zero-trust, high-throughput, and clinically compliant distributed data pipeline architecture. This chapter documents the **10 Core Medical Pipelines (PIP-01 through PIP-10)** that orchestrate biomarker extraction, multilingual voice streaming, machine learning governance, medical IoT telemetry ingestion, and clinical decision support.

---

## Architecture Summary: 12 Core Medical Pipelines

| Pipeline ID | Name | Primary Domain | Ingestion Latency SLA | Standard / Compliance |
|:---|:---|:---|:---|:---|
| **PIP-01** | Biomarker Document Parsing & LOINC Normalization | Diagnostics & OCR | &lt; 2,500 ms / report | LOINC, SNOMED CT, FHIR R4 |
| **PIP-02** | Real-Time Multilingual Voice Intelligence | Conversational AI | &lt; 380 ms time-to-first-token | WebRTC, Opus, PCM-16, DPDP |
| **PIP-03** | Biomedical ML Training & Provenance Registry | Predictive Analytics | Batch / Scheduled | IEEE 2801-2022, ISO/IEC 23053 |
| **PIP-04** | Medical IoT Telemetry & Anti-Replay Ingress | Wearables & Edge | &lt; 85 ms per packet | Ed25519, TLS 1.3, ISO/IEEE 11073 |
| **PIP-05** | Clinical Evidence RAG & Literature Grounding | Decision Support | &lt; 1,200 ms query | MeSH, PubMed, Cochrane, pgvector |
| **PIP-06** | Zero-Trust ReBAC Ingress Authorization | Security Architecture | &lt; 15 ms per request | OAuth 2.1, RFC 7519, Supabase RLS |
| **PIP-07** | Cryptographic HMAC-SHA256 Audit Trail | Regulatory Governance | &lt; 30 ms asynchronous | 21 CFR Part 11, HIPAA § 164.312 |
| **PIP-08** | DPDP Act 2023 Consent & Erasure Pipeline | Data Privacy | Immediate / Async batch | DPDP India 2023, GDPR Art 17 |
| **PIP-09** | Continuous Wearable Telemetry & Arrhythmia | Real-Time Monitoring | &lt; 50 ms window | PhysioNet, MIT-BIH, ISO 13485 |
| **PIP-10** | CDS Triage & Specialist MDT Escalation Queue | Clinical Safety | &lt; 500 ms triage | NEWS2, MEWS, HL7 FHIR Flag |
| **PIP-11** | Interactive Clinical Genomics & ACMG 5-Tier Variant Pipeline | Molecular Diagnostics | &lt; 400 ms query | ACMG/AMP 2015, ClinVar, gnomAD |
| **PIP-12** | Real-Time ICU Telemetry Node #409 Waveform & Freeze Pipeline | Critical Care Monitoring | &lt; 14 ms latency | FIPS 140-3, ACLS, ISO/IEEE 11073 |

---

## PIP-01: End-to-End Biomarker Document Parsing & LOINC Normalization Pipeline

This pipeline ingests unstructured PDF laboratory reports, mobile camera photographs (JPEG/PNG), and scanned TIFF documents. It strips malicious payloads, performs multi-pass OCR, extracts discrete biomarker metrics via LLM few-shot parsing, normalizes names to international LOINC standards, validates physiological plausibility, and writes to relational and time-series tables.

```mermaid
flowchart TD
    A["Patient / Lab Ingress: PDF, PNG, JPG (Multipart Upload)"] --> B["Anti-Malware Scanner & MIME Validator (Max 15MB)"]
    B -->|Clean| C{"Document Format Check"}
    C -->|Vector PDF| D["PyMuPDF Native Text & Table Extractor"]
    C -->|Scanned PDF / Image| E["Pre-Processing: Grayscale, Deskew, Contrast Enhancement"]
    E --> F["Tesseract 5.3 Multi-Engine Layout OCR"]
    D --> G["Token Normalizer & Clean Raw Text Stream"]
    F --> G
    G --> H["Gemini 1.5 Clinical Parsing Agent (Structured JSON Schema)"]
    H --> I["Biomarker Plausibility & Physiological Sanity Filter"]
    I -->|Out-of-Bounds Error| J["Flag for Manual Lab Technician Reconciliation"]
    I -->|Valid Ranges| K["LOINC & SNOMED CT Ontology Resolver (Cosine & Levenshtein)"]
    K --> L["Unit Standardizer (e.g., mg/dL to mmol/L, pg/mL to pmol/L)"]
    L --> M["PostgreSQL Relational DB: lab_reports & extracted_biomarkers"]
    M --> N["TimescaleDB Hypertable: longitudinal_biomarkers"]
    M --> O["Clinician Review Queue Dispatcher"]
```

### Pipeline Execution Specifications
1. **Sanitization**: All incoming payloads undergo MIME verification (magic byte inspection) and byte-level ClamAV scanning to prevent polyglot PDF exploits.
2. **Extraction Engine**: Scanned documents utilize an adaptive Otsu binarization filter before OCR. Tabular structures are recognized via bounding-box coordinate tracking.
3. **LOINC Resolution**: The parser matches extracted strings (e.g., `"HbA1c"`, `"Glycated Hemoglobin"`, `"A1C%"`) to standard code `4548-4` with an 18-biomarker reference map.
4. **Failure Modes**: Missing units trigger automated fallback to laboratory origin heuristics; implausible values (e.g., Blood Glucose = 9999 mg/dL) generate high-priority manual review flags.

---

## PIP-02: Real-Time Multilingual Speech-to-Speech Voice Intelligence Pipeline

PIP-02 powers GeneWise's real-time voice medical assistant. It supports duplex voice conversations across English, Hindi, Tamil, Telugu, Bengali, and Marathi, featuring sub-second latency, voice activity detection (VAD), interruption handling, and clinical safety filtering.

```mermaid
flowchart LR
    A["User Audio Input (Microphone PCM-16 / Opus 24kHz)"] --> B["WebSocket Audio Stream / WebRTC Ingress"]
    B --> C["Silero VAD: Voice Activity & Silence Detection"]
    C -->|Speech Detected| D["Language Identification (LID: 6 Indic Languages + EN)"]
    D --> E["Bhashini / Whisper Indic Streaming ASR Engine"]
    E --> F["ASR Token Stream & Punctuation Formatter"]
    F --> G{"Fast-Path Intent Classifier"}
    G -->|Emergency Distress Keyword| H["Trigger Immediate Local SOS / Ambulance Modal"]
    G -->|Medical Inquiry / Consultation| I["Context Assembler: Patient EHR + Vitals + Medication"]
    I --> J["Clinical RAG Retrieval: Verified Medical Evidence"]
    J --> K["Gemini Multimodal LLM (Streaming Token Generation)"]
    K --> L["Clinical Safety Guardrail & Dosimetry Verifier"]
    L --> M["Fast Indic TTS Synthesizer (Chunked Audio Synthesis)"]
    M --> N["Opus Audio Frame Streamer"]
    N --> O["Client Browser Audio Queue & Visualizer Waveform"]
    C -->|User Interrupts Speaking| P["Client Interruption Signal (Barge-In)"]
    P -->|Cancel Signal| K
    P -->|Flush Audio Buffer| O
```

### Pipeline Execution Specifications
1. **Latency Budget**:
   - VAD Trigger: $\le 40\text{ ms}$
   - ASR Chunk Transcription: $\le 120\text{ ms}$
   - LLM Time-to-First-Token (TTFT): $\le 180\text{ ms}$
   - TTS Synthesis of Initial Sentence: $\le 90\text{ ms}$
   - **Total Round-Trip Latency**: $\approx 430\text{ ms}$
2. **Interruption Protocol (Barge-In)**: When Silero VAD detects incoming user speech while audio playback is active, a `{"type": "user_interrupt"}` WebSocket packet cancels LLM token generation and flushes client-side audio buffers within 35 ms.

---

## PIP-03: Biomedical ML Model Training, Hyperopt, & Provenance Registry Pipeline

PIP-03 governs the automated re-training, hyperparameter tuning, model card generation, and cryptographic registry of diagnostic machine learning models.

```mermaid
flowchart TD
    A["Clinical Feature Store: Blood Biomarkers, Vitals, Genomics, Demographics"] --> B["De-Identification & Zero-Leakage Train/Val/Test Split (70/15/15 Stratified)"]
    B --> C["Feature Preprocessing: Quantile Transformer, One-Hot Encoding, SMOTE-NC"]
    C --> D["Optuna Bayesian Optimization (100 Trials, TPE Sampler)"]
    D --> E1["Train XGBoost Classifier"]
    D --> E2["Train LightGBM Classifier"]
    D --> E3["Train TabNet Deep Architecture"]
    E1 & E2 & E3 --> F["Ensemble Stacking Meta-Classifier (Logistic Regression L2)"]
    F --> G["Model Validation: AUROC, Sensitivity, Specificity, Brier Score"]
    G --> H{"Pass Deployment Gate? (AUROC >= 0.88 & Brier <= 0.12)"}
    H -->|No| I["Alert ML Research Team & Archive Run Telemetry"]
    H -->|Yes| J["Generate SHAP Global & Local Feature Explanations"]
    J --> K["Compile Biomedical Model Card (IEEE 2801 Compliant)"]
    K --> L["Compute Cryptographic SHA-256 Model Weight Checksum"]
    L --> M["Publish to GeneWise Model Registry & Staging Canary Container"]
```

### Pipeline Execution Specifications
- **Demographic Parity**: Pipeline enforces equalized odds across age categories and biological sex. Disparate impact ratio must remain between 0.90 and 1.10.
- **Explainability**: SHAP (SHapley Additive exPlanations) values are pre-computed for the top 50 predictive features and serialized into model metadata.

---

## PIP-04: Medical IoT Sensor Telemetry & Anti-Replay Ingestion Pipeline

This pipeline streams high-frequency physiological vitals from wearable smartwatches, continuous glucose monitors (CGM), and Bluetooth pulse oximeters.

```mermaid
flowchart LR
    A["Medical Wearable / BLE Gateway (Device ID, Timestamp, Metric)"] --> B["TLS 1.3 Transport with Ed25519 Device Signature"]
    B --> C["API Gateway: Rate Limiting & Nonce Verification (Anti-Replay)"]
    C -->|Valid Nonce| D["Kafka Event Topic: telemetry.raw.vitals"]
    C -->|Replayed Nonce| E["Drop Packet & Increment Security Threat Score"]
    D --> F["Flink Streaming Job: Windowed Temporal Normalizer (1-min Windows)"]
    F --> G["Anomaly Filter: Physiological Limit Verification (HR 30-240 bpm)"]
    G --> H["TimescaleDB Hypertable: device_telemetry (Compressed 28-day Chunk)"]
    G --> I{"Anomaly Detected? (e.g. SpO2 < 90% or HR > 140)"}
    I -->|Yes| J["Emit Real-Time Event to WebSocket Hub & Alert Dispatcher"]
    I -->|No| K["Update Patient Rolling Vitals Cache (Redis L1)"]
```

### Pipeline Execution Specifications
- **Anti-Replay Defense**: Every edge telemetry packet embeds an incrementing 64-bit cryptographic nonce and Unix timestamp with a strict $\pm 30\text{ second}$ drift tolerance. Duplicate nonces within a 5-minute sliding window are rejected at the edge gateway.

---

## PIP-05: Clinical Evidence Retrieval-Augmented Generation (RAG) Pipeline

PIP-05 grounds all diagnostic explanations, medication interactions, and medical research inquiries in peer-reviewed clinical literature.

```mermaid
flowchart TD
    A["Clinician / Patient Query"] --> B["Clinical Term Extraction & MeSH Expansion (Medical Subject Headings)"]
    B --> C["Hybrid Search Orchestrator"]
    C --> D["Dense Vector Search: pgvector (BioLinkBERT 768-dim Embeddings)"]
    C --> E["Sparse Lexical Search: PostgreSQL pg_trgm BM25 Token Matching"]
    D & E --> F["Reciprocal Rank Fusion (RRF) & Cross-Encoder Reranker"]
    F --> G["Top-K Evidence Chunk Filter (PubMed, Cochrane, Medline)"]
    G --> H["Evidence Level Scorer (Level 1A: Meta-Analysis to Level 4: Case Report)"]
    H --> I["Augmented Prompt Assembly with Grounded Citations & DOIs"]
    I --> J["Clinical LLM Inference (Gemini 1.5 Pro with Temperature=0.1)"]
    J --> K["Verification Gate: Hallucination Check Against Retrieved Chunks"]
    K --> L["Final Clinical Explanation with Interactive DOI Badges"]
```

### Pipeline Execution Specifications
- **Vector Space**: Over 180,000 peer-reviewed medical abstracts and clinical guidelines embedded using BioLinkBERT, stored in PostgreSQL with HNSW indexes for sub-15ms vector similarity queries.

---

## PIP-06: Relationship-Based Access Control (ReBAC) & Zero-Trust Ingress Pipeline

PIP-06 enforces fine-grained authorization, ensuring clinicians only access patients with active clinical treatment relationships, emergency proxies, or authorized consultations.

```mermaid
flowchart TD
    A["HTTP Request from Client (Bearer JWT Token)"] --> B["Cloudflare Ingress & DDoS WAF"]
    B --> C["API Gateway: EdDSA JWT Cryptographic Signature Verification"]
    C --> D["Extract User UUID, Role (Patient, Doctor, Admin), & Tenant ID"]
    D --> E["Session Replay & IP Fingerprint Verification (Redis Session Store)"]
    E --> F{"Target Resource Type"}
    F -->|Self Patient Data| G["Verify Auth UID == Patient ID -> Allow"]
    F -->|Clinician Accessing Patient PHI| H["ReBAC Check: Active Clinical Consultation Linkage Exists?"]
    H -->|Valid Active Encounter| I["Grant Scoped Read/Write Access"]
    H -->|No Active Link| J{"Emergency Break-Glass Flag Set?"}
    J -->|Yes| K["Log Emergency Audit Event & Grant 2-Hour Time-Bounded Access"]
    J -->|No| L["HTTP 403 Forbidden: Unauthorized PHI Ingress Attempt"]
    I & K --> M["Supabase Row-Level Security (RLS) PostgreSQL Execution"]
```

---

## PIP-07: Cryptographic HMAC-SHA256 Regulatory Audit Logging Pipeline

PIP-07 creates an immutable, tamper-evident audit record for every PHI read, export, clinical sign-off, and configuration update, complying with HIPAA §164.312 and 21 CFR Part 11.

```mermaid
flowchart LR
    A["Audit Event Trigger: PHI_READ, CLINICAL_SIGNOFF, CONSENT_REVOKE"] --> B["Event Sanitizer: Strip PHI / PII & Retain Pseudonymized UUIDs"]
    B --> C["Retrieve Predecessor Audit Entry SHA-256 Hash from Redis Lock"]
    C --> D["Construct Audit Block: {EventID, Timestamp, UserID, Action, PrevHash}"]
    D --> E["Sign Block with Server HSM Key: HMAC-SHA256(Block, Secret)"]
    E --> F["Append Block to PostgreSQL audit_ledger (Append-Only Table)"]
    F --> G["Update Latest Hash Pointer in Cryptographic State Cache"]
    G --> H["Daily Batch: Compute Merkle Root & Publish to Immutable Archive"]
```

---

## PIP-08: DPDP Act 2023 Consent, Portability, & Erasure Compliance Pipeline

PIP-08 enforces the Indian Digital Personal Data Protection (DPDP) Act 2023, facilitating explicit consent directives, right-to-portability (FHIR bundles), and automated multi-table cascading erasure.

```mermaid
flowchart TD
    A["Data Principal (Patient) Consent Directive / Erasure Request"] --> B["Identity Authentication & Biometric / OTP Challenge"]
    B --> C{"Action Requested"}
    C -->|Update Consent Directive| D["Update consent_records: Research, Telemetry, Third-Party Sharing"]
    D --> E["Propagate Consent Flags to Redis Edge Cache & Event Bus"]
    C -->|Export My Data (Portability)| F["Aggregate Records: Biomarkers, Reports, Trends, Audio Logs"]
    F --> G["Transform to HL7 FHIR R4 JSON Bundle (Encrypted ZIP Archive)"]
    G --> H["Deliver 24-Hour Time-Expiring Secure Download URL"]
    C -->|Right to Erasure (Forget Me)| I["Verify Statutory Retention Obligations (e.g., Clinical Records Act: 7 Yrs)"]
    I -->|Active Clinical Hold Exists| J["Retain De-Identified Clinical Core & Anonymize All Personal PII"]
    I -->|No Statutory Hold| K["Cascading Cryptographic Erasure: Users, Vitals, Audio, Sessions"]
    K --> L["Generate Signed Cryptographic Deletion Attestation Certificate"]
```

---

## PIP-09: Continuous Wearable Vitals Stream & Arrhythmia Anomaly Pipeline

PIP-09 ingests real-time photoplethysmography (PPG) and electrocardiogram (ECG) telemetry from wearable devices, performing moving-window noise filtration, peak detection, and acute arrhythmia triage.

```mermaid
flowchart TD
    A["Raw Wearable Stream (PPG / Single-Lead ECG at 125 Hz)"] --> B["Bandpass Filter: 0.5 Hz - 40 Hz (Remove Baseline Wander & High-Freq Noise)"]
    B --> C["Pan-Tompkins QRS Detection Algorithm (R-Peak Localization)"]
    C --> D["RR Interval Calculation & Heart Rate Variability (HRV: RMSSD, SDNN)"]
    D --> E["Windowed Isolation Forest + Moving Z-Score Anomaly Detector"]
    E --> F{"Anomaly Classification"}
    F -->|Atrial Fibrillation (Irregular RR)| G["Emergency Alert: Sustained AFib Pattern (Risk Score: High)"]
    F -->|Sustained Tachycardia (>140 bpm at Rest)| H["Urgent Alert: Inappropriate Sinus Tachycardia"]
    F -->|Severe Bradycardia (<40 bpm)| I["Urgent Alert: Sinus Bradycardia"]
    F -->|Normal Sinus Rhythm| J["Aggregate 5-Min Median Metrics -> TimescaleDB"]
    G & H & I --> K["Push Urgent Notification to Patient App & Clinician Dashboard"]
```

---

## PIP-10: Clinical Decision Support (CDS) Triage & Specialist MDT Escalation Pipeline

PIP-10 unifies diagnostic model predictions, laboratory biomarkers, and vital trends to compute standardized National Early Warning Scores (NEWS2), dispatching critical cases to multi-disciplinary clinical teams.

```mermaid
flowchart TD
    A["Comprehensive Patient Assessment Triggered"] --> B["Extract: Respiratory Rate, SpO2, Systolic BP, Heart Rate, Temp, Consciousness"]
    B --> C["Compute Standardized NEWS2 Score (Scale: 0 - 20)"]
    C --> D["Aggregate Laboratory Biomarkers & Genetic Risk Coefficients"]
    D --> E{"Composite Clinical Risk Tier"}
    E -->|NEWS2: 0 - 2 (Low Risk)| F["Schedule Routine 6-Month Wellness Check & Patient Education Summary"]
    E -->|NEWS2: 3 - 4 (Low-Medium Risk)| G["Generate Preventative Care Plan & 48-Hour Remote Vitals Monitoring"]
    E -->|NEWS2: 5 - 6 (Medium Risk)| H["Dispatch Case to Clinician Review Queue (Target Review: < 4 Hours)"]
    E -->|NEWS2 >= 7 (High Clinical Risk)| I["Trigger Immediate Multi-Disciplinary Team (MDT) Code Alert"]
    I --> J["Automated Specialist Triage: Cardiologist, Nephrologist, Intensivist"]
    J --> K["Assemble Pre-Encounter Clinical Dossier with Model Explanations & Citations"]
    K --> L["Clinician Cryptographic Sign-Off & Patient Care Action Plan"]
```

---

## PIP-11: Interactive Clinical Genomics & ACMG 5-Tier Variant Classification Pipeline

PIP-11 powers the **Genes & Genetics Explorer** and **3D DNA Molecular Simulation Engine**, converting genomic mutations (SNVs, indels, CNVs) into structured clinical classifications according to ACMG/AMP guidelines.

```mermaid
flowchart TD
    A["Patient Genomic VCF / Variant Query (e.g., BRCA1 c.5266dupC)"] --> B["Variant Normalization & HGVS Nomenclature Validator"]
    B --> C["Gene & Chromosome Coordinate Resolver (NCBI RefSeq GRCh38)"]
    C --> D["Parallel Database Provenance Lookup"]
    D --> E["ClinVar Expert Panel Classifications & Review Stars (0-4)"]
    D --> F["gnomAD Exome & Genome Allele Frequencies (POPMAX filter)"]
    D --> G["OMIM Morbid Map & Mendelian Inheritance Pattern Resolver"]
    E & F & G --> H["ACMG/AMP 2015 5-Tier Rule Evaluation Engine"]
    H --> I{"Criteria Aggregator"}
    I -->|PVS1 + PS1-4 + PM1-6| J["Pathogenic / Likely Pathogenic (Class 4/5)"]
    I -->|Contradictory / Insufficient Evidence| K["Variant of Uncertain Significance - VUS (Class 3)"]
    I -->|BA1 / BS1-4 + BP1-7| L["Benign / Likely Benign (Class 1/2)"]
    J & K & L --> M["Interactive 3D DNA Double-Helix WebGL Engine (Base Pairing Highlight)"]
    M --> N["Patient Genetic Risk Assessment & NSGC Pedigree Mapper"]
    N --> O["Certified Cryptographic Educational Credential Issuer"]
```

---

## PIP-12: Real-Time ICU Telemetry Node #409 Waveform & Freeze Pipeline

PIP-12 drives the real-time transducer stream from bed-side ICU telemetry nodes (Lead-II, Precordial V1, Plethysmography, and Impedance Pneumography), featuring instant waveform freezing, ACLS arrhythmia presets, and exportable clinical telemetry strips.

```mermaid
flowchart LR
    subgraph IngressNode["ICU Hardware / Simulated Transducer Ingress"]
        TRANSDUCER["Node #409 Transducer Feed (14ms Latency)"]
        LEAD2["Lead-II ECG (25 mm/s, 10 mm/mV)"]
        LEADV1["Precordial V1 Vector"]
        PLETH["SpO2 Optical Plethysmogram"]
        RESP["Thoracic Impedance Pneumography"]
        TRANSDUCER --> LEAD2 & LEADV1 & PLETH & RESP
    end

    subgraph SignalProcessing["Real-Time Filter & Anomaly Engine"]
        ENC["FIPS 140-3 Hardware AES-256 Decryption"]
        QRS["Pan-Tompkins QRS & QT Profiler"]
        ANOMALY["Arrhythmia Preset Switcher (Normal, Tachy 128, Brady 44, A-Fib 114)"]
        FREEZE["Oscilloscope Stream Freezing & Buffer Lock"]
        ENC --> QRS --> ANOMALY --> FREEZE
    end

    subgraph ClinicalOutput["Clinician Visualizer & Records"]
        SVG["Interactive SVG Oscilloscope (Green Glow Shader)"]
        VITALS["Live Digital Readout: HR, SpO2, MAP, SNR"]
        DISPATCH["Crash Team Emergency Beacon Broadcast"]
        EXPORT["One-Click Telemetry Strip Export (PDF/CSV)"]
        SVG --- VITALS
        SVG --- EXPORT
        ANOMALY -->|STAT Panic| DISPATCH
    end

    IngressNode ==> SignalProcessing ==> ClinicalOutput
```

---

*GeneWise Architectural Blueprint • Certified LOINC, SNOMED CT, FHIR R4, and DPDP 2023 Compliant.*
