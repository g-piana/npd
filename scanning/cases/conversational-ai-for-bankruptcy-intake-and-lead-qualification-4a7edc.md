---
title: Conversational AI for Bankruptcy Intake and Lead Qualification
company: stretto
industry: Legal
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- audio
- text
deployment: production limited
sme_score: 4
buyer: Bankruptcy law firm managing partner / lead intake manager
techniques:
- speech-to-speech model (Nova 2 Sonic)
- tool use for structured data collection
- post-call LLM field extraction (Claude 3 Haiku)
- session continuation with text history handoff
- attorney-defined rules engine
- adversarial and interruption testing
transfer_targets:
- Personal injury and immigration law firms
- Home services and contractors (quote intake)
- Insurance brokers and mortgage lenders (application pre-qualification)
tags:
- case
- case/conversation-and-support
---
# Conversational AI for Bankruptcy Intake and Lead Qualification

**Problem shape:** Turn a live phone interview with a prospective client into structured financial records and a rule-based routing decision, under strict consent, accuracy and human-review requirements.

| | |
|---|---|
| Output / decision | Structured intake records (typed fields in a relational DB) and attorney-rule-based lead qualification/routing, with attorneys making the final decision |
| Built as | agent / multi-agent |
| Buyer | Bankruptcy law firm managing partner / lead intake manager |
| Binding constraint | Collecting a long, conditional 15-20 minute financial interview without caller abandonment or human interviewer cost, while keeping low-latency natural voice, consent logging, data accuracy and human control over high-stakes qualification |
| Deployment | production limited |
| Value metric | ~96% data-extraction accuracy in testing; ~8 minute average completed call; 20% relative conversion-rate increase in early production; 95% reduction in per-minute voice cost vs previous solution (company-reported) |
| SME transferability | 4/5: Any small service business that loses leads to short web forms (law, home services, clinics, insurance brokers) could buy a phone intake agent that feeds structured records into a CRM, though it needs telephony integration, consent flows and business-rule setup. |

**Could transfer to**
- Personal injury and immigration law firms
- Home services and contractors (quote intake)
- Insurance brokers and mortgage lenders (application pre-qualification)

**Techniques:** speech-to-speech model (Nova 2 Sonic), tool use for structured data collection, post-call LLM field extraction (Claude 3 Haiku), session continuation with text history handoff, attorney-defined rules engine, adversarial and interruption testing

Source: [stretto](https://aws.amazon.com/blogs/machine-learning/how-stretto-built-an-ai-voice-agent-with-amazon-nova-2-sonic/) · back to [[case-matrix]]

## My notes

