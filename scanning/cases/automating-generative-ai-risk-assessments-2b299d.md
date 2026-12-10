---
title: Automating Generative AI Risk Assessments
company: standard_bank_group
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/
archetype: anomaly & inspection
architecture: agent / multi-agent
ai_tooling: true
modalities:
- documents/PDF
- code
- text
- web/app interactions
deployment: production limited
sme_score: 2
buyer: Head of AI risk and governance / model risk committee
techniques:
- LLM-as-a-judge with narrow yes/no checks
- evidence-gathering agent over code and docs
- embedding-based consistency testing
- jailbreak and off-topic red-team prompts
- fixed-formula risk scoring
- Step Functions orchestration with guardrails
transfer_targets:
- Insurance compliance teams checking vendor or product documentation against policy
- Healthcare providers auditing AI vendors for privacy and safety controls
- Software agencies running pre-launch security and compliance reviews for clients
tags:
- case
- case/anomaly-and-inspection
---
# Automating Generative AI Risk Assessments

**Problem shape:** Turn a project's documents, code and live-test responses into a control-by-control risk rating with traceable evidence under a requirement that a human committee keeps the final decision.

| | |
|---|---|
| Output / decision | Risk report rating each risk from Very low to Critical across 300+ controls, with mitigations and source-clause links, to support a risk committee approval decision. |
| Built as | agent / multi-agent |
| Buyer | Head of AI risk and governance / model risk committee |
| Binding constraint | Compliance and trust: the LLM judge must be consistent and traceable, and its accuracy is not validated against experts. Data must stay in the bank's own account and a human must keep the final decision. |
| Deployment | production limited |
| Value metric | Risk report in about 2 hours versus a traditional 2-week review across six assessments; risk scores improved 14% after remediation (self-reported, no baseline or judge accuracy given). |
| SME transferability | 2/5: It is built for governing AI systems inside a regulated bank with 300+ controls, internal policies and an AWS enterprise stack, so it needs a technical buyer and an in-house governance function; a lighter checklist-vs-evidence variant could suit smaller firms. |

**Could transfer to**
- Insurance compliance teams checking vendor or product documentation against policy
- Healthcare providers auditing AI vendors for privacy and safety controls
- Software agencies running pre-launch security and compliance reviews for clients

**Techniques:** LLM-as-a-judge with narrow yes/no checks, evidence-gathering agent over code and docs, embedding-based consistency testing, jailbreak and off-topic red-team prompts, fixed-formula risk scoring, Step Functions orchestration with guardrails

Source: [standard_bank_group](https://aws.amazon.com/blogs/machine-learning/how-standard-bank-group-automates-ai-risk-assessment-for-generative-ai/) · back to [[case-matrix]]

## My notes

