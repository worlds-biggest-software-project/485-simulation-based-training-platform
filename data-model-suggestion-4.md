# Data Model Suggestion 4: Graph Database + Time-Series Hybrid (Neo4j + TimescaleDB)

## Approach

A polyglot persistence architecture combining two specialty databases, each chosen for the data shape it handles best:

1. **Neo4j (graph database)** for scenario graph structures, competency framework hierarchies, learner-competency relationships, and the interconnected web of organisations, cohorts, users, scenarios, and assessments.
2. **TimescaleDB (time-series database on PostgreSQL)** for high-frequency session telemetry, session event streams, and temporal performance analytics.

A thin PostgreSQL instance serves as the system-of-record for transactional data (user accounts, marketplace purchases, xAPI statements) where ACID guarantees and relational integrity are essential.

## Why This Suits the Domain

Simulation-based training data is fundamentally a graph problem layered on top of a time-series problem:

**Graph relationships are everywhere:**
- A scenario IS a directed graph of nodes and edges with branching decision paths and complication injection points.
- Competency frameworks ARE hierarchical trees (ACGME milestones have categories, sub-competencies, and proficiency levels).
- Learner progress IS a web of connections: a learner BELONGS TO cohorts, ATTEMPTS scenarios, DEMONSTRATES competencies at specific levels, RECEIVES coaching, DECAYS in skills over time.
- Queries like "find all learners in cohort X who scored below threshold on competency PC-3 in scenarios involving tissue dissection" are natural graph traversals but require complex multi-table JOINs in relational databases.

**Time-series data dominates volume:**
- VR controller telemetry at 90 Hz across 6DoF generates ~500 data points per second per participant.
- Gaze tracking, haptic force feedback, and physiological signals add parallel streams.
- Session events form an ordered temporal sequence that feeds real-time adaptive difficulty and post-session analytics.
- Skill decay prediction requires time-series analysis of performance scores across sessions.

Neither a pure relational database nor a pure document store handles both of these shapes well simultaneously.

## Trade-offs

**Strengths:** Graph queries (pathfinding, pattern matching, hierarchical traversal) run orders of magnitude faster than equivalent SQL JOINs; scenario graphs are stored and queried in their natural form; TimescaleDB handles telemetry ingestion at rates that would overwhelm row-level PostgreSQL inserts; time-series compression reduces storage 10-20x; temporal aggregation functions (time_bucket, interpolate) are built-in; continuous aggregates pre-compute dashboard metrics.

**Weaknesses:** Operational complexity of running three database engines; development team needs Cypher expertise alongside SQL; cross-database transactions require application-level saga patterns; data synchronisation between Neo4j and PostgreSQL/TimescaleDB needs careful choreography; Neo4j's community edition has clustering limitations (enterprise licence required for production HA); testing and local development setup is heavier.

**Migration path:** Start with PostgreSQL + TimescaleDB extension (single engine) for the time-series layer and use PostgreSQL JSONB for graph-like scenario data. Migrate scenario graphs and competency frameworks to Neo4j when graph query complexity justifies the operational overhead. This allows incremental adoption.

---

## Neo4j Graph Schema

### Node Types and Properties

```cypher
// ============================================================
// ORGANISATION & USER NODES
// ============================================================

// Organisation node
CREATE CONSTRAINT org_id IF NOT EXISTS FOR (o:Organisation) REQUIRE o.id IS UNIQUE;

// Example node:
// (:Organisation {
//     id: "uuid",
//     name: "St Mary's Hospital",
//     org_type: "hospital",
//     settings: '{"default_fidelity": "high"}',
//     created_at: datetime()
// })

// User node
CREATE CONSTRAINT user_id IF NOT EXISTS FOR (u:User) REQUIRE u.id IS UNIQUE;
CREATE CONSTRAINT user_email IF NOT EXISTS FOR (u:User) REQUIRE u.email IS UNIQUE;

// (:User {
//     id: "uuid",
//     email: "dr.smith@hospital.org",
//     display_name: "Dr. Sarah Smith",
//     role: "learner",
//     is_active: true,
//     specialisation: "orthopaedic_surgery",
//     created_at: datetime()
// })

// Cohort node
CREATE CONSTRAINT cohort_id IF NOT EXISTS FOR (c:Cohort) REQUIRE c.id IS UNIQUE;

// (:Cohort {
//     id: "uuid",
//     name: "Surgical Residents 2026",
//     start_date: date("2026-01-15"),
//     end_date: date("2026-12-15")
// })

// ============================================================
// COMPETENCY FRAMEWORK NODES
// Graph structure is the natural representation for hierarchies.
// ============================================================

CREATE CONSTRAINT framework_id IF NOT EXISTS FOR (f:CompetencyFramework) REQUIRE f.id IS UNIQUE;
CREATE CONSTRAINT competency_id IF NOT EXISTS FOR (c:Competency) REQUIRE c.id IS UNIQUE;

// (:CompetencyFramework {
//     id: "uuid",
//     name: "ACGME General Surgery Milestones",
//     version: "2.0",
//     domain: "surgery",
//     standard_body: "ACGME"
// })

// (:Competency {
//     id: "uuid",
//     code: "PC-3",
//     name: "Tissue Handling and Dissection",
//     proficiency_levels: 5,
//     level_descriptors: ["Novice", "Advanced Beginner", "Competent", "Proficient", "Expert"]
// })

// ============================================================
// SCENARIO GRAPH NODES
// The scenario IS a graph -- Neo4j stores it in its native form.
// ============================================================

CREATE CONSTRAINT scenario_id IF NOT EXISTS FOR (s:Scenario) REQUIRE s.id IS UNIQUE;
CREATE CONSTRAINT scenario_node_id IF NOT EXISTS FOR (n:ScenarioNode) REQUIRE n.id IS UNIQUE;
CREATE CONSTRAINT complication_id IF NOT EXISTS FOR (c:Complication) REQUIRE c.id IS UNIQUE;

// (:Scenario {
//     id: "uuid",
//     title: "Laparoscopic Cholecystectomy - Critical View",
//     domain: "surgery",
//     difficulty_base: 6,
//     version: 3,
//     status: "published",
//     fidelity_level: "high",
//     estimated_duration_minutes: 45,
//     max_participants: 1,
//     physics_config: '{"tissue_resistance": {"liver": 0.45}}',
//     created_at: datetime()
// })

// (:ScenarioNode {
//     id: "uuid",
//     node_type: "action",       // start, action, decision, complication, checkpoint, end
//     title: "Identify cystic duct",
//     description: "Learner must identify and isolate the cystic duct",
//     is_critical: true,
//     time_limit_sec: 120,
//     sort_order: 3,
//     scoring_rubric: '{"accuracy_weight": 0.6, "speed_weight": 0.2, "safety_weight": 0.2}'
// })

// (:Complication {
//     id: "uuid",
//     name: "Unexpected arterial bleeding",
//     trigger_type: "performance",    // time, performance, random, manual
//     severity: 4,
//     trigger_conditions: '{"score_below": 0.6, "min_elapsed_sec": 60}'
// })

// ============================================================
// ASSESSMENT & AI NODES
// ============================================================

CREATE CONSTRAINT assessment_id IF NOT EXISTS FOR (a:Assessment) REQUIRE a.id IS UNIQUE;
CREATE CONSTRAINT session_id IF NOT EXISTS FOR (s:TrainingSession) REQUIRE s.id IS UNIQUE;
CREATE CONSTRAINT ai_model_id IF NOT EXISTS FOR (m:AIModel) REQUIRE m.id IS UNIQUE;

// (:TrainingSession {
//     id: "uuid",
//     status: "completed",
//     adaptive_difficulty_enabled: true,
//     fidelity_level: "high",
//     started_at: datetime(),
//     ended_at: datetime()
// })

// (:Assessment {
//     id: "uuid",
//     overall_score: 82.5,
//     passed: true,
//     assessed_at: datetime(),
//     readiness_prediction: 0.72
// })

// (:AIModel {
//     id: "uuid",
//     name: "Adaptive Difficulty v2.3",
//     model_type: "adaptive_difficulty",
//     version: "2.3",
//     is_active: true
// })

// ============================================================
// MARKETPLACE NODES
// ============================================================

CREATE CONSTRAINT listing_id IF NOT EXISTS FOR (l:MarketplaceListing) REQUIRE l.id IS UNIQUE;

// (:MarketplaceListing {
//     id: "uuid",
//     price_cents: 4999,
//     currency: "USD",
//     revenue_share_pct: 70.0,
//     listing_status: "active",
//     purchase_count: 0,
//     published_at: datetime()
// })
```

### Relationship Types

```cypher
// ============================================================
// ORGANISATION & USER RELATIONSHIPS
// ============================================================

// Organisational hierarchy
// (:Organisation)-[:PARENT_OF]->(:Organisation)
// (:User)-[:BELONGS_TO]->(:Organisation)
// (:User)-[:MEMBER_OF]->(:Cohort)
// (:Cohort)-[:OWNED_BY]->(:Organisation)

// ============================================================
// COMPETENCY FRAMEWORK RELATIONSHIPS
// The hierarchy is a first-class graph structure.
// ============================================================

// (:CompetencyFramework)-[:CONTAINS]->(:Competency)
// (:Competency)-[:PARENT_OF]->(:Competency)
// (:Competency)-[:PREREQUISITE_FOR]->(:Competency)

// ============================================================
// SCENARIO GRAPH RELATIONSHIPS
// Edges in the scenario directed graph become Neo4j relationships.
// ============================================================

// (:Scenario)-[:HAS_NODE]->(:ScenarioNode)
// (:ScenarioNode)-[:LEADS_TO {condition_type: "default", condition_value: null, weight: 1.0}]->(:ScenarioNode)
// (:ScenarioNode)-[:LEADS_TO {condition_type: "score_above", condition_value: "0.8", weight: 0.7}]->(:ScenarioNode)
// (:Scenario)-[:HAS_COMPLICATION]->(:Complication)
// (:Complication)-[:INJECTS_AT]->(:ScenarioNode)
// (:Scenario)-[:USES_ASSET {placement: "operating_table"}]->(:Asset)
// (:Scenario)-[:MAPS_TO {weight: 1.0}]->(:Competency)
// (:Scenario)-[:AUTHORED_BY]->(:User)

// ============================================================
// TRAINING SESSION RELATIONSHIPS
// ============================================================

// (:TrainingSession)-[:BASED_ON {scenario_version: 3}]->(:Scenario)
// (:User)-[:PARTICIPATED_IN {role: "trainee", device_type: "meta_quest_3"}]->(:TrainingSession)
// (:TrainingSession)-[:USED_MODEL]->(:AIModel)

// ============================================================
// ASSESSMENT RELATIONSHIPS
// ============================================================

// (:Assessment)-[:FOR_SESSION]->(:TrainingSession)
// (:Assessment)-[:ASSESSED_USER]->(:User)
// (:Assessment)-[:ASSESSED_BY]->(:User)  // instructor assessment, NULL = auto
// (:Assessment)-[:SCORED {score: 88.0, level: 3, evidence: ["..."]}]->(:Competency)

// ============================================================
// SKILL TRACKING RELATIONSHIPS
// ============================================================

// (:User)-[:CURRENT_LEVEL {level: 3, score: 88.0, assessed_at: datetime(),
//           decay_predicted: date("2026-09-15"), reassessment_due: date("2026-08-01")}]->(:Competency)

// ============================================================
// MARKETPLACE RELATIONSHIPS
// ============================================================

// (:MarketplaceListing)-[:LISTS]->(:Scenario)
// (:MarketplaceListing)-[:PUBLISHED_BY]->(:User)
// (:Organisation)-[:PURCHASED {amount_cents: 4999, purchased_at: datetime()}]->(:MarketplaceListing)
```

### Key Graph Queries

```cypher
// Find all learners in a cohort who are below proficiency level 3
// on any competency in the "Patient Care" category
MATCH (c:Cohort {id: $cohortId})<-[:MEMBER_OF]-(u:User)
MATCH (u)-[cl:CURRENT_LEVEL]->(comp:Competency)<-[:PARENT_OF*0..3]-(parent:Competency {code: "PC"})
WHERE cl.level < 3
RETURN u.display_name, comp.code, comp.name, cl.level, cl.score, cl.decay_predicted
ORDER BY cl.level ASC;

// Traverse a scenario graph to find all paths from start to end
MATCH path = (start:ScenarioNode {node_type: "start"})-[:LEADS_TO*]->(end:ScenarioNode {node_type: "end"})
WHERE EXISTS { MATCH (s:Scenario {id: $scenarioId})-[:HAS_NODE]->(start) }
RETURN path, length(path) AS steps,
       [n IN nodes(path) WHERE n.is_critical | n.title] AS critical_steps;

// Find scenarios that assess a specific competency and all its children
MATCH (comp:Competency {code: $compCode})<-[:PARENT_OF*0..5]-(ancestor)
MATCH (s:Scenario)-[:MAPS_TO]->(ancestor)
WHERE s.status = "published"
RETURN DISTINCT s.id, s.title, s.domain, s.difficulty_base;

// Recommend scenarios for a learner based on skill gaps
MATCH (u:User {id: $userId})-[cl:CURRENT_LEVEL]->(comp:Competency)
WHERE cl.level < comp.proficiency_levels - 1
WITH comp, cl.level AS current, comp.proficiency_levels AS target
MATCH (s:Scenario)-[m:MAPS_TO]->(comp)
WHERE s.status = "published" AND s.difficulty_base >= current AND s.difficulty_base <= current + 2
RETURN s.id, s.title, s.difficulty_base,
       collect({competency: comp.code, current_level: current, target_level: target}) AS gaps
ORDER BY size(gaps) DESC
LIMIT 10;

// Cohort readiness report: average proficiency across all mapped competencies
MATCH (c:Cohort {id: $cohortId})<-[:MEMBER_OF]-(u:User)-[cl:CURRENT_LEVEL]->(comp:Competency)
WITH comp, avg(cl.score) AS avg_score, avg(cl.level) AS avg_level,
     count(CASE WHEN cl.level < 3 THEN 1 END) AS at_risk_count,
     count(u) AS member_count
RETURN comp.code, comp.name, avg_score, avg_level, at_risk_count, member_count
ORDER BY avg_level ASC;
```

---

## TimescaleDB Schema (Time-Series Layer)

```sql
-- ============================================================
-- TimescaleDB runs as a PostgreSQL extension.
-- These tables handle high-frequency temporal data.
-- ============================================================

-- Enable TimescaleDB
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- ============================================================
-- SESSION EVENTS (ordered temporal stream)
-- ============================================================

CREATE TABLE session_events (
    time            TIMESTAMPTZ NOT NULL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    event_type      VARCHAR(50) NOT NULL,
    node_id         VARCHAR(100),
    duration_ms     INTEGER,
    score_delta     REAL,
    event_data      JSONB NOT NULL DEFAULT '{}'
);

SELECT create_hypertable('session_events', 'time');

CREATE INDEX idx_events_session ON session_events(session_id, time DESC);
CREATE INDEX idx_events_type ON session_events(event_type, time DESC);
CREATE INDEX idx_events_data ON session_events USING GIN(event_data);

-- ============================================================
-- HIGH-FREQUENCY TELEMETRY
-- Separate hypertables per telemetry type for optimal compression.
-- ============================================================

CREATE TABLE telemetry_controller (
    time            TIMESTAMPTZ NOT NULL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    hand            VARCHAR(5) NOT NULL,   -- 'left' or 'right'
    pos_x           REAL NOT NULL,
    pos_y           REAL NOT NULL,
    pos_z           REAL NOT NULL,
    rot_x           REAL NOT NULL,
    rot_y           REAL NOT NULL,
    rot_z           REAL NOT NULL,
    rot_w           REAL NOT NULL,
    trigger_val     REAL,
    grip_val        REAL,
    velocity_x      REAL,
    velocity_y      REAL,
    velocity_z      REAL
);

SELECT create_hypertable('telemetry_controller', 'time');

-- Compression policy: compress chunks older than 1 day
ALTER TABLE telemetry_controller SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'session_id, participant_id, hand',
    timescaledb.compress_orderby = 'time'
);

SELECT add_compression_policy('telemetry_controller', INTERVAL '1 day');

CREATE INDEX idx_ctrl_session ON telemetry_controller(session_id, time DESC);

CREATE TABLE telemetry_gaze (
    time            TIMESTAMPTZ NOT NULL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    fixation_x      REAL NOT NULL,
    fixation_y      REAL NOT NULL,
    fixation_z      REAL NOT NULL,
    pupil_dilation  REAL,
    saccade_rate    REAL,
    blink_rate      REAL
);

SELECT create_hypertable('telemetry_gaze', 'time');

ALTER TABLE telemetry_gaze SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'session_id, participant_id',
    timescaledb.compress_orderby = 'time'
);

SELECT add_compression_policy('telemetry_gaze', INTERVAL '1 day');

CREATE INDEX idx_gaze_session ON telemetry_gaze(session_id, time DESC);

CREATE TABLE telemetry_haptic (
    time            TIMESTAMPTZ NOT NULL,
    session_id      UUID NOT NULL,
    participant_id  UUID NOT NULL,
    device          VARCHAR(50) NOT NULL,
    channel         INTEGER NOT NULL,
    force_x         REAL NOT NULL,
    force_y         REAL NOT NULL,
    force_z         REAL NOT NULL,
    vibration_freq  REAL,
    vibration_amp   REAL
);

SELECT create_hypertable('telemetry_haptic', 'time');

ALTER TABLE telemetry_haptic SET (
    timescaledb.compress,
    timescaledb.compress_segmentby = 'session_id, participant_id, device',
    timescaledb.compress_orderby = 'time'
);

SELECT add_compression_policy('telemetry_haptic', INTERVAL '1 day');

-- ============================================================
-- CONTINUOUS AGGREGATES for dashboards
-- ============================================================

-- Controller motion smoothness (economy of motion metric)
CREATE MATERIALIZED VIEW cagg_motion_smoothness
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('10 seconds', time) AS bucket,
    session_id,
    participant_id,
    hand,
    avg(sqrt(velocity_x^2 + velocity_y^2 + velocity_z^2)) AS avg_speed,
    stddev(sqrt(velocity_x^2 + velocity_y^2 + velocity_z^2)) AS speed_jitter,
    count(*) AS sample_count
FROM telemetry_controller
GROUP BY bucket, session_id, participant_id, hand;

SELECT add_continuous_aggregate_policy('cagg_motion_smoothness',
    start_offset => INTERVAL '1 hour',
    end_offset => INTERVAL '10 seconds',
    schedule_interval => INTERVAL '30 seconds'
);

-- Gaze fixation stability (attention/stress indicator)
CREATE MATERIALIZED VIEW cagg_gaze_stability
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('10 seconds', time) AS bucket,
    session_id,
    participant_id,
    avg(pupil_dilation) AS avg_pupil_dilation,
    stddev(fixation_x) + stddev(fixation_y) + stddev(fixation_z) AS gaze_dispersion,
    avg(saccade_rate) AS avg_saccade_rate,
    avg(blink_rate) AS avg_blink_rate
FROM telemetry_gaze
GROUP BY bucket, session_id, participant_id;

SELECT add_continuous_aggregate_policy('cagg_gaze_stability',
    start_offset => INTERVAL '1 hour',
    end_offset => INTERVAL '10 seconds',
    schedule_interval => INTERVAL '30 seconds'
);

-- Performance score trend over sessions (for skill decay prediction)
CREATE MATERIALIZED VIEW cagg_performance_trend
WITH (timescaledb.continuous) AS
SELECT
    time_bucket('1 day', time) AS bucket,
    participant_id,
    count(*) FILTER (WHERE event_type = 'checkpoint_reached') AS checkpoints_hit,
    avg(score_delta) AS avg_score_delta,
    sum(duration_ms) AS total_active_ms
FROM session_events
GROUP BY bucket, participant_id;

SELECT add_continuous_aggregate_policy('cagg_performance_trend',
    start_offset => INTERVAL '7 days',
    end_offset => INTERVAL '1 hour',
    schedule_interval => INTERVAL '1 hour'
);

-- ============================================================
-- DATA RETENTION POLICIES
-- ============================================================

-- Keep raw telemetry for 90 days; compressed chunks auto-dropped after that.
-- Continuous aggregates retain the summarised metrics indefinitely.
SELECT add_retention_policy('telemetry_controller', INTERVAL '90 days');
SELECT add_retention_policy('telemetry_gaze', INTERVAL '90 days');
SELECT add_retention_policy('telemetry_haptic', INTERVAL '90 days');

-- Keep session events for 2 years.
SELECT add_retention_policy('session_events', INTERVAL '2 years');
```

---

## PostgreSQL Transactional Layer

```sql
-- ============================================================
-- Thin PostgreSQL tables for ACID-critical transactional data
-- that doesn't fit naturally in Neo4j or TimescaleDB.
-- ============================================================

-- xAPI statement outbox (needs transactional guarantees for LRS dispatch)
CREATE TABLE xapi_statements (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    statement_id    UUID NOT NULL UNIQUE,
    actor_id        UUID NOT NULL,
    verb_id         VARCHAR(255) NOT NULL,
    statement       JSONB NOT NULL,
    dispatched      BOOLEAN NOT NULL DEFAULT false,
    dispatched_at   TIMESTAMPTZ,
    stored_at       TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_xapi_pending ON xapi_statements(dispatched) WHERE dispatched = false;

-- Marketplace financial transactions (needs ACID for money)
CREATE TABLE marketplace_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id      UUID NOT NULL,
    buyer_org_id    UUID NOT NULL,
    seller_id       UUID NOT NULL,
    amount_cents    INTEGER NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'USD',
    platform_fee_cents INTEGER NOT NULL,
    seller_payout_cents INTEGER NOT NULL,
    status          VARCHAR(30) NOT NULL DEFAULT 'pending'
                    CHECK (status IN ('pending','completed','refunded','failed')),
    payment_provider VARCHAR(50),
    external_txn_id VARCHAR(255),
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    completed_at    TIMESTAMPTZ
);

CREATE INDEX idx_txn_status ON marketplace_transactions(status);
CREATE INDEX idx_txn_buyer ON marketplace_transactions(buyer_org_id);

-- User authentication and credentials (security-critical, relational)
CREATE TABLE user_credentials (
    user_id         UUID PRIMARY KEY,  -- matches Neo4j User.id
    password_hash   VARCHAR(255) NOT NULL,
    mfa_secret      VARCHAR(255),
    mfa_enabled     BOOLEAN NOT NULL DEFAULT false,
    last_login_at   TIMESTAMPTZ,
    failed_attempts INTEGER NOT NULL DEFAULT 0,
    locked_until    TIMESTAMPTZ,
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Data Synchronisation Architecture

```
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│     Neo4j       │     │   TimescaleDB    │     │   PostgreSQL     │
│  (Graph Layer)  │     │ (Time-Series)    │     │ (Transactional)  │
│                 │     │                  │     │                  │
│ - Scenarios     │     │ - Telemetry      │     │ - Auth/Creds     │
│ - Competencies  │     │ - Session Events │     │ - xAPI Outbox    │
│ - Users/Orgs    │     │ - Cont. Aggs     │     │ - Payments       │
│ - Assessments   │     │                  │     │                  │
│ - Skill Levels  │     │                  │     │                  │
└────────┬────────┘     └────────┬─────────┘     └────────┬─────────┘
         │                       │                         │
         └───────────┬───────────┘─────────────────────────┘
                     │
            ┌────────▼────────┐
            │  Application    │
            │  Service Layer  │
            │                 │
            │  - Graph queries│
            │    via Neo4j    │
            │    driver       │
            │  - Telemetry    │
            │    writes via   │
            │    TimescaleDB  │
            │  - Transactions │
            │    via PG       │
            │  - Saga pattern │
            │    for cross-DB │
            │    consistency  │
            └─────────────────┘
```

## Scalability Considerations

- **Neo4j clustering:** Enterprise Edition supports causal clustering with read replicas. For the read-heavy scenario browsing and competency querying workload, multiple read replicas behind the application layer provide horizontal read scaling. Write scaling is limited to a single leader.
- **TimescaleDB compression:** Native columnar compression typically achieves 10-20x reduction on telemetry data. A 1-hour VR session generating ~1.8 million controller telemetry rows (~200 MB uncompressed) compresses to ~10-20 MB.
- **Continuous aggregates:** Pre-computed materialized views for dashboard metrics (motion smoothness, gaze stability, performance trends) avoid scanning raw telemetry at query time. These refresh incrementally and stay near-real-time.
- **Data retention:** Raw telemetry has a 90-day retention policy; continuous aggregates preserve the derived metrics indefinitely. This bounds storage growth while maintaining longitudinal analytics capability.
- **Cross-database consistency:** The application layer uses a saga/outbox pattern for operations that span databases (e.g. completing a session writes a summary to Neo4j and archives telemetry in TimescaleDB). Eventual consistency between stores is acceptable for analytics; the TimescaleDB event stream is the authoritative temporal record, and Neo4j is the authoritative relationship record.
- **Development complexity mitigation:** Provide a unified repository/query abstraction in the application layer that routes queries to the appropriate store transparently. Integration tests should verify cross-store consistency invariants.
