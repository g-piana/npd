---
title: Cross-Region inference routing for global model serving
company: salesforce
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/
archetype: optimisation & scheduling
modalities:
- text
- web/app interactions
deployment: pilot
sme_score: 2
buyer: ML platform / infrastructure engineering lead
techniques:
- managed cross-Region inference router (SageMaker AI)
- health-aware failover from recent request outcomes
- residency-based eligibility routing
- cross-account endpoint resource policies
- PrivateLink private connectivity
- gradual traffic shift and recovery
transfer_targets:
- Fintech or healthtech companies running regulated multi-region model serving
- SaaS vendors with multi-tenant AI features and regional data-residency rules
- Media or gaming platforms serving inference with regionally uneven traffic peaks
tags:
- case
- case/optimisation-and-scheduling
---
# Cross-Region inference routing for global model serving

**Problem shape:** Turn incoming model-inference requests into a serving-location decision across many pre-provisioned regional endpoints under data-residency limits and uneven regional capacity.

| | |
|---|---|
| Output / decision | A routing decision per inference request: serve from the local endpoint or fail over to an eligible remote Region/account endpoint, with request-level evidence of where it was served. |
| Buyer | ML platform / infrastructure engineering lead |
| Binding constraint | Regional capacity is fragmented, and sizing every Region for peak is costly. Residency rules limit which traffic can move, failover can cascade overload, and the router reacts to errors rather than latency. |
| Deployment | pilot |
| Value metric | In the saturation test, about 78% of probe traffic shifted to the remote Region after local errors began. Probe p50 latency rose from 0.2s to 45-58s before failover triggered. |
| SME transferability | 2/5: It is useful only for organisations that self-host models across many Regions and accounts, and it is mostly a managed cloud feature rather than a standalone product for small businesses. |

**Could transfer to**
- Fintech or healthtech companies running regulated multi-region model serving
- SaaS vendors with multi-tenant AI features and regional data-residency rules
- Media or gaming platforms serving inference with regionally uneven traffic peaks

**Techniques:** managed cross-Region inference router (SageMaker AI), health-aware failover from recent request outcomes, residency-based eligibility routing, cross-account endpoint resource policies, PrivateLink private connectivity, gradual traffic shift and recovery

Source: [salesforce](https://aws.amazon.com/blogs/machine-learning/how-salesforce-is-advancing-global-scale-model-serving-with-cross-region-inference-routing-in-amazon-sagemaker-ai/) · back to [[case-matrix]]

## My notes

