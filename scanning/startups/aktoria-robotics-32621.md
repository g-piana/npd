---
name: Aktoria Robotics
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://aktoria.com/
yc_url: https://www.ycombinator.com/companies/aktoria-robotics
pattern_family: perception to physical action
technologies:
- computer vision
- robotics / control
- sensors / IoT / wearables
function: manufacturing & field operations
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 1
solo_feasibility: 2
transfer_targets:
- 'Autonomous vehicles and delivery robots: remote operators resolve edge cases and the fixes feed back into training'
- 'Warehouse picking: human fallback for failed grasps with recorded corrections used to retrain the picker'
- 'Surgical and inspection robots: remote specialists guide a robot on-site while sessions are logged'
- 'Agricultural machinery: remote drivers handle difficult field situations for autonomous tractors'
tags:
- startup
- startup/perception-to-physical-action
---
# Aktoria Robotics

> Human as API for robots

**Interaction pattern:** A remote human operator is called in to take over or guide a robot when it gets stuck, and the robot's actions and the operator's corrections are recorded for later improvement.

**Technology mix:** Low-latency video and control streaming between remote operators and heterogeneous robots is the hard part; the AI side is mainly learning from the captured intervention data, and the text does not say how much ML is actually involved.

| | |
|---|---|
| Pattern family | perception to physical action |
| Technologies | computer vision, robotics / control, sensors / IoT / wearables |
| Data | existing business data: Human teleoperation demonstrations and intervention logs paired with robot sensor streams across different robot types and deployments, useful as training data for robot policies. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 2/5 |
| Moat | Integrations with many robot platforms, a pool of trained operators, and a growing proprietary dataset of interventions give some stickiness, though teleoperation tooling is replicable by robotics teams. |

**Could transfer to**
- Autonomous vehicles and delivery robots: remote operators resolve edge cases and the fixes feed back into training
- Warehouse picking: human fallback for failed grasps with recorded corrections used to retrain the picker
- Surgical and inspection robots: remote specialists guide a robot on-site while sessions are logged
- Agricultural machinery: remote drivers handle difficult field situations for autonomous tractors

Source: [https://aktoria.com/](https://aktoria.com/) · [YC profile](https://www.ycombinator.com/companies/aktoria-robotics) · back to [[startup-matrix]]

## My notes

