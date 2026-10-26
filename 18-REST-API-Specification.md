# 18. REST API Specification & OpenAPI Endpoints

The MediPredict AI backend exposes a comprehensive RESTful API under the root prefix `/api/v1`. Interactive Swagger UI documentation is available locally at `/docs` and ReDoc at `/redoc`.

---

## 1. Authentication & User Management

### `POST /api/v1/auth/login`
- **Description**: Authenticates user credentials and issues short-lived JWT access and refresh tokens.
- **Request Body**:
  ```json
  {
    "email": "doctor@medipredict.ai",
    "password": "SecurePassword123!"
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "access_token": "eyJhbGciOi...",
    "refresh_token": "eyJhbGciOi...",
    "token_type": "bearer",
    "user": {
      "id": 1,
      "email": "doctor@medipredict.ai",
      "full_name": "Dr. Elena Rostova",
      "role": "clinician"
    }
  }
  ```

### `POST /api/v1/auth/register`
- **Description**: Self-registration for patients. Enforces server-side `role="patient"` to prevent privilege escalation.

### `GET /api/v1/users/me`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: Current user profile and permission scope.

---

## 2. Laboratory Reports & Biomarkers

### `POST /api/v1/reports/upload`
- **Headers**: `Authorization: Bearer <token>`, `Content-Type: multipart/form-data`
- **Payload**: `file: Binary (PDF, PNG, JPG)`, `patient_id: Integer`
- **Security**: Validates magic-byte signatures and rejects executables.
- **Response `201 Created`**: Parsed report record with extracted biomarkers and confidence score.

### `GET /api/v1/reports/{report_id}`
- **Security**: Evaluates ReBAC care relationship through `verify_patient_access()`.

### `GET /api/v1/reports/{report_id}/download`
- **Description**: Secure, authenticated file download. Replaces insecure public static mounts.

---

## 3. Clinician CDS Queue & Triage

### `GET /api/v1/clinician/reports`
- **Query Params**: `status` (e.g. `all`, `pending`, `approved`, `escalated`)
- **Authorization**: Restricted strictly to `role IN ['clinician', 'admin']`.

### `PUT /api/v1/clinician/reports/{report_id}/review`
- **Request Body**:
  ```json
  {
    "status": "approved",
    "notes": "Verified anti-tTG IgA elevation against physical lab sheet.",
    "department": null,
    "reason": null
  }
  ```
- **Audit**: Generates an immutable HMAC-signed regulatory record.

---

## 4. Machine Learning & Predictive Risk

### `POST /api/v1/ml/predict-risk`
- **Request Body**:
  ```json
  {
    "age": 28,
    "gender": "female",
    "diabetes": "yes",
    "diabetes_type": "type_1",
    "diarrhoea": "yes",
    "abdominal_pain": "yes",
    "short_stature": "no",
    "sticky_stool": "yes",
    "weight_loss": "no",
    "iga": 18.4,
    "igg": 12.0,
    "igm": 14.5
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "risk_level": "High",
    "estimated_risk_probability": 0.84,
    "predicted_classification": "High Celiac Risk",
    "contributing_factors": [
      "Documented Type 1 Diabetes history (+0.32 probability weight)",
      "Elevated Serum IgA level: 18.4 g/L",
      "Persistent gastrointestinal symptoms reported"
    ],
    "recommended_clinical_followup": [
      "Confirmatory anti-tTG IgA quantitative serology titer",
      "Total serum IgA assessment to rule out selective deficiency",
      "Gastroenterology specialist consultation before dietary changes"
    ],
    "model_provenance": {
      "algorithm": "GradientBoostingClassifier",
      "version": "1.0.4",
      "test_auc": "0.962",
      "test_accuracy": "94.1%"
    }
  }
  ```
