---
title: Interactive Race Telemetry Analysis in ChatGPT
company: openai
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=IsLxUZpwlSA
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: true
modalities:
- time-series/sensor
- text
- web/app interactions
deployment: pilot
sme_score: 3
buyer: 'Developer or product team building apps inside ChatGPT (end user: racer or coach)'
techniques:
- MCP server tools
- LLM tool calling
- embedded web app UI
- model-app context updates
- composer mentions
transfer_targets:
- Fitness and sports coaching analytics
- Fleet and logistics operations review
- Retail or restaurant sales dashboards with conversational drill-down
tags:
- case
- case/conversation-and-support
---
# Interactive Race Telemetry Analysis in ChatGPT

**Problem shape:** Turn a stream of time-series measurements and a user's visual selection into a plain-language explanation of what caused an outcome, under the constraint that the user should not have to type identifiers or timestamps by hand.

| | |
|---|---|
| Output / decision | Natural-language explanation of why positions were lost in a race, grounded in telemetry and shown with an interactive chart of braking and speed traces. |
| Built as | agent / multi-agent |
| Buyer | Developer or product team building apps inside ChatGPT (end user: racer or coach) |
| Binding constraint | Linking visual selections in a UI to LLM context so explanations stay grounded in tool-returned data, without requiring users to type driver names or timestamps. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 3/5: The pattern of chat plus tool calls plus an embedded chart could be reused for any business with time-series or operational data, but it is a developer-facing SDK demo that needs a technical team to build the MCP server and UI, and it reports no results. |

**Could transfer to**
- Fitness and sports coaching analytics
- Fleet and logistics operations review
- Retail or restaurant sales dashboards with conversational drill-down

**Techniques:** MCP server tools, LLM tool calling, embedded web app UI, model-app context updates, composer mentions

Source: [openai](https://www.youtube.com/watch?v=IsLxUZpwlSA) · back to [[case-matrix]]

## My notes

