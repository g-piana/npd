---
name: HeyClicky
batch: Spring 2026
year: 2026
status: Active
team_size: 0
website: https://heyclicky.com/
yc_url: https://www.ycombinator.com/companies/heyclicky
pattern_family: copilot inside an existing tool
technologies:
- LLM
- computer vision
- voice / speech
function: personal productivity & lifestyle
customer: consumers
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 5
solo_feasibility: 4
transfer_targets:
- 'Software onboarding: new employees get voice walkthroughs inside CRM or ERP tools without reading docs'
- 'Creative software: designers or video editors ask how to perform a task in Figma or Premiere and get cursor-guided steps'
- 'Accessibility: low-vision or low-digital-literacy users operate unfamiliar apps by voice with on-screen guidance'
- 'IT support: helpdesk staff hand off routine troubleshooting to a screen-aware assistant that spawns diagnostic agents'
tags:
- startup
- startup/copilot-inside-an-existing-tool
---
# HeyClicky

> The simplest interface in the world to talk AI models + spawn agents

**Interaction pattern:** A small assistant sits beside the user's mouse pointer, sees their screen, answers spoken questions by guiding them through what they're doing, and can launch background agents on a voice command to build or research things.

**Technology mix:** Screen capture plus speech input feed a multimodal LLM for contextual guidance, with an agent-spawning layer for background tasks; the hard part is reliable screen understanding with low latency and dependable agent execution, though most components are available via APIs.

| | |
|---|---|
| Pattern family | copilot inside an existing tool |
| Technologies | LLM, computer vision, voice / speech |
| Data | sensors the user already owns (phone, camera, mic, wearable): Screen contents, cursor position and spoken queries across applications, which could reveal how users work and where they get stuck; nothing proprietary is evident from the description. |
| Function / customer | personal productivity & lifestyle / consumers |
| Novelty | 3/5 |
| General-assistant risk | 5/5 |
| Solo feasibility | 4/5 |
| Moat | Little beyond UX polish and distribution; OS-level and general assistants (desktop apps with screen sharing and agent modes) are converging on the same capability. |

**Could transfer to**
- Software onboarding: new employees get voice walkthroughs inside CRM or ERP tools without reading docs
- Creative software: designers or video editors ask how to perform a task in Figma or Premiere and get cursor-guided steps
- Accessibility: low-vision or low-digital-literacy users operate unfamiliar apps by voice with on-screen guidance
- IT support: helpdesk staff hand off routine troubleshooting to a screen-aware assistant that spawns diagnostic agents

Source: [https://heyclicky.com/](https://heyclicky.com/) · [YC profile](https://www.ycombinator.com/companies/heyclicky) · back to [[startup-matrix]]

## My notes

