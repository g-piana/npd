---
title: Progressive MCP Tool Discovery for Agents
company: amazon_prime_video
industry: Media & Entertainment
year: 2026
source: zenml
url: https://aaif.io/blog/prime-videos-approach-to-progressive-tool-discovery/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- web/app interactions
deployment: production limited
sme_score: 1
buyer: engineering manager / AI platform lead
techniques:
- MCP progressive tool discovery
- find_tools meta-tool
- tools/list_changed notifications
- category-based tool scoping
- session state tracking
transfer_targets:
- Enterprise AI platform teams with shared agent tool registries
- SaaS vendors exposing large APIs to customer agents
- IT automation teams managing many internal integrations
tags:
- case
- case/other
---
# Progressive MCP Tool Discovery for Agents

**Problem shape:** Turn a large shared catalog of callable tools into a small, task-relevant subset loaded on demand, under limited model context and the need for reliable tool selection.

| | |
|---|---|
| Output / decision | A session-scoped list of tools exposed to the agent, chosen by problem category and swapped when the task changes via MCP list_changed notifications. |
| Built as | agent / multi-agent |
| Buyer | engineering manager / AI platform lead |
| Binding constraint | Context-window overhead and degraded tool-selection reliability as the shared MCP tool catalog grew to hundreds of tools, balanced against added discovery latency and category governance. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 1/5: It solves a problem that only appears for engineering teams running agents against hundreds of shared tools, so the buyer is a technical AI platform team and there is no SME business use. |

**Could transfer to**
- Enterprise AI platform teams with shared agent tool registries
- SaaS vendors exposing large APIs to customer agents
- IT automation teams managing many internal integrations

**Techniques:** MCP progressive tool discovery, find_tools meta-tool, tools/list_changed notifications, category-based tool scoping, session state tracking

Source: [amazon_prime_video](https://aaif.io/blog/prime-videos-approach-to-progressive-tool-discovery/) · back to [[case-matrix]]

## My notes

