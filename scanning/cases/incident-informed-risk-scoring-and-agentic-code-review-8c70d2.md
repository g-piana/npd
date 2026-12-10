---
title: Incident-Informed Risk Scoring and Agentic Code Review
company: datadog
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=qgA9xm4GuS4
archetype: classification & triage
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- documents/PDF
deployment: production at scale
sme_score: 2
buyer: VP of Engineering / head of reliability (SRE)
techniques:
- fine-tuned diff-risk model
- incident-derived invariant rule packs (YAML)
- curated historical benchmark dataset
- agentic code review
- risk-based review routing
- human-in-the-loop postmortem review
transfer_targets:
- Fintech or banking engineering teams with change-approval boards
- Managed IT service providers reviewing client infrastructure changes
- Industrial control or PLC software teams gating releases
tags:
- case
- case/classification-and-triage
---
# Incident-Informed Risk Scoring and Agentic Code Review

**Problem shape:** Turn a high volume of incoming code changes plus past failure history into a risk score and rule-based review depth decision under limits on review cost, latency and human attention.

| | |
|---|---|
| Output / decision | Per-pull-request risk score that routes each change to lightweight automated checks, deeper agentic review with PR comments, or human approval, plus reusable reliability rule packs derived from incidents. |
| Built as | agent / multi-agent |
| Buyer | VP of Engineering / head of reliability (SRE) |
| Binding constraint | Rapidly growing change volume from coding agents, with few incident-causing changes among many; intensive AI review of every change is too costly and slow, and human context is still needed to learn from incidents. |
| Deployment | production at scale |
| Value metric | Riskiest 15% of PRs by DDRS account for 39% of incidents versus a random baseline; the company reports a lower incident ratio and lower severity but gives no quantified before-and-after figures. |
| SME transferability | 2/5: It depends on a large history of incident-labeled pull requests, heavy PR volume and an in-house engineering team to fine-tune and operate it, so it only partly transfers to small businesses. |

**Could transfer to**
- Fintech or banking engineering teams with change-approval boards
- Managed IT service providers reviewing client infrastructure changes
- Industrial control or PLC software teams gating releases

**Techniques:** fine-tuned diff-risk model, incident-derived invariant rule packs (YAML), curated historical benchmark dataset, agentic code review, risk-based review routing, human-in-the-loop postmortem review

Source: [datadog](https://www.youtube.com/watch?v=qgA9xm4GuS4) · back to [[case-matrix]]

## My notes

