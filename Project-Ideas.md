# Project Idea 1: MedVision + Explainability: Medical Image Analysis with Interpretable AI

**Documentation:** [https://hiperhealth.github.io/hiperhealth/](https://hiperhealth.github.io/hiperhealth/)  
**License:** MIT License: [Link to License](https://github.com/hiperhealth/hiperhealth/blob/main/LICENSE)  
**Code of Conduct:** [Code of Conduct](https://github.com/hiperhealth/hiperhealth/blob/main/CODE_OF_CONDUCT.md)

## Abstract

hiperhealth currently provides powerful text-based clinical workflows through its skill pipeline engine. However, visual diagnostic information — one of the most valuable data sources in clinical practice — is entirely absent. Visual symptoms often provide critical diagnostic clues that text alone cannot capture:

- **Skin conditions:** Rashes, lesions, discoloration patterns
- **Nail abnormalities:** Clubbing, Beau's lines, melanonychia, koilonychia
- **Eye examination:** Conjunctival pallor, jaundice, arcus senilis, pterygium
- **Tongue assessment:** Coating, glossitis, geographic tongue, macroglossia
- **Nutritional analysis:** Portion sizes, food composition, calorie estimation from meal photos

### Current challenges

- Physicians lack automated tools to pre-screen patient-submitted photos before examination
- Black-box AI models create liability and trust concerns in healthcare settings
- No standardized way to capture visual observations in FHIR format within hiperhealth
- Nutritional counseling relies on patient self-reporting, which is highly inaccurate
- No integration between visual findings and the existing differential diagnosis pipeline

### Why [MONAI](https://project-monai.github.io/) as the foundation?

[MONAI](https://project-monai.github.io/) is the leading open-source, PyTorch-based framework for healthcare imaging AI, developed by NVIDIA and King's College London. It provides:

- **Pre-trained Model Zoo:** Transfer-learning-ready backbones for medical imaging
- **Medical-Specific Transforms:** Normalization, augmentation, and preprocessing designed for clinical image characteristics
- **Evaluation Metrics:** Domain-specific metrics for model performance assessment
- **FHIR & DICOM Support:** Via MONAI Deploy, enabling standardized clinical data output
- **Industry Trust:** Used by Mayo Clinic, Siemens Healthineers, and research institutions worldwide

### How this fits into hiperhealth's architecture

The hiperhealth pipeline engine already supports composable skills via the `BaseSkill` interface and external skill distribution via `channels` (Git repositories hosting installable skills). 
MedVision is architecturally a **channel** — a single repository containing multiple installable skills that physicians can selectively enable or disable per consultation:

```
Pipeline
  ├── PrivacySkill (built-in)         → screening
  ├── ExtractionSkill (built-in)      → intake
  ├── medvision.skin_analysis         → intake, diagnosis  ← NEW
  ├── medvision.eye_analysis          → intake, diagnosis  ← NEW
  ├── medvision.nutrition_analysis    → intake             ← NEW
  └── DiagnosticsSkill (built-in)     → diagnosis, exam
```

Each MedVision skill uses `check_requirements()` to request relevant images via the Inquiry system, processes them in `execute()` using MONAI models, and injects visual observations into `ctx.results` — where `DiagnosticsSkill` can incorporate them into the LLM-generated differential diagnosis.

## Architecture

### Channel repository structure

```
medvision/                              ← Git repository (the "channel")
├── skills-channel.yaml                 ← Channel manifest
├── README.md
├── LICENSE
├── shared/                             ← Shared utilities across all skills
│   ├── preprocessing.py                ← Image normalization, quality validation
│   ├── explainability.py               ← Grad-CAM, SHAP wrapper utilities
│   ├── fhir_builder.py                 ← FHIR Observation resource builder
│   ├── confidence.py                   ← Calibration, uncertainty quantification
│   └── models/                         ← Shared model loading & caching
│       └── registry.py                 ← Model download/cache management
├── skills/
│   ├── skin_analysis/
│   │   ├── skill.yaml
│   │   ├── skill.py                    ← SkinAnalysisSkill(BaseSkill)
│   │   └── labels.json                 ← SNOMED CT mappings for skin conditions
│   ├── nail_analysis/
│   │   ├── skill.yaml
│   │   ├── skill.py                    ← NailAnalysisSkill(BaseSkill)
│   │   └── labels.json
│   ├── eye_analysis/
│   │   ├── skill.yaml
│   │   ├── skill.py                    ← EyeAnalysisSkill(BaseSkill)
│   │   └── labels.json
│   ├── tongue_analysis/
│   │   ├── skill.yaml
│   │   ├── skill.py                    ← TongueAnalysisSkill(BaseSkill)
│   │   └── labels.json
│   ├── ear_analysis/
│   │   ├── skill.yaml
│   │   ├── skill.py                    ← EarAnalysisSkill(BaseSkill)
│   │   └── labels.json
│   └── nutrition_analysis/
│       ├── skill.yaml
│       ├── skill.py                    ← NutritionEstimatorSkill(BaseSkill)
│       └── food_db.json               ← Nutritional reference data
└── tests/
    ├── test_skin.py
    ├── test_explainability.py
    └── conftest.py
```


### Data flow through the pipeline

```
Patient image → MONAI transforms → Fine-tuned model → Predictions
                                                          ↓
                                        ┌─────────────────┼─────────────────┐
                                        ↓                 ↓                 ↓
                                  Grad-CAM map    Confidence score    FHIR Observation
                                        ↓                 ↓                 ↓
                                  ctx.results      ctx.results        ctx.results
                                        ↓
                            DiagnosticsSkill reads visual observations
                                        ↓
                            LLM differential diagnosis incorporates
                            visual findings alongside text symptoms
```

## Current State

- No computer vision capabilities in hiperhealth
- Image upload infrastructure exists in hiperhealth-web but is unused for analysis (Issue #39)
- No MONAI integration
- No explainability framework for AI decisions
- No FHIR Observation resources for visual findings
- Nutritional assessment is entirely manual
- The `BaseSkill` interface, `SkillRegistry`, and channel system are fully implemented and ready for external skill creation

## Tasks

- [ ] **Phase 1: Foundation**
  - [ ] Set up the `medvision` channel repository with `skills-channel.yaml`
  - [ ] Implement shared preprocessing pipeline using MONAI transforms (normalization, quality checks, augmentation)
  - [ ] Build model registry for downloading, caching, and version-managing pre-trained weights
  - [ ] Implement Grad-CAM and SHAP explainability wrapper using PyTorch hooks
  - [ ] Create FHIR Observation schema builder with SNOMED CT/LOINC code mappings

- [ ] **Phase 2: Body Region Skills**
  - [ ] **SkinAnalysisSkill** — Fine-tune pre-trained ViT/DINOv2 on ISIC skin lesion dataset; classify melanocytic nevi, melanoma, basal cell carcinoma, etc.
  - [ ] **EyeAnalysisSkill** — Fine-tune on public ophthalmology datasets for conjunctival pallor, jaundice, arcus senilis detection
  - [ ] **NailAnalysisSkill** — Fine-tune for clubbing, Beau's lines, melanonychia, koilonychia
  - [ ] **TongueAnalysisSkill** — Fine-tune for coating patterns, glossitis, geographic tongue
  - [ ] **EarAnalysisSkill** — Fine-tune for otoscopic image classification
  - [ ] Implement `check_requirements()` with image-type Inquiry for each skill
  - [ ] Write `skill.yaml` manifests with correct stage bindings and metadata

- [ ] **Phase 3: Nutrition Skill**
  - [ ] **NutritionEstimatorSkill** — Integrate food recognition model (fine-tuned on Food-101/Nutrition5k datasets)
  - [ ] Implement calorie, macronutrient, and key micronutrient estimation
  - [ ] Support optional physician notes (seasoning, cooking method) via supplementary Inquiry

- [ ] **Phase 4: Pipeline Integration**
  - [ ] Wire visual observations into `ctx.extras['prompt_fragments']` so DiagnosticsSkill incorporates them
  - [ ] Implement `pre()` hook for injecting visual context into diagnosis prompts
  - [ ] Test end-to-end flow: image upload → MONAI inference → saliency map → diagnosis enrichment
  - [ ] Implement `runner.disabled()` compatibility for A/B comparison with and without visual skills

- [ ] **Phase 5: Quality & Documentation**
  - [ ] Implement confidence calibration (temperature scaling) for each classifier
  - [ ] Implement out-of-distribution detection for flagging unusual inputs
  - [ ] Bias audit across skin tones and demographics (Fitzpatrick scale for skin)
  - [ ] Write comprehensive skill documentation (architecture, interpretation guide, limitations)
  - [ ] Achieve ≥85% accuracy on held-out test sets with calibrated confidence
  - [ ] Write unit and integration tests for all skills

## Expected Outcomes

**6 installable hiperhealth skills** packaged as a channel:

- `medvision.skin_analysis` — Skin lesion classification with dermatological condition detection
- `medvision.nail_analysis` — Nail abnormality classification
- `medvision.eye_analysis` — Ocular surface and anterior segment observation
- `medvision.tongue_analysis` — Tongue coating and morphology assessment
- `medvision.ear_analysis` — Otoscopic image classification
- `medvision.nutrition_analysis` — Meal image nutritional estimation

**Explainability module** producing for each analysis:
- Grad-CAM heatmaps showing decision-relevant image regions
- SHAP values for feature importance
- Calibrated confidence intervals
- Uncertainty estimates for out-of-distribution detection

**FHIR-compliant visual Observation resources** containing:
- Region tags (e.g., `"conjunctiva"`, `"nail bed"`, `"skin lesion"`)
- Clinical codes (SNOMED CT or LOINC)
- Confidence scores and uncertainty bounds
- Image references and ROI coordinates

**Nutritional analysis output:**
- Calorie estimates with ±20% accuracy target
- Macronutrient breakdown (protein, carbohydrates, fats)
- Key micronutrient estimates (vitamins, minerals)
- Optional seasoning/oil annotations from physician input

**Pipeline integration:**
- All skills use the standard `BaseSkill` interface with `check_requirements()`, `pre()`, `execute()`, `post()` hooks
- Visual findings automatically feed into `DiagnosticsSkill` via prompt fragments
- Skills are installable via `SkillRegistry.install_skill('medvision.skin_analysis')`
- Skills can be selectively enabled/disabled per consultation using `runner.disabled()`

**Model performance documentation:**
- Per-class accuracy, precision, recall metrics
- Calibration curves (predicted vs. actual confidence)
- Failure mode analysis
- Bias audit report (fairness across skin tones using Fitzpatrick scale)

## Details

**Prerequisites:**

- Strong Python proficiency with PyTorch
- Willingness to learn (PyTorch-based, well-documented)
- Understanding of transfer learning and fine-tuning pre-trained vision models
- Familiarity with explainable AI techniques (Grad-CAM, SHAP)
- Understanding of the hiperhealth `BaseSkill` interface and pipeline architecture
- Experience with model evaluation, calibration, and confidence quantification
- Awareness of ethical AI and bias mitigation in healthcare

**Duration:** 350 hours

**Complexity:** High

**Potential Mentor(s):** Ivan Ogasawara (@xmnlab), Aniket Kumar(@dante1620)

## References

- [hiperhealth Repository](https://github.com/hiperhealth/hiperhealth)
- [hiperhealth Skills Documentation](https://hiperhealth.readthedocs.io/)
- [MONAI — Medical Open Network for AI](https://project-monai.github.io/)
- [MONAI Core (Pre-trained Model Zoo)](https://github.com/Project-MONAI/MONAI)
- [MONAI Model Zoo](https://github.com/Project-MONAI/model-zoo)
- [Grad-CAM: Visual Explanations from Deep Networks](https://arxiv.org/abs/1610.02391)
- [SHAP: Explainable AI](https://github.com/slundberg/shap)
- [DINOv2: Learning Robust Visual Features](https://arxiv.org/abs/2304.07193)
- [FHIR Observation Resource](https://www.hl7.org/fhir/observation.html)
- [ISIC Skin Lesion Dataset](https://www.isic-archive.com/)
- [Food-101 Dataset](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/)
- [Fitzpatrick Skin Type Scale](https://en.wikipedia.org/wiki/Fitzpatrick_scale)



# Project Idea 2: Skill-Aware Clinical Pipeline UI for HiperHealth-Web

**Documentation:** [https://hiperhealth.io/hiperhealth](https://hiperhealth.github.io/hiperhealth/)  
**License:** MIT License: [Link to License](https://github.com/hiperhealth/hiperhealth-web/blob/main/LICENSE)  
**Code of Conduct:** [Code of Conduct](https://github.com/hiperhealth/hiperhealth/blob/main/CODE_OF_CONDUCT.md)

## Abstract

The `hiperhealth` Python library provides a powerful, composable skill-based pipeline engine with dynamic requirement checking, iterative inquiry loops, session-backed persistence, and a channel-based skill registry. However, the `hiperhealth-web` frontend currently implements a **fixed, hardcoded linear consultation flow** (demographics → lifestyle → symptoms → mental health → reports → wearable → diagnosis → exams) that exposes none of these capabilities. This project will redesign the web application's consultation workflow to implement a dynamic, skill-aware interface where physicians can select/deselect skills per consultation, trigger iterative requirement checks to discover what patient information is needed, provide answers and custom data fields in a flexible loop, and proceed to the next pipeline stage at their own discretion — even with pending inquiries. Additionally, a Skill Registry administration UI will allow managing external skill channels directly from the browser.

## Motivation

### The architecture gap

The hiperhealth pipeline engine (`src/hiperhealth/pipeline/`) already implements:

- **6 configurable clinical stages:** Screening, Intake, Diagnosis, Exam, Treatment, Prescription
- **Composable skills** with 4 lifecycle hooks: `check_requirements()`, `pre()`, `execute()`, `post()`
- **Inquiry system** with required/supplementary/deferred priority levels
- **Session-backed persistence** using parquet files for multi-visit, asynchronous workflows
- **Skill registry with channels** for installing external skills from Git repositories
- **`runner.disabled()`** for A/B comparisons with and without specific skills

**None of these features are surfaced in the web application.** The current hiperhealth-web UI is a rigid 9-step wizard with hardcoded React routes:

```
/language → /demographics → /lifestyle → /symptoms → /mental
→ /medical-reports → /wearable-data → /diagnosis → /exams → /confirmation
```

Every physician follows the identical path regardless of the patient's condition, available skills, or clinical context. There is no way to:
- Select which skills to activate for a specific consultation
- Ask the system what information it needs before running a stage
- Iteratively provide patient data and re-check requirements
- Add custom data fields not anticipated by the hardcoded forms
- Skip steps or proceed with partial information
- Install or manage external skills from the web interface

### hiperhealth-web current architecture

| Component | Technology                                                                                                                                         | Current state                                              |
| --------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------- |
| Backend   | FastAPI ([[src/research/backend/app/main.py](file:///home/aniketkumar/VSCODE/hiperhealth_project/hiperhealth-web/src/research/backend/app/main.py)](file:///home/aniketkumar/VSCODE/hiperhealth_project/hiperhealth-web/src/research/backend/app/main.py)) | Monolithic 27KB file with hardcoded consultation endpoints |
| Frontend  | React + Vite (`src/research/frontend/`)                                                                                                            | Fixed-route wizard with 9 consultation pages               |
| Database  | SQLite                                                                                                                                             | Patient/consultation persistence                           |
| API flow  | 9 sequential POST endpoints                                                                                                                        | No skill awareness, no requirement checking                |

### Current API endpoints (hardcoded workflow)

```
POST /api/patients
POST /api/consultations/{id}/demographics
POST /api/consultations/{id}/lifestyle
POST /api/consultations/{id}/symptoms
POST /api/consultations/{id}/mental
POST /api/consultations/{id}/medical-reports/upload
POST /api/consultations/{id}/wearable-data/upload
GET  /api/consultations/{id}/diagnosis → POST /diagnosis
GET  /api/consultations/{id}/exams → POST /exams
```

## Tasks

- [ ] **Phase 1: Backend API — Skill & Pipeline Endpoints**
  - [ ] `GET /api/skills` — List all available skills (built-in + installed channel skills)
  - [ ] `GET /api/skills/suggest` — Given symptoms text, suggest relevant skills with required/optional flags
  - [ ] `POST /api/consultations/{id}/skills` — Set active skills for a consultation
  - [ ] `POST /api/consultations/{id}/check-requirements` — Call `runner.check_requirements()` for the current stage, return `Inquiry[]`
  - [ ] `POST /api/consultations/{id}/provide-answers` — Call `session.provide_answers()` with physician-supplied data
  - [ ] `POST /api/consultations/{id}/run-stage` — Execute the current stage with active skills
  - [ ] `GET /api/consultations/{id}/session-state` — Return session clinical data, results, pending inquiries, completed stages
  - [ ] Refactor `main.py()`

- [ ] **Phase 2: Backend API — Channel & Registry Endpoints**
  - [ ] `GET /api/channels` — List registered channels
  - [ ] `POST /api/channels` — Add a new channel (Git URL or local path)
  - [ ] `DELETE /api/channels/{name}` — Remove a channel
  - [ ] `POST /api/channels/{name}/update` — Pull latest from channel source
  - [ ] `GET /api/channels/{name}/skills` — List skills in a channel
  - [ ] `POST /api/skills/{canonical_id}/install` — Install a channel skill
  - [ ] `DELETE /api/skills/{canonical_id}` — Remove an installed skill

- [ ] **Phase 3: Frontend — Dynamic Consultation Workflow**
  - [ ] **PatientIntake component** — Collect chief complaint, basic demographics, symptoms text
  - [ ] **SkillSelectionPanel component** — Display suggested skills with required (locked) and optional (toggleable) states; show skill descriptions and stage bindings
  - [ ] **InquiryLoop component** — Display inquiries grouped by priority (required/supplementary/deferred); form inputs per inquiry (text, dropdown, image upload); "Add Custom Field" button for label+value pairs; "Re-check Requirements" button; "Proceed Anyway" button
  - [ ] **StageResults component** — Display execution results per skill; support structured data, images with overlays, saliency maps
  - [ ] **StageNavigator component** — Show pipeline stages as a stepper; allow proceeding even with pending inquiries; show completed/current/future stages
  - [ ] Replace the current fixed 9-route wizard with the dynamic flow
  - [ ] Implement responsive design for tablet use in clinical settings

- [ ] **Phase 4: Frontend — Skill Registry Admin**
  - [ ] **ChannelManager page** — List channels with status, skill count; add channel by URL; update/remove channels
  - [ ] **SkillBrowser page** — Browse skills per channel; install/remove; show version, description, stage bindings
  - [ ] **InstalledSkills view** — Show all installed skills with enabled/disabled toggle

- [ ] **Phase 5: Testing & Documentation**
  - [ ] pytest for all new backend endpoints (skill listing, requirement checking, answer providing, stage execution, channel management)
  - [ ] React component tests for SkillSelectionPanel, InquiryLoop, StageResults
  - [ ] Integration test: full consultation workflow end-to-end
  - [ ] Update hiperhealth-web README with new API documentation
  - [ ] Write user guide for the dynamic consultation workflow
  - [ ] Write admin guide for channel and skill management

**Prerequisites:**

- Proficiency in Python with FastAPI
- Experience with React (hooks, context, routing)
- Familiarity with REST API design patterns
- Understanding of the hiperhealth pipeline architecture (BaseSkill, StageRunner, Session, SkillRegistry)
- Basic understanding of clinical workflows (beneficial but not required)
- Experience with UI/UX design for form-heavy applications
- Testing experience with pytest and React Testing Library

**Duration:** 175 hours

**Complexity:** Medium

**Potential Mentor(s):** Ivan Ogasawara (@xmnlab), Aniket Kumar(@dante1620)

## References

- [hiperhealth Repository](https://github.com/hiperhealth/hiperhealth)
- [hiperhealth-web Repository](https://github.com/hiperhealth/hiperhealth-web)
- [hiperhealth Skills Documentation](https://hiperhealth.readthedocs.io/)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
