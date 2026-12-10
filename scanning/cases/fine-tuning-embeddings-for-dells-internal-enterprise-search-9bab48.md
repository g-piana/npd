---
title: Fine-Tuning Embeddings for Dell’s Internal Enterprise Search
company: dell
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/
archetype: search, retrieval & QA
modalities:
- text
- documents/PDF
- images
- code
- web/app interactions
deployment: production limited
sme_score: 3
buyer: head of internal developer productivity / enterprise IT knowledge management
techniques:
- embedding fine-tuning (Nomic Embed)
- LLM-generated synthetic question-passage pairs
- hard-negative mining
- contrastive learning (InfoNCE)
- RAG with pgvector
- supervisor multi-agent routing
transfer_targets:
- law firms with internal precedent and matter knowledge bases
- manufacturers with product and part-number documentation
- healthcare or pharma teams searching internal SOPs and protocols
tags:
- case
- case/search-retrieval-and-qa
---
# Fine-Tuning Embeddings for Dell’s Internal Enterprise Search

**Problem shape:** Turn a large pile of company-specific text full of jargon and acronyms into more accurate passage retrieval for employee questions, under on-premises data privacy and limited labeled data.

| | |
|---|---|
| Output / decision | Ranked relevant source passages from internal wikis, tickets and code, fed to an agentic search system that produces answers for employees. |
| Buyer | head of internal developer productivity / enterprise IT knowledge management |
| Binding constraint | Off-the-shelf embeddings missed internal product names, acronyms and workflows; restricted data had to stay on-premises, and there was no labeled query-passage data (the fine-tuning set was LLM-synthesized). |
| Deployment | production limited |
| Value metric | Source retrieval improved by at least 12%; answer-quality measures rose a little over 4%, on a 300-question SME-verified evaluation set. |
| SME transferability | 3/5: The synthetic-question plus hard-negative fine-tuning recipe is reusable for any firm with jargon-heavy internal docs, but it needs ML expertise, an evaluation set and on-prem infrastructure, and SMEs with small corpora may do fine with off-the-shelf embeddings. |

**Could transfer to**
- law firms with internal precedent and matter knowledge bases
- manufacturers with product and part-number documentation
- healthcare or pharma teams searching internal SOPs and protocols

**Techniques:** embedding fine-tuning (Nomic Embed), LLM-generated synthetic question-passage pairs, hard-negative mining, contrastive learning (InfoNCE), RAG with pgvector, supervisor multi-agent routing

Source: [dell](https://www.infoq.com/presentations/fine-tune-enterprise-rag-embeddings/) · back to [[case-matrix]]

## My notes

