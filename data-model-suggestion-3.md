# Data Model Suggestion 3: Hybrid Relational + JSONB Model (PostgreSQL)

## Approach

A PostgreSQL schema that keeps core entities (users, organisations, sessions, assessments) in normalised relational tables while using JSONB columns for inherently flexible, nested, or polymorphic data -- scenario graph definitions, complication injection rules, telemetry payloads, competency framework hierarchies, and AI model configurations. This gives the referential integrity and query power of a relational database where it matters most, with the schema-flexibility of a document store where rigid table structures would create excessive joins or constant migrations.

## Why This Suits the Domain

Simulation-based training platforms have a split personality in their data:

- **Rigid, queryable, auditable data:** Who trained, when, what score they got, which competencies were assessed, which organisation they belong to. This data feeds regulatory reports, certification workflows, and cohort analytics. It demands relational integrity.
- **Flexible, deeply nested, rapidly evolving data:** Scenario graph structures (arbitrary branching trees with polymorphic node types), complication injection rule sets, physics configuration parameters, haptic profiles, AI prompt templates, and VR device capability matrices. These structures vary by domain (surgery vs. industrial safety vs. defence), evolve as authoring features mature, and are consumed as opaque documents by the simulation engine.

The hybrid approach avoids the worst of both worlds: you don't force polymorphic scenario data into a rigid table structure (which leads to dozens of nullable columns or an EAV anti-pattern), and you don't sacrifice referential integrity on core entities by going full document store.

## Trade-offs

**Strengths:** Single database engine to operate; JSONB columns with GIN indexes support fast containment queries (`@>`, `?`, `?|`); scenario definitions can evolve without schema migrations; relational constraints protect assessment and certification data integrity; PostgreSQL JSONB is battle-tested in production at scale.

**Weaknesses:** JSONB data lacks database-enforced constraints (must be validated at the application layer or via CHECK constraints with jsonb_typeof); deeply nested JSONB queries can be harder to optimise; developers must know when to "promote" a JSONB field to a proper column as query patterns stabilise; JSONB updates rewrite the entire column value (no in-place partial update in standard PostgreSQL).

**Migration path:** Start here. As specific JSONB structures stabilise, promote frequently queried fields to dedicated columns using `ALTER TABLE ... ADD COLUMN ... GENERATED ALWAYS AS` (computed columns) or explicit migrations. If event-sourcing becomes necessary for audit, layer it on top of this schema.

---

## Schema Definition

```sql
-- ============================================================
-- ORGANISATION & USER MANAGEMENT
-- Fully relational -- these are stable, heavily queried entities.
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('hospital','military','industrial','corporate','academic')),
    parent_org_id   UUID REFERENCES organisations(id),
    settings        JSONB NOT NULL DEFAULT '{}',
    -- settings example: {"default_fidelity": "high", "lrs_endpoint": "https://...", "branding": {...}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organisations_parent ON organisations(parent_org_id);
CREATE INDEX idx_organisations_type ON organisations(org_type);
CREATE INDEX idx_organisations_settings ON organisations USING GIN(settings);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL CHECK (role IN ('learner','instructor','author','admin','observer')),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    profile         JSONB NOT NULL DEFAULT '{}',
    -- profile example: {"specialisation": "orthopaedic_surgery", "certifications": [...], "vr_preferences": {...}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_profile ON users USING GIN(profile);

CREATE TABLE cohorts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    start_date      DATE,
    end_date        DATE,
    config          JSONB NOT NULL DEFAULT '{}',
    -- config example: {"target_competencies": ["PC-3","MK-2"], "required_scenarios": [...]}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE cohort_members (
    cohort_id       UUID NOT NULL REFERENCES cohorts(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (cohort_id, user_id)
);

-- ============================================================
-- COMPETENCY FRAMEWORKS
-- Relational core with JSONB for framework-specific metadata.
-- ============================================================

CREATE TABLE competency_frameworks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    version         VARCHAR(50) NOT NULL,
    domain          VARCHAR(100) NOT NULL,
    standard_body   VARCHAR(255),
    description     TEXT,
    framework_definition JSONB NOT NULL DEFAULT '{}',
    -- Entire hierarchical framework tree stored as JSONB.
    -- Allows different frameworks (ACGME, OSHA, NATO) to have different
    -- structures without forcing a single relational hierarchy.
    -- Example:
    -- {
    --   "categories": [
    --     {
    --       "code": "PC",
    --       "name": "Patient Care",
    --       "competencies": [
    --         {"code": "PC-1", "name": "...", "levels": 5, "descriptors": {...}},
    --         {"code": "PC-2", ...}
    --       ]
    --     }
    --   ]
    -- }
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_frameworks_domain ON competency_frameworks(domain);
CREATE INDEX idx_frameworks_def ON competency_frameworks USING GIN(framework_definition);

-- Flattened competency reference for FK relationships from assessments.
-- This table is derived from framework_definition and kept in sync.
CREATE TABLE competencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework_id    UUID NOT NULL REFERENCES competency_frameworks(id) ON DELETE CASCADE,
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    parent_code     VARCHAR(50),
    proficiency_levels INTEGER NOT NULL DEFAULT 5,
    UNIQUE (framework_id, code)
);

CREATE INDEX idx_competencies_framework ON competencies(framework_id);

-- ============================================================
-- SCENARIO AUTHORING
-- Scenario metadata is relational; the scenario graph, physics
-- config, and complication rules are JSONB.
-- ============================================================

CREATE TABLE scenarios (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    domain          VARCHAR(100) NOT NULL,
    difficulty_base INTEGER NOT NULL CHECK (difficulty_base BETWEEN 1 AND 10),
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft'
                    CHECK (status IN ('draft','review','published','archived')),
    author_id       UUID NOT NULL REFERENCES users(id),
    organisation_id UUID REFERENCES organisations(id),
    estimated_duration_minutes INTEGER,
    max_participants INTEGER NOT NULL DEFAULT 1,
    fidelity_level  VARCHAR(30) NOT NULL DEFAULT 'standard'
                    CHECK (fidelity_level IN ('low','standard','high','ultra')),

    -- The entire scenario graph as JSONB.
    -- This is the primary authoring artifact -- a directed graph of nodes and edges.
    scenario_graph  JSONB NOT NULL DEFAULT '{"nodes":[],"edges":[]}',
    -- Example:
    -- {
    --   "nodes": [
    --     {"id": "uuid", "type": "start", "title": "Begin procedure", "is_critical": false},
    --     {"id": "uuid", "type": "action", "title": "Identify anatomy", "is_critical": true,
    --      "time_limit_sec": 120, "scoring_rubric": {...}},
    --     {"id": "uuid", "type": "decision", "title": "Choose approach", "options": [...]},
    --     {"id": "uuid", "type": "end", "title": "Procedure complete"}
    --   ],
    --   "edges": [
    --     {"from": "uuid", "to": "uuid", "condition": "default"},
    --     {"from": "uuid", "to": "uuid", "condition": {"type": "score_above", "value": 0.8}}
    --   ]
    -- }

    -- Complication injection rules as JSONB array.
    complications   JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"id": "uuid", "name": "Arterial bleeding", "trigger": "performance",
    --    "severity": 4, "conditions": {"score_below": 0.6, "after_node": "uuid"},
    --    "inject_at_node": "uuid"},
    --   {"id": "uuid", "name": "Equipment malfunction", "trigger": "time",
    --    "severity": 2, "conditions": {"after_minutes": 10}}
    -- ]

    -- Physics and haptic configuration for this scenario.
    physics_config  JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "tissue_resistance": {"liver": 0.45, "gallbladder": 0.3},
    --   "fluid_viscosity": 0.8,
    --   "haptic_profiles": {
    --     "incision": {"force_curve": [...], "frequency": 300},
    --     "suture": {"force_curve": [...], "frequency": 150}
    --   },
    --   "fallback_mode": "prebaked_deformation"
    -- }

    -- Competency mapping stored as JSONB for flexible weighting.
    competency_map  JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"competency_code": "PC-3", "weight": 1.0}, {"competency_code": "MK-2", "weight": 0.7}]

    -- Asset references.
    asset_references JSONB NOT NULL DEFAULT '[]',
    -- Example: [{"asset_id": "uuid", "placement": "operating_table"}, ...]

    tags            TEXT[],
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ
);

CREATE INDEX idx_scenarios_domain ON scenarios(domain);
CREATE INDEX idx_scenarios_status ON scenarios(status);
CREATE INDEX idx_scenarios_author ON scenarios(author_id);
CREATE INDEX idx_scenarios_tags ON scenarios USING GIN(tags);
CREATE INDEX idx_scenarios_graph ON scenarios USING GIN(scenario_graph);
CREATE INDEX idx_scenarios_complications ON scenarios USING GIN(complications);
CREATE INDEX idx_scenarios_competency_map ON scenarios USING GIN(competency_map);

CREATE TABLE scenario_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    snapshot        JSONB NOT NULL,  -- full scenario state at this version
    change_summary  TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (scenario_id, version_number)
);

-- ============================================================
-- ASSET LIBRARY
-- Relational with JSONB metadata per asset type.
-- ============================================================

CREATE TABLE asset_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    asset_type      VARCHAR(50) NOT NULL
                    CHECK (asset_type IN ('3d_model','texture','audio','animation','physics_preset','haptic_profile')),
    file_path       VARCHAR(1024) NOT NULL,
    file_size_bytes BIGINT,
    content_hash    VARCHAR(128),
    tags            TEXT[],
    licence         VARCHAR(100),
    -- Type-specific metadata avoids a polymorphic table structure.
    asset_metadata  JSONB NOT NULL DEFAULT '{}',
    -- 3d_model example: {"format": "glTF", "poly_count": 50000, "lod_levels": 3}
    -- haptic_profile example: {"device": "touch_x", "force_range": [0.0, 3.3], "channels": 6}
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_type ON asset_library(asset_type);
CREATE INDEX idx_assets_tags ON asset_library USING GIN(tags);
CREATE INDEX idx_assets_metadata ON asset_library USING GIN(asset_metadata);

-- ============================================================
-- TRAINING SESSIONS
-- Relational session record with JSONB for runtime config and telemetry.
-- ============================================================

CREATE TABLE training_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id),
    scenario_version INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_progress'
                    CHECK (status IN ('in_progress','completed','aborted','paused')),
    adaptive_difficulty_enabled BOOLEAN NOT NULL DEFAULT true,
    fidelity_level  VARCHAR(30) NOT NULL DEFAULT 'standard',
    -- Runtime configuration snapshot (frozen at session start).
    runtime_config  JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "physics_quality": "high",
    --   "haptic_enabled": true,
    --   "ai_models": {"adaptive": "model-v2.3", "virtual_patient": "vp-v1.1"},
    --   "server_instance": "sim-server-us-east-07",
    --   "network_mode": "server_authoritative"
    -- }
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_scenario ON training_sessions(scenario_id);
CREATE INDEX idx_sessions_status ON training_sessions(status);
CREATE INDEX idx_sessions_started ON training_sessions(started_at);

CREATE TABLE session_participants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(30) NOT NULL DEFAULT 'trainee'
                    CHECK (role IN ('trainee','instructor','observer')),
    device_info     JSONB NOT NULL DEFAULT '{}',
    -- Example: {"device": "meta_quest_3", "firmware": "62.0", "controllers": "touch_plus",
    --           "haptic_capable": true, "tracking_quality": "6dof"}
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    left_at         TIMESTAMPTZ,
    UNIQUE (session_id, user_id)
);

CREATE INDEX idx_participants_session ON session_participants(session_id);
CREATE INDEX idx_participants_user ON session_participants(user_id);

-- ============================================================
-- SESSION EVENTS & TELEMETRY
-- Relational event log with JSONB payload for type-specific data.
-- ============================================================

CREATE TABLE session_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id) ON DELETE CASCADE,
    participant_id  UUID NOT NULL REFERENCES session_participants(id),
    event_type      VARCHAR(50) NOT NULL,
    node_id         VARCHAR(100),  -- references scenario_graph node id
    event_timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    -- All type-specific event data in JSONB.
    event_data      JSONB NOT NULL DEFAULT '{}',
    -- action_performed example:
    --   {"action": "incision", "duration_ms": 3400, "accuracy": 0.87,
    --    "position": {"x": 12.3, "y": 5.1, "z": -2.0}, "tool_used": "scalpel_10"}
    -- complication_injected example:
    --   {"complication_id": "uuid", "severity": 4, "trigger_reason": "performance_low"}
    -- ai_coaching example:
    --   {"coaching_type": "corrective", "message": "...", "model_id": "uuid", "latency_ms": 145}
    -- difficulty_adjusted example:
    --   {"previous": 6, "new": 7, "reason": "rolling_score_above_threshold", "rolling_score": 0.92}
    score_delta     REAL
);

CREATE INDEX idx_session_events_session ON session_events(session_id, event_timestamp);
CREATE INDEX idx_session_events_type ON session_events(event_type);
CREATE INDEX idx_session_events_data ON session_events USING GIN(event_data);

-- High-frequency telemetry in a partitioned table.
-- JSONB payload allows different telemetry types without schema changes.
CREATE TABLE session_telemetry (
    id              BIGSERIAL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    telemetry_type  VARCHAR(30) NOT NULL,
    captured_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    payload         JSONB NOT NULL,
    -- controller example: {"hand": "right", "pos": [12.3, 5.1, -2.0], "rot": [0,0,0,1],
    --                      "trigger": 0.8, "grip": 0.2, "velocity": [0.1, -0.3, 0.0]}
    -- gaze example: {"fixation": [10.1, 4.8, -1.5], "pupil_dilation": 4.2, "saccade_rate": 2.1}
    -- haptic example: {"force": [0.3, 0.1, 0.5], "device": "touch_x", "channel": 0}
    PRIMARY KEY (id, captured_at)
) PARTITION BY RANGE (captured_at);

CREATE TABLE session_telemetry_2026_q1 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-01-01') TO ('2026-04-01');
CREATE TABLE session_telemetry_2026_q2 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-04-01') TO ('2026-07-01');
CREATE TABLE session_telemetry_2026_q3 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-07-01') TO ('2026-10-01');
CREATE TABLE session_telemetry_2026_q4 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-10-01') TO ('2027-01-01');

CREATE INDEX idx_telemetry_session ON session_telemetry(session_id, captured_at);
CREATE INDEX idx_telemetry_payload ON session_telemetry USING GIN(payload);

-- ============================================================
-- ASSESSMENT & SCORING
-- Relational structure with JSONB for detailed evidence.
-- ============================================================

CREATE TABLE session_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id),
    participant_id  UUID NOT NULL REFERENCES session_participants(id),
    overall_score   REAL CHECK (overall_score BETWEEN 0 AND 100),
    passed          BOOLEAN,
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    assessed_by     UUID REFERENCES users(id),
    -- Detailed breakdown stored as JSONB.
    competency_scores JSONB NOT NULL DEFAULT '[]',
    -- Example:
    -- [
    --   {"competency_code": "PC-3", "score": 88.0, "level": 3,
    --    "evidence": ["Correct identification in 45s", "Clean dissection technique"]},
    --   {"competency_code": "MK-2", "score": 75.0, "level": 2,
    --    "evidence": ["Hesitation at anatomy identification", "Recovered with coaching"]}
    -- ]
    behavioural_signals JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "hesitation_count": 3, "avg_hesitation_ms": 2100,
    --   "economy_of_motion": 0.78,
    --   "gaze_dispersion": 0.45,
    --   "stress_indicators": {"controller_jitter": 0.12, "elevated_pace": false}
    -- }
    ai_analysis     JSONB NOT NULL DEFAULT '{}',
    -- Example:
    -- {
    --   "readiness_prediction": 0.72,
    --   "recommended_focus": ["PC-3 sub-competency: tissue handling"],
    --   "predicted_decay_date": "2026-09-15",
    --   "coaching_summary": "Learner shows strong procedural knowledge but..."
    -- }
    notes           TEXT
);

CREATE INDEX idx_assessments_participant ON session_assessments(participant_id);
CREATE INDEX idx_assessments_scores ON session_assessments USING GIN(competency_scores);

-- ============================================================
-- SKILL DECAY & SPACED REPETITION
-- ============================================================

CREATE TABLE skill_decay_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    competency_code VARCHAR(50) NOT NULL,
    framework_id    UUID NOT NULL REFERENCES competency_frameworks(id),
    current_level   INTEGER NOT NULL,
    predicted_decay_date DATE NOT NULL,
    confidence      REAL CHECK (confidence BETWEEN 0 AND 1),
    recommended_reassessment DATE,
    model_version   VARCHAR(50),
    prediction_inputs JSONB NOT NULL DEFAULT '{}',
    -- Example: {"last_score": 88, "sessions_count": 5, "days_since_last": 45, "trend": "stable"}
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_decay_user ON skill_decay_predictions(user_id);
CREATE INDEX idx_decay_reassessment ON skill_decay_predictions(recommended_reassessment);

-- ============================================================
-- xAPI / LRS INTEGRATION
-- JSONB statement storage mirrors the xAPI JSON format natively.
-- ============================================================

CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,
    actor_id        UUID NOT NULL REFERENCES users(id),
    verb_id         VARCHAR(255) NOT NULL,
    statement       JSONB NOT NULL,
    -- The complete xAPI statement JSON, stored as-is for LRS compatibility.
    -- Relational columns above allow efficient filtering without parsing JSONB.
    dispatched_to_lrs BOOLEAN NOT NULL DEFAULT false,
    dispatched_at   TIMESTAMPTZ,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_xapi_actor ON xapi_statements(actor_id);
CREATE INDEX idx_xapi_verb ON xapi_statements(verb_id);
CREATE INDEX idx_xapi_pending ON xapi_statements(dispatched_to_lrs) WHERE dispatched_to_lrs = false;
CREATE INDEX idx_xapi_statement ON xapi_statements USING GIN(statement);

-- ============================================================
-- CONTENT MARKETPLACE
-- ============================================================

CREATE TABLE marketplace_listings (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id),
    publisher_id    UUID NOT NULL REFERENCES users(id),
    price_cents     INTEGER NOT NULL DEFAULT 0,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    revenue_share_pct REAL NOT NULL DEFAULT 70.0,
    listing_status  VARCHAR(30) NOT NULL DEFAULT 'pending'
                    CHECK (listing_status IN ('pending','active','suspended','delisted')),
    listing_metadata JSONB NOT NULL DEFAULT '{}',
    -- Example: {"preview_images": [...], "demo_video_url": "...", "reviews_summary": {...}}
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_marketplace_status ON marketplace_listings(listing_status);

CREATE TABLE marketplace_purchases (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES marketplace_listings(id),
    buyer_org_id    UUID NOT NULL REFERENCES organisations(id),
    purchased_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    amount_cents    INTEGER NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    payment_details JSONB NOT NULL DEFAULT '{}'
    -- Example: {"payment_method": "stripe", "transaction_id": "pi_xxx", "invoice_url": "..."}
);

-- ============================================================
-- AI MODEL REGISTRY
-- ============================================================

CREATE TABLE ai_models (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    model_type      VARCHAR(50) NOT NULL
                    CHECK (model_type IN ('adaptive_difficulty','virtual_patient','skill_decay','behaviour_analysis','physics_calibration')),
    version         VARCHAR(50) NOT NULL,
    is_active       BOOLEAN NOT NULL DEFAULT true,
    config          JSONB NOT NULL DEFAULT '{}',
    -- Example: {"endpoint": "https://...", "temperature": 0.7, "max_tokens": 500,
    --           "system_prompt": "You are a surgical patient...", "safety_filters": {...}}
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_models_type ON ai_models(model_type);
```

## Key Design Decisions

1. **Scenario graph as JSONB:** The most important design choice. Scenario graphs are arbitrary directed graphs with polymorphic node types, domain-specific properties, and complex edge conditions. Modelling this relationally would require `scenario_nodes`, `scenario_edges`, `scenario_node_properties`, and `scenario_edge_conditions` tables -- generating 4+ JOINs for every graph load. A single JSONB column loads the entire graph in one read, which is exactly what the simulation engine needs. The GIN index on `scenario_graph` supports containment queries like "find all scenarios with a node of type 'complication'".

2. **Competency frameworks as JSONB + flattened reference table:** Different frameworks (ACGME, OSHA, NATO) have incompatible hierarchies. The full definition lives in `framework_definition` JSONB, while a flattened `competencies` table provides FK targets for assessment scoring.

3. **Session events with JSONB payload:** Event types are polymorphic (action performed, complication injected, AI coaching delivered, difficulty adjusted). Rather than separate tables per event type or a wide table with mostly-NULL columns, a common `event_type` discriminator plus a `event_data` JSONB column keeps the schema clean and extensible.

4. **Telemetry with JSONB payload:** Different telemetry types (controller, gaze, haptic, physiological) have different fields. JSONB avoids a union-type table while the GIN index supports queries like "find all telemetry where controller jitter exceeded threshold".

## Scalability Considerations

- **JSONB size limits:** PostgreSQL JSONB supports up to 255 MB per value via TOAST, but scenario graphs should stay under a few MB. Complex scenarios with thousands of nodes may need pagination or external storage with a reference.
- **Partial indexes:** For frequently filtered JSONB paths, create partial or expression indexes: `CREATE INDEX idx_scenario_critical_nodes ON scenarios USING GIN ((scenario_graph->'nodes')) WHERE status = 'published';`
- **JSONB validation:** Use application-layer JSON Schema validation (e.g. via AJV or Pydantic) to enforce structure on JSONB columns. Consider PostgreSQL CHECK constraints for critical invariants: `CHECK (jsonb_array_length(scenario_graph->'nodes') > 0)`.
- **Telemetry partitioning:** Quarterly partitions on `session_telemetry` balance partition count against data volume. Adjust to monthly for very high throughput.
- **Read performance:** Complex analytics queries that need to aggregate across JSONB fields should use materialised views refreshed on a schedule, avoiding repeated JSONB parsing in real-time dashboards.
