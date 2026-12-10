---
title: Shadow-Verified Migration of a Production Messages API from Python to Rust
company: anthropic
industry: Tech
year: 2026
source: zenml
url: https://www.anthropic.com/research/migrating-api-to-rust
archetype: other
architecture: agent / multi-agent
ai_tooling: true
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 1
buyer: VP of engineering / platform engineering lead
techniques:
- shadow traffic comparison
- single model call with output replay
- privacy-preserving difference fingerprinting
- multi-agent coordinator/worker loop
- sandboxed agent checks
- human-in-the-loop review
transfer_targets:
- Fintech payment platforms migrating legacy services
- Large e-commerce backends replatforming
- Healthcare software vendors rewriting regulated systems
tags:
- case
- case/other
---
# Shadow-Verified Migration of a Production Messages API from Python to Rust

**Problem shape:** Turn a legacy production service and its live traffic into a verified behaviorally equivalent rewrite under constraints of privacy, nondeterministic outputs, and a continuously changing target.

| | |
|---|---|
| Output / decision | A Rust reimplementation of the Messages API, with shadow-comparison fingerprints and agent-proposed fixes, used to decide parity and rollout readiness. |
| Built as | agent / multi-agent |
| Buyer | VP of engineering / platform engineering lead |
| Binding constraint | Proving behavioral parity against a changing production system without exposing customer content, double-billing usage, or being confounded by nondeterministic model output; test suites were coupled to Python internals. |
| Deployment | production at scale |
| Value metric | About 70% less CPU per request and about 20% lower median time to first token after the Rust rollout (self-reported). |
| SME transferability | 1/5: It depends on a large-scale production service, heavy live traffic, and an in-house engineering team, so it only makes sense inside a big tech organisation. |

**Could transfer to**
- Fintech payment platforms migrating legacy services
- Large e-commerce backends replatforming
- Healthcare software vendors rewriting regulated systems

**Techniques:** shadow traffic comparison, single model call with output replay, privacy-preserving difference fingerprinting, multi-agent coordinator/worker loop, sandboxed agent checks, human-in-the-loop review

Source: [anthropic](https://www.anthropic.com/research/migrating-api-to-rust) · back to [[case-matrix]]

## My notes

