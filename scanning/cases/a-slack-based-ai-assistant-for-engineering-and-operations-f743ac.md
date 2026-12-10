---
title: A Slack-Based AI Assistant for Engineering and Operations
company: razorpay
industry: Finance
year: 2026
source: zenml
url: https://x.com/shashank_kr/status/2056246734465253859
archetype: agentic workflow automation
modalities:
- text
- code
- tabular
- time-series/sensor
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: VP of Engineering / head of engineering productivity
techniques:
- LLM chat assistant
- agent with task-specific skills
- codebase and log cross-referencing
- automated PR generation
- automated code review
- human-in-the-loop PR review
transfer_targets:
- SaaS startups' DevOps and on-call teams
- IT managed service providers handling ticket triage
- E-commerce operations and support teams investigating order or payment issues
tags:
- case
- case/agentic-workflow-automation
---
# A Slack-Based AI Assistant for Engineering and Operations

**Problem shape:** Turn plain-language requests posted in a team chat into investigations, answers, or ready-to-review change proposals across internal code, logs, and operational data, under the need for human review before consequential changes.

| | |
|---|---|
| Output / decision | Incident diagnoses, answers to technical questions, code and spec reviews, test results, SQL pipelines, and pull requests for small fixes or features, delivered in the chat thread. |
| Buyer | VP of Engineering / head of engineering productivity |
| Binding constraint | Safe access to sensitive source code, production logs, and customer-related workflows, with correctness of autonomous changes and permission control; the source does not disclose how these are handled. |
| Deployment | production at scale |
| Value metric | In one week: 14,854 tasks completed, 2,150 PRs raised, 1,152 merged, 45% of merged PRs shipped without human rework; 1,000+ employees used it, 250+ non-engineers, 11% of sessions from non-tech/product staff (company-reported). |
| SME transferability | 3/5: A chat-embedded assistant that triages issues and raises PRs is appealing to small engineering teams, but it depends on deep integration with each company's codebase, logs, and permissions, plus the safeguards the source leaves unspecified. |

**Could transfer to**
- SaaS startups' DevOps and on-call teams
- IT managed service providers handling ticket triage
- E-commerce operations and support teams investigating order or payment issues

**Techniques:** LLM chat assistant, agent with task-specific skills, codebase and log cross-referencing, automated PR generation, automated code review, human-in-the-loop PR review

Source: [razorpay](https://x.com/shashank_kr/status/2056246734465253859) · back to [[case-matrix]]

## My notes

