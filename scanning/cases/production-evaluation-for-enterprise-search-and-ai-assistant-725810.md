---
title: Production Evaluation for Enterprise Search and AI Assistant
company: glean
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=hzWv-apa4k4
archetype: search, retrieval & QA
architecture: RAG pipeline
ai_tooling: true
modalities:
- text
- documents/PDF
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: head of search/AI engineering
techniques:
- usage-derived eval sets
- synthetic QA generation from corpus
- LLM and agentic judges
- recall@k and MAP metrics
- index-state replay
- online controlled experiments
transfer_targets:
- e-commerce search teams
- legal research platforms
- customer support knowledge-base vendors
tags:
- case
- case/search-retrieval-and-qa
---
# Production Evaluation for Enterprise Search and AI Assistant

**Problem shape:** Turn logged user interactions and synthetic question sets into regression metrics and release decisions for a retrieval-and-answer system under changing indexes, per-customer access permissions and sparse feedback.

| | |
|---|---|
| Output / decision | Offline and online quality metrics (retrieval recall, context selection, answer and citation quality) and ship/no-ship decisions for ranking and assistant changes. |
| Built as | RAG pipeline |
| Buyer | head of search/AI engineering |
| Binding constraint | Generic benchmarks miss customer-specific corpora, permissions and signals; click and citation labels are incomplete, synthetic sets saturate, LLM judgments are noisy, user feedback is sparse, and historical index state is hard to reproduce. |
| Deployment | production at scale |
| Value metric | not stated |
| SME transferability | 1/5: It is an internal evaluation workflow for a large enterprise search vendor that needs large usage logs, connector infrastructure and an in-house ML team, so it is not a product an SME would buy. |

**Could transfer to**
- e-commerce search teams
- legal research platforms
- customer support knowledge-base vendors

**Techniques:** usage-derived eval sets, synthetic QA generation from corpus, LLM and agentic judges, recall@k and MAP metrics, index-state replay, online controlled experiments

Source: [glean](https://www.youtube.com/watch?v=hzWv-apa4k4) · back to [[case-matrix]]

## My notes

