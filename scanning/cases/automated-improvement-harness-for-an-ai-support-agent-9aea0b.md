---
title: Automated Improvement Harness for an AI Support Agent
company: doordash
industry: Tech
year: 2026
source: zenml
url: https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- code
deployment: production limited
sme_score: 3
buyer: ML platform engineering manager
techniques:
- LLM-as-judge resolution benchmark (Full/Partial/Missed)
- gap taxonomy classification
- RAG over synchronized documentation snapshot
- scheduled agentic workflows with deterministic controls
- bounded LLM interpretation
- human-in-the-loop expert review and replay evaluation
transfer_targets:
- SaaS customer support teams
- IT helpdesk / managed service providers
- Internal HR and policy help desks
tags:
- case
- case/agentic-workflow-automation
---
# Automated Improvement Harness for an AI Support Agent

**Problem shape:** Turn logs of unresolved support conversations and their eventual human fixes into targeted repairs of a question-answering agent's documents and tools, under a requirement that shared knowledge stays accurate and changes are tested before adoption.

| | |
|---|---|
| Output / decision | Gap classifications (knowledge, capability, utilization, correctness) for unresolved support cases, plus proposed documentation patches and agent fixes validated by replaying cases against a resolution benchmark. |
| Buyer | ML platform engineering manager |
| Binding constraint | Keeping a support agent's knowledge accurate and complete as systems and docs change, while avoiding contamination of shared documentation with incident-specific or unsupported advice, and with no direct ground-truth labels beyond human resolutions. |
| Deployment | production limited |
| Value metric | Company-reported: full resolution rate rose by over 200% in the first couple of months, and about 100 knowledge-base corrections and patches were caught; baseline, sample size, and methodology not given. |
| SME transferability | 3/5: Any business with a support bot and a documentation base could use a gap-classification and doc-patching loop, but it needs integration with ticket history, doc ownership, and human reviewers, and the evidence here is internal and thinly quantified. |

**Could transfer to**
- SaaS customer support teams
- IT helpdesk / managed service providers
- Internal HR and policy help desks

**Techniques:** LLM-as-judge resolution benchmark (Full/Partial/Missed), gap taxonomy classification, RAG over synchronized documentation snapshot, scheduled agentic workflows with deterministic controls, bounded LLM interpretation, human-in-the-loop expert review and replay evaluation

Source: [doordash](https://careersatdoordash.com/blog/building-an-automated-improvement-harness-for-an-ai-support-agent/) · back to [[case-matrix]]

## My notes

