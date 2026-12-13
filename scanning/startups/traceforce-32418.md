---
name: Traceforce
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://www.traceforce.ai
yc_url: https://www.ycombinator.com/companies/traceforce
pattern_family: sensing & monitoring
technologies:
- LLM
- sensors / IoT / wearables
function: legal & compliance
customer: enterprises
data_source: existing business data
novelty: 3
assistant_risk: 1
solo_feasibility: 2
transfer_targets:
- 'Healthcare IT: compliance teams monitor clinicians'' use of AI tools for PHI leakage'
- 'Financial services: risk officers detect traders or analysts pasting confidential data into AI apps'
- 'Law firms: IT leads enforce client confidentiality across AI tool usage'
- 'Software engineering: platform teams monitor coding agents for secret exposure and unsafe shell commands'
tags:
- startup
- startup/sensing-and-monitoring
---
# Traceforce

> CrowdStrike for AI Agents

**Interaction pattern:** A security team sees which AI apps and agents are being used on company devices, gets alerted to risky or unsafe actions, and can block them before a breach happens.

**Technology mix:** Endpoint-level telemetry capturing AI app and agent activity is combined with LLM or rule-based classification of risky prompts and actions; the hard part is deep endpoint instrumentation and low-latency, low-false-positive blocking, not the models.

| | |
|---|---|
| Pattern family | sensing & monitoring |
| Technologies | LLM, sensors / IoT / wearables |
| Data | existing business data: Device-level logs of AI app usage, agent actions, prompts, tool calls and data flows across a company's fleet, which build a behavioural baseline of AI usage that general security vendors lack. |
| Function / customer | legal & compliance / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 1/5 |
| Solo feasibility | 2/5 |
| Moat | Endpoint agent deployment with enterprise trust and integrations, plus accumulated telemetry on AI agent behaviour and threat patterns; incumbents like CrowdStrike could however move into this space. |

**Could transfer to**
- Healthcare IT: compliance teams monitor clinicians' use of AI tools for PHI leakage
- Financial services: risk officers detect traders or analysts pasting confidential data into AI apps
- Law firms: IT leads enforce client confidentiality across AI tool usage
- Software engineering: platform teams monitor coding agents for secret exposure and unsafe shell commands

Source: [https://www.traceforce.ai](https://www.traceforce.ai) · [YC profile](https://www.ycombinator.com/companies/traceforce) · back to [[startup-matrix]]

## My notes

