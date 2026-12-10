---
title: Retrieval-Based Long-History Context for Ads Ranking
company: meta
industry: Tech
year: 2026
source: zenml
url: https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/
archetype: recommendation & ranking
modalities:
- tabular
- time-series/sensor
- graph
deployment: production at scale
sme_score: 2
buyer: ads ranking / machine learning engineering lead
techniques:
- retrieval-augmented design pattern
- query-conditioned relevance scoring
- maximal marginal relevance diversification
- vector index nearest-neighbor search
- embedding quantization
- time-based history aggregation (daily to weekly units)
- asynchronous indexing
transfer_targets:
- E-commerce product recommendation (merchandising/personalization team)
- Streaming or media content ranking (product manager)
- Fintech or banking next-best-offer targeting (marketing analytics lead)
tags:
- case
- case/recommendation-and-ranking
---
# Retrieval-Based Long-History Context for Ads Ranking

**Problem shape:** Turn a very long per-person event history into a small, relevant yet non-redundant context subset for a scoring model under tight per-request latency and storage budgets.

| | |
|---|---|
| Output / decision | A compact set of retrieved historical engagement embeddings supplied as features (inference) or older training examples (training) to ads-ranking models, improving ranking of which ad to show. |
| Buyer | ads ranking / machine learning engineering lead |
| Binding constraint | Latency, storage and compute costs that scale linearly to quadratically with history length, plus catastrophic forgetting of older patterns in models trained on rolling windows. |
| Deployment | production at scale |
| Value metric | Company-reported ~1% CTR lift on Facebook Feed and Reels ads and a 1.2% conversion-rate lift; limited evaluation detail (no sample sizes, durations or confidence intervals). |
| SME transferability | 2/5: The shape (retrieve relevant, diverse slices of long user history for a ranker) is general, but it relies on massive event logs, custom ranking models and vector-serving infrastructure that most small/mid businesses lack. |

**Could transfer to**
- E-commerce product recommendation (merchandising/personalization team)
- Streaming or media content ranking (product manager)
- Fintech or banking next-best-offer targeting (marketing analytics lead)

**Techniques:** retrieval-augmented design pattern, query-conditioned relevance scoring, maximal marginal relevance diversification, vector index nearest-neighbor search, embedding quantization, time-based history aggregation (daily to weekly units), asynchronous indexing

Source: [meta](https://engineering.fb.com/2026/12/04/ml-applications/meta-long-memory-search/) · back to [[case-matrix]]

## My notes

