---
name: GodHands
batch: Fall 2026
year: 2026
status: Active
team_size: 2
website: https://godhands.ai
yc_url: https://www.ycombinator.com/companies/godhands
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
- reinforcement learning
function: back office & operations
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 4
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Insurance claims: adjusters'' triage and approval decisions learned from watching them and automated for routine claims'
- 'Customer support escalations: tier-2 agents'' resolution of tickets learned from their actions in helpdesk tools'
- 'Accounts payable: finance clerks'' invoice exception handling learned and automated'
- 'Healthcare revenue cycle: billing staff''s denial handling and appeals learned from observed work'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# GodHands

> Agents that automate financial operations by watching how your people

**Interaction pattern:** An AI silently observes analysts as they work real cases in their existing tools, learns each decision and its rationale, then takes over resolving similar incoming alerts on its own and keeps adapting as rules change.

**Technology mix:** Screen/action observation of analyst workflows is combined with LLM reasoning to infer decision rationale and generate agents that operate the same tools; the hard part is reliably inferring rules from demonstrations and operating UIs without integrations, with high accuracy on risk decisions.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision, reinforcement learning |
| Data | sensors the user already owns (phone, camera, mic, wearable): Recordings of analyst actions, decisions and stated reasons across real alert cases in internal tools, yielding a labelled dataset of expert decision-making and exception handling per firm. |
| Function / customer | back office & operations / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | Accumulated per-customer demonstration data and decision traces plus trust/validation in regulated risk workflows make switching costly, though the underlying learning-from-demonstration approach is replicable. |

**Could transfer to**
- Insurance claims: adjusters' triage and approval decisions learned from watching them and automated for routine claims
- Customer support escalations: tier-2 agents' resolution of tickets learned from their actions in helpdesk tools
- Accounts payable: finance clerks' invoice exception handling learned and automated
- Healthcare revenue cycle: billing staff's denial handling and appeals learned from observed work

Source: [https://godhands.ai](https://godhands.ai) · [YC profile](https://www.ycombinator.com/companies/godhands) · back to [[startup-matrix]]

## My notes

