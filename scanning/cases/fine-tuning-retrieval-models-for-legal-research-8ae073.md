---
title: Fine-Tuning Retrieval Models for Legal Research
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research
archetype: search, retrieval & QA
architecture: RAG pipeline
ai_tooling: false
modalities:
- text
- documents/PDF
deployment: pilot
sme_score: 3
buyer: legal research lead / law firm partner
techniques:
- embedding model fine-tuning (LoRA)
- cross-encoder reranker fine-tuning
- synthetic question generation
- hard-negative mining
- chunking with overlap and metadata prefix
- Recall@K / NDCG evaluation
transfer_targets:
- Tax and accounting advisory firms searching regulations and rulings
- Insurance claims and policy research
- Engineering or compliance teams searching technical standards and regulations
tags:
- case
- case/search-retrieval-and-qa
---
# Fine-Tuning Retrieval Models for Legal Research

**Problem shape:** Turn a natural-language research question and a huge corpus of long documents into a ranked set of the most relevant supporting documents under a fixed limit on how much text an agent can read.

| | |
|---|---|
| Output / decision | Ranked list of relevant case-law passages/cases that an agent reads and cites in a research answer. |
| Built as | RAG pipeline |
| Buyer | legal research lead / law firm partner |
| Binding constraint | Limited agent context budget (token cap) and no customer data allowed for training, so domain adaptation relied on synthetic questions and mined hard negatives. |
| Deployment | pilot |
| Value metric | Recall@32K improved from 48.0% to 54.1% and NDCG@10 from 0.317 to 0.360 versus the base Nemotron pair on a Delaware case-law benchmark (99 questions). |
| SME transferability | 3/5: Domain-tuned retrieval on a specialised corpus is valuable to any firm with a large document base, but it needs a technical team to generate synthetic training data, fine-tune models and build evals, and the gains are modest and evaluated only on a narrow benchmark. |

**Could transfer to**
- Tax and accounting advisory firms searching regulations and rulings
- Insurance claims and policy research
- Engineering or compliance teams searching technical standards and regulations

**Techniques:** embedding model fine-tuning (LoRA), cross-encoder reranker fine-tuning, synthetic question generation, hard-negative mining, chunking with overlap and metadata prefix, Recall@K / NDCG evaluation

Source: [harvey](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research) · back to [[case-matrix]]

## My notes

