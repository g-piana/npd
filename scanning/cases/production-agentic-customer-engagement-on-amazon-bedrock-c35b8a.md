---
title: Production Agentic Customer Engagement on Amazon Bedrock
company: moengage
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/
archetype: agentic workflow automation
modalities:
- text
- tabular
- web/app interactions
deployment: production at scale
sme_score: 4
buyer: marketing or CRM/lifecycle manager
techniques:
- MCP server generated from OpenAPI specs (FastMCP)
- Claude models on Amazon Bedrock for tool planning and generation
- multi-agent delegation with specialized sub-agents
- JWT pass-through auth with isolated runtime sessions
- human-in-the-loop confirmation
- agent activity logging
transfer_targets:
- CRM and sales-ops SaaS vendors exposing pipelines and reports to assistants
- e-commerce platform vendors enabling merchants to manage catalogs and promotions conversationally
- HR or accounting software vendors letting customers query and modify records via agents
tags:
- case
- case/agentic-workflow-automation
---
# Production Agentic Customer Engagement on Amazon Bedrock

**Problem shape:** Turn an existing set of business software APIs into safe, model-callable tools so conversational agents can draft, analyze, and change customer-facing work under strict per-tenant identity and data isolation.

| | |
|---|---|
| Output / decision | Drafted and modified marketing campaigns, audience segments, customer journeys and content variants, campaign performance analyses, and per-customer decisions on what to send, when, and through which channel, with optional human confirmation before actions. |
| Buyer | marketing or CRM/lifecycle manager |
| Binding constraint | Letting agents act on live platform data and take actions without rebuilding existing APIs or compromising tenant-level identity, permissions, and data-residency isolation. |
| Deployment | production at scale |
| Value metric | Company-reported for one customer (Glance): 50% faster campaign go-live, 38% higher push-notification click-through rates, about 3x content variants per campaign; no evaluation method or independent validation given. |
| SME transferability | 4/5: Wrapping an existing OpenAPI surface as MCP tools with inherited auth is a repeatable pattern that SaaS vendors of any size can package, though the engagement-platform specifics and the scale of data and infrastructure lean on a mature product and cloud runtime. |

**Could transfer to**
- CRM and sales-ops SaaS vendors exposing pipelines and reports to assistants
- e-commerce platform vendors enabling merchants to manage catalogs and promotions conversationally
- HR or accounting software vendors letting customers query and modify records via agents

**Techniques:** MCP server generated from OpenAPI specs (FastMCP), Claude models on Amazon Bedrock for tool planning and generation, multi-agent delegation with specialized sub-agents, JWT pass-through auth with isolated runtime sessions, human-in-the-loop confirmation, agent activity logging

Source: [moengage](https://aws.amazon.com/blogs/machine-learning/how-moengage-built-agentic-customer-engagement-on-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

