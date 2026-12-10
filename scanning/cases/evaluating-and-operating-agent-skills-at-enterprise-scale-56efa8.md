---
title: Evaluating and Operating Agent Skills at Enterprise Scale
company: uber
industry: Tech
year: 2026
source: zenml
url: https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: Head of developer platform / AI engineering platform lead
techniques:
- Markdown agent skills with staged loading
- Spec-to-skill compilation and linting
- Trajectory-based evals with golden cases
- Ablation tests
- Remote sandbox execution for evals
- OpenTelemetry usage telemetry
- Tiered governance
transfer_targets:
- Large software or platform engineering organizations
- Enterprise IT / internal automation teams
- AI consultancies managing client agent libraries
tags:
- case
- case/other
---
# Evaluating and Operating Agent Skills at Enterprise Scale

**Problem shape:** Turn thousands of reusable written agent workflows into a governed, measured and continuously tested catalog under non-deterministic model behaviour and many different agent clients.

| | |
|---|---|
| Output / decision | Versioned, linted, evaluated agent skills distributed across agent platforms, plus usage telemetry and quality signals that decide whether to release, revise, promote or retire each skill. |
| Built as | agent / multi-agent |
| Buyer | Head of developer platform / AI engineering platform lead |
| Binding constraint | Non-deterministic models and subjective judgments make evaluation imperfect; quality, portability and efficiency must be kept across thousands of skills, models and agent clients without leaking prompts or file contents. |
| Deployment | production at scale |
| Value metric | Grew from 1 skill to more than 5,000 in about a year, with over 1 million skill invocations in a month |
| SME transferability | 1/5: It only makes sense for a large engineering organization running thousands of internal agent skills across multiple coding agents and sandbox infrastructure, so SMEs have no comparable need. |

**Could transfer to**
- Large software or platform engineering organizations
- Enterprise IT / internal automation teams
- AI consultancies managing client agent libraries

**Techniques:** Markdown agent skills with staged loading, Spec-to-skill compilation and linting, Trajectory-based evals with golden cases, Ablation tests, Remote sandbox execution for evals, OpenTelemetry usage telemetry, Tiered governance

Source: [uber](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/) · back to [[case-matrix]]

## My notes

