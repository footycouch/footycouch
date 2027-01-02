# ADR 0001: Backend framework and sessions

- Status: Proposed (issue #7)
- Date: 2026-12-06

## Context

The Rust backend is confirmed (#1). It must serve one shared versioned player-facing API for every client (#6), enforce every rule on the server, and support local development (#4). Logout must invalidate credentials (FR-ACC-4).

## Decision

Use Axum on the Tokio runtime, with Tower middleware for timeouts, request IDs and tracing. Rate limiting middleware is deferred until before public access (NFR-25). Use opaque, random session tokens stored hashed in PostgreSQL and sent as a bearer token.

## Consequences

- Middleware comes from the shared Tower ecosystem, not framework-specific plugins.
- Sessions are revocable and auditable. Each authenticated request does one indexed lookup, which is negligible at MVP scale.
- JWTs were rejected because revocation would need a deny list anyway.

## Alternatives

Actix Web (comparable, less Tower-native), Rocket (smaller maintainer base). See [technology stack](../architecture/technology-stack.md).
