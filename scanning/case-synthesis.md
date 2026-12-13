---
tags: [case-synthesis]
generated: 2026-12-10
cases: 70
model: claude-sonnet-5-5
---
# Case synthesis

Generated from 70 cases. See also [[case-matrix]].

## Recurring shapes

**Caveat on "rising":** all 70 cases are dated 2026, so the data contains no trend signal. Every "Rising" line below says "not measurable". The set also skews towards big-company write-ups. Finance (19) and Healthcare (21) make up 40 of 70 cases, Tech has 14, and every other industry has 5 or fewer. Counts of where a shape is "proven" therefore partly reflect who writes case studies, and an industry's absence is weak evidence that the shape wouldn't work there.

### 1. Document bundle → structured fields with source traceability
- **Definition:** Long, messy, scanned or free-text documents become validated structured records, often with per-field page references, sometimes with a rule that data stays on-premises.
- **Proven in:** Healthcare 4, Finance 2, Legal 1 (7 cases).
- **Examples:** [[automating-mortgage-abstract-package-processing-5f6f20]], [[ai-powered-medical-document-processing-in-long-term-care-709c56]], [[private-legal-pii-anonymization-with-data-centric-nlp-2a3b9d]]
- **Rising:** not measurable. Two cases explicitly require local or on-prem processing, which is a recurring constraint.

### 2. Cited Q&A / retrieval over a controlled corpus
- **Definition:** A question over a document archive produces ranked passages or a draft answer, each traceable to sources and respecting jurisdiction or version scope.
- **Proven in:** Finance 1, Legal 1, Healthcare 1, Tech 1, Media 1 (5 cases).
- **Examples:** [[grounded-ai-for-regulatory-inquiry-response-3a3ec3]], [[fine-tuning-embeddings-for-dells-internal-enterprise-search-9bab48]], [[graphrag-assistant-for-pharmaceutical-manufacturing-documentation-c926f9]]
- **Rising:** not measurable.

### 3. Customer-facing support chat with guardrails and escalation
- **Definition:** A user's free-form question gets a scoped, policy-compliant answer or action, or a handoff to a human, under hallucination and safety limits.
- **Proven in:** Finance 4, Healthcare 3, Tech 2 (9 cases).
- **Examples:** [[building-and-scaling-an-ai-powered-virtual-banking-assistant-56ed0a]], [[policy-constrained-bank-support-with-a-4b-model-2abed9]], [[multi-locale-rag-for-global-customer-support-9428a1]]
- **Rising:** not measurable. This is the densest shape, so expect the most competition.

### 4. Spoken conversation → structured record or booking
- **Definition:** A live phone call or recorded conversation becomes a verified structured record, appointment or routing decision.
- **Proven in:** Healthcare 3, Legal 1 (4 cases; below the usual cluster size).
- **Examples:** [[conversational-ai-for-bankruptcy-intake-and-lead-qualification-4a7edc]], [[hipaa-compliant-ai-voice-scheduler-for-healthcare-appointment-manageme-369fdb]], [[healthcare-voice-scheduling-agent-with-progressive-authentication-and-574602]]
- **Rising:** not measurable.

### 5. Fragmented signals → diagnosis or briefing for a human
- **Definition:** Scattered records, logs, alarms or manuals are assembled into a short explanation and suggested next steps that a human approves.
- **Proven in:** Tech 3, Finance 1, Healthcare 1, Other 1 (6 cases).
- **Examples:** [[agentic-ai-for-laboratory-instrument-support-a460f8]], [[generating-actionable-security-alert-narratives-56eaf5]], [[multi-agent-ai-assistant-for-loan-servicing-a0d86d]]
- **Rising:** not measurable. Also in this shape: [[governed-multi-model-agents-for-mission-critical-it-operations-4bc9f0]], [[grounding-industrial-ai-in-plant-control-and-verified-computation-3258a9]], [[ai-assisted-defense-against-an-autonomous-credential-harvesting-campai-923b8e]].

### 6. Accounting, reconciliation and claims transaction agents
- **Definition:** Multi-source records and documents become matched, reconciled or filed transactions, with only uncertain items sent to a human.
- **Proven in:** Finance 4, Healthcare 1 (5 cases).
- **Examples:** [[agentic-ai-for-automated-accounting-workflows-at-scale-18cb0b]], [[automating-end-to-end-accounting-workflows-with-ai-agents-8850e0]], [[agentic-ai-for-healthcare-insurance-claims-processing-with-x12-harness-d511ae]]
- **Rising:** not measurable. Also: [[scaling-isolated-financial-operations-agents-b3d217]], [[building-long-horizon-autonomous-agents-for-complex-accounting-work-98dec0]].

### 7. Tool-using workflow agents and governed agent fleets
- **Definition:** Plain-language requests become chains of tool or API calls, run by persistent agents under staged permissions, tenant isolation and approval.
- **Proven in:** Tech 3, Media 1, Legal 1 (5 cases).
- **Examples:** [[natural-language-campaign-creation-for-the-spotify-ads-api-b82685]], [[scaling-agentic-go-to-market-workflows-efcf32]], [[always-on-ai-teammates-for-company-workflows-fe93de]]
- **Rising:** not measurable. Also: [[production-agentic-customer-engagement-on-amazon-bedrock-c35b8a]], [[governing-a-production-fleet-of-legal-operations-agents-7119d3]].

### 8. Natural-language analytics over private structured data
- **Definition:** Plain-language questions over financial or entity data produce cited, numerically verified answers, reports or alerts.
- **Proven in:** Finance 6 (all of them).
- **Examples:** [[autonomous-ai-agents-for-corporate-treasury-operations-2f0ceb]], [[building-scout-a-natural-language-interface-for-venture-capital-sourci-6c68ce]], [[multi-agent-retrieval-for-trusted-financial-data-1c0caf]]
- **Rising:** not measurable. Also: [[building-a-company-wide-productivity-agent-on-deep-agents-b1e41e]], [[specialized-reinforcement-learning-for-financial-table-reasoning-agent-b02da3]], [[ai-native-investment-research-with-governed-per-query-data-purchasing-09c2de]]. Single-industry, so transfer is unproven.

### 9. Rule- or brand-constrained drafting with expert verification
- **Definition:** A brief becomes drafted content (images, ads, layouts, templates, rulings, reviews) checked against brand or regulatory rules before human sign-off.
- **Proven in:** Healthcare 3, Tech 1, E-commerce 1, Automotive 1, Government 1 (7 cases).
- **Examples:** [[brand-accurate-automotive-marketing-image-generation-and-evaluation-031df4]], [[scaling-personalized-video-advertising-with-generative-ai-1d6266]], [[ai-powered-medical-content-review-and-generation-at-scale-8b965f]]
- **Rising:** not measurable. Also: [[building-production-ai-agents-for-editable-visual-design-3f7199]], [[productionizing-a-conversational-clinical-template-agent-7f5734]], [[building-production-ai-chatbot-for-compliance-intelligence-in-life-sci-f943a8]], [[targeted-training-for-generative-ai-in-pakistans-trial-courts-20ecd4]].

### 10. High-volume short-text classification and routing
- **Definition:** Short incoming messages get a label or verdict under tight cost and latency limits, usually replacing an LLM call with a cheaper model.
- **Proven in:** Tech 2, HR 1 (3 cases).
- **Examples:** [[replacing-llm-ticket-classification-with-a-decision-model-07ed9d]], [[replacing-llm-based-candidate-message-classification-614982]], [[operating-internal-ai-agents-and-email-security-detection-in-productio-d509eb]]
- **Rising:** not measurable.

### 11. High-stakes review and decision with abstain/escalate
- **Definition:** Cases and written policies yield auditable recommendations with reasons, and the system abstains when unsure.
- **Proven in:** Finance 1, Legal 1, Healthcare 1, Other 1 (4 cases).
- **Examples:** [[trustworthy-ai-agents-for-high-stakes-decisions-c78e4a]], [[deploying-ai-agents-in-high-risk-finance-and-legal-operations-43ed30]], [[recursive-agent-orchestration-for-large-scale-ma-diligence-247196]]
- **Rising:** not measurable. Also: [[ai-powered-clinical-decision-support-for-womens-reproductive-health-di-fb3b43]].

### 12. Automated judge / QA of AI or content output
- **Definition:** An LLM or cascade scores outputs or content (factuality, search relevance, safety) where human review capacity is the bottleneck.
- **Proven in:** Media 1, E-commerce 1, Healthcare 1 (3 cases).
- **Examples:** [[a-confidence-gated-cascade-for-synopsis-factuality-checking-7c6d86]], [[multilingual-search-quality-evaluation-with-an-llm-as-a-judge-5957b6]], [[safe-deployment-of-clinical-conversational-ai-through-simulation-based-e44688]]
- **Rising:** not measurable.

### 13. Ranking and recommendation under latency budgets
- **Definition:** Candidate sets or long histories are reordered or pruned per request within tight latency and storage limits.
- **Proven in:** Tech 2 (2 cases).
- **Examples:** [[retrieval-based-long-history-context-for-ads-ranking-1854d6]], [[low-latency-llm-ranking-for-search-and-recommendations-8f4c81]]
- **Rising:** not measurable.

### Unclustered
These cases don't form a shape: [[resilient-multi-agent-inventory-forecasting-at-retail-scale-c031bc]] (forecast to action directives, 1 case), [[unified-ai-platforms-for-surgical-intelligence-and-pharmaceutical-rd-b76c13]], [[reliable-mobile-ai-chat-through-event-driven-state-and-stable-renderin-3d8256]], [[transitioning-from-traditional-tech-company-to-ai-native-digital-healt-b3593e]].

## Transfer candidates

The target industries, buyers and "why missing" claims below are my hypotheses and are not drawn from the cases. Validate each with a handful of buyer calls before building.

### 1. Document bundles → structured fields for freight forwarders and customs brokers
- **Shape:** 1 (document bundle → structured fields).
- **Source cases:** [[automating-mortgage-abstract-package-processing-5f6f20]] (SME score 4), [[ai-powered-medical-document-processing-in-long-term-care-709c56]] (4), [[automating-end-to-end-accounting-workflows-with-ai-agents-8850e0]] (adjacent).
- **Target and buyer:** Small freight forwarders and customs brokers. The input is invoices, packing lists and bills of lading arriving as mixed PDFs and scans, and the output is a standardized shipment or declaration record. The buyer is the operations manager.
- **Why it's missing:** Existing OCR tools are template-based and break on variable supplier formats, and the work is repetitive but too low-margin for custom projects. Document-boundary detection plus per-field page citations is the part the sources prove.
- **Main risk:** Field-level accuracy has a direct cost, since a wrong HS code or weight means a fine. You also have to integrate with whatever TMS or customs software the customer runs. Check that this niche really lacks cheap solutions before committing.

### 2. On-prem PII redaction for DSARs and interview transcripts
- **Shape:** 1 (on-prem variant).
- **Source cases:** [[private-legal-pii-anonymization-with-data-centric-nlp-2a3b9d]] (4), [[local-llm-extraction-for-kidney-cancer-research-databases-c077da]] (3).
- **Target and buyer:** Small law firms, HR consultancies and market-research agencies that must redact data-subject access request (DSAR) bundles or participant transcripts. The buyer is the partner or data protection lead.
- **Why it's missing:** Cloud tools are ruled out by confidentiality, and generic redactors are too blunt. Both source cases show that keeping data on customer hardware is feasible with small local models.
- **Main risk:** Recall must be near-perfect, and one missed name is a breach. Selling a "tool that might miss things" requires a human-review UX, and installation support is costly for a solo founder.

### 3. Multi-channel marketplace payout reconciliation
- **Shape:** 6 (accounting and reconciliation agents).
- **Source cases:** [[agentic-ai-for-automated-accounting-workflows-at-scale-18cb0b]] (4), [[scaling-isolated-financial-operations-agents-b3d217]] (3), [[automating-end-to-end-accounting-workflows-with-ai-agents-8850e0]] (3).
- **Target and buyer:** Bookkeepers serving multi-channel e-commerce sellers (marketplace payouts, payment processors, bank feeds). They want to flag only uncertain matches.
- **Why it's missing:** Payout and fee formats vary by platform and change often. The source value is configuring matching processes for variable-format files and escalating only uncertain items.
- **Main risk:** Accounting-software plug-ins already cover the common cases. Bookkeepers resist per-client pricing, and sellers with small volumes won't pay much. The sources are big-company deployments, so check that the flow works on small volumes.

### 4. Voice intake for vets and home-service trades
- **Shape:** 4 (spoken conversation → record).
- **Source cases:** [[hipaa-compliant-ai-voice-scheduler-for-healthcare-appointment-manageme-369fdb]] (4), [[conversational-ai-for-bankruptcy-intake-and-lead-qualification-4a7edc]] (4), [[healthcare-voice-scheduling-agent-with-progressive-authentication-and-574602]] (3).
- **Target and buyer:** Veterinary clinics and trades (HVAC, plumbing, electrical) that miss calls. The output is a booked job or qualified lead with structured details such as address, urgency and fault.
- **Why it's missing:** Healthcare scheduling is proven, but the verticals beyond human healthcare need their own calendars and triage rules. The bankruptcy case shows intake that converts a conversation into rule-based routing.
- **Main risk:** Many vertical voice-agent startups already exist, so I'd expect this to be crowded. Telephony latency, integrations with a vertical's scheduling tool, and emergency escalation are real engineering costs.

### 5. Fault diagnosis from tickets and manuals for equipment service firms
- **Shape:** 5 (fragmented signals → diagnosis).
- **Source cases:** [[agentic-ai-for-laboratory-instrument-support-a460f8]] (3), [[grounding-industrial-ai-in-plant-control-and-verified-computation-3258a9]] (2), [[generating-actionable-security-alert-narratives-56eaf5]] (4).
- **Target and buyer:** Service managers at commercial refrigeration, kitchen equipment, printer or small-instrument service dealers. The input is a fault ticket plus manuals and past tickets, and the output is a ranked diagnosis, steps and a confidence label.
- **Why it's missing:** The lab-instrument case frames the driver as loss of expert knowledge, and the same problem exists in ageing technician workforces. Manuals and ticket history are already text.
- **Main risk:** Manuals may be proprietary or paywalled by OEMs, and each equipment family needs its own setup. The lab case scores only 3 and its buyer is a large organisation, so SME willingness to pay is unproven.

### 6. Tender and supplier-questionnaire response drafting
- **Shape:** 2 (cited retrieval) with drafting.
- **Source cases:** [[grounded-ai-for-regulatory-inquiry-response-3a3ec3]] (4), [[fine-tuning-embeddings-for-dells-internal-enterprise-search-9bab48]] (3).
- **Target and buyer:** Small contractors and food or manufacturing suppliers that answer public tenders or customer audit questionnaires from past submissions.
- **Why it's missing:** Security-questionnaire tools exist for software vendors, but non-software SMEs have archives of past answers in Word and PDF and no tooling. The regulatory case shows that evidence-backed drafts that trace each answer to sources are accepted.
- **Main risk:** The archive per customer is small, so there is little to learn from. Tender formats vary widely, and a wrong answer can disqualify a bid.

### 7. Forecast → stock-adjustment directives for small multi-site operators
- **Shape:** Unclustered (forecast to action directives).
- **Source cases:** [[resilient-multi-agent-inventory-forecasting-at-retail-scale-c031bc]] (3). This is the only supporting case, so the transfer rests on one example.
- **Target and buyer:** Independent restaurants, bakeries and small multi-location retailers. The output is a nightly "order or prep X" directive that combines the forecast with external context such as weather or local events, with a manager reviewing.
- **Why it's missing:** POS systems give reports, not specific directives, and small operators lack analysts. Your physics and ML background fits the forecasting side.
- **Main risk:** POS vendors (Toast, Square and similar) can build this natively. Data quality and waste-cost savings must be shown on real data, and the source is a retail-scale system.

### 8. Brand-checked product imagery for small catalog sellers
- **Shape:** 9 (rule-constrained drafting) with the automated check.
- **Source cases:** [[brand-accurate-automotive-marketing-image-generation-and-evaluation-031df4]] (3), [[scaling-personalized-video-advertising-with-generative-ai-1d6266]] (4), [[building-production-ai-agents-for-editable-visual-design-3f7199]] (4).
- **Target and buyer:** Small sellers of parts, furniture or fashion who need many on-brand variants. The differentiator would be scoring generated images against reference photos and style rules before the owner signs off.
- **Why it's missing:** Image generators exist, but detail accuracy against the real product is the gap. The automotive case scores outputs against reference parts, which is the proven piece.
- **Main risk:** This is a very crowded generative-image market. If the accuracy check isn't clearly better than eyeballing, there's no moat.

### 9. Plain-language ad management for small agencies
- **Shape:** 7 (tool-using workflow agents).
- **Source cases:** [[natural-language-campaign-creation-for-the-spotify-ads-api-b82685]] (3), [[scaling-agentic-go-to-market-workflows-efcf32]] (4), [[production-agentic-customer-engagement-on-amazon-bedrock-c35b8a]] (3).
- **Target and buyer:** Small agencies and in-house marketers managing campaigns on several ad platforms with complex APIs. The agent chains dependent calls and requires approval for anything that spends money.
- **Why it's missing:** Platform interfaces are complex, and the Spotify case shows the need for ordered calls and approval gates.
- **Main risk:** Ad platforms are building their own assistants. You depend on API access and terms, and mistakes cost real money, so liability and trust are high.

## Emerging shapes

The dataset cannot show emergence. Every case is dated 2026, so no shape is "mostly in the latest year and rare before". Any claim of a rising shape from this data would be invented.

The shapes below are only newer in character, which is my inference and not a measured trend:
- **Governed agent fleets and persistent teammates** (shape 7, plus [[deploying-ai-agents-in-high-risk-finance-and-legal-operations-43ed30]]). Many cases here emphasise staged permissions, versioning and approval.
- **Simulation-based safety testing of conversational agents** (shape 12, e.g. [[safe-deployment-of-clinical-conversational-ai-through-simulation-based-e44688]]). It has only 3 cases, one of them on safety simulation.
- **Spend-capped or per-query-paid agents** ([[ai-native-investment-research-with-governed-per-query-data-purchasing-09c2de]]). This is a single case and not yet a shape.

To test emergence, you would need cases from earlier years.

## What to ignore

- **Ranking and recommendation under latency (shape 13):** [[retrieval-based-long-history-context-for-ads-ranking-1854d6]] (SME score 1) and [[low-latency-llm-ranking-for-search-and-recommendations-8f4c81]] (2) depend on huge behaviour logs and throughput engineering that SMEs don't have.
- **Perception platforms:** [[unified-ai-platforms-for-surgical-intelligence-and-pharmaceutical-rd-b76c13]] (1) needs multi-vendor device streams and regulatory clearance.
- **Regulated clinical and mental-health decision tools:** [[ai-powered-clinical-decision-support-for-womens-reproductive-health-di-fb3b43]], [[engineering-a-clinically-grounded-ai-mental-health-coach-with-safety-f-19efc8]] and [[building-guardrails-for-member-facing-healthcare-ai-e8cb1a]] carry liability and regulatory burden out of proportion to a solo founder's capacity, and "zero tolerance for missed emergencies" is not a solo-founder standard.
- **Large-corpus and multi-tenant enterprise platforms:** [[recursive-agent-orchestration-for-large-scale-ma-diligence-247196]], [[fine-tuning-retrieval-models-for-legal-research-8ae073]], [[multi-tenant-ai-agent-architecture-for-clinical-policy-digitization-54c53f]] and [[multi-agent-open-finance-onboarding-on-amazon-bedrock-e4c91a]] rely on per-customer isolation and large corpora or enterprise buyers.
- **Finance data-trust stacks (shape 8):** [[multi-agent-retrieval-for-trusted-financial-data-1c0caf]] and [[specialized-reinforcement-learning-for-financial-table-reasoning-agent-b02da3]] need many internally owned, verified datasets and are single-industry.
- **Plant and IT operations:** [[grounding-industrial-ai-in-plant-control-and-verified-computation-3258a9]] and [[governed-multi-model-agents-for-mission-critical-it-operations-4bc9f0]] need deep OT/IT integration and authorisation work.
- **Generic customer-support chat (shape 3):** it is the densest shape, and the finance and health versions are big-company deployments. Without a niche and a differentiator, you compete with horizontal vendors.
- **Engineering and organisational write-ups:** [[reliable-mobile-ai-chat-through-event-driven-state-and-stable-renderin-3d8256]] and [[transitioning-from-traditional-tech-company-to-ai-native-digital-healt-b3593e]] are not products.
