---
title: Securing Multi-Tenant AI-Generated Code Execution
company: benchling
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-benchling-secured-multi-tenant-ai-agents-with-amazon-bedrock-agentcore/
archetype: other
architecture: other
ai_tooling: true
modalities:
- code
- tabular
- web/app interactions
deployment: production at scale
sme_score: 2
buyer: Head of platform security / engineering lead at a life sciences software company
techniques:
- Managed sandboxed code interpreter (Bedrock AgentCore)
- Separate AWS account isolation
- VPC with no internet or NAT egress
- Route 53 DNS Firewall deny/allow/default-deny
- VPC endpoint policies
- Per-job STS temporary credentials
transfer_targets:
- Fintech SaaS platforms running customer-defined analytics scripts
- Data analytics and BI vendors offering AI-generated queries or notebooks
- Education and coding-assessment platforms executing student or user code
tags:
- case
- case/other
---
# Securing Multi-Tenant AI-Generated Code Execution

**Problem shape:** Turn untrusted, machine-generated code from many separate customers into safely executed results under strict tenant isolation and no-data-exfiltration constraints.

| | |
|---|---|
| Output / decision | Isolated, ephemeral execution of AI-generated scientific code that returns computed results while granting each job access only to its own tenant's data. |
| Built as | other |
| Buyer | Head of platform security / engineering lead at a life sciences software company |
| Binding constraint | Security and compliance: preventing cross-tenant data access and exfiltration (including DNS tunneling) from untrusted code without per-tenant IAM role sprawl or exposing the production account. |
| Deployment | production at scale |
| Value metric | 600+ execution sessions per day across 250+ tenants per week; zero reported security incidents or cross-tenant data leakage since April 2026 deployment (vendor-reported) |
| SME transferability | 2/5: This is infrastructure security hardening for a multi-tenant platform on AWS that needs an in-house cloud engineering team, so it is not something an SME owner would buy from an ad; it only suits software vendors running agent-generated code for many customers. |

**Could transfer to**
- Fintech SaaS platforms running customer-defined analytics scripts
- Data analytics and BI vendors offering AI-generated queries or notebooks
- Education and coding-assessment platforms executing student or user code

**Techniques:** Managed sandboxed code interpreter (Bedrock AgentCore), Separate AWS account isolation, VPC with no internet or NAT egress, Route 53 DNS Firewall deny/allow/default-deny, VPC endpoint policies, Per-job STS temporary credentials

Source: [benchling](https://aws.amazon.com/blogs/machine-learning/how-benchling-secured-multi-tenant-ai-agents-with-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

