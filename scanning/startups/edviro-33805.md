---
name: Edviro
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://edviroenergy.com
yc_url: https://www.ycombinator.com/companies/edviro
pattern_family: autonomous agent doing a job
technologies:
- LLM
- optimisation / operations research
- physics simulation
- reinforcement learning
- sensors / IoT / wearables
- time-series ML
function: manufacturing & field operations
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 2
solo_feasibility: 2
transfer_targets:
- 'Water utilities: operators use it to detect leaks, forecast demand, schedule pumps and raise maintenance tickets automatically'
- 'Cold-chain and refrigeration: store and warehouse managers use it to diagnose compressor faults, tune setpoints and verify energy savings'
- 'Data centres: facilities teams use it to optimise cooling and power distribution and coordinate maintenance'
- 'Commercial fleet charging depots: operators use it to forecast load, schedule charging and manage batteries against tariffs'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Edviro

> AI That Operates Energy Infrastructure

**Interaction pattern:** An AI continuously watches a building's energy equipment, spots and explains problems, simulates fixes, raises work orders and, where permitted, adjusts the equipment itself, then checks the outcome against meter and billing data.

**Technology mix:** Per-site learned world models (time-series ML plus simulation) forecast demand and test interventions, an optimiser picks actions, and agentic software issues work orders or control commands; the hard part is reliable integration with heterogeneous equipment and safe closed-loop control with verified savings.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, optimisation / operations research, physics simulation, reinforcement learning, sensors / IoT / wearables, time-series ML |
| Data | existing business data: Per-site operational telemetry from meters, HVAC, batteries and solar, joined with billing data and maintenance outcomes, which yields a record of which interventions actually saved energy. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 2/5 |
| Moat | Integrations with building and equipment systems, accumulated per-site behaviour models and verified-savings data, and customer trust for authorised control are hard to copy quickly. |

**Could transfer to**
- Water utilities: operators use it to detect leaks, forecast demand, schedule pumps and raise maintenance tickets automatically
- Cold-chain and refrigeration: store and warehouse managers use it to diagnose compressor faults, tune setpoints and verify energy savings
- Data centres: facilities teams use it to optimise cooling and power distribution and coordinate maintenance
- Commercial fleet charging depots: operators use it to forecast load, schedule charging and manage batteries against tariffs

Source: [https://edviroenergy.com](https://edviroenergy.com) · [YC profile](https://www.ycombinator.com/companies/edviro) · back to [[startup-matrix]]

## My notes

