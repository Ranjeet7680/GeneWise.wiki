# 15. Tamper-Evident Cryptographic Audit Logging

To comply with **HIPAA § 164.312(b)** (Audit Controls) and Section 8(4) of the **Digital Personal Data Protection (DPDP) Act 2023**, MediPredict AI enforces an **immutable, cryptographically signed audit ledger** that records every security-sensitive action across the platform.

---

## 1. Cryptographic HMAC-SHA256 Signing Pipeline (Diagram 31)

```mermaid
flowchart TD
    ACTION["Security-Sensitive Clinical Event Occurs<br/>(e.g. CLINICAL_SIGN_OFF, DATA_EXPORT, VIEW_PATIENT)"] --> ASSEMBLE["Assemble Canonical JSON Payload<br/>• User ID: 1<br/>• Action: 'CLINICAL_SIGN_OFF'<br/>• Resource Type: 'report'<br/>• Resource ID: 101<br/>• Normalized Timestamp (ISO UTC)"]

    ASSEMBLE --> SORT["Sort Keys Lexicographically (Canonical JSON String)"]

    SORT --> SECRET["Retrieve AUDIT_SIGNING_SECRET (HS256 Secret)"]

    SECRET --> HMAC_ENGINE["HMAC-SHA256 Cryptographic Engine<br/>HMAC(key, canonical_payload)"]

    HMAC_ENGINE --> DIGEST["Generate Hex Digest Checksum<br/>(e.g. 'a7c8e9d02341bf6e8a...')"]

    DIGEST --> DB_INSERT["INSERT INTO audit_events (action, user_id, checksum, timestamp)"]

    subgraph SecurityPolicy["PostgreSQL Append-Only Protection"]
        INSERT_OK["ALLOW INSERT for Application Role"]
        UPDATE_BLOCK["DENY ALL UPDATE Statements (Raises Exception)"]
        DELETE_BLOCK["DENY ALL DELETE Statements (Raises Exception)"]
    end

    DB_INSERT --> SecurityPolicy
```

---

## 2. Independent Audit Verification Sequence (Diagram 32)

```mermaid
sequenceDiagram
    autonumber
    actor Auditor as Compliance Auditor / Inspector
    participant API as Audit Verification Controller
    participant DB as PostgreSQL (audit_events Table)
    participant Crypto as HMAC Verification Engine

    Auditor->>API: GET /api/v1/clinician/audit-logs/verify
    API->>DB: SELECT * FROM audit_events ORDER BY timestamp DESC
    DB-->>API: Stream Audit Records + Recorded Checksums
    
    loop For Every Audit Record
        API->>Crypto: Re-calculate HMAC-SHA256(secret, record.canonical_payload)
        Crypto-->>API: Computed Hash
        API->>API: Compare Computed Hash with Stored record.checksum
        alt Hashes Match Exactly
            API->>API: Mark Record: VERIFIED_VALID (Integrity Intact)
        else Hashes Differ (Data Tampered or Modified in DB)
            API->>API: Mark Record: TAMPER_DETECTED (Security Breach Alarm!)
        end
    end
    
    API-->>Auditor: 200 OK [Audit Integrity Report: 100% Cryptographically Verified]
```

---

## 3. Core Implementation Snippet

In [`backend/app/core/security.py`](file:///C:/Users/Victus/OneDrive/Desktop/Future%20Health%20Digital%20Innovation%20Challenge/medipredict-ai/backend/app/core/security.py):

```python
import hmac
import hashlib
import json
from app.core.config import settings

def sign_audit_payload(user_id: int | str, action: str, resource_type: str, resource_id: int | str, timestamp_str: str) -> str:
    """Generates an HMAC-SHA256 signature for audit record immutability."""
    canonical_payload = json.dumps({
        "action": action,
        "resource_id": str(resource_id),
        "resource_type": resource_type,
        "timestamp": timestamp_str,
        "user_id": str(user_id)
    }, sort_keys=True)
    
    signature = hmac.new(
        settings.AUDIT_SIGNING_SECRET.encode("utf-8"),
        canonical_payload.encode("utf-8"),
        hashlib.sha256
    ).hexdigest()
    return signature

def verify_audit_signature(user_id: int | str, action: str, resource_type: str, resource_id: int | str, timestamp_str: str, signature: str) -> bool:
    """Verifies whether an audit record has been tampered with."""
    expected = sign_audit_payload(user_id, action, resource_type, resource_id, timestamp_str)
    return hmac.compare_digest(expected, signature)
```
