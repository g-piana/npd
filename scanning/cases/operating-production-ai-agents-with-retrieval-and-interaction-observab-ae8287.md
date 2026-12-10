---
title: Operating Production AI Agents with Retrieval and Interaction Observability
company: elastic
industry: Tech
year: 2026
source: zenml
url: https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform
archetype: conversation & support
architecture: RAG pipeline
ai_tooling: true
modalities:
- text
- documents/PDF
deployment: production at scale
sme_score: 3
buyer: Head of customer support / support operations leader
techniques:
- Hybrid BM25 + ELSER retrieval
- Centralized AI gateway
- LLM-based PII redaction
- LLM/sentiment-based quality scoring
- Relevance confidence threshold with abstention
- Zero-result queries as knowledge-gap signal
transfer_targets:
- SaaS or e-commerce customer support teams
- IT helpdesks at mid-sized companies
- Insurance or bank contact centers
tags:
- case
- case/conversation-and-support
---
# Operating Production AI Agents with Retrieval and Interaction Observability

**Problem shape:** Turn logged user-assistant conversations and retrieval results into quality signals and abstention rules under privacy redaction and weak-evidence constraints.

| | |
|---|---|
| Output / decision | Grounded answers, case summaries and draft knowledge articles from support agents, plus interaction-quality metrics and knowledge-gap signals that guide retrieval thresholds and knowledge-base fixes. |
| Built as | RAG pipeline |
| Buyer | Head of customer support / support operations leader |
| Binding constraint | Retrieval relevance and observability: tangential context lowered answer quality, and PII had to be redacted before conversation logs could be analysed, with no independent ground truth for quality. |
| Deployment | production at scale |
| Value metric | Avg quality score 9.81/10 with directly relevant retrieval vs 8.15 with tangential context vs 9.18 with no retrieval; 209,220 conversation threads in 2025 (self-reported, correlational) |
| SME transferability | 3/5: Support assistants grounded in a knowledge base with relevance thresholds and gap detection are sellable to SMEs, but the gateway, observability and multi-agent setup need a technical buyer and noticeable setup. |

**Could transfer to**
- SaaS or e-commerce customer support teams
- IT helpdesks at mid-sized companies
- Insurance or bank contact centers

**Techniques:** Hybrid BM25 + ELSER retrieval, Centralized AI gateway, LLM-based PII redaction, LLM/sentiment-based quality scoring, Relevance confidence threshold with abstention, Zero-result queries as knowledge-gap signal

Source: [elastic](https://www.elastic.co/blog/building-ai-agents-elasticsearch-platform) · back to [[case-matrix]]

## My notes

