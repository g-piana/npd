---
title: Low-Latency LLM Ranking for Search and Recommendations
company: linkedin
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/
archetype: recommendation & ranking
architecture: fine-tuned or small model
ai_tooling: false
modalities:
- text
- tabular
deployment: production at scale
sme_score: 2
buyer: Head of search and recommendations / product engineering lead at a large marketplace or jobs platform
techniques:
- multi-teacher distillation
- structured pruning (7B to 400M)
- offline LLM summarization of candidates
- LLM-as-encoder embeddings with last-token pooling
- batched prefill scoring with SGLang
- batched tokenization and gRPC serving
transfer_targets:
- E-commerce product search ranking
- Real estate or listings marketplaces
- Enterprise knowledge or document search reranking
tags:
- case
- case/recommendation-and-ranking
---
# Low-Latency LLM Ranking for Search and Recommendations

**Problem shape:** Turn a natural-language query plus a few hundred retrieved candidate items into a relevance-ordered list under strict per-request latency and high throughput limits.

| | |
|---|---|
| Output / decision | Relevance score per query-candidate pair (from yes/no token probabilities) used to rank job search and recommendation results. |
| Built as | fine-tuned or small model |
| Buyer | Head of search and recommendations / product engineering lead at a large marketplace or jobs platform |
| Binding constraint | Latency and GPU throughput: scoring hundreds of candidates per request with long item descriptions, while keeping ranking quality close to a large teacher model. |
| Deployment | production at scale |
| Value metric | About 22,000 items/sec/GPU with embedding context vs 290 with full descriptions; roughly 5-10% improvement in auction metrics vs earlier ranking methods (self-reported, limited evaluation detail). |
| SME transferability | 2/5: The ranking-by-distilled-small-LLM pattern is general, but it requires an in-house ML team, large engagement data for distillation, and GPU serving optimization, so it is not an SME product as built. |

**Could transfer to**
- E-commerce product search ranking
- Real estate or listings marketplaces
- Enterprise knowledge or document search reranking

**Techniques:** multi-teacher distillation, structured pruning (7B to 400M), offline LLM summarization of candidates, LLM-as-encoder embeddings with last-token pooling, batched prefill scoring with SGLang, batched tokenization and gRPC serving

Source: [linkedin](https://www.infoq.com/presentations/scale-llm-ranking-systems-linkedin/) · back to [[case-matrix]]

## My notes

