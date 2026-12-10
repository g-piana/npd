---
title: Scaling Personalized Video Advertising with Generative AI
company: bark
industry: E-commerce
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/
archetype: generation & drafting
modalities:
- text
- images
- audio
- video
deployment: pilot
sme_score: 3
buyer: marketing manager / head of growth
techniques:
- LLM persona and storyboard generation
- text-to-video and reference-to-video diffusion (Wan 14B)
- LLM-as-a-judge regeneration loop
- SAM-based reference extraction for consistency
- Step Functions orchestration
- tensor parallelism/FSDP multi-GPU serving
- voice cloning TTS
transfer_targets:
- local services and home-improvement businesses running social ads
- direct-to-consumer retail brands
- real estate agencies producing listing videos
tags:
- case
- case/generation-and-drafting
---
# Scaling Personalized Video Advertising with Generative AI

**Problem shape:** Turn a small set of customer survey responses and brand assets into many short, segment-specific, brand-consistent promotional videos under tight turnaround time and human approval checkpoints.

| | |
|---|---|
| Output / decision | Segment-specific 15-30 second social video ads (storyboard, generated scenes, cloned-voice narration, text overlays/CTAs), with persona segments and creative briefs approved by marketers. |
| Buyer | marketing manager / head of growth |
| Binding constraint | Manual ad production took weeks, blocking creative variants per segment; generating long, character- and object-consistent video with large diffusion models requires heavy multi-GPU inference and automated quality/brand checks. |
| Deployment | pilot |
| Value metric | 15-30 second ads generated in about 12-15 minutes versus weeks for manual production; experimental content scores higher than existing campaign library on reported dimensions (no campaign performance or cost data reported). |
| SME transferability | 3/5: Many SMEs need cheap segment-tailored video ads, but the 14B multi-GPU video stack and orchestration are heavy, so it would be packaged as a hosted service using managed video-generation APIs rather than self-built. |

**Could transfer to**
- local services and home-improvement businesses running social ads
- direct-to-consumer retail brands
- real estate agencies producing listing videos

**Techniques:** LLM persona and storyboard generation, text-to-video and reference-to-video diffusion (Wan 14B), LLM-as-a-judge regeneration loop, SAM-based reference extraction for consistency, Step Functions orchestration, tensor parallelism/FSDP multi-GPU serving, voice cloning TTS

Source: [bark](https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/) · back to [[case-matrix]]

## My notes

