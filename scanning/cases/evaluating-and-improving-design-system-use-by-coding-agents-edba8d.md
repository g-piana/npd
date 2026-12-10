---
title: Evaluating and Improving Design-System Use by Coding Agents
company: sanity
industry: Tech
year: 2026
source: zenml
url: https://www.sanity.io/engineering/design-system-evals
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- documents/PDF
- web/app interactions
deployment: production limited
sme_score: 2
buyer: design system / developer experience engineering lead
techniques:
- agent evaluation harness
- repeated same-prompt trials
- structured JSON documentation schema
- MCP server for docs and code examples
- linting guardrails
- agent self-feedback analysis
transfer_targets:
- API/SDK vendors testing how agents use their docs
- internal developer platform teams
- low-code/no-code platform vendors
tags:
- case
- case/other
---
# Evaluating and Improving Design-System Use by Coding Agents

**Problem shape:** Turn repeated automated trials of an AI builder using a component library into measured pass/fail and quality scores, under constraints of changing APIs, noisy documentation and limited samples.

| | |
|---|---|
| Output / decision | Evaluation reports (build success, fixes needed, accessibility issues, tokens/cost, agent feedback) that guide revisions to structured design-system docs, MCP-delivered code examples and linting. |
| Built as | agent / multi-agent |
| Buyer | design system / developer experience engineering lead |
| Binding constraint | Agents hallucinate component props and ignore guidance; more prose docs plateaued as noise; the design system was changing under test; agent feedback is diagnostic only and needs human interpretation; samples are small. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The shape is useful only to teams that maintain a component library or API and care how coding agents use it, which is a technical buyer inside an engineering organisation, and the tool is experimental and supports only Claude models. |

**Could transfer to**
- API/SDK vendors testing how agents use their docs
- internal developer platform teams
- low-code/no-code platform vendors

**Techniques:** agent evaluation harness, repeated same-prompt trials, structured JSON documentation schema, MCP server for docs and code examples, linting guardrails, agent self-feedback analysis

Source: [sanity](https://www.sanity.io/engineering/design-system-evals) · back to [[case-matrix]]

## My notes

