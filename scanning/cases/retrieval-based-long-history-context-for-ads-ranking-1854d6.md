---
title: Retrieval-Based Long-History Context for Ads Ranking
company: meta
industry: Tech
year: 2026
source: zenml
url: https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/
archetype: recommendation & ranking
architecture: RAG pipeline
ai_tooling: false
modalities:
- tabular
- time-series/sensor
deployment: production at scale
sme_score: 1
buyer: head of ads ranking / ads machine-learning engineering lead
techniques:
- query-conditioned retrieval
- vector index nearest-neighbor search
- maximal marginal relevance diversification
- time-bucketed history units (weekly aggregation)
- embedding quantization
- asynchronous indexing
- retrieval-based second-pass training
transfer_targets:
- large e-commerce marketplaces (product recommendation)
- streaming/media platforms (content ranking)
- fintech apps (personalised offers)
tags:
- case
- case/recommendation-and-ranking
---
# Retrieval-Based Long-History Context for Ads Ranking

**Problem shape:** Turn a very long per-person behavior history into a small, relevant and diverse subset of context for each scoring request under tight latency and storage budgets.

| | |
|---|---|
| Output / decision | Retrieved, diversified historical engagement embeddings supplied as features (or older training examples) to ads-ranking models, improving which ads are ranked and shown. |
| Built as | RAG pipeline |
| Buyer | head of ads ranking / ads machine-learning engineering lead |
| Binding constraint | Tight per-request latency and storage/compute costs that grow linearly to quadratically with history length, plus forgetting of older patterns in models trained on rolling windows. |
| Deployment | production at scale |
| Value metric | Reported ~1% CTR lift on Facebook Feed and Reels ads and a 1.2% conversion-rate lift (company-reported, limited evaluation detail). |
| SME transferability | 1/5: It requires huge per-user engagement logs, a custom vector-retrieval infrastructure and in-house ranking models at massive scale, so it only makes sense inside a large tech organisation. |

**Could transfer to**
- large e-commerce marketplaces (product recommendation)
- streaming/media platforms (content ranking)
- fintech apps (personalised offers)

**Techniques:** query-conditioned retrieval, vector index nearest-neighbor search, maximal marginal relevance diversification, time-bucketed history units (weekly aggregation), embedding quantization, asynchronous indexing, retrieval-based second-pass training

Source: [meta](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/) · back to [[case-matrix]]

## My notes

