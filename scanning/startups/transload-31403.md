---
name: transload
batch: Spring 2026
year: 2026
status: Active
team_size: 3
website: https://www.transload.ai
yc_url: https://www.ycombinator.com/companies/transload
pattern_family: sensing & monitoring
technologies:
- computer vision
function: supply chain & logistics
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 1
solo_feasibility: 2
transfer_targets:
- 'Parcel and courier hubs: ops teams verifying declared package size and weight class to recover under-billed shipments'
- 'Retail and grocery receiving docks: receiving managers checking delivered pallet sizes against purchase orders'
- 'Airports and airlines: baggage and cargo handlers detecting oversize items without dedicated scanners'
- 'Moving and storage companies: estimators measuring household goods volume from video for quotes'
tags:
- startup
- startup/sensing-and-monitoring
---
# transload

> Measure freight with security cameras

**Interaction pattern:** Existing warehouse security cameras watch freight moving through a facility and the system automatically reports each item's real dimensions, flagging shipments larger than declared.

**Technology mix:** Computer vision estimates 3D dimensions of arbitrary objects from ordinary, uncalibrated camera feeds while they move; accurate metric measurement from monocular CCTV across varied sites is the hard part.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | computer vision |
| Data | sensors the user already owns (phone, camera, mic, wearable): Measured true dimensions of individual shipments (pallets, furniture, tires) at scale across warehouses, compared with declared dimensions and tied to billing and trailer load data. |
| Function / customer | supply chain & logistics / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 2/5 |
| Moat | Accuracy of metric measurement on heterogeneous existing cameras, plus a growing dataset of real freight dimensions and integrations with carrier billing systems, would be hard to replicate quickly. |

**Could transfer to**
- Parcel and courier hubs: ops teams verifying declared package size and weight class to recover under-billed shipments
- Retail and grocery receiving docks: receiving managers checking delivered pallet sizes against purchase orders
- Airports and airlines: baggage and cargo handlers detecting oversize items without dedicated scanners
- Moving and storage companies: estimators measuring household goods volume from video for quotes

Source: [https://www.transload.ai](https://www.transload.ai) · [YC profile](https://www.ycombinator.com/companies/transload) · back to [[startup-matrix]]

## My notes

