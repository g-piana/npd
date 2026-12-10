---
title: Building a Governed Harness for Autonomous Software Engineering
company: orbital
industry: Tech
year: 2026
source: zenml
url: https://tech.orbitalwitness.com/posts/2026-07-22-grading-ourselves-against-the-harness-engineering-playbook
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
- images
deployment: production at scale
sme_score: 3
buyer: VP of engineering / head of engineering
techniques:
- repo-level AGENTS.md with progressive context disclosure
- on-demand agent skills
- isolated Docker worktrees with full app stack
- multi-agent finder/skeptic bug hunting
- test-first fix with browser/screenshot verification
- CI-triggered agent workflows with permission guardrails
transfer_targets:
- Software agencies and in-house dev teams at mid-size companies
- IT/ops teams maintaining internal tools and automation scripts
- Data/analytics teams maintaining dbt or reporting pipelines
tags:
- case
- case/agentic-workflow-automation
---
# Building a Governed Harness for Autonomous Software Engineering

**Problem shape:** Turn a codebase, its repeated defects and user-reported issues into reviewed, evidence-backed code changes under hard limits on what an automated worker may touch or merge.

| | |
|---|---|
| Output / decision | Pull requests with tests, before/after screenshots and ticket updates for human review and merge; nightly bug findings and documentation/config drift reports. |
| Buyer | VP of engineering / head of engineering |
| Binding constraint | Keeping agent output trustworthy and governed: agents need relevant context without prompt bloat, realistic verification against the running app, and explicit authority limits (human-only merges), while the human attention needed for review is not measured. |
| Deployment | production at scale |
| Value metric | Weekly merged PRs per contributor rose from about 3 to 6-7 in a legacy repo after enabling the harness; a newer harness-oriented repo averages roughly 3x the legacy repo's throughput (company-reported, not controlled). |
| SME transferability | 3/5: The pattern (short repo guidance, isolated test environments, human-only merges, skeptic agents) is reusable by any small dev team, but it needs a mature CI setup, a runnable app stack with demo data, and engineering time to build and maintain the harness. |

**Could transfer to**
- Software agencies and in-house dev teams at mid-size companies
- IT/ops teams maintaining internal tools and automation scripts
- Data/analytics teams maintaining dbt or reporting pipelines

**Techniques:** repo-level AGENTS.md with progressive context disclosure, on-demand agent skills, isolated Docker worktrees with full app stack, multi-agent finder/skeptic bug hunting, test-first fix with browser/screenshot verification, CI-triggered agent workflows with permission guardrails

Source: [orbital](https://tech.orbitalwitness.com/posts/2026-07-22-grading-ourselves-against-the-harness-engineering-playbook) · back to [[case-matrix]]

## My notes

