---
title: Culture-Aware Video Discovery for Entertainment Marketing
company: social_department
industry: Media & Entertainment
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-social-department-built-culture-aware-video-discovery/
archetype: search, retrieval & QA
modalities:
- video
- audio
- text
- images
- web/app interactions
deployment: production limited
sme_score: 3
buyer: entertainment marketing / social media campaign manager
techniques:
- multimodal video embeddings
- hybrid keyword and vector retrieval
- reranking
- action-specific editorial ranking
- LLM scene description and trend normalization
- shot-detection-based chunking
- serverless orchestration with retries and graceful degradation
transfer_targets:
- Sports leagues and clubs finding highlight clips for social media
- Corporate training and webinar libraries retrieving moments for short-form content
- Agencies and creators repurposing long-form podcasts or video into clips
tags:
- case
- case/search-retrieval-and-qa
---
# Culture-Aware Video Discovery for Entertainment Marketing

**Problem shape:** Turn a large library of unlabeled video plus fast-changing external signals into a ranked shortlist of clips matching a fuzzy editorial intent, under a requirement for results in minutes rather than days of manual scrubbing.

| | |
|---|---|
| Output / decision | Ranked lists of scenes, quotes, meme frames with grounded captions, and trend-matched clips selected for a given marketing action |
| Buyer | entertainment marketing / social media campaign manager |
| Binding constraint | Editorial intent such as shareable, quotable or memeable cannot be expressed in conventional metadata or semantic queries, and trend data changes much faster than the video catalog. Both had to be handled while keeping cost, async model constraints and failure handling under control. |
| Deployment | production limited |
| Value metric | Discovery work reduced from three to four days to about ten minutes (company-reported, not a controlled benchmark) |
| SME transferability | 3/5: The pattern of indexing media by intent with a separately refreshed trend layer is reusable by any team with a video archive, but it relies on a heavy AWS pipeline and costly video models, and it needs customization of editorial criteria per customer. |

**Could transfer to**
- Sports leagues and clubs finding highlight clips for social media
- Corporate training and webinar libraries retrieving moments for short-form content
- Agencies and creators repurposing long-form podcasts or video into clips

**Techniques:** multimodal video embeddings, hybrid keyword and vector retrieval, reranking, action-specific editorial ranking, LLM scene description and trend normalization, shot-detection-based chunking, serverless orchestration with retries and graceful degradation

Source: [social_department](https://aws.amazon.com/blogs/machine-learning/how-social-department-built-culture-aware-video-discovery/) · back to [[case-matrix]]

## My notes

