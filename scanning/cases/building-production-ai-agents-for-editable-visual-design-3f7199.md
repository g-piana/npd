---
title: Building Production AI Agents for Editable Visual Design
company: moda
industry: Tech
year: 2026
source: zenml
url: https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- documents/PDF
- images
- web/app interactions
deployment: production limited
sme_score: 4
buyer: marketer, founder or salesperson without design skills (small-business owner)
techniques:
- multi-agent orchestration (LangGraph, Deep Agents)
- custom design-specific context representation
- Haiku triage with skill preloading
- Markdown skills loaded on demand
- dynamic tool loading
- prompt caching breakpoints
- LangSmith trace-based debugging
transfer_targets:
- Real estate agents producing listing brochures
- Restaurant and retail owners making menus and promotional flyers
- Training and HR teams building onboarding and policy documents
tags:
- case
- case/generation-and-drafting
---
# Building Production AI Agents for Editable Visual Design

**Problem shape:** Turn a plain-language request and an existing editable layout into a revised, on-brand visual layout, within token-cost and latency limits for real-time editing.

| | |
|---|---|
| Output / decision | Editable vector-canvas designs (slide decks, social posts, brochures, PDFs) created and iteratively revised, plus extracted brand kits and company research. |
| Built as | agent / multi-agent |
| Buyer | marketer, founder or salesperson without design skills (small-business owner) |
| Binding constraint | Giving the LLM a compact, spatially meaningful representation of the canvas while controlling token cost and latency; no formal evals yet to measure quality. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 4/5: Non-designers at small businesses can buy an editable AI design tool straight from an ad and see value in one trial, though the proprietary canvas representation and agent engineering are hard to replicate; the source reports no quantitative results and no formal evals. |

**Could transfer to**
- Real estate agents producing listing brochures
- Restaurant and retail owners making menus and promotional flyers
- Training and HR teams building onboarding and policy documents

**Techniques:** multi-agent orchestration (LangGraph, Deep Agents), custom design-specific context representation, Haiku triage with skill preloading, Markdown skills loaded on demand, dynamic tool loading, prompt caching breakpoints, LangSmith trace-based debugging

Source: [moda](https://blog.langchain.com/how-moda-builds-production-grade-ai-design-agents-with-deep-agents/) · back to [[case-matrix]]

## My notes

