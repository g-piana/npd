---
tags: [startup-synthesis]
generated: 2026-12-13
items: 317
model: claude-sonnet-5-5
---
# Startup synthesis

Generated from 317 items. See also [[startup-matrix]].

## Recurring patterns

**1. Queue-working paperwork agent**
- Definition: an agent takes a case from a queue, fills in forms, submits to a payer, regulator or portal, chases status, and hands exceptions to a human.
- Appears in: insurance prior-auth, claims and billing, licences, customs, public-records requests, KYC and loan files.
- Examples: [[claimglide-31025]], [[tago-health-formerly-bentolabs-ai-31423]], [[payna-31066]], [[tarifflo-inc-32319]], [[govguard-31381]]
- Tech: LLM, computer vision (CV) or screen-driving over portals, and a knowledge graph of rules. The moat is integrations and payer/regulator rules, not the model.

**2. Voice agent on the phone**
- Definition: an AI answers or places calls, completes the task (book, refill, negotiate, chase) and writes the result into the system of record.
- Appears in: clinics, restaurants, repair shops, freight, hotels, debt recovery, field sales.
- Examples: [[elite-32523]], [[elyra-31388]], [[parrot-31439]], [[callbook-ai-32288]], [[peer-32522]]
- Tech: LLM, speech-to-text and text-to-speech, tool calls into scheduling or CRM systems, and sometimes optimisation (table or slot assignment).

**3. Service-as-software with credentialed sign-off**
- Definition: the customer buys an outcome. AI does the bulk of the work and a licensed human reviews it before it leaves.
- Appears in: accounting, law, tax, radiology, therapy.
- Examples: [[bear-32914]], [[rational-32622]], [[wingman-law-31198]], [[vector-legal-31000]], [[radley-33020]]
- Tech: LLM workflows plus a human review queue. The regulated professional is part of the product.

**4. Observe or interview, then automate or build the tool**
- Definition: the system watches how work is done (screen, email, voice interviews) or reads spreadsheets. It ranks what is worth automating, or builds the tool or agent itself.
- Appears in: back office, process consulting, internal tools, security tooling.
- Examples: [[baseframe-31107]], [[screenpipe-32259]], [[ontora-31428]], [[plyxl-38358]], [[floracene-32193]], [[godhands-31378]]
- Tech: screen or email capture, LLM, knowledge graph, sometimes time-series ranking by cost.

**5. Drawings and plans to quantities, checks and estimates**
- Definition: upload plan sets or CAD. The system measures, counts, checks against rules and returns a priced or flagged result.
- Appears in: construction takeoff, architecture specs, plant drawings, 3D-to-2D drafting, plan compliance.
- Examples: [[rudus-31346]], [[plan0-ai-31460]], [[foreman-31243]], [[autositu-31130]], [[rev1-31097]], [[operon-33013]]
- Tech: CV on drawings (or vector parsing), scale calibration, LLM for scope and rules, cost databases.

**5b. Natural language to engineered design with a solver in the loop** (counted as pattern 6 below)

**6. Natural-language to engineered design**
- Definition: the user describes a need. The AI drafts the design and checks or optimises it with a simulator or solver, and the user keeps editing.
- Appears in: HVAC and buildings, chips, circuits, heavy equipment, CAD, robot cells, infrastructure.
- Examples: [[standard-physics-31023]], [[protoflow-ai-41897]], [[aurorin-cad-31292]], [[atrisa-31373]], [[ergodex-ai-31431]], [[hera-32123]]
- Tech: LLM, 3D/CAD generation, physics simulation, optimisation or reinforcement learning, and a verification step.

**7. Simulated populations and counterparts**
- Definition: a synthetic panel of customers or people reacts to a product, price or message, returning predicted outcomes in minutes.
- Appears in: market research, strategy, patient trials, behavioural modelling.
- Examples: [[foresight-30737]], [[auxos-31510]], [[studio-32162]], [[lato-32682]], [[nxtcure-labs-31490]]
- Tech: LLM personas grounded in real interview or behaviour records, recommender or time-series calibration.

**8. Simulation to price or exposure**
- Definition: a simulator turns an asset, site or application into a loss, risk or probability figure that sets a price or a decision.
- Appears in: autonomy insurance, property claims, commercial underwriting, grid connection, commodity risk.
- Examples: [[valgo-31057]], [[verdex-31129]], [[florin-33282]], [[ryhla-31389]], [[datanode-42087]]
- Tech: geospatial or satellite data, physics or Monte Carlo simulation, optimisation, and a thin LLM layer for intake and explanation.

**9. Research agent with a verifier**
- Definition: an agent proposes the next experiment, proof, simulation or design. A checker (proof assistant, evaluation harness, lab result or solver) accepts or rejects it, and the loop repeats.
- Appears in: mathematics, drug discovery, materials, lab automation, simulation campaigns.
- Examples: [[cajal-31170]], [[confluence-labs-31162]], [[antinuous-31408]], [[infera-31441]], [[chempilotai-34696]]
- Tech: LLM, reinforcement learning, domain models, optimisation, and a formal or physical verifier.

**10. Autonomous trading and market-research agents**
- Definition: agents scan markets, form ideas, test them and sometimes place trades, with a human overseeing.
- Appears in: commodities, equities, retail "AI portfolio" products, quant research.
- Examples: [[asterline-42980]], [[instinct-31168]], [[standard-signal-31330]], [[kelai-31393]], [[axis-31092]]
- Tech: LLM, time-series ML, reinforcement learning, evaluation harnesses.

**11. Ambient proactive assistant**
- Definition: an always-on assistant reads the user's screen, mail or audio, builds memory, and acts or reminds unprompted.
- Appears in: personal productivity, sales ops, meetings, desktop agents.
- Examples: [[moonshot-32121]], [[heyclicky-31574]], [[sentient-os-34597]], [[maywood-31188]], [[tasklet-31470]], [[memoir-31335]]
- Tech: LLM, speech-to-text, screen capture or computer vision, a personal knowledge graph, OS integration.

**12. Live in-conversation coaching or translation**
- Definition: an AI listens to a human conversation and surfaces answers, translation or feedback in the moment, then learns from it.
- Appears in: sales calls, investor meetings, clinical interpreting, recruiting assessment.
- Examples: [[caretta-31207]], [[collar-31461]], [[opalite-health-31163]], [[coach-32220]], [[saffron-31363]]
- Tech: streaming speech-to-text, low-latency LLM retrieval over company documents, text-to-speech or overlay UI.

**13. Sensing and monitoring on feeds the customer already has**
- Definition: software watches existing cameras, sensors or telemetry, detects meaningful changes, and alerts or acts.
- Appears in: security video, plants, buildings, satellites, AI-app governance.
- Examples: [[lexius-31094]], [[openvector-31301]], [[transload-31403]], [[control-seat-31261]], [[constellation-space-31212]], [[kailash-labs-34828]]
- Tech: CV or time-series anomaly detection, signal processing, an LLM for natural-language rules and write-ups.

**14. Wearable signals to personal physiological insight**
- Definition: motion, heart rate or skin signals become logs, state inference or coaching.
- Appears in: strength training, emotion, skin, brain health, adaptive training plans, chronic care.
- Examples: [[fort-31239]], [[anoria-31485]], [[imperfect-31076]], [[prana-31177]], [[lumeria-32985]]
- Tech: sensor signal processing, personal time-series models, LLM explanation.

**15. Cited search and synthesis over a closed corpus**
- Definition: answers or analyses whose every claim links to a source passage, so a professional can audit them.
- Appears in: patents, litigation, surgery, governance, sector research, repair manuals.
- Examples: [[stilta-31167]], [[alloovium-32204]], [[conus-31584]], [[pennant-33048]], [[pairio-31417]]
- Tech: retrieval, LLM, knowledge graph, and citation enforcement.

**16. Autonomous growth, sales and matching agents**
- Definition: an agent finds leads or candidates, writes outreach, runs campaigns and reallocates spend or effort.
- Appears in: ads, SEO, outbound sales, recruiting, creator programmes, marketplaces.
- Examples: [[eightsend-formerly-centralcoms-31543]], [[laurence-31173]], [[cardinal-31311]], [[fixture-31289]], [[asendia-ai-31528]], [[standout-31402]]
- Tech: LLM, recommender or ranking, ad-platform and CRM APIs.

**17. Autonomous security testing and remediation**
- Definition: agents probe code, cloud or devices like an attacker, prioritise what is real, and fix or report it.
- Appears in: cloud, AppSec, endpoint, AI-agent governance.
- Examples: [[trident-31537]], [[tolmo-31506]], [[nebusec-32138]], [[palisade-33059]], [[traceforce-32418]]
- Tech: LLM, reinforcement learning, a knowledge graph of the environment.

**18. Raw signal or document to structured interpretation**
- Definition: messy raw data (spectra, radar, test traces, documents) goes in. A domain-specific interpretation comes out, replacing weeks of expert analysis.
- Appears in: protein characterisation, SAR imagery, chip debug, lending documents, exploration geology.
- Examples: [[10x-science-31098]], [[axionorbital-space-31209]], [[hardware-intelligence-33573]], [[kita-31083]], [[terranox-ai-31158]]
- Tech: signal processing or domain ML as the core, with an LLM only as the report layer.

**19. Generative media workspaces and consumer creation**
- Definition: describe or direct, and the AI generates video, audio, games or stories, often with a share or remix loop.
- Appears in: anime series, audiobooks, interactive apps, film production, ads.
- Examples: [[mochi-32205]], [[audora-32550]], [[martini-31306]], [[general-context-labs-32190]], [[pax-historia-31175]]
- Tech: LLM, video, avatar and voice generation, a recommender for the social loop.

**20. Perception to physical action (robots, drones, specialised hardware)**
- Definition: cameras and sensors feed a learned policy that manipulates objects or flies, with teleoperation as the fallback and training signal.
- Appears in: warehouses, factories, defence, inspection, construction, labs.
- Examples: [[inloop-robotics-31369]], [[origami-robotics-31284]], [[voltair-31003]], [[subvysion-33313]]
- Tech: CV, reinforcement learning, robotics control, custom hardware. Almost every note scores 1 on solo feasibility.

## Transfer candidates

Ranked roughly by my confidence that a solo builder can ship and sell it. All are remote, self-serve and need no field installs.

**1. Ground-motion (subsidence) reports from public radar data**
- Pattern: satellite or radar data to a verdict that settles a claim or price, as in pattern 8 and pattern 18.
- Sources: [[verdex-31129]], [[axionorbital-space-31209]], [[terranox-ai-31158]]
- Target and payer: building surveyors, conveyancers, loss adjusters and property buyers, paying per address report (about €20–80).
- Why an assistant won't absorb it: it needs retrieval and processing of tiled public ground-motion products (for example the Copernicus European Ground Motion Service). It then needs time-series separation of seasonal clay shrink-swell from a real trend, a geology cross-check, and a defensible PDF. A chat assistant has no path to that data.
- 3-month MVP:
  - Address geocoding, then fetch of nearby measurement points.
  - Detrend and seasonal decomposition with confidence bands.
  - Comparison with a regional baseline.
  - An LLM-written plain-language page with explicit caveats and a PDF.
  - Pay-per-report checkout via Stripe and a Django back end.
- Main risk: measurement points are sparse on rural or vegetated land. A free viewer exists, so you must win on the interpretation and not the data. If the report says "fine" and the house moves, you carry liability, so the product has to state its coverage limits clearly. Coverage is Europe only unless you add another source.

**2. Vibration-data reports for maintenance consultants**
- Pattern: raw instrument signal to expert interpretation (pattern 18), with continuous watch over history (pattern 13).
- Sources: [[10x-science-31098]], [[hardware-intelligence-33573]], [[control-seat-31261]], [[aquashield-31487]]
- Target and payer: small condition-monitoring contractors and plant reliability engineers who already hold accelerometer or handheld-collector files and write reports by hand, at about €100–300/month.
- Why an assistant won't absorb it: parsing vendor export formats, envelope spectra, bearing-defect frequencies and severity per ISO 20816 are computation. They are not text reasoning. Trending across visits needs persistent storage.
- 3-month MVP:
  - Importers for WAV/CSV and two or three common export formats.
  - Spectrum, envelope and order analysis.
  - Bearing-frequency lookup by bearing number.
  - Severity classification and per-asset trend.
  - A branded PDF report draft with an LLM narrative that the consultant edits.
- Main risk: hardware vendors bundle their own software and lock in data. Public datasets (bearing test rigs) differ from real plant noise, so you need design-partner data early. The niche is small, so keep it cheap to run. It shares a DSP core with candidate 6.

**3. Interval-meter bill and tariff intelligence for small businesses**
- Pattern: audit a bill or estimate against technical rules and contest it (as in [[rote-32165]]), plus energy procurement from time series (as in [[condor-energy-31303]]).
- Sources: [[rote-32165]], [[condor-energy-31303]], [[edviro-33805]]
- Target and payer: small businesses and multi-site operators with half-hourly data, and independent energy advisers who white-label it.
- Why an assistant won't absorb it: the product is a maintained tariff library plus load-shape decomposition (base load, out-of-hours waste, demand-charge peaks). It also drafts the dispute or switch email. Anyone can paste a CSV into a chatbot, but nobody keeps the tariff tables current there.
- 3-month MVP:
  - One region only, with CSV import of interval data.
  - Load decomposition and re-costing under 5–10 tariffs.
  - Anomaly flags such as a night-time base load that jumped.
  - LLM-drafted action list and supplier email.
- Main risk: tariff maintenance and region lock-in. Savings per customer are small, so ARPU is small. Energy brokers are conflicted incumbents, and getting the meter data is a friction point.

**4. Electrical and low-voltage plan takeoff**
- Pattern: drawings to counted, priced quantities (pattern 5), taken from concrete and general contracting into other trades.
- Sources: [[rudus-31346]], [[plan0-ai-31460]], [[foreman-31243]], [[operon-33013]]
- Target and payer: small electrical, fire-alarm and data-cabling contractors who count devices on PDF plans by hand, at about $100–300/month or per plan.
- Why an assistant won't absorb it: vision models miscount symbols on large-format sheets. What works is vector-PDF parsing, legend matching and scale calibration, with an overlay the estimator can verify and correct.
- 3-month MVP:
  - PDF ingest with a vector-symbol extractor and a raster template-match fallback.
  - Legend-to-symbol mapping and counts per sheet.
  - Cable-run length from drawn lines times scale.
  - Click-to-correct overlay, then a spreadsheet export with the user's unit rates.
- Main risk: drawing quality varies wildly. Estimators abandon a tool after one wrong count, and incumbents plus funded takeoff startups are already in the space. Accuracy needs to be above roughly 95% on the first trade you pick.

**5. Document forensics for letting agents and small lenders**
- Pattern: read messy financial documents and check for tampering to produce a risk input ([[kita-31083]]), combined with signal-level authenticity checks ([[didit-31080]]).
- Sources: [[kita-31083]], [[didit-31080]]
- Target and payer: letting agents, equipment-finance brokers and accountancy firms onboarding clients, paying per document (about €1–3).
- Why an assistant won't absorb it: the signals are not visible to an LLM reading text. They are PDF producer and incremental-update traces, font substitution, text-layer vs raster mismatch, bank-template deviations and running-balance arithmetic.
- 3-month MVP:
  - Upload of payslips and bank statements.
  - Structural PDF forensics plus an arithmetic consistency check.
  - Template match for a handful of common banks.
  - A risk score with highlighted evidence, via API or web.
- Main risk: adversaries generate clean synthetic documents with no tamper traces. False positives create liability and data-protection exposure, so trust is the barrier. [[kita-31083]] is funded and sells to lenders, so you would be competing at the small-customer end.

**6. Acoustic fault diagnosis from a phone recording**
- Pattern: photograph or describe a fault and get a ranked diagnosis plus manual lookup ([[pairio-31417]], [[carsignal-33046]]). The input here is sound instead.
- Sources: [[pairio-31417]], [[carsignal-33046]], [[bernard-32161]], [[kailash-labs-34828]]
- Target and payer: independent appliance, HVAC and auto technicians, who pay to avoid a wasted visit (about $30–60/month).
- Why an assistant won't absorb it: general multimodal models are poor at fault-grade audio analysis. The method is DSP (order tracking, envelope spectra, defect-frequency tables for the model entered) plus an evidence-ranked hypothesis list, with the user confirming the true fault to build labels.
- 3-month MVP:
  - Web recorder, 20–30 seconds of audio, with make/model and rpm hint.
  - Spectrogram and order or envelope features, with physics-rule hypotheses.
  - Retrieval of matching manual sections.
  - A "confirm what it was" feedback button.
  - Restricted to one appliance class (washer or dryer drum bearings, for example).
- Main risk: cold-start labels and noisy shop acoustics. Accuracy claims will be tested hard by technicians, so pick the one class where physics priors are strong. Shares the DSP core with candidate 2.

**7. Deterministic calculation pack for electrical installers**
- Pattern: an LLM does intake only, and a deterministic engine does the arithmetic ([[melso-44298]]). A checker verifies the output ([[cajal-31170]]), applied to a trade calculation workflow ([[gradon-32620]]).
- Sources: [[melso-44298]], [[cajal-31170]], [[gradon-32620]]
- Target and payer: electricians installing EV chargers, heat pumps and solar who need a load calculation and cable or voltage-drop sheet to pass permitting, at about $10–25 per job or $50/month.
- Why an assistant won't absorb it: the value is a tested, version-controlled calculation engine with a stamped, audit-ready output. An assistant can't give the customer that guarantee.
- 3-month MVP:
  - One jurisdiction and one calculation family (residential service load calculation with cable sizing).
  - Nameplate and panel photo extraction via a vision model.
  - Engine in Python with property-based tests.
  - A second independent implementation for cross-checks.
  - A PDF calculation sheet.
- Main risk: code text is copyrighted and changes over time, and local authorities may not accept the output. Existing charger-vendor tools overlap. You need professional-liability cover and clear disclaimers.

**8. Circadian and alertness planner from wearable exports**
- Pattern: reads watch data and rebuilds the plan around life events ([[imperfect-31076]]), using signals people already own ([[fort-31239]], [[anoria-31485]]).
- Sources: [[imperfect-31076]], [[fort-31239]], [[anoria-31485]], [[prana-31177]]
- Target and payer: shift workers, rotating-roster clinicians, frequent flyers and new parents, as a consumer subscription (about €5–10/month).
- Why an assistant won't absorb it: a fitted mathematical model of circadian phase and sleep pressure (a physics-style oscillator model) fitted to personal sleep and light data. The LLM only explains it.
- 3-month MVP:
  - Apple Health, Oura or Garmin export import.
  - Model calibration to the user.
  - Calendar or roster (ICS) ingest.
  - A seven-day forecast of alertness windows with light, sleep and caffeine timing.
  - A self-reported sleepiness check to validate.
- Main risk: consumer sleep staging is noisy and model validation is hard to demonstrate. Oura, Whoop and Apple are adding their own advisers. Consumers pay little, and B2B fatigue-risk programmes mean long sales cycles, which this founder wants to avoid.

**9. Heat-pump sizing and savings from meter data**
- Pattern: physical simulation priced into a decision ([[valgo-31057]]), driven by sensor data ([[edviro-33805]], [[standard-physics-31023]]).
- Sources: [[standard-physics-31023]], [[edviro-33805]], [[valgo-31057]]
- Target and payer: heat-pump installers who need a heat-loss estimate and quote without a site visit, paying per quote.
- Why an assistant won't absorb it: it needs a grey-box thermal model (heat-loss coefficient, time constant, solar gain) fitted to metered consumption plus weather data, then a flow-temperature and savings simulation.
- 3-month MVP:
  - Import of meter or thermostat data.
  - Weather-data fetch.
  - RC-model fit.
  - Heat-pump size and running-cost scenarios under the user's tariff.
  - A customer-facing PDF.
- Main risk: data access is the barrier, since gas smart-meter data needs special licensing in some countries. Regulated room-by-room calculation rules in some markets limit the use of the output. Homeowners rarely pay, and there are many installer tools. It shares the time-series pipeline with candidate 3, so only do it as an extension.

**10. Quick thermal pre-check for small hardware teams**
- Pattern: describe or upload a design and have physics checks run for you ([[standard-physics-31023]], [[protoflow-ai-41897]]).
- Sources: [[standard-physics-31023]], [[protoflow-ai-41897]], [[aurorin-cad-31292]], [[rev1-31097]]
- Target and payer: hardware startups designing electronics enclosures, LED fixtures or battery packs without a simulation licence, paying per run or $50–150/month.
- Why an assistant won't absorb it: assistants guess numbers. A real compact thermal model with validated correlations, an uncertainty band and fix suggestions needs a solver.
- 3-month MVP:
  - Parametric enclosure input plus a component power list (STEP import only if time allows).
  - A thermal-network model with natural-convection and radiation correlations.
  - Hotspot estimates with uncertainty, and LLM-ranked mitigation options such as fins, pads or vents.
- Main risk: this is the hardest candidate to make trustworthy solo, since convection modelling is subtle. CAD suites such as Fusion and SolidWorks have simulation built in, and the target engineers already know them. Use it only if you can validate against hand-calc or measured data.

## Defensible combinations

A solo builder can realistically assemble these. In each, the LLM is only the interface or report writer.

- **Free public scientific data feed + time-series or geospatial processing + report.** Examples: [[verdex-31129]], [[axionorbital-space-31209]], [[terranox-ai-31158]], [[ekho-labs-32753]], [[ryhla-31389]]. Data wrangling and domain interpretation form the barrier, not the model. Aim at an expert who currently reads these feeds by hand.
- **Instrument or sensor files + non-trivial signal processing + LLM report.** Examples: [[10x-science-31098]], [[hardware-intelligence-33573]], [[constellation-space-31212]], [[control-seat-31261]]. Format parsing, spectral methods and trend storage are all things chat assistants do badly, and the data is not on the open web. You are better placed here than most because of your signal-processing background.
- **Wearable or phone export + a mechanistic model + LLM coach.** Examples: [[fort-31239]], [[anoria-31485]], [[imperfect-31076]], [[prana-31177]]. The personal calibration is what makes the output hard to replicate. Platform vendors are the threat, not the assistants.
- **Deterministic engine + LLM intake and explanation.** Examples: [[melso-44298]], [[cajal-31170]], [[gradon-32620]]. The verified calculation is the product, and the LLM reads the paperwork. This is a good fit for a physics-trained founder, but liability needs managing.
- **Vector or drawing parsing + domain rules + human-correctable overlay.** Examples: [[rudus-31346]], [[autositu-31130]], [[plan0-ai-31460]]. Reliable counting and measurement is harder for a general assistant than it looks, and the correction UI builds trust.
- **Forensic features that text models cannot see.** Examples: [[kita-31083]], [[didit-31080]]. Evidence sits in file structure and pixel statistics, so reading the document's text is not enough.
- **Interval time series + optimisation + explanation.** Examples: [[condor-energy-31303]], [[haladir-31030]], [[edviro-33805]]. The data is customer-specific and the optimisation is real maths. Maintaining the reference tables (tariffs, rules) is what protects you.

## Crowded or fragile

- **LLM-only agents with no proprietary data or signal processing.** Assistant risk is 4–5 in the notes, and the labs are shipping the same features. Examples: [[heyclicky-31574]], [[opsis-43144]], [[wondering-33317]], [[almanac-32588]], [[dock-33248]], [[tasklet-31470]], [[memoir-31335]], [[maywood-31188]], [[fixture-31289]], [[revnu-31527]], [[sherpa-31407]], [[theo-34530]], [[youart-31517]], [[akkari-31576]], [[ekpa-31234]], [[multiplier-31343]], [[palus-finance-31126]], [[stilta-31167]], [[alloovium-32204]], [[lato-32682]].
- **Computer-use agents that drive screens.** Platform vendors are building this directly. Examples: [[reasonblocks-31546]], [[zomma-32154]], [[lance-31089]], [[cofia-31104]], [[baseframe-31107]]. The observe-and-automate idea (pattern 4) is also being absorbed by workflow and agent platforms.
- **Voice agents for SMB phones and clinic front desks.** Dozens of near-identical entries, each scoring 3 on assistant risk, and the real competition is integration depth. Examples: [[care-gp-33021]], [[evergrove-30735]], [[elite-32523]], [[plena-health-31493]], [[chasi-31233]], [[trellis-31372]], [[samora-ai-31206]]. As a solo builder you would be the 40th entrant.
- **Paperwork and claims agents (prior auth, billing, licences, customs).** Real demand but crowded, and winning needs payer or regulator integrations plus compliance, which is slow to sell. Examples: [[claimglide-31025]], [[janeen-31085]], [[taiga-31418]], [[arctic-health-31552]], [[alchemize-31444]].
- **Marketing and sales agents.** Many near-copies, spend-driven, and dependent on ad-platform APIs. Examples: [[render-42985]], [[eightsend-formerly-centralcoms-31543]], [[instaagent-31409]], [[cardinal-31311]], [[robby-31201]].
- **Autonomous trading.** Heavily saturated, and proving an edge takes years of track record. Examples: [[asterline-42980]], [[standard-signal-31330]], [[prodigy-research-32254]], [[spectre-intelligence-32257]], [[anyalpha-34897]], [[instinct-31168]].
- **Generative media and consumer creation.** Dependent on model providers, and distribution is the barrier. Examples: [[mochi-32205]], [[martini-31306]], [[cardboard-31178]], [[wideframe-31307]], [[pax-historia-31175]], [[general-context-labs-32190]].
- **Robotics, drones, defence hardware and fabs.** Assistant risk is 1 but solo feasibility is 1, and they need capital and hardware programmes. Examples: [[remy-ai-31232]], [[inloop-robotics-31369]], [[origami-robotics-31284]], [[eden-robotics-31489]], [[synapse-semiconductor-32168]], [[9-mothers-31193]], [[voltair-31003]], [[tenet-industries-31374]], [[provenmetal-33017]].
- **Wet-lab and drug discovery platforms.** They need labs and funding for validation. Examples: [[celltype-31113]], [[wondertx-31425]], [[atlas-discovery-31532]], [[tarebio-32587]], [[gamgee-33016]], [[chempilotai-34696]].
- **Fragile for solo builders: regulated or relationship-heavy stacks.** [[prescience-inc-31086]], [[ronanrx-inc-32979]], [[klaimee-31539]] and [[radley-33020]] need licences, clinicians or capital. They are not product-only businesses.
