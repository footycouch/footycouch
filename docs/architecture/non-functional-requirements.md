# Non-Functional Requirements

Status: **draft for owner review** (issue #4, milestone v0.0.0 - Documentation). Inputs: approved [vision](../product/vision.md) (#1, PR #14), draft [legacy audit](../research/legacy-audit.md) (#2), and draft [functional requirements](../product/functional-requirements.md) (#3). Documentation only; v0.1.0 - Repository Maintainability implements the engineering processes.

Every numeric target below is a **proposal for approval**, with its rationale. "NFR-n" IDs let later documents and tests refer to them.

## Operating constraints (from the approved vision)

- Local development is supported. Codex-assisted development, including Codex cloud execution and usage, is allowed.
- There is no ban on paid cloud services, and zero AI spend is not mandatory. The MVP product itself still has no LLM dependency or AI participants.
- No public MVP deployment. Hosting and execution strategy are deferred.
- Nothing here selects a hosting provider or a storage product. Future deployability is preserved (NFR-30 to NFR-32). Storage must work for local development; the actual storage choice is deferred (#7).

## Hardware assumption

Targets assume one developer machine: 4 CPU cores, 16 GB RAM, SSD, running the backend, frontend, database and test suite together. If the owner's hardware differs, the targets scale with it. **OPEN:** confirm the reference machine.

## Performance and scalability

| ID | Requirement | Target (proposed) | Rationale |
| --- | --- | --- | --- |
| NFR-1 | API read latency | p95 under 200 ms for reads, at the load in NFR-3 | Feels instant on a local network; leaves room for a hosted deployment later |
| NFR-2 | API write latency | p95 under 500 ms for squad, transfer and social writes | Writes run validation and a transaction |
| NFR-3 | Local load test | 1,000 users with squads, 50 concurrent active users, sustained for 10 minutes without errors | Far above local MVP use; proves the design isn't single-user |
| NFR-4 | Scoring run | One gameweek for 10,000 squads in under 60 s | Scoring is a batch job; it must stay fast as data grows |
| NFR-5 | Feed and lists | Every list endpoint is paginated, with a maximum page size | Legacy returned unbounded lists (D11) |
| NFR-6 | Frontend | Largest Contentful Paint under 2.5 s on a mid-range phone profile over a throttled 4G connection | Responsive mobile web is in scope (#1) |

## Reliability and recovery

| ID | Requirement | Target (proposed) |
| --- | --- | --- |
| NFR-10 | Data integrity | Squad, transfer and scoring writes are transactional; a failed request leaves no partial state |
| NFR-11 | Scoring idempotency | Re-running a scoring job gives the same result (FR-SCO-6) |
| NFR-12 | External data failure | A provider outage degrades only freshness; browsing, squads and history keep working (FR-DATA-4) |
| NFR-13 | Backups | A documented local backup and restore of the database, tested at least once per milestone |
| NFR-14 | Recovery point | At most 24 hours of data loss in local use (daily backup) |
| NFR-15 | Recovery time | Restore a local environment from backup in under 30 minutes by following the runbook |
| NFR-16 | Background jobs | Jobs record start, end and outcome, retry with backoff, and never run twice concurrently for the same gameweek |

## Security

| ID | Requirement |
| --- | --- |
| NFR-20 | Authentication on every endpoint that is not explicitly unauthenticated (for example registration and login); the acting user comes only from the credential (legacy S1, S2). Session or token handling is server-side and revocable. "Unauthenticated" here does not imply public deployment. |
| NFR-21 | Authorisation checked on the server for every write: users change only their own data. Game rules are owned by the server. |
| NFR-22 | Passwords hashed with a memory-hard algorithm (Argon2id proposed). No response or log contains a password, hash or token (legacy S3). |
| NFR-23 | All input validated on the server: types, lengths, enums and ranges. Parameterised queries only; no SQL built from input (legacy S4). |
| NFR-24 | Request size limits: 1 MB for JSON bodies, 5 MB for images (proposed), replacing the legacy 200 MB (S6). Uploaded images are type-checked from content and re-encoded or stripped of metadata. |
| NFR-25 | Rate limits on login, registration, posting and uploads are deferred to post-MVP and revisited before public access. They are not an MVP requirement. |
| NFR-26 | Secrets stay out of version control. They live only in local environment files excluded from Git, or a secret store. Examples use placeholders. |
| NFR-27 | Dependency scanning and vulnerability alerts on every PR (detail in #12). |
| NFR-28 | Security-relevant events (login, failed login, credential change) are logged without credentials. Dedicated moderation actions are post-MVP. |

## Privacy and abuse

| ID | Requirement |
| --- | --- |
| NFR-35 | Collect only what features need: username, password hash, optional bio, pictures and favourite club. No email or real name in the MVP unless the owner approves account recovery (OPEN). |
| NFR-36 | A user can delete their account. Their posts, replies, likes and follows are deleted; their past standing entries are anonymised. |
| NFR-37 | No real FPL manager data or other personal data from providers is stored (#5). Test data is synthetic. |
| NFR-38 | Dedicated reporting and moderation are post-MVP (OPEN-9 in #3). If public access is later pursued, appropriate safeguards, a privacy notice and a retention policy are resolved before public access. Baseline authentication, authorisation, security and privacy still apply in the MVP. |

## Quality and engineering

| ID | Requirement |
| --- | --- |
| NFR-40 | Unit, integration and end-to-end tests are required; the strategy and thresholds are in #11. |
| NFR-41 | Every PR runs CI: build, lint, format check, tests and dependency scan. Merging requires green CI and review (#12). |
| NFR-42 | One command starts the full local environment from a clean checkout, with pinned tool and dependency versions. |
| NFR-43 | Tests run without network access to external services or LLMs; football data comes from fixtures. |
| NFR-44 | Structured logs (JSON) with a request ID on every request and job, written to stdout. No credentials or personal data beyond user IDs. |
| NFR-45 | Health and readiness endpoints for the backend. |
| NFR-46 | Accessibility: WCAG 2.2 AA for the web app, checked with automated tests plus a manual keyboard pass per milestone. |
| NFR-47 | The web app works on current Chrome, Firefox, Safari and Edge, desktop and mobile, at widths from 360 px. |

## Deployability (future)

| ID | Requirement |
| --- | --- |
| NFR-30 | Configuration comes from environment variables, so the same build runs locally and hosted. |
| NFR-31 | Stateless backend processes; state lives in the database and file storage. |
| NFR-32 | File storage behind an interface that works for local development. The actual storage choice is deferred (#7); it is not required to be local disk, and Cloudinary is not a rebuild requirement. |

## Baseline MVP security

The MVP includes authentication and authorisation, secure password hashing, secure session or token handling, no credentials in inappropriate responses or logs, no secrets in version control, parameterised SQL, input and upload limits, and server-owned rules. These are implemented with the relevant features. Rate limiting, advanced abuse detection, dedicated moderation, public-facing hardening and independent penetration tests are deferred until public access is contemplated.

## Open decisions

- Reference hardware (see above).
- All proposed numeric targets in NFR-1 to NFR-6 and NFR-13 to NFR-15.
- Account recovery, which would need an email address (NFR-35).
- Accessibility level (WCAG 2.2 AA proposed).
- Hosting, execution and storage product choices (#4, #7).
