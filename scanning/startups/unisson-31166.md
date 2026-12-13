---
name: Unisson
batch: Winter 2026
year: 2026
status: Active
team_size: 2
website: https://www.unisson.ai
yc_url: https://www.ycombinator.com/companies/unisson
pattern_family: autonomous agent doing a job
technologies:
- LLM
function: customer service
customer: enterprises
data_source: existing business data
novelty: 2
assistant_risk: 3
solo_feasibility: 4
transfer_targets:
- 'ERP/HRIS rollouts: implementation consultants use an agent to configure modules and migrate data from client requirements'
- 'Managed IT / MSPs: engineers use an agent to onboard new client tenants and administer SaaS tools'
- 'Healthcare IT (EHR): clinical informatics teams use an agent to configure workflows and run audits'
- 'Fintech/banking API onboarding: solutions engineers use an agent to guide and build partner integrations'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Unisson

> AI agents that automate B2B software implementation

**Interaction pattern:** A team member messages an AI colleague in Slack, text or email, and it gathers context from their existing tools, then carries out multi-step setup, audit and integration tasks inside a software product on their behalf.

**Technology mix:** An LLM agent learns a product from its docs and UI or API, then calls tools across the customer's stack; the hard part is reliable, safe execution of long multi-step product administration tasks with correct context.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM |
| Data | existing business data: Product-specific knowledge learned per vendor plus logs of implementation tasks, customer requirements and deployment configurations, which could build a corpus of how deployments are done; the text does not say this is captured. |
| Function / customer | customer service / enterprises |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 4/5 |
| Moat | Little beyond integrations, accumulated per-product playbooks and customer trust in letting agents act in production systems; general agent platforms could replicate the core. |

**Could transfer to**
- ERP/HRIS rollouts: implementation consultants use an agent to configure modules and migrate data from client requirements
- Managed IT / MSPs: engineers use an agent to onboard new client tenants and administer SaaS tools
- Healthcare IT (EHR): clinical informatics teams use an agent to configure workflows and run audits
- Fintech/banking API onboarding: solutions engineers use an agent to guide and build partner integrations

Source: [https://www.unisson.ai](https://www.unisson.ai) · [YC profile](https://www.ycombinator.com/companies/unisson) · back to [[startup-matrix]]

## My notes

