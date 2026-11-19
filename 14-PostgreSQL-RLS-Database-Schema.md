# 14. PostgreSQL Row-Level Security (RLS) Database Schema

The database architecture is designed with **zero-trust data isolation**. All 28+ tables have PostgreSQL **Row-Level Security (RLS)** strictly enabled and enforced (`ALTER TABLE ... FORCE ROW LEVEL SECURITY`), guaranteeing that database queries executed under application roles can never bleed across tenant or patient boundaries.

---

## 1. Entity-Relationship Data Model (Diagram 29)

```mermaid
erDiagram
    USERS ||--o{ CLINICIAN_PATIENT_RELATIONSHIPS : "participates_as_clinician"
    USERS ||--o{ CLINICIAN_PATIENT_RELATIONSHIPS : "participates_as_patient"
    USERS ||--o{ MEDICAL_REPORTS : "owns"
    MEDICAL_REPORTS ||--o{ LABORATORY_MEASUREMENTS : "contains"
    USERS ||--o{ HEALTH_METRICS : "logs"
    USERS ||--o{ PERSONAL_HEALTH_RECORDS : "stores"
    USERS ||--o{ CONVERSATIONS : "starts"
    CONVERSATIONS ||--o{ MESSAGES : "contains"
    USERS ||--o{ DEVICES : "pairs"
    DEVICES ||--o{ SENSOR_MEASUREMENTS : "records"
    DEVICES ||--o{ WEARABLE_MEASUREMENTS : "streams"
    USERS ||--o{ USER_CONSENTS : "grants"
    USERS ||--o{ DATA_EXPORT_REQUESTS : "requests"
    USERS ||--o{ DATA_DELETION_REQUESTS : "initiates"
    USERS ||--o{ AUDIT_EVENTS : "triggers"
    USERS ||--o{ FAMILY_GROUPS : "owns"
    FAMILY_GROUPS ||--o{ FAMILY_MEMBERS : "contains"
    FAMILY_MEMBERS ||--o{ FAMILY_HEALTH_CONDITIONS : "diagnosed_with"
    FAMILY_MEMBERS ||--o{ GENETIC_TEST_RECORDS : "underwent"
    GENETIC_TEST_RECORDS ||--o{ GENETIC_VARIANTS : "identifies"
    USERS ||--o{ PRECONCEPTION_PLANS : "maintains"
    USERS ||--o{ GENETIC_RISK_SUMMARIES : "generates"
    USERS ||--o{ SPECIALIST_REFERRALS : "submits"
    USERS ||--o{ GENETIC_DATA_CONSENTS : "configures"
```

---

## 2. Row-Level Security Evaluation Engine (Diagram 30)

```mermaid
flowchart TD
    QUERY["SELECT / INSERT / UPDATE / DELETE on Protected Table"] --> RLS_ENABLED{"Is RLS Enabled & Forced on Table?<br/>(FORCE ROW LEVEL SECURITY)"}

    RLS_ENABLED -- "No" --> BREACH["CRITICAL VULNERABILITY: Table Unprotected"]
    RLS_ENABLED -- "Yes" --> EVAL_POLICY["Evaluate Active RLS Policy for Session Role"]

    EVAL_POLICY --> CHECK_ROLE{"Session Role"}

    CHECK_ROLE -- "role = 'service_role' (Internal System)" --> BYPASS["Full System Access (Internal Services)"]
    CHECK_ROLE -- "role = 'authenticated' (Client User)" --> CHECK_USER{"Table Owner Policy:<br/>auth.uid() = user_id"}

    CHECK_USER -- "Matches" --> ALLOW_OWNER["Access Granted (Own Patient Data)"]
    CHECK_USER -- "Does Not Match" --> CHECK_CLINICIAN{"Is User an Attending Clinician?<br/>has_active_care_relationship(auth.uid(), patient_id)"}

    CHECK_CLINICIAN -- "Active Relationship Found" --> ALLOW_CLINICIAN["Access Granted (Caregiver Decision Support)"]
    CHECK_CLINICIAN -- "No Relationship Found" --> REJECT["DENY ACCESS: Zero Rows Returned / 403 Forbidden"]
```

---

## 3. Database Table Catalog & Security Policies

| Table Name | Entity Description | Primary RLS Policy Rule | Append-Only Constraint |
|---|---|---|---|
| `users` | User accounts, profiles, credentials, and roles | `auth.uid() = id` (Users view own profile; admin views all) | No |
| `mfa_factors` | RFC 6238 TOTP secrets, backup recovery codes, and factor status | `auth.uid() = user_id` (Private to user; admin/service_role managed) | No |
| `user_sessions` | Active device sessions, IP address, user agent, revocation state | `auth.uid() = user_id` | No |
| `suspicious_activities` | Automated threat monitor logs (lockouts, injections, violations) | Admin only: `EXISTS (SELECT 1 FROM users WHERE id = auth.uid() AND role = 'admin')` | **YES** |
| `clinician_patient_relationships` | Active medical care relationships for ReBAC | `auth.uid() = clinician_id OR auth.uid() = patient_id` | No |
| `medical_reports` | Extracted lab report documents and AI summaries | `auth.uid() = patient_id OR has_active_care_relationship()` | No |
| `laboratory_measurements` | Individual parsed biomarker values and reference ranges | Inherits access through parent `medical_reports` table | No |
| `health_metrics` | Vital measurements (Heart Rate, BP, SpO2, Glucose) | `auth.uid() = user_id OR has_active_care_relationship()` | No |
| `personal_health_records` | Patient-uploaded vaccination and clinical notes | `auth.uid() = user_id` (Private to patient) | No |
| `conversations` | AI medical assistant chat sessions | `auth.uid() = user_id` | No |
| `messages` | Chat messages with citations and safety alerts | `EXISTS (SELECT 1 FROM conversations WHERE id = conversation_id AND user_id = auth.uid())` | No |
| `devices` | Paired medical sensors and smartwatch gateways | `auth.uid() = user_id` | No |
| `sensor_measurements` | IoT time-series telemetry streams | Inherits device ownership policy | No |
| `user_consents` | DPDP Act Section 6 consent tracking records | `auth.uid() = user_id` | No |
| `data_export_requests` | GDPR Art 20 / DPDP Sec 11 data portability logs | `auth.uid() = user_id` | No |
| `data_deletion_requests` | DPDP Sec 12 Right to Erasure tracking logs | `auth.uid() = user_id` | No |
| `audit_events` | Regulatory immutable audit log with HMAC checksums | **Append-Only**: `INSERT` allowed; `UPDATE` and `DELETE` strictly prohibited | **YES** |
| `family_groups` | 3-generation pedigree roots | `auth.uid() = user_id` | No |
| `family_members` | Pedigree member nodes | `EXISTS (SELECT 1 FROM family_groups WHERE id = family_group_id AND user_id = auth.uid())` | No |
| `family_relationships` | Directed kinship edges (parent, child, spouse) | Inherits access through parent `family_members` | No |
| `family_health_conditions` | Documented hereditary/medical conditions | Inherits access through parent `family_members` | No |
| `genetic_test_records` | Clinical genetic testing history | Inherits access through parent `family_members` | No |
| `genetic_variants` | Documented polymorphisms (rsID, ACMG tier) | Inherits access through parent `genetic_test_records` | No |
| `inheritance_observations` | Algorithmic pattern observations | `EXISTS (SELECT 1 FROM family_groups WHERE id = family_group_id AND user_id = auth.uid())` | No |
| `carrier_screening_information` | Educational carrier condition knowledge base | Read-only public reference catalog | No |
| `preconception_plans` | Clinical readiness checklists and teratogen audits | `auth.uid() = user_id` | No |
| `genetic_risk_summaries` | 7-point structured risk assessment reports | `auth.uid() = user_id` | No |
| `genetic_evidence_sources` | Literature citations (PMID, OMIM, ACOG) | Read-only reference catalog | No |
| `genetic_counsellors` | Directory of certified genetics counselors | Read-only directory; admin management | No |
| `specialist_referrals` | Patient consultation requests | `auth.uid() = user_id OR auth.uid() = specialist_id` | No |
| `genetic_data_consents` | DPDP Act 2023 granular genetic consent toggles | `auth.uid() = user_id` | No |
