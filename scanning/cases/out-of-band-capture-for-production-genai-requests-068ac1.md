---
title: Out-of-Band Capture for Production GenAI Requests
company: netflix
industry: Media & Entertainment
year: 2026
source: zenml
url: https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a
archetype: extraction & structuring
architecture: other
ai_tooling: true
modalities:
- text
- images
- video
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: AI platform / ML infrastructure engineering lead
techniques:
- Envoy external processing filter (gRPC)
- fail-open out-of-band capture
- dedicated data logging cluster
- SSE stream reassembly into single interactions
- object storage offload for oversized payloads
- streaming ingestion to Iceberg
transfer_targets:
- Financial services AI platform teams needing audit logging of LLM traffic
- Healthcare IT teams governing LLM usage
- Large SaaS companies running centralized LLM gateways
tags:
- case
- case/extraction-and-structuring
---
# Out-of-Band Capture for Production GenAI Requests

**Problem shape:** Turn the raw content of live AI model traffic passing through a shared proxy into assembled, queryable interaction records for offline analysis, under a rule that capture must never block or slow serving.

| | |
|---|---|
| Output / decision | Normalized, assembled GenAI interaction records (prompts, responses, tool calls, multimodal payload references) stored in Iceberg tables and object storage for downstream analysis. |
| Built as | other |
| Buyer | AI platform / ML infrastructure engineering lead |
| Binding constraint | Payload sizes range from a few KB to over 200 MB, against a 10 MB limit in the data movement platform, while capture must be fail-open, avoid proxy buffering costs, handle streaming (SSE) responses, and add no serving latency. |
| Deployment | production at scale |
| Value metric | not stated |
| SME transferability | 1/5: This is service-mesh-level LLM traffic capture infrastructure that only makes sense for a large organization with centralized GenAI gateways, Envoy proxies and a data platform; it is not an SME product shape. |

**Could transfer to**
- Financial services AI platform teams needing audit logging of LLM traffic
- Healthcare IT teams governing LLM usage
- Large SaaS companies running centralized LLM gateways

**Techniques:** Envoy external processing filter (gRPC), fail-open out-of-band capture, dedicated data logging cluster, SSE stream reassembly into single interactions, object storage offload for oversized payloads, streaming ingestion to Iceberg

Source: [netflix](https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a) · back to [[case-matrix]]

## My notes

