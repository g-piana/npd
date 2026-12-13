---
name: Confluence Labs
batch: Winter 2026
year: 2026
status: Active
team_size: 2
website: https://confluence.sh
yc_url: https://www.ycombinator.com/companies/confluence-labs
pattern_family: generative design & engineering
technologies:
- LLM
- biology / chemistry models
- optimisation / operations research
- reinforcement learning
function: product development & R&D
customer: enterprises
data_source: existing business data
novelty: 4
assistant_risk: 2
solo_feasibility: 2
transfer_targets:
- 'Drug discovery: medicinal chemists choose which compounds to synthesize next from a few assay results'
- 'Battery and materials R&D: lab scientists pick the next formulations to test with few costly samples'
- 'Industrial process tuning: process engineers optimize yields in expensive-to-run plant trials'
- 'Clinical or agricultural trials: researchers allocate scarce trial arms or field plots to the most informative treatments'
tags:
- startup
- startup/generative-design-and-engineering
---
# Confluence Labs

> AI models that learn from experience

**Interaction pattern:** A research team gives the AI its small set of existing experimental results, and the AI proposes which experiments to run next and updates its understanding from each new result.

**Technology mix:** Sample-efficient learning (likely active learning, Bayesian experimental design and priors from foundation models) is combined with domain models for molecules and materials; the hard part is learning reliably from very little data and choosing informative experiments.

| | |
|---|---|
| Pattern family | generative design & engineering |
| Technologies | LLM, biology / chemistry models, optimisation / operations research, reinforcement learning |
| Data | existing business data: Customers' proprietary experimental results plus the loop of proposed experiments and their outcomes, which could build a sparse-data experiment-outcome dataset; the text does not state this explicitly. |
| Function / customer | product development & R&D / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 2/5 |
| Moat | Proprietary sample-efficient learning methods and closed-loop experiment outcome data with research partners; the text gives no evidence of either yet, and the claim is vague. |

**Could transfer to**
- Drug discovery: medicinal chemists choose which compounds to synthesize next from a few assay results
- Battery and materials R&D: lab scientists pick the next formulations to test with few costly samples
- Industrial process tuning: process engineers optimize yields in expensive-to-run plant trials
- Clinical or agricultural trials: researchers allocate scarce trial arms or field plots to the most informative treatments

Source: [https://confluence.sh](https://confluence.sh) · [YC profile](https://www.ycombinator.com/companies/confluence-labs) · back to [[startup-matrix]]

## My notes

