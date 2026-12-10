---
title: Operationalizing Trainline’s Agentic Travel Assistant
company: trainline
industry: E-commerce
year: 2026
source: zenml
url: https://youtu.be/ZdheJTfLu-s
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- tabular
- web/app interactions
deployment: production limited
sme_score: 2
buyer: head of engineering / customer support operations lead
techniques:
- multi-agent orchestration
- LLM tracing with nested spans
- offline evaluation sets
- online production evaluation
- LLM-as-judge plus deterministic checks
- model substitution testing
transfer_targets:
- airline or bus operators handling rebooking and refunds
- hotel and tour booking platforms
- e-commerce support teams handling returns and delivery disruptions
tags:
- case
- case/conversation-and-support
---
# Operationalizing Trainline’s Agentic Travel Assistant

**Problem shape:** Turn customer disruption requests and ticket rules into correct alternative-journey suggestions, refund decisions or human handoffs under non-deterministic model behavior and cost pressure.

| | |
|---|---|
| Output / decision | Conversational help that proposes replacement trains, handles eligible refunds, or escalates to a human agent; plus traces and evaluation scores used to decide on prompt and model changes. |
| Built as | agent / multi-agent |
| Buyer | head of engineering / customer support operations lead |
| Binding constraint | Answers depend on ticket type, policy and disruption context, so plausible-sounding output is not enough. Model cost and rapid model releases make changes hard to validate for quality, and a non-deterministic agent is hard to debug. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The customer-facing assistant is a product pattern, but the write-up is about operating and evaluating an agent in an engineering team, which needs technical staff and integrations with booking and policy systems; it gives no quantified results. |

**Could transfer to**
- airline or bus operators handling rebooking and refunds
- hotel and tour booking platforms
- e-commerce support teams handling returns and delivery disruptions

**Techniques:** multi-agent orchestration, LLM tracing with nested spans, offline evaluation sets, online production evaluation, LLM-as-judge plus deterministic checks, model substitution testing

Source: [trainline](https://youtu.be/ZdheJTfLu-s) · back to [[case-matrix]]

## My notes

