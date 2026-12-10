---
title: Building Continuous Evaluation Systems for AI Medical Scribes
company: composo
industry: Healthcare
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=yqF6XhzbWBk
archetype: anomaly & inspection
modalities:
- text
- audio
deployment: unclear
sme_score: 3
buyer: Chief medical information officer / head of AI quality at an ambient scribe vendor or health system
techniques:
- LLM-as-judge
- failure-mode discovery from production outputs
- expert clinician annotation capture
- case-based retrieval of past judgments and corrections
- contextual calibration of evaluations
transfer_targets:
- Legal teams reviewing AI-drafted contracts or case summaries
- Insurance claims adjusters checking AI-generated claim summaries
- Customer support QA managers auditing AI-written responses
tags:
- case
- case/anomaly-and-inspection
---
# Building Continuous Evaluation Systems for AI Medical Scribes

**Problem shape:** Turn machine-generated summaries of long recorded conversations into a per-output pass/fail verdict on omissions, additions and changes under context-dependent, tacit expert standards that cannot be fixed in a rubric.

| | |
|---|---|
| Output / decision | Per-note evaluation verdicts flagging serious errors (omissions, hallucinated additions, altered facts) in AI-generated clinical notes, calibrated against similar past cases and expert corrections. |
| Buyer | Chief medical information officer / head of AI quality at an ambient scribe vendor or health system |
| Binding constraint | Judging which errors matter requires tacit, contextual, shifting expert judgment that static rubrics and frontier-model judges miss, while gold-standard expert review cannot scale to every production output. |
| Deployment | unclear |
| Value metric | Baseline problem figures only: about 1 in 20 AI-generated clinical notes had errors serious enough to cause harm, and about 1 in 5 notes passed by a rubric-based frontier-model judge still contained serious errors. No quantified improvement from Composo's own approach is stated. |
| SME transferability | 3/5: Retrieval-calibrated evaluation against expert corrections is a reusable pattern for any business shipping LLM-generated documents, but it depends on scarce expert annotators and domain-specific judgment, and the text gives no evidence of deployment or measured gains. |

**Could transfer to**
- Legal teams reviewing AI-drafted contracts or case summaries
- Insurance claims adjusters checking AI-generated claim summaries
- Customer support QA managers auditing AI-written responses

**Techniques:** LLM-as-judge, failure-mode discovery from production outputs, expert clinician annotation capture, case-based retrieval of past judgments and corrections, contextual calibration of evaluations

Source: [composo](https://www.youtube.com/watch?v=yqF6XhzbWBk) · back to [[case-matrix]]

## My notes

