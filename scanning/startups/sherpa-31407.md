---
name: Sherpa
batch: Spring 2026
year: 2026
status: Active
team_size: 2
website: https://www.withsherpa.ai/
yc_url: https://www.ycombinator.com/companies/sherpa
pattern_family: autonomous agent doing a job
technologies:
- LLM
function: marketing
customer: small & mid businesses
data_source: existing business data
novelty: 2
assistant_risk: 4
solo_feasibility: 4
transfer_targets:
- 'E-commerce storefronts: merchants have an agent manage product pages, merchandising and price tests under approval rules'
- 'Documentation sites: developer-relations teams have an agent keep docs current with product releases and measure search and feedback signals'
- 'Email and lifecycle marketing: growth teams run campaigns and A/B tests through an agent with brand and compliance guardrails'
- 'Internal wikis and intranets: operations teams have an agent maintain content with permissions and audit trails'
tags:
- startup
- startup/autonomous-agent-doing-a-job
---
# Sherpa

> Marketing websites agents can run

**Interaction pattern:** A marketer tells their own AI assistant what to change on their website, and the assistant builds, publishes, tests and improves pages through a controlled set of tools, with approval limits like a content management system.

**Technology mix:** An LLM agent calls a large tool API (MCP-style) over a code-based site, with analytics and A/B testing feedback loops; the hard part is the guardrailed tooling, site migration and reliable code generation, not the models.

| | |
|---|---|
| Pattern family | autonomous agent doing a job |
| Technologies | LLM |
| Data | existing business data: Site code, content, analytics and A/B test results per customer, which could build up a record of which page changes improve conversion. |
| Function / customer | marketing / small & mid businesses |
| Novelty | 2/5 |
| General-assistant risk | 4/5 |
| Solo feasibility | 4/5 |
| Moat | Little beyond integration depth, migration tooling and any accumulated cross-customer experiment data; the major CMS vendors and AI assistants could add agent tool access. |

**Could transfer to**
- E-commerce storefronts: merchants have an agent manage product pages, merchandising and price tests under approval rules
- Documentation sites: developer-relations teams have an agent keep docs current with product releases and measure search and feedback signals
- Email and lifecycle marketing: growth teams run campaigns and A/B tests through an agent with brand and compliance guardrails
- Internal wikis and intranets: operations teams have an agent maintain content with permissions and audit trails

Source: [https://www.withsherpa.ai/](https://www.withsherpa.ai/) · [YC profile](https://www.ycombinator.com/companies/sherpa) · back to [[startup-matrix]]

## My notes

