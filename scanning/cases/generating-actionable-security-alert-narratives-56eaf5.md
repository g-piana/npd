---
title: Generating Actionable Security Alert Narratives
company: reco
industry: Tech
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-reco-transforms-security-alerts-using-amazon-bedrock/
archetype: generation & drafting
modalities:
- text
- tabular
deployment: production limited
sme_score: 4
buyer: security operations (SOC) manager
techniques:
- LLM summarization (Claude Sonnet via Bedrock)
- dynamic few-shot example selection
- golden examples
- structured JSON-in prompt assembly
- prompt caching
- context retrieval from relational DB
transfer_targets:
- IT managed service providers triaging monitoring alerts
- Compliance and fraud teams explaining flagged transactions
- Industrial maintenance teams interpreting equipment fault alerts
tags:
- case
- case/generation-and-drafting
---
# Generating Actionable Security Alert Narratives

**Problem shape:** Turn raw structured event records plus surrounding context into plain-language summaries, prioritized next steps and follow-up queries for a human reviewer, under a requirement for low response latency and consistent output format.

| | |
|---|---|
| Output / decision | Per-alert narrative summary, risk context, prioritized remediation recommendations and suggested investigation queries, displayed in the product UI for an analyst to act on. |
| Buyer | security operations (SOC) manager |
| Binding constraint | Analysts must manually interpret technical alert fields and correlate context, which is slow; the generated output must be consistently structured, useful to both specialists and non-specialists, and fast enough for interactive use. |
| Deployment | production limited |
| Value metric | Company-reported: 54% improvement in investigation time, 63% improvement in incident response time, 75% lower inference latency from prompt caching (no baselines or measurement methods given). |
| SME transferability | 4/5: Turning structured records into explained, prioritized guidance with few-shot prompts on a hosted LLM API needs no custom training and works for any product that emits alerts, though validating the advice and supplying domain examples takes effort. |

**Could transfer to**
- IT managed service providers triaging monitoring alerts
- Compliance and fraud teams explaining flagged transactions
- Industrial maintenance teams interpreting equipment fault alerts

**Techniques:** LLM summarization (Claude Sonnet via Bedrock), dynamic few-shot example selection, golden examples, structured JSON-in prompt assembly, prompt caching, context retrieval from relational DB

Source: [reco](https://aws.amazon.com/blogs/machine-learning/how-reco-transforms-security-alerts-using-amazon-bedrock/) · back to [[case-matrix]]

## My notes

