---
name: Standard Physics
batch: Winter 2026
year: 2026
status: Active
team_size: 2
website: https://standardphysics.com/
yc_url: https://www.ycombinator.com/companies/standard-physics
pattern_family: generative design & engineering
technologies:
- 3D / CAD generation
- LLM
- optimisation / operations research
- physics simulation
- reinforcement learning
- sensors / IoT / wearables
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 4
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Structural engineering: mechanical engineers use agents to set up FEA cases and search lightweight bracket designs'
- 'Electronics thermal design: PCB and chip-package designers auto-simulate and optimise heatsink and layout'
- 'Building HVAC for hospitals and cleanrooms: facility managers hold airflow and contamination limits in real time'
- 'Wind and site layout: energy developers simulate and optimise turbine or solar array placement'
tags:
- startup
- startup/generative-design-and-engineering
---
# Standard Physics

> Fast Physics Simulations for Rapid Design and Real Time Control

**Interaction pattern:** An engineer describes a physical design problem in plain language and AI agents set up and run real physics simulations, search thousands of design variants, and return the best layout, or continuously adjust a running building's cooling from live sensor data.

**Technology mix:** LLM agents orchestrate established numerical solvers (OpenFOAM) and search/RL loops over designs, with a live telemetry-to-simulation control loop for data centers; the hard part is fast, accurate solver-in-the-loop optimisation and real-time control rather than the LLM layer.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | 3D / CAD generation, LLM, optimisation / operations research, physics simulation, reinforcement learning, sensors / IoT / wearables |
| Data | existing business data: Simulation cases and design-outcome pairs across many geometries and flow regimes, plus live thermal telemetry from data center facilities tied to control outcomes. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Compute-heavy solver-in-the-loop optimisation, trust earned via an open-source tool, and integrations with live facility telemetry and outcome-based contracts; the LLM-to-OpenFOAM layer alone is replicable. |

**Could transfer to**
- Structural engineering: mechanical engineers use agents to set up FEA cases and search lightweight bracket designs
- Electronics thermal design: PCB and chip-package designers auto-simulate and optimise heatsink and layout
- Building HVAC for hospitals and cleanrooms: facility managers hold airflow and contamination limits in real time
- Wind and site layout: energy developers simulate and optimise turbine or solar array placement

Source: [https://standardphysics.com/](https://standardphysics.com/) · [YC profile](https://www.ycombinator.com/companies/standard-physics) · back to [[startup-matrix]]

## My notes

