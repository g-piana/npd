---
title: Benchmarking Long-Horizon Legal AI Agents
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/legal-agent-benchmark-initial-results
archetype: generation & drafting
modalities:
- documents/PDF
- text
- code
deployment: pilot
sme_score: 3
buyer: Head of legal innovation / law firm practice technology lead
techniques:
- expert-curated rubric evaluation
- LLM-as-judge with multiple graders
- agent harness with fixed six-action space
- action trace analysis
- multi-model comparison
- cost and latency benchmarking
transfer_targets:
- Accounting and audit firms
- Insurance claims and underwriting teams
- Compliance and regulatory affairs consultancies
tags:
- case
- case/generation-and-drafting
---
# Benchmarking Long-Horizon Legal AI Agents

**Problem shape:** Turn a pile of case files and an instruction into a complete, rubric-compliant work product, and measure whether AI agents can do this under strict all-criteria-pass grading plus cost and time budgets.

| | |
|---|---|
| Output / decision | A benchmark score (all-pass rate against expert rubrics) plus action-trace, cost and latency comparisons across models, used to guide agent design and model choice for legal deliverables. |
| Buyer | Head of legal innovation / law firm practice technology lead |
| Binding constraint | Accuracy and completeness under a strict all-criteria-pass standard in a high-stakes domain, with long-horizon multi-step work, high per-task cost (~$50.90) and latency (~22 minutes), and expert-authored rubrics that are costly to build. |
| Deployment | pilot |
| Value metric | Top model reached a 7.1% all-pass rate; the best configuration cost about $50.90 and took roughly 22 minutes per task. |
| SME transferability | 3/5: The benchmark-and-rubric evaluation pattern for long-horizon document-heavy agent work is reusable by smaller firms, but the benchmark itself is an evaluation program that needs expert-written rubrics and frontier-model budgets, and it is not a deployed product. |

**Could transfer to**
- Accounting and audit firms
- Insurance claims and underwriting teams
- Compliance and regulatory affairs consultancies

**Techniques:** expert-curated rubric evaluation, LLM-as-judge with multiple graders, agent harness with fixed six-action space, action trace analysis, multi-model comparison, cost and latency benchmarking

Source: [harvey](https://www.harvey.ai/blog/legal-agent-benchmark-initial-results) · back to [[case-matrix]]

## My notes

