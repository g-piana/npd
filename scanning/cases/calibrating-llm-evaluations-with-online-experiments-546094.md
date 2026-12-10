---
title: Calibrating LLM Evaluations with Online Experiments
company: spotify
industry: Media & Entertainment
year: 2026
source: zenml
url: https://engineering.atspotify.com/2026/5/better-experiments-with-llm-evals-a-funnel-not-a-fork/
archetype: other
modalities:
- text
- tabular
- web/app interactions
deployment: unclear
sme_score: 3
buyer: head of experimentation / product analytics lead
techniques:
- LLM-as-judge
- rubric-based evaluation
- A/B testing
- guardrail metrics
- judge-vs-experiment calibration
transfer_targets:
- e-commerce teams testing LLM-generated product descriptions or search
- SaaS product managers shipping AI assistant features
- marketing leads testing LLM-generated email or ad copy
tags:
- case
- case/other
---
# Calibrating LLM Evaluations with Online Experiments

**Problem shape:** Turn automated quality scores on candidate outputs and live controlled-experiment results into a ship/no-ship decision under limited experiment capacity and unreliable proxy scores.

| | |
|---|---|
| Output / decision | Decisions on which candidate AI-driven product changes to advance to online A/B tests and which to ship, plus calibration feedback on whether LLM judge rubrics track real user and business outcomes. |
| Buyer | head of experimentation / product analytics lead |
| Binding constraint | Offline LLM judge scores are only proxies for user outcomes, and A/B test capacity is scarce, so judges must be calibrated against experiment results and guardrail metrics. |
| Deployment | unclear |
| Value metric | not stated |
| SME transferability | 3/5: The funnel of cheap LLM judging followed by a controlled test and judge calibration is generic and easy to adopt, but it needs enough traffic for A/B tests and the source describes a practice, not a packaged deployed system. |

**Could transfer to**
- e-commerce teams testing LLM-generated product descriptions or search
- SaaS product managers shipping AI assistant features
- marketing leads testing LLM-generated email or ad copy

**Techniques:** LLM-as-judge, rubric-based evaluation, A/B testing, guardrail metrics, judge-vs-experiment calibration

Source: [spotify](https://engineering.atspotify.com/2026/5/better-experiments-with-llm-evals-a-funnel-not-a-fork/) · back to [[case-matrix]]

## My notes

