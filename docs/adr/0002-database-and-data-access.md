# ADR 0002: Database and data access

- Status: Proposed (issue #7)
- Date: 2026-12-06

## Context

Squads, transfers and scoring need transactions and integrity constraints (NFR-10, NFR-11). The legacy schema couldn't even be reconstructed from the repository (D14). Local development is supported; hosting is deferred.

## Decision

Use PostgreSQL, run locally with Docker Compose or Podman Compose. Access it with SQLx: plain SQL checked at compile time against the schema, and SQLx migrations checked into the repository as the only way the schema changes.

## Consequences

- Integrity rules (one squad per user, one like per user per post, unique usernames) are database constraints, not just application checks.
- Integration tests run against a real PostgreSQL, never a mock.
- Contributors need a container runtime for the database.

## Alternatives

SQLite (simpler setup, weaker concurrency and constraints), Diesel (typed DSL, extra learning cost), SeaORM (more abstraction than needed).
