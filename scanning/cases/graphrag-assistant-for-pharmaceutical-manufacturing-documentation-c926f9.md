---
title: GraphRAG Assistant for Pharmaceutical Manufacturing Documentation
company: novo_nordisk
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/
archetype: search, retrieval & QA
modalities:
- documents/PDF
- text
- graph
deployment: production limited
sme_score: 3
buyer: manufacturing technology / process SME lead
techniques:
- GraphRAG (knowledge graph + vector index)
- hybrid BM25 + dense retrieval with reciprocal rank fusion
- reranking
- agentic clarification before retrieval
- ontology-guided extraction with human-in-the-loop entity promotion
- cited answer generation with indexed-state guardrails
transfer_targets:
- Medical device and food manufacturers with SOP/quality-system documents
- Construction and engineering firms with versioned specifications and safety procedures
- Aviation maintenance and repair organizations with controlled manuals
tags:
- case
- case/search-retrieval-and-qa
---
# GraphRAG Assistant for Pharmaceutical Manufacturing Documentation

**Problem shape:** Turn a large, versioned collection of controlled internal documents into scoped, cited answers that are current and applicable, under strict requirements to never answer outside approved evidence.

| | |
|---|---|
| Output / decision | Cited natural-language answers about manufacturing requirements, grounded in approved and effective documents, scoped by site, product generation and equipment, with clarifying questions when the scope is ambiguous. |
| Buyer | manufacturing technology / process SME lead |
| Binding constraint | Compliance and accuracy: answers must come only from approved, effective, in-scope documents. Document status, version, site and cross-references matter, and plain vector search misses exact identifiers and multi-hop relationships. |
| Deployment | production limited |
| Value metric | Some SME tasks that took hours or days reportedly take minutes; no quantified evaluation or rollout metrics given. |
| SME transferability | 3/5: Controlled-document Q&A with hybrid search and scope clarification applies to any regulated SME, but the curated expert ontology and graph upkeep need real domain effort and are hard to productize generically. |

**Could transfer to**
- Medical device and food manufacturers with SOP/quality-system documents
- Construction and engineering firms with versioned specifications and safety procedures
- Aviation maintenance and repair organizations with controlled manuals

**Techniques:** GraphRAG (knowledge graph + vector index), hybrid BM25 + dense retrieval with reciprocal rank fusion, reranking, agentic clarification before retrieval, ontology-guided extraction with human-in-the-loop entity promotion, cited answer generation with indexed-state guardrails

Source: [novo_nordisk](https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

