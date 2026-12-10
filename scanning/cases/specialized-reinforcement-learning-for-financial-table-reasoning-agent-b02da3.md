---
title: Specialized Reinforcement Learning for Financial Table-Reasoning Agents
company: snorkel
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=TyPpSRXGhbc
archetype: agentic workflow automation
modalities:
- text
- tabular
- documents/PDF
deployment: pilot
sme_score: 3
buyer: head of financial data or analytics engineering at a financial institution
techniques:
- GRPO reinforcement learning with binary correctness reward
- synthetic QA generation with LLM-extracted tables
- three-layer data verification (programmatic, LLM review, expert review)
- ReAct tool-use agent
- simulated tool environment
- small-model specialization (Qwen 3 4B)
transfer_targets:
- insurance claims and policy data querying
- logistics and supply-chain analytics over ERP tables
- healthcare billing and revenue-cycle data lookup
tags:
- case
- case/agentic-workflow-automation
---
# Specialized Reinforcement Learning for Financial Table-Reasoning Agents

**Problem shape:** Turn natural-language questions about a collection of structured tables into a single verifiable answer by planning and calling query tools, under tight accuracy needs and a small-model cost budget.

| | |
|---|---|
| Output / decision | A single checkable final answer to a financial question, produced by an agent that queries extracted 10-K tables via tool calls in a ReAct-style loop. |
| Buyer | head of financial data or analytics engineering at a financial institution |
| Binding constraint | Reliable tool use against domain schemas and the need for expert-validated training data. Large general models are costly and unreliable on narrow workflows, and ground-truth labels for financial reasoning are scarce. |
| Deployment | pilot |
| Value metric | Qwen 3 4B reached nearly 60% pass@1 on a 290-example held-out benchmark, more than double the base model and above the reported 51% of a 235B variant. Training cost was under $500. |
| SME transferability | 3/5: The recipe of curated domain data, a simulated tool environment, and RL on a small model is reusable for narrow workflows, but it needs RL infrastructure, expert-validated data, and ML skills that most SMEs lack, and the results are benchmark-only. |

**Could transfer to**
- insurance claims and policy data querying
- logistics and supply-chain analytics over ERP tables
- healthcare billing and revenue-cycle data lookup

**Techniques:** GRPO reinforcement learning with binary correctness reward, synthetic QA generation with LLM-extracted tables, three-layer data verification (programmatic, LLM review, expert review), ReAct tool-use agent, simulated tool environment, small-model specialization (Qwen 3 4B)

Source: [snorkel](https://www.youtube.com/watch?v=TyPpSRXGhbc) · back to [[case-matrix]]

## My notes

