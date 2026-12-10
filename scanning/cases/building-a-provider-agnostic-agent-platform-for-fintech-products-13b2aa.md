---
title: Building a Provider-Agnostic Agent Platform for Fintech Products
company: ramp
industry: Finance
year: 2026
source: zenml
url: https://builders.ramp.com/post/building-laminar
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- code
- web/app interactions
- tabular
deployment: production at scale
sme_score: 2
buyer: VP of Engineering / head of platform engineering
techniques:
- durable workflow execution (Temporal)
- provider-agnostic LLM abstraction
- sandbox-as-a-tool
- subagents
- MCP connectors
- session compaction
- human-in-the-loop approvals
- agent-first observability
transfer_targets:
- Insurance operations teams running claims-processing agents
- Software companies with multiple embedded AI features needing a shared runtime
- Healthcare administration (prior-auth and billing document agents)
tags:
- case
- case/agentic-workflow-automation
---
# Building a Provider-Agnostic Agent Platform for Fintech Products

**Problem shape:** Turn a growing set of one-off LLM agent prototypes into a single durable, observable runtime that can run interactive and long-running tasks, calling tools and sandboxes under human approval, without being locked to one model vendor.

| | |
|---|---|
| Output / decision | A shared managed agent runtime that executes agent loops (tool calls, subagents, sandboxed code, streaming replies, approvals) and produces resolved support answers, extracted and coded invoice line items, code changes, and long-horizon task results. |
| Buyer | VP of Engineering / head of platform engineering |
| Binding constraint | Reliability and consistency across heterogeneous agent workloads: agents had to survive deployments and failures, stay provider-agnostic, keep latency low, and remain debuggable, while a fragmented mix of SDKs, vendor APIs, and in-house frameworks gave inconsistent developer and product experience. |
| Deployment | production at scale |
| Value metric | First version built in six weeks; five months later all of the company's agentic products ran on the platform (company-reported, no performance, cost or quality metrics). |
| SME transferability | 2/5: The pattern of durable orchestration, sandboxes and provider abstraction is valuable, but building and owning a custom agent harness with on-call engineering is only practical for larger engineering orgs, and SMBs would rather buy managed agent platforms. |

**Could transfer to**
- Insurance operations teams running claims-processing agents
- Software companies with multiple embedded AI features needing a shared runtime
- Healthcare administration (prior-auth and billing document agents)

**Techniques:** durable workflow execution (Temporal), provider-agnostic LLM abstraction, sandbox-as-a-tool, subagents, MCP connectors, session compaction, human-in-the-loop approvals, agent-first observability

Source: [ramp](https://builders.ramp.com/post/building-laminar) · back to [[case-matrix]]

## My notes

