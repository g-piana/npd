---
name: HIRO Industries
batch: Winter 2027
year: 2027
status: Active
team_size: 2
website: https://hiroindustries.com
yc_url: https://www.ycombinator.com/companies/hiro-industries
pattern_family: perception to physical action
technologies:
- computer vision
- reinforcement learning
- robotics / control
- sensors / IoT / wearables
function: manufacturing & field operations
customer: small & mid businesses
data_source: new dedicated hardware
novelty: 3
assistant_risk: 1
solo_feasibility: 1
transfer_targets:
- 'Commercial kitchens: line cooks'' prep and assembly tasks handled by a teleoperated robot that learns the recipes'
- 'E-commerce fulfilment: small 3PLs use it for kitting, bundling and returns sorting'
- 'Lab automation: technicians use it for sample handling and pipetting that is remotely supervised'
- 'Recycling facilities: sorting operators supervise robots that learn to pick materials off the line'
tags:
- startup
- startup/perception-to-physical-action
---
# HIRO Industries

> We’re building an American robotics platform, starting with Origin,…

**Interaction pattern:** A two-armed robot does sorting, packing, kitting and assembly work on a customer's site, with a remote human taking over when it gets stuck, and the robot gradually learns to do more of the work on its own.

**Technology mix:** Teleoperation hardware is combined with learned manipulation policies (likely imitation learning from operator demonstrations); the hard part is reliable dexterous manipulation and turning teleop data into autonomy at low hardware cost.

| | |
|---|---|
| Pattern family | perception to physical action |
| Technologies | computer vision, reinforcement learning, robotics / control, sensors / IoT / wearables |
| Data | new dedicated hardware: Teleoperated demonstrations of two-armed manipulation (camera views, joint states, actions) from real customer tasks such as packing, kitting and assembly, which become training data for autonomy. |
| Function / customer | manufacturing & field operations / small & mid businesses |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 1/5 |
| Moat | Proprietary real-world manipulation demonstration data, plus the robot hardware and deployment base, though teleop-to-autonomy robotics is a crowded approach with many well-funded competitors. |

**Could transfer to**
- Commercial kitchens: line cooks' prep and assembly tasks handled by a teleoperated robot that learns the recipes
- E-commerce fulfilment: small 3PLs use it for kitting, bundling and returns sorting
- Lab automation: technicians use it for sample handling and pipetting that is remotely supervised
- Recycling facilities: sorting operators supervise robots that learn to pick materials off the line

Source: [https://hiroindustries.com](https://hiroindustries.com) · [YC profile](https://www.ycombinator.com/companies/hiro-industries) · back to [[startup-matrix]]

## My notes

