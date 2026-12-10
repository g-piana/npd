---
title: HIPAA-Compliant AI Voice Scheduler for Healthcare Appointment Management
company: sciencesoft
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/sciencesofts-hipaa-compliant-ai-voice-scheduler-built-on-aws/
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: false
modalities:
- audio
- text
deployment: pilot
sme_score: 4
buyer: healthcare practice or clinic operations manager
techniques:
- speech-to-speech model (Amazon Nova Sonic)
- Bedrock Guardrails
- PII redaction
- tool calling (scheduler, identity checker)
- FHIR API integration
- containerised agents on ECS with LiveKit media server
transfer_targets:
- dental and veterinary clinics
- salons, spas and home-service businesses
- legal and accounting firms
tags:
- case
- case/conversation-and-support
---
# HIPAA-Compliant AI Voice Scheduler for Healthcare Appointment Management

**Problem shape:** Turn live inbound and outbound phone calls into confirmed, verified bookings in a records system under strict data-privacy rules and real-time latency limits.

| | |
|---|---|
| Output / decision | Completed, rescheduled or cancelled appointments written to the EHR/CRM after identity verification and availability check, via spoken conversation with the patient. |
| Built as | agent / multi-agent |
| Buyer | healthcare practice or clinic operations manager |
| Binding constraint | HIPAA compliance (PII protection, no medical advice) combined with low-latency natural speech and integration with on-premises EHR systems. |
| Deployment | pilot |
| Value metric | Designed to cut booking time by 40%, raise call capacity by 70%, reduce call abandonment by 30% and cut operating costs by up to 50% (stated as design targets, not measured outcomes). |
| SME transferability | 4/5: Phone booking is a clear pain for small clinics and service businesses, and it works on existing calendars and phone lines, but it needs integration with EHR or calendar systems and compliance setup. |

**Could transfer to**
- dental and veterinary clinics
- salons, spas and home-service businesses
- legal and accounting firms

**Techniques:** speech-to-speech model (Amazon Nova Sonic), Bedrock Guardrails, PII redaction, tool calling (scheduler, identity checker), FHIR API integration, containerised agents on ECS with LiveKit media server

Source: [sciencesoft](https://aws.amazon.com/blogs/machine-learning/sciencesofts-hipaa-compliant-ai-voice-scheduler-built-on-aws/) · back to [[case-matrix]]

## My notes

