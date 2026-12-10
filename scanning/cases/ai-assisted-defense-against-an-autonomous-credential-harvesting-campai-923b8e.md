---
title: AI-assisted defense against an autonomous credential-harvesting campaign
company: perplexity
industry: Tech
year: 2026
source: zenml
url: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
archetype: agentic workflow automation
modalities:
- text
- tabular
- web/app interactions
- code
deployment: production limited
sme_score: 3
buyer: head of security / security operations lead
techniques:
- LLM agent workflow over logs
- scheduled recurring agent runs
- indicator correlation/clustering
- log analysis
- code-path inspection and draft patching
- human-in-the-loop review
transfer_targets:
- e-commerce fraud and abuse teams
- SaaS/API providers with small security teams
- managed security service providers
tags:
- case
- case/agentic-workflow-automation
---
# AI-assisted defense against an autonomous credential-harvesting campaign

**Problem shape:** Turn fragmented, rotating-identity request logs into a correlated view of one coordinated attacker plus drafted hardening changes, under adversary evasion and a requirement that humans approve production changes.

| | |
|---|---|
| Output / decision | Incident alerts and correlated indicator lists (accounts, IPs, domains) posted to an incident channel, investigation support, draft code/config hardening changes for engineer review, and technical reports for other targeted organizations. |
| Buyer | head of security / security operations lead |
| Binding constraint | Attacker rotated disposable accounts and proxies so activity looked fragmented, and static alert rules struggled to correlate it. Responders also had to verify from cloud audit logs whether probes succeeded, and humans had to approve production changes. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Scheduled agent runs that correlate log indicators and draft fixes for human review could be packaged for small security teams, but the account gives no model, evaluation or architecture detail, and real value depends on access to logs and existing strong controls. |

**Could transfer to**
- e-commerce fraud and abuse teams
- SaaS/API providers with small security teams
- managed security service providers

**Techniques:** LLM agent workflow over logs, scheduled recurring agent runs, indicator correlation/clustering, log analysis, code-path inspection and draft patching, human-in-the-loop review

Source: [perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) · back to [[case-matrix]]

## My notes

