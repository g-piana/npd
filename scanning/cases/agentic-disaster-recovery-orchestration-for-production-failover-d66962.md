---
title: Agentic Disaster Recovery Orchestration for Production Failover
company: intuit
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-intuit-built-an-agentic-disaster-recovery-assistant-with-amazon-bedrock/
archetype: agentic workflow automation
modalities:
- text
- code
- web/app interactions
deployment: production limited
sme_score: 3
buyer: Head of site reliability / platform engineering (on-call engineering manager)
techniques:
- LLM tool use via Bedrock Converse API
- Versioned Markdown/YAML skills compiled to typed tool schemas
- Self-managed agent loop with circuit breakers and stop-reason handling
- Bedrock Guardrails
- MCP integration for IDE access
- Human-in-the-loop approvals and policy gates
transfer_targets:
- Managed service providers running client IT runbooks
- Healthcare IT on-call and downtime procedures
- Logistics or e-commerce operations teams handling incident playbooks
tags:
- case
- case/agentic-workflow-automation
---
# Agentic Disaster Recovery Orchestration for Production Failover

**Problem shape:** Turn a plain-language request to move a running service to a backup location into a validated, policy-checked, audited execution of a predefined recovery procedure under high-stakes incident pressure and change-control rules.

| | |
|---|---|
| Output / decision | A selected typed operational skill and workflow invocation (asset resolution, readiness check, policy validation, change record, failover execution, status monitoring) carried out through audited deterministic APIs, with human approval for judgment calls. |
| Buyer | Head of site reliability / platform engineering (on-call engineering manager) |
| Binding constraint | High-stakes production actions that demand safety, auditability, and policy compliance, plus reliance on runbooks and the tribal knowledge of experienced on-call engineers under incident pressure; the model must be kept from generating arbitrary commands. |
| Deployment | production limited |
| Value metric | EWOK-supported failovers reduced from several hours to about 20 minutes (attributed to the deterministic EWOK platform, not the agent); teams had used the agent for eight months, with no independent accuracy, cost, or failure-rate measurements. |
| SME transferability | 3/5: The 'LLM picks a typed skill, deterministic code executes it, policy gates and humans approve' pattern generalises to any ops runbook automation, but it presupposes an existing orchestration platform with audited APIs that most small businesses lack. |

**Could transfer to**
- Managed service providers running client IT runbooks
- Healthcare IT on-call and downtime procedures
- Logistics or e-commerce operations teams handling incident playbooks

**Techniques:** LLM tool use via Bedrock Converse API, Versioned Markdown/YAML skills compiled to typed tool schemas, Self-managed agent loop with circuit breakers and stop-reason handling, Bedrock Guardrails, MCP integration for IDE access, Human-in-the-loop approvals and policy gates

Source: [intuit](https://aws.amazon.com/blogs/machine-learning/how-intuit-built-an-agentic-disaster-recovery-assistant-with-amazon-bedrock/) · back to [[case-matrix]]

## My notes

