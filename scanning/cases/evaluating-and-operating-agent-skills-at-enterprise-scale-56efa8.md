---
title: Evaluating and Operating Agent Skills at Enterprise Scale
company: uber
industry: Tech
year: 2026
source: zenml
url: https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/
archetype: agentic workflow automation
modalities:
- text
- code
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: developer platform / engineering productivity lead
techniques:
- Markdown skill packaging with staged loading
- spec-to-skill compilation
- trajectory-based evals
- golden test cases with mocked tools
- sandboxed remote execution
- ablation tests
- OpenTelemetry usage telemetry
- tiered governance and linting
transfer_targets:
- software agencies managing shared AI coding-agent playbooks
- customer support operations maintaining LLM runbooks
- IT/managed service providers standardizing agent workflows across clients
tags:
- case
- case/agentic-workflow-automation
---
# Evaluating and Operating Agent Skills at Enterprise Scale

**Problem shape:** Turn a fast-growing catalog of reusable written agent instructions into a governed, measured, and regression-tested set of workflows under non-deterministic model behavior and multiple agent runtimes.

| | |
|---|---|
| Output / decision | Versioned, linted, evaluated agent skills distributed across agent clients, plus usage telemetry and quality signals that decide which skills to promote, revise, or retire. |
| Buyer | developer platform / engineering productivity lead |
| Binding constraint | Non-deterministic models and subjective quality judgments make evaluation imperfect; skills must stay reliable and portable across many agents, models, teams and environments, while telemetry avoids capturing prompts or file contents. |
| Deployment | production at scale |
| Value metric | Grew from 1 skill in Oct 2025 to more than 5,000 in about a year, with over 1 million skill invocations in a month; efficiency and quality gains for selected skills are reported without figures in the provided text. |
| SME transferability | 3/5: The pattern of spec-driven authoring, linting, evals and usage telemetry for reusable agent workflows applies to any team running coding agents, but the full platform assumes many authors, multiple agent clients and sandbox infrastructure that most small businesses lack. |

**Could transfer to**
- software agencies managing shared AI coding-agent playbooks
- customer support operations maintaining LLM runbooks
- IT/managed service providers standardizing agent workflows across clients

**Techniques:** Markdown skill packaging with staged loading, spec-to-skill compilation, trajectory-based evals, golden test cases with mocked tools, sandboxed remote execution, ablation tests, OpenTelemetry usage telemetry, tiered governance and linting

Source: [uber](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) · back to [[case-matrix]]

## My notes

