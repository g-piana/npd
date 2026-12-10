---
title: Cross-Region inference routing for global model serving
company: salesforce
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/
archetype: other
architecture: other
ai_tooling: true
modalities:
- text
- web/app interactions
deployment: pilot
sme_score: 1
buyer: ML platform / infrastructure engineering lead
techniques:
- cross-Region inference router
- health-aware failover
- residency-based routing eligibility
- cross-account endpoint policies
- PrivateLink private networking
- gateway integration
transfer_targets:
- Global fintech or bank serving in-house models under residency rules
- Multi-region SaaS vendors with GPU capacity constraints
- Healthcare platforms with regional data-sovereignty requirements
tags:
- case
- case/other
---
# Cross-Region inference routing for global model serving

**Problem shape:** Turn incoming model-inference requests into a served response from whichever healthy, permitted endpoint has spare capacity, under data-residency rules and uneven regional load.

| | |
|---|---|
| Output / decision | Per-request routing decision sending inference calls to a local or remote model endpoint, with failover, gradual recovery and request-level routing evidence. |
| Built as | other |
| Buyer | ML platform / infrastructure engineering lead |
| Binding constraint | Fragmented regional GPU capacity, data-residency restrictions, the risk of cascading overload in receiving regions, and a router that reacts only to errors rather than latency. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 1/5: This only matters to large organisations running multi-Region, multi-account model-serving fleets with an in-house platform team, so it is unsuitable as an SME product. |

**Could transfer to**
- Global fintech or bank serving in-house models under residency rules
- Multi-region SaaS vendors with GPU capacity constraints
- Healthcare platforms with regional data-sovereignty requirements

**Techniques:** cross-Region inference router, health-aware failover, residency-based routing eligibility, cross-account endpoint policies, PrivateLink private networking, gateway integration

Source: [salesforce](https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/) · back to [[case-matrix]]

## My notes

