---
name: ReasonBlocks
batch: Spring 2026
year: 2026
status: Active
team_size: 2
website: https://reasonblocks.com/
yc_url: https://www.ycombinator.com/companies/reasonblocks
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
- voice / speech
function: personal productivity & lifestyle
customer: mixed
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 4
solo_feasibility: 4
transfer_targets:
- 'Windows or Linux desktops: back-office staff delegating repetitive cross-app data entry by voice'
- 'Accessibility: motor-impaired users operating their computer entirely by speech with an agent performing the clicks'
- 'Legacy enterprise software: operations teams automating tasks in apps with no API, such as insurance or ERP screens'
- 'QA and testing: testers describing a flow in speech and having the agent run it across a desktop app'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# ReasonBlocks

> Jet: a fast AI assistant that uses your Mac.

**Interaction pattern:** A user holds a key and speaks a request, and an AI watches the screen and drives the mouse and keyboard across apps and websites to do the task, while the user can interrupt and take over at any time.

**Technology mix:** A speech-to-intent front end feeds a vision-language model that reads screenshots and issues mouse and keyboard actions; the hard part is fast, reliable GUI grounding and action execution that begins while the user is still speaking.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision, voice / speech |
| Data | sensors the user already owns (phone, camera, mic, wearable): Screen contents and on-screen action traces from the user's Mac, plus optional searchable screen memory and voice commands. This is user-specific context that a generic chat assistant would not see. |
| Function / customer | personal productivity & lifestyle / mixed |
| Novelty | 3/5 |
| General-assistant risk | 4/5 |
| Solo feasibility | 4/5 |
| Moat | Little beyond latency tuning, a native macOS integration and accumulated screen-memory data; frontier labs are shipping their own computer-use agents. |

**Could transfer to**
- Windows or Linux desktops: back-office staff delegating repetitive cross-app data entry by voice
- Accessibility: motor-impaired users operating their computer entirely by speech with an agent performing the clicks
- Legacy enterprise software: operations teams automating tasks in apps with no API, such as insurance or ERP screens
- QA and testing: testers describing a flow in speech and having the agent run it across a desktop app

Source: [https://reasonblocks.com/](https://reasonblocks.com/) · [YC profile](https://www.ycombinator.com/companies/reasonblocks) · back to [[startup-matrix]]

## My notes

