---
title: Scaling an AI Health Assistant from Launch to Production at Scale
company: maven_clinic
industry: Healthcare
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=XnyzhRsig9I
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
deployment: production at scale
sme_score: 3
buyer: VP of member experience / care operations
techniques:
- multi-agent routing
- RAG over internal content
- LLM-based guardrail classifiers
- LLM-as-judge evals calibrated to humans
- prompt engineering
- phased rollout with model migration
transfer_targets:
- Insurance customer service
- Dental and clinic booking
- Employee benefits and HR helpdesks
tags:
- case
- case/conversation-and-support
---
# Scaling an AI Health Assistant from Launch to Production at Scale

**Problem shape:** Turn free-text user questions and requests into correct answers, lookups, or routed actions under strict safety, accuracy and latency limits.

| | |
|---|---|
| Output / decision | Conversational answers to health questions, provider search results and appointment scheduling actions, with escalation to human support when needed |
| Built as | agent / multi-agent |
| Buyer | VP of member experience / care operations |
| Binding constraint | Safety and accuracy in a regulated healthcare setting: guardrails that were too strict, a need to calibrate automated evals against human reviewers, and latency from LLM classifiers. |
| Deployment | production at scale |
| Value metric | Scaled from 20% to 100% of users with 10x conversation volume growth over four months; escalation rate under 10%; 90%+ agreement between LLM judges and human reviewers. |
| SME transferability | 3/5: A support assistant that does RAG over a company's own content plus a few tool integrations is sellable to SMEs, but regulated-domain guardrails, evals and API integrations require a technical buyer and noticeable setup. |

**Could transfer to**
- Insurance customer service
- Dental and clinic booking
- Employee benefits and HR helpdesks

**Techniques:** multi-agent routing, RAG over internal content, LLM-based guardrail classifiers, LLM-as-judge evals calibrated to humans, prompt engineering, phased rollout with model migration

Source: [maven_clinic](https://www.youtube.com/watch?v=XnyzhRsig9I) · back to [[case-matrix]]

## My notes

