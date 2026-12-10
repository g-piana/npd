---
title: Replacing LLM Ticket Classification with a Decision Model
company: amazon
industry: Tech
year: 2026
source: zenml
url: https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider/
archetype: classification & triage
architecture: fine-tuned or small model
ai_tooling: false
modalities:
- text
deployment: production at scale
sme_score: 3
buyer: internal ticketing platform owner / engineering operations manager
techniques:
- decision model with closed-option scoring
- confidence threshold tuning
- offline test-set selection
- dual-run shadow rollout via feature flag
- prompt/criteria compression
- autoscaled GPU endpoint
transfer_targets:
- Customer support desks routing emails into fixed queues
- Insurance or claims intake sorting into claim types
- IT helpdesks or MSPs categorizing and routing service requests
tags:
- case
- case/classification-and-triage
---
# Replacing LLM Ticket Classification with a Decision Model

**Problem shape:** Turn incoming support tickets into one label from a fixed list of 20 categories (or none) under high volume, low latency and tight cost limits.

| | |
|---|---|
| Output / decision | A category label from a closed catalog of 20 (or 'none'), with option probabilities and a confidence score; labels are applied only above a tuned confidence threshold. |
| Built as | fine-tuned or small model |
| Buyer | internal ticketing platform owner / engineering operations manager |
| Binding constraint | Cost and latency of a large generative LLM at high ticket volume, plus a 4,096-token context window that forced shortened category criteria and truncation of old comments. |
| Deployment | production at scale |
| Value metric | Reported 78% lower average model-call time (4,215 ms to 897 ms), 70% fewer tokens per ticket, ~98% estimated cost reduction, similar or better labeling performance than Sonnet 4.6 (internal measurements, no detailed scores). |
| SME transferability | 3/5: Ticket triage into fixed categories is a common SME pain, but this case relies on a self-hosted GPU model and high volume for the savings, and needs a technical buyer for setup, tuning and rollout. |

**Could transfer to**
- Customer support desks routing emails into fixed queues
- Insurance or claims intake sorting into claim types
- IT helpdesks or MSPs categorizing and routing service requests

**Techniques:** decision model with closed-option scoring, confidence threshold tuning, offline test-set selection, dual-run shadow rollout via feature flag, prompt/criteria compression, autoscaled GPU endpoint

Source: [amazon](https://strandsagents.com/blog/amazon-saves-millions-replacing-sonnet-with-strands-decider/) · back to [[case-matrix]]

## My notes

