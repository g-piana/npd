---
title: Scaling Multi-Tenant Pharmacovigilance Inference with Prompt Caching
company: arisglobal
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/
archetype: extraction & structuring
modalities:
- documents/PDF
- text
deployment: production at scale
sme_score: 3
buyer: head of drug safety / pharmacovigilance operations
techniques:
- LLM structured extraction
- prompt caching with explicit cache checkpoint
- prefix-stable prompt layout
- few-shot examples
- schema validation and source grounding
- content guardrails / PHI masking
transfer_targets:
- insurance claims intake (claims operations manager)
- legal contract review / clause extraction (legal ops lead)
- trade finance or logistics document processing (back-office operations manager)
tags:
- case
- case/extraction-and-structuring
---
# Scaling Multi-Tenant Pharmacovigilance Inference with Prompt Caching

**Problem shape:** Turn long, messy multi-page incident reports into a fixed set of validated structured fields under a per-case cost and latency budget when a large shared instruction block is repeated across many requests and customers.

| | |
|---|---|
| Output / decision | Structured records of about 130 fields per adverse-event case (patient demographics, suspect drug, reporter, event timeline, seriousness criteria, regulatory classifications), validated against a schema and grounded in the source document. |
| Buyer | head of drug safety / pharmacovigilance operations |
| Binding constraint | Inference cost and latency: tenant-specific rules and examples grew the shared prompt prefix from about 72K to 180K tokens, raising per-case cost by over 200%, while PHI handling and regulatory accuracy requirements remained. |
| Deployment | production at scale |
| Value metric | Company-reported: about 65% of input tokens served from cache, about 50% lower effective input cost, 40% lower monthly inference spend at over 19B tokens/month, up to 25% lower latency on cached requests, around 15% more tenants supported without proportional cost growth. |
| SME transferability | 3/5: The prompt-ordering and caching trick is cheap and widely reusable for any multi-tenant document-extraction product with a large shared prompt, but the full system relies on a SaaS platform with many tenants and heavy regulatory domain rules, so SMEs would mostly benefit as users of the cost-optimization pattern rather than by building the product. |

**Could transfer to**
- insurance claims intake (claims operations manager)
- legal contract review / clause extraction (legal ops lead)
- trade finance or logistics document processing (back-office operations manager)

**Techniques:** LLM structured extraction, prompt caching with explicit cache checkpoint, prefix-stable prompt layout, few-shot examples, schema validation and source grounding, content guardrails / PHI masking

Source: [arisglobal](https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/) · back to [[case-matrix]]

## My notes

