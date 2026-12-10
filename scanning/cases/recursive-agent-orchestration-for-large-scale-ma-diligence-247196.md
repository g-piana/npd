---
title: Recursive Agent Orchestration for Large-Scale M&A Diligence
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence
archetype: agentic workflow automation
modalities:
- documents/PDF
- text
- code
deployment: pilot
sme_score: 2
buyer: M&A partner / transactional law firm deal team lead
techniques:
- recursive language model harness with Python REPL
- root/sub-agent parallel delegation
- reinforcement-learning post-training of root model (Qwen3.5-122B-A10B)
- rubric-based LLM-judge evaluation
- synthetic benchmark (LAB Diligence)
transfer_targets:
- Financial auditors reviewing large evidence sets
- Procurement or contract compliance teams reviewing supplier contract portfolios
- Real estate or commercial lease due diligence teams
tags:
- case
- case/agentic-workflow-automation
---
# Recursive Agent Orchestration for Large-Scale M&A Diligence

**Problem shape:** Turn a corpus far too large for one model context (thousands of documents) into a complete, cited review memo under requirements for exhaustive coverage and expert-level accuracy.

| | |
|---|---|
| Output / decision | A cited M&A diligence memo with findings, missing-evidence flags, quantified exposure and recommended next steps, assembled from parallel sub-agent reviews of a data room. |
| Buyer | M&A partner / transactional law firm deal team lead |
| Binding constraint | Corpus (up to 5,000 documents, 80M tokens) far exceeds any context window, and standard tool-loop agents read only 0.1-1% of it, so coverage and coordination (not raw model capability) limit accuracy; generation cost and latency are also substantial. |
| Deployment | pilot |
| Value metric | Mean rubric-criteria pass rate across seven models rose from 23.3% to 62.4% with the RLM harness; RL post-trained Qwen3.5-122B-A10B root improved held-out performance from 29.9% to 63.0%. |
| SME transferability | 2/5: The pattern of delegating bounded review slices to sub-agents is reusable, but it relies on expensive large-scale orchestration, RL post-training and expert rubrics, and the results are research-stage on synthetic data, so SMEs would need a packaged, narrower product. |

**Could transfer to**
- Financial auditors reviewing large evidence sets
- Procurement or contract compliance teams reviewing supplier contract portfolios
- Real estate or commercial lease due diligence teams

**Techniques:** recursive language model harness with Python REPL, root/sub-agent parallel delegation, reinforcement-learning post-training of root model (Qwen3.5-122B-A10B), rubric-based LLM-judge evaluation, synthetic benchmark (LAB Diligence)

Source: [harvey](https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence) · back to [[case-matrix]]

## My notes

