# API Contracts

Status: **draft for owner review** (issue #10, milestone v0.0.0 - Documentation). The machine-readable contract is [`docs/api/openapi.yaml`](../api/openapi.yaml) (OpenAPI 3.1, 32 paths, 41 operations). This page explains the decisions behind it and traces it to requirements. Inputs: approved vision (#1, PR #14), draft [functional requirements](../product/functional-requirements.md) (#3), [API requirements](api-requirements.md) (#6), [architecture](system-architecture.md) (#8), and [domain model](domain-model.md) (#9). Nothing is implemented, and no legacy compatibility is kept. The contract is the shared versioned player-facing API; internal scheduled processing, maintenance and authorised administrative work are exempt. "Public" does not imply public deployment.

## Conventions applied

| Topic | Contract |
| --- | --- |
| Base | `/api/v1`; local server `http://localhost:8080/api/v1` |
| Authentication | Bearer session token from `POST /sessions` on every operation except `POST /accounts` and `POST /sessions` |
| Acting user | `me` in the path; never a user ID for the actor |
| Errors | `Error` schema: `code`, `message`, `details[]` (field-level); statuses 400, 401, 403, 404, 409, 413, 422. 429 is deferred with rate limiting until before public access. |
| 409 versus 422 | 409 for state conflicts (taken username, squad exists, stale `If-Match`); 422 for game or social rule violations (over budget, club limit, formation, self-follow) |
| Pagination | `cursor` and `limit` (1 to 100, default 20); responses carry `items` and `next_cursor` (null on the last page) |
| Idempotency | Optional `Idempotency-Key` header on `createSquad`, `makeTransfers`, `createPost`, `createReply` |
| Concurrency | Squad responses carry `ETag`; `putLineup` and `makeTransfers` accept `If-Match` and return 409 when stale |
| Idempotent toggles | Follow and like are `PUT`/`DELETE` on a sub-resource, so repeats have no effect |
| Money and time | Integer 0.1m units; RFC 3339 UTC strings |

## Traceability

| Requirement | Operations |
| --- | --- |
| FR-ACC-1, 2 | `createAccount` |
| FR-ACC-3, 6 | `createSession` (no response includes a password or hash). FR-ACC-5 rate limiting is deferred. |
| FR-ACC-4 | `deleteCurrentSession` |
| FR-PRO-1, 3 | `updateMe` |
| FR-PRO-2 | `putAvatar`, `putBackground` |
| FR-PRO-4 | `getMe`, `getUser`, `getUserByUsername` |
| NFR-36 (account deletion) | `deleteMe` |
| FR-SQD-1 to 4 | `createSquad`, `getMySquad` |
| FR-SQD-5, 6 | `putLineup` |
| FR-SQD-7, FR-GW-1, 2 | `listGameweeks`, `getCurrentGameweek` (deadline semantics are server-side) |
| FR-TRF-1 to 4 | `makeTransfers` |
| FR-TRF-5 | `listTransfers` |
| FR-SCO-1 to 5, FR-STD-2 | `listUserGameweeks`, `listGameweekEntries` (scores carry `status` and `version`) |
| FR-STD-1 | `listStandings` |
| FR-SOC-1 | `follow`, `unfollow` |
| FR-SOC-2 | `listFollowers`, `listFollowing` |
| FR-SOC-3, 4, 8 | `createPost`, `getPost`, `editPost`, `deletePost`, `listUserPosts` |
| FR-SOC-5 | `listReplies`, `createReply`, `editReply`, `deleteReply` |
| FR-SOC-6 | `likePost`, `unlikePost`, `listLikes` |
| FR-SOC-7 | `getFeed` |
| FR-DATA-1 to 3 | `listPlayers`, `getPlayer`, `listClubs`, `getClub` |
| FR-API-1, 2 | Every operation; `UserSummary.kind` marks AI accounts |

FR-DATA-4 (background ingestion) has no endpoint by design. FR-SCO-6 (idempotent scoring) is internal.

## Improvements over legacy

The full route-by-route mapping is in [API requirements](api-requirements.md#legacy-endpoint-mapping). In short:
- the actor comes from the credential, not the URL (S1)
- responses never include credentials (S3)
- clients send intent, not balance or points (S5)
- one error shape with correct statuses (D10)
- paginated lists (D11)
- duplicate routes merged (D15)
- transfer history readable (D16)
- delete post added as approved E2 new scope (legacy had no post-delete endpoint)
- player position filters replace four routes

## Coverage gaps and open decisions

1. **Post image upload flow.** `PostCreate.image_upload_id` assumes images are uploaded first. Proposed: `POST /uploads` returning an ID, to be added once approved.
2. **Public reads.** Every read currently requires login (#6 open decision 2).
3. **Credential mechanism.** Bearer session token assumed (ADR 0001); a cookie session for the web app would change only `securitySchemes`.
4. **Player statistics fields.** `season_stats` is open-ended until the licensed data is chosen (#5).
5. **Rate limits.** Deferred to post-MVP and revisited before public access (NFR-25, FR-ACC-5). The OpenAPI `RateLimited` response is retained only as a deferred note and is not referenced by MVP operations.

## Validation

- The spec was checked offline with a structural checker:
  - it parses as YAML and declares OpenAPI 3.1
  - every local `$ref` resolves
  - `operationId`s are unique
  - every path template parameter is declared and required
  - every operation has responses

  The checker reported 0 errors. It caught a deliberately broken reference, a missing path parameter and a duplicate `operationId` when they were injected.
- Full JSON Schema and OpenAPI rule validation (for example Redocly or Spectral) is added as a CI check in v0.1.0 (#11, #12).
- Examples use placeholder values only, with no real credentials or personal data.
