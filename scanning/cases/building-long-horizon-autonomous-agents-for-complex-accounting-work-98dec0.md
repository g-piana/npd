---
title: Building Long-Horizon Autonomous Agents for Complex Accounting Work
company: basis
industry: Finance
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=54pwkcp48Lg
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: false
modalities:
- documents/PDF
- tabular
- text
deployment: production limited
sme_score: 3
buyer: accounting firm partner / tax practice lead
techniques:
- long-horizon agents
- behavior specifications
- process-based evaluation
- ontology design
- context and memory management
- human-in-the-loop review
transfer_targets:
- bookkeeping and payroll service firms
- insurance claims and underwriting back offices
- legal and compliance teams doing document-heavy filings
tags:
- case
- case/multi-step-back-office-automation
---
# Building Long-Horizon Autonomous Agents for Complex Accounting Work

**Problem shape:** Turn thousands of messy source documents into a complete, rule-compliant structured filing by running an autonomous multi-hour process that must stay coherent and verifiable under strict correctness requirements.

| | |
|---|---|
| Output / decision | A completed tax return (e.g. partnership Form 1065) with supporting Excel workbooks, produced end to end and ready for human review. |
| Built as | agent / multi-agent |
| Buyer | accounting firm partner / tax practice lead |
| Binding constraint | Reliability over very long horizons (thousands of inference steps, 500-1,000 documents) with limited context memory, no cheap runtime verification, and a need for process adherence rather than just plausible outcomes. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Small accounting and bookkeeping firms clearly have this pain, but the product needs document integrations, tax-domain ontologies and careful verification, so setup is noticeable and trust is hard to earn in a short trial; the text is also a talk summary with no stated customer figures. |

**Could transfer to**
- bookkeeping and payroll service firms
- insurance claims and underwriting back offices
- legal and compliance teams doing document-heavy filings

**Techniques:** long-horizon agents, behavior specifications, process-based evaluation, ontology design, context and memory management, human-in-the-loop review

Source: [basis](https://www.youtube.com/watch?v=54pwkcp48Lg) · back to [[case-matrix]]

## My notes

