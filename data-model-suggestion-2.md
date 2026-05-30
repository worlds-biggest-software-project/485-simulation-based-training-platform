# Data Model Suggestion 2: Event-Sourced / CQRS Model

## Approach

An event-sourcing architecture with Command Query Responsibility Segregation (CQRS). Every state change in the system is captured as an immutable domain event appended to an event store. Commands validate and produce events; read-side projections materialise denormalised views optimised for specific query patterns. The event store serves as the single source of truth, while projections can be rebuilt at any time by replaying events.

## Why This Suits the Domain

Simulation-based training is fundamentally event-driven. A training session is a stream of discrete occurrences: a learner starts a scenario, makes an incision, triggers a complication, receives AI coaching, completes a checkpoint. Event sourcing captures this temporal sequence with perfect fidelity, enabling:

1. **Full audit trail** -- Medical credentialing and safety certification require complete, tamper-evident records of every action taken during an assessment. Event sourcing provides this by default.
2. **Temporal queries** -- "What was the learner's performance score at the 3-minute mark?" is trivial when you can replay events up to a point in time.
3. **Retroactive analysis** -- When a new competency framework is adopted, existing sessions can be re-scored by replaying events through updated assessment logic without altering the original data.
4. **Multi-consumer projections** -- The same session events feed the real-time adaptive difficulty engine, the post-session assessment report, the cohort analytics dashboard, and the xAPI statement generator, each with its own optimised read model.

## Trade-offs

**Strengths:** Perfect audit trail; temporal querying; ability to retroactively recompute assessments; natural fit for real-time event streaming to AI engines; supports multiple independent read models; excellent for debugging simulation behaviour by replaying exact event sequences.

**Weaknesses:** Higher implementation complexity; eventual consistency between write and read sides requires careful UX design; event schema evolution (versioning) demands disciplined governance; total storage grows indefinitely without snapshotting; developers unfamiliar with the pattern face a steeper learning curve; not well suited for ad-hoc relational queries without purpose-built projections.

**Migration path:** Can start with a relational event store (PostgreSQL with an events table) and evolve to a dedicated store (EventStoreDB, Apache Kafka) as throughput demands grow. Projections can be backed by PostgreSQL, Redis, Elasticsearch, or any combination.

---

## Event Store Schema

```sql
-- ============================================================
-- CORE EVENT STORE (PostgreSQL-backed)
-- ============================================================

CREATE TABLE event_store (
    global_sequence   BIGSERIAL PRIMARY KEY,
    stream_id         VARCHAR(512) NOT NULL,       -- e.g. 'Session-{uuid}', 'Scenario-{uuid}'
    stream_version    INTEGER NOT NULL,
    event_type        VARCHAR(255) NOT NULL,
    event_data        JSONB NOT NULL,
    metadata          JSONB NOT NULL DEFAULT '{}',  -- correlation_id, causation_id, actor_id
    occurred_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    stored_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    UNIQUE (stream_id, stream_version)
);

CREATE INDEX idx_events_stream ON event_store(stream_id, stream_version);
CREATE INDEX idx_events_type ON event_store(event_type);
CREATE INDEX idx_events_occurred ON event_store(occurred_at);
CREATE INDEX idx_events_metadata ON event_store USING GIN(metadata);

-- Snapshot table to avoid full replays for long-lived aggregates
CREATE TABLE event_snapshots (
    stream_id         VARCHAR(512) NOT NULL,
    snapshot_version  INTEGER NOT NULL,
    aggregate_type    VARCHAR(255) NOT NULL,
    state_data        JSONB NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (stream_id, snapshot_version)
);

-- Projection checkpoint tracking
CREATE TABLE projection_checkpoints (
    projection_name   VARCHAR(255) PRIMARY KEY,
    last_global_seq   BIGINT NOT NULL DEFAULT 0,
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

## Domain Events Catalogue

```jsonc
// --- Organisation & User Events ---
{
  "event_type": "OrganisationCreated",
  "stream_id": "Organisation-{uuid}",
  "event_data": {
    "organisation_id": "uuid",
    "name": "St Mary's Hospital",
    "org_type": "hospital",
    "parent_org_id": null
  }
}

{
  "event_type": "UserRegistered",
  "stream_id": "User-{uuid}",
  "event_data": {
    "user_id": "uuid",
    "organisation_id": "uuid",
    "email": "dr.smith@hospital.org",
    "display_name": "Dr. Sarah Smith",
    "role": "learner"
  }
}

{
  "event_type": "UserAssignedToCohort",
  "stream_id": "Cohort-{uuid}",
  "event_data": {
    "cohort_id": "uuid",
    "user_id": "uuid",
    "assigned_by": "uuid"
  }
}

// --- Scenario Authoring Events ---
{
  "event_type": "ScenarioCreated",
  "stream_id": "Scenario-{uuid}",
  "event_data": {
    "scenario_id": "uuid",
    "title": "Laparoscopic Cholecystectomy - Critical View",
    "domain": "surgery",
    "author_id": "uuid",
    "difficulty_base": 6,
    "fidelity_level": "high"
  }
}

{
  "event_type": "ScenarioNodeAdded",
  "stream_id": "Scenario-{uuid}",
  "event_data": {
    "node_id": "uuid",
    "node_type": "action",
    "title": "Identify cystic duct",
    "is_critical": true,
    "time_limit_sec": 120
  }
}

{
  "event_type": "ScenarioEdgeAdded",
  "stream_id": "Scenario-{uuid}",
  "event_data": {
    "edge_id": "uuid",
    "from_node_id": "uuid",
    "to_node_id": "uuid",
    "condition_type": "action_completed",
    "condition_value": "critical_view_achieved"
  }
}

{
  "event_type": "ComplicationTemplateDefined",
  "stream_id": "Scenario-{uuid}",
  "event_data": {
    "complication_id": "uuid",
    "name": "Unexpected arterial bleeding",
    "trigger_type": "performance",
    "severity": 4,
    "inject_at_node": "uuid"
  }
}

{
  "event_type": "ScenarioPublished",
  "stream_id": "Scenario-{uuid}",
  "event_data": {
    "scenario_id": "uuid",
    "version": 3,
    "published_by": "uuid"
  }
}

// --- Training Session Events ---
{
  "event_type": "SessionStarted",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "session_id": "uuid",
    "scenario_id": "uuid",
    "scenario_version": 3,
    "adaptive_difficulty_enabled": true,
    "fidelity_level": "high",
    "server_instance": "sim-server-us-east-07"
  }
}

{
  "event_type": "ParticipantJoined",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "participant_id": "uuid",
    "user_id": "uuid",
    "role": "trainee",
    "device_type": "meta_quest_3"
  }
}

{
  "event_type": "ActionPerformed",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "participant_id": "uuid",
    "node_id": "uuid",
    "action_type": "incision",
    "duration_ms": 3400,
    "accuracy_score": 0.87,
    "position": { "x": 12.3, "y": 5.1, "z": -2.0 }
  }
}

{
  "event_type": "ComplicationInjected",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "complication_id": "uuid",
    "trigger_reason": "performance_threshold_exceeded",
    "current_difficulty": 7,
    "severity": 4
  }
}

{
  "event_type": "DifficultyAdjusted",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "previous_level": 6,
    "new_level": 7,
    "adjustment_reason": "rolling_score_above_threshold",
    "rolling_score": 0.92,
    "model_id": "uuid"
  }
}

{
  "event_type": "AICoachingDelivered",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "participant_id": "uuid",
    "coaching_type": "corrective",
    "message": "Consider adjusting the angle of approach to the cystic artery.",
    "model_id": "uuid",
    "latency_ms": 145
  }
}

{
  "event_type": "CheckpointReached",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "participant_id": "uuid",
    "node_id": "uuid",
    "elapsed_time_ms": 185000,
    "running_score": 0.84
  }
}

{
  "event_type": "BehaviouralSignalRecorded",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "participant_id": "uuid",
    "signal_type": "hesitation",
    "duration_ms": 2300,
    "context_node_id": "uuid",
    "gaze_fixation_point": { "x": 10.1, "y": 4.8, "z": -1.5 }
  }
}

{
  "event_type": "SessionCompleted",
  "stream_id": "Session-{uuid}",
  "event_data": {
    "session_id": "uuid",
    "total_duration_ms": 1245000,
    "outcome": "completed"
  }
}

// --- Assessment Events ---
{
  "event_type": "AssessmentGenerated",
  "stream_id": "Assessment-{uuid}",
  "event_data": {
    "assessment_id": "uuid",
    "session_id": "uuid",
    "participant_id": "uuid",
    "overall_score": 82.5,
    "passed": true,
    "competency_scores": [
      { "competency_id": "uuid", "code": "PC-3", "score": 88.0, "level": 3 },
      { "competency_id": "uuid", "code": "MK-2", "score": 75.0, "level": 2 }
    ]
  }
}

{
  "event_type": "SkillDecayPredicted",
  "stream_id": "User-{uuid}",
  "event_data": {
    "user_id": "uuid",
    "competency_id": "uuid",
    "predicted_decay_date": "2026-09-15",
    "confidence": 0.78,
    "recommended_reassessment": "2026-08-01",
    "model_version": "decay-v2.1"
  }
}

// --- Marketplace Events ---
{
  "event_type": "ScenarioListed",
  "stream_id": "Listing-{uuid}",
  "event_data": {
    "listing_id": "uuid",
    "scenario_id": "uuid",
    "publisher_id": "uuid",
    "price_cents": 4999,
    "currency": "USD",
    "revenue_share_pct": 70.0
  }
}

{
  "event_type": "ScenarioPurchased",
  "stream_id": "Listing-{uuid}",
  "event_data": {
    "purchase_id": "uuid",
    "listing_id": "uuid",
    "buyer_org_id": "uuid",
    "amount_cents": 4999,
    "currency": "USD"
  }
}
```

## Command Handlers

```
┌─────────────────────────────────────────────────────┐
│                   COMMAND HANDLERS                  │
├─────────────────────────────────────────────────────┤
│                                                     │
│  CreateScenario(title, domain, author_id, ...)      │
│    → validates author permissions                   │
│    → emits ScenarioCreated                          │
│                                                     │
│  StartSession(scenario_id, participants, config)    │
│    → validates scenario is published                │
│    → validates participant licences                 │
│    → emits SessionStarted + ParticipantJoined[]     │
│                                                     │
│  RecordAction(session_id, participant_id, action)   │
│    → validates session is in_progress               │
│    → validates participant belongs to session       │
│    → emits ActionPerformed                          │
│    → may trigger DifficultyAdjusted                 │
│    → may trigger ComplicationInjected               │
│                                                     │
│  GenerateAssessment(session_id, participant_id)     │
│    → replays session events to compute scores       │
│    → maps actions to competency framework           │
│    → emits AssessmentGenerated                      │
│                                                     │
│  PurchaseScenario(listing_id, buyer_org_id)         │
│    → validates listing is active                    │
│    → validates payment authorisation                │
│    → emits ScenarioPurchased                        │
│                                                     │
└─────────────────────────────────────────────────────┘
```

## Read-Side Projections

```sql
-- ============================================================
-- PROJECTION: Active Sessions Dashboard
-- ============================================================

CREATE TABLE proj_active_sessions (
    session_id          UUID PRIMARY KEY,
    scenario_id         UUID NOT NULL,
    scenario_title      VARCHAR(255),
    status              VARCHAR(30) NOT NULL,
    participant_count   INTEGER NOT NULL DEFAULT 0,
    current_difficulty  INTEGER,
    started_at          TIMESTAMPTZ NOT NULL,
    last_event_at       TIMESTAMPTZ,
    server_instance     VARCHAR(255)
);

-- ============================================================
-- PROJECTION: Learner Performance Summary
-- ============================================================

CREATE TABLE proj_learner_performance (
    user_id             UUID NOT NULL,
    scenario_id         UUID NOT NULL,
    session_count       INTEGER NOT NULL DEFAULT 0,
    best_score          REAL,
    latest_score        REAL,
    avg_score           REAL,
    total_time_ms       BIGINT NOT NULL DEFAULT 0,
    last_session_at     TIMESTAMPTZ,
    PRIMARY KEY (user_id, scenario_id)
);

CREATE INDEX idx_proj_perf_user ON proj_learner_performance(user_id);

-- ============================================================
-- PROJECTION: Competency Progress
-- ============================================================

CREATE TABLE proj_competency_progress (
    user_id             UUID NOT NULL,
    competency_id       UUID NOT NULL,
    framework_id        UUID NOT NULL,
    current_level       INTEGER NOT NULL DEFAULT 0,
    current_score       REAL NOT NULL DEFAULT 0,
    assessment_count    INTEGER NOT NULL DEFAULT 0,
    trend               VARCHAR(20) DEFAULT 'stable',  -- improving, stable, declining
    decay_predicted_at  DATE,
    reassessment_due    DATE,
    last_assessed_at    TIMESTAMPTZ,
    PRIMARY KEY (user_id, competency_id)
);

CREATE INDEX idx_proj_comp_framework ON proj_competency_progress(framework_id);
CREATE INDEX idx_proj_comp_reassessment ON proj_competency_progress(reassessment_due);

-- ============================================================
-- PROJECTION: Cohort Analytics
-- ============================================================

CREATE TABLE proj_cohort_analytics (
    cohort_id           UUID NOT NULL,
    competency_id       UUID NOT NULL,
    avg_score           REAL,
    median_score        REAL,
    min_score           REAL,
    max_score           REAL,
    member_count        INTEGER NOT NULL DEFAULT 0,
    at_risk_count       INTEGER NOT NULL DEFAULT 0,  -- members below threshold
    computed_at         TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (cohort_id, competency_id)
);

-- ============================================================
-- PROJECTION: xAPI Statement Feed
-- ============================================================

CREATE TABLE proj_xapi_outbox (
    id                  BIGSERIAL PRIMARY KEY,
    statement_json      JSONB NOT NULL,
    target_lrs          VARCHAR(255) NOT NULL,
    dispatched          BOOLEAN NOT NULL DEFAULT false,
    dispatched_at       TIMESTAMPTZ,
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_xapi_outbox_pending ON proj_xapi_outbox(dispatched) WHERE dispatched = false;

-- ============================================================
-- PROJECTION: Marketplace Catalogue
-- ============================================================

CREATE TABLE proj_marketplace_catalogue (
    listing_id          UUID PRIMARY KEY,
    scenario_id         UUID NOT NULL,
    scenario_title      VARCHAR(255),
    domain              VARCHAR(100),
    publisher_name      VARCHAR(255),
    price_cents         INTEGER NOT NULL,
    currency            CHAR(3) NOT NULL,
    purchase_count      INTEGER NOT NULL DEFAULT 0,
    avg_rating          REAL,
    listing_status      VARCHAR(30) NOT NULL,
    published_at        TIMESTAMPTZ
);

CREATE INDEX idx_proj_market_domain ON proj_marketplace_catalogue(domain);
CREATE INDEX idx_proj_market_status ON proj_marketplace_catalogue(listing_status);
```

## Architecture Diagram

```
                    ┌──────────────────┐
                    │   VR Clients /   │
                    │   Authoring UI   │
                    └────────┬─────────┘
                             │ Commands
                             ▼
                    ┌──────────────────┐
                    │ Command Handlers │
                    │  (Validation +   │
                    │   Business Rules)│
                    └────────┬─────────┘
                             │ Domain Events
                             ▼
                    ┌──────────────────┐
                    │   Event Store    │
                    │  (append-only)   │
                    └────────┬─────────┘
                             │ Event Bus
                ┌────────────┼────────────────┐
                ▼            ▼                ▼
      ┌──────────────┐ ┌──────────┐  ┌──────────────┐
      │  Assessment   │ │ Dashboard│  │  xAPI/cmi5   │
      │  Projections  │ │  Views   │  │  Statement   │
      │              │ │          │  │  Generator   │
      └──────────────┘ └──────────┘  └──────────────┘
```

## Scalability Considerations

- **Event store partitioning:** Partition the event store by stream_id prefix (Session-, Scenario-, User-) to distribute write load and enable independent scaling of high-volume streams (sessions) versus low-volume ones (organisations).
- **Snapshotting:** Long-running aggregates (a scenario with hundreds of edits, or a user's lifetime training record) should snapshot every N events to bound replay time. The `event_snapshots` table supports this.
- **Projection rebuild:** Every projection tracks its checkpoint in `projection_checkpoints`. Deploying a new projection or fixing a bug in an existing one requires only replaying from the event store -- no data migration.
- **Event archival:** Events older than a retention threshold can be moved to cold storage (S3/GCS in Parquet format) while snapshots preserve current state. The event store remains the authoritative history but can be tiered.
- **Throughput:** For high-frequency telemetry (controller/gaze tracking at 90 Hz), consider a separate telemetry stream that writes to a time-series store (TimescaleDB, InfluxDB) rather than the main event store, with summary events bridging back to the session stream at checkpoints.
