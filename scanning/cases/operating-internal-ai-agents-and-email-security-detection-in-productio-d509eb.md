---
title: Operating Internal AI Agents and Email Security Detection in Production
company: adaptive_security
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=y9dJET0EOvI
archetype: classification & triage
modalities:
- text
- tabular
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: head of security operations / customer success lead
techniques:
- multi-stage LLM classification pipeline
- LLM-as-judge
- shadow testing
- trace review and offline experiments
- sampled analyst labeling
- human-in-the-loop agents
- MCP connector permission governance
transfer_targets:
- SaaS customer support teams
- IT managed service providers
- Finance or accounts payable teams screening fraudulent invoices and emails
tags:
- case
- case/classification-and-triage
---
# Operating Internal AI Agents and Email Security Detection in Production

**Problem shape:** Turn a stream of inbound messages into safe-or-malicious verdicts (and draft replies for human review) under tight false-positive, cost, latency, and permission-control constraints.

| | |
|---|---|
| Output / decision | A safe/malicious verdict on each email, passed to deterministic code for action, plus a summarized support question with a suggested reply sent to a customer success manager for approval. |
| Buyer | head of security operations / customer success lead |
| Binding constraint | Keeping false positives and per-item LLM cost low while offline evaluation results often fail to predict live-traffic behavior, and keeping agents' latency, feedback loops, and tool permissions under control as they and their dependencies change. |
| Deployment | production at scale |
| Value metric | Company-reported: almost 80% reduction in false-positive rate and more than two-thirds lower LLM cost per email; 7 of 10 CSMs still using the support bot. No absolute rates or measurement period given. |
| SME transferability | 3/5: The human-in-the-loop support drafting agent and the lightweight feedback and LLM-judge loop are easy for small businesses to copy, but the email detection pipeline and its evaluation framework need security data, labeled traffic, and engineering effort. |

**Could transfer to**
- SaaS customer support teams
- IT managed service providers
- Finance or accounts payable teams screening fraudulent invoices and emails

**Techniques:** multi-stage LLM classification pipeline, LLM-as-judge, shadow testing, trace review and offline experiments, sampled analyst labeling, human-in-the-loop agents, MCP connector permission governance

Source: [adaptive_security](https://www.youtube.com/watch?v=y9dJET0EOvI) · back to [[case-matrix]]

## My notes

