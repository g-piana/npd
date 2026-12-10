---
title: Production AI Assistant for Incident Investigation and Remediation
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- time-series/sensor
- tabular
- web/app interactions
deployment: production at scale
sme_score: 2
buyer: Head of engineering / on-call engineering manager
techniques:
- Coding-agent harness (Claude Code / Codex)
- Temporal durable workflow orchestration
- Custom investigation tools and skills
- Staged interim and final reporting
- Human-in-the-loop PR review and Slack authorization
- Evidence-grounding prompts
transfer_targets:
- IT support and managed service providers handling outage triage
- Data/analytics teams investigating pipeline failures
- Operations teams in logistics or manufacturing diagnosing system alerts
tags:
- case
- case/multi-step-back-office-automation
---
# Production AI Assistant for Incident Investigation and Remediation

**Problem shape:** Turn a live alert-triggered team chat and read-only access to logs, code and system state into evidence-backed root-cause findings and reviewable fix proposals under time pressure and with strict write-access limits.

| | |
|---|---|
| Output / decision | Interim and final incident investigation reports with timeline and evidence, answers to follow-up questions, and requests for human-reviewed fix pull requests. |
| Built as | agent / multi-agent |
| Buyer | Head of engineering / on-call engineering manager |
| Binding constraint | Needs fast, well-grounded findings during high-stakes incidents, avoiding confident but weakly supported explanations, while keeping write access narrowly scoped and under human review. |
| Deployment | production at scale |
| Value metric | Assisted 575 of 1,220 incident-related merged PRs over four weeks; OCA-assisted fixes were associated with 37% fewer engineers and about 50% less estimated engineer time; responders rated it helpful 90% of the time (observational, not causal). |
| SME transferability | 2/5: It only pays off for teams with a real on-call process, a large codebase, and observability tooling, and it needs deep integration and an in-house engineering team to run, so it does not suit typical non-technical SMEs. |

**Could transfer to**
- IT support and managed service providers handling outage triage
- Data/analytics teams investigating pipeline failures
- Operations teams in logistics or manufacturing diagnosing system alerts

**Techniques:** Coding-agent harness (Claude Code / Codex), Temporal durable workflow orchestration, Custom investigation tools and skills, Staged interim and final reporting, Human-in-the-loop PR review and Slack authorization, Evidence-grounding prompts

Source: [ramp](https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant) · back to [[case-matrix]]

## My notes

