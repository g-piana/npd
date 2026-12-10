---
title: Productionizing a Conversational Clinical Template Agent
company: doctolib
industry: Healthcare
year: 2026
source: zenml
url: https://medium.com/doctolib/from-hackathon-to-production-in-3-weeks-inside-doctolibs-ai-factory-df6b7886acef
archetype: agentic workflow automation
modalities:
- text
deployment: production limited
sme_score: 4
buyer: Clinic owner / practising physician (product owner of the ambient-scribing assistant)
techniques:
- multi-agent orchestration (interviewer/builder/converter)
- Google Agent Development Kit
- structured tool calls for UI events
- version-controlled prompt configuration
- LiteLLM provider-agnostic gateway
- session persistence (Redis/S3) and LLM evals
transfer_targets:
- Legal practices configuring contract or letter drafting templates
- Real estate agencies customizing listing and report formats
- Customer support teams configuring reply and ticket-summary templates
tags:
- case
- case/agentic-workflow-automation
---
# Productionizing a Conversational Clinical Template Agent

**Problem shape:** Turn a user's plain-language preferences or an existing free-form document into a validated instruction template that steers a downstream text-generating system, under a requirement that non-technical users need no prompt-writing skill and outputs be safe for a high-stakes setting.

| | |
|---|---|
| Output / decision | A structured, AI-ready consultation note template (with bracketed instructions) pushed into the product editor, produced through a conversational interview, iterative refinement, or conversion of an existing template. |
| Buyer | Clinic owner / practising physician (product owner of the ambient-scribing assistant) |
| Binding constraint | Practitioners lack the time and technical skill to author good templates, and a high-stakes clinical setting demands reliability, auditability, and fast delivery on shared platform infrastructure. |
| Deployment | production limited |
| Value metric | 78% of practitioners who started using CTM saved a customized template; ~90% of saved templates needed only minor or no edits; ~half of testers used a template in a real consultation summary (company-reported, early beta) |
| SME transferability | 4/5: A conversational agent that turns a user's preferences into a configuration or prompt template for an existing generative product is packageable for small businesses, though it presupposes an underlying generation product and an LLMOps foundation. |

**Could transfer to**
- Legal practices configuring contract or letter drafting templates
- Real estate agencies customizing listing and report formats
- Customer support teams configuring reply and ticket-summary templates

**Techniques:** multi-agent orchestration (interviewer/builder/converter), Google Agent Development Kit, structured tool calls for UI events, version-controlled prompt configuration, LiteLLM provider-agnostic gateway, session persistence (Redis/S3) and LLM evals

Source: [doctolib](https://medium.com/doctolib/from-hackathon-to-production-in-3-weeks-inside-doctolibs-ai-factory-df6b7886acef) · back to [[case-matrix]]

## My notes

