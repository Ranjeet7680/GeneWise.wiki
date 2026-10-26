# 12. Personal Health Records (PHR) Vault

The **Personal Health Records (PHR)** module functions as a zero-trust, patient-controlled digital locker for longitudinal healthcare artifacts—including immunization certificates, outpatient clinical consultation notes, radiology reports, and prescription histories.

---

## 1. PHR Ingestion & Quarantine Pipeline (Diagram 25)

```mermaid
flowchart TD
    PATIENT(["Patient Uploads Health Record Document"]) --> UPLOAD["POST /api/v1/records (Authenticated JWT)"]

    UPLOAD --> QUARANTINE["Quarantine Inspection Boundary<br/>• File signature inspection (Magic bytes)<br/>• Antivirus scan & executable rejection<br/>• Metadata stripping (Exif, GPS coords)"]

    QUARANTINE --> ENCRYPT["Client-Associated Cryptographic Hashing<br/>UUIDv4 Storage Path: records/{user_id}/{timestamp}_{filename}"]

    ENCRYPT --> RLS_POSTGRES["PostgreSQL personal_health_records Table<br/>(Forced Row-Level Security: auth.uid() = user_id)"]

    RLS_POSTGRES --> BUCKET["Supabase Private Storage Bucket<br/>(Zero Public URL Access)"]

    BUCKET --> SIGNED_URL["Short-Lived Signed URL Generation<br/>(Expires after exactly 300 seconds)"]

    SIGNED_URL --> USER_VIEW["Secure In-Browser Rendering / Download"]
```

---

## 2. PHR Data Retention & Erasure Flowchart (Diagram 26)

```mermaid
flowchart LR
    RECORD["Active Personal Health Record"] --> USER_CHOICE{"Patient Action"}

    USER_CHOICE -- "Update / Edit Details" --> UPDATE["Record Modification<br/>• Update title/facility<br/>• Log timestamped audit event"]
    
    USER_CHOICE -- "Export Data (DPDP Sec 11)" --> EXPORT["Generate Encrypted Archive<br/>• JSON / CSV / PDF format<br/>• Log DATA_EXPORT audit trail"]

    USER_CHOICE -- "Delete Record (DPDP Sec 12)" --> DELETE["Right to Erasure Trigger<br/>• Remove from PostgreSQL table<br/>• Delete physical file from storage bucket<br/>• Log DATA_DELETION immutable audit record"]

    UPDATE --> COMPLETE["Completed"]
    EXPORT --> COMPLETE
    DELETE --> COMPLETE
```

---

## 3. Supported PHR Document Classifications

| Category Identifier | Description | Typical Document Types |
|---|---|---|
| **Immunization Record** | Vaccination histories and pediatric immunization cards | COVID-19 Certificate, Influenza booster, Tdap, Hepatitis B |
| **Clinical Consultation** | Outpatient clinic letters and doctor summary notes | General Physician consultation note, Specialist discharge summary |
| **Radiology & Imaging** | Diagnostic radiology and ultrasound reports | Abdominal Ultrasound, Chest X-Ray, Brain MRI summary |
| **Pathology & Histology** | Biopsy reports and anatomical pathology reports | Endoscopic duodenal biopsy, Skin lesion histology |
| **Prescription History** | Verified pharmacy and medication prescription records | Active pharmacotherapy, dosage adjustments, titration logs |
