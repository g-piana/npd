---
title: Governed AI Enablement for a Banking Internal Developer Platform
company: dkb
industry: Finance
year: 2026
source: zenml
url: https://www.infoq.com/presentations/ai-platform-engineering-roundtable/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering-presentations
archetype: agentic workflow automation
modalities:
- text
- code
- documents/PDF
- web/app interactions
deployment: unclear
sme_score: 3
buyer: head of platform engineering / internal developer platform lead
techniques:
- internal MCP servers
- organization-specific agent skills
- tool-grounded generation over approved Terraform module catalog
- least-privilege sandboxing and AWS SCPs
- deterministic CI/CD gates with human-in-the-loop
- agent-based repo and account analysis
transfer_targets:
- Software teams at insurers or healthcare providers with compliance-heavy IT
- Managed service providers maintaining many client cloud accounts
- Mid-size SaaS companies with platform or DevOps teams
tags:
- case
- case/agentic-workflow-automation
---
# Governed AI Enablement for a Banking Internal Developer Platform

**Problem shape:** Turn developer requests and scattered internal knowledge into approved, standards-compliant infrastructure code and answers under strict security, audit and least-privilege controls.

| | |
|---|---|
| Output / decision | Organization-conformant infrastructure-as-code and pull requests, first-line developer answers, log interpretations and repository/account analyses, all gated by deterministic deployment controls and human-defined intent. |
| Buyer | head of platform engineering / internal developer platform lead |
| Binding constraint | Compliance, security and auditability: agents must use only approved modules and conventions with least privilege, while faster code generation shifts bottlenecks to security review, CI/CD capacity and governance. |
| Deployment | unclear |
| Value metric | not stated |
| SME transferability | 3/5: The pattern of exposing approved internal standards to coding agents via skills/MCP and gating output with policy checks is reusable by smaller engineering teams, but the source is a roundtable describing strategic direction with no measured DKB results, and the value depends on having a mature platform and many repos to start with. |

**Could transfer to**
- Software teams at insurers or healthcare providers with compliance-heavy IT
- Managed service providers maintaining many client cloud accounts
- Mid-size SaaS companies with platform or DevOps teams

**Techniques:** internal MCP servers, organization-specific agent skills, tool-grounded generation over approved Terraform module catalog, least-privilege sandboxing and AWS SCPs, deterministic CI/CD gates with human-in-the-loop, agent-based repo and account analysis

Source: [dkb](https://www.infoq.com/presentations/ai-platform-engineering-roundtable/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=AI%2C+ML+%26+Data+Engineering-presentations) · back to [[case-matrix]]

## My notes

