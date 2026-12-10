---
title: Reliable Multi-Agent Assistance for a Developer Community
company: scania
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=aHcf51UADUY
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- web/app interactions
deployment: production limited
sme_score: 4
buyer: community manager / developer community operator
techniques:
- Google ADK multi-agent routing
- sequential and parallel workflow agents
- state-key passing between agents
- PII sanitization callbacks
- tool result caching
- date injection via before-model callback
- regression testing
transfer_targets:
- Customer communities or membership organisations for SaaS and hobby groups
- University alumni or student support desks
- Professional associations onboarding new members and matching mentors
tags:
- case
- case/conversation-and-support
---
# Reliable Multi-Agent Assistance for a Developer Community

**Problem shape:** Turn free-form community member questions into accurate, synthesized answers and referrals by routing them across specialised workers under a tiny budget and no human moderator.

| | |
|---|---|
| Output / decision | Chat replies in Discord that onboard members, recommend projects and mentors, and synthesize research results from GitHub, dev.to and Stack Overflow. |
| Built as | agent / multi-agent |
| Buyer | community manager / developer community operator |
| Binding constraint | Reliability of parallel agent orchestration (early failed branch returned as the answer, conflicting branch outputs) while keeping hosting cost very low and protecting PII. |
| Deployment | production limited |
| Value metric | Monthly hosting cost cut from about $47 (Cloud Run) to about $3-4 (E2 micro VM); up to 40 questions per day handled for roughly 5,700 members. |
| SME transferability | 4/5: A chat assistant that routes questions to specialised search and onboarding flows over a community's existing channels is easy to understand and cheap to run, but it needs per-community tool setup and the author admits unresolved parallel-branch conflicts. |

**Could transfer to**
- Customer communities or membership organisations for SaaS and hobby groups
- University alumni or student support desks
- Professional associations onboarding new members and matching mentors

**Techniques:** Google ADK multi-agent routing, sequential and parallel workflow agents, state-key passing between agents, PII sanitization callbacks, tool result caching, date injection via before-model callback, regression testing

Source: [scania](https://www.youtube.com/watch?v=aHcf51UADUY) · back to [[case-matrix]]

## My notes

