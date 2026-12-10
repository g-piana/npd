---
title: Interpreting Agent Tool Selection with Sparse Autoencoders
company: dataiku
industry: Tech
year: 2026
source: zenml
url: https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/
archetype: other
architecture: other
ai_tooling: true
modalities:
- text
deployment: pilot
sme_score: 1
buyer: AI/ML engineer or agent platform team lead
techniques:
- sparse autoencoders
- JumpReLU activation
- contrastive pair analysis
- activation ablation
- token-level fuzzing
- patched vLLM activation capture
transfer_targets:
- AI safety and audit teams in regulated finance
- Model risk management in insurance
- Enterprise AI platform teams
tags:
- case
- case/other
---
# Interpreting Agent Tool Selection with Sparse Autoencoders

**Problem shape:** Turn internal model activations at a choice point into human-readable features that explain why an automated decision-maker picked one option over another, under the constraint of needing weight-level access and heavy compute.

| | |
|---|---|
| Output / decision | Interpretable SAE feature attributions and descriptions for why an LLM agent selected a given tool, plus evaluation of whether those features causally affect the choice. |
| Built as | other |
| Buyer | AI/ML engineer or agent platform team lead |
| Binding constraint | Requires open-weight model access, a patched inference server, substantial compute, and synthetic domain-specific training data. Results are preliminary and some tool types remain unexplained. |
| Deployment | pilot |
| Value metric | not stated |
| SME transferability | 1/5: This is an open-source interpretability research toolkit that needs model weights, GPU compute and ML expertise, so it only makes sense for AI engineering teams, not for typical small businesses. |

**Could transfer to**
- AI safety and audit teams in regulated finance
- Model risk management in insurance
- Enterprise AI platform teams

**Techniques:** sparse autoencoders, JumpReLU activation, contrastive pair analysis, activation ablation, token-level fuzzing, patched vLLM activation capture

Source: [dataiku](https://www.infoq.com/presentations/explainable-ai-llm-agent-decisions/) · back to [[case-matrix]]

## My notes

