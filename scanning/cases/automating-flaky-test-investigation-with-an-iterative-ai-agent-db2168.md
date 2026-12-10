---
title: Automating Flaky-Test Investigation with an Iterative AI Agent
company: gumroad
industry: E-commerce
year: 2026
source: zenml
url: https://gianfrancopiana.com/blog/autoresearch-flaky-tests
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
deployment: production limited
sme_score: 2
buyer: engineering manager / software developer
techniques:
- iterative agent loop
- autoresearch plugin
- CI-as-evaluator
- persistent file-based state and ideas backlog
- experiment keep/reject on measured results
transfer_targets:
- Software agencies maintaining client web apps
- Mobile app development teams
- Data engineering teams with flaky pipeline tests
tags:
- case
- case/multi-step-back-office-automation
---
# Automating Flaky-Test Investigation with an Iterative AI Agent

**Problem shape:** Turn an intermittently failing automated check suite into a set of verified fixes under a slow, noisy pass/fail feedback loop.

| | |
|---|---|
| Output / decision | Committed code changes and merged pull requests that fix flaky tests, plus notes on root causes and discovered bugs. |
| Built as | agent / multi-agent |
| Buyer | engineering manager / software developer |
| Binding constraint | Slow (~20 min) and noisy CI feedback, where a single green run does not prove an intermittent failure is fixed; also unspecified safeguards on agent code changes. |
| Deployment | production limited |
| Value metric | In one week: 206 commits, 94 CI runs, 13 merged PRs fixing 13 flaky tests, plus one file-ID remapping bug found (author-reported, not independently validated). |
| SME transferability | 2/5: It only helps teams that have a substantial codebase, a CI pipeline and engineers able to review agent PRs, which is a narrow technical buyer and not something a typical SME owner would buy from an ad. |

**Could transfer to**
- Software agencies maintaining client web apps
- Mobile app development teams
- Data engineering teams with flaky pipeline tests

**Techniques:** iterative agent loop, autoresearch plugin, CI-as-evaluator, persistent file-based state and ideas backlog, experiment keep/reject on measured results

Source: [gumroad](https://gianfrancopiana.com/blog/autoresearch-flaky-tests) · back to [[case-matrix]]

## My notes

