---
title: Scaling Engineering Through Agentic Development and Automated Review
company: posthog
industry: Tech
year: 2026
source: zenml
url: https://posthog.com/blog/10k-prs-a-month
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 2
buyer: VP of Engineering / engineering manager
techniques:
- coding agents
- LLM code review
- deterministic checks plus LLM gating
- risk-based escalation to humans
- browser-driving QA agent
- PR-maintenance agent loops
transfer_targets:
- Software agencies managing many client repos
- Data/analytics teams reviewing SQL and dbt changes
- Legal or compliance teams doing tiered document review with auto-approve and escalate
tags:
- case
- case/multi-step-back-office-automation
---
# Scaling Engineering Through Agentic Development and Automated Review

**Problem shape:** Turn a growing stream of machine-written change requests into approved, merged changes under a requirement that humans stay accountable and reliability does not drop.

| | |
|---|---|
| Output / decision | Opened and maintained pull requests, automated approve-or-escalate review decisions, and browser-based QA evidence (screenshots, video, Playwright tests). |
| Built as | agent / multi-agent |
| Buyer | VP of Engineering / engineering manager |
| Binding constraint | Review and CI follow-up capacity cannot scale with agent-generated PR volume while code quality and service reliability must be preserved, with no published accuracy data for the automated reviewer. |
| Deployment | production at scale |
| Value metric | PRs per month rose from 1,441 (Jan) to 4,725 (Jun 2026) with headcount up 10%; agents opened ~70% of monorepo PRs; StampHog approved 20% of PRs at ~$300/month in tokens (company-reported, causality not established). |
| SME transferability | 2/5: It only pays off for teams with a high-volume monorepo, mature CI and engineers able to build and maintain custom agents, so it is a developer-tooling product rather than something an owner buys from an ad. |

**Could transfer to**
- Software agencies managing many client repos
- Data/analytics teams reviewing SQL and dbt changes
- Legal or compliance teams doing tiered document review with auto-approve and escalate

**Techniques:** coding agents, LLM code review, deterministic checks plus LLM gating, risk-based escalation to humans, browser-driving QA agent, PR-maintenance agent loops

Source: [posthog](https://posthog.com/blog/10k-prs-a-month) · back to [[case-matrix]]

## My notes

