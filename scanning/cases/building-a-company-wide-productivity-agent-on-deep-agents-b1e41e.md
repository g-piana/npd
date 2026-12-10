---
title: Building a Company-Wide Productivity Agent on Deep Agents
company: stripe
industry: Finance
year: 2026
source: zenml
url: https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- documents/PDF
- tabular
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: Head of internal productivity / COO or IT leader
techniques:
- Deep Agents harness
- skills catalog
- sandboxed code execution
- virtual filesystem on S3
- context summarization middleware
- MCP/internal tool integration
transfer_targets:
- Mid-size professional services firms needing an internal knowledge and reporting assistant
- E-commerce operations teams analysing sales and support data
- Accounting and bookkeeping firms synthesizing client documents and data
tags:
- case
- case/conversation-and-support
---
# Building a Company-Wide Productivity Agent on Deep Agents

**Problem shape:** Turn employees' plain-language requests and scattered internal data and documents into finished analyses, reports and dashboards under security, governance and large-tool-catalog constraints.

| | |
|---|---|
| Output / decision | Chat answers plus persistent artifacts (reports, documents, charts, dashboards, deal prep) produced from internal data sources and files. |
| Built as | agent / multi-agent |
| Buyer | Head of internal productivity / COO or IT leader |
| Binding constraint | Selecting among a growing catalog of 1,000+ skills, enterprise security and governance for sandboxed code execution, and keeping long-session context manageable. |
| Deployment | production at scale |
| Value metric | 83% of employees use it weekly; 60,000+ sessions; quarterly adoption target hit within one week of open preview (adoption only, no quality or productivity measurement). |
| SME transferability | 3/5: An internal assistant over company data (Slack, Google Workspace, warehouse) with code-running analytics is a sellable idea, but this build relies on an in-house engineering team, custom skills from many teams, and security integration, so an SME would need a packaged product with setup. |

**Could transfer to**
- Mid-size professional services firms needing an internal knowledge and reporting assistant
- E-commerce operations teams analysing sales and support data
- Accounting and bookkeeping firms synthesizing client documents and data

**Techniques:** Deep Agents harness, skills catalog, sandboxed code execution, virtual filesystem on S3, context summarization middleware, MCP/internal tool integration

Source: [stripe](https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents) · back to [[case-matrix]]

## My notes

