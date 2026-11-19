# 24. Advanced AI Medical Assistant & Symptom Checker Intelligence

The **MediPredict AI Advanced Medical Assistant** is an enterprise-grade, conversational clinical intelligence interface designed to deliver context-aware health education, evidence-grounded symptom triage, clinical pharmacology monographs, interactive laboratory biomarker verification, and consent-governed specialist referrals.

Engineered under the **Clinical Calm** design system and compliant with the **Indian DPDP Act 2023** and **HIPAA Security Rule (Section 164.312)**, this module bridges the gap between complex physiological data and actionable patient literacy while enforcing zero-tolerance medical safety guardrails.

---

## 1. Architectural Overview & Workflow Matrix

The architecture coordinates user interaction across streaming text, multilingual voice, local sensor context, and verified medical literature.

```mermaid
flowchart TD
    User([User / Patient]) -->|Text or Real-Time Voice| InputRouter{Input & Modality Router}
    
    subgraph Modality Processing
        InputRouter -->|Voice Audio Stream| VAD[Voice Activity Detection & WebRTC]
        VAD --> WhisperASR[Whisper ASR: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, English]
        WhisperASR --> LangDetect{Automatic Language & Hinglish Detector}
        InputRouter -->|Text Query| PromptSanitizer[Prompt Injection Guard & Sanitizer]
        LangDetect --> PromptSanitizer
    end
    
    subgraph Safety & Clinical Triage Gateway
        PromptSanitizer --> SafetyTriage{Emergency Red-Flag Evaluator}
        SafetyTriage -->|RED FLAG DETECTED| EmergencySOS[STAT Emergency Redirection: 112 / 911 / 999 Hotlines]
        SafetyTriage -->|Routine / Clinical Query| ContextScoper[Minimal Health Context Scoper]
    end
    
    subgraph Authorized Context Mesh
        ContextScoper -->|Patient Authorized Domains| HealthContext[(Reports, Vitals, Wearables, Pedigree, Genetics)]
    end
    
    subgraph Clinical Intelligence Engines
        HealthContext --> SymptomChecker[Advanced Symptom Checker: 4-Tier Triage]
        HealthContext --> MedEngine[Clinical Pharmacology & Drug-Drug Monographs]
        HealthContext --> LabVerifier[Biomarker Extraction & User Correction Studio]
        HealthContext --> RAGEngine[PubMed Central RAG: OCEBM Level I-IV Grounding]
    end
    
    subgraph Clinical Delivery & Specialist Referral
        SymptomChecker --> ResponseComposer[Explainable Response Composer]
        MedEngine --> ResponseComposer
        LabVerifier --> ResponseComposer
        RAGEngine --> ResponseComposer
        ResponseComposer -->|Streaming Voice Synthesis| ElevenLabsTTS[Multilingual Natural Voice TTS]
        ResponseComposer -->|Structured UI Cards| WebUI[Next.js 14 Clinical Calm Workspace]
        WebUI --> SpecialistGate{Specialist Referral Gateway}
        SpecialistGate -->|Affirmative Consent Declared| ReferralLedger[(HMAC-SHA256 Sealed Referral Packet)]
    end
```

---

## 2. Core Capabilities & Module Specifications

### 2.1 ChatGPT-Style Conversational Interface
- **Context-Aware Dynamic Memory**: Retains multi-turn dialogue history with conversational session switching and token optimization.
- **Dynamic Follow-Up Suggestion Chips**: Synthesizes 4-5 clinically pertinent next-step inquiries tailored to the current topic (e.g., *"What tests confirm celiac disease?"*, *"Are there lifestyle modifications for elevated LDL?"*).
- **Format Options**: Supports Markdown typography, organized diagnostic considerations, and direct export to Message-Only Print/PDF.

### 2.2 Advanced 4-Tier Clinical Symptom Checker
Evaluates patient-reported symptoms against validated emergency red-flag patterns and organ-system clinical practice guidelines:
1. **EMERGENCY_SOS**: Immediate detection of life-threatening presentations (Acute Coronary Syndrome, FAST stroke signs, anaphylactic airway compromise, thunderclap cephalalgia, acute suicidal crisis). Overrides standard chat flow with immediate emergency hotlines:
   - **India**: `112` / `108`
   - **United States**: `911`
   - **United Kingdom & International**: `999`
2. **URGENT_EVALUATION**: Severe, rapid-onset, or progressive symptoms requiring physician review within 12–24 hours.
3. **ROUTINE_CLINICAL_REVIEW**: Subacute symptoms requiring primary care consultation.
4. **SELF_CARE_MONITORING**: Mild, transient complaints managed through hydration, rest, and guideline-backed observation.

### 2.3 Multilingual Voice Assistant (7 Languages + Hinglish)
- **Native Support**: Full real-time speech recognition and text-to-speech across:
  - English (`en-IN`, `en-US`)
  - Hindi (`hi-IN`)
  - Bengali (`bn-IN`)
  - Tamil (`ta-IN`)
  - Telugu (`te-IN`)
  - Marathi (`mr-IN`)
  - Gujarati (`gu-IN`)
- **Code-Mixed Hinglish**: Accurately recognizes Romanized colloquial code-mixing (e.g., *"Mujhe subah se chest me discomfort ho raha hai"*), mapping clinical tokens accurately without transcription failure.
- **Interactive Controls**: Features live microphone audio waveform visualization, interruptible speech synthesis, and real-time bidirectional transcripts.

### 2.4 Clinical Laboratory Report Intelligence & Biomarker Studio
- **Multi-Format Ingestion**: Ingests clinical lab reports in PDF, PNG, and JPG formats.
- **LOINC 2.76 Normalization**: Automatically extracts biomarkers (HbA1c, Fasting Blood Glucose, Serum IgA, Anti-tTG IgA, Total Cholesterol, LDL, eGFR).
- **Interactive Verification & Correction**: Empowers patients and attending clinicians to inspect, verify, and correct extracted values, units, and clinical flags before saving.
- **Cryptographic Audit Trail**: All user-modified measurements generate an audit entry logging the modification timestamp and actor signature.

### 2.5 Personalized Health Context with Minimal Data Scoping
Adhering to zero-trust architecture, the assistant queries patient data strictly under explicit user authorization across 6 segregated domains:
- Laboratory Reports
- Vitals & Health Metrics
- IoT & Wearable Sensor Telemetry
- 3-Generation Family Pedigree
- Curated Genomic Variants
- Active Medications & Allergies

Users retain granular toggle switches to revoke or grant access to individual data domains at any point in time.

### 2.6 Evidence-Grounded Medical RAG & Literature Grounding
- **Authentic Literature Vectors**: Retrieves grounded context strictly from peer-reviewed databases (PubMed Central, ADA Standards of Care, AHA/ACC Guidelines, GINA 2023, NICE Clinical Guidelines).
- **Clickable Citations**: Every generated medical insight displays authentic PMIDs, DOIs, and publication years.
- **Outdated Literature Filter**: Automatically flags and down-weights clinical publications older than 10 years (>2016), warning users of potential obsolescence.

### 2.7 Clinical Pharmacology & Medication Education
- **Comprehensive Monographs**: Instant lookup of drug indications, biological mechanism of action, contraindications, and clinical trial evidence.
- **Black-Box Warnings & Serious Reactions**: Prominently highlights critical adverse reactions (e.g., Lactic Acidosis for Metformin, Rhabdomyolysis for Atorvastatin, Angioedema for Lisinopril).
- **Drug-Drug & Food Interaction Screening**: Checks entered or recorded medications against known clinical conflicts (e.g., Lisinopril + Potassium supplements, Atorvastatin + Grapefruit juice).
- **Strict Non-Prescribing Policy**: Enforces a statutory banner reminding users that MediPredict AI does not prescribe, adjust dosages, or replace physician oversight.

### 2.8 Specialist Referral Intelligence & HMAC Consent Ledger
- **Accredited Specialist Directory**: Connects patients with verified clinical geneticists, cardiologists, endocrinologists, and certified genetic counselors (ABGC/CBGC accredited).
- **Structured Consultation Packet**: Compiles a comprehensive clinical handoff packet including reason for referral, verified symptoms, pedigree summary, and relevant biomarkers.
- **Affirmative Consent Gate**: Enforces mandatory patient consent declaration prior to referral transmission, generating an immutable HMAC-SHA256 consent token (e.g., `CONSENT-8F1BCB99`).

---

## 3. REST API Endpoint Reference

| Endpoint | Method | Auth Scope | Description |
|:---|:---:|:---:|:---|
| `/api/v1/assistant/symptom-check` | `POST` | Patient / Clinician | Structured multi-symptom triage against red-flag rules & guidelines |
| `/api/v1/assistant/health-context` | `GET` | Patient / Clinician | Scoped aggregation of reports, vitals, IoT, and pedigree records |
| `/api/v1/assistant/medication-education` | `POST` | Public / Authenticated | Medication monograph, black-box warnings, and interaction checks |
| `/api/v1/assistant/referral-summary` | `POST` | Patient / Clinician | Generates specialist handoff packet with HMAC-SHA256 consent token |

---

## 4. Verification & Testing

The module is verified across automated test suites:
- **Backend Test Suite (`backend/tests/test_assistant_upgrade.py`)**: 8/8 tests passing (Emergency red flags, triage stratification, pharmacology monographs, Hinglish speech detection, REST endpoints).
- **Frontend Test Suite (`apps/web/__tests__/assistant-advanced.test.tsx`)**: 6/6 tests passing (Emergency SOS banner, symptom checker wizard, medication modal, health context toggles, biomarker correction, specialist referral consent).
- **Static TypeScript Typecheck**: 0 errors across all 44 build routes.

---

## 5. Statutory Medical Disclaimer

> **IMPORTANT STATUTORY NOTICE**:
> MediPredict AI provides educational health, symptom awareness, and clinical reference information. It does not diagnose medical conditions, prescribe treatments, or replace formal clinical evaluation by a qualified healthcare professional. If you are experiencing chest pain, difficulty breathing, sudden weakness, severe bleeding, or any medical emergency, immediately contact your local emergency services (112 / 911 / 999).
