---
tags: [case-synthesis]
generated: 2026-12-10
cases: 70
model: claude-sonnet-5-5
---
# Case synthesis

Generated from 70 cases. See also [[case-matrix]].

```markdown
---
tags: [ai-transfer, product-ideas, market-scan]
cases: 70
years: 2026 only
---

# AI case transfer scan: shapes, transfers, and what to skip

## Read this first (limits of the data)
- **All 70 cases are dated 2026.** I can't compute a real trend, so every "Rising?" entry below says "not measurable". Where I speculate about novelty, I say so.
- **The sample is skewed:** Healthcare 21, Finance 19, Tech 14, then Legal 5, Media 3, E-commerce 3, Other 2, and one each for HR, Government and Automotive. "Proven in X" mostly means "written up by a Finance, Healthcare or Tech team". These are probably public case studies, which are biased towards vendors and large companies.
- **"Missing in Y" is my judgement, not something the data shows.** The list has no cases from freight, trades, property management, insurance brokerage and similar SME verticals. That doesn't mean the products don't exist, so check each before building.
- The SME score is the column's own rating. Averages below are simple means.

---

## Recurring shapes
66 of the 70 cases fall into 14 shapes. Four singletons don't group: [[resilient-multi-agent-inventory-forecasting-at-retail-scale-c031bc]], [[deploying-ai-agents-in-high-risk-finance-and-legal-operations-43ed30]], [[unified-ai-platforms-for-surgical-intelligence-and-pharmaceutical-rd-b76c13]], [[ai-powered-clinical-decision-support-for-womens-reproductive-health-di-fb3b43]].

### 1. Messy documents → validated structured records with source traceability
- **Definition:** Long, scanned or mixed-format documents become typed fields, each traceable to a page, with high accuracy required.
- **Industries (7):** Healthcare 4, Finance 2, Legal 1. Avg SME 3.1.
- **Examples:** [[automating-mortgage-abstract-package-processing-5f6f20]], [[ai-powered-medical-document-processing-in-long-term-care-709c56]], [[private-legal-pii-anonymization-with-data-centric-nlp-2a3b9d]]
- **Rising?** Not measurable.

### 2. Multi-source records → reconciled entries plus an exceptions queue
- **Definition:** Mismatched records and supporting documents become reconciled, rule-compliant entries. Only uncertain items go to a human.
- **Industries (5):** Finance 4, Healthcare 1. Avg SME 3.2.
- **Examples:** [[agentic-ai-for-automated-accounting-workflows-at-scale-18cb0b]], [[scaling-isolated-financial-operations-agents-b3d217]], [[agentic-ai-for-healthcare-insurance-claims-processing-with-x12-harness-d511ae]]
- **Rising?** Not measurable.

### 3. Cited answers from a private or controlled document corpus
- **Definition:** A question over long documents gets a grounded answer or draft, with citations and scope or version correctness.
- **Industries (6):** Legal 2, Tech 2, Healthcare 1, Finance 1. Avg SME 2.8.
- **Examples:** [[grounded-ai-for-regulatory-inquiry-response-3a3ec3]], [[fine-tuning-retrieval-models-for-legal-research-8ae073]], [[multi-locale-rag-for-global-customer-support-9428a1]]
- **Rising?** Not measurable.

### 4. Natural-language questions over structured or financial data with verifiable numbers
- **Definition:** A plain-language question over tables or datasets gets a traceable figure or report.
- **Industries (5):** Finance 5, all of them. Avg SME 2.6.
- **Examples:** [[autonomous-ai-agents-for-corporate-treasury-operations-2f0ceb]], [[building-scout-a-natural-language-interface-for-venture-capital-sourci-6c68ce]], [[specialized-reinforcement-learning-for-financial-table-reasoning-agent-b02da3]]
- **Rising?** Not measurable. This is Finance-only in the data, so it is not evidence of transferability.

### 5. Customer support chat with policy guardrails and escalation
- **Definition:** Customer questions get resolved or escalated under scope and no-hallucination rules, often with a small cheap model.
- **Industries (5):** Finance 4, Tech 1. Avg SME 3.4.
- **Examples:** [[policy-constrained-bank-support-with-a-4b-model-2abed9]], [[reliable-multi-agent-assistance-for-a-developer-community-629b33]], [[building-and-scaling-an-ai-powered-virtual-banking-assistant-56ed0a]]
- **Rising?** Not measurable.

### 6. Safety-critical consumer health conversation
- **Definition:** Open-ended user messages get a safe reply or a mandatory escalation, where a missed emergency is unacceptable.
- **Industries (5):** Healthcare 5. Avg SME 2.2.
- **Examples:** [[building-guardrails-for-member-facing-healthcare-ai-e8cb1a]], [[engineering-a-clinically-grounded-ai-mental-health-coach-with-safety-f-19efc8]], [[scaling-an-ai-health-assistant-from-launch-to-production-at-scale-e80f43]]
- **Rising?** Not measurable.

### 7. Live phone call → verified structured record or booking
- **Definition:** An inbound or outbound call becomes a confirmed booking or intake record, with identity or consent checks and real-time latency.
- **Industries (3):** Healthcare 2, Legal 1. Avg SME 3.7. Small count, but the highest SME score of any shape.
- **Examples:** [[hipaa-compliant-ai-voice-scheduler-for-healthcare-appointment-manageme-369fdb]], [[conversational-ai-for-bankruptcy-intake-and-lead-qualification-4a7edc]], [[healthcare-voice-scheduling-agent-with-progressive-authentication-and-574602]]
- **Rising?** Not measurable.

### 8. Evidence-backed diagnosis or briefing for a human operator
- **Definition:** Raw alerts, tickets or records become a root-cause hypothesis or narrative with next steps, and a human decides.
- **Industries (6):** Tech 3, Finance 1, Healthcare 1, Other 1. Avg SME 2.8.
- **Examples:** [[agentic-ai-for-laboratory-instrument-support-a460f8]], [[generating-actionable-security-alert-narratives-56eaf5]], [[multi-agent-ai-assistant-for-loan-servicing-a0d86d]]
- **Rising?** Not measurable.

### 9. High-volume item → label, verdict or route (cheap, confident, can abstain)
- **Definition:** Short incoming items get a label from a fixed set, with confidence scores under latency and cost limits. Often replaces an LLM call with a trained classifier.
- **Industries (4):** Tech 2, HR 1, Other 1. Avg SME 3.0.
- **Examples:** [[replacing-llm-ticket-classification-with-a-decision-model-07ed9d]], [[replacing-llm-based-candidate-message-classification-614982]], [[trustworthy-ai-agents-for-high-stakes-decisions-c78e4a]]
- **Rising?** Not measurable.

### 10. Automated evaluation of AI or content output
- **Definition:** Judge models or simulations score outputs against rules and return pass/fail or diagnostics, replacing scarce human review.
- **Industries (3):** Media 1, E-commerce 1, Healthcare 1. Avg SME 2.7.
- **Examples:** [[multilingual-search-quality-evaluation-with-an-llm-as-a-judge-5957b6]], [[a-confidence-gated-cascade-for-synopsis-factuality-checking-7c6d86]], [[safe-deployment-of-clinical-conversational-ai-through-simulation-based-e44688]]
- **Rising?** Not measurable.

### 11. Brand-constrained creative generation with an automatic check
- **Definition:** A brief plus brand rules produces many on-brand assets, scored before sign-off.
- **Industries (3):** Tech 1, E-commerce 1, Automotive 1. Avg SME 3.7.
- **Examples:** [[brand-accurate-automotive-marketing-image-generation-and-evaluation-031df4]], [[scaling-personalized-video-advertising-with-generative-ai-1d6266]], [[building-production-ai-agents-for-editable-visual-design-3f7199]]
- **Rising?** Not measurable.

### 12. Drafting professional documents from records or conversations
- **Definition:** Conversations, templates or flagged gaps become drafts or reviews for an expert to sign off, where verification is costly.
- **Industries (5):** Healthcare 4, Government 1. Avg SME 3.2.
- **Examples:** [[building-ai-powered-clinical-documentation-and-agentic-systems-in-heal-b70953]], [[ai-powered-medical-content-review-and-generation-at-scale-8b965f]], [[targeted-training-for-generative-ai-in-pakistans-trial-courts-20ecd4]]
- **Rising?** Not measurable.

### 13. Plain-language request → chain of tool calls doing routine work
- **Definition:** A request becomes ordered API or tool actions under approvals, permissions and tenant isolation.
- **Industries (6):** Tech 3, Media 1, Finance 1, Legal 1. Avg SME 3.3.
- **Examples:** [[scaling-agentic-go-to-market-workflows-efcf32]], [[always-on-ai-teammates-for-company-workflows-fe93de]], [[natural-language-campaign-creation-for-the-spotify-ads-api-b82685]]
- **Rising?** Not measurable.

### 14. Ranking and retrieval tuning at platform scale
- **Definition:** Large candidate sets or histories are cut to a relevant shortlist under tight latency or storage budgets.
- **Industries (3):** Tech 2, Media 1. Avg SME 2.0.
- **Examples:** [[low-latency-llm-ranking-for-search-and-recommendations-8f4c81]], [[retrieval-based-long-history-context-for-ads-ranking-1854d6]], [[culture-aware-video-discovery-for-entertainment-marketing-1463e6]]
- **Rising?** Not measurable.

---

## Transfer candidates
Ordered roughly by how promising they look for a solo builder selling to SMEs.

### 1. Phone intake for appointment-based micro-businesses
- **Shape:** 7 (live call → booking or intake record).
- **Sources:** [[hipaa-compliant-ai-voice-scheduler-for-healthcare-appointment-manageme-369fdb]], [[healthcare-voice-scheduling-agent-with-progressive-authentication-and-574602]], [[conversational-ai-for-bankruptcy-intake-and-lead-qualification-4a7edc]]
- **Target and buyer:** Veterinary clinics, auto repair shops and HVAC/plumbing firms. Buyer is the owner or office manager. Booking, qualifying and job routing are written into the practice or job-management software.
- **Why missing:** The sources run on healthcare-specific and legal-specific integrations. Generic receptionist bots don't write into niche systems or apply vertical rules (urgency, job type, quote qualification).
- **Main risk:** Generic AI receptionists are probably already crowded, and I haven't checked them. Your edge would be vertical integration depth, and each niche system's API is a long tail of integration work. Real-time voice latency is hard.

### 2. Shipping and customs document packs → structured entries
- **Shape:** 1.
- **Sources:** [[automating-mortgage-abstract-package-processing-5f6f20]], [[ai-powered-medical-document-processing-in-long-term-care-709c56]], [[agentic-ai-for-healthcare-insurance-claims-processing-with-x12-harness-d511ae]]
- **Target and buyer:** Small freight forwarders and customs brokers (invoices, bills of lading, packing lists). Buyer is the operations manager, paying by volume.
- **Why missing:** The source cases show the pattern works for long bundles with mixed document types and page-level traceability. Small forwarders mostly still key this in by hand, and template OCR breaks on variable formats.
- **Main risk:** Invoice-capture tools exist. Differentiation is the bundle splitting, the classification by document type, and the field provenance. Per-entry accuracy must be high, because errors become fines.

### 3. Equipment fault diagnosis for independent service companies and dealers
- **Shape:** 8.
- **Sources:** [[agentic-ai-for-laboratory-instrument-support-a460f8]], [[grounding-industrial-ai-in-plant-control-and-verified-computation-3258a9]], [[generating-actionable-security-alert-narratives-56eaf5]]
- **Target and buyer:** Commercial kitchen, HVAC or agricultural machinery service firms. Buyer is the service manager.
- **Why missing:** The lab-instrument source cites loss of expert knowledge, which is the same problem as retiring senior technicians. Manuals are scattered across OEM PDFs and tribal knowledge.
- **Main risk:** Manual licensing and OEM data access. The confidence label matters, because a wrong diagnosis costs a truck roll. The lab case scores 3, and the plant-control case scores only 2.

### 4. Shared-inbox triage for independent insurance agencies
- **Shape:** 9 (cheap classifier with abstain), with a little of 1.
- **Sources:** [[replacing-llm-ticket-classification-with-a-decision-model-07ed9d]], [[replacing-llm-based-candidate-message-classification-614982]], [[trustworthy-ai-agents-for-high-stakes-decisions-c78e4a]]
- **Target and buyer:** Independent insurance agencies and small brokerages. Buyer is the agency principal.
- **Why missing:** Inboxes mix certificate requests, endorsements and claim notices, handled by hand. The sources show a trained small classifier can beat per-message LLM calls on cost and latency, with confidence scores to abstain.
- **Main risk:** Low message volume per agency means few labels, so start with an LLM and distil later. Agency management systems are the integration choke point. Platform vendors may bundle this.

### 5. Report drafting from site notes for inspectors, surveyors and independent adjusters
- **Shape:** 12.
- **Sources:** [[building-ai-powered-clinical-documentation-and-agentic-systems-in-heal-b70953]], [[targeted-training-for-generative-ai-in-pakistans-trial-courts-20ecd4]], [[productionizing-a-conversational-clinical-template-agent-7f5734]]
- **Target and buyer:** Home inspectors, building surveyors and independent claims adjusters, all solo or small-firm. The buyer is the practitioner.
- **Why missing:** The source cases turn conversations into structured, legally sensitive records with expert sign-off. Small practitioners still write reports at night from notes.
- **Main risk:** The sources are conversation-in, not photo-in, so extending to site photos is my extrapolation. Liability: reports are legal documents, so keep the human as final author. Several incumbents already exist in inspection software.

### 6. Tender and RFP response drafting for small engineering and construction firms
- **Shape:** 3.
- **Sources:** [[grounded-ai-for-regulatory-inquiry-response-3a3ec3]], [[fine-tuning-retrieval-models-for-legal-research-8ae073]], [[fine-tuning-embeddings-for-dells-internal-enterprise-search-9bab48]]
- **Target and buyer:** Firms with 10–200 staff that bid regularly. Buyer is the bid manager or director.
- **Why missing:** The regulatory-inquiry source is the same pattern: past documents become evidence-backed draft answers to new questions, with traceability. Mid-market bid tools are priced for bigger teams.
- **Main risk:** Each firm's archive is small and messy, so the ingestion work is the product. Existing RFP tools may already cover this. Answers must stay current, because stale claims in a bid are costly.

### 7. Local-only redaction for small litigation firms and public-records officers
- **Shape:** 1 (the on-premises variant).
- **Sources:** [[private-legal-pii-anonymization-with-data-centric-nlp-2a3b9d]], [[local-llm-extraction-for-kidney-cancer-research-databases-c077da]]
- **Target and buyer:** Small litigation boutiques and small public bodies with records-request or disclosure obligations.
- **Why missing:** Both sources show on-premises processing is a hard requirement in sensitive settings, which rules out many cloud tools.
- **Main risk:** Supporting on-premises installs is a heavy load for a solo founder. Public-sector procurement is slow and not really SME. Redaction recall must be near-perfect, and one miss is a breach.

### 8. Back-office matching for small property managers
- **Shape:** 2.
- **Sources:** [[automating-end-to-end-accounting-workflows-with-ai-agents-8850e0]], [[scaling-isolated-financial-operations-agents-b3d217]], [[agentic-ai-for-automated-accounting-workflows-at-scale-18cb0b]]
- **Target and buyer:** Property managers (20–500 units). Owner statements, vendor invoices against work orders, utility bill-back. Buyer is the operations or finance lead.
- **Why missing:** These shapes are proven in large finance operations, and the "flag only uncertain items" design fits a small team. Small managers still reconcile in spreadsheets.
- **Main risk:** Property-management platforms are the incumbent and may add this natively. Organisation-specific conventions mean setup per customer, which is hard to scale solo.

### 9. Product image variants with automatic reference checks, for small e-commerce brands
- **Shape:** 11.
- **Sources:** [[brand-accurate-automotive-marketing-image-generation-and-evaluation-031df4]], [[building-production-ai-agents-for-editable-visual-design-3f7199]], [[scaling-personalized-video-advertising-with-generative-ai-1d6266]]
- **Target and buyer:** Small catalog sellers who need many consistent images. Buyer is the founder or marketer.
- **Why missing:** The automotive source adds an automatic score against reference parts and style rules, which most generators don't offer.
- **Main risk:** This is the most crowded area here, and foundation-model vendors keep absorbing features. Willingness to pay is low and churn is high. Treat it as a weak candidate.

### 10. Weak, n=1: demand-to-action directives for multi-site food and retail SMEs
- **Shape:** Singleton, [[resilient-multi-agent-inventory-forecasting-at-retail-scale-c031bc]].
- **Target and buyer:** Small chains of bakeries, cafes or garden centres. Buyer is the owner.
- **Why missing:** The idea is forecasts plus live context (weather, events) turned into specific, validated adjustment directives for local managers.
- **Main risk:** A single source at retail scale, and restaurant forecasting tools already exist. It suits your forecasting background but has the thinnest evidence of the ten.

---

## Emerging shapes
The data cannot show this, because every case is from 2026. These are my own guesses about what looks newer, not data-backed trends. Treat them as hypotheses.
- **Governance of agent fleets:** [[governing-a-production-fleet-of-legal-operations-agents-7119d3]], [[always-on-ai-teammates-for-company-workflows-fe93de]]. Versioning, review and staged permissions for agents.
- **Pre-release testing with simulated users and LLM judges:** [[safe-deployment-of-clinical-conversational-ai-through-simulation-based-e44688]], [[multilingual-search-quality-evaluation-with-an-llm-as-a-judge-5957b6]].
- **Replacing LLM calls with small or distilled models:** [[replacing-llm-ticket-classification-with-a-decision-model-07ed9d]], [[policy-constrained-bank-support-with-a-4b-model-2abed9]]. Cost pressure is the driver.

To verify, pull the same scan for 2023–2025 and compare shape counts.

---

## What to ignore
- **Shape 14, ranking and retrieval at platform scale** (avg SME 2.0): [[retrieval-based-long-history-context-for-ads-ranking-1854d6]] (SME 1), [[low-latency-llm-ranking-for-search-and-recommendations-8f4c81]], [[culture-aware-video-discovery-for-entertainment-marketing-1463e6]]. They need huge traffic and behavioural data that SMEs don't have.
- **Shape 6, safety-critical consumer health chat** (avg SME 2.2): [[engineering-a-clinically-grounded-ai-mental-health-coach-with-safety-f-19efc8]], [[building-guardrails-for-member-facing-healthcare-ai-e8cb1a]]. Liability and the "zero missed emergencies" standard make it a poor fit for a solo founder, and buyers are large health systems.
- **Clinical decision support and surgical platforms:** [[ai-powered-clinical-decision-support-for-womens-reproductive-health-di-fb3b43]], [[unified-ai-platforms-for-surgical-intelligence-and-pharmaceutical-rd-b76c13]]. Regulated, multi-vendor, and require device and clinical teams.
- **Multi-tenant platform engineering:** [[scaling-multi-tenant-pharmacovigilance-inference-with-prompt-caching-bf0fa1]], [[multi-tenant-ai-agent-architecture-for-clinical-policy-digitization-54c53f]], [[multi-agent-open-finance-onboarding-on-amazon-bedrock-e4c91a]]. The problem is serving many customers, and you won't have that on day one.
- **Large-scale document review and compliance operations:** [[recursive-agent-orchestration-for-large-scale-ma-diligence-247196]], [[graphrag-assistant-for-pharmaceutical-manufacturing-documentation-c926f9]], [[deploying-ai-agents-in-high-risk-finance-and-legal-operations-43ed30]]. Buyers are big firms with regulatory teams.
- **Bank-integrated assistants:** [[building-and-scaling-an-ai-powered-virtual-banking-assistant-56ed0a]], [[risk-management-and-production-deployment-practices-for-generative-ai-e7081e]]. They need deep core-banking integration and a compliance function.
- **Finance-only data-access shapes:** [[ai-native-investment-research-with-governed-per-query-data-purchasing-09c2de]], [[multi-agent-retrieval-for-trusted-financial-data-1c0caf]]. They depend on proprietary data estates, and the data shows nothing outside Finance.
- **Security and industrial-control cases:** [[ai-assisted-defense-against-an-autonomous-credential-harvesting-campai-923b8e]], [[grounding-industrial-ai-in-plant-control-and-verified-computation-3258a9]], [[governed-multi-model-agents-for-mission-critical-it-operations-4bc9f0]]. They need access to customer logs or control systems, which a new vendor won't get easily, and SME scores are 2–3.
- **Front-end engineering:** [[reliable-mobile-ai-chat-through-event-driven-state-and-stable-renderin-3d8256]]. It is useful craft, not a product.
```
