---
title: Multilingual Search Quality Evaluation with an LLM-as-a-Judge
company: zalando
industry: E-commerce
year: 2026
source: zenml
url: https://engineering.zalando.com/posts/2026/03/search-quality-assurance-with-llm-judge.html
archetype: classification & triage
modalities:
- text
- images
- tabular
deployment: production limited
sme_score: 4
buyer: search product owner / head of search quality
techniques:
- LLM-as-a-judge (GPT-4o multimodal)
- NER-attribute query grouping for test-set design
- LLM query translation with NER tag comparison
- Airflow orchestration on Kubernetes
- result and model-call caching
transfer_targets:
- Online marketplaces and retailers launching in new countries
- SaaS knowledge-base or help-center search teams
- Job boards and real-estate or travel listing portals
tags:
- case
- case/classification-and-triage
---
# Multilingual Search Quality Evaluation with an LLM-as-a-Judge

**Problem shape:** Turn a sample of representative user search phrases plus the results a not-yet-launched search system returns for them into relevance scores and root-cause diagnostics, under the constraint that no local usage data or human reviewers are available at scale.

| | |
|---|---|
| Output / decision | Per-result 0-4 relevance scores for each test query, aggregated into per-market reports that flag likely causes of poor search (unrecognized terms, lemmatization problems, discoverability gaps) before launch. |
| Buyer | search product owner / head of search quality |
| Binding constraint | No local query or engagement data in new markets before launch, and manual expert review was labor-intensive and not repeatable; the LLM judge is not validated against humans in the text. |
| Deployment | production limited |
| Value metric | 1,500 search segments evaluated per market across 3 markets; full run takes about 3-5 hours and costs around $250 (per Zalando). |
| SME transferability | 4/5: Any business with an on-site product or content search entering a new language or market could use a hosted LLM judge to score results from sampled queries, though the NER-based test-set generation and Airflow/Kubernetes stack are tailored to a large retailer and judge accuracy is unvalidated. |

**Could transfer to**
- Online marketplaces and retailers launching in new countries
- SaaS knowledge-base or help-center search teams
- Job boards and real-estate or travel listing portals

**Techniques:** LLM-as-a-judge (GPT-4o multimodal), NER-attribute query grouping for test-set design, LLM query translation with NER tag comparison, Airflow orchestration on Kubernetes, result and model-call caching

Source: [zalando](https://engineering.zalando.com/posts/2026/03/search-quality-assurance-with-llm-judge.html) · back to [[case-matrix]]

## My notes

