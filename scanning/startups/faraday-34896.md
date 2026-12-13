---
name: Faraday
batch: Fall 2026
year: 2026
status: Active
team_size: 2
website: https://faradaycompute.com
yc_url: https://www.ycombinator.com/companies/faraday
pattern_family: autonomous agent doing a job
technologies:
- LLM
- reinforcement learning
- robotics / control
function: back office & operations
customer: enterprises
data_source: existing business data
novelty: 4
assistant_risk: 3
solo_feasibility: 2
transfer_targets:
- 'Logistics and freight forwarding: operations teams reconciling orders, carrier systems and customs paperwork with agents trained in simulated replicas of their workflows'
- 'Hospital revenue cycle: billing staff automating claims, denials and payer follow-up with agents verified against simulated payer and EHR workflows'
- 'Construction and engineering firms: project admin teams handling RFIs, submittals and procurement across disconnected tools'
- 'Insurance operations: claims processors coordinating policy, claims and broker systems with agents that learn from adjuster corrections'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Faraday

> Autonomous Industrial Backoffices

**Interaction pattern:** AI agents connect to a company's existing software and machines, carry out routine coordination jobs that staff used to do by hand, and get checked and retrained against simulated copies of that company's workflows so they improve with use.

**Technology mix:** LLM-based agents do the work while auto-generated per-company RL environments verify outputs and supply training signal; the hard part is building faithful environments and reward checks automatically from messy enterprise systems and data.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, reinforcement learning, robotics / control |
| Data | existing business data: Per-company records of completed jobs, human corrections, employee feedback and workflow traces across ERP/MES/machine systems, which become training data and verifiers for that company's agents. |
| Function / customer | back office & operations / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 2/5 |
| Moat | Accumulated company-specific environments, verifiers and feedback data embedded in integrations with industrial systems, which create switching costs; the generic approach is replicable. |

**Could transfer to**
- Logistics and freight forwarding: operations teams reconciling orders, carrier systems and customs paperwork with agents trained in simulated replicas of their workflows
- Hospital revenue cycle: billing staff automating claims, denials and payer follow-up with agents verified against simulated payer and EHR workflows
- Construction and engineering firms: project admin teams handling RFIs, submittals and procurement across disconnected tools
- Insurance operations: claims processors coordinating policy, claims and broker systems with agents that learn from adjuster corrections

Source: [https://faradaycompute.com](https://faradaycompute.com) · [YC profile](https://www.ycombinator.com/companies/faraday) · back to [[startup-matrix]]

## My notes

