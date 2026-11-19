# 16. DPDP Act 2023 & HIPAA Compliance Architecture

GeneWise adheres strictly to the statutory requirements of India's **Digital Personal Data Protection (DPDP) Act 2023** and the United States **Health Insurance Portability and Accountability Act (HIPAA)**.

---

## 1. DPDP Act Section 6 Consent Lifecycle (Diagram 33)

```mermaid
stateDiagram-v2
    [*] --> NoticePresented: User Visits Portal / Consent Notice Displayed
    
    state NoticePresented {
        ItemizedPurposes: Specific consent for Telemetry, Reports, AI Advisory
        MultilingualNotice: Rendered in User Selected Indian Language
        DataProtectionOfficer: DPO contact and grievance redressal info
    }

    NoticePresented --> ConsentGranted: Patient Opts In (Affirmative Action)
    NoticePresented --> ConsentRefused: Patient Declines Non-Essential Processing

    state ConsentGranted {
        LogConsent: INSERT INTO user_consents (consent_type, status='granted')
        SignAudit: Log HMAC-Signed Audit Event
    }

    ConsentGranted --> ActiveProcessing: Biomarker & AI Workflows Active

    ActiveProcessing --> ConsentWithdrawn: Patient Withdraws Consent (Section 6(4))

    state ConsentWithdrawn {
        CeaseProcessing: Halt automated analysis
        LogWithdrawal: Status updated to 'withdrawn'
    }

    ConsentWithdrawn --> DataErasureWorkflow: Triggers Section 12 Right to Erasure
```

---

## 2. Right to Data Portability & Erasure Workflow (Diagram 34)

```mermaid
flowchart TD
    PATIENT(["Patient Submits Privacy Request"]) --> TYPE{"Request Type"}

    TYPE -- "Section 11: Data Portability" --> PORTABILITY["Initiate Data Export<br/>POST /api/v1/privacy/export-data"]
    
    subgraph Portability["Data Export Processing"]
        P_FETCH["Fetch All Personal Health Records, Reports, Biomarkers, Chats"]
        P_PACKAGE["Package into Machine-Readable JSON & Encrypted Archive"]
        P_LOG["Record DataExportRequest in Database (status='completed')"]
        P_AUDIT["Generate Cryptographic Audit Trail"]
        P_DOWNLOAD["Deliver Secure Download Link to Patient"]
        P_FETCH --> P_PACKAGE --> P_LOG --> P_AUDIT --> P_DOWNLOAD
    end

    PORTABILITY --> Portability

    TYPE -- "Section 12: Right to Erasure (Forget Me)" --> ERASURE["Initiate Data Deletion<br/>POST /api/v1/privacy/delete-account"]

    subgraph Erasure["Data Erasure Processing"]
        E_QUARANTINE["Mark User Account 'inactive' & Invalidate All Active JWTs"]
        E_PURGE_DB["Purge Personal Health Records, Metrics, Biomarkers, and Messages"]
        E_PURGE_STORAGE["Delete Uploaded Physical Files from Supabase Storage"]
        E_LOG["Record DataDeletionRequest (status='completed')"]
        E_AUDIT["Retain Anonymized Cryptographic Audit Record for Regulatory Review"]
        E_QUARANTINE --> E_PURGE_DB --> E_PURGE_STORAGE --> E_LOG --> E_AUDIT
    end

    ERASURE --> Erasure
```

---

## 3. Statutory Compliance Cross-Reference Matrix

| Regulatory Provision | Statutory Requirement | GeneWise Implementation |
|---|---|---|
| **DPDP Act 2023 Sec 6** | Notice & informed affirmative consent | Itemized consent manager (`user_consents` table) with withdrawal mechanisms |
| **DPDP Act 2023 Sec 8(4)** | Implementation of technical safeguards | PostgreSQL Row-Level Security, AES-256 storage, TLS 1.3, sliding rate limiting |
| **DPDP Act 2023 Sec 11** | Right to access and data portability | Automated JSON export controller (`DataExportRequest` tracking) |
| **DPDP Act 2023 Sec 12** | Right to correction and erasure | Self-service deletion workflow (`DataDeletionRequest` purging PHI files) |
| **HIPAA 45 CFR § 164.312(a)** | Access Control & Unique User ID | Dual-token authentication, UUIDv4 identifiers, ReBAC care relationship checks |
| **HIPAA 45 CFR § 164.312(b)** | Audit Controls | Immutable append-only audit ledger with HMAC-SHA256 checksums |
| **HIPAA 45 CFR § 164.312(c)** | Integrity & Non-Repudiation | Document magic-byte inspection, tamper-evident audit verification API |
| **HIPAA 45 CFR § 164.312(e)** | Transmission Security | Enforced HTTPS, HSTS (`max-age=31536000`), secure WebSockets |

---

## 4. Genomic & Family Health Data Privacy Governance

Due to the heightened sensitivity of genomic variants, pedigree lineages, and carrier status information, MediPredict AI establishes dedicated statutory safeguards:

```mermaid
flowchart LR
    A["Patient Family History & Genomic Profile"] --> B{"Granular DPDP Switches"}
    B -->|Family Tree Persistence| C["family_groups & members"]
    B -->|Carrier Status Caching| D["genetic_test_records"]
    B -->|Specialist Referral Dispatch| E{"Mandatory Affirmative Checkbox<br/>(data_sharing_consent=True)"}
    E -->|Consent Checked| F["Secure Transfer to Counselor"]
    E -->|Consent Missing| G["400 Bad Request Rejection"]
```

1. **Granular Consent Configuration**:
   - `consent_family_history`: Controls storage and multi-generational relationship graphing.
   - `consent_genetic_data`: Controls persistence of diagnostic test results and variant interpretations.
   - `consent_partner_linking`: Dictates whether reproductive partner data can be combined for preconception screening.
   - `consent_research_sharing`: Opt-in only for anonymized clinical genetics research registries.
2. **Specialist Referral Consent Gate**:
   - Transmitting family history or carrier summaries to an external certified genetic counsellor requires a dedicated, non-preselected affirmative consent checkbox.
   - Requests omitting `data_sharing_consent: true` are blocked at both client and server boundaries.
3. **Cryptographic Genetic Data Portability**:
   - One-click export bundles family members, conditions, tests, observations, and referrals into a structured, machine-readable JSON archive.
4. **Confirmation-Guarded Hard Erasure**:
   - Purging sensitive family health history requires typing the exact confirmation phrase `CONFIRM_PURGE_ALL_DATA`, permanently removing all 14 related tables for that tenant.

---

## 5. Security Incident Response & Statutory Breach Disclosures

In compliance with India CERT-In cybersecurity directives and DPDP Act 2023 Section 8(6), MediPredict AI adheres to a formal Incident Response Plan documented in `docs/SECURITY_INCIDENT_RESPONSE.md`:

- **CERT-In 6-Hour Disclosure:** Critical security incidents (data breaches, unauthorized administrative access, cryptographic integrity failures) must be reported to the Indian Computer Emergency Response Team (CERT-In) within 6 hours of confirmation.
- **DPDP Act 72-Hour Notification:** Affected Data Principals and the Data Protection Board of India must be notified within 72 hours of any breach compromising personal or health data.
- **Continuous Disaster Recovery:** As documented in `docs/BACKUP_AND_DISASTER_RECOVERY.md`, automated WAL archiving, daily cryptographic snapshots, and failover workflows target a **Recovery Time Objective (RTO) < 1 hour** and **Recovery Point Objective (RPO) < 15 minutes**.
