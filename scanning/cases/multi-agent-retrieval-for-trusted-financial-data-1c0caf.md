---
title: Multi-Agent Retrieval for Trusted Financial Data
company: kensho
industry: Finance
year: 2026
source: zenml
url: https://blog.langchain.com/customers-kensho/
archetype: search, retrieval & QA
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- tabular
- documents/PDF
deployment: production limited
sme_score: 2
buyer: Head of data products / financial analyst platform owner
techniques:
- LangGraph multi-agent router
- query decomposition
- domain-specific data retrieval agents
- custom agent communication protocol
- map-reduce style aggregation
- multi-stage evals of routing and retrieval
- end-to-end tracing
transfer_targets:
- 'Healthcare: querying across clinical, billing and claims systems'
- 'Insurance: unified access to policy, claims and underwriting data'
- 'Manufacturing: asking questions across ERP, quality and maintenance systems'
tags:
- case
- case/search-retrieval-and-qa
---
# Multi-Agent Retrieval for Trusted Financial Data

**Problem shape:** Turn plain-language questions about many separately owned, structured and unstructured datasets into cited, aggregated answers under a requirement that every figure is traceable to a verified source.

| | |
|---|---|
| Output / decision | Citation-backed natural-language answers and structured data responses assembled from several specialized data retrieval agents, with a router that decomposes the query and aggregates the results. |
| Built as | agent / multi-agent |
| Buyer | Head of data products / financial analyst platform owner |
| Binding constraint | Fragmented, highly structured proprietary datasets owned by different teams, with a high-trust requirement for verified sources and traceability, which makes routing and aggregation errors costly. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of a router plus per-dataset agents is reusable, but it needs several proprietary datasets, in-house engineering teams and custom protocol work, so an SME could not buy it off the shelf; the source also reports no quantitative results or scale. |

**Could transfer to**
- Healthcare: querying across clinical, billing and claims systems
- Insurance: unified access to policy, claims and underwriting data
- Manufacturing: asking questions across ERP, quality and maintenance systems

**Techniques:** LangGraph multi-agent router, query decomposition, domain-specific data retrieval agents, custom agent communication protocol, map-reduce style aggregation, multi-stage evals of routing and retrieval, end-to-end tracing

Source: [kensho](https://blog.langchain.com/customers-kensho/) · back to [[case-matrix]]

## My notes

