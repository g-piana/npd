---
title: A Slack-Based AI Assistant for Engineering and Operations
company: razorpay
industry: Finance
year: 2026
source: zenml
url: https://x.com/shashank_kr/status/2056246734465253859
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- tabular
- time-series/sensor
deployment: production at scale
sme_score: 2
buyer: VP of Engineering / head of engineering productivity
techniques:
- LLM agent in Slack
- codebase and log cross-referencing
- task-specific skills (e.g. Kubernetes analyzer)
- automated PR generation and review
- human review via PRs
transfer_targets:
- Software agencies and SaaS startups needing chat-based coding and incident help
- IT operations teams at mid-size firms triaging support and infra issues
- Data and analytics teams wanting chat-driven SQL and report building
tags:
- case
- case/multi-step-back-office-automation
---
# A Slack-Based AI Assistant for Engineering and Operations

**Problem shape:** Turn natural-language requests posted in a team chat thread into investigation findings, answers, or reviewable code changes, under the constraint of access to sensitive internal code, logs and production systems.

| | |
|---|---|
| Output / decision | Incident diagnoses, technical answers, PR reviews, test results, SQL pipelines, and pull requests for small fixes or features, delivered in Slack threads. |
| Built as | agent / multi-agent |
| Buyer | VP of Engineering / head of engineering productivity |
| Binding constraint | Safe access to source code, production logs and customer-related data with permission scoping and human approval for consequential changes; the post does not disclose how these are handled. |
| Deployment | production at scale |
| Value metric | In one week: 14,854 tasks completed, 2,150 PRs raised, 1,152 merged, 45% of merged PRs shipped without human rework; 250+ non-engineers and 11% of sessions from outside tech/product (company-reported). |
| SME transferability | 2/5: It depends on deep integration with a company's codebase, logs, and infrastructure plus an engineering team to configure and secure it, and the write-up lacks architecture details, so it is hard to sell as a simple SME product. |

**Could transfer to**
- Software agencies and SaaS startups needing chat-based coding and incident help
- IT operations teams at mid-size firms triaging support and infra issues
- Data and analytics teams wanting chat-driven SQL and report building

**Techniques:** LLM agent in Slack, codebase and log cross-referencing, task-specific skills (e.g. Kubernetes analyzer), automated PR generation and review, human review via PRs

Source: [razorpay](https://x.com/shashank_kr/status/2056246734465253859) · back to [[case-matrix]]

## My notes

