---
name: Sidekick
batch: Summer 2026
year: 2026
status: Active
team_size: 1
website: https://textsidekick.com/
yc_url: https://www.ycombinator.com/companies/textsidekick
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
- knowledge graph
- sensors / IoT / wearables
- time-series ML
- voice / speech
function: manufacturing & field operations
customer: small & mid businesses
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Field service and HVAC/plumbing contractors: technicians text photos of faults and get fixes from past jobs, with parts ordered and jobs scheduled automatically'
- 'Commercial kitchens and food production: line staff voice-message equipment issues and get SOP answers, with maintenance tickets and supply orders handled automatically'
- 'Construction subcontractors: crews text site photos and questions, and the agent answers from specs, files RFIs and orders materials'
- 'Fleet and vehicle repair shops: mechanics send photos and voice notes, and the agent retrieves repair history, opens work orders and orders parts'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Sidekick

> AI agent that manages manufacturing operations over text

**Interaction pattern:** Shop-floor workers text a problem, photo, video or voice memo to an AI that answers from the shop's own documents and past answers, watches live machine readings, and on its own raises issues, routes work orders and places purchase orders.

**Technology mix:** A multimodal LLM agent over messaging is combined with machine-data monitoring and tool actions in ERP/purchasing systems; the hard part is reliable integration with messy shop data and safe autonomous actions, not the chat layer.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision, knowledge graph, sensors / IoT / wearables, time-series ML, voice / speech |
| Data | existing business data: Veteran machinists' tacit knowledge such as job setups, fixes and troubleshooting steps, captured as a byproduct of answering worker messages and linked to machine telemetry and work-order outcomes. |
| Function / customer | manufacturing & field operations / small & mid businesses |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | Per-shop accumulated tribal knowledge and integrations with machine data feeds, ERP and purchasing systems create switching costs, but the agent layer itself is replicable. |

**Could transfer to**
- Field service and HVAC/plumbing contractors: technicians text photos of faults and get fixes from past jobs, with parts ordered and jobs scheduled automatically
- Commercial kitchens and food production: line staff voice-message equipment issues and get SOP answers, with maintenance tickets and supply orders handled automatically
- Construction subcontractors: crews text site photos and questions, and the agent answers from specs, files RFIs and orders materials
- Fleet and vehicle repair shops: mechanics send photos and voice notes, and the agent retrieves repair history, opens work orders and orders parts

Source: [https://textsidekick.com/](https://textsidekick.com/) · [YC profile](https://www.ycombinator.com/companies/textsidekick) · back to [[startup-matrix]]

## My notes

