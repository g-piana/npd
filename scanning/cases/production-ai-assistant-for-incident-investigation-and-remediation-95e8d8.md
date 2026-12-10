---
title: Production AI Assistant for Incident Investigation and Remediation
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant
archetype: agentic workflow automation
modalities:
- text
- code
- tabular
- time-series/sensor
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: VP of Engineering / head of infrastructure or on-call engineering manager
techniques:
- coding-agent harness (Claude Code / Codex) in a repo checkout
- Temporal durable workflow orchestration
- custom investigation tools and CLIs
- prompt and skill engineering with hooks
- staged interim and final reporting
- human-in-the-loop PR review and Slack authorization buttons
- delegation to a background PR-writing agent
transfer_targets:
- IT managed service providers handling helpdesk and outage tickets
- SaaS support and engineering teams triaging customer escalations
- e-commerce or logistics operations teams investigating order or fulfilment failures
tags:
- case
- case/agentic-workflow-automation
---
# Production AI Assistant for Incident Investigation and Remediation

**Problem shape:** Turn a live stream of alerts, logs, code and system state into evidence-backed root-cause findings and draft fixes for a group of responders under time pressure and with no unattended write access.

| | |
|---|---|
| Output / decision | Staged investigation reports (interim at ~5 minutes, final at ~13 minutes) posted in the incident chat with timeline, evidence and suspected cause, answers to follow-up questions, and requests for human-reviewed draft pull requests. |
| Buyer | VP of Engineering / head of infrastructure or on-call engineering manager |
| Binding constraint | Investigations must be fast and well grounded under incident pressure. Models tend to stop at the first plausible explanation, so the agent needs read-only access, narrow write access and human review. |
| Deployment | production at scale |
| Value metric | Assisted 575 of 1,220 incident-related merged PRs over four weeks; OCA-assisted fixes involved 37% fewer engineers and about 50% less estimated engineer time; responders rated it helpful 90% of the time (internal activity estimates, not a controlled comparison). |
| SME transferability | 3/5: The pattern of an event-triggered chat agent that gathers read-only evidence and drafts fixes for human review is reusable, but it depends on mature observability, a codebase and tooling integrations that many small businesses lack. |

**Could transfer to**
- IT managed service providers handling helpdesk and outage tickets
- SaaS support and engineering teams triaging customer escalations
- e-commerce or logistics operations teams investigating order or fulfilment failures

**Techniques:** coding-agent harness (Claude Code / Codex) in a repo checkout, Temporal durable workflow orchestration, custom investigation tools and CLIs, prompt and skill engineering with hooks, staged interim and final reporting, human-in-the-loop PR review and Slack authorization buttons, delegation to a background PR-writing agent

Source: [ramp](https://builders.ramp.com/post/how-we-built-oca-our-ai-on-call-assistant) · back to [[case-matrix]]

## My notes

