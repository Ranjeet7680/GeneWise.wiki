# 01. System Architecture & Component Blueprint

MediPredict AI follows a modern, decoupled healthcare micro-architecture designed for fault-tolerant clinical decision support, low-latency voice telemetry, and strict regulatory segregation of Protected Health Information (PHI).

---

## 1. Architectural Layers & Communication Topology

```mermaid
flowchart LR
    subgraph Frontend["Frontend Tier (Next.js 14)"]
        UI["React 18 Server Components"]
        CLIENT["Tailwind CSS (Clinical Calm)"]
        AUDIO["Web Audio & Speech Synthesizer"]
        AUDIO --> UI
        CLIENT --> UI
    end

    subgraph Security["Edge Security & Ingress"]
        SEC_HEADERS["Security Headers Middleware<br/>(CSP, HSTS, X-Frame-Options)"]
        RATE_LIMIT["Sliding Window Rate Limiter<br/>(15-120 req/min buckets)"]
        AUTH_GUARD["ReBAC Authorization Guard"]
        SEC_HEADERS --> RATE_LIMIT --> AUTH_GUARD
    end

    subgraph BackendCore["FastAPI Backend Application Core"]
        ROUTER["API Router (/api/v1/*)"]
        AUTH_MOD["Auth & JWT Module"]
        CLIN_MOD["Clinician Decision Service"]
        REP_MOD["Biomarker Document Processor"]
        VOICE_MOD["Voice Assistant Coordinator"]
        ML_MOD["ML Inference & SHAP Engine"]
        AUDIT_MOD["HMAC-SHA256 Audit Logger"]
        
        ROUTER --> AUTH_MOD
        ROUTER --> CLIN_MOD
        ROUTER --> REP_MOD
        ROUTER --> VOICE_MOD
        ROUTER --> ML_MOD
        ROUTER --> AUDIT_MOD
    end

    subgraph StorageTier["Data & Persistence Tier"]
        DB[(PostgreSQL + RLS)]
        BUCKET[(Supabase Private Bucket)]
        CACHE[(In-Memory Redis Cache)]
    end

    Frontend --> Security
    Security --> ROUTER
    BackendCore --> StorageTier
```

---

## 2. End-to-End Request Lifecycle & Ingress Sequence (Diagram 3)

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

## 3. Core Software Component Dependencies (Diagram 4)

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
    User "1" --> "*" AuditEvent : logs
```

---

## 4. Key Architectural Guarantees

1. **Non-Repudiation**: Every clinical write, sign-off, or data export generates an HMAC-signed audit log record that cannot be modified or deleted without invalidating the cryptographic checksum.
2. **Zero Insecure Public Uploads**: All laboratory files are uploaded through authenticated endpoints that inspect file signatures (`%PDF-`, `\x89PNG`, `\xff\xd8\xff`) and reject executable binaries (`MZ`, `\x7fELF`, `<script>`).
3. **Resilient Local & Cloud Gateways**: In Vercel environments, a dynamic serverless API route intercepts requests to ensure complete offline/preview continuity while seamlessly forwarding to live backends when configured.
