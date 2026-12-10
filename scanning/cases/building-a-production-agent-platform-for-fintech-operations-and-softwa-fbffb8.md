---
title: Building a Production Agent Platform for Fintech Operations and Software Delivery
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=wFj0jbgSJmU
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- documents/PDF
- tabular
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: Head of engineering / AI platform lead
techniques:
- cross-provider model router with fallbacks
- managed agent runtime with traces
- sandboxed coding agent
- tiered cache/small-to-large model pipeline
- self-hosted small models, embeddings and rerankers (vLLM/SGLang)
- human-in-the-loop review
transfer_targets:
- Large retailers with many internal LLM teams
- Banks and insurers building internal AI platforms
- SaaS companies standardising agent infrastructure
tags:
- case
- case/other
---
# Building a Production Agent Platform for Fintech Operations and Software Delivery

**Problem shape:** Turn many teams' ad-hoc LLM calls and agent workflows into a shared, reliable, cost-tracked runtime and routing layer under provider outages, variable inference cost and data-permission limits.

| | |
|---|---|
| Output / decision | Agent-executed tasks (code changes and pull requests, reviews, support answers, employee workflow actions, enriched merchant data) plus model-routing decisions across providers, with humans owning risk-sensitive decisions. |
| Built as | agent / multi-agent |
| Buyer | Head of engineering / AI platform lead |
| Binding constraint | Provider reliability, variable inference cost, permissioned access to company data, and incomplete evaluation coverage across hundreds of LLM use cases. |
| Deployment | production at scale |
| Value metric | not stated |
| SME transferability | 1/5: This is an internal platform that only pays off for a large engineering organisation running hundreds of LLM use cases, so it is not something an SME owner would buy; only the narrow merchant-name normalisation piece is portable. |

**Could transfer to**
- Large retailers with many internal LLM teams
- Banks and insurers building internal AI platforms
- SaaS companies standardising agent infrastructure

**Techniques:** cross-provider model router with fallbacks, managed agent runtime with traces, sandboxed coding agent, tiered cache/small-to-large model pipeline, self-hosted small models, embeddings and rerankers (vLLM/SGLang), human-in-the-loop review

Source: [ramp](https://www.youtube.com/watch?v=wFj0jbgSJmU) · back to [[case-matrix]]

## My notes

