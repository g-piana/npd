---
title: AI-assisted defense against an autonomous credential-harvesting campaign
company: perplexity
industry: Tech
year: 2026
source: zenml
url: https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
archetype: anomaly & inspection
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- tabular
- code
- web/app interactions
deployment: production limited
sme_score: 3
buyer: Head of security / security operations lead
techniques:
- LLM agent over log telemetry
- scheduled recurring agent workflow
- indicator correlation and clustering
- code-path review and patch drafting
- human-in-the-loop approval
- incident report generation
transfer_targets:
- E-commerce fraud and account-abuse teams
- SaaS companies with public APIs
- Managed security service providers for SMEs
tags:
- case
- case/anomaly-and-inspection
---
# AI-assisted defense against an autonomous credential-harvesting campaign

**Problem shape:** Turn noisy, fragmented request logs from rotating disposable identities into a correlated view of one coordinated attacker and drafted defensive changes, under human review and fast-moving adversary tactics.

| | |
|---|---|
| Output / decision | Correlated attacker campaign indicators (accounts, IPs, domains), recurring incident-channel updates, drafted hardening code changes for engineer review, and indicator reports for other targeted organizations. |
| Built as | agent / multi-agent |
| Buyer | Head of security / security operations lead |
| Binding constraint | Attacker rotated accounts and proxies to fragment the signal, so detection and correlation had to keep up with changing infrastructure while a human approved every production change; the account gives no detail on models, validation or evaluation of the agent. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Log correlation and incident drafting would help any business running a web app, but it requires a technical or security buyer with log access and integration, and the source is thin on how the agent works or performs. |

**Could transfer to**
- E-commerce fraud and account-abuse teams
- SaaS companies with public APIs
- Managed security service providers for SMEs

**Techniques:** LLM agent over log telemetry, scheduled recurring agent workflow, indicator correlation and clustering, code-path review and patch drafting, human-in-the-loop approval, incident report generation

Source: [perplexity](https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker) · back to [[case-matrix]]

## My notes

