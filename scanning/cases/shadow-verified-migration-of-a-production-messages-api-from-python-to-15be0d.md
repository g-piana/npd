---
title: Shadow-Verified Migration of a Production Messages API from Python to Rust
company: anthropic
industry: Tech
year: 2026
source: zenml
url: https://www.anthropic.com/research/migrating-api-to-rust
archetype: agentic workflow automation
modalities:
- code
- text
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: VP of Engineering / platform engineering lead
techniques:
- shadow traffic comparison against production oracle
- single model call with output replay
- privacy-preserving structural mismatch fingerprints
- mismatch grouping and deduplication
- coordinator and worker Claude agents
- sandboxed agent diagnose-and-fix loops
- human review
transfer_targets:
- Fintech or payments teams migrating legacy backends
- E-commerce platform teams replatforming checkout or pricing services
- Healthcare IT teams rewriting claims or billing engines
tags:
- case
- case/agentic-workflow-automation
---
# Shadow-Verified Migration of a Production Messages API from Python to Rust

**Problem shape:** Turn a live, changing legacy service and its replacement into verified behavioral equivalence under privacy limits, nondeterministic outputs, and no downtime or feature freeze.

| | |
|---|---|
| Output / decision | A Rust reimplementation of the Messages API with per-stage mismatch fingerprints and agent-proposed fixes, used to decide when to roll out traffic gradually from the Python service. |
| Buyer | VP of Engineering / platform engineering lead |
| Binding constraint | Proving parity with a moving production system when tests are coupled to internals, model output is nondeterministic, customer content cannot be exposed, and duplicate model calls would double-count billing. |
| Deployment | production at scale |
| Value metric | About 70% less CPU per request and about 20% lower median time to first token after the Rust rollout (self-reported by Anthropic). |
| SME transferability | 3/5: The shadow-oracle and fingerprint-grouping pattern could be packaged as migration-verification tooling for smaller teams, but it presumes production traffic, an existing reference implementation and strong engineering capability. |

**Could transfer to**
- Fintech or payments teams migrating legacy backends
- E-commerce platform teams replatforming checkout or pricing services
- Healthcare IT teams rewriting claims or billing engines

**Techniques:** shadow traffic comparison against production oracle, single model call with output replay, privacy-preserving structural mismatch fingerprints, mismatch grouping and deduplication, coordinator and worker Claude agents, sandboxed agent diagnose-and-fix loops, human review

Source: [anthropic](https://www.anthropic.com/research/migrating-api-to-rust) · back to [[case-matrix]]

## My notes

