---
title: Automated Improvement Harness for an AI Support Agent
company: doordash
industry: Tech
year: 2026
source: zenml
url: https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/
archetype: conversation & support
architecture: agent / multi-agent
ai_tooling: true
modalities:
- text
- documents/PDF
- code
deployment: production limited
sme_score: 2
buyer: ML platform engineering manager
techniques:
- outcome-based resolution benchmark
- LLM-as-judge with bounded interpretation
- gap taxonomy classification
- scheduled deterministic workflows
- documentation sync from source of truth
- case replay evaluation
- human-in-the-loop review
transfer_targets:
- IT helpdesk for mid-size companies
- SaaS customer support teams with a help-center bot
- Internal HR or operations knowledge assistants
tags:
- case
- case/conversation-and-support
---
# Automated Improvement Harness for an AI Support Agent

**Problem shape:** Turn logged question-and-resolution outcomes from an assistant into classified gaps and targeted fixes to its knowledge and tools, under the constraint that automated changes must stay bounded, verifiable and aligned with an owned source of truth.

| | |
|---|---|
| Output / decision | Resolution ratings (Full/Partial/Missed) per support case, gap classifications (knowledge, capability, utilization, correctness), and proposed documentation corrections or agent changes, validated by replaying cases. |
| Built as | agent / multi-agent |
| Buyer | ML platform engineering manager |
| Binding constraint | Keeping the agent's knowledge accurate as the platform and docs change, while avoiding unreliable shared knowledge from incident-specific workarounds; needs deterministic controls around LLM interpretation and human or expert judgment. |
| Deployment | production limited |
| Value metric | Company-reported: full resolution rate rose by over 200% in the first couple of months, and about 100 knowledge-base corrections and patches were caught; baseline and methodology not given. |
| SME transferability | 2/5: The idea of improving a support bot from unresolved cases is broadly useful, but this implementation targets an internal engineering platform and needs an existing agent, owned docs, expert resolvers, scheduled workflows and a technical team to run. |

**Could transfer to**
- IT helpdesk for mid-size companies
- SaaS customer support teams with a help-center bot
- Internal HR or operations knowledge assistants

**Techniques:** outcome-based resolution benchmark, LLM-as-judge with bounded interpretation, gap taxonomy classification, scheduled deterministic workflows, documentation sync from source of truth, case replay evaluation, human-in-the-loop review

Source: [doordash](https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/) · back to [[case-matrix]]

## My notes

