---
title: AI-Assisted Performance Optimization for Web and Desktop Apps
company: anthropic
industry: Tech
year: 2026
source: zenml
url: https://claude.dev/blog/how-we-made-claude-ai-faster
archetype: agentic workflow automation
modalities:
- time-series/sensor
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: engineering manager / head of front-end platform
techniques:
- LLM agent in Slack
- MCP telemetry integration (Datadog)
- automated benchmark generation
- deterministic proxy metrics (instruction counts)
- CI ratchets
- feature-flagged incremental rollout
transfer_targets:
- SaaS product engineering teams
- E-commerce site operators optimizing page speed
- Mobile app development agencies
tags:
- case
- case/agentic-workflow-automation
---
# AI-Assisted Performance Optimization for Web and Desktop Apps

**Problem shape:** Turn live performance telemetry and slow-interaction reports into reviewed, safely rolled-out code fixes and regression guards under a requirement that humans approve every change and no customers are harmed.

| | |
|---|---|
| Output / decision | Benchmarks, proposed code change PRs, rollout verification against field data, and CI performance ratchets that block regressions |
| Buyer | engineering manager / head of front-end platform |
| Binding constraint | Noisy wall-clock measurements and the need to avoid regressions or incidents, which required validating lab proxy metrics against real user latency and keeping human review, feature flags and incremental ramps on every change |
| Deployment | production at scale |
| Value metric | 3.1× geometric-mean improvement across thirteen p75 measurements on four core journeys in a two-week sprint; more than 3,000 changes merged; no customer-facing incidents or rollbacks (company-reported) |
| SME transferability | 3/5: The measure–change–deploy–observe loop with human review could be packaged for smaller software teams that have telemetry and CI, but it depends on mature observability, benchmarks and feature-flag infrastructure that many SMEs lack. |

**Could transfer to**
- SaaS product engineering teams
- E-commerce site operators optimizing page speed
- Mobile app development agencies

**Techniques:** LLM agent in Slack, MCP telemetry integration (Datadog), automated benchmark generation, deterministic proxy metrics (instruction counts), CI ratchets, feature-flagged incremental rollout

Source: [anthropic](https://claude.dev/blog/how-we-made-claude-ai-faster) · back to [[case-matrix]]

## My notes

