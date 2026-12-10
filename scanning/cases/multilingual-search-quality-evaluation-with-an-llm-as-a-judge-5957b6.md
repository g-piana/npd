---
title: Multilingual Search Quality Evaluation with an LLM-as-a-Judge
company: zalando
industry: E-commerce
year: 2026
source: zenml
url: https://engineering.zalando.com/posts/2026/03/search-quality-assurance-with-llm-judge.html
archetype: anomaly & inspection
architecture: single LLM call
ai_tooling: false
modalities:
- text
- images
- tabular
deployment: production limited
sme_score: 3
buyer: search quality / e-commerce product manager
techniques:
- LLM-as-a-judge
- multimodal relevance scoring (text + images)
- NER-based query intent grouping
- LLM query translation
- Airflow orchestration on Kubernetes
- caching
transfer_targets:
- Marketplace and retail catalog search teams entering new countries
- Travel and hotel booking platforms localizing search
- Enterprise or intranet search and documentation teams
tags:
- case
- case/anomaly-and-inspection
---
# Multilingual Search Quality Evaluation with an LLM-as-a-Judge

**Problem shape:** Turn a sample of real search queries from similar markets, translated as needed, into relevance scores and root-cause diagnostics for a search engine, under a lack of local user data and human review capacity.

| | |
|---|---|
| Output / decision | Per-result 0-4 relevance scores aggregated by market and intent segment, with reports flagging unrecognized terms, lemmatization problems and discoverability gaps before launch. |
| Built as | single LLM call |
| Buyer | search quality / e-commerce product manager |
| Binding constraint | No local query or engagement data in new markets, manual expert review does not scale, and the judge's scores lack detailed validation against humans. |
| Deployment | production limited |
| Value metric | Full run takes about 3-5 hours and costs about $250, covering 1,500 search segments per market across three markets. |
| SME transferability | 3/5: Using an LLM to judge search relevance from product text and images is reusable for any online shop with a catalog and a search box, but it needs search API integration, a test-set design and technical setup, and the judge is not validated against humans. |

**Could transfer to**
- Marketplace and retail catalog search teams entering new countries
- Travel and hotel booking platforms localizing search
- Enterprise or intranet search and documentation teams

**Techniques:** LLM-as-a-judge, multimodal relevance scoring (text + images), NER-based query intent grouping, LLM query translation, Airflow orchestration on Kubernetes, caching

Source: [zalando](https://engineering.zalando.com/posts/2026/03/search-quality-assurance-with-llm-judge.html) · back to [[case-matrix]]

## My notes

