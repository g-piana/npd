---
title: Measuring Coding-Agent Acceleration in AI Research
company: openai
industry: Research & Academia
year: 2026
source: zenml
url: https://openai.com/index/research-acceleration-jagged-frontier/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- tabular
- time-series/sensor
deployment: production at scale
sme_score: 2
buyer: head of research / engineering productivity lead
techniques:
- coding agents (Codex)
- agent usage telemetry
- agent-workday metric
- staged delegation with human quality gate
- researcher surveys and interviews
- LLM-assisted data inspection
transfer_targets:
- software engineering teams in mid-size tech companies
- data science and analytics departments
- quantitative research teams in finance
tags:
- case
- case/other
---
# Measuring Coding-Agent Acceleration in AI Research

**Problem shape:** Turn logs of agent usage, task success estimates, and researcher surveys into an assessment of whether delegating coding and analysis work to AI agents speeds up a team's output, under the constraint that activity metrics cannot prove causation.

| | |
|---|---|
| Output / decision | A measurement report on agent adoption, task-level success rates and perceived acceleration, used to decide where to delegate work to coding agents and where to keep humans in the loop. |
| Built as | agent / multi-agent |
| Buyer | head of research / engineering productivity lead |
| Binding constraint | Activity and spend metrics do not establish causal speedup. Agent performance varies sharply by task, and human review and judgment are still needed to check output quality. Usage metrics are confounded by pricing, harness changes and model changes. |
| Deployment | production at scale |
| Value metric | Median daily agent usage per researcher of about $2,400 API-equivalent in October, up from $1,500 in September. Average agent workdays per researcher per day rose from 0.5 to 5.7. Agent use was about 2% of total research compute. Interviewees reported an evaluation porting task dropping from roughly 1.5-2 weeks to about 1 to a few days. |
| SME transferability | 2/5: The measurement approach (usage telemetry plus surveys) is generic, but the system is an internal study of a frontier AI lab's own research workflows, needing in-house engineering teams and agent infrastructure at scale, so it is not a product an SME would buy from an ad. |

**Could transfer to**
- software engineering teams in mid-size tech companies
- data science and analytics departments
- quantitative research teams in finance

**Techniques:** coding agents (Codex), agent usage telemetry, agent-workday metric, staged delegation with human quality gate, researcher surveys and interviews, LLM-assisted data inspection

Source: [openai](https://openai.com/index/research-acceleration-jagged-frontier/) · back to [[case-matrix]]

## My notes

