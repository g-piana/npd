---
title: Risk Management and Production Deployment Practices for Generative AI Agents in Banking and Retail
company: carrefour_/_lloyds_banking
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=SmC6-LS7EtY
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
deployment: production limited
sme_score: 3
buyer: head of customer service / digital banking product owner
techniques:
- RAG
- LLM as fallback intent classifier
- agent tool use with account actions
- continuous testing/eval pipelines
- guardrails and scope constraints
- human escalation
transfer_targets:
- insurance claims and policy support
- telecom or utilities customer service
- e-commerce customer care
tags:
- case
- case/conversation-and-support
---
# Risk Management and Production Deployment Practices for Generative AI Agents in Banking and Retail

**Problem shape:** Turn customer questions and account requests into safe, scoped automated resolutions or human escalations under regulatory, fraud and vulnerable-customer risk constraints.

| | |
|---|---|
| Output / decision | Conversational answers and account actions (balances, due dates, closures, fraud-flag handling, debt support, shopping help), with escalation to humans for the remainder, plus summaries for support agents. |
| Built as | agent / multi-agent |
| Buyer | head of customer service / digital banking product owner |
| Binding constraint | Non-deterministic LLM behavior in regulated, high-stakes settings (financial advice rules, vulnerable customers, fraud) requires constraining scope, continuous testing and risk assessment. |
| Deployment | production limited |
| Value metric | Yaya Finance agents cap at about 55% autonomous resolution, with 7 agents in production |
| SME transferability | 3/5: Scoped support agents with escalation fit many SMEs, but the account-action integrations, risk frameworks and testing discipline described need technical setup; the source is a panel discussion with few implementation details. |

**Could transfer to**
- insurance claims and policy support
- telecom or utilities customer service
- e-commerce customer care

**Techniques:** RAG, LLM as fallback intent classifier, agent tool use with account actions, continuous testing/eval pipelines, guardrails and scope constraints, human escalation

Source: [carrefour_/_lloyds_banking](https://www.youtube.com/watch?v=SmC6-LS7EtY) · back to [[case-matrix]]

## My notes

