---
title: Natural-Language Campaign Creation for the Spotify Ads API
company: spotify
industry: Media & Entertainment
year: 2026
source: zenml
url: https://engineering.atspotify.com/2026/5/spotify-ads-api-claude-plugins/
archetype: agentic workflow automation
modalities:
- text
- documents/PDF
- code
- web/app interactions
deployment: production limited
sme_score: 4
buyer: advertising operations manager / developer at an advertiser or agency
techniques:
- LLM coding agent with plugin (Claude Code)
- grounding in curated docs and OpenAPI spec
- OpenAPI Links for workflow dependencies
- pre-flight checks (audience size, geo-ID lookup)
- PreToolUse hook for OAuth refresh
- human-in-the-loop confirmation toggle
transfer_targets:
- e-commerce operations (marketplace/catalog APIs)
- marketing agencies managing multiple ad platforms
- SaaS/CRM admins automating multi-object record setup
tags:
- case
- case/agentic-workflow-automation
---
# Natural-Language Campaign Creation for the Spotify Ads API

**Problem shape:** Turn a plain-language description of a goal into a correctly ordered chain of dependent calls to a many-endpoint, nested-parameter API under a requirement that actions touching real money stay reviewable.

| | |
|---|---|
| Output / decision | A sequence of ready-to-run, visible curl requests (or executed calls) that create the campaign, ad set and ad entities in dependency order, with missing inputs requested from the user. |
| Buyer | advertising operations manager / developer at an advertiser or agency |
| Binding constraint | Complex hierarchical API (30+ resource types, ID lookups, unit conversions, dependent calls) where errors affect ad spend; correctness depends on the model following prose instructions, with no formal tests or idempotency safeguards yet. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 4/5: The pattern of an LLM agent grounded in an OpenAPI spec and curated docs, with visible requests and a confirmation toggle, is cheap to build in Markdown/Bash/Python and reusable for any SaaS with a multi-step API, though the source gives no reliability data. |

**Could transfer to**
- e-commerce operations (marketplace/catalog APIs)
- marketing agencies managing multiple ad platforms
- SaaS/CRM admins automating multi-object record setup

**Techniques:** LLM coding agent with plugin (Claude Code), grounding in curated docs and OpenAPI spec, OpenAPI Links for workflow dependencies, pre-flight checks (audience size, geo-ID lookup), PreToolUse hook for OAuth refresh, human-in-the-loop confirmation toggle

Source: [spotify](https://engineering.atspotify.com/2026/5/spotify-ads-api-claude-plugins/) · back to [[case-matrix]]

## My notes

