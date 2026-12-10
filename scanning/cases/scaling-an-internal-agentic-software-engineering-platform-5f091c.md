---
title: Scaling an Internal Agentic Software Engineering Platform
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://x.com/_dylanga/status/2067999346780524753
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- web/app interactions
- documents/PDF
deployment: production at scale
sme_score: 1
buyer: VP of Engineering / head of developer productivity
techniques:
- repository-specific sandbox images
- WebSocket control plane via Durable Objects
- session tracing and telemetry data lake
- workload-aware model and service-tier routing
- lean context and tool defaults
- multi-model PR review agents
transfer_targets:
- Large bank internal engineering platforms
- Enterprise IT and data teams
- Software consultancies with many client repositories
tags:
- case
- case/generation-and-drafting
---
# Scaling an Internal Agentic Software Engineering Platform

**Problem shape:** Turn chat messages, bug reports and automation triggers into reviewed code changes and small internal apps under tight startup-latency and model-spend limits.

| | |
|---|---|
| Output / decision | Merged pull requests, code investigations and small internal web/Slack apps produced by sandboxed coding-agent sessions, plus automated PR review. |
| Built as | agent / multi-agent |
| Buyer | VP of Engineering / head of developer productivity |
| Binding constraint | Sandbox startup latency, reliability across many different repositories, and rapidly growing LLM spend. |
| Deployment | production at scale |
| Value metric | 76.5% of merged PRs over six months created with Inspect; time-to-interactive cut from ~6.5s to 2s; daily LLM spend down ~35% (company-reported) |
| SME transferability | 1/5: It needs a large engineering organisation, many repositories, custom sandbox infrastructure and heavy session telemetry, so it only makes sense inside a big tech company. |

**Could transfer to**
- Large bank internal engineering platforms
- Enterprise IT and data teams
- Software consultancies with many client repositories

**Techniques:** repository-specific sandbox images, WebSocket control plane via Durable Objects, session tracing and telemetry data lake, workload-aware model and service-tier routing, lean context and tool defaults, multi-model PR review agents

Source: [ramp](https://x.com/_dylanga/status/2067999346780524753) · back to [[case-matrix]]

## My notes

