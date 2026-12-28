# API Requirements

Status: **draft for owner review** (issue #6, milestone v0.0.0 - Documentation). Inputs: approved [product vision](../product/vision.md) (#1, PR #14), draft [legacy audit](../research/legacy-audit.md) (#2), draft [functional requirements](../product/functional-requirements.md) (#3), and draft [non-functional requirements](non-functional-requirements.md) (#4). Exact schemas and the OpenAPI document come in #10. No legacy API compatibility is required.

## Principles

1. **One shared versioned player-facing API for every client.** The web app, future native apps and future AI participants use the same player-facing endpoints, rules and permissions (FR-API-1). Those participants get no privileged shortcuts, private player endpoints, rule exceptions or database access. Internal scheduled processing, maintenance and authorised administrative work need not use the player-facing endpoints. "Public" in older wording does not imply public deployment in the MVP.
2. **The server owns the rules.** Clients send intent ("swap player A for B"), never computed state (balance, points).
3. **Identity from the credential.** The acting user is always the authenticated account. URLs name the resource being acted on, never the actor. `me` stands for the acting user.
4. **Predictable resources.** Plural nouns, standard HTTP methods, consistent errors and pagination.
5. **Provider-neutral data.** Responses use FootyCouch's own models and IDs, never a data provider's field names (#5).

## Conventions

| Topic | Requirement |
| --- | --- |
| Base path and versioning | `/api/v1`. Breaking changes need a new major version; additive changes don't. A deprecated version is announced in a response header and documented before removal. |
| Methods | `GET` reads, `POST` creates or performs an action, `PATCH` partially updates, `PUT` replaces, `DELETE` removes. `GET` never changes state. |
| Format | JSON with `snake_case` fields. Times are RFC 3339 in UTC. Money is integer units of 0.1m. |
| IDs | Opaque string IDs for FootyCouch resources. Usernames are display handles; resources are addressed by ID, and `/users/by-username/{username}` resolves a handle. |
| Authentication | A bearer credential on every request that is not explicitly unauthenticated (mechanism chosen in #7 and #8; short-lived token proposed). Unauthenticated reads, if any, are listed explicitly in #10. This does not imply public deployment. |
| Authorisation | Checked on the server per request. Users can change only their own resources (NFR-21). |
| Validation | Server-side for every field: type, length, enum and range (NFR-23). Validation errors list each failing field. |
| Errors | One shape: `{"error": {"code": "...", "message": "...", "details": [...]}}` with the correct status: 400 invalid, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 rule violation. 429 rate limited is deferred with rate limiting until before public access. Legacy returned 403 for not found and sometimes no response (D10). |
| Pagination | Cursor-based for feeds and history (stable under inserts), with `limit` capped (NFR-5). Responses include the next cursor. |
| Idempotency | Creating actions with side effects (squad creation, transfers, posts) accept an `Idempotency-Key` header, so a retried request doesn't apply twice. |
| Concurrency | Squad and line-up updates use a version (ETag or `version` field) to reject lost updates with 409. |
| Rate limits | Deferred to post-MVP and revisited before public access (NFR-25, FR-ACC-5). Not an MVP requirement. |
| Documentation | An OpenAPI 3.1 document is the source of truth, checked in CI for syntax and examples (#10, #11). It is published from the running API at `/api/v1/openapi.json`. |

## Legacy endpoint mapping

Legacy source: `FerdiHS/footycouch` at `7b2f207`, `backend/command/router.js:49-91` (all 43 routes). Proposed endpoints are indicative; #10 fixes them.

| Legacy route | Requirement | Proposed | Notes |
| --- | --- | --- | --- |
| `POST /signup` | FR-ACC-1, 2 | `POST /api/v1/accounts` | |
| `POST /login` | FR-ACC-3, 6 | `POST /api/v1/sessions` | Returns a credential, not the user row. Login rate limiting (FR-ACC-5) is deferred. |
| (none) | FR-ACC-4 | `DELETE /api/v1/sessions/current` | Legacy had no server logout |
| `GET /users` | FR-STD-1 | `GET /api/v1/standings` | Legacy mixed users and ranking |
| `GET /users/:username` | FR-PRO-4 | `GET /api/v1/users/by-username/{username}` | Never returns credentials (S3) |
| `GET /users/id/:id` | FR-PRO-4 | `GET /api/v1/users/{id}` | |
| `POST /users/update/:username`, `POST /users/update/id/:id` | FR-PRO-1 | `PATCH /api/v1/users/me` | Duplicate routes merged (D15) |
| `POST /users/id/:id/favteam` | FR-PRO-3 | `PATCH /api/v1/users/me` | Same resource |
| `POST /users/:username/image`, `GET /users/:username/image` | FR-PRO-2, 4 | `PUT /api/v1/users/me/avatar`; URL in the profile | |
| `POST /users/:username/background` | FR-PRO-2 | `PUT /api/v1/users/me/background` | |
| `POST /users/:follower/follow/:followed` | FR-SOC-1 | `PUT /api/v1/users/me/following/{id}` | Idempotent |
| `DELETE /users/:follower/follow/:followed` | FR-SOC-1 | `DELETE /api/v1/users/me/following/{id}` | |
| `GET /users/following/:id` | FR-SOC-2 | `GET /api/v1/users/{id}/following` | Paginated |
| `GET /users/follower/:id` | FR-SOC-2 | `GET /api/v1/users/{id}/followers` | Paginated |
| `POST /teams/add/:username`, `POST /teams/add/id/:id` | FR-SQD-1 to 4 | `POST /api/v1/users/me/squad` | Client sends players only; server prices them |
| `POST /teams/set/:username`, `POST /teams/set/id/:id` | FR-SQD-5, 6 | `PUT /api/v1/users/me/squad/lineup` | Formation and starters |
| `POST /users/id/:id/transfer` | FR-TRF-1 to 4 | `POST /api/v1/users/me/transfers` | One batch, atomic; no client balance or points |
| (none) | FR-TRF-5 | `GET /api/v1/users/{id}/transfers` | Legacy never read transfers (D16) |
| `GET /teams/gameweek/:gameweek` | FR-STD-2 | `GET /api/v1/gameweeks/{id}/entries` | Paginated |
| `GET /teams/users/:id` | FR-STD-2 | `GET /api/v1/users/{id}/gameweeks` | |
| `GET /players`, `/players/{goalkeeper,defender,midfielder,foward}` | FR-DATA-1 | `GET /api/v1/players?position=&club=` | Filters replace four routes |
| `GET /players/id/:id` | FR-DATA-2 | `GET /api/v1/players/{id}` | |
| `GET /teams`, `/teams/id/:id`, `/teams/:shortName` | FR-DATA-3 | `GET /api/v1/clubs`, `/clubs/{id}` | "Teams" meant clubs; renamed to avoid clashing with squads |
| `POST /users/id/:id/post` | FR-SOC-3 | `POST /api/v1/posts` | |
| `GET /users/id/:id/post` | FR-SOC-8 | `GET /api/v1/users/{id}/posts` | |
| `PUT /post/:id` | FR-SOC-4 | `PATCH /api/v1/posts/{id}` | Owner only |
| (none) | FR-SOC-4 | `DELETE /api/v1/posts/{id}` | E2: approved new scope; legacy had no post-delete endpoint |
| `GET /post/:id` | FR-SOC-8 | `GET /api/v1/posts/{id}` | |
| `GET /post/following/:id` | FR-SOC-7 | `GET /api/v1/feed` | For the acting user only |
| `POST /reply/:replying_to` | FR-SOC-5 | `POST /api/v1/posts/{id}/replies` | |
| `GET /reply/:replying_to` | FR-SOC-5 | `GET /api/v1/posts/{id}/replies` | |
| `PUT /reply/:id`, `DELETE /reply/:id` | FR-SOC-5 | `PATCH`, `DELETE /api/v1/replies/{id}` | Owner only |
| `POST /users/:id/like/:liked`, `DELETE ...` | FR-SOC-6 | `PUT`, `DELETE /api/v1/posts/{id}/likes/me` | Idempotent; one per user |
| `GET /like/:liked` | FR-SOC-6 | `GET /api/v1/posts/{id}/likes` | Counts in post responses too |
| (none) | FR-GW-1 | `GET /api/v1/gameweeks`, `/gameweeks/current` | Deadlines from data, not hard-coded |

**Redundant legacy routes removed:** duplicate by-username and by-ID variants (D15), and four per-position player routes replaced by a filter. **Missing in legacy, added:** logout, transfer history, delete post (approved E2 new scope), gameweeks. Every required legacy capability is kept.

## External clients and future agents

- **MVP:** the web app is the only client built, but nothing in the API is web-only: no cookies-only authentication, no endpoint shaped for one screen without a general equivalent.
- **Post-MVP agents:** agent accounts authenticate like any account (FR-API-2) and are marked as AI in every user response. They get no extra scopes, privileged shortcuts or bulk endpoints unavailable to humans. If rate limits are added before public access, agents get no exemption from them. Agent-specific needs (for example a machine-oriented credential) require a separate approved design.
- **Discoverability:** the OpenAPI document, consistent errors and stable IDs are what an external client needs; no SDK is required in the MVP.

## Open decisions

1. Credential mechanism (short-lived bearer token proposed; cookie session for the web app is an alternative) and refresh.
2. Whether any read is available without login (for example standings). This is about authentication, not public deployment.
3. Cursor versus page-number pagination for standings (cursor proposed everywhere).
4. API base path and whether the web app is served from the same origin.
