---
title: Building a Governed Harness for Autonomous Software Engineering
company: orbital
industry: Tech
year: 2026
source: zenml
url: https://tech.orbitalwitness.com/posts/2026-07-22-grading-ourselves-against-the-harness-engineering-playbook
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- web/app interactions
- images
deployment: production limited
sme_score: 2
buyer: VP of Engineering / head of engineering
techniques:
- AGENTS.md progressive-disclosure context
- on-demand skills
- isolated Docker worktrees with full app stack
- adversarial finder/skeptic agents
- test-first fix workflow
- permission guardrails and cost tracking
transfer_targets:
- Software agencies maintaining client codebases
- Internal IT teams at mid-size firms
- SaaS startups with small engineering teams
tags:
- case
- case/generation-and-drafting
---
# Building a Governed Harness for Autonomous Software Engineering

**Problem shape:** Turn a software repository, bug reports and nightly code scans into reviewed, tested pull requests under explicit limits on what automated workers may change or merge.

| | |
|---|---|
| Output / decision | Agent-authored pull requests with tests and before/after screenshot evidence, bug findings, and documentation-drift reports, all submitted for human review and merge. |
| Built as | agent / multi-agent |
| Buyer | VP of Engineering / head of engineering |
| Binding constraint | Keeping agent output trustworthy and governed (verification against the running stack, forbidden paths, human-only merges, revision budgets) while limiting context bloat and the human review attention needed. |
| Deployment | production limited |
| Value metric | Weekly merged PRs per contributor rose from about 3 to 6-7 in a legacy repo; a newer harness-oriented repo averages about 3x the legacy throughput (company-reported, not controlled). |
| SME transferability | 2/5: It requires an in-house engineering team with an existing codebase, CI and a running-stack setup, so only technical buyers could adopt it, and the source gives no controlled evidence of benefit. |

**Could transfer to**
- Software agencies maintaining client codebases
- Internal IT teams at mid-size firms
- SaaS startups with small engineering teams

**Techniques:** AGENTS.md progressive-disclosure context, on-demand skills, isolated Docker worktrees with full app stack, adversarial finder/skeptic agents, test-first fix workflow, permission guardrails and cost tracking

Source: [orbital](https://tech.orbitalwitness.com/posts/2026-07-22-grading-ourselves-against-the-harness-engineering-playbook) · back to [[case-matrix]]

## My notes

