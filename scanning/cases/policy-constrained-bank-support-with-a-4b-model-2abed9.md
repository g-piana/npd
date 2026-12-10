---
title: Policy-Constrained Bank Support with a 4B Model
company: toloka
industry: Finance
year: 2026
source: zenml
url: https://x.com/TolokaAI/status/2121248739083923842
archetype: conversation & support
modalities:
- text
deployment: pilot
sme_score: 3
buyer: head of customer support operations
techniques:
- small language model (4B) post-training
- agent-run training experiments
- policy-conditioned conversation evaluation
- synthetic or curated policy data (unspecified)
- benchmark comparison against proprietary LLM
transfer_targets:
- insurance claims support
- telecom or utility customer service
- healthcare clinic patient-administration helpdesk
tags:
- case
- case/conversation-and-support
---
# Policy-Constrained Bank Support with a 4B Model

**Problem shape:** Turn customer chat conversations into policy-compliant resolving replies under strict rule adherence, low latency and low per-conversation cost.

| | |
|---|---|
| Output / decision | Policy-compliant replies that resolve customer support conversations, with no stated escalation or refusal logic. |
| Buyer | head of customer support operations |
| Binding constraint | Strict policy compliance on rare edge cases with limited training data coverage, alongside latency and cost pressure versus large proprietary models. |
| Deployment | pilot |
| Value metric | Conversation-solved rate rose from 1% to 93.8% (vs 74% for the proprietary comparison model); 1.4 s vs 31 s per conversation; $0.33 vs $19.24 per 1,000 conversations (company-reported, unspecified test set). |
| SME transferability | 3/5: A small fine-tuned model that follows a written policy is cheap to serve and fits many SMEs, but it needs good policy-labelled conversation data and rigorous edge-case evaluation, and the source gives no evidence of live deployment or verifiable evaluation. |

**Could transfer to**
- insurance claims support
- telecom or utility customer service
- healthcare clinic patient-administration helpdesk

**Techniques:** small language model (4B) post-training, agent-run training experiments, policy-conditioned conversation evaluation, synthetic or curated policy data (unspecified), benchmark comparison against proprietary LLM

Source: [toloka](https://x.com/TolokaAI/status/2121248739083923842) · back to [[case-matrix]]

## My notes

