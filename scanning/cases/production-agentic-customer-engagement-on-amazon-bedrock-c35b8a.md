---
title: Production Agentic Customer Engagement on Amazon Bedrock
company: moengage
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- tabular
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: marketing / lifecycle (CRM) manager
techniques:
- MCP server generated from OpenAPI specs
- Multi-agent delegation with sub-agents
- Claude models on Bedrock
- JWT identity passthrough with isolated sessions
- Human-in-the-loop confirmation
- Guardrails and activity logs
transfer_targets:
- E-commerce marketing teams
- CRM/ERP and SaaS vendors exposing APIs to customer agents
- Financial services customer communications
tags:
- case
- case/multi-step-back-office-automation
---
# Production Agentic Customer Engagement on Amazon Bedrock

**Problem shape:** Turn natural-language requests from marketers and live customer data into drafted, analysed or executed campaign actions and per-customer send decisions under strict tenant isolation and human-approval controls.

| | |
|---|---|
| Output / decision | Drafted campaign copy, images, templates, audience segments and customer journeys; campaign performance analyses; and per-customer decisions on what to send, when, how often and through which channel. |
| Built as | agent / multi-agent |
| Buyer | marketing / lifecycle (CRM) manager |
| Binding constraint | Giving agents live data access and the ability to act through existing APIs without rebuilding them or breaking tenant-level identity, permission and data-residency isolation. |
| Deployment | production at scale |
| Value metric | Company-reported for one customer (Glance): 50% faster campaign go-live, 38% higher push click-through rate, about 3x more content variants per campaign; no evaluation method given. |
| SME transferability | 3/5: The shape of a chat agent over an existing product API with confirm-before-act is widely reusable, but it depends on a mature API surface, identity integration and engineering effort, so it is sold more as a platform feature than a standalone SME product. |

**Could transfer to**
- E-commerce marketing teams
- CRM/ERP and SaaS vendors exposing APIs to customer agents
- Financial services customer communications

**Techniques:** MCP server generated from OpenAPI specs, Multi-agent delegation with sub-agents, Claude models on Bedrock, JWT identity passthrough with isolated sessions, Human-in-the-loop confirmation, Guardrails and activity logs

Source: [moengage](https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

