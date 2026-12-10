---
title: Scaling an AI Health Assistant from Launch to Production at Scale
company: maven_clinic
industry: Healthcare
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=XnyzhRsig9I
archetype: conversation & support
modalities:
- text
- web/app interactions
deployment: production at scale
sme_score: 4
buyer: VP of member experience / head of customer support at a benefits or care-navigation provider
techniques:
- multi-agent routing with lead agent and sub-agents
- RAG over internal health content
- LLM-based guardrail classifiers (GPT-4o Mini)
- LLM-as-judge evals calibrated to human reviewers
- prompt engineering with few-shot examples
- tool calling to internal scheduling and search APIs
transfer_targets:
- Insurance brokers and benefits administrators answering policy questions
- Veterinary or dental clinics handling scheduling and common care questions
- Financial advisory or tax practices triaging client questions and booking appointments
tags:
- case
- case/conversation-and-support
---
# Scaling an AI Health Assistant from Launch to Production at Scale

**Problem shape:** Turn free-text user questions and requests into correct answers, tool actions, or human handoffs under strict safety and accuracy requirements and low latency.

| | |
|---|---|
| Output / decision | Conversational answers to health questions (via retrieval over internal content), provider search and appointment scheduling actions via internal APIs, emergency redirection, and escalation to human support. |
| Buyer | VP of member experience / head of customer support at a benefits or care-navigation provider |
| Binding constraint | Safety and accuracy in a regulated domain: guardrails were initially over-strict, LLM judges had to be calibrated against human reviewers, and multiple LLM calls per turn added latency. |
| Deployment | production at scale |
| Value metric | Scaled from 20% to 100% of active users with 10x conversation volume growth over four months; escalation rate under 10%; 90%+ agreement between automated judges and human evaluators. |
| SME transferability | 4/5: A scoped support agent with RAG over a company's own content, a few action tools, guardrail classifiers and a calibrated LLM judge is reproducible by small businesses, though the regulated-health safety bar and integration work raise the cost. |

**Could transfer to**
- Insurance brokers and benefits administrators answering policy questions
- Veterinary or dental clinics handling scheduling and common care questions
- Financial advisory or tax practices triaging client questions and booking appointments

**Techniques:** multi-agent routing with lead agent and sub-agents, RAG over internal health content, LLM-based guardrail classifiers (GPT-4o Mini), LLM-as-judge evals calibrated to human reviewers, prompt engineering with few-shot examples, tool calling to internal scheduling and search APIs

Source: [maven_clinic](https://www.youtube.com/watch?v=XnyzhRsig9I) · back to [[case-matrix]]

## My notes

