# 01. System Architecture & Component Blueprint

GeneWise (MediPredict AI) follows a modern, decoupled healthcare micro-architecture designed for fault-tolerant clinical decision support, ACMG/ClinVar-grounded genetics intelligence, continuous telemetry streaming, and strict regulatory segregation of Protected Health Information (PHI).

---

## 1. Architectural Layers & Communication Topology

```mermaid
flowchart TD
    subgraph ClientLayer["1. Presentation & Client Layer (Next.js 14 App Router)"]
        direction TB
        WEB["Next.js 14 Web PWA (React 18 + RSC)"]
        ACADEMY["Genomics Academy & 10 Virtual Labs"]
        DNA3D["Interactive 3D DNA Double-Helix (Canvas WebGL)"]
        GENETICS_EXP["Genes & Genetics Explorer (ClinVar/ACMG)"]
        ICU_TELEMETRY["ICU Telemetry Node #409 (Lead-II, V1, Pleth, Resp)"]
        VOICE["Multilingual Voice Assistant (13 Indian Languages)"]
        THEME["Dynamic Clinical Calm & Day/Night Adaptive Theme"]
        
        WEB --> ACADEMY
        WEB --> DNA3D
        WEB --> GENETICS_EXP
        WEB --> ICU_TELEMETRY
        WEB --> VOICE
        WEB --> THEME
    end

    subgraph IngressSecurity["2. Edge Ingress, Gateway & Zero-Trust Security"]
        direction TB
        EDGE_GW["Vercel Edge Gateway (Fluid Compute /api/v1/*)"]
        SEC_HEADERS["Strict Security Headers (CSP, HSTS, X-Frame-Options)"]
        RATE_LIMIT["Sliding Window Rate Limiter (15-120 req/min)"]
        REBAC["Relationship-Based Access Control (ReBAC Guard)"]
        MFA["RFC 6238 TOTP Multi-Factor Authentication"]
        
        EDGE_GW --> SEC_HEADERS
        SEC_HEADERS --> RATE_LIMIT
        RATE_LIMIT --> REBAC
        REBAC --> MFA
    end

    subgraph BackendCore["3. Backend Microservices & Intelligence Engines (FastAPI Python 3.11)"]
        direction TB
        API_ROUTER["FastAPI REST Router & OpenAPI Docs"]
        CDS_ENGINE["Clinician Decision Support (Triage & Sign-Off)"]
        GENOMICS_SVC["Genetics Engine (ACMG 5-Tier Variant Classification)"]
        LAB_OCR["Lab Document Processor & Panic Outlier Triage"]
        TELEMETRY_ENGINE["ICU Telemetry Streamer & Arrhythmia Synthesizer"]
        ML_INFERENCE["Bi-LSTM & Gradient Boosting Risk Models (ROC-AUC 0.962)"]
        XAI_SHAP["Explainable AI & TreeSHAP Attribution Studio"]
        AUDIT_HMAC["Tamper-Evident HMAC-SHA256 Audit Logger"]

        API_ROUTER --> CDS_ENGINE
        API_ROUTER --> GENOMICS_SVC
        API_ROUTER --> LAB_OCR
        API_ROUTER --> TELEMETRY_ENGINE
        API_ROUTER --> ML_INFERENCE
        API_ROUTER --> XAI_SHAP
        API_ROUTER --> AUDIT_HMAC
    end

    subgraph DataStorage["4. High-Assurance Data & Persistence Layer"]
        direction TB
        PG_DB[("PostgreSQL 15 + Row Level Security (RLS)")]
        CLINVAR_STORE[("ClinVar & OMIM Genomic Variant Knowledgebase")]
        AUDIT_STORE[("Append-Only Cryptographic Audit Log Vault")]
        ENC_STORE[("Private Secure Blob Storage (FIPS 140-3 Hardware AES-256)")]
        
        PG_DB --- CLINVAR_STORE
        PG_DB --- AUDIT_STORE
        PG_DB --- ENC_STORE
    end

    ClientLayer ==> IngressSecurity
    IngressSecurity ==> API_ROUTER
    BackendCore ==> DataStorage
```

---

## 2. Real-Time ICU Telemetry & Genetic Diagnostic Data Pipeline

```mermaid
flowchart LR
    subgraph Sensors["Clinical Sensors & IoT Nodes"]
        N409["ICU Node #409 Transducer"]
        ECG_LEAD["Lead-II & V1 ECG (25mm/s)"]
        PPG["Pulse Oximeter Pleth"]
        RESP["Thoracic Pneumography"]
        N409 --> ECG_LEAD
        N409 --> PPG
        N409 --> RESP
    end

    subgraph Gateway["Edge Streaming Engine"]
        BUFFER["Telemetry Real-Time Buffer"]
        ANOMALY["Arrhythmia Detector (Tachy, Brady, A-Fib)"]
        FREEZE["Oscilloscope Inspection & Freeze"]
        BUFFER --> ANOMALY
        BUFFER --> FREEZE
    end

    subgraph UI["Clinician Dashboard & Monitoring"]
        MONITOR["SVG Oscilloscope Live Waveform"]
        VITALS["Digital Vitals Readout (HR, SpO2, MAP)"]
        EXPORT["PDF/CSV Telemetry Strip Export"]
        MONITOR --- VITALS
        MONITOR --- EXPORT
    end

    Sensors --> Gateway --> UI
```

---

## 3. End-to-End Request Lifecycle & Ingress Sequence (Diagram 3)

```mermaid
sequenceDiagram
    autonumber
    actor User as Patient / Clinician
    participant Browser as Next.js Web App
    participant Gateway as Vercel Edge / Proxy
    participant Sec as Security & Rate Limiting
    participant API as FastAPI Backend
    participant Auth as ReBAC & Token Validator
    participant DB as PostgreSQL (RLS Enforced)
    participant Audit as HMAC Audit Logger

    User->>Browser: Initiates Clinical Action (e.g. View Lab Report #101)
    Browser->>Gateway: GET /api/v1/reports/101 [Bearer JWT]
    Gateway->>Sec: Evaluate IP sliding rate limit bucket
    Sec-->>Gateway: Rate limit OK (Window: 60s)
    Gateway->>API: Forward request with Client Headers
    API->>Auth: verify_patient_access(patient_id, current_user)
    Auth->>DB: Query ClinicianPatientRelationship (active=True)
    DB-->>Auth: Verified relationship exists
    Auth-->>API: Authorized (Care Relationship Confirmed)
    API->>DB: Fetch Report & Biomarker Measurements
    DB-->>API: Report Data Payload
    API->>Audit: record_audit_event(action="VIEW_REPORT", resource_id=101)
    Audit->>Audit: Calculate HMAC-SHA256 signature
    Audit->>DB: INSERT INTO audit_events (checksum=signed_hmac)
    API-->>Gateway: 200 OK [JSON Payload + Strict Security Headers]
    Gateway-->>Browser: Render Verified Clinical Data
    Browser-->>User: Interactive UI Display
```

---

## 4. Core Software Component Dependencies (Diagram 4)

```mermaid
classDiagram
    class User {
        +UUID id
        +String email
        +String role
        +Boolean is_active
        +DateTime created_at
    }

    class ClinicianPatientRelationship {
        +Integer id
        +Integer clinician_id
        +Integer patient_id
        +Boolean is_active
        +DateTime established_at
        +check_active_care_relationship()
    }

    class MedicalReport {
        +Integer id
        +Integer patient_id
        +String title
        +String report_type
        +Float extraction_confidence
        +String triage_priority
        +String clinician_status
        +String file_path
    }

    class LaboratoryMeasurement {
        +Integer id
        +Integer report_id
        +String test_name
        +Float value
        +String unit
        +String reference_text
        +Boolean is_abnormal
        +String flag
        +Boolean user_verified
    }

    class GenomicVariant {
        +Integer id
        +String gene_symbol
        +String hgvs_c
        +String hgvs_p
        +String acmg_classification
        +Float clinvar_allele_frequency
        +String inheritance_pattern
    }

    class AuditEvent {
        +Integer id
        +String action
        +Integer user_id
        +String resource_type
        +Integer resource_id
        +String checksum
        +DateTime timestamp
        +sign_audit_payload()
        +verify_audit_signature()
    }

    User "1" --> "*" ClinicianPatientRelationship : clinician
    User "1" --> "*" ClinicianPatientRelationship : patient
    User "1" --> "*" MedicalReport : owns
    MedicalReport "1" --> "*" LaboratoryMeasurement : contains
    MedicalReport "1" --> "*" GenomicVariant : maps
    User "1" --> "*" AuditEvent : logs
```

---

## 5. Key Architectural Guarantees

1. **Non-Repudiation**: Every clinical write, diagnostic sign-off, or export generates an HMAC-signed audit log record that cannot be modified or deleted without invalidating the cryptographic checksum.
2. **Zero Insecure Public Uploads**: All laboratory files are uploaded through authenticated endpoints that inspect file signatures (`%PDF-`, `\x89PNG`, `\xff\xd8\xff`) and reject executable binaries (`MZ`, `\x7fELF`, `<script>`).
3. **Resilient Local & Cloud Gateways**: In Vercel environments, a dynamic serverless API route intercepts requests to ensure complete offline/preview continuity while seamlessly forwarding to live backends when configured.
4. **Genomic Data Sovereignty & DPDP Compliance**: Complete separation between de-identified clinical telemetry and identifiable genomic pedigree records, enforcing consent-based granular token delegation.
