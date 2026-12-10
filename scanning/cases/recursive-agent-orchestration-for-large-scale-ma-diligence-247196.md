---
title: Recursive Agent Orchestration for Large-Scale M&A Diligence
company: harvey
industry: Legal
year: 2026
source: zenml
url: https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: false
modalities:
- documents/PDF
- text
deployment: pilot
sme_score: 2
buyer: M&A partner / deal team lawyer
techniques:
- recursive language model harness
- Python REPL orchestration
- parallel sub-agent delegation
- reinforcement-learning post-training of root model
- rubric-based LLM-judge evals
transfer_targets:
- Commercial real estate due diligence over lease and title files
- Compliance audits and regulatory evidence review
- Insurance underwriting or claims file review
tags:
- case
- case/multi-step-back-office-automation
---
# Recursive Agent Orchestration for Large-Scale M&A Diligence

**Problem shape:** Turn a corpus of thousands of documents too large for one model context into a complete, cited review memo under coverage, accuracy, cost and latency limits.

| | |
|---|---|
| Output / decision | A cited M&A diligence memo with findings, quantified exposure, missing-evidence flags and recommended next steps. |
| Built as | agent / multi-agent |
| Buyer | M&A partner / deal team lawyer |
| Binding constraint | Corpus (up to 80M tokens) far exceeds context windows, so the system needs near-complete coverage with accurate citations while keeping generation cost and latency acceptable; evaluation relies on synthetic data and an LLM judge. |
| Deployment | pilot |
| Value metric | Mean rubric-criteria pass rate rose from 23.3% to 62.4% across seven models; RL post-trained Qwen3.5-122B-A10B root rose from 29.9% to 63.0% on held-out tasks (synthetic benchmark). |
| SME transferability | 2/5: The shape (exhaustive review of a large document set into a cited report) is widely needed, but this build is research-stage and costly, and it needs a technical team, custom harness and expert rubrics, so it does not fit a self-serve SME product. |

**Could transfer to**
- Commercial real estate due diligence over lease and title files
- Compliance audits and regulatory evidence review
- Insurance underwriting or claims file review

**Techniques:** recursive language model harness, Python REPL orchestration, parallel sub-agent delegation, reinforcement-learning post-training of root model, rubric-based LLM-judge evals

Source: [harvey](https://www.harvey.ai/blog/post-training-rlm-agents-for-m-and-a-diligence) · back to [[case-matrix]]

## My notes

