---
title: 'Building Scout: A Natural Language Interface for Venture Capital Sourcing Using Deep Agents'
company: harmonic
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=pGdZBK___jM
archetype: search, retrieval & QA
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- tabular
- graph
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: venture capital investor / sourcing associate
techniques:
- Deep Agents harness
- tool calling (~50 tools)
- context compaction
- tool-call eviction to file system
- runtime middleware and skills
- web search integration (Tavily)
- evals
transfer_targets:
- real estate brokerage deal sourcing
- B2B sales prospecting and CRM research
- recruiting and talent sourcing
tags:
- case
- case/search-retrieval-and-qa
---
# Building Scout: A Natural Language Interface for Venture Capital Sourcing Using Deep Agents

**Problem shape:** Turn plain-language research questions about a large entity database into search results, enrichments and list updates under the limits of a finite model context window and the need for multi-step tool use.

| | |
|---|---|
| Output / decision | Conversational answers, filtered company/people lists, enriched entity records and CRM list updates for sourcing and research. |
| Built as | agent / multi-agent |
| Buyer | venture capital investor / sourcing associate |
| Binding constraint | Maintaining a brittle query-parsing graph, and managing context when tool calls return huge result sets, while keeping the model aware of application and UI state. |
| Deployment | production at scale |
| Value metric | 4x improvement in week-one to week-four retention after moving from Scout 1.0 to the deep agent architecture |
| SME transferability | 3/5: A chat-with-your-data agent that calls tools is a pattern an SME could buy, but it relies on a large proprietary database and tool integrations, and needs technical setup. |

**Could transfer to**
- real estate brokerage deal sourcing
- B2B sales prospecting and CRM research
- recruiting and talent sourcing

**Techniques:** Deep Agents harness, tool calling (~50 tools), context compaction, tool-call eviction to file system, runtime middleware and skills, web search integration (Tavily), evals

Source: [harmonic](https://www.youtube.com/watch?v=pGdZBK___jM) · back to [[case-matrix]]

## My notes

