---
title: Scaling Multi-Tenant Pharmacovigilance Inference with Prompt Caching
company: arisglobal
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/
archetype: extraction & structuring
architecture: single LLM call
ai_tooling: false
modalities:
- documents/PDF
- text
deployment: production at scale
sme_score: 3
buyer: pharmacovigilance / drug safety operations head
techniques:
- prompt caching with explicit checkpoint
- prompt prefix reordering
- few-shot prompting
- schema validation and grounding
- sequential section-wise extraction
- Bedrock Guardrails PII masking
transfer_targets:
- Insurance claims intake (first notice of loss forms)
- Clinical trial / medical device complaint handling
- Legal or compliance teams extracting fields from contracts and filings
tags:
- case
- case/extraction-and-structuring
---
# Scaling Multi-Tenant Pharmacovigilance Inference with Prompt Caching

**Problem shape:** Turn long incoming safety-report documents into ~130 validated structured fields under a rapidly growing repeated-prompt token cost and latency constraint across many customers.

| | |
|---|---|
| Output / decision | Structured adverse-event case records (demographics, suspect drug, reporter, event timeline, seriousness, regulatory classification) validated against a schema and grounded in the source document. |
| Built as | single LLM call |
| Buyer | pharmacovigilance / drug safety operations head |
| Binding constraint | Per-case inference cost and latency as the shared prompt (schema, rules, few-shot examples, tenant mappings) grew from ~72K to ~180K tokens, in a high-stakes regulated setting with protected health information. |
| Deployment | production at scale |
| Value metric | Company-reported: ~65% of input tokens served from cache, ~50% lower effective input cost, ~40% lower monthly inference spend at 19B+ tokens/month, up to 25% lower latency on cached requests, ~15% more tenants supported without proportional cost growth. |
| SME transferability | 3/5: Document-to-structured-fields extraction is widely sellable, but this write-up's value is a cost optimisation at very large scale for a multi-tenant SaaS vendor, so it suits a technical buyer rather than a typical SME. |

**Could transfer to**
- Insurance claims intake (first notice of loss forms)
- Clinical trial / medical device complaint handling
- Legal or compliance teams extracting fields from contracts and filings

**Techniques:** prompt caching with explicit checkpoint, prompt prefix reordering, few-shot prompting, schema validation and grounding, sequential section-wise extraction, Bedrock Guardrails PII masking

Source: [arisglobal](https://aws.amazon.com/blogs/machine-learning/how-arisglobal-scaled-generative-ai-inference-on-amazon-bedrock/) · back to [[case-matrix]]

## My notes

