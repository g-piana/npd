---
title: Low-Latency LLM Ranking for Search and Recommendations
company: linkedin
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/
archetype: recommendation & ranking
modalities:
- text
- tabular
- graph
deployment: production at scale
sme_score: 2
buyer: head of search and recommendations engineering
techniques:
- multi-teacher distillation
- structured pruning (7B to 400M)
- offline LLM summarization of candidates
- LLM-as-encoder embeddings with last-token pooling
- SGLang serving with batched tokenization and prefill-only scoring
- yes/no token probability scoring
transfer_targets:
- e-commerce product search ranking
- job or talent marketplaces
- B2B document and knowledge-base retrieval reranking
tags:
- case
- case/recommendation-and-ranking
---
# Low-Latency LLM Ranking for Search and Recommendations

**Problem shape:** Turn a user's natural-language query plus a large set of candidate items into an ordered relevance ranking under strict latency and per-GPU throughput limits.

| | |
|---|---|
| Output / decision | Relevance scores (derived from yes/no token probabilities) used to rank retrieved job and content candidates for search and recommendations. |
| Buyer | head of search and recommendations engineering |
| Binding constraint | Latency and throughput at scale: scoring dozens to hundreds of candidates per request with LLM-quality relevance within tight serving budgets and GPU cost. |
| Deployment | production at scale |
| Value metric | Up to about 22,000 items/sec/GPU with embedding context vs 290 with full descriptions (2,200 with summaries); roughly 5-10% improvement in auction metrics vs earlier ranking methods; summaries gave 16x input reduction with under 2% quality loss. Self-reported, with limited evaluation detail. |
| SME transferability | 2/5: The pattern of distilling a small ranker and precomputing candidate representations is reusable, but the work needs ML infrastructure expertise, large engagement and relevance training signals, and GPU serving optimization that most small and mid businesses lack. |

**Could transfer to**
- e-commerce product search ranking
- job or talent marketplaces
- B2B document and knowledge-base retrieval reranking

**Techniques:** multi-teacher distillation, structured pruning (7B to 400M), offline LLM summarization of candidates, LLM-as-encoder embeddings with last-token pooling, SGLang serving with batched tokenization and prefill-only scoring, yes/no token probability scoring

Source: [linkedin](https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/) · back to [[case-matrix]]

## My notes

