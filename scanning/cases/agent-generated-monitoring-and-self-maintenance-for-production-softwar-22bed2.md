---
title: Agent-Generated Monitoring and Self-Maintenance for Production Software
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://labs.ramp.com/research/ramp-sheets-self-maintaining/
archetype: anomaly & inspection
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- time-series/sensor
- text
deployment: production limited
sme_score: 2
buyer: engineering manager / head of platform engineering
techniques:
- background coding agent in sandbox
- LLM-generated Datadog monitors from code diffs
- webhook-triggered alert investigation
- agentic alert triage and monitor tuning
- reproduction-test gate before fix PR
- state stored in monitor description for deduplication
transfer_targets:
- SaaS companies with small engineering teams needing automated monitoring
- Fintech and e-commerce platform operations / SRE teams
- Digital agencies maintaining many client web apps
tags:
- case
- case/anomaly-and-inspection
---
# Agent-Generated Monitoring and Self-Maintenance for Production Software

**Problem shape:** Turn merged code changes and live production alert signals into targeted monitors, reproduced bug diagnoses and reviewable fix proposals under the constraint that humans approve every change and alert noise stays manageable.

| | |
|---|---|
| Output / decision | Generated monitors, triage verdicts (real bug vs noise), tuned or deleted monitors, and pull requests with reproduction-tested fixes for engineer review |
| Built as | agent / multi-agent |
| Buyer | engineering manager / head of platform engineering |
| Binding constraint | Alert noise and poor thresholds from auto-generated monitors, limited agent coverage over a large codebase and observability surface, and the need to keep human review on merges |
| Deployment | production limited |
| Value metric | Grew from 10 hand-written monitors to over 1,000 AI-generated monitors and caught 40 bugs in the first week (company-reported) |
| SME transferability | 2/5: It requires an existing codebase, a Datadog-style observability stack, and a sandboxed dev environment plus an in-house engineering team to wire up and supervise, so it suits tech-forward engineering orgs rather than typical SMEs. |

**Could transfer to**
- SaaS companies with small engineering teams needing automated monitoring
- Fintech and e-commerce platform operations / SRE teams
- Digital agencies maintaining many client web apps

**Techniques:** background coding agent in sandbox, LLM-generated Datadog monitors from code diffs, webhook-triggered alert investigation, agentic alert triage and monitor tuning, reproduction-test gate before fix PR, state stored in monitor description for deduplication

Source: [ramp](https://labs.ramp.com/research/ramp-sheets-self-maintaining/) · back to [[case-matrix]]

## My notes

