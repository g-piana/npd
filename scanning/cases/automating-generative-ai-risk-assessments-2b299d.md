---
title: Automating Generative AI Risk Assessments
company: standard_bank_group
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/
archetype: classification & triage
modalities:
- text
- documents/PDF
- code
- web/app interactions
deployment: production limited
sme_score: 3
buyer: head of AI/technology risk and governance
techniques:
- LLM-as-a-judge with narrow yes/no control checks
- evidence-gathering agent over code repos and docs
- adversarial and jailbreak test prompts
- embedding-based semantic consistency checks
- fixed-formula risk scoring
- guardrails and human-in-the-loop intake review
transfer_targets:
- SaaS vendor security questionnaire and due-diligence review
- healthcare or insurance compliance audit teams
- ISO 27001 / SOC 2 audit readiness consultancies
tags:
- case
- case/classification-and-triage
---
# Automating Generative AI Risk Assessments

**Problem shape:** Turn a project's documents, code, and live-behavior test results into a traceable, scored control-by-control risk report under a requirement that humans keep the final approval decision.

| | |
|---|---|
| Output / decision | A risk report scoring each control and risk from Very low to Critical, with evidence links, mapped mitigations, and source policy/standard clauses, for a risk committee to review and approve. |
| Buyer | head of AI/technology risk and governance |
| Binding constraint | Manual document-by-document review is slow and inconsistent (about two weeks per assessment), while the output must be traceable, auditable, and keep final decisions with humans; the LLM judge's accuracy is not validated against expert labels. |
| Deployment | production limited |
| Value metric | Across six assessments, risk report generation took about 2 hours versus a traditional 2-week review; risk scores improved 14% after remediation (self-reported, no baseline or judge accuracy evaluation). |
| SME transferability | 3/5: Checking evidence against a controls checklist is broadly useful for vendor, security, and compliance reviews, but the 300+ bank-specific controls, AWS-heavy setup, and need for accountable human sign-off make packaging for small businesses harder. |

**Could transfer to**
- SaaS vendor security questionnaire and due-diligence review
- healthcare or insurance compliance audit teams
- ISO 27001 / SOC 2 audit readiness consultancies

**Techniques:** LLM-as-a-judge with narrow yes/no control checks, evidence-gathering agent over code repos and docs, adversarial and jailbreak test prompts, embedding-based semantic consistency checks, fixed-formula risk scoring, guardrails and human-in-the-loop intake review

Source: [standard_bank_group](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) · back to [[case-matrix]]

## My notes

