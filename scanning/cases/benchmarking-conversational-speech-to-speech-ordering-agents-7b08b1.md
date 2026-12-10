---
title: Benchmarking Conversational Speech-to-Speech Ordering Agents
company: doordash
industry: E-commerce
year: 2026
source: zenml
url: https://careersatdoordash.com/blog/voice-agent-benchmark-smart-clip-router/
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- audio
- text
- tabular
deployment: pilot
sme_score: 2
buyer: AI/ML engineering lead responsible for voice agent quality and release readiness
techniques:
- smart clip router
- real human audio clip pools
- decision tree with goal state
- TTS fallback clips
- trajectory classification (correct/recovered/recoverable/unrecoverable)
- tool-call intent comparison
transfer_targets:
- Call-center voice bots for restaurants and retail
- Healthcare appointment scheduling voice agents
- Banking and insurance phone-support automation
tags:
- case
- case/other
---
# Benchmarking Conversational Speech-to-Speech Ordering Agents

**Problem shape:** Turn a pool of recorded human audio clips and a scripted goal state into a reliable score of how well a spoken ordering agent completes multi-turn tasks under variable, divergent conversations.

| | |
|---|---|
| Output / decision | Benchmark scores per voice agent (clean-pass, recovered, recoverable, unrecoverable rates, effective success rate, duration) used to judge release readiness and model promotion. |
| Built as | agent / multi-agent |
| Buyer | AI/ML engineering lead responsible for voice agent quality and release readiness |
| Binding constraint | Fixed recordings and turn-level metrics miss multi-turn divergence, while fully synthetic customers lack human speech realism; the correction assumptions and run-to-run variability are not yet calibrated against production outcomes. |
| Deployment | pilot |
| Value metric | Effective success rates narrowed to 79.6–84.4% across tested models after accounting for plausible customer corrections; recovered conversations took about 35% longer. |
| SME transferability | 2/5: It is an internal evaluation harness that needs a technical team, collected human audio and scenario design, so it suits an engineering buyer at a company running voice agents rather than a typical SME buying from an ad. |

**Could transfer to**
- Call-center voice bots for restaurants and retail
- Healthcare appointment scheduling voice agents
- Banking and insurance phone-support automation

**Techniques:** smart clip router, real human audio clip pools, decision tree with goal state, TTS fallback clips, trajectory classification (correct/recovered/recoverable/unrecoverable), tool-call intent comparison

Source: [doordash](https://careersatdoordash.com/blog/voice-agent-benchmark-smart-clip-router/) · back to [[case-matrix]]

## My notes

