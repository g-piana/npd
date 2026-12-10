---
title: Incident-Informed Risk Scoring and Agentic Code Review
company: datadog
industry: Tech
year: 2026
source: zenml
url: https://www.youtube.com/watch?v=qgA9xm4GuS4
archetype: classification & triage
modalities:
- code
- text
- documents/PDF
deployment: production at scale
sme_score: 2
buyer: VP of engineering / head of reliability (SRE)
techniques:
- fine-tuned diff-risk model
- incident-derived invariant rule packs (YAML)
- agentic code review
- curated historical benchmark dataset
- risk-based routing of review depth
- human-in-the-loop postmortem review
transfer_targets:
- Infrastructure-as-code and change management in IT operations
- Regulated document or contract change review in compliance teams
- Manufacturing engineering change-order review
tags:
- case
- case/classification-and-triage
---
# Incident-Informed Risk Scoring and Agentic Code Review

**Problem shape:** Turn a stream of code changes and a history of past outages into a risk score and rule-based review that decides how deeply each change is inspected, under limits on review cost, latency and human attention.

| | |
|---|---|
| Output / decision | A per-pull-request risk score that sets review depth (lightweight checks, deeper agent review, or human approval), plus review comments generated from incident-derived reliability rules. |
| Buyer | VP of engineering / head of reliability (SRE) |
| Binding constraint | Pull-request volume is growing faster than humans can review, and running intensive AI review on every change is too costly and slow. Labeled incident-causing diffs are also hard to curate, and reliability rules had to be derived manually from postmortems. |
| Deployment | production at scale |
| Value metric | Riskiest 15% of PRs scored by DDRS accounted for 39% of incidents versus a random baseline; the company reports a lower incident ratio and lower-severity incidents but gives no quantified before-and-after figures. |
| SME transferability | 2/5: The shape of using incident history to route review depth is general, but it depends on a large corpus of labeled incident-causing diffs, mature postmortem practice and heavy PR volume, which most small and mid-sized businesses lack. |

**Could transfer to**
- Infrastructure-as-code and change management in IT operations
- Regulated document or contract change review in compliance teams
- Manufacturing engineering change-order review

**Techniques:** fine-tuned diff-risk model, incident-derived invariant rule packs (YAML), agentic code review, curated historical benchmark dataset, risk-based routing of review depth, human-in-the-loop postmortem review

Source: [datadog](https://www.youtube.com/watch?v=qgA9xm4GuS4) · back to [[case-matrix]]

## My notes

