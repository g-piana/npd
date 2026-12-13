---
name: Userlens
batch: Spring 2026
year: 2026
status: Active
team_size: 4
website: https://userlens.io
yc_url: https://www.ycombinator.com/companies/userlens
pattern_family: autonomous agent doing a job
technologies:
- LLM
- recommender / ranking
- time-series ML
function: customer service
customer: enterprises
data_source: existing business data
novelty: 2
assistant_risk: 3
solo_feasibility: 4
transfer_targets:
- 'Internal enterprise software rollout: IT and change-management teams nudging employees to adopt new tools such as CRM or ERP features'
- 'Fintech and banking apps: product teams prompting customers toward underused features like savings goals or recurring payments'
- 'Developer tools and APIs: developer-relations teams guiding new developers to the next integration step based on usage logs'
- 'Healthcare patient apps: care teams prompting patients to use the next feature of a therapy-adherence app based on engagement'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Userlens

> Let agents talk to your customers

**Interaction pattern:** An AI watches how each person uses a software product, works out which feature or habit they should adopt next, and messages them at the right moment to guide them toward it.

**Technology mix:** An LLM agent sits on top of product usage event streams and decides who to nudge, when and with what message; the hard part is reliably inferring user readiness and intent from behavioural data without annoying users.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, recommender / ranking, time-series ML |
| Data | existing business data: Per-user product usage event streams joined with the nudges sent and the user's response, which shows which interventions lead to feature adoption. |
| Function / customer | customer service / enterprises |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 4/5 |
| Moat | Accumulated cross-customer data on which nudges drive adoption, plus integrations with product analytics and in-app messaging, though neither is hard to replicate. |

**Could transfer to**
- Internal enterprise software rollout: IT and change-management teams nudging employees to adopt new tools such as CRM or ERP features
- Fintech and banking apps: product teams prompting customers toward underused features like savings goals or recurring payments
- Developer tools and APIs: developer-relations teams guiding new developers to the next integration step based on usage logs
- Healthcare patient apps: care teams prompting patients to use the next feature of a therapy-adherence app based on engagement

Source: [https://userlens.io](https://userlens.io) · [YC profile](https://www.ycombinator.com/companies/userlens) · back to [[startup-matrix]]

## My notes

