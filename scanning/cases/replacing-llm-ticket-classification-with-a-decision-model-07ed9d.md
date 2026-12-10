---
title: Replacing LLM Ticket Classification with a Decision Model
company: amazon
industry: Tech
year: 2026
source: zenml
url: https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider/
archetype: classification & triage
modalities:
- text
deployment: production at scale
sme_score: 4
buyer: internal ticketing platform / operations engineering manager
techniques:
- decision model (option-scoring classifier)
- confidence threshold tuning
- concise label-criteria prompt rewriting
- dual-run shadow comparison on live traffic
- feature-flag rollout/rollback (AppConfig)
- autoscaled GPU endpoint serving
transfer_targets:
- Customer support helpdesk routing at SaaS or e-commerce firms
- Insurance or legal intake email triage
- IT managed service providers sorting incident tickets
tags:
- case
- case/classification-and-triage
---
# Replacing LLM Ticket Classification with a Decision Model

**Problem shape:** Turn incoming support/work tickets into one label from a fixed list of 20 categories (or 'none') under high volume, cost, and latency pressure.

| | |
|---|---|
| Output / decision | A category label from a fixed 20-label catalog (or 'none') per ticket, with option probabilities and a confidence score; labels applied only above a tuned confidence threshold. |
| Buyer | internal ticketing platform / operations engineering manager |
| Binding constraint | Cost and latency of using a general-purpose LLM at high ticket volume, plus a 4,096-token context limit that forced shortened category criteria and truncation of old comments. |
| Deployment | production at scale |
| Value metric | 78% lower average model-call time (4,215 ms to 897 ms), 70% fewer tokens per ticket, ~98% estimated cost reduction, similar or better labeling performance on internal evaluation data (no detailed scores published). |
| SME transferability | 4/5: Closed-label ticket/message triage with a cheap small classifier and shadow-mode rollout is broadly useful, though the cost savings only matter at high volume and need a hosted GPU model and labeled test data. |

**Could transfer to**
- Customer support helpdesk routing at SaaS or e-commerce firms
- Insurance or legal intake email triage
- IT managed service providers sorting incident tickets

**Techniques:** decision model (option-scoring classifier), confidence threshold tuning, concise label-criteria prompt rewriting, dual-run shadow comparison on live traffic, feature-flag rollout/rollback (AppConfig), autoscaled GPU endpoint serving

Source: [amazon](https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider/) · back to [[case-matrix]]

## My notes

