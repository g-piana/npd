---
name: MouseCat
batch: Winter 2026
year: 2026
status: Active
team_size: 6
website: https://www.mousecat.ai
yc_url: https://www.ycombinator.com/companies/mousecat
pattern_family: autonomous agent doing a job
technologies:
- LLM
- recommender / ranking
- time-series ML
function: legal & compliance
customer: enterprises
data_source: existing business data
novelty: 2
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Insurance claims: fraud teams triage suspicious claims and let an agent assemble the evidence before payout'
- 'Marketplaces and gig platforms: trust and safety teams detect fake accounts and collusion and automate case review'
- 'Healthcare billing: payers screen claims for abuse or upcoding and investigate before reimbursement'
- 'Procurement and expenses: finance teams flag anomalous invoices and vendor payments before approval'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# MouseCat

> AI to fight financial crime

**Interaction pattern:** An AI watches a company's transactions as they happen, flags suspicious ones, runs the follow-up investigation on its own, and can block or hold a payment before the money moves.

**Technology mix:** Real-time risk-scoring models on transaction streams are paired with LLM agents that gather evidence and write up investigations; the hard part is low-latency, low-false-positive detection on messy, adversarial data.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, recommender / ranking, time-series ML |
| Data | existing business data: Labelled transaction histories, investigator decisions and outcomes, and fraud and compliance case data from each client, which could build up cross-client fraud patterns if pooled. The text does not confirm any pooling. |
| Function / customer | legal & compliance / enterprises |
| Novelty | 2/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Integration into clients' payment flows, proprietary labelled fraud data and feedback loops, and the accountability and trust that regulated buyers require. |

**Could transfer to**
- Insurance claims: fraud teams triage suspicious claims and let an agent assemble the evidence before payout
- Marketplaces and gig platforms: trust and safety teams detect fake accounts and collusion and automate case review
- Healthcare billing: payers screen claims for abuse or upcoding and investigate before reimbursement
- Procurement and expenses: finance teams flag anomalous invoices and vendor payments before approval

Source: [https://www.mousecat.ai](https://www.mousecat.ai) · [YC profile](https://www.ycombinator.com/companies/mousecat) · back to [[startup-matrix]]

## My notes

