---
title: Agentic Disaster Recovery Orchestration for Production Failover
company: intuit
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-intuit-built-an-agentic-disaster-recovery-assistant-with-amazon-bedrock/
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- web/app interactions
deployment: production limited
sme_score: 2
buyer: Site reliability / platform engineering manager
techniques:
- tool-use agent loop with typed skills
- Markdown/YAML skill definitions compiled to tool specs
- Amazon Bedrock Converse API with Guardrails
- circuit-breaker and stop-reason handling
- MCP integration for IDE
- human-in-the-loop approvals
transfer_targets:
- IT operations / managed service providers running client infrastructure
- Hospital or healthcare IT teams handling downtime procedures
- Manufacturing or logistics operations running incident runbooks
tags:
- case
- case/multi-step-back-office-automation
---
# Agentic Disaster Recovery Orchestration for Production Failover

**Problem shape:** Turn plain-language requests to switch critical systems to backup infrastructure into policy-checked, audited operations executed by deterministic code under high-stakes incident pressure.

| | |
|---|---|
| Output / decision | Selected operational skill and validated tool calls (asset resolution, workflow selection, readiness and policy checks, change record, failover execution, status monitoring) invoked against audited orchestration APIs |
| Built as | agent / multi-agent |
| Buyer | Site reliability / platform engineering manager |
| Binding constraint | High-stakes production actions require safety, policy compliance (e.g. change freezes), auditability and human approval, so the model is limited to deciding what to do while deterministic code handles how. |
| Deployment | production limited |
| Value metric | EWOK-supported failovers reduced from several hours to about 20 minutes (attributed to the deterministic platform, not the agent); no agent-specific accuracy or incident metrics provided |
| SME transferability | 2/5: The pattern of an LLM choosing typed skills with deterministic gated executors is reusable, but it depends on a mature orchestration platform, runbooks and an engineering team, which most SMEs lack. |

**Could transfer to**
- IT operations / managed service providers running client infrastructure
- Hospital or healthcare IT teams handling downtime procedures
- Manufacturing or logistics operations running incident runbooks

**Techniques:** tool-use agent loop with typed skills, Markdown/YAML skill definitions compiled to tool specs, Amazon Bedrock Converse API with Guardrails, circuit-breaker and stop-reason handling, MCP integration for IDE, human-in-the-loop approvals

Source: [intuit](https://aws.amazon.com/blogs/machine-learning/how-intuit-built-an-agentic-disaster-recovery-assistant-with-amazon-bedrock/) · back to [[case-matrix]]

## My notes

