---
name: Operon
batch: Winter 2027
year: 2027
status: Active
team_size: 0
website: https://operonsolutions.com/en
yc_url: https://www.ycombinator.com/companies/operon
pattern_family: data capture to insight
technologies:
- LLM
- computer vision
- knowledge graph
function: manufacturing & field operations
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Building and construction: facility managers turn MEP drawings and as-builts into a queryable building model for maintenance and retrofits'
- 'Electrical utilities: grid engineers digitise single-line diagrams and substation schematics for outage planning and compliance checks'
- 'Shipbuilding and maritime: surveyors extract piping and system diagrams from vessel documentation for class compliance and refit planning'
- 'Semiconductor fabs: tool and gas-line engineers convert legacy schematics into a queryable model for change management and safety review'
tags:
- startup
- startup/data-capture-to-insight
---
# Operon

> Agentic data layer for manufacturing & process industries.

**Interaction pattern:** Engineers upload scanned plant drawings and documents, the AI converts them into one structured model of the facility, and they ask questions or set up automated workflows over it in plain language.

**Technology mix:** Computer vision and document parsing extract symbols, lines and tags from P&IDs and scans into a knowledge-graph-like facility model, with an LLM layer for querying and agent workflows; the hard part is accurate diagram-to-graph extraction.

| | |
|---|---|
| Pattern family | data capture to insight |
| Technologies | LLM, computer vision, knowledge graph |
| Data | existing business data: A structured, connected model of plant equipment, piping and instrumentation built from legacy engineering drawings and datasheets, which is typically locked in unstructured files. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | Accuracy of diagram parsing on messy legacy drawings, plus the resulting facility models embedded in customers' safety and compliance workflows. |

**Could transfer to**
- Building and construction: facility managers turn MEP drawings and as-builts into a queryable building model for maintenance and retrofits
- Electrical utilities: grid engineers digitise single-line diagrams and substation schematics for outage planning and compliance checks
- Shipbuilding and maritime: surveyors extract piping and system diagrams from vessel documentation for class compliance and refit planning
- Semiconductor fabs: tool and gas-line engineers convert legacy schematics into a queryable model for change management and safety review

Source: [https://operonsolutions.com/en](https://operonsolutions.com/en) · [YC profile](https://www.ycombinator.com/companies/operon) · back to [[startup-matrix]]

## My notes

