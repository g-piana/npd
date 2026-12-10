---
title: AI-Assisted Migration of Zeppelin Notebooks to Databricks
company: deutsche_börse
industry: Finance
year: 2026
source: zenml
url: https://www.databricks.com/blog/how-deutsche-borse-built-generative-ai-tool-tackle-large-scale-migration-zeppelin-notebooks
archetype: generation & drafting
modalities:
- code
- documents/PDF
deployment: pilot
sme_score: 4
buyer: head of data platform / analytics engineering manager
techniques:
- deterministic format converter
- environment-specific prompt generation
- LLM assistant (Databricks Genie)
- human-in-the-loop review
- Databricks App front end
transfer_targets:
- Insurance firms migrating legacy SAS or Excel/VBA analytics
- Mid-size software or IT consultancies doing client platform migrations
- Retail or logistics BI teams moving off deprecated reporting tools
tags:
- case
- case/generation-and-drafting
---
# AI-Assisted Migration of Zeppelin Notebooks to Databricks

**Problem shape:** Turn a large pile of legacy analyst scripts in an outdated format into working equivalents on a new platform under the constraint that business-specific logic must not be silently altered.

| | |
|---|---|
| Output / decision | A converted notebook file in the target format with its structure mapped deterministically, plus an environment-aware prompt that guides a human-assisted LLM session to reconstruct the logic natively on the new platform. |
| Buyer | head of data platform / analytics engineering manager |
| Binding constraint | Heterogeneous, business-specific legacy logic made a pure rules-based rewrite unsuitable, while a fully automated LLM rewrite risked silent semantic errors; the migration deadline was set by the vendor's planned decommissioning of the legacy tool in 2027. |
| Deployment | pilot |
| Value metric | Company-reported reduction of redevelopment effort from hours to about 15-20 minutes per notebook; large-scale testing and validation were still in progress at publication. |
| SME transferability | 4/5: The pattern of splitting migration into a deterministic structural converter plus a context-primed LLM step with human review is reusable by any business facing a legacy-tool end-of-life, though the value depends on the particular source and target platforms. |

**Could transfer to**
- Insurance firms migrating legacy SAS or Excel/VBA analytics
- Mid-size software or IT consultancies doing client platform migrations
- Retail or logistics BI teams moving off deprecated reporting tools

**Techniques:** deterministic format converter, environment-specific prompt generation, LLM assistant (Databricks Genie), human-in-the-loop review, Databricks App front end

Source: [deutsche_börse](https://www.databricks.com/blog/how-deutsche-borse-built-generative-ai-tool-tackle-large-scale-migration-zeppelin-notebooks) · back to [[case-matrix]]

## My notes

