---
title: Operating a Central MCP Control Plane for Enterprise AI Agents
company: uber
industry: Tech
year: 2026
source: zenml
url: https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 2
buyer: Head of developer platform / engineering productivity
techniques:
- MCP gateway and registry
- LLM-generated tool descriptions from Protobuf/Thrift
- PII redaction service
- tool-level scoping and static parameter overrides
- write-operation guardrails with logging
- PR-based deployment with security scanning
transfer_targets:
- Banks and insurers with many legacy internal APIs
- SaaS companies exposing product APIs to customer-built agents
- Healthcare IT teams governing agent access to records systems
tags:
- case
- case/agentic-workflow-automation
---
# Operating a Central MCP Control Plane for Enterprise AI Agents

**Problem shape:** Turn thousands of internal service interface definitions into governed, discoverable tool descriptions that automated agents can call safely under security, access and change-control requirements.

| | |
|---|---|
| Output / decision | A central registry and gateway of MCP tool descriptions generated from service interface definitions (Protobuf/Thrift), with scoped, access-controlled, redacted tool access for agents, plus pull-request-based deployment of those tool exposures. |
| Buyer | Head of developer platform / engineering productivity |
| Binding constraint | Governance and security across 10,000+ decentralized services: fragmented bespoke integrations, limited visibility into data access, PII exposure, and the risk of agents making rapid write calls to critical systems. |
| Deployment | production at scale |
| Value metric | 60,000 agent executions per week; 1,500+ active agents monthly; over 90% of 5,000+ engineers use AI tools monthly; Minions agent produces about 1,800 code changes per week and is used by 95% of engineers |
| SME transferability | 2/5: The gateway-and-registry pattern is valuable mainly for firms with many internal services and a platform team, so few SMEs have the scale to need it, although a lightweight managed MCP gateway with scoping and redaction could be packaged for them. |

**Could transfer to**
- Banks and insurers with many legacy internal APIs
- SaaS companies exposing product APIs to customer-built agents
- Healthcare IT teams governing agent access to records systems

**Techniques:** MCP gateway and registry, LLM-generated tool descriptions from Protobuf/Thrift, PII redaction service, tool-level scoping and static parameter overrides, write-operation guardrails with logging, PR-based deployment with security scanning

Source: [uber](https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/) · back to [[case-matrix]]

## My notes

