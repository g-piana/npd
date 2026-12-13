---
name: OpenVector
batch: Summer 2026
year: 2026
status: Active
team_size: 4
website: https://openvector.com
yc_url: https://www.ycombinator.com/companies/openvector
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
- sensors / IoT / wearables
function: manufacturing & field operations
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Retail: store managers get alerts and automatic task tickets when queues build, shelves are empty or spills occur'
- 'Construction sites: safety officers get PPE and exclusion-zone violation detection with automatic incident logging'
- 'Healthcare facilities: care staff get fall or unattended-patient detection that triggers a nurse call and a record entry'
- 'Warehouses and logistics: dock managers get automatic detection of idle trucks or blocked aisles, with WMS updates and dispatcher notifications'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# OpenVector

> AI that turns any camera to an autonomous worker with real-time vision

**Interaction pattern:** A user describes in plain English what to watch for on an existing camera feed, and an AI continuously watches the video, then automatically takes follow-up actions such as operating software, sending emails, making calls or triggering systems when the event occurs.

**Technology mix:** A fast vision-language model inference engine on continuous video streams is paired with a computer-use agent that acts in legacy systems; the hard part is low-latency, low-cost, reliable always-on VLM inference with few false alarms, rather than the action layer.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision, sensors / IoT / wearables |
| Data | sensors the user already owns (phone, camera, mic, wearable): Continuous video streams from customers' existing cameras, labelled by natural-language task definitions and the resulting events and action outcomes; this could build a library of site-specific event detectors and feedback on false positives. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Inference speed and cost at scale on continuous video, plus integrations with on-site camera systems and legacy software; the prompt-to-detector idea itself is easy to copy. |

**Could transfer to**
- Retail: store managers get alerts and automatic task tickets when queues build, shelves are empty or spills occur
- Construction sites: safety officers get PPE and exclusion-zone violation detection with automatic incident logging
- Healthcare facilities: care staff get fall or unattended-patient detection that triggers a nurse call and a record entry
- Warehouses and logistics: dock managers get automatic detection of idle trucks or blocked aisles, with WMS updates and dispatcher notifications

Source: [https://openvector.com](https://openvector.com) · [YC profile](https://www.ycombinator.com/companies/openvector) · back to [[startup-matrix]]

## My notes

