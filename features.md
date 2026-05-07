# Simulation-Based Training Platform — Feature & Functionality Survey

> Candidate #485 · Researched: 2026-05-07

## Solutions Analysed

| Tool | Type | Licence / Model | URL |
|------|------|-----------------|-----|
| Osso VR | Medical / surgical VR training | Commercial SaaS | https://www.ossovr.com/ |
| FundamentalVR (Fundamental Surgery) | Haptic surgical simulation | Commercial SaaS | https://fundamentalsurgery.com/ |
| Oxford Medical Simulation (OMS) | Clinical decision-making VR | Commercial SaaS | https://oxfordmedicalsimulation.com/ |
| Lumeto InvolveXR | Healthcare team VR training | Commercial SaaS | https://lumeto.com/ |
| CAE Healthcare Vimedix | Ultrasound simulation | Commercial hardware + software | https://www.cae.com/ |
| Varjo XR | High-fidelity XR headsets + software | Commercial (hardware + ecosystem) | https://varjo.com/ |
| Strivr | Enterprise workforce VR training | Commercial SaaS | https://www.strivr.com/ |
| PIXO VR | Enterprise VR training platform | Commercial SaaS | https://pixovr.com/ |
| Virti | AI role-play and immersive learning | Commercial SaaS | https://www.virti.com/ |
| MILO VR (FAAC) | Military / law enforcement VR | Commercial (hardware + software) | https://www.faac.com/milo/ |

---

## Feature Analysis by Solution

### Osso VR

**Core features**
- 120+ procedural training modules across 10+ surgical specialties (orthopaedics, endoscopy, interventional)
- High-fidelity VR visualisation paired with haptic feedback for instrument and tissue feel
- Self-guided scenarios, instructor-led sessions, and peer collaboration modes
- Osso Loop learning platform with guided pre-briefing and debriefing workflows
- Personalisable learner dashboards and performance summaries
- Apple Vision Pro (mixed-reality) support via Osso Health app
- Osso Academy curriculum tailored for academic medical centres and residency programmes
- Osso Nurse Training module for procedural nursing skills (IV insertion, central line care)

**Differentiating features**
- Domains of Excellence proprietary competency methodology maps performance to healthcare-system priorities
- 1EdTech/institutional partnerships enabling residency-level curriculum delivery
- Early-access nursing programme targeting hospital onboarding workflows

**UX patterns**
- Structured pre/post-session debriefing built into the platform loop
- Competency dashboards surfaced at both learner and educator level
- Role-based access separating resident, attending, and programme director views

**Integration points**
- LMS data export (implied by enterprise hospital deployments)
- Apple Vision Pro ecosystem via dedicated app

**Known gaps**
- Limited non-medical verticals
- Haptic hardware dependency increases deployment cost and complexity
- No publicly documented open API or scenario authoring SDK for third-party content

**Licence / IP notes**
- Proprietary commercial platform; no open-source components disclosed

---

### FundamentalVR (Fundamental Surgery / HapticVR)

**Core features**
- Surgical Haptic Intelligence Engine (SHIE) calibrated by surgeons to submillimetre resistance accuracy
- Full force-feedback kinesthetic haptics simulating subcutaneous fat, muscle, and bone
- HaptX Gloves G1 integration enabling finger-level haptic feedback
- Eye-tracking implementation for surgical gaze analytics
- Minimally invasive, laparoscopic, ophthalmology, ENT, neurosurgery, and endovascular modules
- Endovascular procedure suite: acute ischaemic stroke, EVAR, cardiac rhythm management, coronary and carotid interventions
- Equipment-agnostic delivery: compatible with VR laptop, any headset, or haptic device

**Differentiating features**
- SHIE engine is the most clinically validated haptics calibration approach in the market
- Economy of movement, 3D spatial awareness, and surgical gaze metrics beyond simple pass/fail
- Soft-tissue deformation simulation leveraging kinesthetic haptics — rare in the market

**UX patterns**
- Emphasis on muscle memory through high-frequency motor skill repetition
- Post-session metrics reports measuring multiple dimensions of surgical performance
- Scenario replay tied to eye-tracking gaze data for debriefing

**Integration points**
- Unity and Unreal Engine SDK plugins for haptic integration
- HaptX SDK 3.0 for multi-user haptic collaboration scenarios

**Known gaps**
- High hardware cost (haptic arms + compatible PC)
- Limited non-surgical verticals
- Scenario authoring requires developer involvement; no no-code tooling disclosed

**Licence / IP notes**
- Proprietary commercial platform; SHIE engine is a trade secret asset

---

### Oxford Medical Simulation (OMS)

**Core features**
- 200+ VR and on-screen clinical scenarios covering ED, med-surg, OB, mental health, paediatrics, procedures, communication, and ACLS codes
- AI-powered "Hands & Voice" scenarios with natural voice control and haptic hand interaction
- Dual-mode delivery: VR headset (Meta Quest) and flat-screen (Mac/Windows) for campus, home, or clinical spaces
- Built-in analytics aligned with clinical and educational frameworks; auditable proof of readiness
- Automated framework tracking (nursing accreditation bodies, medical milestone programmes)
- Comparative analytics highlighting cohort trends, gaps, and improvement opportunities

**Differentiating features**
- Evidence-based scenario design co-developed with clinical academics
- Flat-screen mode dramatically lowers hardware barrier for at-home learning
- AI voice patient interaction distinguishes it from purely procedure-focused simulators
- Accreditation body alignment built into the analytics layer

**UX patterns**
- Scenario difficulty progresses from guided to independent assessment mode
- Instructors can assign specific scenarios to fill identified competency gaps
- Performance reports auto-mapped to regulatory frameworks without manual mapping

**Integration points**
- Meta Quest native runtime
- Enterprise LMS integration (implied by hospital system deployments)

**Known gaps**
- Not designed for procedural motor skills (no haptic hardware support)
- Content creation is OMS-managed; customers cannot author their own scenarios
- Multi-user team simulation not prominently featured

**Licence / IP notes**
- Proprietary commercial platform; scenario content is OMS IP

---

### Lumeto InvolveXR

**Core features**
- Physics simulator for real-world physics replication in VR scenarios
- AI-driven virtual patients with realistic interaction behaviours
- Virtual instructors/assistants that guide learners through scenarios
- Scenario simulation system pulling from a defined scenario database
- Built-in quiz and test data collection for immediate comprehension assessment
- Real-time VR performance assessment with action-level checklist scoring
- Learning analytics module tracking progress, completion, and clinical action accuracy
- Enterprise LMS integration without coding customisation; open and flexible data platform
- Customisable scenario creation without coding expertise
- Adaptive clinical training with conversational AI virtual patients

**Differentiating features**
- No-code customisation of scenarios and assessments for non-developer educators
- Conversational AI enabling natural dialogue with virtual patients
- Real-time action-level checklist scoring — granular beyond simple completion tracking

**UX patterns**
- Educators configure scenarios through a GUI without programmer involvement
- Learners receive an action-by-action performance checklist immediately post-session
- Hospital administrators can monitor performance across cohorts in real time

**Integration points**
- Direct LMS plugin integration; xAPI/SCORM-compatible export
- Partnership with Education Management Solutions (EMS) for broader LMS reach
- Enterprise data system integration

**Known gaps**
- Limited haptic hardware support compared to FundamentalVR
- Content library breadth for specialist surgical procedures lags Osso VR
- Pricing and deployment complexity for smaller institutions unclear

**Licence / IP notes**
- Proprietary commercial SaaS platform

---

### CAE Healthcare Vimedix

**Core features**
- Comprehensive ultrasound simulator covering cardiac, lung, abdominal, and OB-GYN on one platform
- 3D/4D ultrasound scanning and multiplanar reconstruction (MPR) in real time
- Library of 200+ pathologies for abnormal-finding training
- Microsoft HoloLens 2 integration for anatomy visualisation in mixed reality
- Remote ultrasound learning across multiple disciplines
- ICCU e-Learning curricula integration for blended theory and practice
- Quick lesson-building and virtual lecture tools
- Available in 10 languages; deployed in 50+ countries

**Differentiating features**
- First ultrasound simulator with volumetric real-time scanning
- Physical manikin plus simulated probe combination delivers tactile realism without a full haptic arm
- HoloLens integration for anatomy overlay on the manikin surface

**UX patterns**
- Instructor-configured lesson sequences linking e-Learning modules to simulator practice
- Immediate performance feedback after probe positioning drills
- Language localisation for international deployments

**Integration points**
- Bundled hardware-software package (laptop + manikin + probes + software)
- ICCU online curriculum tightly integrated

**Known gaps**
- Highly domain-specific (ultrasound only); not a general simulation platform
- High hardware cost and fixed physical form factor limits portability
- No scenario authoring SDK for custom pathology creation

**Licence / IP notes**
- Proprietary commercial hardware-software product; pathology library is CAE IP

---

### Varjo XR

**Core features**
- Human-eye resolution VR/MR headsets (XR-4 Series) with autofocus passthrough cameras
- Secure Edition variant certified for radio-silent and classified facilities
- Integrated hand tracking via OpenXR XR_EXT_hand_tracking and XR_EXT_hand_interaction extensions
- Low-light performance for night operations training
- Reinforced design for field use in land, sea, and air environments
- Already deployed in 100+ defence programmes worldwide
- Multi-user collaborative training supported via Rheinmetall partnership on deployable virtual land training systems

**Differentiating features**
- Human-eye fidelity passthrough is unmatched in the consumer XR market
- Secure Edition removes radio emissions — critical for military classification requirements
- Strategic alliances (Rheinmetall, Indra, Boeing) give it validated defence pedigree

**UX patterns**
- Platform-agnostic: developers use OpenXR APIs so any OpenXR application runs on Varjo hardware
- SDK and developer documentation target professional simulation software developers, not end-user content creators

**Integration points**
- Full OpenXR 1.1 compliance
- Integration into Rheinmetall's modular driving and weapons simulation systems

**Known gaps**
- Very high hardware cost (>$5,000 per headset) limits scale
- No built-in content authoring or LMS integration — hardware + runtime only
- Healthcare and industrial verticals are secondary to defence focus

**Licence / IP notes**
- Proprietary hardware; software runtime is proprietary but exposes standard OpenXR API

---

### Strivr

**Core features**
- Enterprise-scale VR training platform managing headsets, content, and analytics from one portal
- Captures 100+ data points per second per learner (gaze, head position, controller movement)
- Centralised device management: wireless content deployment to thousands of headsets
- Role-based user access control and content catalogue customisation
- Immersive Learning Insights — patented behavioural analytics from 1.5M+ sessions
- Version control and staged content rollout across distributed locations
- SOC 2 Type 2 certified; CCPA-compliant data handling
- LMS and MDM (Mobile Device Management) integration

**Differentiating features**
- Behavioural analytics at scale: industry-leading dataset across 1.5M+ sessions enables benchmarking
- Continuous improvement loop: session data feeds back into content quality metrics
- Patented data methodology for human-capital decision-making from VR signals

**UX patterns**
- Centralised portal for L&D and operations teams — not a learner-facing content tool
- Content is predominantly 360° video rather than interactive 3D simulation
- Emphasis on enterprise rollout workflows: MDM, SSO, device provisioning

**Integration points**
- LMS integration (SCORM/xAPI implied)
- MDM (Mobile Device Management) for headset fleet management
- Enterprise HR/HCM system connectors

**Known gaps**
- 360° video is lower fidelity than interactive physics simulation — limited motor-skill training
- Content authoring requires Strivr professional services or partner studios
- High per-learner cost at scale for hardware-dependent deployments
- Limited haptic or procedural simulation capability

**Licence / IP notes**
- Proprietary SaaS; behavioural analytics methodology is patented

---

### PIXO VR

**Core features**
- PIXO Create: content development authoring environment
- PIXO Hub: simplified learner experience portal
- PIXO Control: programme management and administration
- PIXO Train: session management for live training events
- Comprehensive analytics: completion rates, assessment scores, performance metrics
- Real-time analytics and reporting
- Enterprise LMS and MDM integration
- Industrial safety and high-hazard environment content library

**Differentiating features**
- Four-component platform (Create / Hub / Control / Train) provides end-to-end content and deployment tooling
- Industrial safety specialisation with pre-built OSHA-aligned content
- Session management module distinguishes live instructor-led VR from self-paced eLearning

**UX patterns**
- Separate admin (Control) and learner (Hub) interfaces reduce UI complexity for end users
- Authoring tool (Create) targets L&D professionals, not developers
- Session management supports blended live/async training programmes

**Integration points**
- LMS connectors and MDM integration
- xAPI/SCORM compliance implied by enterprise LMS integration
- Safety management system (SMS) integration for incident correlation

**Known gaps**
- Physics simulation fidelity not highlighted — likely 360° video and interactive hotspot rather than full physics
- Healthcare and defence verticals appear secondary to industrial safety focus
- Limited public documentation on SDK or API for custom integrations

**Licence / IP notes**
- Proprietary commercial SaaS

---

### Virti

**Core features**
- No-code scenario creation for branching video scenarios and AI role-play
- AI-powered virtual human avatars with configurable personalities and clinical histories
- Multilingual scenario support for global team deployment
- Real-time performance metrics tracking decisions and communication cues
- AI prediction of under-pressure performance from training behaviour signals
- Aggregated team-level analytics (strengths, gaps, trends across cohort)
- Learner star-rating feedback collected per scenario
- Replication across mobile, desktop, and VR from a single scenario definition

**Differentiating features**
- Conversational AI avatars are the primary interaction modality — soft skills focus
- Under-pressure performance prediction is a unique AI-native differentiator
- Single-authoring-to-multiplatform deployment lowers content production cost

**UX patterns**
- Non-coder educators can build scenarios using templates in minutes
- Learners interact through natural language dialogue rather than controller-based actions
- Analytics surfaced at individual and team level with drill-down capability

**Integration points**
- LMS integration (SCORM/xAPI implied)
- Mobile and desktop web delivery in addition to VR headset

**Known gaps**
- No physics-based procedural simulation — entirely soft-skills and decision-making
- Haptic hardware not supported
- Scenario depth limited by dialogue-tree branching vs. open-ended simulation

**Licence / IP notes**
- Proprietary commercial SaaS

---

### MILO VR (FAAC)

**Core features**
- Military-grade scenario simulation since 1971 (FAAC heritage)
- Air combat, tactical vehicle training, and route clearance modules
- Law enforcement de-escalation and use-of-force scenarios
- Portable OP-2 platform and large fixed training environment variants
- Multi-user collaborative exercise support
- Real-time performance feedback and scenario branching based on trainee actions
- After-action review (AAR) tools with scenario replay

**Differentiating features**
- Longest operational pedigree in military simulation training
- Physical installation variants (portable pod to full range) scale to unit needs
- Tight integration with existing military training doctrine and scenario taxonomies

**UX patterns**
- Instructor-controlled scenario injection (stressors, complications) during live exercise
- AAR supports structured debriefing aligned with military after-action review doctrine
- Scenarios authored by FAAC subject-matter experts; limited self-service authoring

**Integration points**
- Proprietary hardware ecosystem (projection screens, replica firearms, force-on-force sensors)
- Some DIS/HLA integration for joint-exercise federation with larger simulation networks

**Known gaps**
- Very high capital cost for fixed installation
- Self-service scenario authoring extremely limited
- Healthcare and industrial verticals not served

**Licence / IP notes**
- Proprietary commercial hardware-software system

---

## Cross-Cutting Feature Themes

### Table-Stakes Features
- Immersive 3D environment delivered via VR headset or flat-screen fallback
- Pre-session briefing and post-session performance debrief workflow
- Performance metrics and competency tracking at the learner level
- LMS integration for completion tracking (SCORM or xAPI)
- Role-based access for learners, instructors, and administrators
- Scenario library covering the core use cases of the target vertical
- After-action review with session replay capability

### Differentiating Features
- Physics-accurate haptic simulation of soft tissue or physical resistance (FundamentalVR, Osso VR)
- AI-powered conversational virtual patients/characters (OMS, Lumeto, Virti)
- Behavioural analytics beyond completion — gaze tracking, economy of movement, under-pressure prediction (Strivr, FundamentalVR, Virti)
- No-code scenario authoring enabling non-developers to build content (PIXO Create, Virti, Lumeto)
- Multi-user collaborative simulation with shared physics state (Lumeto, MILO VR, Osso VR)
- Human-eye-resolution passthrough for mixed-reality overlays (Varjo)
- Accreditation-body framework mapping baked into analytics (OMS)

### Underserved Areas / Opportunities
- **Cross-vertical scenario portability**: no platform supports importing a scenario authored for one vertical (e.g., military) into another (e.g., industrial safety) without rework
- **Open scenario format**: all existing platforms use proprietary scenario data formats; no open interchange format exists for simulation scenarios equivalent to SCORM for content packages
- **Affordable haptics integration**: haptic hardware drives costs well beyond most training budgets; a software-defined haptic approximation layer running on consumer controllers could lower the barrier significantly
- **Adaptive difficulty with AI coaching in real time**: most platforms deliver static scenarios; real-time AI adjustment of complication frequency and coaching prompts remains rare outside niche research prototypes
- **Skill decay tracking and spaced repetition scheduling**: platforms track completion but few proactively schedule reassessment when predicted skill decay is detected
- **Content marketplace with revenue sharing**: no platform offers an open marketplace where domain experts (hospitals, OEMs, safety bodies) can publish and monetise scenario packs
- **Open developer API for third-party scenario integration**: almost all platforms are closed gardens with no documented external API for programmatic scenario creation or result ingestion

### AI-Augmentation Candidates
- **Adaptive scenario difficulty**: AI adjusting complication injection frequency and type based on real-time performance signals — removing the need for static branching trees
- **Automated competency gap detection**: AI analysing session data across a cohort to identify systemic weaknesses and recommend remediation content
- **Natural language virtual patients**: conversational AI driving open-ended clinical interviews rather than scripted dialogue trees
- **Physics parameter calibration**: AI tuning tissue-resistance parameters against expert feedback to maintain clinical accuracy as new procedures are added
- **Under-pressure performance prediction**: analysing micro-behavioural signals (hesitation, gaze fixation, controller jitter) to predict real-world performance before a trainee is cleared for practice

---

## Legal & IP Summary

No open-source simulation-based training platforms were identified in this survey. All major platforms are proprietary commercial products. The SHIE haptic calibration engine (FundamentalVR) and Strivr's behavioural analytics methodology are specifically flagged as proprietary/patented assets. Scenario content libraries across all platforms are proprietary IP. The OpenXR specification (Khronos Group) is a royalty-free open standard, as are xAPI/IEEE 9274.1.1-2023, SCORM, cmi5, and LTI 1.3, all of which are freely implementable. An AI-native open-source platform using these open standards for interoperability would have no licence compatibility concerns provided it does not replicate the specific patented behavioural analytics methodologies or proprietary haptic calibration algorithms of existing commercial vendors.

---

## Recommended Feature Scope

**Must-have (MVP)**
- Physics-based 3D simulation environment with configurable fidelity (full GPU physics on high-end hardware; reduced-fidelity approximation on standalone VR)
- Haptic device abstraction layer supporting Touch X (OpenHaptics) and HaptX Gloves via unified API
- Scenario authoring toolkit: GUI editor for procedure steps, decision branches, and complication injection; scenario stored in open JSON/YAML format
- xAPI/cmi5 reporting to an LRS; SCORM 1.2 package export for legacy LMS compatibility
- Competency framework mapping (ACGME milestones, OSHA standards configurable per domain)
- Learner and instructor dashboards with per-session performance breakdown

**Should-have (v1.1)**
- AI-powered adaptive difficulty: real-time complication injection frequency adjustment based on rolling performance score
- Conversational AI virtual characters for communication and decision-making scenarios (not just procedural)
- Multi-user shared simulation environment with server-authoritative physics state synchronisation
- Scenario content marketplace with publisher tooling and revenue-sharing model
- Skill decay prediction and automated spaced-repetition reassessment scheduling

**Nice-to-have (backlog)**
- Flat-screen (non-VR) fallback mode for learning management access without headset
- Cross-platform scenario format validator and importer for migrating from proprietary platforms
- Mixed-reality passthrough mode for overlay on physical manikins (via OpenXR passthrough extensions)
- Biometric integration (heart rate, galvanic skin response) for stress-response profiling during high-stakes scenarios
- Auto-generated natural-language debriefing summaries from session telemetry using LLM
