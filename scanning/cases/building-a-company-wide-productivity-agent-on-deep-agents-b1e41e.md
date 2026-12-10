---
title: Building a Company-Wide Productivity Agent on Deep Agents
company: stripe
industry: Finance
year: 2026
source: zenml
url: https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- tabular
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: Head of internal productivity / chief operating officer
techniques:
- Deep Agents harness (LangChain)
- tool-calling agent loop
- skills library with federated team ownership
- sandboxed Python execution
- virtual filesystem on S3 with sync in/out
- context summarization middleware
transfer_targets:
- Mid-size consultancies and agencies synthesizing client documents and data
- E-commerce operations teams running ad-hoc analytics and reporting
- Professional services firms drafting deliverables from internal knowledge
tags:
- case
- case/agentic-workflow-automation
---
# Building a Company-Wide Productivity Agent on Deep Agents

**Problem shape:** Turn employees' plain-language requests plus scattered internal documents, chats and data into finished analyses, documents and dashboards under security, governance and context-length limits.

| | |
|---|---|
| Output / decision | Persistent artifacts such as reports, dashboards, charts, documents and synthesized answers produced in a chat session, with iterative revision. |
| Buyer | Head of internal productivity / chief operating officer |
| Binding constraint | Safely connecting a general agent to many internal systems for non-engineers (security, sandboxed code execution, governance), while keeping long-session context manageable and skill selection reliable as the catalog grows to over 1,000 skills. |
| Deployment | production at scale |
| Value metric | 83% of employees use it weekly; more than 60,000 sessions; quarterly adoption target reached within a week of open preview (company-reported adoption only, no quality or productivity measures) |
| SME transferability | 3/5: The pattern of a chat agent with sandboxed code, file persistence and reusable skills over company data is packageable for SMEs, but the value depends on integrations with Slack, Google Workspace and data warehouses, plus governance, which is hard to do generically. |

**Could transfer to**
- Mid-size consultancies and agencies synthesizing client documents and data
- E-commerce operations teams running ad-hoc analytics and reporting
- Professional services firms drafting deliverables from internal knowledge

**Techniques:** Deep Agents harness (LangChain), tool-calling agent loop, skills library with federated team ownership, sandboxed Python execution, virtual filesystem on S3 with sync in/out, context summarization middleware

Source: [stripe](https://www.langchain.com/blog/how-stripe-built-their-knowledge-ai-platform-on-deep-agents) · back to [[case-matrix]]

## My notes

