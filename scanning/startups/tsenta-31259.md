---
name: Tsenta
batch: Summer 2026
year: 2026
status: Active
team_size: 2
website: https://tsenta.com
yc_url: https://www.ycombinator.com/companies/tsenta
pattern_family: autonomous agent doing a job
technologies:
- LLM
- computer vision
- recommender / ranking
function: personal productivity & lifestyle
customer: consumers
data_source: user conversation only
novelty: 2
assistant_risk: 3
solo_feasibility: 4
transfer_targets:
- 'Grant and funding applications: nonprofits and founders auto-find and submit matching grant forms'
- 'Public tender and procurement bids: small suppliers auto-discover and complete repetitive bid paperwork'
- 'Rental housing search: renters auto-apply to matching listings with standard applications'
- 'University and scholarship admissions: students auto-fill many applications from one profile'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Tsenta

> AI career agent that finds matching jobs & applies on your behalf

**Interaction pattern:** A job seeker uploads their profile once and an AI finds matching openings and fills in and submits applications for them across many employer sites, while they review progress and offers.

**Technology mix:** An LLM parses the profile and job postings and fills free-text answers, ranking models match jobs, and a browser-automation layer that handles heterogeneous application forms and bot defences is the hard part (the computer vision use is inferred and not stated).

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM, computer vision, recommender / ranking |
| Data | user conversation only: Candidate profiles, resumes and preferences plus a large log of applications submitted and their outcomes (responses, interviews, offers) across employers, which could train matching and form-filling. |
| Function / customer | personal productivity & lifestyle / consumers |
| Novelty | 2/5 |
| General-assistant risk | 3/5 |
| Solo feasibility | 4/5 |
| Moat | Weak technical moat; defensibility would come from accumulated application-outcome data, reliability of form automation across many employer systems, and consumer distribution, while applicant tracking systems and job boards can block automation. |

**Could transfer to**
- Grant and funding applications: nonprofits and founders auto-find and submit matching grant forms
- Public tender and procurement bids: small suppliers auto-discover and complete repetitive bid paperwork
- Rental housing search: renters auto-apply to matching listings with standard applications
- University and scholarship admissions: students auto-fill many applications from one profile

Source: [https://tsenta.com](https://tsenta.com) · [YC profile](https://www.ycombinator.com/companies/tsenta) · back to [[startup-matrix]]

## My notes

