---
title: Conversational AI for Bankruptcy Intake and Lead Qualification
company: stretto
industry: Legal
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/
archetype: conversation & support
modalities:
- audio
- text
deployment: production limited
sme_score: 4
buyer: bankruptcy attorney / legal lead-generation manager
techniques:
- speech-to-speech voice model with tool use
- session continuation with text history handoff
- post-call LLM field extraction
- attorney-defined rules engine
- adversarial and consent workflow testing
- phased rollout
transfer_targets:
- Personal injury and immigration law firms (client intake)
- Home services and insurance agencies (quote and lead qualification calls)
- Healthcare clinics (patient pre-registration interviews)
tags:
- case
- case/conversation-and-support
---
# Conversational AI for Bankruptcy Intake and Lead Qualification

**Problem shape:** Turn a long, branching spoken interview with a stranger into structured, rule-sorted records for human review under latency, consent, and session-length limits.

| | |
|---|---|
| Output / decision | Structured intake records (typed financial fields in a relational DB) plus rule-based lead qualification and routing for attorney review, derived from a phone interview transcript. |
| Buyer | bankruptcy attorney / legal lead-generation manager |
| Binding constraint | Collecting a rich financial profile without form abandonment or costly human interviewers, while keeping voice latency low, handling long sessions beyond the model's stream limit, and keeping consequential qualification decisions deterministic and human-reviewed. |
| Deployment | production limited |
| Value metric | ~96% data-extraction accuracy in testing; ~8 min average completed call; 20% relative conversion increase in early production; 95% reduction in per-minute voice cost vs previous solution (company-reported) |
| SME transferability | 4/5: Replacing a lead form or manual phone intake with a voice agent that outputs structured records is packageable on managed APIs for small firms, though consent, compliance and high-stakes data handling need care. |

**Could transfer to**
- Personal injury and immigration law firms (client intake)
- Home services and insurance agencies (quote and lead qualification calls)
- Healthcare clinics (patient pre-registration interviews)

**Techniques:** speech-to-speech voice model with tool use, session continuation with text history handoff, post-call LLM field extraction, attorney-defined rules engine, adversarial and consent workflow testing, phased rollout

Source: [stretto](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/) · back to [[case-matrix]]

## My notes

