# Testing Strategy

Status: **draft for owner review** (issue #11, milestone v0.0.0 - Documentation). Inputs: approved vision (#1, PR #14) and draft documents #3, #4, #6, #7, #8, #9 and #10. v0.1.0 builds the infrastructure and CI gates; feature tests arrive with each feature. Security regression tests below belong in ordinary unit and integration tests. Public-facing hardening and independent penetration tests are deferred until public deployment is contemplated.

## Principles

1. **Test behaviour through public boundaries.** Domain modules are tested through their public functions; the backend through HTTP; the app through the browser. Internal helpers aren't tested directly unless they hold real logic.
2. **Real database, no mocks of our own code.** Legacy tests mocked the data layer and passed while a real bug shipped (D7). Integration tests run against a real PostgreSQL.
3. **Deterministic and offline.** No test calls a football data provider, an LLM or the internet (NFR-43). Time, IDs and randomness are injected.
4. **Every rule has a test that fails without it.** A business rule without a failing-first test is not done.

## Test levels

| Level | Scope | Tooling (proposed, #7) | Owner | Runs |
| --- | --- | --- | --- | --- |
| Unit | Pure logic: squad validation, scoring rules, ranking, formation checks, input parsing | `cargo test`; Vitest for frontend logic | Author of the change | Every PR |
| Integration (backend) | A domain module's public functions against a real PostgreSQL, including transactions, constraints and concurrency | `cargo test` with a per-test database created from migrations | Author | Every PR |
| API contract | Every implemented operation's requests and responses match `docs/api/openapi.yaml`: status codes, schemas, error shape | HTTP tests against the running backend, validated against the spec; spec linting | Author | Every PR |
| Frontend component | Components render states (loading, empty, error, data) and handle input | Vitest and Testing Library | Author | Every PR |
| End-to-end | Critical journeys in a real browser against the full local stack | Playwright, Chromium on PRs; Firefox and WebKit nightly | Author of the journey; owner reviews the list | Every PR (critical set) and nightly (full) |
| Regression | A test reproducing each fixed bug, at the lowest level that shows it | Any of the above | Author of the fix | Every PR |
| Performance | NFR-1 to NFR-4 targets | A load script against the local stack | Maintainers | Before each milestone release |
| Accessibility | WCAG checks on key pages (NFR-46) | Automated checks in Playwright plus a manual keyboard pass | Maintainers | Every PR (automated), each milestone (manual) |

## Critical journeys and rules mapped to tests

| Area | Must be covered | Level |
| --- | --- | --- |
| Authentication | Register, log in, log out; wrong password and wrong username give the same error; revoked token rejected (FR-ACC). Login rate-limit triggers are deferred with FR-ACC-5. | Integration, API, E2E (register and log in) |
| Permissions | Every write endpoint rejects another user's resource (FR-ACC-3, NFR-21); no endpoint returns a password hash (FR-ACC-6) | API, table-driven over all operations |
| Security regression | Unauthorised and cross-account writes are rejected; client-supplied balances and points are rejected; responses contain no credentials; input and database handling stay safe (parameterised queries, size and type limits) | Unit and integration |
| Squad rules | Exactly 15 players, position counts, budget, three per club, no duplicates (FR-SQD) | Unit (table-driven, including boundary values), integration |
| Formations | All 8 legal formations (`3-4-3`, `3-5-2`, `4-3-3`, `4-4-2`, `4-5-1`, `5-2-3`, `5-3-2`, `5-4-1`); invalid formations including `5-3-3`; uniqueness and completeness of the legal set; 11 starters + 4 bench; formation preserved after valid transfers (FR-SQD-5, FR-SQD-6) | Unit, integration |
| Transfers | Atomic batch; balance computed on the server; client-sent balance ignored; history recorded; concurrent transfers on one squad produce one winner and one 409 (FR-TRF) | Integration, API, E2E (one transfer) |
| Deadlines | An edit committed after the deadline applies to the next gameweek; the snapshot is immutable (FR-SQD-7, FR-GW-2) | Integration with an injected clock |
| Scoring | Points from rules and stats; bench excluded; provisional then final; correction creates a new version; re-running gives the same result; total equals the sum of entries (FR-SCO) | Unit (rules), integration (runs), property tests for idempotency and totals |
| Standings | Ranking with ties (FR-STD-1) | Unit |
| Social | Follow twice is a no-op; no self-follow; like once; owner-only, auth-checked edit and delete of own posts and replies, including post deletion; feed order and pagination stable under inserts (FR-SOC) | Integration, API, E2E (post and like) |
| Football data | Ingestion of a fixture snapshot derives records; malformed payload changes nothing downstream; provider outage keeps the app working (FR-DATA-4, NFR-12) | Integration with fixture payloads |
| Uploads | Type and size limits; bad files rejected (FR-PRO-2, NFR-24) | API |

## Test environments and data

- **Local:** local development is supported. One command starts PostgreSQL in a container (#7, NFR-42); tests create isolated databases from migrations and drop them afterwards, so tests can run in parallel. Codex-assisted cloud execution is allowed for development; tests themselves stay deterministic and offline.
- **CI:** the same container image and migrations as local.
- **Football data fixtures:** synthetic players, clubs and statistics generated by a seeded builder; real fixtures and results only from CC0 sources (openfootball) when realism helps. **No recorded FPL or other provider responses are committed** (#5). Adapter tests pin response shapes with synthetic payloads.
- **People:** synthetic usernames and content only; no real personal data.
- **Clock and IDs:** injected, so deadline and ordering tests are deterministic.

## Quality thresholds (proposed for approval)

Coverage percentage alone is not a gate, because it rewards tests that execute code without checking it. Instead:

| Gate | Threshold | Rationale |
| --- | --- | --- |
| Rule coverage | Every requirement ID marked MVP in [MVP scope](../product/mvp-scope.md) has at least one test referencing it by ID | Ties tests to requirements and makes gaps visible |
| Critical journeys | The E2E critical set (register, log in, create squad, transfer, view standings, post and like) passes | These are the product |
| Mutation score | Scoring and squad-rule modules keep a mutation score above an agreed baseline, measured per milestone (not per PR) | Shows the tests actually detect changes in the most important logic |
| Line coverage | Reported, not gated; a large drop on a PR needs an explanation | Visibility without gaming |
| Flaky tests | Zero tolerated in the required set (see policy) | Trust in red CI |

## Required PR checks (merge gates)

1. Format and lint (Rust and frontend).
2. Build.
3. Unit, integration, API contract and component tests.
4. OpenAPI lint.
5. E2E critical set.
6. Dependency vulnerability scan (#12).

All must pass, and the PR needs one independent human approving review (#12). A failing check is fixed or the PR is not merged; required checks are never skipped to merge.

## Failure handling and flaky tests

- A failing required check blocks merge. The author investigates the root cause first; re-running without a reason is not a fix.
- A test that fails intermittently is **quarantined** within one working day: moved out of the required set, with an issue linked in the test, labelled `type:testing`. It must be fixed or deleted within one milestone.
- Bugs found in review or after merge get a regression test in the fixing PR.

## Evidence expected in PRs

- Which requirement IDs the change implements or affects, and which tests cover them.
- For bug fixes: the regression test and proof that it failed before the fix.
- For UI changes: a screenshot or short recording at desktop and mobile widths.
- Any exception to this strategy, with the reason, approved by the owner in the PR.

## Open decisions

1. The mutation-testing baseline and tool.
2. Whether the E2E critical set runs on every PR (proposed) or only on merge to `main`.
3. Browser matrix for nightly E2E.
