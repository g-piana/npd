---
title: Progressive MCP Tool Discovery for Agents
company: amazon_prime_video
industry: Media & Entertainment
year: 2026
source: zenml
url: https://aaif.io/blog/prime-videos-approach-to-progressive-tool-discovery/
archetype: agentic workflow automation
modalities:
- text
- web/app interactions
deployment: production limited
sme_score: 3
buyer: engineering manager / platform engineering lead
techniques:
- MCP server
- progressive tool discovery
- find_tools meta-tool
- tools/list_changed notifications
- session-state tracking
- category-based tool scoping
transfer_targets:
- SaaS platform engineering teams
- IT operations / internal tooling teams
- Customer support automation teams
tags:
- case
- case/agentic-workflow-automation
---
# Progressive MCP Tool Discovery for Agents

**Problem shape:** Turn a large, growing catalog of callable tool definitions into a small, task-relevant set loaded on demand for each agent session, under limited context space and the need for reliable tool selection.

| | |
|---|---|
| Output / decision | A session-scoped set of tools exposed to the agent, swapped as the task's problem category changes, via a find_tools entry point and MCP tools/list_changed notifications. |
| Buyer | engineering manager / platform engineering lead |
| Binding constraint | Context-window overhead and degraded tool-selection reliability as a shared tool catalog grew to hundreds of tools, plus the added latency of discovery round trips and the need to govern categories. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Any team running a shared MCP server with many tools can adopt the pattern, but it mainly benefits organizations whose tool catalogs are large enough to cause context bloat, and the source offers no quantitative validation. |

**Could transfer to**
- SaaS platform engineering teams
- IT operations / internal tooling teams
- Customer support automation teams

**Techniques:** MCP server, progressive tool discovery, find_tools meta-tool, tools/list_changed notifications, session-state tracking, category-based tool scoping

Source: [amazon_prime_video](https://aaif.io/blog/prime-videos-approach-to-progressive-tool-discovery/) · back to [[case-matrix]]

## My notes

