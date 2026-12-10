---
title: Evaluating and Improving Design-System Use by Coding Agents
company: sanity
industry: Tech
year: 2026
source: zenml
url: https://www.sanity.io/engineering/design-system-evals
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
deployment: production limited
sme_score: 3
buyer: design system / developer experience engineering lead
techniques:
- agent evaluation harness
- repeated-trial benchmarking
- structured JSON documentation schema
- MCP server for docs and code assistance
- reusable code chunks
- linting guardrails
transfer_targets:
- API/SDK vendors measuring how well coding agents use their docs
- internal platform teams at software agencies
- SaaS companies with public developer documentation
tags:
- case
- case/agentic-workflow-automation
---
# Evaluating and Improving Design-System Use by Coding Agents

**Problem shape:** Turn repeated automated trials of AI coding agents building the same interface into measured pass/fail and quality scores under the constraint that agents hallucinate or ignore guidance and that the reference material keeps changing.

| | |
|---|---|
| Output / decision | Evaluation reports (build success, fix iterations, accessibility violations, lines of code, performance, visual diffs, token cost, agent feedback) that guide revisions to structured design-system documentation, MCP-delivered code examples and linting. |
| Buyer | design system / developer experience engineering lead |
| Binding constraint | Agents hallucinate component props and ignore guidance; more prose docs plateaued as noise; the system under test was changing; agent feedback is only diagnostic and needs human interpretation; samples were modest and the evaluations were company-run. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Any team shipping a component library, API or SDK that agents consume could reuse the repeated-trial eval loop and structured docs, but it requires an existing documented system and engineering capacity to interpret results; the tool is experimental and supports only Claude models. |

**Could transfer to**
- API/SDK vendors measuring how well coding agents use their docs
- internal platform teams at software agencies
- SaaS companies with public developer documentation

**Techniques:** agent evaluation harness, repeated-trial benchmarking, structured JSON documentation schema, MCP server for docs and code assistance, reusable code chunks, linting guardrails

Source: [sanity](https://www.sanity.io/engineering/design-system-evals) · back to [[case-matrix]]

## My notes

