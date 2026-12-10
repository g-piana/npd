---
title: Replacing LLM-Based Candidate Message Classification
company: popp
industry: HR
year: 2026
source: zenml
url: https://explosion.ai/blog/popp-llms-jev
archetype: classification & triage
modalities:
- text
deployment: production at scale
sme_score: 4
buyer: head of product / recruiting operations manager
techniques:
- typed decision model (Jev)
- human annotation of 200-300 production samples per task
- threshold and rule tuning
- shadow testing on 25% of live traffic
- per-decision F1 evaluation
- periodic production sample review
transfer_targets:
- customer support ticket and chat triage
- property management tenant message routing
- healthcare clinic patient messaging triage
tags:
- case
- case/classification-and-triage
---
# Replacing LLM-Based Candidate Message Classification

**Problem shape:** Turn short inbound free-text messages into one of several fixed yes/no or label decisions with confidence scores under tight latency and cost limits, replacing slow generative calls.

| | |
|---|---|
| Output / decision | Per-message typed labels with probabilities (opt-out, no interest, wants a human, contact later, negative sentiment, abusive) that route a deterministic conversation flow: continue, stop, defer, or hand off to a recruiter. |
| Buyer | head of product / recruiting operations manager |
| Binding constraint | Generative LLM calls were costly, slow, sometimes unparseable and gave no confidence scores or per-task baseline; ambiguous category definitions and the need to keep sensitive candidate data on private infrastructure made safe replacement hard. |
| Deployment | production at scale |
| Value metric | 76% reduction in token costs across replaced decisions; median latency from about 1.5s to 0.2s; improved F1 for every decision (self-reported, not independently verified) |
| SME transferability | 4/5: The workflow of sampling logs, labelling a few hundred examples, tuning a small classifier and shadow testing is cheap and repeatable for any business running LLM-based message triage, though it requires some ML tooling and labelling effort. |

**Could transfer to**
- customer support ticket and chat triage
- property management tenant message routing
- healthcare clinic patient messaging triage

**Techniques:** typed decision model (Jev), human annotation of 200-300 production samples per task, threshold and rule tuning, shadow testing on 25% of live traffic, per-decision F1 evaluation, periodic production sample review

Source: [popp](https://explosion.ai/blog/popp-llms-jev) · back to [[case-matrix]]

## My notes

