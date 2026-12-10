---
title: Policy-Constrained Bank Support with a 4B Model
company: toloka
industry: Finance
year: 2026
source: zenml
url: https://x.com/TolokaAI/status/2121248739083923842
archetype: conversation & support
architecture: fine-tuned or small model
ai_tooling: false
modalities:
- text
deployment: unclear
sme_score: 3
buyer: head of customer support / contact center manager at a bank
techniques:
- small model post-training (4B)
- agent-run training experiments
- policy-conditioned conversation evaluation
- benchmark vs proprietary LLM
transfer_targets:
- insurance claims support
- telecom or utility customer care
- healthcare clinic patient inquiries
tags:
- case
- case/conversation-and-support
---
# Policy-Constrained Bank Support with a 4B Model

**Problem shape:** Turn customer support conversations into policy-compliant resolved replies under strict rules, low latency and low per-conversation cost.

| | |
|---|---|
| Output / decision | Policy-compliant replies that resolve customer support conversations for a bank |
| Built as | fine-tuned or small model |
| Buyer | head of customer support / contact center manager at a bank |
| Binding constraint | Strict policy compliance with rare policy situations poorly covered by available training data, plus latency and cost versus large proprietary models |
| Deployment | unclear |
| Value metric | Conversation-solved rate 1% to 93.8% vs 74% for a proprietary model; 1.4s vs 31s per conversation; $0.33 vs $19.24 per 1,000 conversations (company-reported, unverified) |
| SME transferability | 3/5: A small policy-following support model is a broadly useful shape for SMEs with rulebook-driven support, but it needs curated policy-specific conversation data and careful evaluation, and the source gives thin detail with no confirmed live deployment. |

**Could transfer to**
- insurance claims support
- telecom or utility customer care
- healthcare clinic patient inquiries

**Techniques:** small model post-training (4B), agent-run training experiments, policy-conditioned conversation evaluation, benchmark vs proprietary LLM

Source: [toloka](https://x.com/TolokaAI/status/2121248739083923842) · back to [[case-matrix]]

## My notes

