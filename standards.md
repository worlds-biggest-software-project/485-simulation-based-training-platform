# Standards & API Reference

> Project: Simulation-Based Training Platform · Generated: 2026-05-07

## Industry Standards & Specifications

### ISO Standards

**ISO 9241-210:2019 — Ergonomics of Human-System Interaction: Human-Centred Design for Interactive Systems**
- URL: https://www.iso.org/standard/77520.html
- Defines human-centred design processes for interactive systems throughout the development lifecycle. Directly applicable to the design of VR training interfaces and scenario authoring toolkits to ensure usability for non-developer educators and clinical instructors.

**ISO 9241-920:2009 — Ergonomics of Human-System Interaction: Guidance on Tactile and Haptic Interactions**
- URL: https://www.iso.org/standard/42904.html
- Provides recommendations for tactile and haptic hardware and software interactions, including virtual environments. Relevant to the design of the haptic feedback integration layer and force-feedback device calibration workflows.

**ISO/IEC 25010:2023 — Systems and Software Quality Requirements and Evaluation (SQuaRE)**
- URL: https://www.iso.org/standard/35733.html
- Defines the quality model for software products, including reliability, performance efficiency, and usability characteristics. Applicable to platform quality benchmarking and documentation of non-functional requirements.

**ISO/TR 9241-100:2023 — Ergonomics of Human-System Interaction: Overview of Software Ergonomic Standards**
- URL: https://www.iso.org/standard/84402.html
- Survey document mapping the full ISO 9241 series to application domains; useful for identifying which ergonomics sub-standards apply to VR simulation environments.

---

### IEEE Standards

**IEEE 1516-2025 — High Level Architecture (HLA): Framework and Rules**
- URL: https://standards.ieee.org/ieee/1516/6687/
- The primary standard for distributed simulation federation. HLA 4 (approved February 2025) provides improved security, cloud readiness, and scalability. Relevant to multi-user collaborative scenarios where simulation state must be federated across participants and with external exercise management systems. The Run-time Infrastructure (RTI) is the standard mechanism for synchronising shared simulation state.

**IEEE 1278.1-2012 — Distributed Interactive Simulation (DIS): Application Protocols**
- URL: https://standards.ieee.org/ieee/1278.1/4949/
- Defines Protocol Data Units (PDUs) exchanged between simulation nodes in a DIS network. Used primarily in military and defence simulation; relevant if the platform needs to federate with existing military simulation infrastructure (e.g., vehicle simulators, command-and-control systems).

**IEEE 1278.2-2015 — Distributed Interactive Simulation: Communication Services and Profiles**
- URL: https://webstore.ansi.org/standards/ieee/ieee12782015
- Companion to IEEE 1278.1; defines the network communication layer for DIS exercises.

**IEEE 9274.1.1-2023 — Experience API (xAPI) 2.0**
- URL: https://www.adlnet.gov/experience-api/
- The IEEE-ratified version of the xAPI specification (previously known as Tin Can API), standardising how learning statements (Actor, Verb, Object) are communicated between simulation environments and Learning Record Stores (LRS). Supports tracking of VR simulation sessions, mobile learning, serious games, and real-world activities in a single unified record format.

---

### W3C & IETF Standards

**WebXR Device API — W3C Candidate Recommendation Draft (2025)**
- URL: https://www.w3.org/TR/webxr/
- Provides browser-level APIs for VR and AR device access, enabling web-based simulation delivery without a native app install. Supported in Chrome 79+, Edge, Samsung Internet, and Safari for visionOS. Relevant for flat-screen fallback mode and browser-accessible training scenarios.

**WebXR Augmented Reality Module — Level 1 (W3C)**
- URL: https://www.w3.org/TR/webxr-ar-module-1/
- Extends WebXR for AR/passthrough functionality; relevant to mixed-reality overlay scenarios on physical manikins.

**RFC 7519 — JSON Web Tokens (JWT)**
- URL: https://datatracker.ietf.org/doc/html/rfc7519
- Used by LTI 1.3 and xAPI for secure token-based authentication between the training platform and LMS. Required for implementing LTI launch and grade passback.

**RFC 6749 — OAuth 2.0 Authorization Framework**
- URL: https://datatracker.ietf.org/doc/html/rfc6749
- Underpins LTI 1.3 and OpenID Connect authentication flows; required for secure SSO integration with institutional identity providers.

---

### Data Model & API Specifications

**OpenXR 1.1 — Khronos Group**
- URL: https://www.khronos.org/openxr/
- Specification: https://registry.khronos.org/OpenXR/specs/1.1/html/xrspec.html
- The primary royalty-free open standard for XR runtime access. Provides a unified API for interacting with VR/AR headsets, controllers, and tracking systems across Meta Quest, Valve Index, Pico, PlayStation VR2, Varjo, and HTC Vive. OpenXR 1.1 (released April 2024) promotes widely used extensions into core and commits to an annual release cycle. Using OpenXR ensures the platform is hardware-agnostic across the full XR ecosystem.

**SCORM 1.2 / SCORM 2004 — ADL**
- URL: https://adlnet.gov/projects/scorm/
- Sharable Content Object Reference Model; the dominant legacy eLearning packaging and runtime standard. Required for compatibility with the majority of enterprise LMS platforms (Moodle, Cornerstone, SAP SuccessFactors, Blackboard). Defines the content packaging format and JavaScript runtime API for completion/score reporting.

**xAPI (Experience API) / IEEE 9274.1.1-2023 — ADL Initiative**
- URL: https://xapi.com/
- GitHub spec: https://github.com/adlnet/xAPI-Spec
- Supersedes SCORM for simulation contexts; supports rich granular tracking (individual procedural steps, gaze events, decision points) that SCORM cannot express. Requires a Learning Record Store (LRS) rather than a traditional LMS for data storage.

**cmi5 — AICC / ADL**
- URL: https://aicc.github.io/CMI-5_Spec_Current/
- An xAPI profile that bridges SCORM content packaging conventions with xAPI's rich tracking. Defines launch, authorisation, and reporting rules for LMS-initiated simulation sessions. Particularly suited to blended training programmes combining online modules with simulator practice, as it allows correlation between theoretical test performance and simulation outcomes.

**LTI 1.3 (Learning Tools Interoperability) — 1EdTech (IMS Global)**
- URL: https://www.imsglobal.org/spec/lti/v1p3
- Enables the simulation platform to be launched directly from a host LMS without a separate login, passing learner identity, role, and context via signed JWT. LTI Advantage services (Names & Role Provisioning, Deep Linking, Assignment & Grade Services) support grade passback and roster synchronisation.

**OpenAPI 3.1 — OpenAPI Initiative**
- URL: https://spec.openapis.org/oas/v3.1.0
- Recommended specification for documenting the platform's REST API, enabling third-party integrations (content publishers, analytics consumers, LMS connectors) to be built against a machine-readable contract.

---

### Security & Authentication Standards

**OAuth 2.0 / OpenID Connect (OIDC)**
- URL: https://openid.net/connect/
- OIDC provides identity layer over OAuth 2.0 for user authentication via institutional identity providers (Okta, Azure AD, Google Workspace). Required for SSO integration with hospital systems, universities, and enterprise HR platforms.

**OWASP Application Security Verification Standard (ASVS) 4.0**
- URL: https://owasp.org/www-project-application-security-verification-standard/
- Provides a framework of security requirements for verifying the security of web applications. Relevant to the platform's web dashboard, LMS connector endpoints, and content marketplace APIs.

**SOC 2 Type 2**
- No single specification URL; audited against AICPA TSC framework
- Enterprise healthcare and defence customers will require SOC 2 Type 2 attestation before procurement. Informs data handling, access control, encryption, and audit-logging design decisions.

**GDPR (Regulation (EU) 2016/679)**
- URL: https://gdpr.eu/
- Training platforms collecting biometric data (gaze tracking, haptic interaction data, voice recordings) from EU-based learners must comply with GDPR. Key implications: data minimisation, lawful basis for processing, right to erasure, and data processor agreements with institutions.

**HIPAA (45 CFR Parts 160 and 164) — US**
- URL: https://www.hhs.gov/hipaa/
- Healthcare simulation platforms processing Protected Health Information (PHI) — e.g., patient-linked performance records — must implement HIPAA-compliant data handling, including access controls, audit logs, and Business Associate Agreements with healthcare institution clients.

---

### MCP Server Specifications

Model Context Protocol (MCP) is relevant to this project for an AI coaching and adaptive feedback layer. An MCP server could expose simulation session telemetry as context to an LLM-powered coaching agent, enabling real-time or post-session natural language feedback generation.

**Model Context Protocol — Anthropic**
- URL: https://modelcontextprotocol.io/
- Open protocol for connecting LLMs to external data sources and tools. A simulation platform MCP server could expose: current scenario state, learner action history, competency framework definitions, and session performance metrics as context for an AI coaching agent generating personalised debriefing summaries or adaptive difficulty decisions.

---

## Similar Products — Developer Documentation & APIs

### Osso VR
- **Description:** Market-leading surgical VR training platform with 120+ procedure modules across 10+ specialties, haptic feedback, and the Osso Loop learning analytics platform.
- **API Documentation:** Not publicly available; enterprise customers access via direct integration agreement.
- **SDKs/Libraries:** No public SDK documented.
- **Developer Guide:** https://www.ossovr.com/ (enterprise contact required)
- **Standards:** Proprietary runtime; Meta Quest native delivery
- **Authentication:** Enterprise SSO (Okta / Azure AD assumed based on hospital deployments)

### FundamentalVR (Fundamental Surgery)
- **Description:** Haptic surgical simulation platform with the Surgical Haptic Intelligence Engine (SHIE), supporting minimally invasive surgery, endovascular, ophthalmology, and neurosurgery.
- **API Documentation:** Not publicly documented; integration via Unity/Unreal plugin.
- **SDKs/Libraries:** Unity plugin; Unreal Engine plugin; HaptX SDK 3.0 integration
- **Developer Guide:** https://fundamentalsurgery.com/
- **Standards:** Equipment-agnostic; OpenXR-compatible headsets; HaptX Gloves G1 support
- **Authentication:** Enterprise (contact required)

### Oxford Medical Simulation (OMS)
- **Description:** Evidence-based clinical VR and flat-screen simulation platform with 200+ scenarios, AI voice interaction, and accreditation-aligned analytics.
- **API Documentation:** Not publicly available.
- **SDKs/Libraries:** No public SDK; Meta Quest native app.
- **Developer Guide:** https://oxfordmedicalsimulation.com/platform/
- **Standards:** Meta Quest OpenXR runtime; Mac/Windows flat-screen delivery
- **Authentication:** Institutional SSO

### Lumeto InvolveXR
- **Description:** Healthcare VR training platform with AI virtual patients, no-code scenario customisation, and real-time action-level performance checklists.
- **API Documentation:** Not publicly available; LMS integration via standard connectors.
- **SDKs/Libraries:** LMS integration connectors (xAPI/SCORM); enterprise data system connectors
- **Developer Guide:** https://lumeto.com/
- **Standards:** xAPI / SCORM LMS integration; Meta Quest and PC VR delivery
- **Authentication:** LMS-based launch (LTI implied); enterprise SSO

### Strivr
- **Description:** Enterprise VR training platform with 100+ data points per second behavioural analytics, centralised headset fleet management, and 1.5M+ session dataset.
- **API Documentation:** Not publicly available.
- **SDKs/Libraries:** LMS and MDM connectors; analytics API (enterprise only)
- **Developer Guide:** https://www.strivr.com/platform
- **Standards:** SCORM/xAPI LMS integration; SOC 2 Type 2 certified; CCPA compliant
- **Authentication:** SSO (Okta / Azure AD); OAuth 2.0

### PIXO VR
- **Description:** Four-component enterprise VR training platform (Create / Hub / Control / Train) covering content authoring, learner delivery, programme management, and live session facilitation.
- **API Documentation:** Not publicly available.
- **SDKs/Libraries:** PIXO Create authoring tool; LMS and MDM connectors
- **Developer Guide:** https://pixovr.com/
- **Standards:** xAPI/SCORM LMS integration; enterprise MDM integration
- **Authentication:** SSO and role-based access control

### 3D Systems OpenHaptics Toolkit
- **Description:** Developer SDK for integrating Touch, Touch X, and Phantom Premium haptic devices into simulation applications, supporting Unity and Unreal Engine.
- **API Documentation:** https://www.3dsystems.com/haptics-devices/openhaptics
- **SDKs/Libraries:** OpenHaptics Toolkit 3.5.0; Unity plugin; Unreal Engine plugin; C++ API
- **Developer Guide:** https://s3.amazonaws.com/dl.3dsystems.com/binaries/Sensable/OH/3.5/OpenHaptics_Toolkit_API_Reference_Guide.pdf
- **Standards:** OpenGL-patterned API; physics/dynamics engine integration hooks
- **Authentication:** License key (hardware dongle)

### HaptX SDK 3.0
- **Description:** Developer SDK for HaptX Gloves G1, enabling finger-level haptic feedback in Unity and Unreal Engine VR applications, including multi-user haptic collaboration.
- **API Documentation:** https://haptx.com/sdk/
- **SDKs/Libraries:** Unity plugin; Unreal Engine plugin; low-level C++ API for custom engines
- **Developer Guide:** https://haptx.com/sdk/
- **Standards:** Unity XR Interaction Toolkit compatible; OpenXR-compatible headset pairing
- **Authentication:** Hardware licence tied to Gloves G1 serial number

### NVIDIA PhysX 5 / Flex SDK
- **Description:** GPU-accelerated physics simulation SDK supporting rigid-body, soft-body (finite element), fluid, cloth, and inflatable simulation. PhysX 5 incorporates former NVIDIA Flex capabilities.
- **API Documentation:** https://nvidia-omniverse.github.io/PhysX/physx/5.5.1/index.html
- **SDKs/Libraries:** PhysX 5 C++ SDK; Unity PhysX integration (built-in); Unreal Engine PhysX/Chaos integration; Python bindings via Omniverse
- **Developer Guide:** https://developer.nvidia.com/physx-sdk
- **Standards:** Open-source (BSD 3-clause) via GitHub: https://github.com/NVIDIA-Omniverse/PhysX
- **Authentication:** None (open source)

### ADL xAPI Reference Implementation (LRS)
- **Description:** The ADL Network's open-source Learning Record Store reference implementation, providing a compliant xAPI endpoint for storing and querying simulation session data.
- **API Documentation:** https://www.adlnet.gov/experience-api/
- **SDKs/Libraries:** xAPI-Spec on GitHub: https://github.com/adlnet/xAPI-Spec; SCORM Cloud LRS (commercial): https://rusticisoftware.com/products/scorm-cloud/
- **Developer Guide:** https://xapi.com/overview/
- **Standards:** IEEE 9274.1.1-2023 (xAPI 2.0); cmi5 profile compatible
- **Authentication:** OAuth 2.0 or HTTP Basic Auth per xAPI specification

---

## Notes

**Emerging standard: IEEE 1516-2025 (HLA 4)**
HLA 4 is newly approved (February 2025) and its adoption in commercial simulation platforms is still emerging. The RTI vendor ecosystem (Pitch Technologies, MAK Technologies, Portico open-source) needs to be evaluated for compatibility with HLA 4 before committing to it as the multi-user federation layer. For most training use cases, a simpler WebSocket-based server-authoritative state synchronisation approach will be sufficient and more maintainable than a full HLA RTI.

**Gap: No open simulation scenario interchange format**
No ISO, IEEE, or W3C standard exists for describing training simulation scenarios (procedure steps, complication events, branching logic, competency mappings) in an interoperable format. The closest analogues are IMS QTI (question-and-test interoperability, for assessment items) and DITA (structured documentation). An open JSON Schema or XML schema for simulation scenarios would be a valuable open-source contribution that could drive ecosystem adoption.

**Gap: Haptic device abstraction**
No industry standard API exists above the vendor-specific OpenHaptics and HaptX SDKs. A platform-level haptic abstraction layer (analogous to OpenXR for visual rendering) would allow scenarios to specify force-feedback requirements declaratively and have those requests resolved to whichever haptic device is attached at runtime.

**OSHA VR training accreditation**
OSHA does not currently have a formal standard or accreditation pathway for VR simulation as a substitute for hands-on training in safety-critical procedures. Platforms targeting industrial safety should monitor OSHA guidance updates and engage directly with OSHA compliance officers during product validation. The same gap exists for EASA (aviation) and IMO (maritime) domains.
