---
name: Tarifflo Inc.
batch: Summer 2026
year: 2026
status: Active
team_size: 5
website: https://www.tarifflo.com
yc_url: https://www.ycombinator.com/companies/tarifflo-inc
pattern_family: autonomous agent doing a job
technologies:
- LLM
- knowledge graph
function: legal & compliance
customer: mixed
data_source: existing business data
novelty: 2
assistant_risk: 3
solo_feasibility: 2
transfer_targets:
- 'Export compliance: exporters prepare and file export declarations and licence checks from shipping documents'
- 'VAT and indirect tax: finance teams draft and file cross-border tax returns from invoices, then audit past filings for refunds'
- 'Insurance claims: adjusters turn submitted documents into filed claims with rule-based coverage checks and approval'
- 'Public procurement: bid teams assemble compliant submissions from source documents and file through government portals'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Tarifflo Inc.

> API-first ABI customs software for brokers, importers and AI agents

**Interaction pattern:** A user or their AI agent sends shipping documents through an API or chat connector, the system drafts a complete customs entry with product classifications and duty calculations, the user reviews and approves it, and the system files it with the government and tracks it until final settlement.

**Technology mix:** LLMs extract data from documents and classify products into tariff codes, grounded in a maintained tariff-rule database and wired to government filing systems; the hard part is accurate classification and duty logic plus certified filing integration, not the AI itself.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, knowledge graph |
| Data | existing business data: Commercial invoices, entry records, classification decisions, duty-paid histories and liquidation outcomes across many importers, which can improve classification accuracy and expose overpayment patterns. |
| Function / customer | legal & compliance / mixed |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 2/5 |
| Moat | Certified electronic filing connection to US customs, a continuously maintained tariff and duty-program database, and filer-of-record trust and liability are hard to copy quickly, though the AI layer is commodity. |

**Could transfer to**
- Export compliance: exporters prepare and file export declarations and licence checks from shipping documents
- VAT and indirect tax: finance teams draft and file cross-border tax returns from invoices, then audit past filings for refunds
- Insurance claims: adjusters turn submitted documents into filed claims with rule-based coverage checks and approval
- Public procurement: bid teams assemble compliant submissions from source documents and file through government portals

Source: [https://www.tarifflo.com](https://www.tarifflo.com) · [YC profile](https://www.ycombinator.com/companies/tarifflo-inc) · back to [[startup-matrix]]

## My notes

