---
title: Securing Multi-Tenant AI-Generated Code Execution
company: benchling
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-benchling-secured-multi-tenant-ai-agents-with-amazon-bedrock-agentcore/
archetype: agentic workflow automation
modalities:
- code
- tabular
- documents/PDF
deployment: production at scale
sme_score: 3
buyer: Head of security / platform engineering lead at a life sciences software vendor
techniques:
- Managed code interpreter sandbox (Bedrock AgentCore)
- Separate AWS account for untrusted code
- No-internet VPC with restricted VPC endpoints
- DNS firewall default-deny
- Per-job temporary STS credentials
- gVisor container isolation (pre-existing layer)
transfer_targets:
- Financial analytics SaaS offering AI-written data analysis on client data
- Legal or e-discovery platforms running AI-generated processing scripts
- Analytics/BI vendors with natural-language-to-code features for multiple customers
tags:
- case
- case/agentic-workflow-automation
---
# Securing Multi-Tenant AI-Generated Code Execution

**Problem shape:** Turn untrusted, machine-written analysis code from many separate customers into safely executed results under strict per-customer data isolation and no data-exfiltration paths.

| | |
|---|---|
| Output / decision | Sandboxed execution results (calculations and data analyses) from AI-generated scientific code, run in ephemeral sessions with access limited to the dispatching tenant's data. |
| Buyer | Head of security / platform engineering lead at a life sciences software vendor |
| Binding constraint | Compliance and security: preventing cross-tenant data access and exfiltration (including DNS tunneling) across thousands of tenants without per-tenant IAM role sprawl or exposing the production account. |
| Deployment | production at scale |
| Value metric | 600+ execution sessions per day across 250+ tenants per week; zero reported security incidents or cross-tenant data leakage since early April 2026 (vendor-reported). |
| SME transferability | 3/5: Any SaaS vendor letting an LLM run code on customer data faces this problem and the pattern relies on managed cloud services, but it requires cloud security expertise and is more of an infrastructure blueprint than a packaged product. |

**Could transfer to**
- Financial analytics SaaS offering AI-written data analysis on client data
- Legal or e-discovery platforms running AI-generated processing scripts
- Analytics/BI vendors with natural-language-to-code features for multiple customers

**Techniques:** Managed code interpreter sandbox (Bedrock AgentCore), Separate AWS account for untrusted code, No-internet VPC with restricted VPC endpoints, DNS firewall default-deny, Per-job temporary STS credentials, gVisor container isolation (pre-existing layer)

Source: [benchling](https://aws.amazon.com/blogs/machine-learning/how-benchling-secured-multi-tenant-ai-agents-with-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

