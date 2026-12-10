---
title: Budgeted Permissions and Guardrails for Production Agents
company: anthropic
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=rbjWzZK2LU0
archetype: other
architecture: rules + ML hybrid
ai_tooling: true
modalities:
- web/app interactions
- code
- text
deployment: production limited
sme_score: 2
buyer: Platform / infrastructure engineering lead
techniques:
- action-specific permissions
- per-identity rate limits / budgets
- admission webhook
- aggregate trip-wire monitoring
- human approval for irreversible actions
- identity-stamping proxy
transfer_targets:
- Managed IT service providers running automation against client systems
- Finance teams letting agents issue payments or refunds
- Marketing ops teams letting agents change ad spend or send bulk email
tags:
- case
- case/other
---
# Budgeted Permissions and Guardrails for Production Agents

**Problem shape:** Turn autonomous software agents holding powerful credentials into bounded actors whose mistakes cannot cause large irreversible damage, under the constraint that routine work must still proceed without per-action human approval.

| | |
|---|---|
| Output / decision | Allow, rate-limit, alert on, or escalate for human approval each write action an agent attempts, with identity-stamped audit records. |
| Built as | rules + ML hybrid |
| Buyer | Platform / infrastructure engineering lead |
| Binding constraint | Balancing agent autonomy against blast radius: agents can be confidently wrong, act fast, and cannot be trusted to enforce their own identity or limits, while irreversible actions need human gating. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of budgeted permissions, rate limits and identity-stamping proxies is valuable but targets engineering teams running agents against Kubernetes/CI infrastructure, so it needs technical buyers and integration, and the account offers no quantified or controlled evaluation. |

**Could transfer to**
- Managed IT service providers running automation against client systems
- Finance teams letting agents issue payments or refunds
- Marketing ops teams letting agents change ad spend or send bulk email

**Techniques:** action-specific permissions, per-identity rate limits / budgets, admission webhook, aggregate trip-wire monitoring, human approval for irreversible actions, identity-stamping proxy

Source: [anthropic](https://www.youtube.com/watch?v=rbjWzZK2LU0) · back to [[case-matrix]]

## My notes

