---
title: Building Continuous Evaluation Systems for AI Medical Scribes
company: composo
industry: Healthcare
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=yqF6XhzbWBk
archetype: anomaly & inspection
architecture: RAG pipeline
ai_tooling: true
modalities:
- text
- audio
deployment: unclear
sme_score: 2
buyer: AI product or clinical safety lead at an ambient scribe vendor or health system
techniques:
- continuous evaluation loop
- failure-mode discovery from production outputs
- expert clinician annotation
- retrieval of similar past cases and corrections
- LLM-as-judge
- few-shot calibration
transfer_targets:
- legal contract review QA
- insurance claims note auditing
- customer support quality assurance
tags:
- case
- case/anomaly-and-inspection
---
# Building Continuous Evaluation Systems for AI Medical Scribes

**Problem shape:** Turn machine-written records and their source conversations into case-specific error flags, especially for dropped critical details, when correctness depends on tacit expert judgment that cannot be written as fixed rules.

| | |
|---|---|
| Output / decision | Per-output evaluation verdicts that flag serious errors (omissions, additions, changes) in AI-generated clinical notes, calibrated against similar past expert-judged cases and corrections. |
| Built as | RAG pipeline |
| Buyer | AI product or clinical safety lead at an ambient scribe vendor or health system |
| Binding constraint | Determining which discrepancies matter is tacit, contextual and shifting expert judgment. Static rubrics and frontier-model judges miss about 1 in 5 serious errors, and expert review cannot scale to every production note. |
| Deployment | unclear |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of retrieving expert-corrected past cases to calibrate an LLM judge is reusable, but it needs a technical buyer, a stream of production outputs and scarce domain experts for labeling. The healthcare setting also adds high-stakes requirements, and the text is a talk summary that gives no deployment details for Composo's own system. |

**Could transfer to**
- legal contract review QA
- insurance claims note auditing
- customer support quality assurance

**Techniques:** continuous evaluation loop, failure-mode discovery from production outputs, expert clinician annotation, retrieval of similar past cases and corrections, LLM-as-judge, few-shot calibration

Source: [composo](https://www.youtube.com/watch?v=yqF6XhzbWBk) · back to [[case-matrix]]

## My notes

