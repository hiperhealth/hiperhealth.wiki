# Project Idea 1: PluginHealth: Modular Medical Specialty Framework

**Documentation:** [https://hiperhealth.readthedocs.io/](https://hiperhealth.github.io/hiperhealth/)  
**License:** MIT License: [Link to License](https://github.com/hiperhealth/hiperhealth/blob/main/LICENSE)  
**Code of Conduct:** [Code of Conduct](https://github.com/hiperhealth/hiperhealth/blob/main/CODE_OF_CONDUCT.md)

## Abstract

This project aims to refactor hiperhealth's monolithic diagnosis pipeline into a modular, plugin-based architecture that enables medical specialties (Ayurveda, Traditional Medicine, Mental Health, Orthomolecular Medicine) to be added as isolated plugins without modifying core code. The goal is to create an extensible framework with a pipeline runner, step abstraction, and hook system that allows plugins to inject custom behavior at strategic points in the diagnosis workflow. This integration will position hiperhealth as a truly integrative healthcare platform suitable for diverse medical approaches and clinical workflows.

## Motivation

hiperhealth currently has a tightly coupled diagnosis pipeline where all logic (intake → symptoms → diagnosis → treatment) is monolithic. Adding new medical specialties or alternative medicine approaches requires:

- Directly modifying core codebase
- Risk of breaking existing functionality
- Code conflicts across features
- Difficulty in maintaining and testing integrations

By creating a plugin architecture at the core level:

- Medical specialties can be developed independently as plugins
- Community contributors can extend hiperhealth without touching core code
- Different deployments can enable only relevant medical approaches
- The platform becomes suitable for hospitals, wellness clinics, and research institutions with varying needs
- Integrative medicine becomes first-class: conventional + complementary treatments coexist naturally

This project focuses on architectural refactoring to create a robust plugin system with well-defined contracts, inspired by modern plugin architectures.

## Current State

- Diagnosis logic is monolithic and tightly coupled
- No separation between core pipeline and specialty-specific logic
- No standardized extension mechanism exists
- Adding features requires core code modifications
- Difficult for community contributors to extend functionality

## Tasks

- [ ] Design and implement core type system (`Context`, `StepResult`, `Prompt`, `RequestSpec`)
- [ ] Create abstract `Plugin` base class with 7 strategic hook methods
- [ ] Implement `Step` interface for pipeline stages
- [ ] Build `Pipeline` runner with plugin orchestration and LLM abstraction
- [ ] Migrate existing diagnosis logic into 6 core steps (Intake, Symptoms, Tests, Diagnosis, Treatment, Prescription)
- [ ] Develop 3 reference plugins (Ayurveda, Mental Health, Orthomolecular Medicine)
- [ ] Implement plugin priority system and hook execution order
- [ ] Create comprehensive documentation (architecture guide, plugin developer guide, migration guide)
- [ ] Write unit and integration tests (90%+ coverage target)
- [ ] Build demo CLI and FastAPI applications showcasing plugin enable/disable

## Expected Outcomes

- Fully functional plugin system with 7 hook points (`before_step_start`, `before_request_emit`, `validate_input`, `before_llm`, `modify_prompt`, `after_llm`, `after_step_finish`)
- LLM provider abstraction enabling OpenAI, Azure, local models without vendor lock-in
- 6 migrated core steps representing complete diagnosis pipeline
- 3 working example plugins demonstrating real-world use cases
- Comprehensive documentation including:
  - Architecture design document
  - Plugin developer guide with examples
  - Migration guide for existing deployments
  - API reference documentation
- Test suite with 90%+ coverage
- Demo applications (CLI + web) showing plugin system in action
- Zero breaking changes to existing hiperhealth API

## Details

**Prerequisites:**

- Strong proficiency in Python and object-oriented design
- Understanding of software design patterns (Strategy, Observer, Chain of Responsibility)
- Familiarity with FastAPI and Pydantic
- Experience with healthcare domain or willingness to learn medical workflows
- Knowledge of abstract base classes and plugin architectures
- Understanding of LLM integration patterns

**Duration:** 350 hours

**Complexity:** Medium-High

**Potential Mentor(s):** Ivan Ogasawara (@xmnlab), Aniket Kumar (@dante1620)

## References

- [hiperhealth Repository](https://github.com/hiperhealth/hiperhealth)
- [Issue #82: Plugin Architecture Refactor](https://github.com/hiperhealth/hiperhealth/issues/82)
- [FHIR Resources](https://www.hl7.org/fhir/)



# Project Idea 2: MedVision + Explainability: Medical Image Analysis with Interpretable AI

**Documentation:** [https://hiperhealth.readthedocs.io/](https://hiperhealth.readthedocs.io/)  
**License:** MIT License: [Link to License](https://github.com/hiperhealth/hiperhealth/blob/main/LICENSE)  
**Code of Conduct:** [Code of Conduct](https://github.com/hiperhealth/hiperhealth/blob/main/CODE_OF_CONDUCT.md)

## Abstract

This project aims to build an interpretable computer vision system that extracts clinical observations from patient-submitted medical images (eyes, nails, skin, tongue, ears) and meal photos for nutritional analysis. The goal is to create a trustworthy AI assistant that provides region-tagged visual observations with confidence scores and saliency maps, enabling physicians to understand AI reasoning and make informed clinical decisions. Additionally, the system will estimate nutritional content from meal images to support dietary counseling.

## Motivation

hiperhealth currently focuses on text-based diagnosis workflows, missing valuable visual diagnostic information available in clinical photography. Visual symptoms often provide critical diagnostic clues:

- **Skin conditions:** Rashes, lesions, discoloration
- **Nail abnormalities:** Clubbing, Beau's lines, melanonychia
- **Eye examination:** Conjunctival pallor, jaundice, arcus senilis
- **Tongue assessment:** Coating, glossitis, geographic tongue
- **Nutritional analysis:** Portion sizes, food composition, calorie estimation

Current challenges:

- Physicians lack automated tools to pre-screen patient photos
- Black-box AI models create liability concerns in healthcare
- No standardized way to capture visual observations in FHIR format
- Nutritional counseling relies on patient self-reporting (highly inaccurate)

By building an interpretable vision system:

- Physicians get AI-assisted preliminary observations before examination
- Saliency maps show exactly where the model detected abnormalities
- Confidence scores enable risk-appropriate clinical workflows
- Nutritional estimates improve dietary counseling accuracy
- Visual observations integrate seamlessly with existing diagnosis pipeline
- Model decisions are auditable for regulatory compliance

This project focuses on **clinical utility** and **transparency** rather than maximal accuracy alone.

## Current State

- No computer vision capabilities in hiperhealth
- Image upload infrastructure exists but unused (Issue #39)
- No integration with FHIR `Observation` resources for visual findings
- No explainability framework for AI decisions
- Manual nutritional assessment only

## Tasks

- [ ] Design image preprocessing pipeline (normalization, augmentation, quality checks)
- [ ] Implement feature extraction using pre-trained vision transformers (ViT, DINOv2)
- [ ] Build multi-class classifiers for each body region (eyes, nails, skin, tongue, ears)
- [ ] Integrate Grad-CAM or SHAP for generating saliency/attention maps
- [ ] Create FHIR `Observation` schema for visual findings with confidence metadata
- [ ] Implement nutritional estimation model for meal images (calories, macros, micronutrients)
- [ ] Build explainability dashboard showing model reasoning with highlighted regions
- [ ] Collect/curate training datasets for each category (10k+ images per class)
- [ ] Implement uncertainty quantification (confidence calibration)
- [ ] Create physician feedback loop for model refinement
- [ ] Write comprehensive documentation (model architecture, interpretation guide, limitations)
- [ ] Achieve 85%+ accuracy on held-out test sets with calibrated confidence scores

## Expected Outcomes

- Fully functional medical image analysis API with 5 body region classifiers + nutrition estimator
- Explainability module generating:
  - Grad-CAM heatmaps showing decision-relevant image regions
  - SHAP values for feature importance
  - Confidence intervals for predictions
  - Uncertainty estimates for out-of-distribution detection
- FHIR-compliant visual `Observation` resources with:
  - Region tags (e.g., "conjunctiva", "nail bed")
  - Clinical codes (SNOMED CT or LOINC)
  - Confidence scores and uncertainty bounds
  - Image references and ROI coordinates
- Nutritional analysis output:
  - Calorie estimates with ±20% accuracy
  - Macronutrient breakdown (protein, carbs, fats)
  - Key micronutrients (vitamins, minerals)
  - Optional seasoning/oil notes from user input
- Physician-facing UI showing:
  - Original image with overlay highlighting detected regions
  - Ranked list of observations with confidence
  - "Why this prediction?" explainability panel
  - Option to approve/reject/modify AI observations
- Model performance documentation:
  - Accuracy, precision, recall per class
  - Calibration curves (predicted vs actual confidence)
  - Failure mode analysis
  - Bias audit report (fairness across skin tones, demographics)
- Integration with existing diagnosis workflow (seamless addition to patient records)

## Details

**Prerequisites:**

- Strong Python proficiency with deep learning frameworks (PyTorch/TensorFlow)
- Experience with computer vision and transfer learning
- Understanding of explainable AI (XAI) techniques (Grad-CAM, SHAP, LIME)
- Familiarity with medical imaging concepts and FHIR standard
- Knowledge of model evaluation, calibration, and uncertainty quantification
- Experience with data augmentation and handling class imbalance
- Understanding of ethical AI and bias mitigation in healthcare

**Duration:** 350 hours

**Complexity:** High

**Potential Mentor(s):** Ivan Ogasawara (@xmnlab), Aniket Kumar(@dante1620)

## References

- [hiperhealth Repository](https://github.com/hiperhealth/hiperhealth)
- [Grad-CAM: Visual Explanations from Deep Networks](https://arxiv.org/abs/1610.02391)
- [SHAP: Explainable AI for Tree Ensembles](https://arxiv.org/abs/1802.03888)
- [DINOv2: Learning Robust Visual Features](https://arxiv.org/abs/2304.07193)
- [FHIR Observation Resource](https://www.hl7.org/fhir/observation.html)
