---
title: Building Production AI Agents for Editable Visual Design
company: moda
industry: Tech
year: 2026
source: zenml
url: https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- images
- web/app interactions
- graph
deployment: production limited
sme_score: 3
buyer: marketing manager / founder / sales lead
techniques:
- multi-agent orchestration (LangGraph / Deep Agents)
- compact design-specific context representation
- Haiku-based request triage
- Markdown skills preloaded and loaded on demand
- dynamic tool loading
- prompt caching breakpoints
- LangSmith trace-based debugging
transfer_targets:
- real estate marketing collateral and listing sheets
- e-commerce product catalog and ad creative
- HR and training teams producing branded onboarding or slide material
tags:
- case
- case/agentic-workflow-automation
---
# Building Production AI Agents for Editable Visual Design

**Problem shape:** Turn a user's plain-language request plus an existing structured spatial layout and brand context into coherent, editable layout changes under token-cost and latency limits.

| | |
|---|---|
| Output / decision | Editable vector canvas designs (slide decks, social posts, brochures, PDFs) created and iteratively revised, plus extracted brand kits and stored research files. |
| Buyer | marketing manager / founder / sales lead |
| Binding constraint | Keeping model reasoning over a coordinate-heavy spatial canvas accurate while controlling token cost and latency; no formal evals in place yet. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: The pattern of triage, skills, compact context and dynamic tools is reusable for SMB document and design tools built on a model API, but it needs a proprietary canvas representation and the source reports no quantitative results or formal evaluation. |

**Could transfer to**
- real estate marketing collateral and listing sheets
- e-commerce product catalog and ad creative
- HR and training teams producing branded onboarding or slide material

**Techniques:** multi-agent orchestration (LangGraph / Deep Agents), compact design-specific context representation, Haiku-based request triage, Markdown skills preloaded and loaded on demand, dynamic tool loading, prompt caching breakpoints, LangSmith trace-based debugging

Source: [moda](https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/) · back to [[case-matrix]]

## My notes

