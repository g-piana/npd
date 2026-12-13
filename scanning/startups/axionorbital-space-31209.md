---
name: AxionOrbital Space
batch: Winter 2026
year: 2026
status: Active
team_size: 2
website: https://axionorbital.space/
yc_url: https://www.ycombinator.com/companies/axionorbital-space
pattern_family: data capture to insight
technologies:
- computer vision
- geospatial / satellite
- signal processing
function: market intelligence & research
customer: enterprises
data_source: public or web data
novelty: 4
assistant_risk: 2
solo_feasibility: 3
transfer_targets:
- 'Medical imaging: radiologists use cross-modality translation (e.g. MRI to CT-like views) to read scans when one modality is unavailable'
- 'Industrial inspection: maintenance teams convert thermal or X-ray images into human-readable visual views of equipment faults'
- 'Agriculture: crop insurers and agronomists get cloud-free crop monitoring from radar for field condition assessment'
- 'Autonomous vehicles: perception teams translate radar or lidar returns into camera-like views for fog and night driving'
tags:
- startup
- startup/data-capture-to-insight
---
# AxionOrbital Space

> Foundation models for 24/7 Earth Observation

**Interaction pattern:** Users feed in radar satellite scans that look like noise to humans, and an AI instantly turns them into clear, optical-style photos they can read and analyse, even at night or through cloud.

**Technology mix:** A one-step diffusion generative model performs SAR-to-optical image translation on satellite radar data; the hard part is producing faithful (not hallucinated) translations from complex radar backscatter physics, and validating them.

| | |
|---|---|
| Pattern family | data capture to insight |
| Technologies | computer vision, geospatial / satellite, signal processing |
| Data | public or web data: Paired SAR and optical satellite imagery used to train the translation model, plus the translated all-weather optical-style time series; the pairing and the model weights are the differentiated assets. |
| Function / customer | market intelligence & research / enterprises |
| Novelty | 4/5 |
| General-assistant risk | 2/5 |
| Solo feasibility | 3/5 |
| Moat | Proprietary trained SAR-to-optical models and paired training data, plus domain credibility with defense and commodities buyers, though SAR providers or large geospatial AI labs could build similar models. |

**Could transfer to**
- Medical imaging: radiologists use cross-modality translation (e.g. MRI to CT-like views) to read scans when one modality is unavailable
- Industrial inspection: maintenance teams convert thermal or X-ray images into human-readable visual views of equipment faults
- Agriculture: crop insurers and agronomists get cloud-free crop monitoring from radar for field condition assessment
- Autonomous vehicles: perception teams translate radar or lidar returns into camera-like views for fog and night driving

Source: [https://axionorbital.space/](https://axionorbital.space/) · [YC profile](https://www.ycombinator.com/companies/axionorbital-space) · back to [[startup-matrix]]

## My notes

