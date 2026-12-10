---
title: Local LLM Extraction for Kidney Cancer Research Databases
company: cleveland_clinic
industry: Healthcare
year: 2026
source: zenml
url: https://doi.org/10.1038/s41746-026-03179-z
archetype: extraction & structuring
architecture: single LLM call
ai_tooling: false
modalities:
- text
- documents/PDF
deployment: pilot
sme_score: 3
buyer: clinical research director / research data manager
techniques:
- locally hosted open-source LLM
- structured information extraction
- agreement and Cohen's kappa evaluation
- manual adjudication of disagreements
- retrospective validation against curated database
transfer_targets:
- Law firms (extracting terms and dates from case files and contracts)
- Insurance claims departments (structuring adjuster notes and reports)
- Clinical trial sites and CROs (abstracting charts for trial databases)
tags:
- case
- case/extraction-and-structuring
---
# Local LLM Extraction for Kidney Cancer Research Databases

**Problem shape:** Turn free-text records scattered across many documents into consistent structured database fields under a rule that sensitive data never leaves the organisation's own environment.

| | |
|---|---|
| Output / decision | Structured research database fields (14 operative, pathology and radiology variables) extracted from clinical notes, to replace or reduce manual chart abstraction. |
| Built as | single LLM call |
| Buyer | clinical research director / research data manager |
| Binding constraint | Patient data privacy requires local deployment; accuracy must match human abstraction across a large volume of heterogeneous notes, and the manual reference itself is imperfect. |
| Deployment | pilot |
| Value metric | 97.5% overall agreement with manual reference across 136,425 data elements from 130,509 notes (8,366 patients); pathology variables >98% agreement with κ>0.90; adjudication favored LLM for 10 of 14 variables. Labor savings not quantified. |
| SME transferability | 3/5: Extracting structured fields from unstructured documents is broadly useful, but this setup needs a technical team to self-host an LLM and validate it against a curated reference, and the write-up omits model, prompt and schema details. |

**Could transfer to**
- Law firms (extracting terms and dates from case files and contracts)
- Insurance claims departments (structuring adjuster notes and reports)
- Clinical trial sites and CROs (abstracting charts for trial databases)

**Techniques:** locally hosted open-source LLM, structured information extraction, agreement and Cohen's kappa evaluation, manual adjudication of disagreements, retrospective validation against curated database

Source: [cleveland_clinic](https://doi.org/10.1038/s41746-026-03179-z) · back to [[case-matrix]]

## My notes

