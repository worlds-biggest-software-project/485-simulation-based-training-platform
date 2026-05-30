# Simulation-Based Training Platform — Phased Development Plan

> Project: 485-simulation-based-training-platform · Created: 2026-05-31
> Purpose: Provide sufficient detail for Claude Code (Opus) to implement each phase end-to-end.

This plan covers the **open-source platform backend, the open scenario interchange format, the runtime client SDK, and the AI coaching/assessment layer** — the parts of the product that are buildable as software and that constitute the project's actual differentiation (an open API and open scenario format in a market of closed gardens). The VR rendering/physics surface is treated as an *integration boundary*: the platform ships a runtime SDK and a reference flat-screen (WebXR) client, and integrates the NVIDIA PhysX and OpenHaptics/HaptX SDKs through adapter layers rather than reimplementing a physics or haptics engine. This keeps the deliverable scoped to what can actually be coded and tested without proprietary hardware in CI.

---

## Technology Decisions

| Concern | Choice | Rationale |
|---------|--------|-----------|
| Primary backend language | Python 3.12 | The differentiating value (adaptive difficulty, conversational virtual patients, skill-decay prediction, behavioural-signal analysis) is LLM/ML-heavy. Python has the strongest LLM SDK, scientific-computing, and ML ecosystem. The platform is API/data-plane work, not real-time render code, so Python's throughput is sufficient. |
| API framework | FastAPI | Native Pydantic v2 models give runtime validation *and* auto-generated **OpenAPI 3.1** (a hard requirement from standards.md). Async support fits the WebSocket-heavy session-orchestration workload. |
| ASGI server | Uvicorn (managed by Gunicorn workers in prod) | Standard high-performance ASGI stack; supports WebSocket and HTTP/2. |
| Primary database | PostgreSQL 16 | Chosen with **Data Model Suggestion 3 (Hybrid Relational + JSONB)**: relational integrity for auditable certification/assessment data, JSONB for the polymorphic scenario graph, complication rules, physics config, and event payloads. Single engine to operate for the MVP. |
| Time-series telemetry | TimescaleDB (PostgreSQL extension) | From Data Model Suggestion 4: VR telemetry at 90 Hz overwhelms row-level inserts. TimescaleDB hypertables + native columnar compression (10–20x) + continuous aggregates handle ingestion and dashboard rollups in the *same engine* as the relational core, avoiding a third datastore. |
| Cache / pub-sub / queue broker | Redis 7 | Session presence, WebSocket fan-out across server instances, rate limiting, and Celery broker. |
| Task queue | Celery | Async workloads: xAPI/LRS dispatch, SCORM package generation, skill-decay batch jobs, behavioural-signal post-processing, marketplace payouts. |
| Real-time transport | WebSocket (FastAPI) + Redis pub/sub | Server-authoritative session state synchronisation for multi-user scenarios. A full HLA RTI is explicitly deferred (standards.md notes HLA 4 adoption is still emerging and a WebSocket model is "sufficient and more maintainable"). |
| LLM access | Anthropic + OpenAI via a provider-abstracted gateway | Adaptive difficulty, virtual patients, debrief generation. Abstraction allows self-hosters to point at local models (Ollama/vLLM). Prompt caching enabled on the Anthropic path. |
| AI context exposure | MCP server (Model Context Protocol) | standards.md calls out MCP for the coaching layer — expose session state, action history, competency definitions, and metrics as tools/resources to a coaching agent. |
| Scenario format | Open JSON Schema (`.simx` JSON/YAML) | The flagship open-standard deliverable. Versioned JSON Schema 2020-12 document; YAML is a surface syntax that serialises to the same model. |
| Runtime client SDK | TypeScript (`@simtrain/runtime-sdk`) + thin C# binding stubs | TypeScript serves the WebXR reference client and is the canonical SDK; C# stubs document the Unity/Unreal integration contract. SDK speaks the platform's WebSocket + REST protocol. |
| Reference client | React + WebXR Device API | Flat-screen + browser-VR fallback (a stated nice-to-have and the only client buildable/testable without proprietary hardware). Validates the SDK and scenario runtime end-to-end. |
| Auth | OAuth 2.0 / OIDC (Authlib) + LTI 1.3 (PyLTI1.3) + JWT (RFC 7519) | Institutional SSO, LMS launch, and xAPI/LRS auth all required by standards.md. |
| Migrations | Alembic | Standard for SQLAlchemy; required for the relational core's versioned schema. |
| ORM / query | SQLAlchemy 2.0 (async) | Async sessions to match FastAPI; raw SQL/`text()` for TimescaleDB-specific DDL and JSONB containment queries. |
| Validation (scenarios + payloads) | Pydantic v2 + `jsonschema` | Pydantic for API I/O; `jsonschema` to validate `.simx` documents against the published scenario schema. |
| Testing | pytest + pytest-asyncio + testcontainers + Vitest/Playwright (client) | Backend unit/integration; testcontainers spins up real Postgres/TimescaleDB/Redis; Playwright drives the WebXR reference client E2E. |
| Code quality | ruff (lint+format), mypy (strict), pre-commit | Standard modern Python toolchain; mypy strict because the domain is correctness-critical (certification records). |
| Containerisation | Docker + docker-compose | Self-hosted is a first-class deployment mode; compose wires Postgres/Timescale, Redis, API, worker, and reference client. |
| Package management | uv (Python), pnpm (TS) | Fast, lockfile-based, reproducible. |
| CI | GitHub Actions | Lint, type-check, test matrix, Docker build, OpenAPI/scenario-schema artifact publish, hardware-compatibility matrix doc generation. |

### Project Structure

```
simulation-based-training-platform/
├── pyproject.toml
├── uv.lock
├── Dockerfile
├── docker-compose.yml
├── .pre-commit-config.yaml
├── alembic.ini
├── README.md
├── spec/
│   ├── scenario-schema/
│   │   ├── simx-1.0.schema.json          # published open scenario JSON Schema
│   │   └── examples/
│   │       ├── surgery-cholecystectomy.simx.yaml
│   │       └── industrial-lockout-tagout.simx.yaml
│   ├── openapi/                           # CI-generated OpenAPI 3.1 snapshot
│   └── xapi-profile/
│       └── simtrain-xapi-profile.jsonld   # xAPI profile (verbs/activity types)
├── migrations/                            # Alembic versions
│   └── versions/
├── src/
│   └── simtrain/
│       ├── __init__.py
│       ├── config.py                      # Pydantic Settings (env-driven)
│       ├── main.py                        # FastAPI app factory
│       ├── db/
│       │   ├── engine.py                  # async SQLAlchemy + Timescale init
│       │   ├── models/                    # SQLAlchemy ORM models (relational core)
│       │   └── timeseries.py              # hypertable DDL + telemetry writers
│       ├── domain/
│       │   ├── scenarios/                 # scenario CRUD, versioning, validation
│       │   ├── sessions/                  # session lifecycle + state machine
│       │   ├── assessment/                # scoring engine, competency mapping
│       │   ├── competency/                # framework loaders (ACGME, OSHA)
│       │   ├── marketplace/               # listings, purchases, payouts
│       │   └── analytics/                 # cohort + skill-decay queries
│       ├── scenario_format/
│       │   ├── schema.py                  # Pydantic models for .simx
│       │   ├── loader.py                  # YAML/JSON load + jsonschema validate
│       │   └── validator.py               # graph-integrity rules (reachability etc.)
│       ├── runtime/
│       │   ├── ws.py                      # WebSocket endpoints
│       │   ├── protocol.py                # client<->server message envelopes
│       │   ├── state.py                   # server-authoritative session state
│       │   └── presence.py                # Redis-backed presence/fan-out
│       ├── ai/
│       │   ├── gateway.py                 # provider-abstracted LLM client
│       │   ├── adaptive.py                # adaptive-difficulty controller
│       │   ├── virtual_patient.py         # conversational character engine
│       │   ├── coaching.py                # real-time + debrief coaching
│       │   ├── behaviour.py               # behavioural-signal feature extraction
│       │   ├── skill_decay.py             # decay prediction + scheduling
│       │   └── mcp_server.py              # MCP server exposing session context
│       ├── integrations/
│       │   ├── xapi/                       # statement builder + LRS dispatcher
│       │   ├── scorm/                      # SCORM 1.2 package exporter
│       │   ├── lti/                        # LTI 1.3 launch + grade passback
│       │   └── haptics/                    # haptic abstraction layer (adapter API)
│       ├── api/
│       │   ├── deps.py                     # auth/role dependencies
│       │   ├── routers/                    # versioned REST routers (/v1/...)
│       │   └── errors.py                   # RFC 7807 problem responses
│       ├── auth/
│       │   ├── oidc.py                     # OAuth2/OIDC
│       │   ├── jwt.py                      # token issue/verify
│       │   └── rbac.py                     # role-based access control
│       └── workers/
│           └── tasks.py                    # Celery tasks
├── sdk/
│   └── runtime-sdk-ts/                     # @simtrain/runtime-sdk (TypeScript)
│       ├── package.json
│       └── src/
├── clients/
│   └── webxr-reference/                    # React + WebXR reference client
│       ├── package.json
│       └── src/
└── tests/
    ├── unit/
    ├── integration/
    ├── e2e/
    └── fixtures/
        ├── scenarios/
        └── sessions/
```

---

## Phase 1: Foundation & Project Scaffolding

### Purpose
Establish the runnable skeleton: dependency management, configuration, the FastAPI app factory, database/Redis connectivity, Docker compose for the full local stack, CI, and the relational core schema. After this phase the application boots, connects to Postgres/TimescaleDB/Redis, serves a health check, and exposes an empty but valid OpenAPI 3.1 document.

### Tasks

#### 1.1 — Repository scaffold & tooling

**What**: Create the package layout, `pyproject.toml`, linting/typing/test config, and pre-commit hooks.

**Design**:
- `pyproject.toml` declares deps: `fastapi`, `uvicorn[standard]`, `sqlalchemy[asyncio]`, `asyncpg`, `alembic`, `pydantic>=2`, `pydantic-settings`, `redis`, `celery`, `jsonschema`, `pyyaml`, `authlib`, `pylti1p3`, `anthropic`, `openai`, `httpx`. Dev: `pytest`, `pytest-asyncio`, `testcontainers`, `ruff`, `mypy`, `pre-commit`.
- `ruff` config: line length 100, target py312, enable `E,F,I,UP,B,SIM`.
- `mypy` config: `strict = true`, `plugins = ["pydantic.mypy"]`.
- `.pre-commit-config.yaml`: ruff (lint+format), mypy.

**Testing**:
- `Unit: import simtrain → package imports without error`
- `CI: ruff check . → exit 0 on scaffold`
- `CI: mypy src → exit 0 on scaffold`

#### 1.2 — Configuration module

**What**: Centralised, env-driven settings.

**Design**:
```python
class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_prefix="SIMTRAIN_", env_file=".env")

    database_url: str            # postgresql+asyncpg://...
    redis_url: str = "redis://localhost:6379/0"
    jwt_secret: str
    jwt_issuer: str = "simtrain"
    jwt_ttl_seconds: int = 3600
    llm_provider: Literal["anthropic", "openai", "local"] = "anthropic"
    llm_api_key: str | None = None
    llm_base_url: str | None = None      # for local/self-hosted
    default_lrs_endpoint: str | None = None
    telemetry_retention_days: int = 90
    cors_origins: list[str] = []

@lru_cache
def get_settings() -> Settings: ...
```

**Testing**:
- `Unit: env vars set → Settings populated with correct types`
- `Unit: missing required field (database_url) → ValidationError naming the field`
- `Unit: invalid llm_provider value → ValidationError`

#### 1.3 — App factory, health check, error format

**What**: `create_app()` returns a configured FastAPI instance; standardised RFC 7807 errors.

**Design**:
- `GET /healthz` → `{"status":"ok","db":bool,"redis":bool}` (checks connectivity).
- `GET /v1/openapi.json` served by FastAPI; `info.version` from package version.
- Global exception handler maps domain exceptions to `application/problem+json` (RFC 7807): `{type, title, status, detail, instance}`.

**Testing**:
- `Integration (testcontainers): GET /healthz → 200, db=true, redis=true`
- `Integration: GET /healthz with DB down → 503, db=false`
- `Unit: raising NotFoundError → 404 problem+json with title`
- `Unit: OpenAPI doc is valid OAS 3.1 (openapi-spec-validator)`

#### 1.4 — Database engine, TimescaleDB bootstrap, relational core schema (Alembic)

**What**: Async SQLAlchemy engine; first Alembic migration creating the relational core from Data Model Suggestion 3, plus TimescaleDB hypertables for telemetry.

**Design**:
- `db/engine.py`: `create_async_engine(settings.database_url, pool_size=20)`; `async_sessionmaker`.
- Migration `0001_core`: create `organisations`, `users`, `cohorts`, `cohort_members`, `competency_frameworks`, `competencies`, `scenarios` (with JSONB `scenario_graph`, `complications`, `physics_config`, `competency_map`, `asset_references`), `scenario_versions`, `asset_library`, `training_sessions`, `session_participants`, `session_events`, `session_assessments`, `skill_decay_predictions`, `xapi_statements`, `marketplace_listings`, `marketplace_purchases`, `ai_models`. (DDL per data-model-suggestion-3.md, including GIN indexes on JSONB columns.)
- Migration `0002_timescale`: `CREATE EXTENSION IF NOT EXISTS timescaledb;` then hypertables `telemetry_controller`, `telemetry_gaze`, `telemetry_haptic` (schema per data-model-suggestion-4.md) with compression + retention policies driven by `telemetry_retention_days`.

**Testing**:
- `Integration (testcontainers timescale/timescaledb image): alembic upgrade head → all tables + hypertables exist`
- `Integration: insert+select organisation → row round-trips`
- `Integration: scenarios.scenario_graph JSONB containment query (@>) returns expected row`
- `Integration: alembic downgrade base → upgrade head is idempotent`

#### 1.5 — Docker compose & CI

**What**: Full local stack and GitHub Actions pipeline.

**Design**:
- `docker-compose.yml`: services `db` (timescale/timescaledb-ha:pg16), `redis`, `api`, `worker` (Celery), `reference-client`. Healthchecks gate `api` on `db`+`redis`.
- CI jobs: `lint` (ruff), `typecheck` (mypy), `test` (pytest with testcontainers), `build` (docker build), `spec` (export OpenAPI + validate scenario schema).

**Testing**:
- `E2E: docker compose up → /healthz returns 200 within 60s`
- `CI: full pipeline green on a clean checkout`

---

## Phase 2: Open Scenario Format (`.simx`)

### Purpose
Define and implement the flagship open-standard deliverable: a versioned JSON Schema for training scenarios (the "SCORM for simulations" gap identified in research). This phase produces the schema, Pydantic models, a loader/validator (including graph-integrity rules), and the example scenario library. Everything downstream (authoring API, runtime, assessment) consumes this format, so it is built early and frozen as a contract.

### Tasks

#### 2.1 — `.simx` JSON Schema (v1.0)

**What**: Publish `spec/scenario-schema/simx-1.0.schema.json` (JSON Schema 2020-12).

**Design**: Top-level document:
```jsonc
{
  "simx_version": "1.0",
  "id": "uuid",
  "title": "string",
  "domain": "surgery|industrial_safety|defence|clinical|custom",
  "difficulty_base": 1,            // 1..10
  "fidelity_level": "low|standard|high|ultra",
  "max_participants": 1,
  "estimated_duration_minutes": 45,
  "graph": {
    "nodes": [
      { "id": "n1", "type": "start|action|decision|complication|checkpoint|end",
        "title": "string", "is_critical": false, "time_limit_sec": 120,
        "scoring_rubric": { "accuracy_weight": 0.6, "speed_weight": 0.2, "safety_weight": 0.2 },
        "props": { } }       // domain-specific, opaque
    ],
    "edges": [
      { "from": "n1", "to": "n2",
        "condition": { "type": "default|score_above|score_below|action_completed|choice",
                       "value": "0.8" } }
    ]
  },
  "complications": [
    { "id": "c1", "name": "Arterial bleeding", "trigger": "time|performance|random|manual",
      "severity": 4, "conditions": { "score_below": 0.6, "after_node": "n3" },
      "inject_at_node": "n4" }
  ],
  "physics_config": { },        // tissue_resistance, fluid_viscosity, haptic_profiles, fallback_mode
  "competency_map": [ { "framework": "ACGME-GS-2.0", "competency_code": "PC-3", "weight": 1.0 } ],
  "asset_references": [ { "asset_id": "uuid", "placement": "operating_table" } ]
}
```

**Testing**:
- `Unit: schema itself is a valid JSON Schema 2020-12 (jsonschema.Draft202012Validator.check_schema)`
- `Unit: minimal valid doc passes validation`
- `Unit: difficulty_base=11 → validation error`
- `Unit: node.type='bogus' → validation error`

#### 2.2 — Pydantic scenario models & YAML/JSON loader

**What**: `scenario_format/schema.py` Pydantic mirror of the schema; `loader.py` loads YAML or JSON into models.

**Design**:
```python
class SimxDocument(BaseModel):
    simx_version: Literal["1.0"]
    id: UUID
    title: str
    domain: ScenarioDomain
    difficulty_base: Annotated[int, Field(ge=1, le=10)]
    graph: ScenarioGraph
    complications: list[Complication] = []
    physics_config: dict[str, Any] = {}
    competency_map: list[CompetencyRef] = []
    ...

def load_simx(raw: str | bytes, fmt: Literal["yaml","json"]) -> SimxDocument: ...
```
Loader validates against JSON Schema first (authoritative), then constructs the Pydantic model.

**Testing**:
- `Unit: load example surgery YAML → SimxDocument with expected node count`
- `Unit: JSON and YAML of same scenario → equal models`
- `Unit: malformed YAML → LoaderError with line context`

#### 2.3 — Graph-integrity validator

**What**: `validator.py` enforces semantic rules the schema can't express.

**Design**: Rules: exactly one `start` node; ≥1 `end` node; every node reachable from `start`; every non-`end` node has ≥1 outgoing edge; every edge references existing nodes; `complication.inject_at_node` and `conditions.after_node` reference existing nodes; no orphan complications; competency_map references resolve when a framework is loaded. Returns `ValidationReport(errors=[...], warnings=[...])`.

**Testing**:
- `Unit: scenario with unreachable node → error listing the node id`
- `Unit: scenario with 2 start nodes → error`
- `Unit: dead-end non-end node → error`
- `Unit: valid example scenarios → empty error list`
- `Unit: complication pointing at missing node → error`

#### 2.4 — Example scenario library

**What**: Two committed reference scenarios spanning verticals (proves cross-vertical portability claim).

**Design**: `surgery-cholecystectomy.simx.yaml` (medical, critical-view-of-safety steps, arterial-bleeding complication) and `industrial-lockout-tagout.simx.yaml` (OSHA LOTO, energy-isolation steps, unexpected-energisation complication). Both validate clean.

**Testing**:
- `Fixture: both examples pass schema + graph-integrity validation in CI`
- `Unit: both reference at least one competency_map entry`

---

## Phase 3: Identity, Tenancy & Authorisation

### Purpose
Stand up multi-tenant identity: organisations, users, roles, cohorts, OAuth2/OIDC login, JWT issuance, and RBAC dependencies. Every subsequent API is tenant-scoped and role-gated, so this is foundational before any content or session endpoints open.

### Tasks

#### 3.1 — Org/user/cohort CRUD & repositories

**What**: REST + repository layer for `organisations`, `users`, `cohorts`, `cohort_members`.

**Design**: Routers under `/v1/orgs`, `/v1/users`, `/v1/cohorts`. Repository pattern wrapping async SQLAlchemy. All queries filtered by `organisation_id` from the auth context. Roles enum: `learner|instructor|author|admin|observer`.
- `POST /v1/orgs` (admin) → 201 org
- `POST /v1/users` (admin) → 201 user (password hashed with Argon2id)
- `POST /v1/cohorts` (instructor|admin); `POST /v1/cohorts/{id}/members` adds users.

**Testing**:
- `Integration: create org → create user in org → user.organisation_id matches`
- `Integration: list users as instructor of org A → org B users absent`
- `Unit: password stored as argon2 hash, never plaintext`

#### 3.2 — OAuth2/OIDC + JWT

**What**: Password grant for local accounts; OIDC code flow for institutional IdPs; JWT access tokens (RFC 7519).

**Design**:
- `POST /v1/auth/token` (password grant) → `{access_token, token_type, expires_in}`.
- `GET /v1/auth/oidc/{provider}/login` → redirect; `/callback` exchanges code, provisions/links user, issues JWT.
- JWT claims: `sub` (user id), `org` (org id), `role`, `iss`, `exp`.
- `verify_jwt(token) -> AuthContext`.

**Testing**:
- `Unit: issue then verify JWT → claims round-trip`
- `Unit: expired token → AuthError`
- `Unit: tampered signature → AuthError`
- `Integration (mocked IdP): OIDC callback with valid code → user provisioned, JWT returned`

#### 3.3 — RBAC dependencies

**What**: FastAPI dependencies enforcing role/tenant on every route.

**Design**:
```python
def require_role(*roles: Role) -> Callable: ...
def current_context(token=Depends(bearer)) -> AuthContext: ...
```
`AuthContext{user_id, org_id, role}` injected; cross-tenant access raises 403.

**Testing**:
- `Unit: require_role('admin') with learner token → 403`
- `Integration: learner GET another org's scenario → 404 (not 403, no existence leak)`

---

## Phase 4: Scenario Authoring API & Versioning

### Purpose
The content plane: persist, validate, version, and publish `.simx` scenarios; manage the asset library; map scenarios to competency frameworks. This is the first half of the core product loop (authoring → delivery). Domain experts (via the API, later via a GUI) can create and publish portable scenarios.

### Tasks

#### 4.1 — Competency framework ingestion

**What**: Load competency frameworks (ACGME, OSHA) into `competency_frameworks` + flattened `competencies`.

**Design**: `POST /v1/frameworks` accepts a framework definition (JSONB `framework_definition`), then materialises the flattened `competencies` rows (code, name, parent_code, proficiency_levels). Ship seed loaders for ACGME General Surgery milestones and an OSHA industrial-safety set.

**Testing**:
- `Integration: POST ACGME framework → competencies table populated with expected codes (PC-3 etc.)`
- `Unit: framework with duplicate competency code → 422`

#### 4.2 — Scenario CRUD + validation gate

**What**: Create/read/update scenarios; reject invalid graphs on write.

**Design**: `/v1/scenarios` (author|admin). On `POST`/`PUT`, run schema + graph-integrity validation (Phase 2) and competency_map resolution; reject with RFC 7807 listing validation errors. Store `scenario_graph`, `complications`, `physics_config`, `competency_map` as JSONB. `status` starts `draft`.

**Testing**:
- `Integration: POST valid scenario → 201, status=draft`
- `Integration: POST scenario with unreachable node → 422 with error list`
- `Integration: POST scenario mapping to nonexistent competency → 422`

#### 4.3 — Versioning & publish workflow

**What**: Immutable version snapshots and a draft→review→published→archived state machine.

**Design**: State transitions: `draft→review` (author), `review→published` (admin/instructor), `published→archived`. On publish, write a `scenario_versions` row with full JSONB `snapshot` and increment `version`. Sessions always pin a `scenario_version`.
- `POST /v1/scenarios/{id}/publish` → validates + snapshots.

**Testing**:
- `Integration: publish → scenario_versions row created, status=published, version incremented`
- `Integration: edit published scenario then publish again → version 2 snapshot, version 1 immutable`
- `Unit: illegal transition (draft→archived) → 409`

#### 4.4 — Asset library

**What**: Register asset metadata (models, textures, haptic profiles); content-addressed.

**Design**: `/v1/assets` stores metadata + `content_hash`; binary upload to object storage (S3-compatible) via presigned URL; `asset_metadata` JSONB per type. Scenarios reference assets by id.

**Testing**:
- `Integration: register asset → returned with content_hash`
- `Integration: scenario referencing unknown asset_id → 422 on publish`
- `Unit: presigned upload URL generated with correct content-type`

---

## Phase 5: Session Runtime & Telemetry Ingestion

### Purpose
The delivery plane and the heart of the product: orchestrate a live training session over WebSocket with server-authoritative state, drive the scenario graph, accept learner actions, ingest high-frequency telemetry into TimescaleDB, and persist discrete session events. After this phase a client (the runtime SDK / reference client) can run a scenario to completion and the platform has the data needed for assessment.

### Tasks

#### 5.1 — Session lifecycle & state machine

**What**: Create, join, run, complete/abort sessions; pin scenario version; freeze runtime config.

**Design**: Session states `in_progress|paused|completed|aborted`. `POST /v1/sessions` (scenario must be `published`; validates participant licences/marketplace entitlement) → emits `SessionStarted`, freezes `runtime_config` JSONB (physics_quality, haptic_enabled, ai_models, network_mode, server_instance). `session_participants` created on join. Server holds authoritative `SessionState`:
```python
@dataclass
class SessionState:
    session_id: UUID
    scenario: SimxDocument
    current_node_id: str
    visited: list[str]
    running_score: float          # 0..1
    difficulty_level: int
    participants: dict[UUID, ParticipantState]
    started_at: datetime
```

**Testing**:
- `Integration: start session on draft scenario → 409`
- `Integration: start → state initialised at start node`
- `Unit: abort transitions to aborted, emits SessionCompleted(outcome=aborted)`

#### 5.2 — WebSocket protocol & server-authoritative loop

**What**: `WS /v1/sessions/{id}/connect`; typed message envelopes; graph advancement.

**Design**: Envelope `{ "type": str, "seq": int, "payload": {...} }`. Client→server: `action_performed`, `decision_made`, `heartbeat`. Server→client: `state_update`, `node_entered`, `complication_injected`, `coaching`, `session_ended`. On `action_performed`, server evaluates the action against the current node's `scoring_rubric`, updates `running_score`, selects the outgoing edge whose `condition` matches, advances `current_node_id`, emits `node_entered` + `state_update`. Redis pub/sub fans state to all participants (multi-user). Server is authoritative — clients never assert state directly.

**Testing**:
- `Integration: connect + send action_performed → node advances per matching edge, state_update broadcast`
- `Integration: two participants → both receive state_update on either's action`
- `Unit: action with no matching edge condition → falls through to 'default' edge`
- `Unit: out-of-order seq → server requests resync`
- `E2E (Playwright + reference client): run cholecystectomy scenario start→end, session_ended received`

#### 5.3 — Discrete event persistence

**What**: Persist `session_events` (action_performed, complication_injected, difficulty_adjusted, ai_coaching, checkpoint_reached, behavioural_signal) with JSONB payloads.

**Design**: Every server-side state change writes a `session_events` row (`event_type`, `node_id`, `event_data` JSONB, `score_delta`). Writes batched per tick to limit round-trips.

**Testing**:
- `Integration: complete a scripted session → expected ordered sequence of event_types persisted`
- `Integration: each action_performed event_data contains accuracy + position`

#### 5.4 — Telemetry ingestion

**What**: Ingest 90 Hz controller/gaze/haptic streams into TimescaleDB hypertables.

**Design**: Telemetry arrives on a separate WS channel `WS /v1/sessions/{id}/telemetry` (or batched HTTP `POST .../telemetry/batch` for clients without a second socket). Server buffers and bulk-inserts via `asyncpg.copy_records_to_table` into `telemetry_controller`/`telemetry_gaze`/`telemetry_haptic`. Continuous aggregates (`cagg_motion_smoothness`, `cagg_gaze_stability`) defined in migration.

**Testing**:
- `Integration: post 1000 controller samples → row count matches, compressed after policy window (simulated)`
- `Integration: query cagg_motion_smoothness after ingest → buckets returned`
- `Unit: malformed telemetry batch → 422, nothing inserted (transactional)`

---

## Phase 6: Assessment & Competency Scoring

### Purpose
Turn a completed session into an auditable competency assessment: replay session events, apply scoring rubrics, map to the competency framework, and persist a structured proficiency report. This closes the minimum viable training loop (author → train → assess) and produces the records that regulatory/credentialing workflows consume.

### Tasks

#### 6.1 — Scoring engine

**What**: Compute per-node and overall scores from session events + telemetry-derived metrics.

**Design**: `assess(session_id) -> SessionAssessment`. Pure function over persisted events: per critical node combine `accuracy/speed/safety` per the node's `scoring_rubric`; aggregate weighted by node criticality into `overall_score` (0–100). Pull behavioural features (economy of motion, gaze dispersion) from continuous aggregates into `behavioural_signals` JSONB. `passed = overall_score >= scenario.pass_threshold`.

**Testing**:
- `Unit: synthetic event stream with perfect actions → overall_score≈100, passed=true`
- `Unit: missed critical node → score penalised, passed=false`
- `Unit: scoring is deterministic — same events twice → identical score`

#### 6.2 — Competency mapping & report

**What**: Map node scores onto `competency_map` to produce per-competency scores and proficiency levels; persist `session_assessments`.

**Design**: For each `competency_map` entry, aggregate scores of nodes contributing to it (weighted), derive `proficiency_level` via configurable thresholds, attach `evidence` strings. Store `competency_scores` JSONB. `GET /v1/sessions/{id}/assessment` returns the report; `GET /v1/users/{id}/competencies` returns rolled-up current levels.

**Testing**:
- `Integration: assess completed session → competency_scores present for each mapped competency`
- `Unit: competency with weight 0 → excluded from rollup`
- `Integration: report retrievable by instructor, forbidden cross-tenant`

#### 6.3 — Retroactive re-scoring

**What**: Re-run assessment under a new framework/rubric without mutating original session data (leverages event log as source of truth).

**Design**: `POST /v1/sessions/{id}/reassess?framework_id=...` replays events through updated mapping, writes a *new* assessment row; originals retained for audit.

**Testing**:
- `Integration: reassess with different framework → new assessment, original unchanged`

---

## Phase 7: LMS Integration & Standards Compliance

### Purpose
Make the platform interoperable with the LMS ecosystem — the table-stakes requirement for institutional adoption. Implements xAPI/cmi5 reporting to an LRS, SCORM 1.2 package export, and LTI 1.3 launch + grade passback, all per the named standards. Can be developed in parallel with Phase 8 once Phase 6 exists.

### Tasks

#### 7.1 — xAPI statement generation & LRS dispatch

**What**: Emit xAPI 2.0 (IEEE 9274.1.1-2023) statements for session and assessment events; dispatch to an LRS with an outbox.

**Design**: `xapi/builder.py` constructs statements `{actor, verb, object, result, context}`. Publish a `simtrain-xapi-profile.jsonld` defining verbs (`attempted`, `completed`, `passed`, `failed`, `experienced`) and activity types (scenario, complication, checkpoint). On assessment completion, enqueue statements to `xapi_statements` (outbox, `dispatched=false`); a Celery task posts to `default_lrs_endpoint` (OAuth2 or Basic auth) and marks dispatched, with retry/backoff.

**Testing**:
- `Unit: assessment → statement with verb 'passed', result.score.scaled in [0,1]`
- `Unit: generated statement validates against xAPI 2.0 schema`
- `Integration (mocked LRS): dispatch task posts statement, marks dispatched=true`
- `Integration (mocked LRS 500): statement stays pending, retried`

#### 7.2 — SCORM 1.2 package export

**What**: Export a scenario + its completion-reporting shim as a SCORM 1.2 zip.

**Design**: `scorm/exporter.py` builds `imsmanifest.xml`, an HTML launcher that loads the WebXR client pointed at the scenario, and a SCORM runtime shim reporting `cmi.core.lesson_status` and `cmi.core.score.raw`. `GET /v1/scenarios/{id}/export/scorm` streams the zip.

**Testing**:
- `Unit: exported zip contains valid imsmanifest.xml (schema-validated)`
- `Integration: export endpoint → application/zip, manifest references launcher`

#### 7.3 — LTI 1.3 launch + AGS grade passback

**What**: Allow LMS-initiated launch and push assessment scores back via Assignment & Grade Services.

**Design**: PyLTI1.3 handles OIDC login + signed launch (JWT/RFC 7519). `POST /lti/login` → `POST /lti/launch` validates, resolves/creates user from launch claims, redirects into the client with a session token. On assessment completion for an LTI-launched session, AGS posts the score to the LMS line item.

**Testing**:
- `Integration (mocked platform): valid signed launch → user resolved, redirect issued`
- `Integration: tampered launch JWT → 401`
- `Integration (mocked AGS): assessment → score posted to line item`

---

## Phase 8: AI-Native Layer

### Purpose
Deliver the platform's core differentiation over the static-scenario incumbents: real-time adaptive difficulty, conversational virtual patients, in-session and debrief coaching, behavioural-signal analysis, and skill-decay prediction — all behind a provider-abstracted LLM gateway and exposed to an MCP coaching agent. Requires Phases 5–6; parallelisable with Phase 7.

### Tasks

#### 8.1 — LLM gateway

**What**: Provider-abstracted client (Anthropic/OpenAI/local) with prompt caching, timeouts, and structured-output parsing.

**Design**:
```python
class LLMGateway:
    async def complete(self, system: str, messages: list[Msg],
                       *, json_schema: dict | None = None,
                       cache: bool = True) -> LLMResult: ...
```
Anthropic path sets cache breakpoints on the system prompt + scenario context (stable across a session). Records latency/tokens to `ai_interaction_logs`. Config from Settings; `local` targets an OpenAI-compatible base URL.

**Testing**:
- `Unit (mocked SDK): complete returns parsed JSON when json_schema given`
- `Unit: provider=local routes to llm_base_url`
- `Unit: timeout → LLMTimeoutError, logged`

#### 8.2 — Adaptive difficulty controller

**What**: Adjust complication injection frequency/severity from a rolling performance score in real time.

**Design**: `adaptive.py` maintains a rolling score window over recent `score_delta`s. A control policy (deterministic thresholds, optionally LLM-assisted for *which* complication) raises difficulty when rolling score > high threshold and the current node permits injection; lowers when < low threshold. Emits `DifficultyAdjusted` and may emit `ComplicationInjected` into the session loop (Phase 5).

**Testing**:
- `Unit: rolling score above high threshold at injectable node → ComplicationInjected emitted`
- `Unit: rolling score below low threshold → difficulty lowered, no injection`
- `Unit: adaptive disabled on session → no adjustments regardless of score`

#### 8.3 — Conversational virtual patient/character

**What**: Open-ended natural-language dialogue for communication/decision scenarios.

**Design**: `virtual_patient.py` builds a system prompt from the node's `props` (persona, clinical history, affect) and streams replies via the gateway. Dialogue turns recorded as `session_events` (`event_type='dialogue'`). Safety filter on outputs.

**Testing**:
- `Unit (mocked LLM): patient turn → reply persisted as dialogue event`
- `Unit: persona props injected into system prompt`

#### 8.4 — Coaching (real-time + debrief) & MCP server

**What**: In-session corrective hints and an end-of-session natural-language debrief; expose session context via MCP.

**Design**: Real-time: on a detected error pattern, generate a short corrective `coaching` message (rate-limited). Debrief: after assessment, summarise strengths/gaps into the assessment `ai_analysis` JSONB and a learner-facing narrative. `ai/mcp_server.py` exposes MCP resources/tools: `get_session_state`, `get_action_history`, `get_competency_definitions`, `get_session_metrics` — enabling an external coaching agent (per standards.md MCP section).

**Testing**:
- `Unit (mocked LLM): debrief writes ai_analysis with readiness_prediction and recommended_focus`
- `Integration: MCP get_action_history returns persisted events for the session`
- `Unit: real-time coaching rate-limited to N per minute`

#### 8.5 — Behavioural-signal analysis & skill-decay prediction

**What**: Derive under-pressure features from telemetry; predict decay and schedule spaced-repetition reassessment.

**Design**: `behaviour.py` reads continuous aggregates (motion smoothness, gaze dispersion, hesitation counts) → `behavioural_signals`. `skill_decay.py`: a Celery batch job per competency per user fits a decay curve over historical assessment scores + days-since-last, writes `skill_decay_predictions` (`predicted_decay_date`, `confidence`, `recommended_reassessment`). Reassessment-due dates surface in analytics (Phase 9).

**Testing**:
- `Unit: telemetry with high jitter → elevated stress indicator in behavioural_signals`
- `Unit: declining score history → earlier predicted_decay_date than stable history`
- `Integration: decay job → skill_decay_predictions rows with reassessment dates`

---

## Phase 9: Analytics, Dashboards & Reference Client

### Purpose
Surface the data: learner/instructor dashboards, cohort analytics, skill-gap detection, and the WebXR reference client that validates the full SDK/runtime contract. This makes the platform usable end-to-end by humans, not just APIs.

### Tasks

#### 9.1 — Analytics query API

**What**: Cohort-level aggregates, at-risk flagging, skill-gap detection, reassessment queue.

**Design**: `/v1/analytics/cohorts/{id}` → per-competency avg/median/min/max, `at_risk_count` (below threshold), trend. `/v1/analytics/reassessments` → users with `recommended_reassessment <= today`. Heavy aggregates served from materialised views refreshed on schedule.

**Testing**:
- `Integration: cohort with mixed scores → correct avg + at_risk_count`
- `Integration: user past reassessment date → appears in reassessment queue`

#### 9.2 — Runtime SDK (TypeScript)

**What**: `@simtrain/runtime-sdk` implementing the WebSocket protocol, telemetry batching, and scenario playback.

**Design**: `SimtrainClient.connect(sessionId, token)`; emits typed events (`onStateUpdate`, `onNodeEntered`, `onCoaching`, `onSessionEnded`); `sendAction(action)`, `pushTelemetry(samples)`. Mirrors Phase 5 protocol exactly. C# binding stubs document the same contract for Unity/Unreal.

**Testing**:
- `Unit (Vitest): sendAction serialises correct envelope`
- `Unit: telemetry buffered and flushed at batch size`
- `Integration: SDK against running API → completes a scenario`

#### 9.3 — WebXR reference client + dashboards

**What**: React app: login, scenario browser, flat-screen/WebXR scenario player (via SDK), learner + instructor dashboards.

**Design**: WebXR Device API for browser-VR; flat-screen fallback for no-headset. Player renders the scenario graph as an interactive procedure; dashboards consume Phase 9.1 analytics + Phase 6 reports.

**Testing**:
- `E2E (Playwright): login → browse → run scenario flat-screen → see assessment report`
- `E2E: instructor views cohort dashboard with at-risk learners`

---

## Phase 10: Content Marketplace & Hardening

### Purpose
Enable the open ecosystem differentiator (publisher marketplace with revenue sharing) and bring the platform to production readiness: security hardening (OWASP ASVS), audit logging (SOC 2 / HIPAA / GDPR posture), rate limiting, and the published API/scenario-format contracts. Requires Phase 4 (scenarios) and Phase 3 (identity).

### Tasks

#### 10.1 — Marketplace listings, entitlement & purchases

**What**: Publish scenarios for sale; enforce entitlement at session start; record purchases.

**Design**: `/v1/marketplace/listings` (publisher) with `price_cents`, `revenue_share_pct`; `listing_status` workflow `pending→active→suspended→delisted`. `POST /v1/marketplace/purchases` records org purchase; Phase 5 session start checks entitlement (free, owned-by-org, or purchased). Payout computation (platform fee vs seller payout) as a Celery task; payment provider behind an adapter (Stripe), mockable.

**Testing**:
- `Integration: org without entitlement starts paid scenario → 402`
- `Integration: org purchases listing → entitled, session starts`
- `Unit: payout split = amount * (1 - platform_fee_pct), correct rounding to cents`

#### 10.2 — Security hardening & audit logging

**What**: OWASP ASVS-aligned controls; immutable audit log; data-protection posture for PHI/PII.

**Design**: Input validation everywhere (Pydantic), parameterised queries (no raw interpolation), per-tenant row scoping enforced in repos, rate limiting (Redis token bucket) on auth + write endpoints, security headers, secrets via env only. Append-only `audit_log` capturing actor/action/target/timestamp for assessment, publish, purchase, and access events (SOC 2). PII/PHI fields flagged; GDPR erasure endpoint anonymises user while retaining audit integrity.

**Testing**:
- `Integration: 100 rapid login attempts → rate-limited (429) after threshold`
- `Integration: SQL-injection-style input in filter → safely parameterised, no error/leak`
- `Integration: GDPR erase user → PII nulled, audit_log entries retained`
- `Integration: every assessment/publish/purchase writes an audit_log row`

#### 10.3 — Published contracts & docs

**What**: CI-published OpenAPI 3.1 snapshot and `.simx` JSON Schema; haptic abstraction adapter spec.

**Design**: CI exports `spec/openapi/openapi.json` and validates it; publishes the scenario schema as a versioned artifact; `integrations/haptics/` defines the declarative haptic-request adapter interface (resolve scenario `haptic_profiles` to attached device: OpenHaptics/Touch X or HaptX), with a no-op simulator adapter for CI.

**Testing**:
- `CI: exported OpenAPI validates as OAS 3.1 and diffs against committed snapshot`
- `Unit: simulator haptic adapter satisfies the adapter Protocol`
- `Unit: haptic request for unattached device → resolves to simulator, no crash`

---

## Phase Summary & Dependencies

```
Phase 1: Foundation & Scaffolding        ─── required by everything
    │
Phase 2: Open Scenario Format (.simx)    ─── requires Phase 1
    │
Phase 3: Identity, Tenancy & RBAC        ─── requires Phase 1
    │
Phase 4: Scenario Authoring API          ─── requires Phase 2 + Phase 3
    │
Phase 5: Session Runtime & Telemetry     ─── requires Phase 4
    │
Phase 6: Assessment & Competency Scoring ─── requires Phase 5
    │
    ├── Phase 7: LMS Integration & Standards ─── requires Phase 6   ┐ can be
    └── Phase 8: AI-Native Layer              ─── requires Phase 5+6 ┘ parallelised
              │
Phase 9: Analytics, Dashboards & Ref Client ─── requires Phase 6 (+8 for decay/coaching views)
    │
Phase 10: Marketplace & Hardening         ─── requires Phase 3 + Phase 4 (+5 for entitlement)
```

**Parallelism opportunities:**
- Phase 2 and Phase 3 can be developed concurrently (both depend only on Phase 1).
- Phase 7 (LMS) and Phase 8 (AI) can be developed concurrently once Phase 6 is complete.
- Phase 10.1 (marketplace) can begin after Phase 4 in parallel with Phases 5–6, with entitlement enforcement wired in once Phase 5 lands.
- The TypeScript runtime SDK (9.2) can be built against the Phase 5 protocol spec before the React client (9.3).

---

## Definition of Done (per phase)

1. All tasks in the phase implemented.
2. All unit and integration tests pass (`pytest`); client tests pass (`vitest`/`playwright`) where applicable.
3. `ruff check` and `ruff format --check` pass.
4. `mypy src` passes under `strict`.
5. `docker compose up` builds and the affected services pass their healthchecks.
6. The phase's user-facing capability works end-to-end (demonstrated by at least one E2E or integration test).
7. New configuration options documented in `.env.example` and README.
8. New/changed API endpoints appear in the auto-generated OpenAPI 3.1 document and the committed snapshot is updated.
9. Alembic migration created and `upgrade head` / `downgrade base` verified idempotent (for phases touching the schema).
10. For phases touching `.simx` or public contracts: the JSON Schema / OpenAPI artifacts validate in CI and version bumps are recorded.
```
