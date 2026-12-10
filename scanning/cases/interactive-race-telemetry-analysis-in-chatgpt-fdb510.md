---
title: Interactive Race Telemetry Analysis in ChatGPT
company: openai
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=IsLxUZpwlSA
archetype: conversation & support
modalities:
- time-series/sensor
- text
- web/app interactions
deployment: pilot
sme_score: 4
buyer: racing coach or kart track operator (consumer driver as end user)
techniques:
- MCP server with tool calls
- embedded interactive web app UI
- LLM interpretation of structured JSON
- UI-to-model context passing
- composer mentions with search tool
transfer_targets:
- fitness/sports coaching (wearable and performance analytics)
- fleet or driver safety managers (telematics review)
- manufacturing maintenance engineers (machine sensor log diagnosis)
tags:
- case
- case/conversation-and-support
---
# Interactive Race Telemetry Analysis in ChatGPT

**Problem shape:** Turn a time-series log of multiple actors' behavior plus a user's point-and-click selection on a replay into a grounded natural-language explanation of why an outcome changed, under the constraint that answers must come from tool-returned data rather than the model's guesses.

| | |
|---|---|
| Output / decision | Conversational explanation of why the user lost positions in a race, with linked telemetry charts (braking points, speeds) in an embedded interactive UI |
| Buyer | racing coach or kart track operator (consumer driver as end user) |
| Binding constraint | Making users reference visual moments without typing names and timestamps, and keeping causal explanations grounded in telemetry; no accuracy, latency, or safeguard details given |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 4/5: The pattern of an LLM plus a tool server plus an embedded chart is cheap to replicate for any SME holding time-series or event data, though this demo is a prototype with no reported results. |

**Could transfer to**
- fitness/sports coaching (wearable and performance analytics)
- fleet or driver safety managers (telematics review)
- manufacturing maintenance engineers (machine sensor log diagnosis)

**Techniques:** MCP server with tool calls, embedded interactive web app UI, LLM interpretation of structured JSON, UI-to-model context passing, composer mentions with search tool

Source: [openai](https://www.youtube.com/watch?v=IsLxUZpwlSA) · back to [[case-matrix]]

## My notes

