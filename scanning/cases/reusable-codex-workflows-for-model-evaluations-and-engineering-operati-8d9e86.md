---
title: Reusable Codex Workflows for Model Evaluations and Engineering Operations
company: openai
industry: Tech
year: 2026
source: zenml
url: https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- code
- web/app interactions
deployment: production limited
sme_score: 2
buyer: engineering operations / ML evaluation lead
techniques:
- coding agent (Codex)
- Runme notebooks as persistent context
- WebMCP browser-side tools
- human plan approval
- searchable Markdown indexes in Google Drive
transfer_targets:
- IT managed service providers running repeatable client setups
- data analytics teams re-running recurring reports
- DevOps or SRE teams maintaining runbooks
tags:
- case
- case/multi-step-back-office-automation
---
# Reusable Codex Workflows for Model Evaluations and Engineering Operations

**Problem shape:** Turn a recurring, context-heavy technical task and its past run history into an approved plan, executed steps and a reusable written record under human review of consequential choices.

| | |
|---|---|
| Output / decision | Reviewed execution plan, executed engineering and evaluation runs, and an updated notebook documenting commands, outputs, decisions and failed approaches for reuse. |
| Built as | agent / multi-agent |
| Buyer | engineering operations / ML evaluation lead |
| Binding constraint | Knowledge for recurring ops and evaluation work is scattered across terminals, Slack and docs, so each run is costly to reconstruct; human approval boundaries must be kept for consequential choices. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of notebook-as-runbook with an agent and human approval is general, but it targets engineering teams comfortable with Codex, Terraform and MCP tooling, and the source gives no quantified results. |

**Could transfer to**
- IT managed service providers running repeatable client setups
- data analytics teams re-running recurring reports
- DevOps or SRE teams maintaining runbooks

**Techniques:** coding agent (Codex), Runme notebooks as persistent context, WebMCP browser-side tools, human plan approval, searchable Markdown indexes in Google Drive

Source: [openai](https://developers.openai.com/blog/automating-repetitive-work-at-openai-with-codex) · back to [[case-matrix]]

## My notes

