---
name: Lexius
batch: Winter 2026
year: 2026
status: Active
team_size: 3
website: https://www.lexius.ai
yc_url: https://www.ycombinator.com/companies/lexius
pattern_family: sensing & monitoring
technologies:
- LLM
- computer vision
- time-series ML
function: quality, testing & inspection
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 1
solo_feasibility: 3
transfer_targets:
- 'Warehouses and logistics: safety managers detect forklift near-misses and PPE violations from existing cameras'
- 'Hospitals and care homes: staff get alerts for patient falls and wandering from existing ceiling cameras'
- 'Restaurants and hotels: operators monitor hygiene compliance and queue or service times from existing cameras'
- 'Construction sites: site managers detect unsafe behaviour and unauthorised access out of hours'
tags:
- startup
- startup/sensing-and-monitoring
---
# Lexius

> AI for Corporate Security Cameras

**Interaction pattern:** Software watches the video feeds from a business's existing security cameras, spots events like theft or someone falling, writes up the evidence and sends an alert to staff.

**Technology mix:** Video-understanding models run on low-quality, heterogeneous CCTV streams, with integration and accuracy at scale as the hard part (as the company itself says); an LLM or similar layer probably handles incident documentation, though the text does not say so.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | LLM, computer vision, time-series ML |
| Data | sensors the user already owns (phone, camera, mic, wearable): Labelled incident footage and event timelines from many real-world, low-quality CCTV deployments across sites, which could build a dataset of retail and workplace incidents (theft, slip-and-falls) that others lack. |
| Function / customer | quality, testing & inspection / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 3/5 |
| Moat | Integration with fragmented legacy camera systems, plus accumulated incident data and tuned accuracy on poor-quality footage, would slow a copycat; the models themselves are not a barrier. |

**Could transfer to**
- Warehouses and logistics: safety managers detect forklift near-misses and PPE violations from existing cameras
- Hospitals and care homes: staff get alerts for patient falls and wandering from existing ceiling cameras
- Restaurants and hotels: operators monitor hygiene compliance and queue or service times from existing cameras
- Construction sites: site managers detect unsafe behaviour and unauthorised access out of hours

Source: [https://www.lexius.ai](https://www.lexius.ai) · [YC profile](https://www.ycombinator.com/companies/lexius) · back to [[startup-matrix]]

## My notes

