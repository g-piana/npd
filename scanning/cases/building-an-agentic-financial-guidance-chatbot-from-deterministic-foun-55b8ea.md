---
title: Building an Agentic Financial Guidance Chatbot from Deterministic Foundations
company: lloyds_banking
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=mO-4TDElwwg
archetype: conversation & support
modalities:
- text
deployment: pilot
sme_score: 3
buyer: head of digital banking / conversational banking product owner
techniques:
- agentic LLM (Gemini)
- manually curated knowledge base
- layered safety guardrails
- scoped conversation design
- structured test frameworks
- human-in-the-loop review
transfer_targets:
- insurance customer education
- healthcare patient information
- legal or tax advisory firms (client FAQ)
tags:
- case
- case/conversation-and-support
---
# Building an Agentic Financial Guidance Chatbot from Deterministic Foundations

**Problem shape:** Turn a beginner's free-form questions about a complex topic into safe, accurate, in-scope educational answers under strict regulatory limits on what may be said.

| | |
|---|---|
| Output / decision | Conversational answers explaining basic investment concepts, kept within a defined scope and declining out-of-scope or regulated-advice questions, delivered in a mobile banking app. |
| Buyer | head of digital banking / conversational banking product owner |
| Binding constraint | Regulatory compliance and safety: the bot must not hallucinate, give regulated advice, recommend competitors or answer off-topic questions, and its quality is hard to test beyond 'vibe testing'. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 3/5: The pattern of a scoped, guardrailed bot on a curated knowledge base transfers well to other regulated sectors, but the safety testing and curation effort is heavy for small firms and the evidence here is a staff-only beta. |

**Could transfer to**
- insurance customer education
- healthcare patient information
- legal or tax advisory firms (client FAQ)

**Techniques:** agentic LLM (Gemini), manually curated knowledge base, layered safety guardrails, scoped conversation design, structured test frameworks, human-in-the-loop review

Source: [lloyds_banking](https://www.youtube.com/watch?v=mO-4TDElwwg) · back to [[case-matrix]]

## My notes

