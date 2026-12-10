---
title: Out-of-Band Capture for Production GenAI Requests
company: netflix
industry: Media & Entertainment
year: 2026
source: zenml
url: https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a
archetype: other
modalities:
- text
- images
- video
- web/app interactions
deployment: production at scale
sme_score: 2
buyer: ML platform engineering lead
techniques:
- Envoy external processing filter (gRPC)
- fail-open capture
- dedicated off-host logging cluster
- SSE stream reassembly
- object storage offload for large payloads
- DataMesh to Iceberg event pipeline
transfer_targets:
- Fintech compliance and audit teams logging LLM interactions
- Healthcare IT teams auditing AI assistants
- SaaS companies running multi-provider LLM gateways
tags:
- case
- case/other
---
# Out-of-Band Capture for Production GenAI Requests

**Problem shape:** Turn live request and response traffic passing through a shared proxy layer into complete, analyzable interaction records under the constraint that capture must never block or slow the serving path and payloads vary from kilobytes to hundreds of megabytes.

| | |
|---|---|
| Output / decision | Normalized, assembled interaction records (prompt, history, tool calls, completion, metadata) stored in Iceberg tables, with oversized payloads in object storage, for offline analysis. |
| Buyer | ML platform engineering lead |
| Binding constraint | Fail-open requirement to protect serving availability, combined with huge payload size variance (up to 200+ MB vs a 10 MB streaming limit), SSE streaming reassembly, and resource and durability limits on gateway hosts. |
| Deployment | production at scale |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of out-of-band capture of LLM traffic is useful, but it depends on a large service mesh, a centralized gateway and a data platform that most small or mid businesses lack, although they could get a lighter version from off-the-shelf LLM observability tools. |

**Could transfer to**
- Fintech compliance and audit teams logging LLM interactions
- Healthcare IT teams auditing AI assistants
- SaaS companies running multi-provider LLM gateways

**Techniques:** Envoy external processing filter (gRPC), fail-open capture, dedicated off-host logging cluster, SSE stream reassembly, object storage offload for large payloads, DataMesh to Iceberg event pipeline

Source: [netflix](https://netflixtechblog.medium.com/how-netflix-sees-inside-genai-requests-09a835d6335a) · back to [[case-matrix]]

## My notes

