---
title: Operating Coding Agents with Cost-per-Task Evaluation and Production Monitoring
company: airbnb
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-airbnb-uses-cost-per-task-to-operate-coding-agents-on-amazon-bedrock/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- time-series/sensor
- tabular
deployment: production at scale
sme_score: 2
buyer: Head of developer platform / AI engineering lead
techniques:
- task-level agent evals in sandboxes
- LLM-as-judge rubric grading
- cost-per-task pricing incl. cache tokens
- LLM gateway with reasoning-effort ceiling
- CloudWatch runtime monitoring
- cost-allocation tagging
transfer_targets:
- Software consultancies running coding agents
- Customer support teams choosing LLMs for ticket handling
- Finance or legal teams comparing LLMs for document workflows
tags:
- case
- case/other
---
# Operating Coding Agents with Cost-per-Task Evaluation and Production Monitoring

**Problem shape:** Turn a stream of new candidate AI models and settings into a go/no-go default choice and spend plan, under a cost-per-completed-task budget and limited capacity.

| | |
|---|---|
| Output / decision | Default model and reasoning-effort ceiling for coding agents, with cost, capacity and rollout decisions based on eval scores, cost per task and production metrics |
| Built as | agent / multi-agent |
| Buyer | Head of developer platform / AI engineering lead |
| Binding constraint | Frequent model releases change quality, token use, latency and capacity, and public benchmarks don't predict performance on internal tasks, so evals must be fast, representative and cost-aware (rubric design for model graders is the hardest part). |
| Deployment | production at scale |
| Value metric | Eval suite yields a deployment decision overnight; after moving heavy users to a newer model, spend on the main model fell to about one-seventh in the first full week with roughly the same request volume (self-reported, not independently verified). |
| SME transferability | 2/5: It only pays off for organisations running coding agents at scale through an internal gateway with an in-house platform team and custom eval suites, so SMEs could not buy it off the shelf. |

**Could transfer to**
- Software consultancies running coding agents
- Customer support teams choosing LLMs for ticket handling
- Finance or legal teams comparing LLMs for document workflows

**Techniques:** task-level agent evals in sandboxes, LLM-as-judge rubric grading, cost-per-task pricing incl. cache tokens, LLM gateway with reasoning-effort ceiling, CloudWatch runtime monitoring, cost-allocation tagging

Source: [airbnb](https://aws.amazon.com/blogs/machine-learning/how-airbnb-uses-cost-per-task-to-operate-coding-agents-on-amazon-bedrock/) · back to [[case-matrix]]

## My notes

