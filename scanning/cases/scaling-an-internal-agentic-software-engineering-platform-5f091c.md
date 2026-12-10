---
title: Scaling an Internal Agentic Software Engineering Platform
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://x.com/_dylanga/status/2067999346780524753
archetype: agentic workflow automation
modalities:
- text
- code
- web/app interactions
- documents/PDF
deployment: production at scale
sme_score: 2
buyer: VP of Engineering / head of developer productivity
techniques:
- repository-specific prebuilt sandboxes
- WebSocket control plane via Durable Objects
- end-to-end tracing and session data lake
- MCP tool selection per repository
- workload-aware model and service-tier routing
- multi-model PR review agents
transfer_targets:
- Software agencies maintaining many client codebases
- IT/ops teams automating internal scripts and reporting apps
- Data/analytics teams turning chat requests into SQL and dashboard changes
tags:
- case
- case/agentic-workflow-automation
---
# Scaling an Internal Agentic Software Engineering Platform

**Problem shape:** Turn chat messages, bug reports and automation triggers into reviewed, merge-ready code changes under tight startup-latency and model-spend limits across many different codebases.

| | |
|---|---|
| Output / decision | Pull requests and small internal apps produced by coding-agent sessions run in repository-tuned sandboxes, with automated review agents validating the PRs. |
| Buyer | VP of Engineering / head of developer productivity |
| Binding constraint | Keeping sessions fast to start, reliable and affordable as usage scaled, with a separate need for agents to work well in repositories with very different setups and tooling. |
| Deployment | production at scale |
| Value metric | Company-reported: 76.5% of merged PRs over six months created with Inspect; 750+ daily users and 10,000+ sessions per day; time-to-interactive cut from about 6.5s to 2s; daily LLM spend down roughly 35% in May 2026. |
| SME transferability | 2/5: The pattern of repo-tuned sandboxes, telemetry and cost routing depends on a large engineering org, heavy session volume and custom infrastructure, though a lighter packaged Slack-to-PR agent could suit small dev teams. |

**Could transfer to**
- Software agencies maintaining many client codebases
- IT/ops teams automating internal scripts and reporting apps
- Data/analytics teams turning chat requests into SQL and dashboard changes

**Techniques:** repository-specific prebuilt sandboxes, WebSocket control plane via Durable Objects, end-to-end tracing and session data lake, MCP tool selection per repository, workload-aware model and service-tier routing, multi-model PR review agents

Source: [ramp](https://x.com/_dylanga/status/2067999346780524753) · back to [[case-matrix]]

## My notes

