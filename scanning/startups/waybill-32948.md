---
name: Waybill
batch: Summer 2026
year: 2026
status: Active
team_size: 3
website: https://www.waybill.to/
yc_url: https://www.ycombinator.com/companies/waybill
pattern_family: autonomous agent doing a job
technologies:
- LLM
- knowledge graph
- optimisation / operations research
function: supply chain & logistics
customer: small & mid businesses
data_source: existing business data
novelty: 2
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Clinical and research labs: lab managers ordering reagents and consumables, getting quotes, approvals and tracking stock'
- 'Construction and trades: site managers sourcing materials and equipment, with approvals and delivery tracking'
- 'Restaurants and hospitality groups: operators reordering supplies across vendors and reconciling inventory'
- 'Repair and maintenance (MRO) teams: planners buying spare parts for facilities and fleets with auto-reorder from stock levels'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Waybill

> Agentic procurement & inventory for deep tech teams.

**Interaction pattern:** A user sends a part number, spec or bill of materials and an AI agent handles the buying process end to end: it finds suppliers, collects quotes, asks for approval, pays, arranges shipping and customs, and keeps the stock count up to date.

**Technology mix:** LLM agents orchestrate email/web/API interactions with distributors, carriers and payment rails, while part-spec matching and quote comparison add some structure; the hard part is reliable execution across messy suppliers, freight and customs with real money at stake, not the AI itself.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, knowledge graph, optimisation / operations research |
| Data | existing business data: Cross-customer supplier quotes, lead times, pricing, part-equivalence mappings, shipment and customs histories, and live inventory levels for hardware and deep tech teams. |
| Function / customer | supply chain & logistics / small & mid businesses |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | Accumulated supplier relationships, negotiated rates, payment and freight/customs operations, and a cross-customer part and price database; the software layer alone is easy to copy. |

**Could transfer to**
- Clinical and research labs: lab managers ordering reagents and consumables, getting quotes, approvals and tracking stock
- Construction and trades: site managers sourcing materials and equipment, with approvals and delivery tracking
- Restaurants and hospitality groups: operators reordering supplies across vendors and reconciling inventory
- Repair and maintenance (MRO) teams: planners buying spare parts for facilities and fleets with auto-reorder from stock levels

Source: [https://www.waybill.to/](https://www.waybill.to/) · [YC profile](https://www.ycombinator.com/companies/waybill) · back to [[startup-matrix]]

## My notes

