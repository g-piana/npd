---
title: Natural-Language Campaign Creation for the Spotify Ads API
company: spotify
industry: Media & Entertainment
year: 2026
source: zenml
url: https://engineering.atspotify.com/2026/5/spotify-ads-api-claude-plugins/
archetype: multi-step back-office automation
architecture: agent / multi-agent
ai_tooling: false
modalities:
- text
- code
- web/app interactions
deployment: production limited
sme_score: 3
buyer: advertiser / ad operations manager (and ads API developer)
techniques:
- Claude Code plugin
- OpenAPI spec grounding
- OpenAPI Links for workflow dependencies
- curated reference docs
- PreToolUse hook for OAuth refresh
- human-in-the-loop confirmation toggle
transfer_targets:
- E-commerce platform operators (bulk product and listing setup via marketplace APIs)
- Marketing agencies (multi-channel campaign setup across Google/Meta APIs)
- SaaS vendors with complex configuration APIs (CRM, ERP, payments onboarding)
tags:
- case
- case/multi-step-back-office-automation
---
# Natural-Language Campaign Creation for the Spotify Ads API

**Problem shape:** Turn a plain-language description of a goal into a correctly ordered chain of dependent calls against a complex, multi-resource API, under the constraint that mistakes can spend real money.

| | |
|---|---|
| Output / decision | A sequence of Ads API requests, shown as curl commands, that create a campaign, ad sets and ads. They are either executed after user confirmation or executed automatically, with clarifying questions when inputs are missing. |
| Built as | agent / multi-agent |
| Buyer | advertiser / ad operations manager (and ads API developer) |
| Binding constraint | Hierarchical API with 30+ resource types, nested targeting, ID dependencies and special value formats, where errors affect ad spend. Reliability depends on the model following prose instructions, and idempotency safeguards are still only planned. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 3/5: Any SaaS with a multi-step API could offer a natural-language setup layer from its OpenAPI spec, but this plugin targets developers using a coding-agent environment, and the source reports no evaluation, so SMEs would need a technical buyer and some setup. |

**Could transfer to**
- E-commerce platform operators (bulk product and listing setup via marketplace APIs)
- Marketing agencies (multi-channel campaign setup across Google/Meta APIs)
- SaaS vendors with complex configuration APIs (CRM, ERP, payments onboarding)

**Techniques:** Claude Code plugin, OpenAPI spec grounding, OpenAPI Links for workflow dependencies, curated reference docs, PreToolUse hook for OAuth refresh, human-in-the-loop confirmation toggle

Source: [spotify](https://engineering.atspotify.com/2026/5/spotify-ads-api-claude-plugins/) · back to [[case-matrix]]

## My notes

