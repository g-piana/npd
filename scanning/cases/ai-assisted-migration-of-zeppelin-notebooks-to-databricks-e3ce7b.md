---
title: AI-Assisted Migration of Zeppelin Notebooks to Databricks
company: deutsche_börse
industry: Finance
year: 2026
source: zenml
url: https://www.databricks.com/blog/how-deutsche-borse-built-generative-ai-tool-tackle-large-scale-migration-zeppelin-notebooks
archetype: generation & drafting
architecture: rules + ML hybrid
ai_tooling: true
modalities:
- code
- documents/PDF
deployment: pilot
sme_score: 2
buyer: head of data platform / analytics engineering manager
techniques:
- deterministic format converter
- environment-aware prompt generation
- LLM assistant (Databricks Genie)
- human-in-the-loop reconstruction
- Databricks Apps
transfer_targets:
- Insurance or banking IT teams migrating legacy BI/report scripts
- Consultancies doing SAS/Excel-macro to Python/SQL migrations
- Healthcare analytics teams moving legacy reporting code to a cloud warehouse
tags:
- case
- case/generation-and-drafting
---
# AI-Assisted Migration of Zeppelin Notebooks to Databricks

**Problem shape:** Turn a large estate of legacy notebooks written for one platform into working equivalents on another platform under the constraint that heterogeneous, business-specific logic must keep its meaning.

| | |
|---|---|
| Output / decision | Converted .ipynb notebook with original logic preserved, plus an environment-specific prompt that guides an LLM assistant (Genie) in rebuilding the notebook in a Databricks-native form. |
| Built as | rules + ML hybrid |
| Buyer | head of data platform / analytics engineering manager |
| Binding constraint | Heterogeneous, business-critical notebook logic (custom interpreters, Oracle/HDFS references, scheduling) cannot be safely rewritten by blanket rules or unchecked LLM output, and the legacy platform has a fixed decommissioning deadline. |
| Deployment | pilot |
| Value metric | Company-reported reduction in redevelopment time from hours to about 15-20 minutes per notebook; large-scale testing and validation were still in progress. |
| SME transferability | 2/5: The pattern of a deterministic converter plus a context-rich prompt for an LLM is reusable, but it targets engineering teams migrating platform-specific code and depends on an in-house data platform and technical users. |

**Could transfer to**
- Insurance or banking IT teams migrating legacy BI/report scripts
- Consultancies doing SAS/Excel-macro to Python/SQL migrations
- Healthcare analytics teams moving legacy reporting code to a cloud warehouse

**Techniques:** deterministic format converter, environment-aware prompt generation, LLM assistant (Databricks Genie), human-in-the-loop reconstruction, Databricks Apps

Source: [deutsche_börse](https://www.databricks.com/blog/how-deutsche-borse-built-generative-ai-tool-tackle-large-scale-migration-zeppelin-notebooks) · back to [[case-matrix]]

## My notes

