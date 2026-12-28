# System Architecture

Status: **draft for owner review** (issue #8, milestone v0.0.0 - Documentation). Inputs: approved vision (#1, PR #14) and draft documents #2 to #7. It assumes the proposed stack in [technology stack](technology-stack.md) (Axum, PostgreSQL with SQLx, React with Vite). The rebuild is a greenfield frontend plus a Rust backend; the frontend choice is owned by #7. If #7 changes, the component boundaries here still hold.

## Shape: a modular monolith

One Rust backend process, one web frontend, one PostgreSQL database, plus a background worker that is the same binary run in a different mode. Modules inside the backend have explicit boundaries, so one could be extracted later if evidence demands it. See [ADR 0004](../adr/0004-modular-monolith.md).

```mermaid
flowchart LR
  subgraph Clients
    Web[Web app<br/>React SPA]
    Future[Future clients<br/>native apps, agents]
  end
  subgraph Backend[Rust backend, one binary]
    API[HTTP API<br/>/api/v1]
    Worker[Worker mode<br/>scheduled jobs]
    Modules[Domain modules]
  end
  DB[(PostgreSQL)]
  Files[(File storage<br/>interface)]
  Provider[Football data<br/>provider adapter]

  Web -->|HTTPS + bearer token| API
  Future -.->|same player-facing API, post-MVP| API
  API --> Modules
  Worker --> Modules
  Modules --> DB
  Modules --> Files
  Worker -->|fetch snapshots| Provider
```

## Monorepo layout (proposed)

```text
backend/
  Cargo.toml              workspace
  crates/
    app/                  binary: HTTP server and worker modes, configuration, wiring
    http/                 routes, request/response types, auth extractor, error mapping
    accounts/             accounts, sessions, profiles
    game/                 squads, transfers, gameweeks, scoring, standings
    social/               follows, posts, replies, likes, feed
    football_data/        provider-neutral model, adapters, ingestion
    storage/              file storage interface (local-development-compatible; product choice deferred)
    db/                   connection pool, migrations, transaction helper
frontend/
  package.json            pnpm workspace
  src/                    React app
  src/api/                client generated from docs/api/openapi.yaml
docs/
  api/openapi.yaml        API contract (#10)
compose.yaml              local PostgreSQL
```

## Module responsibilities and dependency direction

| Module | Owns | May depend on |
| --- | --- | --- |
| `http` | Routing, authentication extractor, validation of request shapes, error responses | Domain modules (their public functions only) |
| `accounts` | Accounts, credentials, sessions, profiles, favourite club reference | `db`, `storage` |
| `game` | Squads, line-ups, transfers, gameweek snapshots, scores, standings | `db`, `football_data` (read-only queries) |
| `social` | Follows, posts, replies, likes, feed | `db`, `storage`, `accounts` (user existence) |
| `football_data` | Players, clubs, gameweeks, fixtures, raw match statistics, provider references, ingestion | `db` |
| `storage` | Saving and serving uploaded images | none |
| `db` | Pool, migrations, transactions | none |

Rules:
- Dependencies point from `http` to domain modules to `db`. Domain modules never depend on `http`.
- A module reads another module's data only through that module's public functions, never its tables. This keeps extraction possible.
- No module calls a football data provider except `football_data`'s ingestion, and only in worker mode (FR-DATA-4).

## Key flows

### Request handling

1. The web app sends a request with its bearer token.
2. `http` resolves the session to a user (NFR-20), validates the shape, and calls a domain function with the acting user.
3. The domain module checks business rules and permissions (NFR-21), runs one database transaction, and returns a result or a typed error.
4. `http` maps typed errors to the single error shape and status codes (#6).

### Transfer (FR-TRF)

```mermaid
sequenceDiagram
  participant C as Client
  participant H as http
  participant G as game
  participant D as PostgreSQL
  C->>H: POST /users/me/transfers (players out/in, Idempotency-Key)
  H->>G: make_transfers(user, swaps)
  G->>D: BEGIN; lock user's squad row
  G->>D: read current prices
  G->>G: validate shape, budget, club limit
  G->>D: update squad, insert transfer records
  G->>D: COMMIT
  G-->>H: new squad and balance
  H-->>C: 200
```

### Gameweek deadline and scoring

1. The worker ingests provider data into immutable snapshots, then derives players, fixtures, gameweeks and raw statistics (#5).
2. At a gameweek deadline, the worker snapshots every squad for that gameweek in one transaction (FR-GW-2).
3. When new statistics arrive, the worker recomputes provisional scores for the gameweek's snapshots from FootyCouch's scoring rules (FR-SCO-1, FR-SCO-3). When the provider marks the gameweek final, scores become final; later corrections create new score versions (FR-SCO-4).
4. Standings are recomputed once per scoring run, not per squad (legacy D3).

A database advisory lock per job and gameweek stops two workers running the same job (NFR-16).

## Data ownership and transactions

- Each table belongs to exactly one module (the domain model in #9 assigns them).
- A user request is one transaction in one module. Cross-module needs inside a request (for example, `social` checking a user exists) are read-only calls.
- Scoring writes are idempotent: recomputing replaces the provisional version for the same inputs (FR-SCO-6).

## Integration failure handling

| Failure | Behaviour |
| --- | --- |
| Provider unavailable or slow | Ingestion retries with backoff and records the failure; the app keeps serving the last good data (NFR-12) |
| Provider returns malformed data | The snapshot is stored but not derived; the job fails visibly; nothing downstream changes |
| Worker crash mid-job | The job's transaction rolls back; the next run starts from stored snapshots |
| Database unavailable | Requests fail with 503; readiness check fails (NFR-45) |
| Image storage failure | The upload fails; no profile or post points at a missing file |

## Cross-cutting concerns

- **Security:** authentication and authorisation in one extractor and the domain functions; size limits; server-owned rules (NFR-20 to NFR-24). Rate limiting middleware is deferred until before public access (NFR-25).
- **Internal work:** scheduled processing, maintenance and authorised administrative work run in worker or operational paths and need not use the player-facing endpoints.
- **Observability:** structured JSON logs with request and job IDs; health and readiness endpoints (NFR-44, NFR-45).
- **Configuration:** environment variables only (NFR-30).
- **Testing:** each domain module is tested through its public functions against a real database; `http` is tested against the OpenAPI document (#11).

## Future service extraction

Extract a module into its own service only when there is evidence, such as:
- it needs to scale independently (for example ingestion load)
- it has a different availability requirement
- a separate team owns it

Until then, one process is simpler to run for local development (#4), test and secure. Module boundaries above are what make a later extraction cheap.

## Future clients and agents

Native apps and post-MVP agents call the same shared versioned player-facing `/api/v1`. Agents are accounts flagged as AI in `accounts` (FR-API-2). No module exposes a privileged player path for them. Internal scheduled jobs, maintenance and admin work are exempt from those player-facing endpoints. "Public" in API wording does not imply public deployment.

## Open decisions

1. Approve the modular monolith and the module list.
2. Whether the worker runs as a separate process (proposed) or inside the API process for local simplicity.
3. Image serving: from the backend (proposed for the MVP) or directly by the file store.
