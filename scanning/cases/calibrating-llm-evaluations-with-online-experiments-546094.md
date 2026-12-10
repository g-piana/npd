---
title: Calibrating LLM Evaluations with Online Experiments
company: spotify
industry: Media & Entertainment
year: 2026
source: zenml
url: https://engineering.atspotify.com/2026/5/better-experiments-with-llm-evals-a-funnel-not-a-fork/
archetype: other
architecture: other
ai_tooling: true
modalities:
- text
- tabular
deployment: unclear
sme_score: 2
buyer: Head of experimentation / AI product engineering lead
techniques:
- LLM-as-judge
- A/B testing
- offline evaluation funnel
- judge-vs-experiment calibration
- guardrail metrics
transfer_targets:
- E-commerce teams testing AI product recommendations
- SaaS companies shipping LLM support features
- Online marketplaces ranking and search teams
tags:
- case
- case/other
---
# Calibrating LLM Evaluations with Online Experiments

**Problem shape:** Turn cheap automated quality scores from candidate outputs into a trustworthy ship/no-ship decision by checking them against real-user experiment outcomes under limited experiment capacity.

| | |
|---|---|
| Output / decision | Judge scores used to screen candidate AI changes before A/B tests, plus calibration feedback that shows where the judge's scores diverge from user and business outcomes, guiding rubric refinements and ship/rollback decisions. |
| Built as | other |
| Buyer | Head of experimentation / AI product engineering lead |
| Binding constraint | Offline LLM-judge scores are only proxies for user outcomes, and A/B test capacity is scarce, so judges need ongoing calibration against experiment results and guardrail metrics. |
| Deployment | unclear |
| Value metric | not stated |
| SME transferability | 2/5: The method presupposes enough traffic for A/B tests and an in-house AI team building LLM features, so it fits large tech organisations rather than typical SMEs; the article also describes a practice rather than a measured system. |

**Could transfer to**
- E-commerce teams testing AI product recommendations
- SaaS companies shipping LLM support features
- Online marketplaces ranking and search teams

**Techniques:** LLM-as-judge, A/B testing, offline evaluation funnel, judge-vs-experiment calibration, guardrail metrics

Source: [spotify](https://engineering.atspotify.com/2026/5/better-experiments-with-llm-evals-a-funnel-not-a-fork/) · back to [[case-matrix]]

## My notes

