---
title: AI-Native Investment Research with Governed Per-Query Data Purchasing
company: heurist_finance
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-heurist-finance-built-an-ai-native-investment-workbench-on-amazon-bedrock-agentcore/
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- tabular
- documents/PDF
- time-series/sensor
deployment: production limited
sme_score: 2
buyer: retail investor (product operated by a fintech product/engineering lead)
techniques:
- tool-using agent orchestration (Strands)
- Claude on Bedrock
- cross-session agent memory
- sandboxed code execution
- per-query x402 stablecoin payments with spending caps
- guardrails and observability tracing
transfer_targets:
- Market research or competitive intelligence for consultancies
- Legal research firms buying per-document access to paid databases
- Procurement or sourcing analysts purchasing paid supplier data
tags:
- case
- case/conversation-and-support
---
# AI-Native Investment Research with Governed Per-Query Data Purchasing

**Problem shape:** Turn a user's personal holdings plus a natural-language question into a data-backed, personalized analysis with charts, buying paid data on demand under a spending cap and audit trail.

| | |
|---|---|
| Output / decision | Personalized investment research answers with computed analyses, charts, scenario/backtest results, and portfolio monitoring, grounded in per-query purchased premium data. |
| Built as | agent / multi-agent |
| Buyer | retail investor (product operated by a fintech product/engineering lead) |
| Binding constraint | Autonomous spending and handling of sensitive portfolio data needed strict governance: identity isolation, session spending caps, secret handling, prompt-injection defenses, and full audit traces. |
| Deployment | production limited |
| Value metric | Estimated ~80% reduction in agent-system engineering effort (vendor/customer-reported, not independently validated) |
| SME transferability | 2/5: The pattern of pay-per-query data access with spending caps is interesting, but it depends on crypto payment rails, premium data providers, and a managed agent platform with engineering setup, so it is not an easy off-the-shelf SME product. |

**Could transfer to**
- Market research or competitive intelligence for consultancies
- Legal research firms buying per-document access to paid databases
- Procurement or sourcing analysts purchasing paid supplier data

**Techniques:** tool-using agent orchestration (Strands), Claude on Bedrock, cross-session agent memory, sandboxed code execution, per-query x402 stablecoin payments with spending caps, guardrails and observability tracing

Source: [heurist_finance](https://aws.amazon.com/blogs/machine-learning/how-heurist-finance-built-an-ai-native-investment-workbench-on-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

