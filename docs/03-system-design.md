# pmsaggr system design

Last updated: 11 Dec 2026 · Status: draft for review · Live doc: https://claude.ai/artifact/DhNFeyESRVru4WPQ6uquJV

## Summary

pmsaggr runs as event-driven Go microservices on Kubernetes in AWS Jakarta, with Temporal orchestrating every long-running or multi-step job and NATS JetStream carrying events between services. It implements the [PRD](02-prd.md).

Key decisions:

1. **Go** for all backend services and the MCP server; **TypeScript / Next.js** for the dashboard and admin portal.
2. **Adapters per provider** behind one Go interface. Each adapter declares its capabilities, so the platform knows what is pushed, polled or unavailable.
3. **Two event streams**: raw provider events in, canonical events out. Normalisation and deduplication sit between them.
4. **Temporal** for orchestration: backfills, polling schedules, nightly reconciliation, token refresh and agent writes that wait for human approval.
5. **PostgreSQL** as the canonical store with row-level security per tenant; **Redis** for rate limits and idempotency; **S3** for the raw payload archive.
6. **Start with 5 backend deployables**, not 12. Services are separate Go modules in one monorepo and split out only when load or team size requires it.
7. **Data stays in Indonesia** (AWS ap-southeast-3) for PDP law compliance.

## Architecture overview

```mermaid
flowchart TB
    subgraph Clients
        APPS[Hotel-tech apps]
        WEB[Web: dashboard, admin]
        AGENTS[AI agents - MCP clients]
    end
    EDGE[Edge: ALB + Envoy Gateway<br/>auth, tenant resolution, rate limits]
    subgraph Deployables
        API[api<br/>api, connect, tenancy, audit]
        MCP[mcp<br/>MCP tools over the public API]
        DELIVERY[delivery<br/>webhooks out, notify]
        INGEST[ingest<br/>webhooks and streams in]
    end
    NATS[(NATS JetStream<br/>raw.&gt; in, canonical.&gt; out)]
    WORKER[worker<br/>normalizer, monitor, Temporal workflows and activities<br/>adapters: Apaleo, Mews, Cloudbeds, Guesty, Hostaway, eZee]
    TEMPORAL[Temporal<br/>schedules, retries, approvals]
    subgraph Stores
        PG[(PostgreSQL)]
        REDIS[(Redis)]
        S3[(S3 raw archive)]
        KMS[KMS + Secrets]
    end
    PMS[PMS providers and Duetto RMS - external]

    APPS --> EDGE
    WEB --> EDGE
    AGENTS --> EDGE
    EDGE --> API
    EDGE --> MCP
    MCP --> API
    PMS --> INGEST
    INGEST --> NATS
    NATS --> DELIVERY
    NATS <--> WORKER
    WORKER <--> TEMPORAL
    WORKER --> PG
    API --> PG
    WORKER <--> PMS
    WORKER --> REDIS
    INGEST --> S3
    WORKER --> KMS
```

PMS events enter through `ingest`, flow through NATS to the `worker`, which normalises them into PostgreSQL and republishes canonical events for `delivery`. Adapters in the `worker` call PMS APIs for backfill, polling and approved writes. `api` and `mcp` read the canonical store; `mcp` goes through `api`, never around it.

## Tech stack

The stack favours managed services and a small set of well-known tools so a team of 3 to 5 engineers can run it.

| Layer | Choice | Why |
| --- | --- | --- |
| Backend language | Go 1.23+ | Strong concurrency for many PMS connections, small containers, team familiarity |
| Web apps | Next.js (React, TypeScript), Tailwind with DESIGN.md tokens | Customer dashboard and admin portal from one codebase |
| Internal APIs | gRPC with Protobuf (buf) | Typed contracts between services |
| Public API | REST + JSON, OpenAPI 3.1 spec | What hotel-tech developers expect |
| MCP | Official MCP Go SDK, Streamable HTTP transport | Same language as the rest of the backend |
| Messaging | NATS JetStream | Durable streams, replay, per-subject ordering, light to operate |
| Orchestration | Temporal (Temporal Cloud or self-hosted) | Durable workflows, retries, schedules, human-approval signals |
| Canonical store | PostgreSQL 16 (Amazon RDS) | Relational model, row-level security, partitioned event tables |
| Cache and limits | Redis (ElastiCache) | Token-bucket rate limits per provider credential, idempotency keys |
| Raw archive | Amazon S3 | Every raw provider payload kept for replay and audit |
| Secrets | AWS KMS + Secrets Manager | Envelope encryption of PMS credentials per tenant |
| Identity | OIDC provider (Zitadel or Auth0) | Dashboard SSO and MFA; API keys and OAuth client credentials for the API |
| Container platform | Kubernetes (Amazon EKS) | Container orchestration, autoscaling per service |
| Edge | AWS ALB + Envoy Gateway | TLS, routing, per-tenant rate limits |
| Infrastructure as code | Terraform | Repeatable environments |
| CI/CD | GitHub Actions, Argo CD (GitOps) | Build, test, then declarative deploys |
| Observability | OpenTelemetry, Prometheus, Grafana, Loki, Tempo, Sentry | Metrics, logs, traces per tenant and per provider |

## Services

Twelve logical services, grouped into five backend deployables plus the web app for the MVP. Each service owns its tables and talks to others through gRPC or NATS subjects, never another service's tables.

| Service | Responsibility | Owns | MVP deployable |
| --- | --- | --- | --- |
| api | Public REST API over the canonical model; turns write requests into workflow commands | Read access to canonical tables | `api` |
| connect | PMS connection flows (OAuth 2.0, API keys), credential storage, token refresh triggers | `connections`, encrypted credentials | `api` |
| tenancy | Tenants, users, property memberships and roles (FR-16), plans, API keys, usage metering | `tenants`, `memberships`, `api_keys`, `usage` | `api` |
| audit | Append-only log of admin actions and agent writes | `audit_log` | `api` |
| ingest | Receives PMS webhooks, WebSockets and streams; verifies signatures; archives raw payloads; publishes raw events | S3 raw archive | `ingest` |
| normalizer | Maps raw events to canonical entities, deduplicates, upserts the canonical store, publishes canonical events | Canonical tables, `events` | `worker` |
| adapters | One Go package per provider; calls PMS APIs under rate limits; runs as Temporal activities | Provider cursors | `worker` |
| orchestrator | Temporal workflows: backfill, polling, reconciliation, token refresh, approved writes | Temporal state | `worker` |
| monitor | Evaluates alert rules on canonical events; computes coverage scores | `alerts`, `rules`, `coverage` | `worker` |
| delivery | Delivers canonical events to customer webhooks and SSE; signs, retries, dead-letters | `subscriptions`, `deliveries` | `delivery` |
| notify | Sends alerts by email, WhatsApp and Slack | Templates | `delivery` |
| mcp | MCP server exposing tools and resources over the canonical model | None; calls `api` | `mcp` |

The `web` deployable (Next.js) serves the customer dashboard and the admin portal through a backend-for-frontend that calls `api`.

Scaling: `ingest` and `delivery` scale on request rate; `worker` scales on Temporal task-queue backlog, with one task queue per provider so a slow PMS cannot starve the others.

## Event pipeline

```mermaid
flowchart TB
    PUSH[Push<br/>PMS webhook or stream]
    POLL[Poll<br/>PollProvider, every 5 min]
    REPAIR[Repair<br/>Reconcile, nightly, last 7 days]
    INGEST[ingest<br/>verify signature, archive to S3]
    ADAPTER[adapter activity - Temporal<br/>FetchChanges under the provider rate limit, diff against last snapshot]
    RAW[(raw.&lt;tenant&gt;.&lt;provider&gt; stream)]
    NORM[normalizer<br/>map to canonical model · drop duplicates by idempotency key · upsert PostgreSQL]
    CANON[(canonical.&lt;tenant&gt;.&lt;property&gt;.&lt;type&gt; stream)]
    DELIVERY[delivery<br/>customer webhooks and SSE<br/>signed, retried, dead-lettered]
    MONITOR[monitor<br/>alert rules, coverage score]
    AUDIT[tenancy and audit<br/>usage metering, audit log]

    PUSH --> INGEST --> RAW
    POLL --> ADAPTER
    REPAIR --> ADAPTER
    ADAPTER --> RAW
    RAW --> NORM --> CANON
    CANON --> DELIVERY
    CANON --> MONITOR
    CANON --> AUDIT
```

All three paths publish to the same raw stream, so the normalizer is the only place that maps and deduplicates. Every consumer reads canonical events only and never needs to know which PMS produced them.

## Orchestration

Two layers of orchestration: Kubernetes runs and scales the containers, and Temporal runs the business processes that span many steps, minutes or human decisions.

Temporal is used for anything that must survive a crash, retry safely or wait. Short, stateless work (normalising one event, delivering one webhook) stays on NATS consumers.

| Workflow | Trigger | Steps | Failure handling |
| --- | --- | --- | --- |
| `ConnectProperty` | Customer finishes OAuth or adds an API key | Validate credentials, discover properties, register webhooks, start backfill, start polling schedule | Rolls back webhook registration; connection marked failed with reason |
| `Backfill` | New connection, or admin request | Page through reservations, rates, availability and guests for a date window; publish as raw events | Resumes from last cursor after any crash |
| `PollProvider` | Temporal schedule per connection (for example every 5 min) | Fetch changed records since cursor, diff against last snapshot, publish changes | Exponential backoff on 429 and 5xx; alerts after 3 failed runs |
| `Reconcile` | Nightly at 03:00 local per tenant | Full read of the last 7 days, compare with the canonical store, replay missed events | Report lists every repaired record |
| `RefreshToken` | Timer before OAuth token expiry | Refresh, re-encrypt, store | Connection marked expired; tenant notified; ingest paused |
| `AgentWrite` | MCP write tool or API write request | Validate, create approval request, wait for approve or reject signal, execute through adapter, verify by read-back, audit | Times out after 24 h; never executes without approval |
| `RateLoop` (P2) | RMS decision received | Validate rates, write to PMS, confirm | Rejected writes reported to RMS |

Each provider gets its own Temporal task queue (`adapter-mews`, `adapter-cloudbeds`, …) and its own Redis token bucket per credential, which enforces that provider's documented limit (for example Guesty 15 requests/s).

## Provider adapter framework

Every PMS is one Go package implementing the same interface; adding a provider means writing one adapter plus its mapping tests, with no change to the rest of the platform.

```go
package provider

// Capability says how a process reaches pmsaggr for this provider.
type Mode int

const (
	Unavailable Mode = iota
	Polled
	Pushed
)

type Capabilities struct {
	Reservations Mode
	Availability Mode
	Rates        Mode
	Folios       Mode
	RoomStatus   Mode
	Messages     Mode
	Writes       []WriteKind // e.g. WriteRate, WriteReservationStatus
	RateLimit    Limit       // documented per-credential limit
}

type Adapter interface {
	ID() string // "mews", "cloudbeds", ...
	Capabilities() Capabilities

	// Connection lifecycle
	Authorize(ctx context.Context, req AuthRequest) (Credential, error)
	DiscoverProperties(ctx context.Context, c Credential) ([]PropertyRef, error)
	RegisterWebhooks(ctx context.Context, c Credential, callbackURL string) error

	// Inbound: push events and polling
	VerifyWebhook(r *http.Request) (RawEvent, error)
	FetchChanges(ctx context.Context, c Credential, cur Cursor) ([]RawRecord, Cursor, error)

	// Mapping to the canonical model
	Normalize(raw RawEvent) ([]canonical.Change, error)

	// Outbound writes, only for kinds listed in Capabilities.Writes
	Execute(ctx context.Context, c Credential, cmd canonical.Command) (Result, error)
}
```

- **Capabilities drive behaviour.** `Pushed` processes get webhooks; `Polled` processes get a `PollProvider` schedule; `Unavailable` processes show as such in the coverage score.
- **Contract tests per adapter** replay recorded provider payloads (stored in S3) through `Normalize` and compare against golden canonical output. A vendor API change breaks a test before it breaks a customer.
- **Initial adapters:** Apaleo, Guesty (M1); Mews, Cloudbeds, Hostaway (M2); eZee (M3).

## Canonical data model and event schema

All providers map into one tenant-scoped model; every record keeps its source provider and source ID so it can always be traced back.

| Entity | Key fields | Notes |
| --- | --- | --- |
| Tenant | id, plan, region | Every other row carries `tenant_id` |
| Connection | id, provider, status, credential_ref, capabilities | One per PMS account |
| Property | id, connection_id, name, timezone, currency | |
| UnitType / Unit | id, property_id, name, capacity | Room type and room, or villa listing |
| Reservation | id, property_id, status, arrival, departure, guest_id, channel, total, source_id | Status set: `pending`, `confirmed`, `checked_in`, `checked_out`, `cancelled`, `no_show` |
| Guest | id, name, email, phone (encrypted), country | Personal data encrypted at column level |
| RatePlan / Rate | id, unit_type_id, date, amount, currency, restrictions | |
| Availability | unit_type_id, date, available, closed | |
| Folio / Charge | id, reservation_id, amount, type, posted_at | |
| RoomStatus | unit_id, state, updated_at | `clean`, `dirty`, `inspected`, `out_of_order` |
| Event | id, tenant_id, type, entity_ref, occurred_at, source, idempotency_key | Partitioned by day; 7-day hot window, then S3 |
| Membership | user_id, tenant_id, role, property_ids | Roles: owner, manager, front_desk, viewer; owner covers all properties (FR-16) |

Canonical event envelope sent to customers and stored internally:

```json
{
  "id": "evt_01JF8Z3K2Q9V",
  "type": "reservation.status_changed",
  "tenant_id": "ten_bali_villa",
  "property_id": "prop_sawah_ubud",
  "occurred_at": "2026-12-11T06:31:12Z",
  "received_at": "2026-12-11T06:31:14Z",
  "source": { "provider": "guesty", "mode": "push", "source_id": "65a1f" },
  "idempotency_key": "guesty:65a1f:status:confirmed:1733898672",
  "data": { "reservation_id": "res_8812", "from": "pending", "to": "confirmed" }
}
```

The idempotency key is derived from provider, source ID, change and source timestamp, so duplicate pushes, retries and reconciliation replays collapse into one event.

## MCP server design

The MCP server is a thin, stateless layer over the public API: it never talks to a PMS directly, so every agent call gets the same tenancy, rate limits and audit as an API call.

- **Transport:** Streamable HTTP at `https://mcp.pmsaggr.com`, authenticated with OAuth 2.1 (MCP authorization spec) or a scoped `mcp_live_` key.
- **Read tools (M2):** `get_reservations`, `get_availability`, `get_rates`, `get_folio`, `list_alerts`, `get_coverage`.
- **Write tools (M3):** `update_rate`, `update_reservation_status`, `set_room_status`. Each starts an `AgentWrite` workflow and returns `pending_approval` with an approval ID; the agent can poll `get_write_status`.
- **Resources:** `property://{id}/snapshot` (today's arrivals, departures, occupancy, open alerts).
- **Scopes:** per key and per property, for example `reservations:read`, `rates:write`. Write scopes always require approval; there is no bypass flag.
- **Guardrails:** input validation against the canonical model, rate limits per key, and a full audit record of tool, arguments, approver and result.

## Multi-tenancy and security

Tenant and property isolation are enforced at four layers so one bug cannot leak another tenant's data.

1. **Edge:** every request resolves to one tenant from its API key, OAuth token or session; the tenant ID travels in a signed internal header.
2. **Service:** every query and NATS subject is tenant-scoped (`canonical.{tenant}.{property}.{type}`).
3. **Database:** PostgreSQL row-level security on `tenant_id`; each request sets `app.tenant_id` and policies reject anything else.
4. **Property (FR-16):** every user and API key carries a role and a set of property IDs from `memberships`; the API adds `property_id = ANY(:allowed)` to every query, alerts and events are delivered only for allowed properties, and `AgentWrite` checks that the approver is an owner or manager of that property.

Other controls:

- **PMS credentials:** envelope-encrypted with a per-tenant data key from AWS KMS; decrypted only inside adapter activities, never logged.
- **Inbound webhooks:** signature checked where the provider signs (Guesty, Apaleo); Basic auth plus IP allowlist where it does not (Hostaway); unique unguessable callback URL per connection.
- **Outbound webhooks:** HMAC-SHA256 signature and timestamp header; customers can rotate secrets.
- **Personal data:** guest email and phone encrypted at column level; masked in the admin portal; retention per tenant setting; data stays in ap-southeast-3.
- **Admin access:** SSO with MFA, role-based permissions, read-only view-as-tenant, every action audited.
- **Supply chain:** signed container images, dependency scanning in CI, least-privilege IAM roles per service.

## Infrastructure, deployment and observability

One AWS region (ap-southeast-3, Jakarta) across three availability zones, with three environments: `dev`, `staging` and `prod`.

| Area | Design |
| --- | --- |
| Compute | EKS with managed node groups; one namespace per environment; HPA on CPU and custom metrics (request rate, Temporal backlog) |
| Data | RDS PostgreSQL Multi-AZ with read replica for dashboards; ElastiCache Redis; S3 with lifecycle to Glacier after 90 days |
| Messaging | NATS JetStream cluster, 3 nodes across AZs, streams `raw.>` and `canonical.>` with 7-day retention |
| Orchestration | Temporal Cloud at launch (no cluster to run), with workflow payloads encrypted client-side by a Temporal codec so guest data never leaves Jakarta in readable form; confirm region availability, else self-host on EKS |
| Delivery | GitHub Actions builds, tests and signs images; Argo CD syncs Helm charts from the `deploy` repo; canary for `ingest` and `delivery` |
| Secrets | External Secrets Operator pulls from AWS Secrets Manager |
| Observability | OpenTelemetry in every service; Grafana dashboards per provider and per tenant; alerts on delivery success under 99.5%, p95 lag over 60 s, DLQ growth |
| Backups | RDS point-in-time recovery 14 days; S3 versioning; NATS stream snapshots daily |
| Disaster recovery | RPO 15 min, RTO 4 h; raw archive in S3 allows full rebuild of the canonical store by replay |

## Repository layout and build order

One Go monorepo keeps shared contracts in sync; the web app and infrastructure live beside it.

```text
pmsaggr/
  cmd/                 # one main per deployable
    api/  ingest/  worker/  delivery/  mcp/
  internal/
    canonical/         # model, events, idempotency
    provider/          # Adapter interface, capabilities
    adapters/          # apaleo/ mews/ cloudbeds/ guesty/ hostaway/ ezee/
    workflows/         # Temporal workflows and activities
    normalizer/  delivery/  monitor/  tenancy/  audit/  connect/
    platform/          # db, nats, redis, kms, otel helpers
  proto/               # gRPC contracts (buf)
  api/openapi.yaml     # public REST spec
  web/                 # Next.js dashboard and admin portal
  deploy/              # Helm charts, Argo CD apps
  infra/               # Terraform
  testdata/providers/  # recorded payloads for contract tests
```

Build order for M1:

1. `canonical` model, event envelope and idempotency.
2. `provider` interface and the Apaleo adapter with contract tests.
3. `ingest` → NATS `raw` → `normalizer` → PostgreSQL → NATS `canonical`.
4. Temporal `ConnectProperty`, `Backfill` and `PollProvider` workflows.
5. Public REST API v0 and outbound webhook `delivery`.
6. Guesty adapter, proving two providers flow into one stream (gate B).

## Decisions and alternatives considered

| Decision | Chosen | Alternatives | Reason |
| --- | --- | --- | --- |
| Service granularity | 12 logical services in 5 deployables | Full microservices from day one | Small team; split when load or ownership requires |
| Messaging | NATS JetStream | Kafka (MSK), Redpanda, SQS | Replay and ordering with far less operational load; revisit above 50M events/day |
| Orchestration | Temporal | Hand-built cron and queues, AWS Step Functions | Durable retries, schedules and human-approval waits in Go code |
| Language | Go | TypeScript, Kotlin | Concurrency, small images, team skill |
| Canonical store | PostgreSQL | MongoDB, DynamoDB | Relational model, row-level security, mature tooling |
| Cloud and region | AWS Jakarta | GCP Jakarta | Mature managed services in-region, PDP data residency; GCP is a valid equal |
| MCP placement | Thin layer over public API | MCP calling adapters directly | One path for tenancy, limits and audit |

Open decisions:

- [ ] Temporal Cloud or self-hosted after pilots (cost versus operations)
- [ ] Identity provider: Zitadel (self-host) or Auth0 (managed)
- [ ] Customer event delivery beyond webhooks: SSE only, or also a NATS or Kafka bridge for large vendors
