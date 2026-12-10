---
title: Accelerating a Frontend Test Framework Migration with Coding Agents
company: asana
industry: Tech
year: 2026
source: zenml
url: https://asana.com/inside-asana/migrating-off-enzyme-2-weeks
archetype: agentic workflow automation
modalities:
- code
deployment: production limited
sme_score: 4
buyer: VP/Head of engineering (or frontend platform lead)
techniques:
- coding agents (OpenAI Codex)
- short goal-and-test-command prompts
- parallel agents per directory
- repository examples and conventions as context
- CI/lint/typecheck feedback loop
- human PR review
transfer_targets:
- Agencies and software shops migrating legacy frameworks or library versions for clients
- Data/analytics teams converting legacy SQL or ETL scripts to a new stack
- IT teams moving internal scripts and automations to a new language or platform
tags:
- case
- case/agentic-workflow-automation
---
# Accelerating a Frontend Test Framework Migration with Coding Agents

**Problem shape:** Turn a large backlog of code written in a deprecated style into the preferred style under the constraint that existing automated checks must still pass and humans review the output.

| | |
|---|---|
| Output / decision | Migrated frontend test files (pull requests converting Enzyme tests to React Testing Library) that pass typecheck, lint, tests and CI, ready for engineer review and merge. |
| Buyer | VP/Head of engineering (or frontend platform lead) |
| Binding constraint | Large volume of repetitive manual conversion work (estimated ~5 years at the prior pace), with the need for correctness enforced by reliable tests/CI, current repo documentation, and good in-repo examples; slow or flaky lint/CI tooling and stale guidance slowed agents. |
| Deployment | production limited |
| Value metric | Migration completed in ~1.5 weeks of engineering time vs ~5 years estimated at the prior pace; ~$11,000 model usage plus ~$1,000 infrastructure; the $6M manual-effort comparison is an internal rough estimate, not validated. |
| SME transferability | 4/5: Any small or mid-size team with a test suite and CI can point off-the-shelf coding agents at a well-defined migration, though success depends on having reliable tests, current docs and good examples in the repo. |

**Could transfer to**
- Agencies and software shops migrating legacy frameworks or library versions for clients
- Data/analytics teams converting legacy SQL or ETL scripts to a new stack
- IT teams moving internal scripts and automations to a new language or platform

**Techniques:** coding agents (OpenAI Codex), short goal-and-test-command prompts, parallel agents per directory, repository examples and conventions as context, CI/lint/typecheck feedback loop, human PR review

Source: [asana](https://asana.com/inside-asana/migrating-off-enzyme-2-weeks) · back to [[case-matrix]]

## My notes

