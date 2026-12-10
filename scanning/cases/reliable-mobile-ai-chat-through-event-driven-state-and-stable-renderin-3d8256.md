---
title: Reliable Mobile AI Chat Through Event-Driven State and Stable Rendering
company: doctolib
industry: Healthcare
year: 2026
source: zenml
url: https://medium.com/doctolib/building-reliable-ai-chat-on-mobile-01015d74422e
archetype: conversation & support
architecture: other
ai_tooling: false
modalities:
- text
- web/app interactions
deployment: production limited
sme_score: 2
buyer: mobile/product engineering lead for a consumer health app
techniques:
- incremental event feed with since/cursor polling
- explicit client state machine
- adaptive polling
- anchor-based list rendering
- open-source React Native component
transfer_targets:
- Banking and insurance mobile apps with AI assistants
- Customer support chat widgets in e-commerce
- Telehealth and wellness apps
tags:
- case
- case/conversation-and-support
---
# Reliable Mobile AI Chat Through Event-Driven State and Stable Rendering

**Problem shape:** Turn a slow, variable-latency stream of backend updates into a stable, trustworthy chat screen on a phone under long response times and changing content height.

| | |
|---|---|
| Output / decision | A reliable mobile chat experience: ordered incremental conversation events applied to client state, explicit waiting/error states, and a scroll-stable message list for the AI health assistant. |
| Built as | other |
| Buyer | mobile/product engineering lead for a consumer health app |
| Binding constraint | Unpredictable AI response latency and growing rich-text messages made it hard to tell slow from failed requests and to preserve scroll position, while snapshot polling wasted requests and database reads. |
| Deployment | production limited |
| Value metric | not stated |
| SME transferability | 2/5: The pattern is a useful engineering practice for anyone embedding an AI chat in a mobile app, but it is a developer-facing technique rather than a product an SME owner would buy, and the source gives no post-migration results or model details. |

**Could transfer to**
- Banking and insurance mobile apps with AI assistants
- Customer support chat widgets in e-commerce
- Telehealth and wellness apps

**Techniques:** incremental event feed with since/cursor polling, explicit client state machine, adaptive polling, anchor-based list rendering, open-source React Native component

Source: [doctolib](https://medium.com/doctolib/building-reliable-ai-chat-on-mobile-01015d74422e) · back to [[case-matrix]]

## My notes

