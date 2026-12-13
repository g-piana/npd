---
name: Poth Labs
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://pothlabs.com
yc_url: https://www.ycombinator.com/companies/poth-labs
pattern_family: autonomous agent doing a job
technologies:
- LLM
- knowledge graph
- recommender / ranking
function: market intelligence & research
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 4
transfer_targets:
- 'Product analytics: product managers investigate why a feature''s usage or retention dropped and survey affected users to confirm the cause'
- 'Customer support operations: support leads find the root causes of rising ticket volumes and verify them by asking customers'
- 'Employee experience: HR teams hypothesise why attrition rises in a team and validate through adaptive pulse questions'
- 'Healthcare patient retention: clinic operators investigate why patients miss follow-ups and test explanations with short patient check-ins'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Poth Labs

> The customer brain that connects data to explain customer behavior

**Interaction pattern:** An AI connects to a company's existing customer data, proposes explanations for why customers behave a certain way, then tests those explanations against the data and by asking customers follow-up questions that adapt as answers arrive.

**Technology mix:** An LLM agent loops through hypothesis generation, analysis of connected data and adaptive question-based feedback collection; the hard part is reliable causal reasoning over messy, siloed data and avoiding plausible but wrong explanations.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, knowledge graph, recommender / ranking |
| Data | existing business data: Customer responses to adaptive follow-up questions linked to behavioural records, building a proprietary store of validated explanations of why customers act as they do. |
| Function / customer | market intelligence & research / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 4/5 |
| Moat | Integrations with company data sources plus an accumulating corpus of validated hypothesis-and-feedback pairs, though the core agent loop is easy to copy. |

**Could transfer to**
- Product analytics: product managers investigate why a feature's usage or retention dropped and survey affected users to confirm the cause
- Customer support operations: support leads find the root causes of rising ticket volumes and verify them by asking customers
- Employee experience: HR teams hypothesise why attrition rises in a team and validate through adaptive pulse questions
- Healthcare patient retention: clinic operators investigate why patients miss follow-ups and test explanations with short patient check-ins

Source: [https://pothlabs.com](https://pothlabs.com) · [YC profile](https://www.ycombinator.com/companies/poth-labs) · back to [[startup-matrix]]

## My notes

