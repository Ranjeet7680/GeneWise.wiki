# 13. Enterprise Healthcare Security & ReBAC

![Enterprise Healthcare Security](assets/security-shield.svg)

MediPredict AI implements a defense-in-depth security framework compliant with the **Digital Personal Data Protection (DPDP) Act 2023** (India) and **HIPAA Security Rule** (45 CFR § 164.312).

---

## 1. Security Architecture Defense-in-Depth (Diagram 27)

```mermaid
flowchart TD
    INGRESS["Client HTTPS Request"] --> HEADERS["Layer 1: Security Headers Middleware<br/>• CSP: default-src 'self'<br/>• HSTS: max-age=31536000<br/>• X-Frame-Options: DENY<br/>• X-Content-Type-Options: nosniff"]

    HEADERS --> RATE["Layer 2: Sliding-Window Rate Limiter<br/>• Login: 15 req/min<br/>• AI Assistant: 30 req/min<br/>• Uploads: 15 req/min<br/>• General: 120 req/min"]

    RATE --> TOKEN["Layer 3: Dual-Token JWT Authentication<br/>• Local HS256 HMAC JWT<br/>• Supabase Auth JWT (aud: authenticated, sub: uuid)"]

    TOKEN --> ROLE["Layer 4: Server-Side Role Enforcement<br/>• Public Registration strictly assigned role='patient'<br/>• Clinician / Admin roles require manual onboarding"]

    ROLE --> REBAC["Layer 5: ReBAC Care Relationship Barrier<br/>• verify_patient_access(patient_id, current_user)<br/>• IDOR protection against cross-patient snooping"]

    REBAC --> FILE_SEC["Layer 6: Document Magic-Byte Inspection<br/>• Rejects executable headers (MZ, ELF, script)<br/>• Validates (%PDF-, PNG, JPEG)"]

    FILE_SEC --> DB_RLS["Layer 7: PostgreSQL Row Level Security (RLS)<br/>• Enforced on all 20+ tables"]

    DB_RLS --> AUDIT["Layer 8: HMAC-SHA256 Tamper-Evident Audit<br/>• Immutable cryptographic checksum"]
```

---

## 2. ReBAC Care Relationship Authorization Sequence (Diagram 28)

```mermaid
sequenceDiagram
    autonumber
    actor Clinician as Dr. Elena (Clinician)
    participant API as FastAPI Router (/api/v1/clinician/*)
    participant Guard as ReBAC verify_patient_access()
    participant RelTable as clinician_patient_relationships Table
    participant Target as Patient Data Store

    Clinician->>API: GET /api/v1/reports/patient/42
    API->>Guard: Validate access for clinician_id=1 to patient_id=42
    
    Guard->>RelTable: SELECT * FROM clinician_patient_relationships WHERE clinician_id=1 AND patient_id=42 AND is_active=True
    
    alt Active Care Relationship Found
        RelTable-->>Guard: Relationship Active (Established 2026-04-10)
        Guard-->>API: Access Authorized
        API->>Target: Retrieve Patient Clinical Data
        Target-->>API: Patient Record Payload
        API-->>Clinician: 200 OK (Verified Patient Clinical Data)
    else No Relationship Found (Unrelated Patient)
        RelTable-->>Guard: Zero Rows Returned
        Guard-->>API: 403 Forbidden ("You are not authorized to access this patient's medical records.")
        API-->>Clinician: 403 Forbidden Error
    end
```

---

## 3. Strict Document Magic-Byte Inspection

All file uploads pass through binary header inspection before being written to disk or storage:

```python
def validate_uploaded_document(file_bytes: bytes, filename: str) -> None:
    # 1. Enforce strict size limit (15MB)
    if len(file_bytes) > settings.MAX_UPLOAD_SIZE_BYTES:
        raise ValidationException("File exceeds maximum allowed size of 15 MB.")

    # 2. Reject executable signatures
    if file_bytes.startswith(b"MZ") or file_bytes.startswith(b"\x7fELF") or file_bytes.startswith(b"#!"):
        raise ValidationException("Executable files are strictly prohibited.")

    # 3. Reject script injection in text payloads
    if b"<script" in file_bytes[:1024].lower():
        raise ValidationException("Scripts or HTML tags are strictly prohibited.")

    # 4. Validate legitimate biomedical formats
    is_pdf = file_bytes.startswith(b"%PDF-")
    is_png = file_bytes.startswith(b"\x89PNG\r\n\x1a\n")
    is_jpg = file_bytes.startswith(b"\xff\xd8\xff")
    if not (is_pdf or is_png or is_jpg):
        raise ValidationException("Unsupported document format. Allowed: PDF, PNG, JPEG.")
```

---

## 4. Insecure Endpoints Eliminated

- **Public Static Upload Directory Removed**: `app.mount("/uploads", ...)` was permanently eliminated.
- **Authenticated Download Controller**: File downloads require calling `GET /api/v1/reports/{id}/download` with active JWT and care relationship verification.
