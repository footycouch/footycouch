# Technology Stack

Status: **draft for owner review** (issue #7, milestone v0.0.0 - Documentation). Inputs: approved vision (#1, PR #14) and draft documents #2 to #6. **Confirmed:** a greenfield frontend and a Rust backend; the frontend technology choice is owned here (#7). Everything except the Rust backend is a **proposal**; nothing is installed or adopted until the owner approves it. Exact versions are pinned when v0.1.0 sets up the repository. Local development is supported. Hosting and storage product choices are deferred.

## Criteria

Each choice is judged on:
- maintainability for a small team
- correctness and security
- ecosystem maturity
- licence (permissive preferred)
- cost (keep the MVP inexpensive; paid cloud services are allowed, and hosting is deferred)
- local development footprint (the stack must run for local development, #4)
- suitability for AI-assisted development (well-known, well-documented, strongly typed, so generated code is easy to check)

## Recommendation summary

| Layer | Recommended | Main alternative | Decision record |
| --- | --- | --- | --- |
| Backend framework | Axum on Tokio | Actix Web | [ADR 0001](../adr/0001-backend-framework.md) |
| Database | PostgreSQL | SQLite | [ADR 0002](../adr/0002-database-and-data-access.md) |
| Data access and migrations | SQLx with its migration tool | Diesel, SeaORM | ADR 0002 |
| Frontend | React with TypeScript, built with Vite as a single-page app | Next.js | [ADR 0003](../adr/0003-frontend.md) |
| API description | Hand-written OpenAPI 3.1 (spec-first), validated in CI | Generated from Rust code (utoipa) | ADR 0003 |
| Password hashing | Argon2id (`argon2` crate) | bcrypt | (NFR-22) |
| Sessions | Opaque, revocable session tokens stored in the database | JWT | ADR 0001 |
| Local environment | Docker Compose (or Podman Compose) for PostgreSQL; backend and frontend run natively | Everything in containers | ADR 0002 |
| Package management | Cargo workspace; pnpm workspace | npm | |
| Testing | `cargo test` with a real PostgreSQL for integration tests; Vitest; Playwright for end-to-end | Cypress | (#11) |

## Backend

| Candidate | For | Against |
| --- | --- | --- |
| **Axum** | Built on Tokio, Tower and Hyper, which are the core of the Rust async ecosystem; Tower middleware (timeouts, tracing) is reusable; small API surface, so code reads predictably; MIT licence | Fewer built-in batteries than some frameworks; you assemble pieces |
| Actix Web | Mature and fast; MIT or Apache-2.0 | Its own actor-influenced runtime conventions; middleware is less shared with the wider Tower ecosystem |
| Rocket | Ergonomic | Smaller maintainer base and slower release history than the two above |

Recommendation: Axum. Performance differences between Axum and Actix are irrelevant at FootyCouch's scale (NFR-3); ecosystem fit and readability matter more.

## Database and data access

| Candidate | For | Against |
| --- | --- | --- |
| **PostgreSQL** | Transactions, constraints, partial and unique indexes, and row locking cover squad, transfer and scoring integrity (NFR-10); free licence; runs locally in a container; the default for any later hosted deployment | A separate service to run locally |
| SQLite | Zero setup | Weaker concurrent writes and fewer constraint features; a later move to PostgreSQL would be a migration project |
| **SQLx** | Plain SQL checked against the schema at compile time; built-in migrations; async; no DSL to learn | SQL is written by hand |
| Diesel | Strong typed query builder | Its DSL is a learning cost, and async needs an extra crate |
| SeaORM | Active-record style, async | More abstraction than this domain needs |

## Frontend

| Candidate | For | Against |
| --- | --- | --- |
| **React + TypeScript + Vite (SPA)** | The largest ecosystem and the most familiar to contributors and AI tools; Vite is a fast, simple build; the SPA talks only to the shared versioned player-facing API, which keeps the one-API-for-every-client principle honest (#6) | No server-side rendering; fine for a logged-in app |
| Next.js | Server rendering and routing built in | Adds a Node server and its own backend layer next to the Rust API, which is the duplication #6 avoids; heavier locally |
| SvelteKit, Leptos (Rust) | Smaller bundles; Leptos keeps one language | Smaller ecosystems; Leptos is younger and narrows the contributor pool |

A TypeScript client is generated from the OpenAPI document, so the frontend can't drift from the API.

## Local development and tooling

- One command starts the environment (NFR-42): PostgreSQL in Compose, then the backend and the Vite dev server. A task runner is optional; `just` is proposed only if the scripts outgrow Cargo and pnpm scripts.
- Docker Desktop's licence requires a paid subscription for larger organisations; FootyCouch is not affected today, and Podman or Docker Engine are free alternatives.
- Tool versions pinned with `rust-toolchain.toml` and `packageManager` in `package.json`.
- Image storage must work for local development. The actual storage product is deferred; local disk is a possible implementation behind the storage interface, not a mandated MVP constraint.

## Rejected for the MVP

- Microservices, message brokers, Redis or a search engine: no MVP requirement needs them (#4); revisit with evidence.
- Any LLM or AI service in the product (#1).
- Choosing a hosting provider now. Hosting is deferred; paid cloud services are allowed for development.
- MVP rate-limit middleware. Rate limiting is deferred until before public access (NFR-25).

## Open decisions

1. Approve or replace each recommendation above.
2. Docker or Podman as the documented default.
3. Spec-first OpenAPI (recommended) or generated from code.
