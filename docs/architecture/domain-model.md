# Domain Model

Status: **draft for owner review** (issue #9, milestone v0.0.0 - Documentation). Inputs: approved vision (#1, PR #14), draft [functional requirements](../product/functional-requirements.md) (#3), [API requirements](api-requirements.md) (#6), [technology stack](technology-stack.md) (#7), and [system architecture](system-architecture.md) (#8). The table-level design is in [database schema](database-schema.md).

## Legacy model and its weaknesses

From the [legacy audit](../research/legacy-audit.md) (`FerdiHS/footycouch` at `7b2f207`; the schema is inferred from `backend/command/service.js` because the dumps in `backend/*.sql` are incomplete):

| Legacy entity | Weakness | Improvement |
| --- | --- | --- |
| `users` (account, profile, current squad, balance, points, ranking in one row) | Unrelated lifecycles in one row; 15 fixed player columns; client-written balance and points (S5) | Separate account, profile, squad and squad-player records; balance and points derived |
| `teams` (gameweek snapshot with 15 player and 15 points columns) | Updated by the wrong ID (D2); no versioning of scores | Snapshot plus per-player rows; versioned scores |
| `transfers` | Slot name, no prices, no batch | Transfer batch with per-swap rows and prices |
| `follows` | No uniqueness on the pair | Composite primary key |
| `posts`, `replies`, `likes` | Polymorphic `type` + ID with no foreign key; like uniqueness enforced by a buggy check (D7) | Separate tables with foreign keys and unique constraints |
| FPL player and club IDs used directly | Tied to one provider | Internal IDs plus provider references |

## Bounded contexts (modules from #8)

```mermaid
erDiagram
  ACCOUNT ||--|| PROFILE : has
  ACCOUNT ||--o{ SESSION : has
  ACCOUNT ||--o| SQUAD : owns
  SQUAD ||--|{ SQUAD_PLAYER : contains
  SQUAD_PLAYER }o--|| PLAYER : is
  ACCOUNT ||--o{ TRANSFER_BATCH : makes
  TRANSFER_BATCH ||--|{ TRANSFER : contains
  GAMEWEEK ||--o{ GAMEWEEK_ENTRY : has
  ACCOUNT ||--o{ GAMEWEEK_ENTRY : has
  GAMEWEEK_ENTRY ||--|{ ENTRY_PLAYER : contains
  GAMEWEEK_ENTRY ||--o{ ENTRY_SCORE : "scored as"
  PLAYER }o--|| CLUB : "plays for"
  PLAYER ||--o{ PLAYER_MATCH_STATS : has
  FIXTURE ||--o{ PLAYER_MATCH_STATS : has
  GAMEWEEK ||--o{ FIXTURE : contains
  ACCOUNT ||--o{ FOLLOW : follows
  ACCOUNT ||--o{ POST : writes
  POST ||--o{ REPLY : has
  POST ||--o{ POST_LIKE : has
```

### Accounts (`accounts` module)

- **Account:** identity and credentials. Username unique case-insensitively. Has a kind: `human`, or `ai` post-MVP (FR-API-2). Lifecycle: active, then deleted (NFR-36).
- **Session:** a revocable login credential with expiry (ADR 0001).
- **Profile:** bio, avatar, background, favourite club. One per account.

### Game (`game` module)

- **Squad:** a user's current 15 players, formation and starting 11, with a version for optimistic concurrency. At most one per account. Created once (FR-SQD-1), then changed by transfers and line-up updates.
- **Squad player:** a player in a squad, with the price paid and whether they start.
- **Transfer batch and transfer:** an atomic set of swaps with the prices at the time (FR-TRF-3, FR-TRF-4). Never edited.
- **Gameweek entry:** the snapshot of a squad at a gameweek's deadline (FR-GW-2). Immutable.
- **Entry score:** a versioned score for an entry, provisional or final, with the scoring rule version used (FR-SCO-3, FR-SCO-4).
- **Standing:** derived from latest final or provisional scores; stored as a materialised ranking per scoring run for fast reads (FR-STD-1).

Derived values, never stored as client input:
- balance = budget minus the sum of current squad prices
- total points = sum of each entry's latest score version

### Football data (`football_data` module)

- **Club, player, gameweek, fixture, player match stats:** FootyCouch's provider-neutral records (#5).
- **Provider reference:** maps a FootyCouch record to `(provider, provider_id)`, so changing provider keeps internal IDs.
- **Ingestion snapshot:** the raw provider payload with fetch time and checksum, immutable. Derived records are rebuilt from snapshots.
- **Scoring rule set:** versioned point values per event and position (OPEN-4 in #3).

### Social (`social` module)

- **Follow:** follower and followed accounts; unique pair; no self-follow.
- **Post:** author, text, optional image, created and edited times.
- **Reply:** a reply to a post. Nested replies are a settled post-MVP deferral (OPEN-8, E4).
- **Post like:** unique per account and post.

## Invariants

1. A squad has exactly 15 players with 2 GK, 5 DEF, 5 MID, 3 FWD, at most 3 per club, no duplicates.
2. A squad's price never exceeds the budget.
3. The starting 11 has one goalkeeper and matches an allowed formation from the server-owned set: `3-4-3`, `3-5-2`, `4-3-3`, `4-4-2`, `4-5-1`, `5-2-3`, `5-3-2`, `5-4-1`.
4. A gameweek entry is created once per account and gameweek, at the deadline, and never changes.
5. Each entry has at most one current score version; older versions are kept.
6. Only the author edits or deletes a post or reply, checked on the server; only the owner changes a profile or squad. Post deletion is approved MVP scope (E2).

## Concurrency and consistency

- Squad changes lock the squad row and check its version (409 on conflict, #6).
- The deadline snapshot and squad edits are serialised: an edit that commits after the deadline applies to the next gameweek (FR-SQD-7).
- Scoring and snapshot jobs take a per-gameweek advisory lock (#8, NFR-16).
- Price changes from ingestion don't touch squads; prices paid are stored on squad players and transfers.

## Privacy and retention

- Personal data: username, password hash, bio, images, favourite club, social content. No email in the MVP (NFR-35).
- Account deletion removes profile, sessions, social content and follows; gameweek entries and scores are kept but detached from the username for historical standings (NFR-36).
- Provider snapshots must not contain personal data; ingestion drops any manager-level data (#5).

## Open decisions

1. Whether standings are materialised per scoring run (proposed) or computed on read.
2. Retention period for ingestion snapshots.
3. Whether deleted accounts' historical entries stay in standings history (proposed: yes, anonymised).
