---
title: Operating Internal AI Agents and Email Security Detection in Production
company: adaptive_security
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=y9dJET0EOvI
archetype: classification & triage
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- documents/PDF
- tabular
deployment: production at scale
sme_score: 3
buyer: head of security / customer success manager
techniques:
- multi-stage LLM classification pipeline
- LLM-as-judge
- shadow testing
- offline evaluation framework
- human feedback via thumbs up/down
- MCP connector governance
transfer_targets:
- SaaS customer success teams
- IT managed service providers
- Financial services fraud and compliance teams
tags:
- case
- case/classification-and-triage
---
# Operating Internal AI Agents and Email Security Detection in Production

**Problem shape:** Turn incoming messages (customer questions and emails) into a drafted reply for human review or a safe/malicious verdict under constraints of low false positives, cost per item, and drift between offline tests and live traffic.

| | |
|---|---|
| Output / decision | Safe/malicious verdict on each email passed to deterministic action code, plus a Slack-delivered summary and suggested reply for customer success managers on support questions. |
| Built as | agent / multi-agent |
| Buyer | head of security / customer success manager |
| Binding constraint | Keeping evaluation quality signals alive on live traffic (offline results did not predict production behavior), while controlling false positives, LLM cost per email, agent latency and tool permission drift. |
| Deployment | production at scale |
| Value metric | Almost 80% reduction in false-positive rate and more than two-thirds lower LLM cost per email (company-reported, no absolute rates). |
| SME transferability | 3/5: The support-drafting bot (poll inbox, look up context, draft reply for human review) is easy for an SME to adopt, but the email detection pipeline and evaluation discipline need a technical team and a security-specialist setup. |

**Could transfer to**
- SaaS customer success teams
- IT managed service providers
- Financial services fraud and compliance teams

**Techniques:** multi-stage LLM classification pipeline, LLM-as-judge, shadow testing, offline evaluation framework, human feedback via thumbs up/down, MCP connector governance

Source: [adaptive_security](https://www.youtube.com/watch?v=y9dJET0EOvI) · back to [[case-matrix]]

## My notes

