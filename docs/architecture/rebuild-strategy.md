# Rebuild Strategy

Status: **draft for owner review** (issue #2). Inputs: approved [product vision](../product/vision.md) (#1, PR #14), [legacy audit](../research/legacy-audit.md), [legacy feature inventory](../product/legacy-feature-inventory.md), and football data sources (#5, [PR #15](https://github.com/footycouch/footycouch/pull/15); `docs/research/football-data-sources.md` lands with #15). This strategy itself remains a draft until its own pull-request review records approval.

## Approach

Rebuild from **behaviour, not code**. The feature inventory is the parity checklist. The legacy code is evidence of what users could do, not a specification of how it should work. Confirmed constraints from the approved vision: greenfield rebuild of both the frontend and the Rust backend (frontend technology choice owned by #7), no legacy code or assets, no data migration, no legacy API or schema compatibility. Local development is supported; Codex-assisted cloud execution is allowed; hosting and storage choices are deferred; the MVP has no public deployment.

## Principles

1. **The server owns every rule.** Budget, club limit, formation, transfers, deadlines and scoring are enforced and computed on the server. Clients only display and request. This fixes S5 and lets any client, including future agents, play by the same rules. Formations should come from one server-owned rule covering the eight legal shapes in E1.
2. **Identity comes from authentication.** The acting user is taken from the session or token, never from the URL or body (S1). Passwords and password hashes are never returned. Login may issue a session cookie or authentication token to the authenticated client; those credentials must not appear in unrelated responses, be disclosed to unauthorised parties, or be written to logs (S3). The authentication mechanism is a later design choice.
3. **One shared versioned player-facing API** with the same rules and permissions for every client, including future AI participants (#6, #10). Those participants get no privileged shortcuts. Internal scheduled processing, maintenance and authorised administrative work need not use the player-facing endpoints. "Public" here does not imply public deployment in the MVP.
4. **Our own data model.** Accounts, squads, gameweeks, scores and standings are FootyCouch records. Football data enters through a provider adapter (#5), so the provider can change.
5. **History is append-only.** Gameweek squads and scores are snapshots. Corrections create new versions (D2, D3).
6. **Gameweeks come from data**, with time zones, never hard-coded (D1).
7. **Tested where it matters.** Rules and scoring get unit tests against real code, and persistence gets integration tests against a real database (#11). Legacy mocks hid D7. #11 should also include security regression tests in ordinary unit and integration tests: unauthorised and cross-account writes, rejected client-supplied balances and points, passwords and hashes never returned, session credentials issued only by the authentication flow and absent from unrelated responses and logs, and safe input and database handling. Public-facing hardening and independent penetration tests are deferred until public deployment is contemplated.

## Baseline MVP security

These belong in the MVP and are implemented alongside the relevant features, not as a separate subsystem for every legacy gap:

- authentication and authorisation
- secure password hashing
- secure session or token handling
- never returning passwords or password hashes; session credentials may be issued by the authentication flow, but must not appear in unrelated responses, reach unauthorised parties, or be written to logs
- keeping secrets out of version control
- parameterised SQL
- input and upload limits
- server-owned game rules

Rate limiting, advanced abuse detection and dedicated moderation are deferred and revisited before public access. Baseline authentication, authorisation, security and privacy still apply in the MVP.

## Mapping legacy problems to rebuild decisions

| Legacy problem | Rebuild decision | Owner document |
| --- | --- | --- |
| No auth, username token (S1, S2) | Session or token auth, shared by all clients | #4, #6, #10 |
| Credential leakage in responses (S3) | Never return passwords or hashes. Login may issue a session cookie or token to the authenticated client; do not disclose those credentials elsewhere or in logs. Cover this distinction with security regression tests. | #4, #6, #10, #11 |
| Client-trusted balance and points (S5) | Server-side squad and transfer service; reject client-supplied balances and points | #3, #9, #11 |
| String-built SQL (S4) | Parameterised queries only; no dynamic identifiers | #9, #12 |
| Oversized bodies and unchecked uploads (S6) | Input and upload size, type and security limits | #4, #6, #11 |
| Browser-only password policy (S7) | Server-side password validation and hashing | #3, #4 |
| No rate limiting, account lockout, content limits or moderation (S8) | Content and upload limits in the MVP; rate limiting, advanced abuse detection and dedicated moderation deferred until before public access | #3, #4 |
| Sparse logging and no audit trail (S9) | Structured logs without credentials; audit detail as needed for the relevant features, not a dedicated MVP subsystem for every gap | #4, #12 |
| Year-less deadlines, wrong-row scoring (D1, D2) | Gameweek records from the data provider; scoring by snapshot ID | #5, #9 |
| Copied FPL `event_points` | Our own versioned scoring rules from raw statistics | #3, #5 |
| Incomplete schema (D14) | Schema defined in migrations, reviewed in #9 | #9 |
| Mock-only tests, no CI | Test pyramid and CI gates, including security regression tests | #11, #12 |
| Hard-coded backend URL (D12) | Configuration per environment | #8 |
| Cloudinary dependency | Storage that works for local development; actual storage choice deferred. Cloudinary is a legacy dependency, not a reason to require local-only storage. | #4, #7 |

## Order of work

The v0.0.0 documents settle scope and design before any code:
1. #3 turns the feature inventory into functional requirements and a traceability matrix.
2. #4 and #6 set the operational and API requirements.
3. #7 chooses the stack.
4. #8 to #10 define the architecture, domain model and API contracts.
5. #11 and #12 set the quality gates.

Implementation then starts with the rule-bearing core (accounts, squads, transfers, gameweeks, scoring), because every other feature depends on it. The social features follow.

## Uncertainties

- Data licensing may change the scoring scope (#5).
- The exceptions E1–E5 in the feature inventory are recorded as owner-approved decisions from the PR #16 review. This document and the inventory remain drafts until their own approval is recorded.
- Transfer limits and costs, captaincy and automatic substitutions weren't in the legacy app. Adding them would go beyond parity, so they are #3 decisions.
