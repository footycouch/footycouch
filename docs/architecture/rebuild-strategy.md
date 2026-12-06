# Rebuild Strategy

Status: **draft for owner review** (issue #2). Inputs: [product vision](../product/vision.md) (#1), [legacy audit](../research/legacy-audit.md), [legacy feature inventory](../product/legacy-feature-inventory.md), [football data sources](../research/football-data-sources.md) (#5).

## Approach

Rebuild from **behaviour, not code**. The feature inventory is the parity checklist. The legacy code is evidence of what users could do, not a specification of how it should work. Confirmed constraints from #1: greenfield Rust backend, no legacy code or assets, no data migration, no legacy API or schema compatibility.

## Principles

1. **The server owns every rule.** Budget, club limit, formation, transfers, deadlines and scoring are enforced and computed on the server. Clients only display and request. This fixes S5 and lets any client, including future agents, play by the same rules.
2. **Identity comes from authentication.** The acting user is taken from the session or token, never from the URL or body (S1). Responses never include credentials (S3).
3. **One public, versioned API** for the web app and any later client (#6, #10). No privileged paths.
4. **Our own data model.** Accounts, squads, gameweeks, scores and standings are FootyCouch records. Football data enters through a provider adapter (#5), so the provider can change.
5. **History is append-only.** Gameweek squads and scores are snapshots. Corrections create new versions (D2, D3).
6. **Gameweeks come from data**, with time zones, never hard-coded (D1).
7. **Tested where it matters.** Rules and scoring get unit tests against real code, and persistence gets integration tests against a real database (#11). Legacy mocks hid D7.

## Mapping legacy problems to rebuild decisions

| Legacy problem | Rebuild decision | Owner document |
| --- | --- | --- |
| No auth, username token (S1, S2) | Session or token auth, shared by all clients | #4, #6, #10 |
| Client-trusted balance and points (S5) | Server-side squad and transfer service | #3, #9 |
| String-built SQL (S4) | Parameterised queries only; no dynamic identifiers | #12 |
| Year-less deadlines, wrong-row scoring (D1, D2) | Gameweek records from the data provider; scoring by snapshot ID | #5, #9 |
| Copied FPL `event_points` | Our own versioned scoring rules from raw statistics | #3, #5 |
| Incomplete schema (D14) | Schema defined in migrations, reviewed in #9 | #9 |
| Mock-only tests, no CI | Test pyramid and CI gates | #11, #12 |
| Hard-coded backend URL (D12) | Configuration per environment | #8 |
| Cloudinary dependency | Local image storage until public deployment | #4, #7 |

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
- The exceptions E1-E5 in the feature inventory need owner decisions.
- Transfer limits and costs, captaincy and automatic substitutions weren't in the legacy app. Adding them would go beyond parity, so they are #3 decisions.
