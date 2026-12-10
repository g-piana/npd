---
title: Fine-Tuning Retrieval Models for Legal Research
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research
archetype: search, retrieval & QA
modalities:
- text
- documents/PDF
deployment: pilot
sme_score: 3
buyer: legal research lead / law firm knowledge management director
techniques:
- LoRA fine-tuned embedding model
- fully fine-tuned reranker
- synthetic question generation with few-shot seeding
- hard-negative mining
- contrastive loss with KL regularization
- chunking with overlap and metadata prefix
transfer_targets:
- Insurance claims and policy-wording research
- Compliance and regulatory teams in finance
- Technical support or engineering documentation search
tags:
- case
- case/search-retrieval-and-qa
---
# Fine-Tuning Retrieval Models for Legal Research

**Problem shape:** Turn a natural-language research question and a large pile of long documents into a ranked, budget-limited set of the most relevant source documents under a fixed context-token limit.

| | |
|---|---|
| Output / decision | A ranked list of relevant case-law passages, with each case counted once, that a research agent reads and cites when composing an answer. |
| Buyer | legal research lead / law firm knowledge management director |
| Binding constraint | Generic embedding and reranking models miss domain-specific relevance, and an agent's context budget is limited. Labeled training data is scarce, so synthetic questions and mined hard negatives were needed, and evaluation relied on a small set of lawyer-labeled questions. |
| Deployment | pilot |
| Value metric | Recall@32K rose from 48.0% to 54.1% and NDCG@10 from 0.317 to 0.360 versus the base Nemotron pair on a Delaware case-law benchmark of 99 lawyer-written questions. An agent using the fine-tuned models cited more labeled cases at every tested token budget. |
| SME transferability | 3/5: The recipe of synthetic questions, hard negatives and a fine-tuned embedder plus reranker can be reused for any niche document corpus, but it needs ML expertise, GPU training and a labeled evaluation set that most small businesses lack. It is more likely to be packaged as a platform feature than as an off-the-shelf SME product. |

**Could transfer to**
- Insurance claims and policy-wording research
- Compliance and regulatory teams in finance
- Technical support or engineering documentation search

**Techniques:** LoRA fine-tuned embedding model, fully fine-tuned reranker, synthetic question generation with few-shot seeding, hard-negative mining, contrastive loss with KL regularization, chunking with overlap and metadata prefix

Source: [harvey](https://www.harvey.ai/blog/fine-tuning-retrieval-models-for-legal-research) · back to [[case-matrix]]

## My notes

