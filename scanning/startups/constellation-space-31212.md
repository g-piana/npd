---
name: Constellation Space
batch: Winter 2026
year: 2026
status: Active
team_size: 6
website: https://constellation.space/
yc_url: https://www.ycombinator.com/companies/constellation-space
pattern_family: sensing & monitoring
technologies:
- geospatial / satellite
- optimisation / operations research
- physics simulation
- signal processing
- time-series ML
function: manufacturing & field operations
customer: enterprises
data_source: existing business data
novelty: 4
assistant_risk: 1
solo_feasibility: 2
transfer_targets:
- 'Subsea and terrestrial fibre/microwave backhaul: network operators forecasting weather-induced link degradation to reroute traffic ahead of time'
- 'Drone and UAV fleets: operators predicting command-and-control and video link quality along planned routes'
- 'Maritime and aviation connectivity: airlines and shipping fleets scheduling bandwidth over satellite links based on forecast conditions'
- 'Remote IoT/LoRa networks: utilities forecasting radio link reliability to schedule data uploads'
tags:
- startup
- startup/sensing-and-monitoring
---
# Constellation Space

> Physics-grounded autonomy for satellite link forecasts and fleet ops.

**Interaction pattern:** Satellite operators get forecasts of how good each upcoming ground-contact link will be, and the software adjusts or recommends link settings ahead of every pass so less downlink data is lost.

**Technology mix:** Physics-based RF propagation and atmospheric models are combined with ML forecasting on weather and link telemetry to feed pass-by-pass planning; the hard part is accurate, calibrated link-quality prediction and safe integration with live mission control.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | geospatial / satellite, optimisation / operations research, physics simulation, signal processing, time-series ML |
| Data | existing business data: Per-pass link telemetry, ground-station performance and weather/interference conditions across customer fleets, building a proprietary dataset of predicted vs actual link quality by station, band and geography. |
| Function / customer | manufacturing & field operations / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 2/5 |
| Moat | Proprietary cross-fleet link telemetry and calibrated physics-plus-ML models, together with integrations into operators' mission control and ground networks, would be hard for a copycat to reproduce. |

**Could transfer to**
- Subsea and terrestrial fibre/microwave backhaul: network operators forecasting weather-induced link degradation to reroute traffic ahead of time
- Drone and UAV fleets: operators predicting command-and-control and video link quality along planned routes
- Maritime and aviation connectivity: airlines and shipping fleets scheduling bandwidth over satellite links based on forecast conditions
- Remote IoT/LoRa networks: utilities forecasting radio link reliability to schedule data uploads

Source: [https://constellation.space/](https://constellation.space/) · [YC profile](https://www.ycombinator.com/companies/constellation-space) · back to [[startup-matrix]]

## My notes

