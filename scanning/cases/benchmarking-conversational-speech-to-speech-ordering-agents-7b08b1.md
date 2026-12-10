---
title: Benchmarking Conversational Speech-to-Speech Ordering Agents
company: doordash
industry: E-commerce
year: 2026
source: zenml
url: https://careersatdoordash.com/blog/voice-agent-benchmark-smart-clip-router/
archetype: other
modalities:
- audio
- text
deployment: pilot
sme_score: 3
buyer: head of conversational AI / voice product engineering lead
techniques:
- smart clip router (LLM-driven evaluator selecting human audio clips)
- decision tree and goal-state guided simulation
- real human speech corpus with accents and noise
- TTS fallback clips for common replies
- trajectory classification (correct/recovered/recoverable/unrecoverable)
- structured tool-call intent comparison
transfer_targets:
- restaurants and hospitality reservation/phone booking agents
- healthcare clinic appointment scheduling voice bots
- call-center and customer support QA teams
tags:
- case
- case/other
---
# Benchmarking Conversational Speech-to-Speech Ordering Agents

**Problem shape:** Turn recorded human audio clips and a reactive simulated caller into a trustworthy pass/fail and quality score for a spoken order-taking agent under multi-turn, varied-speech conditions.

| | |
|---|---|
| Output / decision | Benchmark scores per scenario (correct, recovered, recoverable, unrecoverable trajectories; order accuracy, policy compliance, duration) used to decide whether a voice agent model is ready for release or promotion. |
| Buyer | head of conversational AI / voice product engineering lead |
| Binding constraint | Fixed audio playback and turn-level metrics miss multi-turn divergence, while agent-to-agent simulated speech lacks real human variability; correction assumptions and run-to-run variability also limit confidence in scores. |
| Deployment | pilot |
| Value metric | Estimated effective success rates of 79.6–84.4% across three commercial speech-to-speech models and a cascaded Whisper/GPT-5.5 baseline after accounting for plausible customer corrections; recovered conversations took about 35% longer. |
| SME transferability | 3/5: Any SME deploying a voice agent (booking, ordering) needs release-readiness testing, but building a human-audio clip pool and router needs recorded data and engineering effort, so it would likely be packaged as a testing service or tool rather than a DIY product. |

**Could transfer to**
- restaurants and hospitality reservation/phone booking agents
- healthcare clinic appointment scheduling voice bots
- call-center and customer support QA teams

**Techniques:** smart clip router (LLM-driven evaluator selecting human audio clips), decision tree and goal-state guided simulation, real human speech corpus with accents and noise, TTS fallback clips for common replies, trajectory classification (correct/recovered/recoverable/unrecoverable), structured tool-call intent comparison

Source: [doordash](https://careersatdoordash.com/blog/voice-agent-benchmark-smart-clip-router/) · back to [[case-matrix]]

## My notes

