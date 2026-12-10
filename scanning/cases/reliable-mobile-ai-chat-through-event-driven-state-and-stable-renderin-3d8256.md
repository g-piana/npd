---
title: Reliable Mobile AI Chat Through Event-Driven State and Stable Rendering
company: doctolib
industry: Healthcare
year: 2026
source: zenml
url: https://medium.com/doctolib/building-reliable-ai-chat-on-mobile-01015d74422e
archetype: conversation & support
modalities:
- text
- web/app interactions
deployment: production at scale
sme_score: 3
buyer: mobile engineering lead / product manager of a consumer health app
techniques:
- event-driven incremental feed
- explicit client state machine
- adaptive polling
- cursor-based pagination
- custom React Native list component with anchor and growing-item primitives
transfer_targets:
- fintech or banking apps with AI assistants
- customer support apps for e-commerce
- legal or HR advice chat apps
tags:
- case
- case/conversation-and-support
---
# Reliable Mobile AI Chat Through Event-Driven State and Stable Rendering

**Problem shape:** Turn a slow, variable-latency, growing backend reply stream into a stable, trustworthy chat screen on a phone under unreliable waiting times, backgrounding and layout reflow.

| | |
|---|---|
| Output / decision | A reliable mobile chat experience: an incremental event feed with explicit client states (waiting, rendering, backgrounded, error), adaptive polling, and an open-source list component that keeps the reader's scroll position steady while AI answers grow. |
| Buyer | mobile engineering lead / product manager of a consumer health app |
| Binding constraint | Unpredictable AI response times and growing rich-text messages made it hard to tell slow from failed requests, caused wasted polling (about 80% of polls returned unchanged data), and broke scroll behavior in standard list components. |
| Deployment | production at scale |
| Value metric | About 80% of polls in the earlier snapshot-based design returned unchanged data; no post-migration performance figures are given. |
| SME transferability | 3/5: The event-feed and stable-scroll patterns are reusable by any small team shipping an AI chat in a mobile app, and the open-source component lowers the barrier, but it is engineering infrastructure rather than a standalone product, and the write-up gives no model or quality details. |

**Could transfer to**
- fintech or banking apps with AI assistants
- customer support apps for e-commerce
- legal or HR advice chat apps

**Techniques:** event-driven incremental feed, explicit client state machine, adaptive polling, cursor-based pagination, custom React Native list component with anchor and growing-item primitives

Source: [doctolib](https://medium.com/doctolib/building-reliable-ai-chat-on-mobile-01015d74422e) · back to [[case-matrix]]

## My notes

