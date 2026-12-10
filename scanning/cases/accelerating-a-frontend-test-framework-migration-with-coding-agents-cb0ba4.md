---
title: Accelerating a Frontend Test Framework Migration with Coding Agents
company: asana
industry: Tech
year: 2026
source: zenml
url: https://asana.com/inside-asana/migrating-off-enzyme-2-weeks
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
deployment: production limited
sme_score: 2
buyer: engineering manager / frontend platform lead
techniques:
- coding agents (Codex)
- parallel agents per directory
- short goal-and-test-command prompts
- repository examples as context
- CI/lint/typecheck feedback loop
- human PR review
transfer_targets:
- Software agencies doing framework or language upgrades for clients
- IT teams migrating legacy scripts or spreadsheet macros
- Data teams converting SQL or ETL pipelines between platforms
tags:
- case
- case/other
---
# Accelerating a Frontend Test Framework Migration with Coding Agents

**Problem shape:** Turn a large body of legacy-style automated tests into a new target style under the constraint that existing checks and a small team of reviewers must verify every change.

| | |
|---|---|
| Output / decision | Migrated test files submitted as pull requests, converting Enzyme tests to React Testing Library and passing typecheck, lint, tests and CI. |
| Built as | agent / multi-agent |
| Buyer | engineering manager / frontend platform lead |
| Binding constraint | Large volume of legacy code with human review capacity as the limit; agent quality depended on reliable tests and CI, current docs and good in-repo examples, and slow or flaky lint and CI tooling slowed iteration. |
| Deployment | production limited |
| Value metric | Migration completed in about 1.5 weeks of engineering time versus an estimated ~5 years at the prior pace; ~$11,000 model usage plus ~$1,000 infrastructure; the $6M manual-effort comparison is an unvalidated internal estimate. |
| SME transferability | 2/5: It is an internal engineering-productivity workflow that needs a mature codebase with good tests and CI and an engineering team to supervise agents, so it suits technical buyers rather than typical SMEs. |

**Could transfer to**
- Software agencies doing framework or language upgrades for clients
- IT teams migrating legacy scripts or spreadsheet macros
- Data teams converting SQL or ETL pipelines between platforms

**Techniques:** coding agents (Codex), parallel agents per directory, short goal-and-test-command prompts, repository examples as context, CI/lint/typecheck feedback loop, human PR review

Source: [asana](https://asana.com/inside-asana/migrating-off-enzyme-2-weeks) · back to [[case-matrix]]

## My notes

