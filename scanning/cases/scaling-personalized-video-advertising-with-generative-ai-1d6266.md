---
title: Scaling Personalized Video Advertising with Generative AI
company: bark
industry: E-commerce
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/
archetype: generation & drafting
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- images
- video
- audio
deployment: pilot
sme_score: 4
buyer: marketing manager / head of growth
techniques:
- LLM persona and storyboard generation
- Wan 2.x text-to-video and reference-to-video
- SAM-based reference extraction
- LLM-as-a-judge regeneration loop
- Step Functions orchestration
- voice cloning TTS
- multi-GPU tensor parallel / FSDP serving
transfer_targets:
- local service businesses (home services, clinics, salons)
- real estate agents
- online course creators and DTC brands
tags:
- case
- case/generation-and-drafting
---
# Scaling Personalized Video Advertising with Generative AI

**Problem shape:** Turn a small set of customer survey answers and brand rules into many short, segment-specific video ads under a tight turnaround and brand-consistency constraint.

| | |
|---|---|
| Output / decision | Finished 15-30 second personalized social video ads, with audience personas, creative briefs, storyboards, narration and brand overlays, approved by a human reviewer. |
| Built as | agent / multi-agent |
| Buyer | marketing manager / head of growth |
| Binding constraint | Keeping characters, props and brand look consistent across separately generated scenes, while hosting large 14B video models with acceptable latency and keeping a human in the loop for approvals. |
| Deployment | pilot |
| Value metric | 15-30 s ads generated in about 12-15 minutes versus weeks manually; experimental content scores higher than the existing campaign library (no conversion or ROI data reported). |
| SME transferability | 4/5: Any small business wanting many cheap ad variants would value it, and inputs like a brief, brand assets and customer data are already on hand, but heavy GPU video generation and the need for brand and quality review make it a managed-service product rather than a self-serve one, and no campaign results are reported. |

**Could transfer to**
- local service businesses (home services, clinics, salons)
- real estate agents
- online course creators and DTC brands

**Techniques:** LLM persona and storyboard generation, Wan 2.x text-to-video and reference-to-video, SAM-based reference extraction, LLM-as-a-judge regeneration loop, Step Functions orchestration, voice cloning TTS, multi-GPU tensor parallel / FSDP serving

Source: [bark](https://aws.amazon.com/blogs/machine-learning/how-bark-com-and-aws-collaborated-to-build-a-scalable-video-generation-solution/) · back to [[case-matrix]]

## My notes

