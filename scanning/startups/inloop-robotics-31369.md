---
name: InLoop Robotics
batch: Spring 2026
year: 2026
status: Active
team_size: 10
website: https://inloop-robotics.com/
yc_url: https://www.ycombinator.com/companies/inloop-robotics
pattern_family: perception to physical action
technologies:
- computer vision
- reinforcement learning
- robotics / control
- sensors / IoT / wearables
function: supply chain & logistics
customer: enterprises
data_source: new dedicated hardware
novelty: 4
assistant_risk: 1
solo_feasibility: 1
transfer_targets:
- 'Grocery and retail micro-fulfillment: store operators using arms to pick online orders from shelves'
- 'Pharmacy automation: pharmacies using arms to pick, count and pack prescriptions with remote exception handling'
- 'Laundry and garment handling: industrial laundries using arms to sort and fold items with remote operator fallback'
- 'Recycling and waste sorting: sorting facilities using arms to pick materials from conveyors with human-in-the-loop recovery'
tags:
- startup
- startup/perception-to-physical-action
---
# InLoop Robotics

> Robotic arms that pick and pack your orders.

**Interaction pattern:** Robotic arms pick and pack warehouse orders on their own, detect failures as they happen, retry automatically, and call a remote human operator when stuck, with each intervention feeding back into training.

**Technology mix:** Learned manipulation policies run on robotic arms with vision-based failure detection and a teleoperation fallback; the hard part is robust grasping across diverse items and turning interventions into a reliable learning loop.

| | |
|---|---|
| Pattern family | perception to physical action |
| Technologies | computer vision, reinforcement learning, robotics / control, sensors / IoT / wearables |
| Data | new dedicated hardware: Real-world production pick-and-pack manipulation data, including failure cases and human teleoperation corrections across many SKUs and warehouse conditions. |
| Function / customer | supply chain & logistics / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 1/5 |
| Moat | A growing proprietary dataset of production failures and human interventions, plus deployed hardware and warehouse operations, compounds into better policies, though the pattern is well known among robotics peers. |

**Could transfer to**
- Grocery and retail micro-fulfillment: store operators using arms to pick online orders from shelves
- Pharmacy automation: pharmacies using arms to pick, count and pack prescriptions with remote exception handling
- Laundry and garment handling: industrial laundries using arms to sort and fold items with remote operator fallback
- Recycling and waste sorting: sorting facilities using arms to pick materials from conveyors with human-in-the-loop recovery

Source: [https://inloop-robotics.com/](https://inloop-robotics.com/) · [YC profile](https://www.ycombinator.com/companies/inloop-robotics) · back to [[startup-matrix]]

## My notes

