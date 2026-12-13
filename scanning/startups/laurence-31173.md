---
name: Laurence
batch: Winter 2026
year: 2026
status: Active
team_size: 12
website: https://laurence.com
yc_url: https://www.ycombinator.com/companies/laurence
pattern_family: autonomous agent doing a job
technologies:
- LLM
- optimisation / operations research
- recommender / ranking
- time-series ML
function: marketing
customer: small & mid businesses
data_source: existing business data
novelty: 3
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Food delivery and restaurant marketplaces: operators optimising promotion spend and ad placement by per-order profit'
- 'App developers: user-acquisition managers bidding on installs by predicted lifetime value'
- 'Travel and hotel marketing: revenue managers setting paid-search bids by booking margin'
- 'Retail media for brick-and-mortar chains: category managers allocating sponsored placement budgets by incremental profit'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Laurence

> The frontier operating system for marketers

**Interaction pattern:** An autonomous system connects to a seller's ad accounts and sales data, estimates the expected profit of each click, and continuously adjusts bids and keywords across advertising channels without manual rule-tweaking.

**Technology mix:** Statistical models estimate expected profit per click from margin, conversion rate, CPC, organic-rank lift and LTV, then an optimiser sets bids; the hard part is noisy, delayed attribution and organic-vs-paid causal modelling, not the LLM layer (which is only implied by the 'operating system' framing).

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, optimisation / operations research, recommender / ranking, time-series ML |
| Data | existing business data: Cross-channel ad performance joined with product margins, conversion rates, organic rank and sales data, giving a unit-economics view of each keyword and product across many sellers. |
| Function / customer | marketing / small & mid businesses |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Proprietary cross-seller performance data and tuned statistical models, plus deep integrations with ad platform APIs (Amazon Ads, DSP, Meta), which are hard to replicate quickly. |

**Could transfer to**
- Food delivery and restaurant marketplaces: operators optimising promotion spend and ad placement by per-order profit
- App developers: user-acquisition managers bidding on installs by predicted lifetime value
- Travel and hotel marketing: revenue managers setting paid-search bids by booking margin
- Retail media for brick-and-mortar chains: category managers allocating sponsored placement budgets by incremental profit

Source: [https://laurence.com](https://laurence.com) · [YC profile](https://www.ycombinator.com/companies/laurence) · back to [[startup-matrix]]

## My notes

