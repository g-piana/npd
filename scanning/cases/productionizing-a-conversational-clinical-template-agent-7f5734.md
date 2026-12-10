---
title: Productionizing a Conversational Clinical Template Agent
company: doctolib
industry: Healthcare
year: 2026
source: zenml
url: https://medium.com/doctolib/from-hackathon-to-production-in-3-weeks-inside-doctolibs-ai-factory-df6b7886acef
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- documents/PDF
deployment: production limited
sme_score: 3
buyer: Product lead for clinical documentation / practitioners (doctors) using the ambient scribe
techniques:
- multi-agent orchestration (Google ADK)
- interviewer/builder/converter specialist agents
- structured tool calls for UI events
- version-controlled prompts
- LiteLLM provider-agnostic gateway
- eval cases and monitoring
transfer_targets:
- Legal practices configuring contract or letter drafting templates
- Real estate agencies customizing listing and report templates
- Customer support teams configuring reply-style templates
tags:
- case
- case/generation-and-drafting
---
# Productionizing a Conversational Clinical Template Agent

**Problem shape:** Turn a user's plain-language description or an existing free-form document into a structured instruction template that steers a downstream text generator, under a requirement for reliable, reviewable behaviour in a high-stakes setting.

| | |
|---|---|
| Output / decision | A structured, AI-ready consultation note template (with bracketed instructions) pushed into the product editor, produced through conversational interview, iterative refinement or conversion of an existing template. |
| Built as | agent / multi-agent |
| Buyer | Product lead for clinical documentation / practitioners (doctors) using the ambient scribe |
| Binding constraint | High-stakes clinical setting: users lack prompting or templating skills, and the agents must be reliable and evaluated. Speed to production depended on reusing an existing LLMOps platform (model gateway, session storage, evals, monitoring). |
| Deployment | production limited |
| Value metric | Company-reported: 78% of practitioners who started using CTM saved a customized template; ~90% of saved templates needed only minor or no edits; about half of testers used the template in a real consultation summary. |
| SME transferability | 3/5: The shape of a conversational wizard that turns vague user preferences into a configured template or prompt for an existing generator is broadly reusable, but it needs an existing generation product and technical setup for evals and orchestration, so it is not a simple off-the-shelf purchase. |

**Could transfer to**
- Legal practices configuring contract or letter drafting templates
- Real estate agencies customizing listing and report templates
- Customer support teams configuring reply-style templates

**Techniques:** multi-agent orchestration (Google ADK), interviewer/builder/converter specialist agents, structured tool calls for UI events, version-controlled prompts, LiteLLM provider-agnostic gateway, eval cases and monitoring

Source: [doctolib](https://medium.com/doctolib/from-hackathon-to-production-in-3-weeks-inside-doctolibs-ai-factory-df6b7886acef) · back to [[case-matrix]]

## My notes

