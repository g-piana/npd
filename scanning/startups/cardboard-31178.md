---
name: Cardboard
batch: Winter 2026
year: 2026
status: Active
team_size: 8
website: https://cardboard.ai
yc_url: https://www.ycombinator.com/companies/cardboard
pattern_family: copilot inside an existing tool
technologies:
- 3D / CAD generation
- LLM
- computer vision
- signal processing
- voice / speech
function: marketing
customer: mixed
data_source: existing business data
novelty: 3
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Podcast production: producers turn long recordings into clips, show notes and audiograms via an agent with an editor'
- 'Sales enablement: reps turn recorded calls and demos into short customer-specific walkthrough videos'
- 'Real estate: agents turn property walkthrough footage into listing tours and social reels'
- 'Education: instructors turn lecture recordings into chaptered micro-lessons with captions and highlights'
tags:
- startup
- startup/copilot-inside-an-existing-tool
---
# Cardboard

> AI video editor (raw footage into finished videos)

**Interaction pattern:** A user describes the video they want and uploads raw clips, and an AI agent assembles a first cut with captions, music and reframing that the user refines by chatting or on a full timeline.

**Technology mix:** A multimodal LLM agent understands footage and transcripts, then drives a real browser-based timeline editor (WebGPU) to make edits; the hard part is the performant editor core plus reliable agent control over it, not the individual models.

| | |
|---|---|
| Pattern family | copilot inside an existing tool |
| Technologies | 3D / CAD generation, LLM, computer vision, signal processing, voice / speech |
| Data | existing business data: Users' raw footage and the edit decisions, prompts, and revisions on timelines, which show which cuts, styles and formats teams accept for different video types. |
| Function / customer | marketing / mixed |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | A performant in-browser editor core with export handoff to Premiere/DaVinci and team collaboration, plus accumulated recipes and edit-preference data, is hard to replicate quickly but could be matched by incumbents like CapCut, Descript, or Adobe. |

**Could transfer to**
- Podcast production: producers turn long recordings into clips, show notes and audiograms via an agent with an editor
- Sales enablement: reps turn recorded calls and demos into short customer-specific walkthrough videos
- Real estate: agents turn property walkthrough footage into listing tours and social reels
- Education: instructors turn lecture recordings into chaptered micro-lessons with captions and highlights

Source: [https://cardboard.ai](https://cardboard.ai) · [YC profile](https://www.ycombinator.com/companies/cardboard) · back to [[startup-matrix]]

## My notes

