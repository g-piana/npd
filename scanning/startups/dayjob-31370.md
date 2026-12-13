---
name: Dayjob
batch: Spring 2026
year: 2026
status: Active
team_size: 5
website: https://www.getdayjob.ai
yc_url: https://www.ycombinator.com/companies/dayjob
pattern_family: autonomous agent doing a job
technologies:
- LLM
- geospatial / satellite
- optimisation / operations research
function: supply chain & logistics
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Field service: dispatchers re-plan technician visits as urgent tickets and cancellations arrive'
- 'Home healthcare: care coordinators reassign carers and visit routes when staff call in sick or visits overrun'
- 'Last-mile delivery for local couriers: dispatchers rebalance driver loads as same-day orders come in'
- 'Construction logistics: site managers schedule concrete, aggregate and equipment deliveries around changing site readiness'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Dayjob

> AI Scheduling for Short Haul Trucks

**Interaction pattern:** A scheduling agent connects to a company's existing business system and keeps rewriting the daily truck and driver plan as new jobs, staff changes and disruptions come in, without a human replanning by hand.

**Technology mix:** A vehicle-routing and scheduling solver doing continuous re-optimisation under live constraints is the hard part; any LLM layer is probably just for handling exceptions and integrations, but the text doesn't say.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, geospatial / satellite, optimisation / operations research |
| Data | existing business data: Job histories, route and schedule outcomes, driver availability and exception patterns from customers' ERPs, which could build up a dataset of short-haul operations (e.g. waste collection). |
| Function / customer | supply chain & logistics / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Deep ERP integrations and operational data from waste-haulage customers, plus a tuned solver for domain-specific constraints, would be hard to replicate quickly. |

**Could transfer to**
- Field service: dispatchers re-plan technician visits as urgent tickets and cancellations arrive
- Home healthcare: care coordinators reassign carers and visit routes when staff call in sick or visits overrun
- Last-mile delivery for local couriers: dispatchers rebalance driver loads as same-day orders come in
- Construction logistics: site managers schedule concrete, aggregate and equipment deliveries around changing site readiness

Source: [https://www.getdayjob.ai](https://www.getdayjob.ai) · [YC profile](https://www.ycombinator.com/companies/dayjob) · back to [[startup-matrix]]

## My notes

