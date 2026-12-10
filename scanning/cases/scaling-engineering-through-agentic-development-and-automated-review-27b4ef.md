---
title: Scaling Engineering Through Agentic Development and Automated Review
company: posthog
industry: Tech
year: 2026
source: zenml
url: https://posthog.com/blog/10k-prs-a-month
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: VP/Head of Engineering
techniques:
- coding agents
- LLM-based PR review
- deterministic safety checks
- risk-based escalation to humans
- browser-driving QA agent
- agent skills for PR babysitting
transfer_targets:
- Software agencies and small dev shops
- Data/analytics teams reviewing SQL and dbt changes
- IT/ops teams reviewing infrastructure-as-code changes
tags:
- case
- case/agentic-workflow-automation
---
# Scaling Engineering Through Agentic Development and Automated Review

**Problem shape:** Turn a surging stream of machine-written change requests into safely approved or escalated merges under a fixed number of human reviewers and a no-quality-regression requirement.

| | |
|---|---|
| Output / decision | Approve-or-escalate decisions on pull requests, plus agent-maintained PRs (branches updated, CI fixed, review feedback addressed) and browser-based QA evidence (screenshots, video, Playwright tests). |
| Buyer | VP/Head of Engineering |
| Binding constraint | Human review and CI follow-up capacity as PR volume grows, while keeping reliability and code quality; no reported precision or false-approval rates. |
| Deployment | production at scale |
| Value metric | Monthly PRs rose from 1,441 (Jan) to 4,725 (Jun 2026) with headcount up 10%; agents open ~70% of PRs; StampHog approves 20% of PRs at ~$300/month in tokens (company-reported, not causally isolated). |
| SME transferability | 3/5: Risk-tiered automated PR review and agent CI babysitting could be packaged for small dev teams, but the value depends on high PR volume, strong CI and test infrastructure, and trust in auto-approval, which many small shops lack. |

**Could transfer to**
- Software agencies and small dev shops
- Data/analytics teams reviewing SQL and dbt changes
- IT/ops teams reviewing infrastructure-as-code changes

**Techniques:** coding agents, LLM-based PR review, deterministic safety checks, risk-based escalation to humans, browser-driving QA agent, agent skills for PR babysitting

Source: [posthog](https://posthog.com/blog/10k-prs-a-month) · back to [[case-matrix]]

## My notes

