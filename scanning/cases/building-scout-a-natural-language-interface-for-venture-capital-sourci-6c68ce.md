---
title: 'Building Scout: A Natural Language Interface for Venture Capital Sourcing Using Deep Agents'
company: harmonic
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=pGdZBK___jM
archetype: agentic workflow automation
modalities:
- text
- tabular
- web/app interactions
- graph
deployment: production at scale
sme_score: 4
buyer: venture capital investor or sourcing analyst
techniques:
- deep agent with tool-calling loop
- frontier LLM with ~50 tools
- context compaction and tool-output eviction to file system
- runtime middleware and skills prompt injection
- embeddings-based semantic search
- per-component evals
transfer_targets:
- recruiting and talent sourcing
- B2B sales prospecting and lead research
- real estate or procurement supplier discovery
tags:
- case
- case/agentic-workflow-automation
---
# Building Scout: A Natural Language Interface for Venture Capital Sourcing Using Deep Agents

**Problem shape:** Turn a plain-language research request over a huge entity database and a user's saved lists into ranked entity results and list updates under limits on context size and a need for low maintenance.

| | |
|---|---|
| Output / decision | Conversational answers, filtered and enriched lists of companies or people, and CRM list updates, produced by an agent that calls about 50 tools over a startup database and the web. |
| Buyer | venture capital investor or sourcing analyst |
| Binding constraint | The first graph-based query parser needed heavy per-node tuning and maintenance. The newer agent has to handle very large tool outputs within the context window and stay aware of application state. |
| Deployment | production at scale |
| Value metric | 4x improvement in retention from week one to week four after moving from Scout 1.0 to the deep agent version |
| SME transferability | 4/5: A natural-language agent over a company's own database and CRM using off-the-shelf frontier models and an agent harness is easy to package, though the value rests on having a rich proprietary dataset to query. |

**Could transfer to**
- recruiting and talent sourcing
- B2B sales prospecting and lead research
- real estate or procurement supplier discovery

**Techniques:** deep agent with tool-calling loop, frontier LLM with ~50 tools, context compaction and tool-output eviction to file system, runtime middleware and skills prompt injection, embeddings-based semantic search, per-component evals

Source: [harmonic](https://www.youtube.com/watch?v=pGdZBK___jM) · back to [[case-matrix]]

## My notes

