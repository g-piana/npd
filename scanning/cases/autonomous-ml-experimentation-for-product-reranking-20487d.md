---
title: Autonomous ML Experimentation for Product Reranking
company: shopify
industry: E-commerce
year: 2026
source: zenml
url: https://www.linux.com/news/shopifys-tangle-and-tangent
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- tabular
- code
- text
deployment: production limited
sme_score: 1
buyer: ML engineering lead / ML platform team
techniques:
- multi-agent subagents (researcher, builder, debugger, reviewer, reporter)
- Markdown skill files
- checklist gates between stages
- plain-text persistent memory
- credential-injecting proxy
- Kubernetes StatefulSets
- pipeline caching
transfer_targets:
- Quantitative trading research teams
- Drug discovery computational biology groups
- Ad-tech and recommendation ML teams
tags:
- case
- case/multi-step-back-office-automation
---
# Autonomous ML Experimentation for Product Reranking

**Problem shape:** Turn a stream of experiment results and a human-set direction into proposed, launched and summarised follow-up experiments under the constraint that credentials stay hidden from the autonomous agent.

| | |
|---|---|
| Output / decision | Modified ML pipelines, launched and monitored experiment runs, and written summaries with next-step recommendations for a product-reranking model |
| Built as | agent / multi-agent |
| Buyer | ML engineering lead / ML platform team |
| Binding constraint | Keeping long-running autonomous agents reliable and safe: preventing drift across stages, persisting memory across restarts, and keeping credentials out of agent containers. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 1/5: It automates ML experimentation on a bespoke internal pipeline platform with Kubernetes-based agent hosting, so it only makes sense for large engineering organisations running many experiments. |

**Could transfer to**
- Quantitative trading research teams
- Drug discovery computational biology groups
- Ad-tech and recommendation ML teams

**Techniques:** multi-agent subagents (researcher, builder, debugger, reviewer, reporter), Markdown skill files, checklist gates between stages, plain-text persistent memory, credential-injecting proxy, Kubernetes StatefulSets, pipeline caching

Source: [shopify](https://www.linux.com/news/shopifys-tangle-and-tangent) · back to [[case-matrix]]

## My notes

