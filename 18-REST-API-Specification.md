# 18. REST API Specification & OpenAPI Endpoints

The GeneWise backend exposes a comprehensive RESTful API under the root prefix `/api/v1`. Interactive Swagger UI documentation is available locally at `/docs` and ReDoc at `/redoc`.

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
- **Description**: Evaluates multi-dimensional patient information, serological biomarkers, gastrointestinal symptoms, and pedigree for celiac disease risk stratification with TreeSHAP explanations.
- **Request Body**:
  ```json
  {
    "age": 26,
    "gender": "female",
    "ethnicity": "caucasian",
    "diabetes": "no",
    "diabetes_type": "none",
    "diarrhoea": "inflammatory",
    "abdominal_pain": "yes",
    "short_stature": "no",
    "sticky_stool": "yes",
    "weight_loss": "yes",
    "symptom_duration": "chronic_gt_6mo",
    "iga": 2.8,
    "igg": 13.9,
    "igm": 1.1,
    "anti_ttg_iga": 4.2,
    "total_iga": 2.8,
    "anti_dgp_igg": 3.1,
    "ema_iga": "negative",
    "family_history_celiac": "none",
    "genetic_testing_hla": "dq2_positive",
    "lab_source": "Quest Diagnostics",
    "missing_critical_data": false
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "estimated_risk_probability": 0.150,
    "risk_level": "Low",
    "predicted_classification": "Unlikely Serological & Clinical Profile",
    "confidence_interval": [0.070, 0.230],
    "data_completeness": {
      "score_pct": 95.0,
      "is_sufficient": true,
      "present_features": ["age", "gender", "diabetes", "iga", "igg", "igm", "anti_ttg_iga", "total_iga", "diarrhoea", "abdominal_pain", "sticky_stool", "weight_loss"],
      "missing_features": [],
      "status_message": "Sufficient clinical and serological features provided for statistical risk stratification."
    },
    "contributing_factors": [
      "Negative diabetes history lowers baseline statistical prior",
      "Serum Immunoglobulin level: 2.8 g/L (within reference interval 0.8 - 3.0 g/L)",
      "Persistent gastrointestinal discomfort report"
    ],
    "shap_explanations": [
      {
        "feature_name": "cat__Diabetes_no",
        "display_name": "Absence of Diabetes Mellitus",
        "feature_value": "No",
        "shap_value": -3.2177,
        "direction": "negative",
        "magnitude": "high",
        "reference_cohort_mean": "85.2% cohort prev",
        "clinical_relevance": "Lack of documented autoimmune diabetic history lowers baseline risk."
      }
    ],
    "recommended_clinical_followup": [
      "CRUCIAL: Maintain a normal gluten-containing diet (at least 3-10g gluten daily) throughout diagnostic evaluation.",
      "Routine annual preventive clinical follow-up unless symptoms escalate.",
      "Gastroenterology specialist consultation before any dietary changes."
    ],
    "model_transparency": {
      "model_name": "GradientBoostingClassifier (Scikit-Learn 1.4+)",
      "version": "1.0.4",
      "training_dataset": "Multicenter Celiac Clinical & Serology Cohort (N=2,206)",
      "sample_size": 2206,
      "roc_auc": 0.9424,
      "sensitivity": 99.7,
      "precision": 94.8,
      "brier_score": 0.0407,
      "calibration_status": "Calibrated with Platt Scaling"
    },
    "evidence_citations": [
      {
        "guideline": "ACG Clinical Guidelines: Diagnosis and Management of Celiac Disease (2023)",
        "pmid": "36637387",
        "recommendation": "tTG-IgA alongside total serum IgA is the initial screening test of choice. Gluten withdrawal prior to testing causes false-negative serology and histology."
      }
    ],
    "disclaimer": "GeneWise AI Risk Modeling is an investigational decision-support tool. It is strictly for research and clinical education. It does NOT provide a definitive diagnosis, does NOT prescribe treatments, and does NOT replace gastrointestinal endoscopy or physician consultation."
  }
  ```

### `POST /api/v1/ml/review`
- **Description**: Records an attending physician's clinical review, approval, rejection, or escalation of an AI risk estimation with an immutable HMAC-SHA256 audit token.
- **Headers**: `Authorization: Bearer <token>` (Requires role `clinician` or `admin`)
- **Request Body**:
  ```json
  {
    "model_id": "celiac-gradient-boosting-v1",
    "prediction_id": "pred_26_female_celiac",
    "decision": "approved",
    "reviewer_notes": "Patient serology reviewed. tTG-IgA within normal limits and Total IgA rules out selective deficiency.",
    "reviewer_name": "Dr. Elena Rostova",
    "department": "Gastroenterology & Clinical Genetics",
    "escalate_to": null
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "status": "success",
    "review_id": "AUDIT-REV-4f81a7b0-8c29-4d33-bc52-19e48b812061",
    "message": "Clinical review sealed with immutable HMAC-SHA256 signature.",
    "reviewed_at": "2026-11-18T08:20:00Z"
  }
  ```

### `GET /api/v1/ml/models/celiac`
- **Description**: Fetches model transparency metadata, cross-validation metrics (N=2,206, AUROC 0.9424), Platt calibration details, and clinical guideline citations.
- **Headers**: `Authorization: Bearer <token>`
- **Response `200 OK`**: Detailed model card dossier with dataset provenance, intended population, and limitations.

---

## 5. Family Health History & Genetic Risk Intelligence

### `GET /api/v1/family-genetics/overview`
- **Description**: Returns consolidated summary metrics across family members, recorded conditions, observed inheritance patterns, and carrier screening flags.
- **Headers**: `Authorization: Bearer <token>`
- **Response `200 OK`**:
  ```json
  {
    "total_members": 7,
    "total_conditions": 4,
    "patterns_detected": 1,
    "carrier_risks_identified": 1,
    "primary_risk_level": "Professional genetic evaluation suggested",
    "preconception_status": "in_progress"
  }
  ```

### `GET /api/v1/family-genetics/tree`
- **Description**: Retrieves complete 3-generation pedigree tree with maternal, paternal, and immediate lineages.
- **Headers**: `Authorization: Bearer <token>`

### `POST /api/v1/family-genetics/members`
- **Description**: Adds or updates an individual pedigree node.
- **Request Body**:
  ```json
  {
    "first_name": "Ramesh",
    "last_name": "Sharma",
    "relationship_type": "father",
    "sex": "male",
    "generation": 2,
    "is_carrier": true,
    "carrier_condition": "Beta Thalassemia Trait"
  }
  ```

### `GET /api/v1/family-genetics/risk-analysis`
- **Description**: Generates 7-point educational risk assessment report across 4 standardized categories.

### `GET /api/v1/family-genetics/carrier-screening`
- **Description**: Retrieves educational carrier screening recommendations, residual risk principles, and partner testing protocols.

### `POST /api/v1/family-genetics/assistant/query`
- **Description**: Conversational genetic education assistant returning enforced 9-field response schema with multilingual voice TTS.
- **Request Body**:
  ```json
  {
    "query": "My father and I have Beta Thalassemia trait. What should my partner be tested for?",
    "language": "en"
  }
  ```
- **Response `200 OK`**: Enforced 9-field schema (`summary`, `family_history_observations`, `possible_inheritance_patterns`, `educational_risk_category`, `evidence`, `uncertainties`, `screening_discussion_options`, `professional_follow_up`, `medical_disclaimer`) + `audio_base64`.

### `GET /api/v1/family-genetics/counsellors`
- **Description**: Directory of certified genetic counsellors, clinical geneticists, and MFM specialists with city and telehealth filters.

### `POST /api/v1/family-genetics/referrals/request`
- **Description**: Submits specialist consultation request with mandatory affirmative consent validation.
- **Request Body**:
  ```json
  {
    "counsellor_id": "counselor-bgc-01",
    "specialty_requested": "Reproductive & Preconception Genetics",
    "patient_notes": "Seeking carrier status evaluation and partner HPLC testing guidance.",
    "data_sharing_consent": true
  }
  ```
- **Security**: Rejects request with `400 Bad Request` if `data_sharing_consent` is false.

### `GET /api/v1/family-genetics/privacy/export`
- **Description**: Generates cryptographically hashed JSON export containing all pedigree records and screenings.

### `DELETE /api/v1/family-genetics/privacy/purge`
- **Description**: Cascading hard deletion of all family genetics tables requiring `confirmation_token="CONFIRM_PURGE_ALL_DATA"`.

### `POST /api/v1/family-genetics/explain`
- **Description**: Generates an explainable 6-dimensional clinical rationale dossier for an observed risk, carrier screening result, or guideline insight.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "insight_id": "carrier_screening_thalassemia",
    "title": "Beta Thalassemia Trait - Carrier Screening Advisory",
    "clinical_context": "Proband and father are confirmed carriers. Proband is planning pregnancy."
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "insight_id": "carrier_screening_thalassemia",
    "title": "Beta Thalassemia Trait - Carrier Screening Advisory",
    "information_analyzed": [
      "Family pedigree with documented beta-thalassemia trait across 2 generations",
      "Proband documented microcytic anemia history (MCV < 80 fl)",
      "Reported partner status pending carrier screening"
    ],
    "relevant_family_observations": [
      "Paternal grandfather: Documented thalassemia trait",
      "Biological father: Verified heterozygous HBB carrier",
      "Proband: Verified carrier of Beta Thalassemia Trait"
    ],
    "why_insight_generated": "Beta thalassemia exhibits autosomal recessive transmission. If both biological parents carry a pathogenic HBB mutation, each pregnancy has a 25% probability of homozygous disease manifestation.",
    "supporting_evidence": [
      {
        "pmid": "PMC5864561",
        "title": "Carrier Screening for Genetic Conditions: ACOG Committee Opinion No. 690",
        "publication_year": 2021,
        "evidence_grade": "Grade A",
        "url": "https://pubmed.ncbi.nlm.nih.gov/28225574/"
      }
    ],
    "uncertainties_and_limitations": [
      "Partner carrier status is undocumented; 25% fetal risk cannot be estimated without partner HPLC testing",
      "Specific molecular variant (e.g. IVS-I-5 G>C) not recorded"
    ],
    "suggested_professional_followup": [
      "Schedule pre-test reproductive genetic counselling consultation",
      "Perform partner Complete Blood Count (CBC) with RBC indices and Hemoglobin HPLC",
      "Obtain clinical consultation before attempting conception"
    ],
    "confidence_score": 0.94,
    "statutory_disclaimer": "MediPredict AI provides educational genetic and family-history risk awareness. It does not diagnose genetic conditions, determine reproductive outcomes, or replace clinical genetic testing and professional genetic counselling."
  }
  ```

### `GET /api/v1/family-genetics/questionnaire`
- **Description**: Retrieves structured 4-step preconception clinical intake questions.
- **Headers**: `Authorization: Bearer <token>`
- **Response `200 OK`**: Returns array of 4 sections (`ancestral_origins`, `personal_partner_health`, `medications_teratogens`, `prior_genetic_testing`) with field descriptors.

### `POST /api/v1/family-genetics/questionnaire/submit`
- **Description**: Submits completed intake questionnaire, saves patient responses, and advances preconception readiness milestones.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "answers": {
      "ancestry_origins": "Mediterranean / South Asian",
      "consanguinity": "no",
      "personal_chronic_conditions": "none",
      "medications_teratogens": "none",
      "prior_genetic_testing": "Beta Thalassemia carrier confirmed"
    }
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "status": "success",
    "message": "Questionnaire submitted successfully",
    "completed_sections": 4,
    "readiness_milestone_updated": true
  }
  ```

---

## 6. AI Evaluation & Benchmark Engine

### `GET /api/v1/evaluation/benchmark`
- **Description**: Retrieves latest synthetic clinical evaluation benchmark results, IEEE 2801 / ISO/IEC 23053 attestation, and component quality metrics.
- **Headers**: Public or Bearer token
- **Response `200 OK`**:
  ```json
  {
    "timestamp": "2026-11-18T10:45:00Z",
    "compliance_standard": "IEEE 2801 / ISO/IEC 23053 Standard for Healthcare AI Evaluation",
    "overall_score": 98.4,
    "hallucination_rate": 0.0,
    "citation_grounding_rate": 100.0,
    "clinical_decision_accuracy": 98.4,
    "fairness_demographic_parity": 99.1,
    "uncertainty_calibration": 100.0,
    "total_benchmark_cases": 12,
    "cases_evaluated": 12,
    "passed_cases": 12,
    "eval_status": "CERTIFIED_READY"
  }
  ```

### `POST /api/v1/evaluation/run`
- **Description**: Triggers full execution of all 12 synthetic clinical benchmark cases across 5 clinical domains.
- **Response `200 OK`**: Returns detailed evaluation summary with per-domain results.

### `GET /api/v1/evaluation/dataset-summary`
- **Description**: Returns demographic and clinical category breakdown of the synthetic evaluation benchmark dataset.
- **Response `200 OK`**: Breakdown across 5 domains (`ad_risk_counseling`, `ar_carrier_screening`, `x_linked_inheritance`, `multifactorial_pedigree`, `missing_data_uncertainty`).

---

## 7. Advanced AI Medical Assistant & Clinical Intelligence APIs

### `POST /api/v1/assistant/symptom-check`
- **Description**: Structured multi-symptom clinical evaluation against emergency red-flag rules (ACS, stroke, acute respiratory distress, severe bleeding) and organ system guidelines.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "symptoms": ["burning retrosternal chest pain", "shortness of breath", "cold diaphoresis"],
    "duration": "45 minutes",
    "severity": 9,
    "medical_history": ["Type 2 Diabetes", "Hypertension"],
    "medications": ["Metformin 500mg", "Amlodipine 5mg"]
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "urgency": "EMERGENCY_SOS",
    "is_emergency": true,
    "red_flags_detected": [
      "Acute Coronary Syndrome (ACS) presentation with retrosternal chest pain and diaphoresis"
    ],
    "emergency_actions": [
      "Call emergency medical services immediately (112 in India, 911 in US, 999 in UK)",
      "Do not drive yourself to the emergency department",
      "Rest in a comfortable seated position with loosened clothing"
    ],
    "educational_considerations": [
      "Acute chest pain with autonomic symptoms warrants immediate medical evaluation"
    ],
    "questions_for_doctor": [
      "Can an immediate 12-lead ECG and high-sensitivity cardiac troponin test be performed?"
    ],
    "guidelines_referenced": [
      {
        "guideline": "2023 AHA/ACC/ACCP/ASPC/NLA/PCNA Guideline for the Management of Patients With Chronic Coronary Disease",
        "citation": "Circulation. 2023;148:e9-e119",
        "pmid": "37471501"
      }
    ],
    "statutory_disclaimer": "MediPredict AI provides educational health and symptom awareness. It does not diagnose medical conditions, prescribe treatments, or replace formal evaluation by a qualified healthcare professional. In a medical emergency, immediately call 112 / 911 / 999."
  }
  ```

### `GET /api/v1/assistant/health-context`
- **Description**: Scoped personal health context aggregation incorporating authorized reports, vitals, IoT wearables, pedigree conditions, and active medications.
- **Headers**: `Authorization: Bearer <token>`
- **Response `200 OK`**:
  ```json
  {
    "authorized": true,
    "user_id": 1,
    "patient_profile": {
      "full_name": "Ranjeet",
      "age": 32,
      "gender": "male"
    },
    "recent_reports": [
      {
        "id": 12,
        "title": "Comprehensive Metabolic & Lipid Panel",
        "date": "2026-11-10",
        "key_biomarkers": {"HbA1c": "5.6%", "Total_Cholesterol": "184 mg/dL"}
      }
    ],
    "vitals_summary": {
      "latest_blood_pressure": "120/78 mmHg",
      "heart_rate_bpm": 72,
      "oxygen_saturation_pct": 98.5
    },
    "wearable_telemetry": {
      "active_devices": 1,
      "resting_hr_avg": 68
    },
    "family_history": {
      "recorded_members": 7,
      "notable_conditions": ["Type 2 Diabetes (Paternal)", "Hypertension (Maternal)"]
    },
    "genetics_summary": {
      "variants_recorded": 1,
      "carrier_screenings": ["Beta Thalassemia Carrier"]
    },
    "current_medications": ["Metformin 500mg BID"],
    "privacy_notice": "Data aggregated dynamically under patient-controlled access consent."
  }
  ```

### `POST /api/v1/assistant/medication-education`
- **Description**: Retrieves clinical pharmacology monographs, biological mechanism of action, black-box warnings, interaction screening, and patient counseling pearls.
- **Headers**: Optional Bearer token
- **Request Body**:
  ```json
  {
    "medication_name": "Atorvastatin",
    "other_medications": ["Clarithromycin", "Aspirin"]
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "medication_name": "Atorvastatin",
    "class_name": "HMG-CoA Reductase Inhibitor (Statin)",
    "primary_uses": [
      "Hypercholesterolemia reduction",
      "Primary and secondary cardiovascular risk reduction"
    ],
    "mechanism_of_action": "Competitively inhibits 3-hydroxy-3-methylglutaryl-coenzyme A (HMG-CoA) reductase, upregulating hepatic LDL receptors and clearing circulating LDL particles.",
    "black_box_warnings": [],
    "serious_adverse_effects": [
      "Rhabdomyolysis with acute renal failure secondary to myoglobinuria",
      "Immune-mediated necrotizing myopathy (IMNM)",
      "Hepatic transaminase elevation"
    ],
    "common_side_effects": ["Myalgia", "Arthralgia", "Dyspepsia", "Diarrhea", "Nasopharyngitis"],
    "interactions": [
      {
        "interacting_substance": "Clarithromycin",
        "severity": "CRITICAL",
        "clinical_effect": "Strong CYP3A4 inhibition drastically increases statin plasma exposure, multiplying rhabdomyolysis risk.",
        "management": "Suspend atorvastatin during macrolide antibiotic therapy or switch to non-CYP3A4 agent (pravastatin/rosuvastatin)."
      }
    ],
    "lifestyle_counseling": [
      "Avoid concurrent large consumption of grapefruit juice (>1 quart/day).",
      "Report unexplained muscle tenderness or tea-colored urine promptly."
    ],
    "questions_for_prescriber": [
      "Should baseline creatine kinase (CK) and transaminases (ALT/AST) be monitored?",
      "Is a lipid panel scheduled at 4 to 12 weeks to assess percent LDL reduction?"
    ],
    "guidelines_referenced": [
      {
        "guideline": "2018 AHA/ACC/AACVPR/AAPA/ABC/ACPM/ADA/AGS/APhA/ASPC/NLA/PCNA Guideline on the Management of Blood Cholesterol",
        "citation": "Circulation. 2019;139:e1082-e1143",
        "pmid": "30586774"
      }
    ],
    "non_prescribing_banner": "EDUCATIONAL REFERENCE ONLY. MediPredict AI does not prescribe, endorse, or recommend starting, stopping, or altering doses of any prescription medicine. Consult your licensed healthcare provider."
  }
  ```

### `POST /api/v1/assistant/referral-summary`
- **Description**: Synthesizes structured clinical consultation handoff packet for specialist evaluation, requiring affirmative user consent and generating an immutable HMAC token.
- **Headers**: `Authorization: Bearer <token>`
- **Request Body**:
  ```json
  {
    "specialist_id": "cgc-01",
    "patient_notes": "Seeking preconception review due to maternal Beta Thalassemia carrier history.",
    "clinical_priority": "urgent",
    "consent_given": true
  }
  ```
- **Response `200 OK`**:
  ```json
  {
    "status": "success",
    "referral_id": "ref_9a8b7c6d5e4f",
    "specialist_name": "Dr. Ananya Sharma, MS, CGC",
    "specialty": "Cardiovascular & Cancer Clinical Genetics",
    "clinical_priority": "urgent",
    "consent_verified": true,
    "consent_audit_token": "CONSENT-9A8B7C6D",
    "summary_packet": {
      "reason_for_referral": "Specialist consultation requested via MediPredict AI Clinical Assistant.",
      "patient_symptom_summary": "Preconception carrier risk counseling requested.",
      "clinical_history_highlight": "Patient notes: Seeking preconception review due to maternal Beta Thalassemia carrier history."
    },
    "generated_at": "2026-11-18T12:00:00Z"
  }
  ```
