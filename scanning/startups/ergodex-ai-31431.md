---
name: Ergodex AI
batch: Fall 2026
year: 2026
status: Active
team_size: 12
website: https://ergodex.ai
yc_url: https://www.ycombinator.com/companies/ergodex-ai
pattern_family: generative design & engineering
technologies:
- LLM
- optimisation / operations research
- physics simulation
- reinforcement learning
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 4
assistant_risk: 2
solo_feasibility: 2
transfer_targets:
- 'Analog and PCB design: engineers use agent loops with simulators to meet electrical specs and layout constraints'
- 'Compiler and kernel optimisation: performance engineers let agents rewrite code and solver heuristics against benchmark scores'
- 'Mechanical/CAD engineering: designers run agents against FEA or CFD simulation scores to optimise parts'
- 'Quantitative strategy research: agents implement, backtest, score and refine trading algorithms and the backtesting tools'
tags:
- startup
- startup/generative-design-and-engineering
---
# Ergodex AI

> Full-stack AI-native Agentic chip design

**Interaction pattern:** An AI agent takes a chip design task with a measurable goal, writes the design, checks it with automated tools, scores the result and keeps revising it in a loop, including the underlying design-tool algorithms.

**Technology mix:** LLM agents drive a closed implement-verify-score-optimize loop over purpose-built EDA tools; the hard part is fast, reliable verification and scoring environments plus the custom EDA tooling that makes iteration cheap.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | LLM, optimisation / operations research, physics simulation, reinforcement learning |
| Data | existing business data: Trajectories of design attempts with verification results and power/performance/area scores, plus optimisation traces of EDA algorithms, which could form a proprietary training and benchmark corpus for chip design agents. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 2/5 |
| Moat | Proprietary EDA toolchain and scored design environments, accumulated design-trajectory data and semiconductor domain expertise are hard to replicate, though the performance claims are unverified. |

**Could transfer to**
- Analog and PCB design: engineers use agent loops with simulators to meet electrical specs and layout constraints
- Compiler and kernel optimisation: performance engineers let agents rewrite code and solver heuristics against benchmark scores
- Mechanical/CAD engineering: designers run agents against FEA or CFD simulation scores to optimise parts
- Quantitative strategy research: agents implement, backtest, score and refine trading algorithms and the backtesting tools

Source: [https://ergodex.ai](https://ergodex.ai) · [YC profile](https://www.ycombinator.com/companies/ergodex-ai) · back to [[startup-matrix]]

## My notes

