---
name: Palisade
batch: Summer 2026
year: 2026
status: Active
team_size: 1
website: https://palisade.run
yc_url: https://www.ycombinator.com/companies/palisade
pattern_family: autonomous agent doing a job
technologies:
- LLM
- recommender / ranking
function: sales
customer: small & mid businesses
data_source: existing business data
novelty: 2
assistant_risk: 3
solo_feasibility: 4
transfer_targets:
- 'Used car dealerships: buyers get a persistent agent that remembers budget, trade-in and test-drive preferences across visits'
- 'B2B industrial parts distributors: procurement staff work with an agent that remembers past orders and compatible specs'
- 'Real estate listing portals: house hunters get an agent tracking evolving criteria and viewings'
- 'Secondhand electronics resale: shoppers get an agent that matches condition grades and prices to their needs'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Palisade

> AI-native sales agents that run marketplaces

**Interaction pattern:** A visitor to an online marketplace is paired with a personal AI sales agent that chats with them, remembers their past preferences and purchases, and guides them toward items to buy.

**Technology mix:** An LLM conversational agent with per-customer persistent memory sits on top of the marketplace catalogue and ranking; the hard part is grounding recommendations in messy, inventory-specific data (unique cards, vintage items, rental availability) and making memory useful rather than creepy.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, recommender / ranking |
| Data | existing business data: Per-visitor conversation histories, stated preferences and purchase intent signals linked to marketplace inventory and transactions, which could build a preference graph that the marketplace's plain browse/search data lacks. |
| Function / customer | sales / small & mid businesses |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 4/5 |
| Moat | Little beyond integrations with each marketplace's catalogue and checkout plus accumulated per-customer memory and conversion data; the underlying LLM-agent pattern is easily reproduced. |

**Could transfer to**
- Used car dealerships: buyers get a persistent agent that remembers budget, trade-in and test-drive preferences across visits
- B2B industrial parts distributors: procurement staff work with an agent that remembers past orders and compatible specs
- Real estate listing portals: house hunters get an agent tracking evolving criteria and viewings
- Secondhand electronics resale: shoppers get an agent that matches condition grades and prices to their needs

Source: [https://palisade.run](https://palisade.run) · [YC profile](https://www.ycombinator.com/companies/palisade) · back to [[startup-matrix]]

## My notes

