---
title: Operating a Central MCP Control Plane for Enterprise AI Agents
company: uber
industry: Tech
year: 2026
source: zenml
url: https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: Head of platform engineering / AI platform lead
techniques:
- MCP gateway and registry
- LLM-generated tool descriptions from IDL
- PR-based deployment with security scanning
- PII redaction of tool outputs
- tool-level scoping and static parameter overrides
- write-blocking guardrails
transfer_targets:
- Large banks with many internal APIs
- Telecom operators
- Large enterprise IT / platform teams
tags:
- case
- case/other
---
# Operating a Central MCP Control Plane for Enterprise AI Agents

**Problem shape:** Turn a large set of heterogeneous internal service interfaces into a governed, discoverable tool catalogue that many automated agents can call safely under security and change-control requirements.

| | |
|---|---|
| Output / decision | A central registry and gateway of MCP tool descriptions (LLM-generated from Protobuf/Thrift definitions) with access scoping, redaction and guardrails, which agents use to call internal services. |
| Built as | agent / multi-agent |
| Buyer | Head of platform engineering / AI platform lead |
| Binding constraint | Security, data governance and consistency across more than 10,000 services; teams were building bespoke integrations with no visibility into data access and no way to find vetted tools. |
| Deployment | production at scale |
| Value metric | 60,000 agent executions per week; over 1,500 active agents monthly; over 90% of 5,000+ engineers use AI tools monthly; Minions produces about 1,800 code changes per week and is used by 95% of engineers. |
| SME transferability | 1/5: It only makes sense for an organisation with thousands of internal services and many agent-building teams, and the buyer is an engineering platform team, so small and mid businesses have little need for it. |

**Could transfer to**
- Large banks with many internal APIs
- Telecom operators
- Large enterprise IT / platform teams

**Techniques:** MCP gateway and registry, LLM-generated tool descriptions from IDL, PR-based deployment with security scanning, PII redaction of tool outputs, tool-level scoping and static parameter overrides, write-blocking guardrails

Source: [uber](https://aaif.io/blog/how-uber-runs-60000-ai-agent-tasks-per-week-with-mcp/) · back to [[case-matrix]]

## My notes

