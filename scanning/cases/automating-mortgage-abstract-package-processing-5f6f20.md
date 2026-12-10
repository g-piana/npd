---
title: Automating Mortgage Abstract Package Processing
company: rocket_close
industry: Finance
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/rocket-close-transforms-mortgage-document-processing-with-amazon-bedrock-and-amazon-textract/
archetype: extraction & structuring
modalities:
- documents/PDF
- images
- text
deployment: pilot
sme_score: 4
buyer: title operations manager
techniques:
- OCR with layout preservation (Textract)
- Markdown conversion of OCR output
- LLM segmentation and classification
- Domain-specific prompts with few-shot examples
- Reference material injection (data dictionaries, glossaries, field-to-class mapping)
- Field-aware fuzzy and tolerance-based evaluation
transfer_targets:
- Insurance claims intake (claim file bundles)
- Law firms and legal ops (discovery and contract bundles)
- Freight and customs brokerage (shipping document packets)
tags:
- case
- case/extraction-and-structuring
---
# Automating Mortgage Abstract Package Processing

**Problem shape:** Turn long, messy scanned multi-document bundles into labeled document segments and standardized field records under a requirement for high field-level accuracy and consistent structured output.

| | |
|---|---|
| Output / decision | A table of contents with segmented and classified documents (60+ classes) plus extracted fields per document in standardized JSON for downstream title and lending systems. |
| Buyer | title operations manager |
| Binding constraint | Heterogeneous layouts, scan quality, handwriting and variable document ordering across ~75-page packages, combined with the need for field-level accuracy and a domain-aware evaluation instead of generic LLM scoring. |
| Deployment | pilot |
| Value metric | Overall accuracy of 89.71% to 91.28% across evaluation rounds; processing time reduced from about 30 minutes of manual effort per package to under 2 minutes (proof of concept results; ~2,000 packages/day, ~75 pages each). |
| SME transferability | 4/5: The OCR-then-LLM pipeline for splitting, classifying and extracting from document bundles is a common need that can be packaged with per-customer schemas, though the 60+ class taxonomy and domain reference material require setup work and accuracy of ~90% still needs human review. |

**Could transfer to**
- Insurance claims intake (claim file bundles)
- Law firms and legal ops (discovery and contract bundles)
- Freight and customs brokerage (shipping document packets)

**Techniques:** OCR with layout preservation (Textract), Markdown conversion of OCR output, LLM segmentation and classification, Domain-specific prompts with few-shot examples, Reference material injection (data dictionaries, glossaries, field-to-class mapping), Field-aware fuzzy and tolerance-based evaluation

Source: [rocket_close](https://aws.amazon.com/blogs/machine-learning/rocket-close-transforms-mortgage-document-processing-with-amazon-bedrock-and-amazon-textract/) · back to [[case-matrix]]

## My notes

