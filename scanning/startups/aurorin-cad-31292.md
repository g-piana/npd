---
name: Aurorin CAD
batch: Winter 2026
year: 2026
status: Active
team_size: 1
website: https://aurorincad.com
yc_url: https://www.ycombinator.com/companies/aurorin-cad
pattern_family: generative design & engineering
technologies:
- 3D / CAD generation
- LLM
function: product development & R&D
customer: enterprises
data_source: user conversation only
novelty: 4
assistant_risk: 2
solo_feasibility: 2
transfer_targets:
- 'Electronic PCB design: electronics engineers describe a circuit or board layout and the AI places components and routes traces in a modern native EDA tool'
- 'Architecture/BIM: architects describe building changes and the AI edits a parametric model with fast performance on large files'
- 'Game and film 3D asset creation: artists direct an AI that performs procedural modelling steps in a native editable scene format'
- 'Chip/FPGA layout and hardware description: hardware engineers use natural-language commands to drive a native toolchain'
tags:
- startup
- startup/generative-design-and-engineering
---
# Aurorin CAD

> Claude code for Mechanical Engineers

**Interaction pattern:** A mechanical engineer describes a part or change in plain language and an AI carries out the many modelling steps inside a new, fast 3D design tool, producing editable, dimension-driven solid models.

**Technology mix:** An LLM agent drives a custom parametric boundary-representation geometry kernel, which is the hard part: writing a fast, robust kernel that matches legacy CAD capability, with the AI layer being comparatively easy once the kernel exposes clean operations.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | 3D / CAD generation, LLM |
| Data | user conversation only: Sequences of parametric modelling operations, constraints and design intent paired with natural-language instructions, which are rare because legacy CAD formats are closed and kernels are proprietary. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 2/5 |
| Moat | Owning a custom CAD kernel and file format (years of geometry engineering) that general assistants cannot replicate or plug into, plus engineers' switching costs once designs live in it. |

**Could transfer to**
- Electronic PCB design: electronics engineers describe a circuit or board layout and the AI places components and routes traces in a modern native EDA tool
- Architecture/BIM: architects describe building changes and the AI edits a parametric model with fast performance on large files
- Game and film 3D asset creation: artists direct an AI that performs procedural modelling steps in a native editable scene format
- Chip/FPGA layout and hardware description: hardware engineers use natural-language commands to drive a native toolchain

Source: [https://aurorincad.com](https://aurorincad.com) · [YC profile](https://www.ycombinator.com/companies/aurorin-cad) · back to [[startup-matrix]]

## My notes

