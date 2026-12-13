---
name: Radley
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://radley.health/
yc_url: https://www.ycombinator.com/companies/radley
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
function: health & care delivery
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 2
solo_feasibility: 1
transfer_targets:
- 'Pathology: lab groups use agents to prep slides and draft reports for pathologists'
- 'Dermatology and teledermatology: owned clinics triage images and draft assessments for dermatologists'
- 'Cardiology diagnostics (ECG/echo reading): owned reading practice automates intake, triage and report drafting'
- 'Medical billing and coding services: owned back-office operations rebuilt around agents for claims processing'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Radley

> The AI-native radiology practice

**Interaction pattern:** Radiologists at an acquired imaging practice receive scans that AI agents have prepared, triaged and drafted for them, while agents also run the surrounding administrative workflow so more scans are read by the same clinicians.

**Technology mix:** Agents for operational workflow (intake, routing, reporting, billing) combined with likely imaging models for triage and draft reads; the hard part is clinically safe, accountable interpretation integrated into legacy PACS/RIS systems, though the text does not specify the models.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision |
| Data | existing business data: Radiology scans, radiologist reports and corrections, and operational workflow data from a practice they own, which yields feedback loops on reads and throughput that software vendors lacking clinical ownership do not get. |
| Function / customer | health & care delivery / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 1/5 |
| Moat | Owning a licensed radiology practice with its contracts, radiologists and clinical accountability, plus proprietary read and operations data, is hard for pure software vendors to replicate. |

**Could transfer to**
- Pathology: lab groups use agents to prep slides and draft reports for pathologists
- Dermatology and teledermatology: owned clinics triage images and draft assessments for dermatologists
- Cardiology diagnostics (ECG/echo reading): owned reading practice automates intake, triage and report drafting
- Medical billing and coding services: owned back-office operations rebuilt around agents for claims processing

Source: [https://radley.health/](https://radley.health/) · [YC profile](https://www.ycombinator.com/companies/radley) · back to [[startup-matrix]]

## My notes

