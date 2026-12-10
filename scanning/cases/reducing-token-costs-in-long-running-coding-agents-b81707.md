---
title: Reducing Token Costs in Long-Running Coding Agents
company: cursor
industry: Tech
year: 2026
source: zenml
url: https://cursor.com/blog/improved-token-efficiency
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 4
buyer: head of AI/engineering platform (agent product owner)
techniques:
- system prompt trimming
- dynamic tool loading
- prompt cache breakpoints
- stable-prefix request layout
- compressed line numbering in file reads
- subagent delegation and model selection
- A/B testing
transfer_targets:
- SaaS companies running customer-support or ops agents
- Legal and document-review automation vendors
- Data/analytics teams running multi-step LLM pipelines
tags:
- case
- case/agentic-workflow-automation
---
# Reducing Token Costs in Long-Running Coding Agents

**Problem shape:** Turn a repeated, growing stream of model requests into the same task outcomes under a per-token inference cost constraint.

| | |
|---|---|
| Output / decision | A leaner agent request-assembly policy (trimmed system prompt, dynamically loaded tools, cache breakpoints, compressed file-read formatting, subagent and model delegation guidance) that lowers token spend without degrading agent task quality. |
| Buyer | head of AI/engineering platform (agent product owner) |
| Binding constraint | Cutting tokens without reducing agent capability or quality, while provider caching behavior varies and the only evidence is A/B testing on a large live user base. |
| Deployment | production at scale |
| Value metric | 7% reduction in token costs without reduced agent quality; 20% fewer cold cache misses; 60% fewer static tool-description tokens; 46.9% fewer total tokens in sessions calling an MCP tool; 1.6% fewer cache-read tokens from compressed file numbering (all company-reported). |
| SME transferability | 4/5: Any SME running its own LLM agent can apply the same cost levers (shorter prompts, lazy tool loading, cache-friendly prefix ordering), though measuring regressions requires some traffic and eval setup. |

**Could transfer to**
- SaaS companies running customer-support or ops agents
- Legal and document-review automation vendors
- Data/analytics teams running multi-step LLM pipelines

**Techniques:** system prompt trimming, dynamic tool loading, prompt cache breakpoints, stable-prefix request layout, compressed line numbering in file reads, subagent delegation and model selection, A/B testing

Source: [cursor](https://cursor.com/blog/improved-token-efficiency) · back to [[case-matrix]]

## My notes

