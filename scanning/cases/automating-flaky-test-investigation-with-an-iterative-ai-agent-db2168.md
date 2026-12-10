---
title: Automating Flaky-Test Investigation with an Iterative AI Agent
company: gumroad
industry: E-commerce
year: 2026
source: zenml
url: https://gianfrancopiana.com/blog/autoresearch-flaky-tests
archetype: agentic workflow automation
modalities:
- code
- text
deployment: production limited
sme_score: 3
buyer: engineering manager / head of engineering
techniques:
- iterative agent loop (propose, measure, keep or discard)
- autoresearch plugin
- CI-driven experiment evaluation
- file-based persistent state and ideas backlog
- resumable sessions
transfer_targets:
- SaaS/software agencies maintaining client codebases
- Mobile app development teams
- Data engineering teams with flaky pipeline checks
tags:
- case
- case/agentic-workflow-automation
---
# Automating Flaky-Test Investigation with an Iterative AI Agent

**Problem shape:** Turn a failing-intermittently automated check suite into a set of verified fixes under a slow, noisy pass/fail feedback loop that needs many repeated runs.

| | |
|---|---|
| Output / decision | Committed code changes and merged pull requests that fix intermittently failing tests, plus notes on root causes and discovered underlying bugs |
| Buyer | engineering manager / head of engineering |
| Binding constraint | Slow (~20 min) and noisy CI feedback; a single green run does not prove an intermittent failure is fixed, and the work is tedious so it gets deferred |
| Deployment | production limited |
| Value metric | Over one week: 206 commits, 94 CI runs, 13 merged PRs fixing 13 flaky tests, and one underlying file-ID remapping bug found (author-reported, not independently validated) |
| SME transferability | 3/5: Any small team with a CI pipeline and flaky tests could use a measure-and-iterate agent, but it requires a decent test suite, CI access and trust in agent-made commits, and the source gives no details on the model, safeguards or reliability statistics. |

**Could transfer to**
- SaaS/software agencies maintaining client codebases
- Mobile app development teams
- Data engineering teams with flaky pipeline checks

**Techniques:** iterative agent loop (propose, measure, keep or discard), autoresearch plugin, CI-driven experiment evaluation, file-based persistent state and ideas backlog, resumable sessions

Source: [gumroad](https://gianfrancopiana.com/blog/autoresearch-flaky-tests) · back to [[case-matrix]]

## My notes

