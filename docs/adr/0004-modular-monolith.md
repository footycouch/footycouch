# ADR 0004: Modular monolith backend

- Status: Proposed (issue #8)
- Date: 2026-12-06

## Context

FootyCouch has a small team, supports local development (#1, #4), and has strong consistency needs across squads, transfers and scoring. Hosting is deferred, and there is no public MVP deployment. #8 asks for a modular monolith and to avoid premature microservices.

## Decision

Build one Rust backend binary with internal crates per domain module (accounts, game, social, football data), run in two modes: HTTP server and worker. Modules interact only through public functions and own their own tables.

## Consequences

- One process and one database to run, test and secure.
- Transactions stay local; no distributed consistency problems.
- Boundaries are enforced by crate dependencies, so accidental coupling fails to compile.
- Scaling is whole-process until a module is extracted, which is acceptable at MVP scale (NFR-3).

## Alternatives

Microservices (operational cost with no current benefit); a single crate without module boundaries (cheaper now, expensive to untangle later).
