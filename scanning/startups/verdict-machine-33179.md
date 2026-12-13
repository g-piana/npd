---
name: Verdict Machine
batch: Summer 2026
year: 2026
status: Active
team_size: 4
website: https://verdictmachine.com
yc_url: https://www.ycombinator.com/companies/verdict-machine
pattern_family: sensing & monitoring
technologies:
- LLM
- knowledge graph
- time-series ML
function: legal & compliance
customer: enterprises
data_source: public or web data
novelty: 3
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Payments and treasury: corporate finance teams screening outgoing wire and ACH payments against internal policy before release'
- 'Cloud infrastructure: platform teams checking proposed infrastructure or IAM changes against security policy before deployment'
- 'Insurance underwriting: underwriters continuously assessing a client''s cyber exposure from a live model of its environment'
- 'Procurement: buyers validating supplier payment requests against contract terms and vendor risk before approval'
tags:
- startup
- startup/sensing-and-monitoring
---
# Verdict Machine

> AI cybersecurity for financial institutions' digital assets

**Interaction pattern:** The system builds a live model of an institution's wallets and on-chain activity, then checks each proposed transaction against the institution's policies before it runs and produces risk assessments and tailored security controls.

**Technology mix:** An AI-built model of the institution's on-chain footprint feeds pre-execution policy checks, risk scoring and wallet screening; the hard part is accurate, low-latency transaction evaluation with few false positives on a real signing path.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | LLM, knowledge graph, time-series ML |
| Data | public or web data: Per-institution maps of wallets, counterparties, contracts and transaction behaviour, plus the policies and verdicts applied to each transaction, which together form a proprietary risk baseline. |
| Function / customer | legal & compliance / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Integration into transaction-signing flows at banks and custodians, the trust of regulated buyers, and accumulated per-institution risk baselines and labelled on-chain threat data. |

**Could transfer to**
- Payments and treasury: corporate finance teams screening outgoing wire and ACH payments against internal policy before release
- Cloud infrastructure: platform teams checking proposed infrastructure or IAM changes against security policy before deployment
- Insurance underwriting: underwriters continuously assessing a client's cyber exposure from a live model of its environment
- Procurement: buyers validating supplier payment requests against contract terms and vendor risk before approval

Source: [https://verdictmachine.com](https://verdictmachine.com) · [YC profile](https://www.ycombinator.com/companies/verdict-machine) · back to [[startup-matrix]]

## My notes

