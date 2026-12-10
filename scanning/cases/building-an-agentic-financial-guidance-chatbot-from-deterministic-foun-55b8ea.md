---
title: Building an Agentic Financial Guidance Chatbot from Deterministic Foundations
company: lloyds_banking
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=mO-4TDElwwg
archetype: conversation & support
architecture: RAG pipeline
ai_tooling: false
modalities:
- text
deployment: pilot
sme_score: 3
buyer: Head of digital banking / conversational banking product owner
techniques:
- agentic LLM (Gemini)
- manually curated knowledge base
- layered safety guardrails
- granular scope definition
- few-shot prompting
- structured testing and monitoring
transfer_targets:
- Insurance brokers and advisers
- Healthcare clinics (patient education)
- Legal and accounting firms (client FAQs)
tags:
- case
- case/conversation-and-support
---
# Building an Agentic Financial Guidance Chatbot from Deterministic Foundations

**Problem shape:** Turn a beginner's free-form questions about a regulated topic into safe, accurate educational answers under strict scope and no-advice constraints.

| | |
|---|---|
| Output / decision | Conversational answers explaining basic investment concepts, kept within scope and refusing regulated advice, competitor recommendations and off-topic questions. |
| Built as | RAG pipeline |
| Buyer | Head of digital banking / conversational banking product owner |
| Binding constraint | Regulatory compliance and safety: no regulated advice, no hallucinations, no competitor recommendations, with scope kept tight and testing that goes beyond vibe checks. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 3/5: A scoped, guardrailed FAQ-style educational chatbot over a curated knowledge base is sellable to other regulated SMEs, but it needs careful scope design, compliance review and testing, and the write-up describes a large-bank bespoke effort, not a packaged product. |

**Could transfer to**
- Insurance brokers and advisers
- Healthcare clinics (patient education)
- Legal and accounting firms (client FAQs)

**Techniques:** agentic LLM (Gemini), manually curated knowledge base, layered safety guardrails, granular scope definition, few-shot prompting, structured testing and monitoring

Source: [lloyds_banking](https://www.youtube.com/watch?v=mO-4TDElwwg) · back to [[case-matrix]]

## My notes

