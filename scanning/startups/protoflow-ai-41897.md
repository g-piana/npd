---
name: ProtoFlow AI
batch: Winter 2027
year: 2027
status: Active
team_size: 2
website: https://www.protoflow.ai/
yc_url: https://www.ycombinator.com/companies/protoflow-ai
pattern_family: generative design & engineering
technologies:
- 3D / CAD generation
- LLM
- knowledge graph
- optimisation / operations research
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 2
transfer_targets:
- 'Mechanical CAD: mechanical engineers generate and edit parts and assemblies from written specs with constraint checks'
- 'FPGA/chip design: hardware engineers turn requirements into RTL and verification testbenches'
- 'Building services engineering: designers generate HVAC or electrical layouts from requirements and verify them against code'
- 'Industrial control systems: engineers generate PLC logic and wiring diagrams from process descriptions and check them in simulation'
tags:
- startup
- startup/generative-design-and-engineering
---
# ProtoFlow AI

> AI Native PCB Design. From prompt to verifiable output.

**Interaction pattern:** A user describes what they need in plain English, an AI drafts the technical design and parts choices, and the user keeps editing the same design by hand while automated checks confirm it works.

**Technology mix:** An LLM turns requirements into schematics and part selections, while the hard part is producing layouts that are electrically correct and pass rule checks, which needs a structured design representation and verification tooling rather than text generation.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | 3D / CAD generation, LLM, knowledge graph, optimisation / operations research |
| Data | existing business data: Engineers' requirements paired with schematics, component choices, layouts and verification outcomes, plus edit history showing how humans correct AI-generated designs. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 2/5 |
| Moat | Deep integration of AI with a native editor, component libraries and rule-based verification, plus accumulated correction data from engineers, would be hard to replicate quickly. |

**Could transfer to**
- Mechanical CAD: mechanical engineers generate and edit parts and assemblies from written specs with constraint checks
- FPGA/chip design: hardware engineers turn requirements into RTL and verification testbenches
- Building services engineering: designers generate HVAC or electrical layouts from requirements and verify them against code
- Industrial control systems: engineers generate PLC logic and wiring diagrams from process descriptions and check them in simulation

Source: [https://www.protoflow.ai/](https://www.protoflow.ai/) · [YC profile](https://www.ycombinator.com/companies/protoflow-ai) · back to [[startup-matrix]]

## My notes

