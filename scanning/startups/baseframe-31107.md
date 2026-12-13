---
name: BaseFrame
batch: Winter 2026
year: 2026
status: Active
team_size: 2
website: https://baseframe.co
yc_url: https://www.ycombinator.com/companies/baseframe
pattern_family: data capture to insight
technologies:
- LLM
- time-series ML
function: back office & operations
customer: enterprises
data_source: sensors the user already owns (phone, camera, mic, wearable)
novelty: 3
assistant_risk: 3
solo_feasibility: 3
transfer_targets:
- 'Software engineering: developers get repetitive-task detection from shell, git and ticket history to generate scripts and CI automations'
- 'Finance and accounting: controllers find recurring close and reconciliation steps in spreadsheets and email to automate'
- 'Customer support: team leads mine ticket and macro history to find answers that can be auto-resolved'
- 'Personal productivity: individuals get suggestions for routines to automate from their own calendar and file history'
tags:
- startup
- startup/data-capture-to-insight
---
# BaseFrame

> Detect what AI can automate for your team

**Interaction pattern:** A desktop app quietly reads the history of a person's emails, documents, chats, calendar, browsing and files on their own computer, then shows a ranked list of tasks that could be automated, which the user can send to an automation tool or share with colleagues.

**Technology mix:** Local language models read and cluster the user's historic work traces to spot repetitive workflows and rank them by value; the hard parts are reliable connectors to many apps and judging which patterns are really automatable on-device.

| | |
|---|---|
| Pattern family | data capture to insight |
| Technologies | LLM, time-series ML |
| Data | sensors the user already owns (phone, camera, mic, wearable): A per-employee map of how work actually gets done across email, docs, Slack, calendar, browser and files, plus a ranked inventory of automation opportunities that most companies lack. |
| Function / customer | back office & operations / enterprises |
| Novelty | 3/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 3/5 |
| Moat | On-device data access across many apps with privacy-preserving local inference, and an accumulated library of work patterns mapped to automations; otherwise replicable by OS or assistant vendors with desktop agents. |

**Could transfer to**
- Software engineering: developers get repetitive-task detection from shell, git and ticket history to generate scripts and CI automations
- Finance and accounting: controllers find recurring close and reconciliation steps in spreadsheets and email to automate
- Customer support: team leads mine ticket and macro history to find answers that can be auto-resolved
- Personal productivity: individuals get suggestions for routines to automate from their own calendar and file history

Source: [https://baseframe.co](https://baseframe.co) · [YC profile](https://www.ycombinator.com/companies/baseframe) · back to [[startup-matrix]]

## My notes

