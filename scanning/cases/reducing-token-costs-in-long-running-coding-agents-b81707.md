---
title: Reducing Token Costs in Long-Running Coding Agents
company: cursor
industry: Tech
year: 2026
source: zenml
url: https://cursor.com/blog/improved-token-efficiency
archetype: other
architecture: other
ai_tooling: true
modalities:
- text
- code
deployment: production at scale
sme_score: 2
buyer: engineering lead / AI platform owner running coding agents
techniques:
- system prompt trimming
- dynamic tool loading
- prompt cache breakpoints
- compressed line numbering in file reads
- subagent delegation guidance
- A/B testing
transfer_targets:
- Customer-support platforms running long LLM agent sessions
- Legal or finance teams running document-review agents with large repeated context
- SaaS vendors embedding LLM assistants with many tools
tags:
- case
- case/other
---
# Reducing Token Costs in Long-Running Coding Agents

**Problem shape:** Turn a repeated, growing request stream sent to a language model into a cheaper version under the constraint that task quality must not drop.

| | |
|---|---|
| Output / decision | A re-engineered agent harness (trimmed system prompt, dynamically loaded tools, cache breakpoints, compact file-read format, subagent guidance) that lowers per-run token cost. |
| Built as | other |
| Buyer | engineering lead / AI platform owner running coding agents |
| Binding constraint | Cutting tokens without degrading agent quality or tool-selection ability; no offline proxy, so changes must be checked with A/B tests on live usage. |
| Deployment | production at scale |
| Value metric | 7% reduction in token costs with no reported quality loss; 60% fewer static tool-description tokens; 20% fewer cold cache misses; 46.9% fewer total tokens in MCP-calling sessions; 1.6% fewer cache-read tokens from compressed file numbering (all company-reported). |
| SME transferability | 2/5: The techniques only matter to teams running their own high-volume LLM agents and require an in-house engineering team and large live traffic for A/B testing, so they do not sell to typical SMEs. |

**Could transfer to**
- Customer-support platforms running long LLM agent sessions
- Legal or finance teams running document-review agents with large repeated context
- SaaS vendors embedding LLM assistants with many tools

**Techniques:** system prompt trimming, dynamic tool loading, prompt cache breakpoints, compressed line numbering in file reads, subagent delegation guidance, A/B testing

Source: [cursor](https://cursor.com/blog/improved-token-efficiency) · back to [[case-matrix]]

## My notes

