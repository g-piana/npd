---
title: GraphRAG Assistant for Pharmaceutical Manufacturing Documentation
company: novo_nordisk
industry: Healthcare
year: 2026
source: zenml
url: https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/
archetype: search, retrieval & QA
architecture: RAG pipeline
ai_tooling: false
modalities:
- documents/PDF
- text
- graph
deployment: production limited
sme_score: 2
buyer: manufacturing technology / quality operations manager
techniques:
- GraphRAG
- knowledge graph (Neptune)
- hybrid BM25 + dense retrieval with reciprocal rank fusion
- reranking
- clarification-first agent (Strands/AgentCore)
- ontology-guided extraction with human-in-the-loop
transfer_targets:
- Medical device and food manufacturers with SOP and quality systems
- Construction and engineering firms with controlled specs and drawings
- Legal and compliance teams managing policy and contract versions
tags:
- case
- case/search-retrieval-and-qa
---
# GraphRAG Assistant for Pharmaceutical Manufacturing Documentation

**Problem shape:** Turn a large controlled-document collection with versions, scopes and cross-references into cited, scope-correct answers under strict regulatory requirements that forbid answering outside approved, effective evidence.

| | |
|---|---|
| Output / decision | Cited natural-language answers about current, in-scope manufacturing requirements, preceded by clarifying questions to establish site, product generation and equipment, and grounded in approved, effective documents. |
| Built as | RAG pipeline |
| Buyer | manufacturing technology / quality operations manager |
| Binding constraint | Regulated, high-stakes setting: answers must be current, scope-specific and grounded in approved documents, with multi-hop references across versions and sites, and no confident answers outside the evidence. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The pattern of scope-aware, cited document QA is broadly useful, but this build needs a curated expert ontology, a graph plus search stack, and a controlled-document vault with status metadata, so it needs technical setup and in-house curation. |

**Could transfer to**
- Medical device and food manufacturers with SOP and quality systems
- Construction and engineering firms with controlled specs and drawings
- Legal and compliance teams managing policy and contract versions

**Techniques:** GraphRAG, knowledge graph (Neptune), hybrid BM25 + dense retrieval with reciprocal rank fusion, reranking, clarification-first agent (Strands/AgentCore), ontology-guided extraction with human-in-the-loop

Source: [novo_nordisk](https://aws.amazon.com/blogs/machine-learning/novo-nordisk-modernizes-manufacturing-process-documents-with-amazon-bedrock-agentcore/) · back to [[case-matrix]]

## My notes

