---
title: Interpreting Agent Tool Selection with Sparse Autoencoders
company: dataiku
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/
archetype: other
modalities:
- text
- code
deployment: pilot
sme_score: 1
buyer: AI/ML platform engineer or AI governance and safety lead
techniques:
- sparse autoencoders (JumpReLU)
- activation capture via patched vLLM
- contrastive pair dataset
- causal activation ablation
- token-level fuzzing
- LLM-assisted feature labeling
transfer_targets:
- Regulated financial services (auditing agent decisions)
- Healthcare AI governance teams
- Enterprise AI platform and MLOps teams
tags:
- case
- case/other
---
# Interpreting Agent Tool Selection with Sparse Autoencoders

**Problem shape:** Turn a language-model agent's internal activations at the moment it picks a tool into human-readable features that show why that tool was chosen, under the constraint that explanations must be grounded in the model's internals rather than its own narrative.

| | |
|---|---|
| Output / decision | Interpretable feature attributions and descriptions for each agent tool-selection decision, with ablation-based evidence of causal contribution, to support inspection and debugging of agent behavior. |
| Buyer | AI/ML platform engineer or AI governance and safety lead |
| Binding constraint | Requires open-weight model access and substantial compute; training data was synthetic and domain-specific; some tool types were left unexplained; results are preliminary and may not generalize. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 1/5: It requires open-weight model internals, SAE training on large activation datasets, and heavy compute, so it fits research and platform teams rather than typical small or mid-sized businesses. |

**Could transfer to**
- Regulated financial services (auditing agent decisions)
- Healthcare AI governance teams
- Enterprise AI platform and MLOps teams

**Techniques:** sparse autoencoders (JumpReLU), activation capture via patched vLLM, contrastive pair dataset, causal activation ablation, token-level fuzzing, LLM-assisted feature labeling

Source: [dataiku](https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/) · back to [[case-matrix]]

## My notes

