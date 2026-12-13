---
name: Standard Machines
batch: Summer 2026
year: 2026
status: Active
team_size: null
website: https://standardmachines.com
yc_url: https://www.ycombinator.com/companies/standard-machines
pattern_family: generative design & engineering
technologies:
- LLM
- optimisation / operations research
- reinforcement learning
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 2
solo_feasibility: 2
transfer_targets:
- 'PCB and electronics design: hardware teams using autonomous layout and routing with automated verification'
- 'FPGA development: engineers generating and verifying RTL from specifications'
- 'Analog/RF circuit design: designers using automated sizing and topology search'
- 'Mechanical and CAD engineering: product teams generating and validating parts against constraints'
tags:
- startup
- startup/generative-design-and-engineering
---
# Standard Machines

> Automating Chip Design

**Interaction pattern:** An AI system takes a chip's requirements and autonomously carries out the design work, producing a chip design with little manual engineering effort.

**Technology mix:** Likely combines generative models with search and optimisation over chip design tools; the hard part is producing verified, manufacturable designs that satisfy timing, power and area constraints, though the text gives no detail.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | LLM, optimisation / operations research, reinforcement learning |
| Data | existing business data: Not stated; likely design files, tool-flow runs and verification results from customer chip projects, which could become a proprietary corpus of design-and-outcome pairs. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 2/5 |
| Moat | Proprietary design/verification data, deep EDA-tool integration and foundry-grade correctness requirements would be hard to copy, but the description gives no evidence of these. |

**Could transfer to**
- PCB and electronics design: hardware teams using autonomous layout and routing with automated verification
- FPGA development: engineers generating and verifying RTL from specifications
- Analog/RF circuit design: designers using automated sizing and topology search
- Mechanical and CAD engineering: product teams generating and validating parts against constraints

Source: [https://standardmachines.com](https://standardmachines.com) · [YC profile](https://www.ycombinator.com/companies/standard-machines) · back to [[startup-matrix]]

## My notes

