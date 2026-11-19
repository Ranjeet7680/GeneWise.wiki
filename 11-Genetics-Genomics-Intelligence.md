# 11. Family Health History & Genetic Risk Intelligence Explorer

The **Family Health History & Genetic Risk Intelligence** ecosystem provides an enterprise-grade, clinical decision-support and educational environment empowering patients, couples, and attending clinicians to systematically map multi-generational family health history, identify hereditary risk patterns, explore carrier screening indications, navigate preconception readiness, and securely connect with board-certified genetic counsellors.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│             FAMILY HEALTH HISTORY & GENETIC RISK INTELLIGENCE WORKSPACE                │
├────────────────────────────┬─────────────────────────────┬─────────────────────────────┤
│  3-Gen Pedigree Mapper     │  Genetic Risk Engine        │  Carrier Screening Center   │
│  Maternal/Paternal Paths   │  7-Point Structured Report  │  6 Condition Classes + ECS  │
├────────────────────────────┼─────────────────────────────┼─────────────────────────────┤
│  Preconception Workspace   │  Explainable AI Assistant   │  Specialist Referral Hub    │
│  Clinical Readiness Review │  13 Indian Languages + TTS  │  Mandatory Explicit Consent │
└────────────────────────────┴─────────────────────────────┴─────────────────────────────┘
```

---

## 1. Architectural Overview & Component Topology (Diagram 23)

```mermaid
flowchart TD
    subgraph ClientLayer["Frontend Presentation Tier (Next.js 14 App Router)"]
        TREE_UI["Family Tree Pedigree Canvas<br/>(3 Generations, Pan/Zoom, Legend)"]
        RISK_UI["Genetic Risk Intelligence Engine<br/>(7-Point Structured Clinical Report)"]
        CARRIER_UI["Carrier Screening Information Center<br/>(Thalassemia, CF, SMA, Metabolic, ECS)"]
        PRECON_UI["Preconception Planning Workspace<br/>(Readiness Checklist & Teratogen Review)"]
        VOICE_AI_UI["Explainable AI Genetic Assistant<br/>(13 Indian Languages + TTS Synthesis)"]
        REFERRAL_UI["Specialist Referral Directory<br/>(BGC/NSGC Counselors + Consent Gate)"]
        PRIVACY_UI["Zero-Trust Privacy & Consent Hub<br/>(JSON Export & CONFIRM Purge Guard)"]
    end

    subgraph ServiceLayer["FastAPI Application Services (Python 3.11)"]
        TREE_SVC["FamilyGeneticsService<br/>(Tree Builder, Generational Hierarchy)"]
        PATTERN_ENG["GeneticRiskPatternEngine<br/>(AD / AR / X-Linked / Carrier Heuristics)"]
        CARRIER_ENG["CarrierScreeningEngine<br/>(Residual Risk & Partner Testing Protocols)"]
        PRECON_SVC["PreconceptionService<br/>(Milestone Tracking & Clinical Summary)"]
        AI_ASSISTANT["GeneticAssistantService<br/>(9-Field Enforced Response Schema)"]
        VOICE_TTS["MultilingualVoiceService<br/>(Streaming Audio Synthesis)"]
        REFERRAL_SVC["SpecialistReferralService<br/>(Affirmative Consent Validation)"]
    end

    subgraph StorageLayer["Data & Persistence Tier (PostgreSQL + Supabase)"]
        DB_PEDIGREE[(14 Relational Genetics Tables<br/>Forced Row-Level Security)]
        DB_RLS{"RLS Tenant Isolation<br/>auth.uid() = user_id"}
        AUDIT_TRAIL[(HMAC-SHA256 Cryptographic Audit Ledger)]
    end

    ClientLayer --> ServiceLayer
    ServiceLayer --> DB_RLS
    DB_RLS --> DB_PEDIGREE
    ServiceLayer --> AUDIT_TRAIL
```

---

## 2. Interactive Three-Generation Pedigree Tree Mapper

The **Family Tree Pedigree Mapper** (`apps/web/app/family-genetics/components/FamilyTreeVisualizer.tsx`) provides an interactive SVG/HTML5 canvas for constructing standardized clinical pedigrees conforming to National Society of Genetic Counselors (NSGC) pedigree standardization guidelines.

### A. Generational Hierarchy
- **Generation I (Grandparents)**: Maternal Grandfather/Grandmother and Paternal Grandfather/Grandmother.
- **Generation II (Parents & Collaterals)**: Father, Mother, Paternal Aunts/Uncles, and Maternal Aunts/Uncles.
- **Generation III (Proband & Siblings)**: Proband (Self), Brothers, Sisters, and biological children/offspring.

### B. Standardized Pedigree Symbols & Visual Notation

| Symbol / Rendering | Biological Entity | Clinical Status |
|:---|:---|:---|
| **Square (Solid Border)** | Biological Male | Unaffected or baseline family member |
| **Circle (Solid Border)** | Biological Female | Unaffected or baseline family member |
| **Diamond (Solid Border)** | Unknown / Unspecified Sex | Incomplete family history record |
| **Red Accent Fill (`#ef4444`)** | Affected Individual | Diagnosed with specified health condition |
| **Half-Filled Dot (`#0284c7`)** | Validated Carrier | Asymptomatic carrier (e.g. Beta Thalassemia trait) |
| **Diagonal Slash (`/`)** | Deceased Relative | Includes recorded age and cause of death |
| **Glowing Teal Pin (`#00635e`)** | Proband (Self) | Primary patient focal node of pedigree |
| **Dashed Outline** | Adopted Relative | Non-biological familial connection |

### C. Pedigree Interaction & Usability Controls
- **Smooth Canvas Controls**: Fluid zoom (60% to 160%), click-and-drag panning, and one-click canvas reset.
- **Dynamic Family Branch Toggles**: Isolate Maternal Lineage, Paternal Lineage, or Immediate Family branches to trace sex-specific transmission pathways.
- **Condition Badges**: Instant visualization of recorded conditions, age at diagnosis, and known genomic test results.
- **One-Click Clinical Export**: Generates cryptographically formatted JSON pedigree data bundles or printable clinical doctor summaries.

> [!IMPORTANT]
> **Core Clinical Genetics Rule**:  
> *"Do not assume a condition is inherited merely because it appears in a family."* Common adult-onset conditions (e.g., Type 2 Diabetes, Essential Hypertension) reflect complex multifactorial gene-environment interactions rather than Mendelian inheritance.

---

## 3. Genetic Risk Intelligence Engine

The **Genetic Risk Intelligence Engine** analyzes authorized multi-generational family history and documented clinical test records to evaluate inheritance trends without making unvalidated diagnostic assumptions.

### A. Four Standardized Educational Risk Categories
Every evaluated pedigree condition is categorized into one of four strictly educational tiers:
1. `Insufficient information`: Critical pedigree data (e.g., ages of onset, second biological parent) are missing.
2. `No clear pattern identified`: Documented conditions do not follow Mendelian or known hereditary clustering patterns.
3. `Further discussion may be useful`: Familial clustering or early ages of onset suggest reviewing history during routine primary care visits.
4. `Professional genetic evaluation suggested`: Multi-generational transmission, bilateral disease, or known pathogenic carrier states indicate benefit from formal clinical genetics consultation.

### B. Standardized 7-Point Educational Risk Assessment Report
Each generated risk summary conforms to an immutable 7-point clinical structure:
1. **Observed family-history information**: Documented conditions across biological relatives (e.g., Beta Thalassemia trait verified in Proband and Paternal Grandfather).
2. **Relevant inherited-condition information**: Mode of transmission, involved genes, and population baseline frequencies.
3. **Why the pattern may deserve attention**: Biological implications (e.g., Autosomal Recessive risk when partnering with another carrier).
4. **Missing information & pedigree gaps**: Critical unknowns required for comprehensive risk modeling (e.g., partner hemoglobinopathy status).
5. **Evidence and source references**: Grounded in MedlinePlus Genetics, GeneReviews, ACOG Practice Bulletins, and ACMG standards.
6. **Suggested questions for qualified clinicians**: Tailored prompts for doctor consultations.
7. **Recommended next steps**: Actionable, educational clinical follow-ups (e.g., Complete Blood Count with RBC indices and Hemoglobin HPLC).

### C. Classical Mendelian Inheritance Patterns

```mermaid
flowchart LR
    subgraph AD["Autosomal Dominant (AD)"]
        AD_DEF["50% transmission risk per pregnancy<br/>Affected parent in each generation<br/>Males and females affected equally<br/>Examples: Huntington, Marfan, BRCA1/2"]
    end

    subgraph AR["Autosomal Recessive (AR)"]
        AR_DEF["25% risk if both parents carriers<br/>Often skips generations<br/>Consanguinity increases frequency<br/>Examples: Thalassemia, CF, SMA, Sickle Cell"]
    end

    subgraph XL["X-Linked Recessive"]
        XL_DEF["Carrier females transmit to 50% of sons<br/>Affected males do not transmit to sons<br/>100% of daughters of affected males are carriers<br/>Examples: Hemophilia A/B, Duchenne MD"]
    end
```

---

## 4. Carrier Screening Recommendation Module

The **Carrier Screening Recommendation Module** (`CarrierScreeningModule.tsx`) provides an educational center detailing carrier screening concepts, indications, and limitations.

### A. Core Educational Foundations
- **Screening vs. Diagnostic Testing**: Carrier screening estimates the probability that an asymptomatic individual carries a recessive gene mutation. It does **not** diagnose active disease. Prenatal diagnosis (e.g., Chorionic Villus Sampling or Amniocentesis) is required to determine fetal status.
- **Residual Risk Principle**: A negative carrier screening test significantly lowers an individual's probability of being a carrier, but can **never** reduce it to absolute zero due to rare, unprobed, or novel variants not included on standard testing panels.
- **Partner Testing Protocol**: For Autosomal Recessive conditions, disease manifestation in offspring generally requires both biological parents to carry a pathogenic variant in the same gene. Partner screening is essential for determining pregnancy risk.

### B. Six Core Condition Classes & Screening Dossiers

| Condition Class | Targeted Genes | Clinical Pathology | Carrier Screening Method |
|:---|:---|:---|:---|
| **Beta Thalassemia & Hemoglobinopathies** | `HBB`, `HBA1`, `HBA2` | Defective hemoglobin synthesis, microcytic anemia | CBC (MCV < 80 fl) + Hemoglobin HPLC / Electrophoresis |
| **Sickle Cell Disease** | `HBB` (HbS variant) | Sickled erythrocyte vaso-occlusion, hemolytic anemia | Hemoglobin HPLC, Hb electrophoresis, DNA sequencing |
| **Cystic Fibrosis** | `CFTR` (F508del + 23 panel) | Multi-organ exocrine gland dysfunction, lung disease | Targeted 23-mutation panel or full gene sequencing |
| **Spinal Muscular Atrophy (SMA)** | `SMN1` (Exon 7/8 deletion) | Motor neuron degeneration, progressive muscle atrophy | Quantitative PCR / MLPA for `SMN1` copy number |
| **Inherited Metabolic Disorders** | `HEXA`, `GBA`, `PAH`, `GAA` | Enzyme deficiencies (Tay-Sachs, Gaucher, PKU, Pompe) | Biochemical enzyme assays & targeted molecular panels |
| **Expanded Carrier Screening (ECS)** | 100 to 500+ genes | Comprehensive pan-ethnic pan-condition screening | Next-Generation Sequencing (NGS) multi-gene panels |

---

## 5. Preconception Planning Workspace

The **Preconception Planning Workspace** (`PreconceptionWorkspace.tsx`) guides individuals and couples through an educational clinical checklist before pregnancy:

```mermaid
flowchart LR
    A["Partner Family History & Carrier Status"] --> B["Teratogenic Medication Review"]
    B --> C["Maternal Immunity & Vaccines"]
    C --> D["Nutritional Readiness (Folic Acid)"]
    D --> E["Clinical Question Builder & Summary Export"]
```

### A. Preconception Readiness Dimensions
1. **Biological Family History**: Consanguinity check, known ancestral conditions, previous children with developmental or genetic anomalies.
2. **Prior Genetic Testing**: Recording of previously conducted karyotyping, carrier panels, or amniocentesis reports.
3. **Teratogenic Medication Audit**: Identification of high-risk prescription agents (e.g., ACE inhibitors, isotretinoin, methotrexate, valproate, warfarin) requiring clinician substitution before conception.
4. **Maternal Immunity & Vaccinations**: Verification of immunity titers for Rubella (IgG), Varicella, and Hepatitis B; updating Tdap and seasonal influenza vaccines.
5. **Nutritional Optimization**: Daily supplementation with 400–800 mcg of Folic Acid (or 4–5 mg for high-risk histories) to mitigate neural tube defects (NTDs).
6. **Clinical Discussion Builder**: Interactive tool allowing users to draft prioritized questions for upcoming primary care, OB/GYN, or genetics consultations.

### B. Preconception Clinical Intake Wizard
Integrated directly into the workspace, the **Clinical Intake Wizard** provides a guided 4-step intake modal communicating with `GET /api/v1/family-genetics/questionnaire`:
- **Step 1: Ancestral Origins & Consanguinity**: Evaluates geographic background (e.g. Mediterranean, South Asian, Ashkenazi Jewish) and degree of biological relatedness.
- **Step 2: Personal & Partner Health**: Chronicles chronic illnesses (Type 1 Diabetes, Epilepsy), recurrent pregnancy loss, or prior births with congenital anomalies.
- **Step 3: Medications & Teratogen Audit**: Reviews prescription compounds against FDA pregnancy registries and confirms daily Folic Acid supplementation.
- **Step 4: Prior Genetic Testing**: Catalogs previously performed hemoglobin HPLC, karyotyping, or chromosomal microarray data.
- **Automated Milestone Advancement**: Submitting the wizard advances the preconception readiness progress bar and updates the database record via `POST /api/v1/family-genetics/questionnaire/submit`.

---

## 6. Explainable AI Genetic Assistant

The **Explainable AI Genetic Assistant** (`backend/app/services/ai/genetic_assistant.py`) translates complex genomics literature and family history patterns into plain, accessible language across **13 Indian languages**:

### A. Enforced 9-Field Response Contract
All generated responses strictly adhere to a deterministic Pydantic schema:
1. `summary`: Plain-language synthesis of the query and context.
2. `family_history_observations`: Specific relatives and lineages identified.
3. `possible_inheritance_patterns`: Potential Mendelian or complex mechanisms.
4. `educational_risk_category`: One of the 4 strict educational tiers.
5. `evidence`: Citations to clinical literature, OMIM, MedlinePlus, or ACOG guidelines.
6. `uncertainties`: Missing pedigree branches, unconfirmed diagnoses, or test limitations.
7. `screening_discussion_options`: Relevant screening methodologies to explore with a doctor.
8. `professional_follow_up`: Concrete steps for clinical consultation.
9. `medical_disclaimer`: Mandatory statutory notice.

### B. Multilingual Voice TTS Synthesis
Integrated with `MultilingualVoiceService`, the assistant supports voice-to-voice interaction in:
- **Hindi** (`hi-IN`), **Tamil** (`ta-IN`), **Telugu** (`te-IN`), **Bengali** (`bn-IN`), **Marathi** (`mr-IN`), **Gujarati** (`gu-IN`), **Kannada** (`kn-IN`), **Malayalam** (`ml-IN`), **Punjabi** (`pa-IN`), **Odia** (`or-IN`), **Assamese** (`as-IN`), **Urdu** (`ur-IN`), and **Indian English** (`en-IN`).

---

## 7. Certified Specialist Referral Directory

The **Specialist Referral Directory** (`SpecialistDirectoryView.tsx`) provides a bridge connecting at-risk individuals and couples with qualified clinical genetics professionals:

### A. Professional Categories & Credential Verification
- **Board-Certified Genetic Counsellors (BGCI / ABGC)**: Verified practitioners certified by the Board of Genetic Counseling, India (BGCI) or American Board of Genetic Counseling (ABGC), badged with a verified credential shield icon (`ShieldCheck`).
- **Clinical Geneticists (MD / DM Medical Genetics)**: Licensed medical physicians diagnosing complex dysmorphic syndromes and prescribing targeted genetic testing.
- **Maternal-Fetal Medicine (MFM) Specialists**: High-risk obstetricians managing pre-pregnancy optimization, chorionic villus sampling, and amniocentesis.

### B. Referral Data Summary Preview Drawer
Before transmitting patient data, users can open an interactive **"Preview Referral Data Summary (What Specialist Receives)"** drawer. This transparency safeguard renders the exact payload transmitted:
- Patient baseline demographics and contact parameters.
- Multi-generational pedigree summary and affected lineage nodes.
- Observed carrier screening flags and residual risk calculations.
- Patient-provided consultation notes and requested clinical focus.

### C. Mandatory Explicit Affirmative Consent Gate
In strict compliance with India's DPDP Act 2023 (Section 6) and HIPAA Security Rule:
- The referral submission interface features a mandatory, affirmative consent checkbox.
- The dispatch button is **disabled** until the patient explicitly agrees to transmit their pedigree summary.
- Backend API (`POST /api/v1/family-genetics/referrals/request`) rejects requests without `data_sharing_consent: true` with a `400 Bad Request`.
- Every dispatch records an immutable, HMAC-SHA256 signed audit entry.

---

## 8. Relational Database Architecture (14 Tables)

The Family Health & Genetics module introduces 14 relational tables in PostgreSQL with SQLite local testing parity:

```mermaid
erDiagram
    USERS ||--o{ FAMILY_GROUPS : "owns"
    FAMILY_GROUPS ||--o{ FAMILY_MEMBERS : "contains"
    FAMILY_MEMBERS ||--o{ FAMILY_RELATIONSHIPS : "relates_as_from"
    FAMILY_MEMBERS ||--o{ FAMILY_RELATIONSHIPS : "relates_as_to"
    FAMILY_MEMBERS ||--o{ FAMILY_HEALTH_CONDITIONS : "diagnosed_with"
    FAMILY_MEMBERS ||--o{ GENETIC_TEST_RECORDS : "underwent"
    GENETIC_TEST_RECORDS ||--o{ GENETIC_VARIANTS : "identifies"
    FAMILY_GROUPS ||--o{ INHERITANCE_OBSERVATIONS : "displays"
    USERS ||--o{ PRECONCEPTION_PLANS : "maintains"
    USERS ||--o{ GENETIC_RISK_SUMMARIES : "generates"
    GENETIC_RISK_SUMMARIES ||--o{ GENETIC_EVIDENCE_SOURCES : "cites"
    USERS ||--o{ SPECIALIST_REFERRALS : "submits"
    GENETIC_COUNSELLORS ||--o{ SPECIALIST_REFERRALS : "receives"
    USERS ||--o{ GENETIC_DATA_CONSENTS : "grants"
```

### Table Directory & Primary Keys
1. `family_groups`: Multi-generational group entity linked to `user_id`.
2. `family_members`: Individual pedigree nodes (`name`, `relationship_type`, `sex`, `generation`, `is_proband`, `is_carrier`, `is_deceased`).
3. `family_relationships`: Directed edge table connecting family members (`parent-child`, `spousal`, `sibling`).
4. `family_health_conditions`: Documented conditions (`condition_name`, `age_at_diagnosis`, `is_confirmed_genetic`).
5. `genetic_test_records`: Laboratory testing history (`test_name`, `test_type`, `lab_name`, `result_summary`).
6. `genetic_variants`: Specific polymorphisms (`gene_symbol`, `variant_name`, `rs_id`, `acmg_classification`).
7. `inheritance_observations`: Algorithmic pattern observations (`pattern_type`, `confidence_level`).
8. `carrier_screening_information`: Educational carrier conditions catalog (`condition_name`, `inheritance_mode`).
9. `preconception_plans`: Checklist milestones, teratogen reviews, and appointment questions.
10. `genetic_risk_summaries`: 7-point structured risk assessment reports.
11. `genetic_evidence_sources`: Academic citations and clinical guidelines (`PMID`, `source_title`, `url`).
12. `genetic_counsellors`: Directory of certified practitioners (`full_name`, `credentials`, `city`, `telehealth`).
13. `specialist_referrals`: Patient consultation requests (`referral_status`, `data_sharing_consent`).
14. `genetic_data_consents`: Granular DPDP consent state toggles.

---

## 9. Zero-Trust Privacy & Statutory Disclaimers

### A. Granular Privacy Switches (`PrivacyConsentView.tsx`)
- **Family History Storage**: Authorizes multi-generational data persistence.
- **Genetic Record Processing**: Controls variant and carrier status caching.
- **Partner Data Linkage**: Requires mutual affirmative authorization.
- **Anonymized Research Contribution**: Opt-in only cohort aggregation.
- **Cryptographic JSON Export**: 1-click download of all stored genetics records.
- **Confirmation-Guarded Purge**: Hard deletion requiring typing `CONFIRM_PURGE_ALL_DATA`.

### B. Mandatory Statutory Clinical Notice
> [!WARNING]
> **STATUTORY CLINICAL NOTICE**  
> MediPredict AI provides educational genetic and family-history risk awareness. It does not diagnose genetic conditions, determine reproductive outcomes, or replace clinical genetic testing and professional genetic counselling.

---

## 10. Advanced Genetic Counselor Discovery & Clinical Support Network

The **Find a Licensed Genetic Counselor** portal (`apps/web/app/clinical-support/find-counselor/page.tsx`) provides an open-access, board-verified clinical discovery engine connecting patients, couples, and referring clinicians with certified genetic specialists.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               GENEWISE AI CLINICAL SUPPORT NETWORK ARCHITECTURE                        │
├────────────────────────────┬─────────────────────────────┬─────────────────────────────┤
│  Verified Directory        │  AI Doctor Prep Wizard      │  Telehealth Booking Engine  │
│  NSGC, ABGC, BGCI, GCRB    │  5-Step Brief Synthesis     │  Protected Video Rooms      │
├────────────────────────────┼─────────────────────────────┼─────────────────────────────┤
│  Loci Filter Chips         │  Subspecialty Pills         │  Admin Verification Portal  │
│  BRCA1, CFTR, LDLR, FBN1   │  Cardio, Onco, Neuro, Rare  │  Audit-Hashed Credentials   │
└────────────────────────────┴─────────────────────────────┴─────────────────────────────┘
```

### A. Certified Board Credentials & Global Compliance
- **United States**: American Board of Genetic Counseling (ABGC) & National Society of Genetic Counselors (NSGC). GINA federal non-discrimination protections.
- **India**: Board of Genetic Counseling India (BGCI) certification & National Medical Commission (NMC) specialist standards. Multi-language consultations in Hindi, Marathi, Bengali, Tamil, Telugu, and Gujarati.
- **United Kingdom & Europe**: Genetic Counsellor Registration Board (GCRB) and European Board of Medical Genetics (EBMG). NHS Referral and private consultation workflows.

### B. Multi-Attribute Real-Time Search & Loci Targeting
- **Target Gene Loci Search**: Real-time filtering by clinically actionable loci (`BRCA1`, `BRCA2`, `CFTR`, `LDLR`, `FBN1`, `HFE`, `GAA`, `G6PD`, `HTT`, `SMN1`, `DPYD`).
- **Subspecialty Categorization**: Cardiogenetics, Oncogenetics, Neurogenetics, Pediatric & Rare Diseases, Prenatal Genetics, Pharmacogenetics, and Clinical Genomics.
- **Country & Telehealth Selectors**: Filter by practice location (US, India, UK) and active telehealth video consultation availability.

### C. 5-Step AI Doctor Preparation Wizard (`DoctorPrepWizardModal.tsx`)
1. **Purpose & Goals**: 8 clinical consultation categories (Cancer, Rare Disease, Cardiovascular, Prenatal, Neurogenetics, Pharmacogenomics, Metabolic, Unexplained Pedigree).
2. **Family History**: Multi-generational pedigree builder capturing maternal/paternal lineage and diagnosis ages.
3. **Biomarkers & Genes**: Target gene loci selection and clinical note context.
4. **AI Brief Synthesis**: Formulates consultation purpose, top 5 high-yield questions for the counselor, checklist of records to bring, and ACMG screening topics.
5. **Review & Follow-Up**: 1-click clinical PDF export, clipboard copy, and direct appointment scheduling.

### D. Telehealth Booking & Appointment Lifecycle (`CounselorBookingModal.tsx`)
- Status lifecycle tracking: `pending` → `accepted` → `rescheduled` → `cancelled`.
- Zero-Trust protected telehealth meeting room generation: `https://meet.genewise.ai/telehealth/cgc-<uuid>`.
- Cryptographic FIPS 140-3 HMAC audit token generation for all patient intake transmissions.
- Pre-consultation preparation checklist provided upon confirmation.

### E. Database Schema & Row-Level Security
- Tables: `directory_counselors`, `counselor_credentials`, `counselor_verification_history`, `appointment_requests`, `saved_counselors`, `consultation_preparations`.
- RLS Policies: Public read-only access for directory listings; patient-isolated access for saved bookmarks and appointment requests; administrative access for credential approvals and audits.

---

## 11. Complete Genetics Learning Academy & Certificate Registry v4.0

The **GeneWise AI Genetics Learning Academy** (`/academy` and `/academy/catalog`) is an enterprise-grade, clinical-grade genetics education and certification system designed to build deep genomic literacy across patients, clinicians, and researchers.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│               GENEWISE AI GENETICS LEARNING ACADEMY v4.0 ARCHITECTURE                  │
├────────────────────────────┬─────────────────────────────┬─────────────────────────────┤
│  12-Course Curriculum      │  Multimedia Player          │  10 Virtual Laboratories    │
│  GEN-101 to GEN-112        │  Video, 3D Canvas, AI Tutor │  In Silico Simulations      │
├────────────────────────────┼─────────────────────────────┼─────────────────────────────┤
│  Timed Course Examination  │  Official Certificate       │  Zero-PII Public Registry   │
│  80% Pass Gate + Review    │  A4 Landscape + SHA-256     │  /verify-certificate        │
└────────────────────────────┴─────────────────────────────┴─────────────────────────────┘
```

### A. 12-Course Comprehensive Curriculum (GEN-101 to GEN-112)

The Academy curriculum spans foundational molecular biology, clinical inheritance patterns, laboratory variant classification, pediatric rare diseases, and ethical preconception counseling:

| Code | Course Title | Difficulty | Est. Hours | Chapters | Lessons | Key Clinical Focus |
|:---|:---|:---:|:---:|:---:|:---:|:---|
| **GEN-101** | Genetics Fundamentals: DNA, Genes & Chromosomes | Beginner | 3.5 | 5 | 15 | DNA double helix, transcription, translation, chromosome morphology |
| **GEN-102** | Dominant vs. Recessive: How Traits Traverse Generations | Beginner | 4.0 | 5 | 15 | Autosomal dominant/recessive, Punnett square logic, penetrance vs expressivity |
| **GEN-103** | Reading Family Trees: A Patient's Guide to Pedigrees | Beginner | 3.0 | 5 | 15 | Standardized NSGC pedigree notation, generational cohorts, proband identification |
| **GEN-104** | Understanding Carrier Screening: Protecting Future Generations | Intermediate | 4.5 | 5 | 15 | Carrier state biology, expanded carrier screening (ECS), residual risk modeling |
| **GEN-105** | Genetic Testing Explained: Karyotyping to Whole Exome Sequencing | Intermediate | 5.0 | 5 | 15 | Comparative cytogenetics, CMA/microarrays, NGS panels, WES, and WGS triage |
| **GEN-106** | Deciphering Lab Reports: VUS, Pathogenic & Benign Variants | Intermediate | 4.5 | 5 | 15 | 5-tier ACMG/AMP variant classification, ClinVar curation, reclassification |
| **GEN-107** | Hereditary Cancer Syndromes: BRCA, Lynch & Beyond | Advanced | 6.0 | 5 | 15 | NCCN testing guidelines, BRCA1/2, mismatch repair (MLH1/MSH2), cascade testing |
| **GEN-108** | Cardiovascular Genetics: Cardiomyopathies & Channelopathies | Advanced | 5.5 | 5 | 15 | HCM/DCM sarcomere genetics, Long QT syndromes, Marfan/aortopathy screening |
| **GEN-109** | Pharmacogenomics: How Your DNA Governs Drug Response | Advanced | 4.5 | 5 | 15 | CPIC guidelines, CYP2D6/CYP2C19 metabolizer phenotypes, DPYD/TPMT toxicity |
| **GEN-110** | Prenatal Genetics & Reproductive Decision-Making | Advanced | 5.0 | 5 | 15 | NIPT/cfDNA screening, PPV calculation, diagnostic CVS/amniocentesis, PGT-M/A |
| **GEN-111** | Rare Diseases & Inborn Errors of Metabolism | Advanced | 6.5 | 5 | 15 | Newborn screening, metabolic blockades, diagnostic odysseys, Orphanet linkage |
| **GEN-112** | Ethical, Legal & Social Implications of Genomics (ELSI) | Intermediate | 4.0 | 5 | 15 | GINA federal protections, direct-to-consumer caveats, data privacy, disclosure ethics |

### B. Interactive Multimedia Course Player (`/academy/course/[courseId]/lesson/[lessonId]`)

The lesson execution engine supports multiple cognitive modalities:
1. **Clinical Markdown Reader**: Structured learning objectives, high-yield clinical practice pearls, key takeaways, and peer-reviewed PubMed citations (`PMID`).
2. **HTML5 Video Lecture**: Synchronized video player with chapter markers and progress tracking.
3. **3D Molecular Animation Canvas**: Interactive Three.js/Canvas 3D protein structure view with rotation and zoom.
4. **Multilingual Speech Synthesizer**: Native text-to-speech audio playback supporting English, Hindi, Bengali, Tamil, Telugu, Marathi, and Gujarati.
5. **Interactive Chapter Quiz**: Embedded knowledge checks with real-time feedback and explanation modals.
6. **AI Genetics Tutor Sidecar**: Context-aware clinical genetics AI conversational agent answering questions strictly grounded in the active lesson syllabus.

### C. 10 Interactive In Silico Virtual Genetics Laboratories (`/academy/labs`)

Ten browser-executable scientific simulations provide hands-on clinical experimentation:
- **`LAB-DNA-01` DNA Double-Helix Base-Pairing Lab**: In silico nucleotide matching (A-T, G-C, Chargaff rules, hydrogen bonding stability).
- **`LAB-PUN-02` Punnett Square Mendelian Cross Engine**: Monte Carlo simulation of Mendelian monohybrid and dihybrid crosses across 1,000 automated generational trials.
- **`LAB-KARYO-03` Cytogenetic Karyotyping Classifier**: Interactive chromosome pairing and numerical aneuploidy triage (Trisomy 21 Down, Trisomy 18 Edwards, 45,X Turner).
- **`LAB-PED-04` Pedigree Inheritance Pattern Tracer**: Interactive pedigree canvas for deducing Autosomal Dominant, Autosomal Recessive, X-Linked Recessive, and Mitochondrial inheritance.
- **`LAB-VAR-05` ACMG Variant Pathogenicity Classifier**: Multi-criteria variant scoring engine applying ACMG/AMP rules (PVS1 null variants, PM2 population frequency, PP3 computational predictors).
- **`LAB-TEST-06` Clinical Genetic Testing Triage Simulator**: Diagnostic decision engine matching clinical patient presentations to Karyotype, CMA, Single-Gene PCR, Gene Panel, or WES.
- **`LAB-CAR-07` Carrier Screening Residual Risk Calculator**: Bayesian residual risk engine adjusting post-test reproductive risk based on detection rates and carrier frequencies.
- **`LAB-PGX-08` Pharmacogenomic Dosing & Phenotype Simulator**: CPIC dosing algorithm for Warfarin (CYP2C6/VKORC1), Clopidogrel (CYP2C19), and Codeine (CYP2D6).
- **`LAB-NIPT-09` Prenatal Screening & PPV Calculator**: Interactive Positive Predictive Value (PPV) simulator calculating true-positive probability against maternal age distributions.
- **`LAB-BAY-10` Bayesian Recurrence Risk Calculator**: Multi-generational Bayesian probability calculator modeling conditional probabilities and non-penetrance.

### D. Examination & Certificate Issuance Engine (`/academy/course/[courseId]/exam`)

- **Timed Examination**: 10 randomized multiple-choice clinical questions, 20-minute countdown timer, automated anti-cheat visibility tracking.
- **Passing Standard**: 80% passing grade requirement. Instant question review with clinical rationale citations.
- **Official Certificate of Completion** (`/academy/certificates/[certificateId]`):
  - Formatted in A4 Landscape with clinical mint-teal borders (`#00837b`), dark navy accents (`#112128`), and gold seal.
  - Contains mandatory statutory wording:
    > *"Certificate of Completion — This certificate is proudly presented to [LEARNER NAME] for successfully completing [COURSE TITLE] offered by GeneWise AI. Completion Date: [DATE] · Certificate ID: [UNIQUE ID] · Issued by GeneWise AI Learning Academy"*
  - Displays cryptographic SHA-256 signature digest.
  - Features real-time SVG QR code pointing directly to the zero-PII public verification registry.
  - One-click PDF generation and browser print stylesheets.
- **Public Certificate Verification Portal** (`/verify-certificate`):
  - Zero-PII public search by Certificate ID or QR scan.
  - Validates authentication state, issue timestamp, course code, grade, and active status.
  - Flags revoked or tampered certificates with red warning banner.
- **Admin LMS Governance Panel** (`/admin` tab `academy`):
  - Course catalog management, enrollment counters, completion rates, and average grades.
  - One-click certificate revocation with mandatory administrative audit reason and SHA-256 tamper hash.

### E. Database Schema & PostgreSQL Row-Level Security

```sql
-- Core Academy Entities
academy_courses               -- 12 curriculum courses
academy_chapters              -- 60 syllabus chapters
academy_lessons               -- 180 multimedia lessons
academy_quizzes               -- Chapter assessment quizzes
academy_quiz_questions        -- Multi-choice questions & clinical rationales
academy_exams                 -- Comprehensive final examinations
academy_exam_questions        -- Final examination question bank
academy_virtual_labs          -- 10 in silico laboratory definitions
academy_user_enrollments      -- Learner enrollments and active statuses
academy_lesson_progress       -- Granular lesson completion tracking
academy_quiz_submissions      -- Chapter quiz evaluation records
academy_exam_attempts         -- Final exam grading records
academy_lab_submissions       -- Virtual lab experiment completion logs
academy_certificates          -- Cryptographic certificate registry
academy_certificate_revocations -- Administrative revocation audit trail
```

**Row-Level Security Architecture**:
- Public read access for course catalogs, chapters, lessons, quizzes, labs, and valid certificate verification.
- Enforced `auth.uid() = user_id` tenant isolation on enrollments, progress, attempts, and certificate ownership.
- Strict `role IN ('admin', 'superuser')` authorization on course authoring, lab definitions, and certificate revocation.

### F. Statutory Educational Transparency Notice
> [!IMPORTANT]
> **STATUTORY EDUCATIONAL CREDENTIAL NOTICE**  
> All certificates issued by the GeneWise AI Learning Academy are educational completion credentials evidencing mastery of self-paced curriculum materials. They do not constitute a medical license, professional genetic counselling qualification, clinical accreditation, or university degree. For personal medical management, users must consult board-certified medical professionals.
