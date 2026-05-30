# Data Model Suggestion 1: Normalized Relational Model (PostgreSQL)

## Approach

A traditional third-normal-form (3NF+) relational schema in PostgreSQL. Every entity gets its own table with strict foreign keys, check constraints, and composite indexes. This is the most battle-tested pattern for transactional systems where data integrity is paramount -- exactly the requirement for a platform that records high-stakes competency assessments and training certifications.

## Why This Suits the Domain

Simulation-based training platforms manage deeply interrelated data: organisations contain cohorts of learners, learners attempt scenarios, scenarios reference competency frameworks, sessions produce granular performance events, and assessments feed into certification workflows. A normalized relational model enforces referential integrity at the database level, preventing orphaned records (e.g. a session referencing a deleted scenario) that could compromise audit trails. Competency assessment data used for medical credentialing or safety certification must be tamper-evident and queryable for regulatory reporting -- strengths of a well-indexed relational store.

## Trade-offs

**Strengths:** Strong consistency guarantees; mature tooling for backup, replication, and point-in-time recovery; straightforward regulatory audit queries; familiar to most development teams; excellent support for complex JOIN-heavy analytics.

**Weaknesses:** Deeply nested or polymorphic scenario definitions (branching trees, complication injection rules) become awkward to model relationally and may require many join tables. Schema migrations for rapidly evolving scenario formats can be painful. High-frequency telemetry ingestion (controller position at 90 Hz) may overwhelm row-level inserts without batching or partitioning.

**Migration path:** Can evolve toward Suggestion 3 (hybrid JSONB) by adding JSONB columns to specific tables without restructuring the core schema.

---

## Schema Definition

```sql
-- ============================================================
-- ORGANISATION & USER MANAGEMENT
-- ============================================================

CREATE TABLE organisations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    org_type        VARCHAR(50) NOT NULL CHECK (org_type IN ('hospital','military','industrial','corporate','academic')),
    parent_org_id   UUID REFERENCES organisations(id),
    metadata        JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_organisations_parent ON organisations(parent_org_id);
CREATE INDEX idx_organisations_type ON organisations(org_type);

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    email           VARCHAR(320) NOT NULL UNIQUE,
    display_name    VARCHAR(255) NOT NULL,
    role            VARCHAR(50) NOT NULL CHECK (role IN ('learner','instructor','author','admin','observer')),
    password_hash   VARCHAR(255),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_users_org ON users(organisation_id);
CREATE INDEX idx_users_role ON users(role);
CREATE INDEX idx_users_email ON users(email);

CREATE TABLE cohorts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    organisation_id UUID NOT NULL REFERENCES organisations(id),
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    start_date      DATE,
    end_date        DATE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_cohorts_org ON cohorts(organisation_id);

CREATE TABLE cohort_members (
    cohort_id       UUID NOT NULL REFERENCES cohorts(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (cohort_id, user_id)
);

-- ============================================================
-- COMPETENCY FRAMEWORKS
-- ============================================================

CREATE TABLE competency_frameworks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    version         VARCHAR(50) NOT NULL,
    domain          VARCHAR(100) NOT NULL,  -- 'surgery', 'industrial_safety', 'defence'
    standard_body   VARCHAR(255),           -- 'ACGME', 'OSHA', 'NATO STANAG'
    description     TEXT,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE competencies (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    framework_id    UUID NOT NULL REFERENCES competency_frameworks(id) ON DELETE CASCADE,
    parent_id       UUID REFERENCES competencies(id),
    code            VARCHAR(50) NOT NULL,
    name            VARCHAR(255) NOT NULL,
    description     TEXT,
    proficiency_levels INTEGER NOT NULL DEFAULT 5,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    UNIQUE (framework_id, code)
);

CREATE INDEX idx_competencies_framework ON competencies(framework_id);
CREATE INDEX idx_competencies_parent ON competencies(parent_id);

-- ============================================================
-- ASSETS & SCENARIO AUTHORING
-- ============================================================

CREATE TABLE asset_library (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    asset_type      VARCHAR(50) NOT NULL CHECK (asset_type IN ('3d_model','texture','audio','animation','physics_preset','haptic_profile')),
    file_path       VARCHAR(1024) NOT NULL,
    file_size_bytes BIGINT,
    content_hash    VARCHAR(128),
    tags            TEXT[],
    licence         VARCHAR(100),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_assets_type ON asset_library(asset_type);
CREATE INDEX idx_assets_tags ON asset_library USING GIN(tags);

CREATE TABLE scenarios (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    domain          VARCHAR(100) NOT NULL,
    difficulty_base INTEGER NOT NULL CHECK (difficulty_base BETWEEN 1 AND 10),
    version         INTEGER NOT NULL DEFAULT 1,
    status          VARCHAR(30) NOT NULL DEFAULT 'draft' CHECK (status IN ('draft','review','published','archived')),
    author_id       UUID NOT NULL REFERENCES users(id),
    organisation_id UUID REFERENCES organisations(id),
    estimated_duration_minutes INTEGER,
    max_participants INTEGER NOT NULL DEFAULT 1,
    fidelity_level  VARCHAR(30) NOT NULL DEFAULT 'standard' CHECK (fidelity_level IN ('low','standard','high','ultra')),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    published_at    TIMESTAMPTZ
);

CREATE INDEX idx_scenarios_domain ON scenarios(domain);
CREATE INDEX idx_scenarios_status ON scenarios(status);
CREATE INDEX idx_scenarios_author ON scenarios(author_id);

CREATE TABLE scenario_versions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    version_number  INTEGER NOT NULL,
    change_summary  TEXT,
    created_by      UUID NOT NULL REFERENCES users(id),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (scenario_id, version_number)
);

CREATE TABLE scenario_nodes (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    node_type       VARCHAR(50) NOT NULL CHECK (node_type IN ('start','action','decision','complication','checkpoint','end')),
    title           VARCHAR(255) NOT NULL,
    description     TEXT,
    sort_order      INTEGER NOT NULL DEFAULT 0,
    time_limit_sec  INTEGER,
    is_critical     BOOLEAN NOT NULL DEFAULT false
);

CREATE INDEX idx_scenario_nodes_scenario ON scenario_nodes(scenario_id);

CREATE TABLE scenario_edges (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    from_node_id    UUID NOT NULL REFERENCES scenario_nodes(id) ON DELETE CASCADE,
    to_node_id      UUID NOT NULL REFERENCES scenario_nodes(id) ON DELETE CASCADE,
    condition_type  VARCHAR(50) DEFAULT 'default',
    condition_value TEXT,
    weight          REAL DEFAULT 1.0
);

CREATE INDEX idx_scenario_edges_scenario ON scenario_edges(scenario_id);
CREATE INDEX idx_scenario_edges_from ON scenario_edges(from_node_id);

CREATE TABLE scenario_competency_map (
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    competency_id   UUID NOT NULL REFERENCES competencies(id) ON DELETE CASCADE,
    weight          REAL NOT NULL DEFAULT 1.0,
    PRIMARY KEY (scenario_id, competency_id)
);

CREATE TABLE scenario_assets (
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    asset_id        UUID NOT NULL REFERENCES asset_library(id),
    placement_context VARCHAR(100),
    PRIMARY KEY (scenario_id, asset_id)
);

CREATE TABLE complication_templates (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id) ON DELETE CASCADE,
    name            VARCHAR(255) NOT NULL,
    trigger_type    VARCHAR(50) NOT NULL CHECK (trigger_type IN ('time','performance','random','manual')),
    severity        INTEGER NOT NULL CHECK (severity BETWEEN 1 AND 5),
    description     TEXT,
    inject_at_node  UUID REFERENCES scenario_nodes(id)
);

CREATE INDEX idx_complications_scenario ON complication_templates(scenario_id);

-- ============================================================
-- TRAINING SESSIONS & TELEMETRY
-- ============================================================

CREATE TABLE training_sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    scenario_id     UUID NOT NULL REFERENCES scenarios(id),
    started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    ended_at        TIMESTAMPTZ,
    status          VARCHAR(30) NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress','completed','aborted','paused')),
    adaptive_difficulty_enabled BOOLEAN NOT NULL DEFAULT true,
    fidelity_level  VARCHAR(30) NOT NULL DEFAULT 'standard',
    server_instance VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_sessions_scenario ON training_sessions(scenario_id);
CREATE INDEX idx_sessions_status ON training_sessions(status);
CREATE INDEX idx_sessions_started ON training_sessions(started_at);

CREATE TABLE session_participants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id) ON DELETE CASCADE,
    user_id         UUID NOT NULL REFERENCES users(id),
    role            VARCHAR(30) NOT NULL DEFAULT 'trainee' CHECK (role IN ('trainee','instructor','observer')),
    joined_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    left_at         TIMESTAMPTZ,
    device_type     VARCHAR(50),
    UNIQUE (session_id, user_id)
);

CREATE INDEX idx_participants_session ON session_participants(session_id);
CREATE INDEX idx_participants_user ON session_participants(user_id);

CREATE TABLE session_events (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id) ON DELETE CASCADE,
    participant_id  UUID NOT NULL REFERENCES session_participants(id),
    event_type      VARCHAR(50) NOT NULL,
    node_id         UUID REFERENCES scenario_nodes(id),
    event_timestamp TIMESTAMPTZ NOT NULL DEFAULT now(),
    duration_ms     INTEGER,
    details         TEXT,
    score_delta     REAL
);

CREATE INDEX idx_session_events_session ON session_events(session_id);
CREATE INDEX idx_session_events_type ON session_events(event_type);
CREATE INDEX idx_session_events_ts ON session_events(event_timestamp);

-- Partitioned table for high-frequency telemetry (controller position, gaze, haptic)
CREATE TABLE session_telemetry (
    id              BIGSERIAL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    telemetry_type  VARCHAR(30) NOT NULL,  -- 'controller','gaze','haptic','physiological'
    captured_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    position_x      REAL,
    position_y      REAL,
    position_z      REAL,
    rotation_x      REAL,
    rotation_y      REAL,
    rotation_z      REAL,
    rotation_w      REAL,
    force_magnitude REAL,
    extra_values    REAL[],
    PRIMARY KEY (id, captured_at)
) PARTITION BY RANGE (captured_at);

-- Create monthly partitions (example)
CREATE TABLE session_telemetry_2026_01 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-01-01') TO ('2026-02-01');
CREATE TABLE session_telemetry_2026_02 PARTITION OF session_telemetry
    FOR VALUES FROM ('2026-02-01') TO ('2026-03-01');

CREATE INDEX idx_telemetry_session ON session_telemetry(session_id, captured_at);

-- ============================================================
-- ASSESSMENT & SCORING
-- ============================================================

CREATE TABLE session_assessments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID NOT NULL REFERENCES training_sessions(id),
    participant_id  UUID NOT NULL REFERENCES session_participants(id),
    overall_score   REAL CHECK (overall_score BETWEEN 0 AND 100),
    passed          BOOLEAN,
    assessed_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
    assessed_by     UUID REFERENCES users(id),  -- NULL = auto-assessed
    notes           TEXT
);

CREATE INDEX idx_assessments_participant ON session_assessments(participant_id);

CREATE TABLE competency_scores (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id   UUID NOT NULL REFERENCES session_assessments(id) ON DELETE CASCADE,
    competency_id   UUID NOT NULL REFERENCES competencies(id),
    score           REAL NOT NULL CHECK (score BETWEEN 0 AND 100),
    proficiency_level INTEGER,
    evidence_summary TEXT
);

CREATE INDEX idx_comp_scores_assessment ON competency_scores(assessment_id);
CREATE INDEX idx_comp_scores_competency ON competency_scores(competency_id);

CREATE TABLE skill_decay_predictions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    competency_id   UUID NOT NULL REFERENCES competencies(id),
    predicted_decay_date DATE NOT NULL,
    confidence      REAL CHECK (confidence BETWEEN 0 AND 1),
    recommended_reassessment DATE,
    model_version   VARCHAR(50),
    computed_at     TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_decay_user ON skill_decay_predictions(user_id);
CREATE INDEX idx_decay_reassessment ON skill_decay_predictions(recommended_reassessment);

-- ============================================================
-- xAPI / LRS INTEGRATION
-- ============================================================

CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,
    actor_id        UUID NOT NULL REFERENCES users(id),
    verb_id         VARCHAR(255) NOT NULL,
    object_type     VARCHAR(50) NOT NULL,
    object_id       VARCHAR(512) NOT NULL,
    result_score    REAL,
    result_success  BOOLEAN,
    result_duration INTERVAL,
    context_registration UUID,
    authority       VARCHAR(255),
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    voided          BOOLEAN NOT NULL DEFAULT false
);

CREATE INDEX idx_xapi_actor ON xapi_statements(actor_id);
CREATE INDEX idx_xapi_verb ON xapi_statements(verb_id);
CREATE INDEX idx_xapi_stored ON xapi_statements(stored_at);
CREATE INDEX idx_xapi_registration ON xapi_statements(context_registration);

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
    listing_status  VARCHAR(30) NOT NULL DEFAULT 'pending' CHECK (listing_status IN ('pending','active','suspended','delisted')),
    published_at    TIMESTAMPTZ,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_marketplace_status ON marketplace_listings(listing_status);
CREATE INDEX idx_marketplace_publisher ON marketplace_listings(publisher_id);

CREATE TABLE marketplace_purchases (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL REFERENCES marketplace_listings(id),
    buyer_org_id    UUID NOT NULL REFERENCES organisations(id),
    purchased_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    amount_cents    INTEGER NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD'
);

CREATE INDEX idx_purchases_listing ON marketplace_purchases(listing_id);
CREATE INDEX idx_purchases_org ON marketplace_purchases(buyer_org_id);

-- ============================================================
-- AI MODEL CONFIGURATION
-- ============================================================

CREATE TABLE ai_models (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    model_type      VARCHAR(50) NOT NULL CHECK (model_type IN ('adaptive_difficulty','virtual_patient','skill_decay','behaviour_analysis','physics_calibration')),
    version         VARCHAR(50) NOT NULL,
    endpoint_url    VARCHAR(1024),
    is_active       BOOLEAN NOT NULL DEFAULT true,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE ai_interaction_logs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    session_id      UUID REFERENCES training_sessions(id),
    model_id        UUID NOT NULL REFERENCES ai_models(id),
    interaction_type VARCHAR(50) NOT NULL,
    input_summary   TEXT,
    output_summary  TEXT,
    latency_ms      INTEGER,
    tokens_used     INTEGER,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_ai_logs_session ON ai_interaction_logs(session_id);
CREATE INDEX idx_ai_logs_model ON ai_interaction_logs(model_id);
```

## Scalability Considerations

- **Telemetry partitioning:** The `session_telemetry` table uses range partitioning by `captured_at`. At 90 Hz across multiple participants, a single session can generate millions of rows. Monthly partitions allow old telemetry to be archived or moved to cold storage without affecting query performance on recent data.
- **Read replicas:** Assessment and analytics queries (cohort comparisons, skill decay dashboards) should run against read replicas to avoid contending with write-heavy session ingestion.
- **Connection pooling:** With potentially hundreds of concurrent VR sessions, PgBouncer or similar connection pooling is essential.
- **Archival strategy:** Completed sessions older than a configurable retention period can be exported to Parquet files in object storage, with summary rows retained in the main database for longitudinal analytics.
