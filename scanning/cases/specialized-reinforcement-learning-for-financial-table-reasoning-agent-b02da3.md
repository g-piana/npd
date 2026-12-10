---
title: Specialized Reinforcement Learning for Financial Table-Reasoning Agents
company: snorkel
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=TyPpSRXGhbc
archetype: search, retrieval & QA
architecture: fine-tuned or small model
ai_tooling: false
modalities:
- text
- tabular
- documents/PDF
deployment: pilot
sme_score: 2
buyer: head of financial analytics / quantitative research at a financial institution
techniques:
- GRPO reinforcement learning
- binary correctness reward
- ReAct tool-use agent
- synthetic QA generation with expert validation
- simulated tool environment
- held-out company-level splits
transfer_targets:
- Insurance claims analysts querying policy and claims tables
- Healthcare operations teams answering questions over structured billing data
- Accounting firms reconciling and querying client ledgers
tags:
- case
- case/search-retrieval-and-qa
---
# Specialized Reinforcement Learning for Financial Table-Reasoning Agents

**Problem shape:** Turn a natural-language question and a set of extracted tables into a single verifiable numeric or text answer by querying the tables with tools under a small-model cost budget.

| | |
|---|---|
| Output / decision | A single final answer to a financial question over 10-K-derived tables, checked against a reference answer, produced through a ReAct-style tool-calling trajectory. |
| Built as | fine-tuned or small model |
| Buyer | head of financial analytics / quantitative research at a financial institution |
| Binding constraint | Large general models are unreliable at schema-aware tool use on domain data. Expert-validated training data is scarce, and the work needs to run cheaply on a small model. |
| Deployment | pilot |
| Value metric | Nearly 60% pass@1 on a 290-example held-out benchmark, more than double the base 4B model and above the reported 51% of a 235B variant. Training cost was under $500. |
| SME transferability | 2/5: The approach is a good fit for narrow table-QA tasks, but it needs an RL training pipeline, curated expert-validated data and a simulated environment, so an SME can't buy it off the shelf and the evidence is benchmark-only. |

**Could transfer to**
- Insurance claims analysts querying policy and claims tables
- Healthcare operations teams answering questions over structured billing data
- Accounting firms reconciling and querying client ledgers

**Techniques:** GRPO reinforcement learning, binary correctness reward, ReAct tool-use agent, synthetic QA generation with expert validation, simulated tool environment, held-out company-level splits

Source: [snorkel](https://www.youtube.com/watch?v=TyPpSRXGhbc) · back to [[case-matrix]]

## My notes

