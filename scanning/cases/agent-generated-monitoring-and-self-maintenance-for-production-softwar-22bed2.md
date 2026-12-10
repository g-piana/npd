---
title: Agent-Generated Monitoring and Self-Maintenance for Production Software
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://labs.ramp.com/research/ramp-sheets-self-maintaining/
archetype: agentic workflow automation
modalities:
- code
- time-series/sensor
- text
- web/app interactions
deployment: production limited
sme_score: 3
buyer: VP of Engineering / head of platform reliability
techniques:
- background coding agent in sandbox
- LLM monitor generation from code diffs
- webhook-triggered alert triage
- failure reproduction before fix
- monitor description as shared state
- human-reviewed pull requests
transfer_targets:
- SaaS startups with small engineering teams
- Managed IT / DevOps service providers
- E-commerce platform operators
tags:
- case
- case/agentic-workflow-automation
---
# Agent-Generated Monitoring and Self-Maintenance for Production Software

**Problem shape:** Turn each merged code change into targeted health checks, then turn the alerts those checks raise into reproduced, reviewable fixes or pruned checks, with a human approving every change.

| | |
|---|---|
| Output / decision | Generated Datadog monitors for each merged change, plus triage decisions on alerts (real bug or noise). For confirmed bugs, a pull request containing a reproduction test and a proposed fix, with a Slack notification. Noisy monitors are tuned or deleted. |
| Buyer | VP of Engineering / head of platform reliability |
| Binding constraint | A broad codebase and observability surface gives an agent no focus, and auto-generated monitors produce noisy, duplicated alerts. Fixes need reproduction and human review before merge. |
| Deployment | production limited |
| Value metric | Grew from 10 hand-written monitors to more than 1,000 AI-generated monitors; 40 real bugs found in the first week (company-reported). |
| SME transferability | 3/5: Any small software team using Datadog and a coding agent could use the diff-to-monitor-to-triage pattern, but it depends on mature observability, CI and sandbox tooling, plus a tolerance for alert noise, that many SMEs lack. |

**Could transfer to**
- SaaS startups with small engineering teams
- Managed IT / DevOps service providers
- E-commerce platform operators

**Techniques:** background coding agent in sandbox, LLM monitor generation from code diffs, webhook-triggered alert triage, failure reproduction before fix, monitor description as shared state, human-reviewed pull requests

Source: [ramp](https://labs.ramp.com/research/ramp-sheets-self-maintaining/) · back to [[case-matrix]]

## My notes

