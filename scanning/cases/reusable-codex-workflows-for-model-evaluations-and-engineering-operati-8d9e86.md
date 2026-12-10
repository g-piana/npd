---
title: Reusable Codex Workflows for Model Evaluations and Engineering Operations
company: openai
industry: Tech
year: 2026
source: zenml
url: https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex
archetype: agentic workflow automation
modalities:
- text
- code
- web/app interactions
deployment: production limited
sme_score: 4
buyer: engineering operations / ML evaluation team lead
techniques:
- coding agent (Codex)
- executable Markdown notebooks (Runme)
- WebMCP browser-side tools
- human-approved plan-then-execute
- indexed Markdown notebooks in Google Drive as context
transfer_targets:
- IT/managed service providers running repeatable client setup and troubleshooting
- data/analytics teams re-running recurring reporting or QA pipelines
- finance or compliance operations with recurring multi-step procedures needing audit trails
tags:
- case
- case/agentic-workflow-automation
---
# Reusable Codex Workflows for Model Evaluations and Engineering Operations

**Problem shape:** Turn a persistent written goal plus past run records into a human-approved plan, executed steps, and an updated record of decisions and dead ends, under the constraint that a person must approve plans and consequential choices.

| | |
|---|---|
| Output / decision | An approved execution plan, completed operational or evaluation task steps, and a notebook documenting commands, outputs, decisions, and failed approaches for reuse in later runs. |
| Buyer | engineering operations / ML evaluation team lead |
| Binding constraint | Context for recurring ops and eval tasks is scattered across terminal history, Slack, runbooks, and dashboards, so each run is costly to reconstruct, and human approval boundaries must be preserved without a bespoke automation per task. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 4/5: The pattern of a notebook-as-runbook with an agent that plans, waits for approval, and logs its work needs only off-the-shelf tools and fits any small team with repetitive technical procedures, though the source gives no measured results and the setup relies on an engineering-literate operator. |

**Could transfer to**
- IT/managed service providers running repeatable client setup and troubleshooting
- data/analytics teams re-running recurring reporting or QA pipelines
- finance or compliance operations with recurring multi-step procedures needing audit trails

**Techniques:** coding agent (Codex), executable Markdown notebooks (Runme), WebMCP browser-side tools, human-approved plan-then-execute, indexed Markdown notebooks in Google Drive as context

Source: [openai](https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex) · back to [[case-matrix]]

## My notes

