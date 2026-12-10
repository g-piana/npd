---
title: Replacing LLM-Based Candidate Message Classification
company: popp
industry: HR
year: 2026
source: zenml
url: https://explosion.ai/blog/popp-llms-jev
archetype: classification & triage
architecture: fine-tuned or small model
ai_tooling: false
modalities:
- text
deployment: production at scale
sme_score: 3
buyer: Head of recruiting operations / talent acquisition manager
techniques:
- typed decision model replacing generative LLM calls
- human annotation of 200-300 production samples
- shadow testing on 25% of live traffic
- threshold and rule tuning
- F1-based per-task evaluation
- periodic production sample review
transfer_targets:
- Customer support teams triaging inbound chat and SMS
- Appointment-based clinics and salons handling reminder replies
- Debt collection or utilities agents classifying opt-outs and complaints
tags:
- case
- case/classification-and-triage
---
# Replacing LLM-Based Candidate Message Classification

**Problem shape:** Turn short incoming user messages into a small set of yes/no or label decisions that route an automated conversation, under tight latency and cost limits and with a need for confidence scores.

| | |
|---|---|
| Output / decision | Per-message typed labels with probabilities (opt-out, not interested, wants human, contact later, negative sentiment, abusive) that decide whether to continue, stop, defer or hand off the candidate conversation. |
| Built as | fine-tuned or small model |
| Buyer | Head of recruiting operations / talent acquisition manager |
| Binding constraint | Generative LLM calls were slow, costly, sometimes unparseable, and gave no calibrated confidence or per-task baseline. Label definitions were ambiguous, and errors are visible to real candidates and customers. |
| Deployment | production at scale |
| Value metric | 76% reduction in token costs; median latency from about 1.5s to 0.2s; improved F1 for each replaced decision (self-reported, not independently verified) |
| SME transferability | 3/5: Any business running message-driven chat flows could use cheap, fast intent and sentiment classifiers, but building and evaluating them needs annotation effort and a technical buyer, and the source is a vendor case study of tooling. |

**Could transfer to**
- Customer support teams triaging inbound chat and SMS
- Appointment-based clinics and salons handling reminder replies
- Debt collection or utilities agents classifying opt-outs and complaints

**Techniques:** typed decision model replacing generative LLM calls, human annotation of 200-300 production samples, shadow testing on 25% of live traffic, threshold and rule tuning, F1-based per-task evaluation, periodic production sample review

Source: [popp](https://explosion.ai/blog/popp-llms-jev) · back to [[case-matrix]]

## My notes

