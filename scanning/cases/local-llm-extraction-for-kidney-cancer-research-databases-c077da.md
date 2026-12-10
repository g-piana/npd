---
title: Local LLM Extraction for Kidney Cancer Research Databases
company: cleveland_clinic
industry: Healthcare
year: 2026
source: zenml
url: https://doi.org/10.1038/s41746-026-03179-z
archetype: extraction & structuring
modalities:
- text
- documents/PDF
deployment: pilot
sme_score: 4
buyer: clinical research data manager / principal investigator
techniques:
- locally deployed open-source LLM
- structured field extraction from notes
- agreement and Cohen's kappa evaluation against manual reference
- manual adjudication of disagreements
transfer_targets:
- law firms (contract and case-file clause extraction)
- insurance claims (adjuster notes to structured fields)
- commercial real estate or property management (lease abstraction)
tags:
- case
- case/extraction-and-structuring
---
# Local LLM Extraction for Kidney Cancer Research Databases

**Problem shape:** Turn large piles of free-text records into consistent structured database fields under strict data-privacy limits that keep processing in-house.

| | |
|---|---|
| Output / decision | Structured research database fields (14 operative, pathology and radiology variables) extracted from clinical notes, compared against a manually curated reference database. |
| Buyer | clinical research data manager / principal investigator |
| Binding constraint | Sensitive patient data had to stay inside the institution, and manual chart abstraction is slow, costly and error-prone at scale. |
| Deployment | pilot |
| Value metric | 97.5% overall agreement with manual reference across 136,425 data elements from 130,509 notes (8,366 patients); pathology variables >98% agreement with kappa >0.90; adjudication favored the LLM for 10 of 14 variables. Labor savings not quantified. |
| SME transferability | 4/5: Extracting fixed fields from unstructured documents with a self-hosted open model is a widely repeatable pattern, though it needs a field schema, a validation sample and some in-house compute, and this study reports no model, prompt or cost details. |

**Could transfer to**
- law firms (contract and case-file clause extraction)
- insurance claims (adjuster notes to structured fields)
- commercial real estate or property management (lease abstraction)

**Techniques:** locally deployed open-source LLM, structured field extraction from notes, agreement and Cohen's kappa evaluation against manual reference, manual adjudication of disagreements

Source: [cleveland_clinic](https://doi.org/10.1038/s41746-026-03179-z) · back to [[case-matrix]]

## My notes

