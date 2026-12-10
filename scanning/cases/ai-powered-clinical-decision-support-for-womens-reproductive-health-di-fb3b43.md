---
title: AI-Powered Clinical Decision Support for Women's Reproductive Health Diagnostics
company: hertility
industry: Healthcare
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=SPN0kAENr00
archetype: classification & triage
modalities:
- tabular
- images
- text
- documents/PDF
deployment: production limited
sme_score: 2
buyer: clinical director / medical director of a telehealth provider
techniques:
- Bayesian network
- computer vision image classification
- object detection and segmentation (PyTorch)
- LLM letter generation with agentic validation loops
- human-in-the-loop two-step review
- holdout sets and fresh-clinician evaluation
transfer_targets:
- veterinary clinics (imaging triage and report drafting)
- physiotherapy/dental practices (intake plus imaging to draft clinical notes)
- industrial equipment inspection firms (image classification and report generation with expert sign-off)
tags:
- case
- case/classification-and-triage
---
# AI-Powered Clinical Decision Support for Women's Reproductive Health Diagnostics

**Problem shape:** Turn a person's structured questionnaire answers, lab values and batches of unlabeled images into ranked probabilistic findings and a draft clinician letter under strict regulatory and clinician-trust requirements.

| | |
|---|---|
| Output / decision | Independent probability estimates for 18 reproductive health conditions with transparent contributing factors; automatically classified and segmented ultrasound images; and a drafted clinical letter for two-step clinician review. |
| Buyer | clinical director / medical director of a telehealth provider |
| Binding constraint | Regulatory compliance (UK/EU medical device rules) and the need for clinician trust and transparency, while limiting automation bias in validation and keeping clinician time per case low. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The shape (structured intake plus images to a probabilistic finding and a reviewed draft report) is reusable, but it relies on a proprietary dataset of about one million labeled assessments, clinician review capacity, and medical-device regulation that small businesses cannot easily replicate. |

**Could transfer to**
- veterinary clinics (imaging triage and report drafting)
- physiotherapy/dental practices (intake plus imaging to draft clinical notes)
- industrial equipment inspection firms (image classification and report generation with expert sign-off)

**Techniques:** Bayesian network, computer vision image classification, object detection and segmentation (PyTorch), LLM letter generation with agentic validation loops, human-in-the-loop two-step review, holdout sets and fresh-clinician evaluation

Source: [hertility](https://www.youtube.com/watch?v=SPN0kAENr00) · back to [[case-matrix]]

## My notes

