---
name: Surtr Defense Systems
batch: Spring 2026
year: 2026
status: Active
team_size: 2
website: https://surtrdefense.com
yc_url: https://www.ycombinator.com/companies/surtr-defense-systems
pattern_family: sensing & monitoring
technologies:
- computer vision
- geospatial / satellite
- sensors / IoT / wearables
- signal processing
- time-series ML
function: manufacturing & field operations
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 1
solo_feasibility: 2
transfer_targets:
- 'Airport and airspace security: operators fuse radar, camera and transponder feeds to spot unauthorized aircraft'
- 'Maritime port security: coast guards merge AIS, radar and camera feeds to flag suspicious vessels'
- 'Critical infrastructure perimeter security: facility teams combine fence sensors, cameras and thermal into one threat picture'
- 'Wildfire and disaster monitoring: emergency agencies fuse satellite, camera and weather-sensor feeds to prioritize response'
tags:
- startup
- startup/sensing-and-monitoring
---
# Surtr Defense Systems

> The hardware-agnostic operating system for drone defense

**Interaction pattern:** Operators see one live map that merges feeds from many different detectors, and an AI labels each flying object as a threat or not and suggests a response for the human to approve.

**Technology mix:** Heterogeneous sensor ingestion and multi-modal track fusion (radar, RF, EO/IR, acoustic) feeding a classifier and recommendation layer; the hard part is real-time fusion across vendor-specific protocols with low false-alarm rates.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | computer vision, geospatial / satellite, sensors / IoT / wearables, signal processing, time-series ML |
| Data | sensors the user already owns (phone, camera, mic, wearable): Cross-sensor drone detection tracks, RF signatures, and operator engagement decisions across different hardware deployments, which could build a labeled threat-signature library. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 2/5 |
| Moat | Integrations with many hardware vendors, accreditation by defense customers, and an accumulating library of real-world drone signatures and operator decisions. |

**Could transfer to**
- Airport and airspace security: operators fuse radar, camera and transponder feeds to spot unauthorized aircraft
- Maritime port security: coast guards merge AIS, radar and camera feeds to flag suspicious vessels
- Critical infrastructure perimeter security: facility teams combine fence sensors, cameras and thermal into one threat picture
- Wildfire and disaster monitoring: emergency agencies fuse satellite, camera and weather-sensor feeds to prioritize response

Source: [https://surtrdefense.com](https://surtrdefense.com) · [YC profile](https://www.ycombinator.com/companies/surtr-defense-systems) · back to [[startup-matrix]]

## My notes

