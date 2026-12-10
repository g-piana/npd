---
title: Fine-Tuning Embeddings for Dell’s Internal Enterprise Search
company: dell
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/
archetype: search, retrieval & QA
architecture: RAG pipeline
ai_tooling: false
modalities:
- text
- documents/PDF
- code
- images
deployment: production limited
sme_score: 3
buyer: IT / knowledge management lead (internal developer productivity)
techniques:
- embedding fine-tuning (Nomic Embed)
- LLM-generated synthetic questions
- hard-negative mining
- contrastive InfoNCE loss
- pgvector
- SME-verified eval set
transfer_targets:
- Law firms with internal precedent and matter documents
- Engineering or manufacturing firms with jargon-heavy wikis
- Healthcare or insurance back offices with proprietary terminology
tags:
- case
- case/search-retrieval-and-qa
---
# Fine-Tuning Embeddings for Dell’s Internal Enterprise Search

**Problem shape:** Turn a company's internal documents and employee questions into better-ranked relevant passages, despite internal jargon, acronyms and a requirement that data stay on-premises.

| | |
|---|---|
| Output / decision | Fine-tuned embedding model that retrieves the correct internal source passages for employee queries, feeding answers from an agentic search system. |
| Built as | RAG pipeline |
| Buyer | IT / knowledge management lead (internal developer productivity) |
| Binding constraint | Embedding model misrepresented company-specific terminology and acronyms; restricted data had to stay on-prem with open-source models, and there were no labelled query-passage pairs. |
| Deployment | production limited |
| Value metric | Source retrieval improved by at least 12%; answer-quality measures up a little over 4% on a 300-question SME-verified set. |
| SME transferability | 3/5: Domain-tuned retrieval over company jargon is a real pain for many firms, but fine-tuning embeddings, hard-negative mining and on-prem hosting need a technical team, and the 4% answer-quality gain is modest. |

**Could transfer to**
- Law firms with internal precedent and matter documents
- Engineering or manufacturing firms with jargon-heavy wikis
- Healthcare or insurance back offices with proprietary terminology

**Techniques:** embedding fine-tuning (Nomic Embed), LLM-generated synthetic questions, hard-negative mining, contrastive InfoNCE loss, pgvector, SME-verified eval set

Source: [dell](https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/) · back to [[case-matrix]]

## My notes

