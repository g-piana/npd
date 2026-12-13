---
name: Atrisa
batch: Spring 2026
year: 2026
status: Active
team_size: 3
website: https://atrisa.ai
yc_url: https://www.ycombinator.com/companies/atrisa
pattern_family: generative design & engineering
technologies:
- 3D / CAD generation
- LLM
- optimisation / operations research
- physics simulation
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'RF and microwave design: engineers use agents to tune and debug matching networks and amplifiers'
- 'Power electronics: designers use agents to size components and verify converter topologies against efficiency and thermal specs'
- 'Mechanical or hydraulic systems: engineers use agents to iterate designs against simulation constraints'
- 'PCB layout and signal integrity: engineers use agents to debug and optimise routing against simulation results'
tags:
- startup
- startup/generative-design-and-engineering
---
# Atrisa

> AI Agents for Analog Circuit Design

**Interaction pattern:** An engineer describes a circuit goal and an AI agent proposes, builds, tests and debugs the circuit design, iterating on it for them.

**Technology mix:** An LLM agent drives circuit simulators and optimisation loops to generate and debug analog designs; the hard part is getting reliable, simulation-verified results on analog circuits with tight trade-offs and sparse training data.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | 3D / CAD generation, LLM, optimisation / operations research, physics simulation |
| Data | existing business data: Circuit netlists, simulation results, design specs and engineer debugging iterations, which could build a proprietary corpus of analog design and verification traces. The description does not state this explicitly. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | Integration with EDA simulators and foundry process design kits, plus proprietary verified design data and engineers' trust in correctness. |

**Could transfer to**
- RF and microwave design: engineers use agents to tune and debug matching networks and amplifiers
- Power electronics: designers use agents to size components and verify converter topologies against efficiency and thermal specs
- Mechanical or hydraulic systems: engineers use agents to iterate designs against simulation constraints
- PCB layout and signal integrity: engineers use agents to debug and optimise routing against simulation results

Source: [https://atrisa.ai](https://atrisa.ai) · [YC profile](https://www.ycombinator.com/companies/atrisa) · back to [[startup-matrix]]

## My notes

