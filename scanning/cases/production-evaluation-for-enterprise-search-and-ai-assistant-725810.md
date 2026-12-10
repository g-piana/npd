---
title: Production Evaluation for Enterprise Search and AI Assistant
company: glean
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=hzWv-apa4k4
archetype: search, retrieval & QA
modalities:
- text
- documents/PDF
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: head of search/AI engineering
techniques:
- usage-derived eval sets from click/citation logs
- synthetic QA generation from corpus
- LLM and agentic judges
- offline eval orchestrator with production runners
- recall@k and ranking-shuffle metrics
- controlled online experiments and monitoring
transfer_targets:
- SaaS companies embedding RAG assistants in their products
- Customer support teams running knowledge-base chatbots
- Law and consulting firms with internal document search
tags:
- case
- case/search-retrieval-and-qa
---
# Production Evaluation for Enterprise Search and AI Assistant

**Problem shape:** Turn logged user interactions and synthetic question sets into trustworthy quality scores and release decisions for a retrieval-and-answer system under changing corpora, access permissions, and noisy or missing ground truth.

| | |
|---|---|
| Output / decision | Offline and online quality metrics (retrieval recall, ranking change, answer and citation quality) used to decide whether ranking or assistant changes ship, plus ongoing production monitoring. |
| Buyer | head of search/AI engineering |
| Binding constraint | Generic public benchmarks miss customer-specific corpora, permissions and signals; labels from clicks and citations are incomplete, historical chats lack canonical answers, synthetic sets saturate, judgments are noisy, user feedback is sparse, and index state is hard to reproduce. |
| Deployment | production at scale |
| Value metric | not stated |
| SME transferability | 3/5: Any team shipping a RAG or search feature needs an evaluation harness built from its own logs and documents, but the full workflow depends on substantial traffic, logging infrastructure and an engineering team, and the write-up reports no quantified results. |

**Could transfer to**
- SaaS companies embedding RAG assistants in their products
- Customer support teams running knowledge-base chatbots
- Law and consulting firms with internal document search

**Techniques:** usage-derived eval sets from click/citation logs, synthetic QA generation from corpus, LLM and agentic judges, offline eval orchestrator with production runners, recall@k and ranking-shuffle metrics, controlled online experiments and monitoring

Source: [glean](https://www.youtube.com/watch?v=hzWv-apa4k4) · back to [[case-matrix]]

## My notes

