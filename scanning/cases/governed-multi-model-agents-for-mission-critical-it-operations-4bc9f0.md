---
title: Governed Multi-Model Agents for Mission-Critical IT Operations
company: dxc_technology
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-dxc-technology-built-a-multi-model-ai-substrate-on-amazon-bedrock/
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- time-series/sensor
- tabular
- documents/PDF
deployment: production at scale
sme_score: 2
buyer: IT operations manager / managed services delivery lead
techniques:
- supervisor and capability multi-agent orchestration (LangGraph)
- multi-model routing via Bedrock
- RAG over runbooks and ITSM data
- persona-based authority tiers with human approval
- Bedrock Guardrails
- pre-production model evaluation suites
transfer_targets:
- Managed service providers running IT for many small clients
- Hospital or bank internal IT help desks
- Industrial facilities running OT/SCADA maintenance operations
tags:
- case
- case/multi-step-back-office-automation
---
# Governed Multi-Model Agents for Mission-Critical IT Operations

**Problem shape:** Turn operational alerts and incident tickets into diagnosed root causes and human-approved remediation actions under strict authorization, audit and data-residency constraints.

| | |
|---|---|
| Output / decision | Incident diagnosis plus a proposed execution plan that an engineer approves before the agent runs it, with an action-level audit record. |
| Built as | agent / multi-agent |
| Buyer | IT operations manager / managed services delivery lead |
| Binding constraint | Agents must not take uncontrolled action on production systems in regulated environments, so authorization tiers, human approval, auditability and private network paths are required. |
| Deployment | production at scale |
| Value metric | Vendor-reported average 95% reduction in resolution time across 56 measured use cases, and diagnostic accuracy of at least 92% against senior engineer judgment (no methodology given). |
| SME transferability | 2/5: The pattern of read-only agents with approval gates is reusable, but it relies on deep integration with ITSM, infrastructure and decades of curated runbooks, and needs a technical buyer plus a cloud and Kubernetes setup, which is hard for typical SMEs. |

**Could transfer to**
- Managed service providers running IT for many small clients
- Hospital or bank internal IT help desks
- Industrial facilities running OT/SCADA maintenance operations

**Techniques:** supervisor and capability multi-agent orchestration (LangGraph), multi-model routing via Bedrock, RAG over runbooks and ITSM data, persona-based authority tiers with human approval, Bedrock Guardrails, pre-production model evaluation suites

Source: [dxc_technology](https://aws.amazon.com/blogs/machine-learning/how-dxc-technology-built-a-multi-model-ai-substrate-on-amazon-bedrock/) · back to [[case-matrix]]

## My notes

