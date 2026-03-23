# Project Idea 1: MedVision + Explainability: Medical Image Analysis with Interpretable AI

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
