---
title: Benchmarking Long-Horizon Legal AI Agents
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/legal-agent-benchmark-initial-results
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: true
modalities:
- documents/PDF
- text
- tabular
deployment: pilot
sme_score: 2
buyer: legal AI / engineering lead evaluating agent models (and law firm innovation head)
techniques:
- expert-curated rubric evals
- all-pass scoring
- LLM grading across model families
- agent action-trace analysis
- fixed six-action agent harness
- multi-model comparison
transfer_targets:
- Accounting and audit firms evaluating AI-drafted work papers
- Insurance underwriting and claims teams validating AI-drafted reports
- Consulting and compliance teams benchmarking AI research memos
tags:
- case
- case/generation-and-drafting
---
# Benchmarking Long-Horizon Legal AI Agents

**Problem shape:** Turn a set of case documents and a task instruction into a complete, rubric-compliant work product under strict all-criteria-pass grading plus cost and latency budgets.

| | |
|---|---|
| Output / decision | Benchmark scores (all-pass rate, cost, latency, action traces) comparing frontier model agents on complex legal deliverables, to guide agent design and model selection. |
| Built as | agent / multi-agent |
| Buyer | legal AI / engineering lead evaluating agent models (and law firm innovation head) |
| Binding constraint | Accuracy on high-stakes tasks: every expert rubric criterion must pass, while cost (~$50.90) and latency (~22 min per task) stay acceptable. |
| Deployment | pilot |
| Value metric | Best model reached a 7.1% all-pass rate on the holdout; top configuration cost about $50.90 and took roughly 22 minutes per task. |
| SME transferability | 2/5: This is an evaluation benchmark for frontier agents, which suits AI teams with expert-authored rubrics rather than an SME product, although the rubric-based eval approach could be reused for other professional document work. |

**Could transfer to**
- Accounting and audit firms evaluating AI-drafted work papers
- Insurance underwriting and claims teams validating AI-drafted reports
- Consulting and compliance teams benchmarking AI research memos

**Techniques:** expert-curated rubric evals, all-pass scoring, LLM grading across model families, agent action-trace analysis, fixed six-action agent harness, multi-model comparison

Source: [harvey](https://www.harvey.ai/blog/legal-agent-benchmark-initial-results) · back to [[case-matrix]]

## My notes

