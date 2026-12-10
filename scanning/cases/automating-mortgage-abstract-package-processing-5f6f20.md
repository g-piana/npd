---
title: Automating Mortgage Abstract Package Processing
company: rocket_close
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/rocket-close-transforms-mortgage-document-processing-with-amazon-bedrock-and-amazon-textract/
archetype: extraction & structuring
architecture: RAG pipeline
ai_tooling: false
modalities:
- documents/PDF
- images
- text
deployment: pilot
sme_score: 4
buyer: title operations manager
techniques:
- OCR with layout preservation
- LLM document segmentation and classification
- domain-specific prompting with data dictionaries and glossaries
- few-shot examples
- structured JSON output
- field-aware evaluation with fuzzy and tolerance matching
transfer_targets:
- law firms handling due diligence or discovery bundles
- insurance claims and underwriting file intake
- freight forwarders and customs brokers processing shipment document packs
tags:
- case
- case/extraction-and-structuring
---
# Automating Mortgage Abstract Package Processing

**Problem shape:** Turn long, messy scanned multi-document bundles into labeled document boundaries and standardized field records under a requirement of high field-level accuracy across 60+ document types.

| | |
|---|---|
| Output / decision | Table of contents with segmented, classified documents and per-document extracted fields as standardized JSON for downstream title and lending systems. |
| Built as | RAG pipeline |
| Buyer | title operations manager |
| Binding constraint | Accuracy on heterogeneous scans (handwriting, stamps, tables, variable layouts) across 60+ document classes, with errors that flow into downstream title and lending workflows. |
| Deployment | pilot |
| Value metric | Overall accuracy of 89.71% to 91.28% across evaluation rounds; processing time cut from about 30 minutes of manual effort per package to under 2 minutes (proof of concept). |
| SME transferability | 4/5: Splitting, classifying and extracting fields from scanned document bundles is a common pain for small firms, using PDFs they already have, though it needs a per-domain schema, reference material and an integration with downstream systems. |

**Could transfer to**
- law firms handling due diligence or discovery bundles
- insurance claims and underwriting file intake
- freight forwarders and customs brokers processing shipment document packs

**Techniques:** OCR with layout preservation, LLM document segmentation and classification, domain-specific prompting with data dictionaries and glossaries, few-shot examples, structured JSON output, field-aware evaluation with fuzzy and tolerance matching

Source: [rocket_close](https://aws.amazon.com/blogs/machine-learning/rocket-close-transforms-mortgage-document-processing-with-amazon-bedrock-and-amazon-textract/) · back to [[case-matrix]]

## My notes

