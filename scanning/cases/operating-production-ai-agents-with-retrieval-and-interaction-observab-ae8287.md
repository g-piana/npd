---
title: Operating Production AI Agents with Retrieval and Interaction Observability
company: elastic
industry: Tech
year: 2026
source: zenml
url: https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- web/app interactions
deployment: production at scale
sme_score: 4
buyer: head of customer support operations
techniques:
- hybrid BM25 + ELSER retrieval
- RAG
- central AI gateway for LLM traffic
- LLM-based PII redaction and log analysis
- sentiment-based quality scoring
- relevance confidence thresholds with abstention
transfer_targets:
- SaaS and e-commerce customer support teams
- IT help desks at mid-size companies
- Legal and HR internal policy Q&A
tags:
- case
- case/agentic-workflow-automation
---
# Operating Production AI Agents with Retrieval and Interaction Observability

**Problem shape:** Turn logs of AI assistant conversations and document-retrieval outcomes into quality signals and a decision on when to answer or abstain, under privacy limits on user data.

| | |
|---|---|
| Output / decision | Support, case-summary, knowledge-drafting and sales assistant answers grounded in retrieved documents, plus a confidence threshold that triggers abstention and flags zero-result queries as knowledge-base gaps for content improvement. |
| Buyer | head of customer support operations |
| Binding constraint | Weak or tangential retrieved context degrades answer quality, and quality has to be measured at scale from interaction logs while redacting PII, without labelled ground truth. |
| Deployment | production at scale |
| Value metric | Average quality score of 9.81/10 with directly relevant retrieval vs 8.15 with tangential context and 9.18 with no documents retrieved; 209,220 conversation threads in 2025 (self-reported, correlational). |
| SME transferability | 4/5: The pattern of retrieval with a relevance floor, abstention, and logging zero-result queries as content gaps is portable to any business with a help-desk knowledge base, though the full gateway and observability stack needs some engineering and the scores are self-generated. |

**Could transfer to**
- SaaS and e-commerce customer support teams
- IT help desks at mid-size companies
- Legal and HR internal policy Q&A

**Techniques:** hybrid BM25 + ELSER retrieval, RAG, central AI gateway for LLM traffic, LLM-based PII redaction and log analysis, sentiment-based quality scoring, relevance confidence thresholds with abstention

Source: [elastic](https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform) · back to [[case-matrix]]

## My notes

