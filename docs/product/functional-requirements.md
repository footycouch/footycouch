# Functional Requirements

Status: **draft for owner review** (issue #3, milestone v0.0.0 - Documentation). Inputs: [product vision](vision.md) (#1), [legacy audit](../research/legacy-audit.md) and [feature inventory](legacy-feature-inventory.md) (#2), [football data sources](../research/football-data-sources.md) (#5). All of them are unapproved drafts, so this document changes if they do.

Each requirement has an ID, a rule, and acceptance criteria written so a test can check them. **OPEN-n** marks a rule that needs an owner decision; the proposed default is given, and nothing marked OPEN binds until approved. Scope (MVP or post-MVP) is in [MVP scope](mvp-scope.md). The legacy traceability matrix is at the end.

## Conventions

- "User" means any authenticated account. Every rule applies equally to every client of the API (#6). No client, including future AI participants, gets a rule exception or a privileged path.
- "Gameweek" means one scoring round with a deadline. Gameweeks and deadlines come from football data (#5), never from hard-coded dates.
- Money is in units of 0.1m, as integers.
- All times are stored in UTC and shown in the user's local time.

## Accounts (FR-ACC)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-ACC-1 | A visitor can register with a unique username and a password. | Registering a taken username fails with a clear error, case-insensitively. A password below the policy (FR-ACC-2) is rejected by the server, whatever the client checked. |
| FR-ACC-2 | Passwords meet a server-enforced policy. | **OPEN-1:** proposed minimum length 12 and a check against a breached-password list, instead of the legacy composition rule (8+ with mixed case and a digit). |
| FR-ACC-3 | A user can log in and receives a credential bound to their account. | Wrong username and wrong password give the same error. The credential identifies the user on every later request; no request may name the acting user in the URL or body. |
| FR-ACC-4 | A user can log out, which invalidates the credential. | A request with a logged-out credential is rejected. |
| FR-ACC-5 | Repeated failed logins are rate limited. | Exceeding the limit (set in #4) blocks further attempts for that account and source for a period. |
| FR-ACC-6 | No response ever contains a password or password hash. | Covered by a test over every endpoint that returns user data. |

## Profiles (FR-PRO)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-PRO-1 | A user can edit their bio. | Bio length limit (proposed 280 characters). Only the owner can edit it. |
| FR-PRO-2 | A user can upload a profile picture and a background picture. | Only images of allowed types and a size limit (set in #4) are accepted. Only the owner can change them. |
| FR-PRO-3 | A user can set a favourite club. | The club must exist in FootyCouch's club records. |
| FR-PRO-4 | Any user can view any profile: username, bio, pictures, favourite club, total points, rank, follower and following counts. | Profile responses contain no credential or private field. |

## Squads (FR-SQD)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-SQD-1 | A user without a squad can create one of exactly 15 players: 2 goalkeepers, 5 defenders, 5 midfielders, 3 forwards. | Any other composition is rejected. |
| FR-SQD-2 | The squad's total price is at most the budget, 1000 (100.0m). | The server computes the price from current player prices; a client-supplied balance is ignored. Over-budget squads are rejected. |
| FR-SQD-3 | At most 3 players from one club. | A fourth player from a club is rejected. |
| FR-SQD-4 | A player can appear only once in a squad. | Duplicates are rejected. |
| FR-SQD-5 | A user picks a formation and a starting 11 from the squad. | Allowed formations: `4-4-2`, `4-3-3`, `4-5-1`, `3-5-2`, `3-4-3`, `5-4-1` (legacy minus `5-3-3`, per exception E1). The starting 11 has 1 goalkeeper and matches the formation. The other 4 are the bench. |
| FR-SQD-6 | Formation and line-up changes are kept until the user changes them. | Making a transfer never resets the formation (legacy D5). |
| FR-SQD-7 | Squad and line-up changes after a gameweek deadline apply to the next gameweek. | The squad that scores for gameweek N is the squad as it stood at gameweek N's deadline. |

## Transfers (FR-TRF)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-TRF-1 | A user can swap squad players for players of the same position. | The resulting squad must satisfy FR-SQD-1 to FR-SQD-4. |
| FR-TRF-2 | The balance after a transfer is computed by the server. | Balance = budget minus current squad price. **OPEN-2:** legacy used the purchase price for both buying and selling. Proposed: sell at the player's current price, with no sell-on fee, as legacy effectively did. |
| FR-TRF-3 | A transfer batch is atomic. | Either every swap in the batch is applied and recorded, or none is. |
| FR-TRF-4 | Every transfer is recorded with player out, player in, prices and time. | Records are never edited. |
| FR-TRF-5 | Any user can view any user's transfer history. | Fulfils the legacy README feature that legacy never exposed (D16). |
| FR-TRF-6 | **OPEN-3:** transfer limits and costs. | Legacy: unlimited and free. Proposed for parity: unlimited and free in the MVP; any limit or points cost is a later owner decision. |

## Gameweeks and scoring (FR-GW, FR-SCO)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-GW-1 | Gameweeks, deadlines and fixtures come from the football data model (#5). | Changing provider data changes deadlines without a code change. |
| FR-GW-2 | At each deadline, every squad is snapshotted for that gameweek. | A snapshot exists for every user with a squad, and later changes don't alter it. |
| FR-SCO-1 | A gameweek score is the sum of the starting 11's points under FootyCouch's scoring rules. | **OPEN-4:** the rules. Legacy copied FPL's `event_points`. #5 recommends FootyCouch's own versioned rules computed from raw statistics. The rule set is the owner's decision, and the first version may mirror FPL's published point values if licensing allows. |
| FR-SCO-2 | Bench players don't score. | Legacy parity. **OPEN-5:** automatic substitution for starters who didn't play, captaincy and chips were not in legacy. Proposed: post-MVP. |
| FR-SCO-3 | Scores are provisional until the data provider marks the gameweek final, then final. | The UI distinguishes provisional and final scores. |
| FR-SCO-4 | Score corrections after finalisation create a new score version. | The previous version stays visible in history, with the reason. |
| FR-SCO-5 | A user's total points is the sum of their latest gameweek scores. | Never written by a client. Recomputing from history gives the same total. |
| FR-SCO-6 | Scoring is idempotent. | Re-running scoring for a gameweek with the same data produces the same result. |

## Standings and history (FR-STD)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-STD-1 | A global standing ranks every user with a squad by total points. | Ties share a rank (proposed: standard competition ranking, so 1, 2, 2, 4). **OPEN-6:** tie-breaker. |
| FR-STD-2 | Any user can view any user's past gameweeks: squad, line-up, formation and points per gameweek. | Matches the snapshot (FR-GW-2) and scores (FR-SCO). |
| FR-STD-3 | **OPEN-7:** private or friend leagues. | Not in legacy. Proposed: post-MVP. |

## Social (FR-SOC)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-SOC-1 | A user can follow and unfollow another user. | Following twice has no effect. A user can't follow themselves. |
| FR-SOC-2 | Any user can view any user's followers and following lists. | Paginated. |
| FR-SOC-3 | A user can create a post with text and an optional image. | Text length limit (proposed 1000 characters); image limits as FR-PRO-2. |
| FR-SOC-4 | A user can edit and delete their own posts. | Only the author. Edited posts show they were edited. (Exception E2.) |
| FR-SOC-5 | A user can reply to a post, and edit and delete their own replies. | Only the author edits or deletes a reply. (E2.) Replies to replies: **OPEN-8**, proposed post-MVP (E4). |
| FR-SOC-6 | A user can like and unlike a post, at most once per post. | A second like has no effect. Likes on replies: OPEN-8. |
| FR-SOC-7 | The home feed shows the user's own posts and posts by users they follow, newest first. | Paginated with a stable order. |
| FR-SOC-8 | Any user can view any user's post history. | Paginated, newest first. |
| FR-SOC-9 | **OPEN-9:** reporting and moderation. | Not in legacy. Proposed: a minimal "report" action and owner moderation tools are required before any public release, not for the local MVP. |

## Football data (FR-DATA)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-DATA-1 | Users can browse players by position and club with price, availability and season statistics. | Served from FootyCouch's data, never proxied live from a provider. |
| FR-DATA-2 | Users can view a player's statistics. | Fields shown depend on the licensed data (#5). |
| FR-DATA-3 | Club records include name and short name. | No badges, kits or player photos until licensed (E5); neutral placeholders instead. |
| FR-DATA-4 | Data ingestion runs in the background, never on a user request. | A provider outage delays updates but never breaks browsing or corrupts scores. |
| FR-DATA-5 | **OPEN-10:** fixtures page. | Legacy had only a placeholder (E3). Proposed: not in the MVP unless the owner wants it. |

## Clients and future agents (FR-API)

| ID | Requirement | Acceptance criteria |
| --- | --- | --- |
| FR-API-1 | Every user action is available through the public API with the same rules and permissions as the web app. | The web app uses no endpoint unavailable to other authenticated clients. |
| FR-API-2 | Post-MVP AI participants are accounts marked as AI. | The marker is visible wherever the account appears. They can't hold permissions a human account can't. |

## Traceability: legacy feature to requirement

Every feature in the [legacy feature inventory](legacy-feature-inventory.md) maps to at least one requirement.

| Legacy feature | Requirements |
| --- | --- |
| F1 Sign up | FR-ACC-1, FR-ACC-2 |
| F2 Log in / log out | FR-ACC-3, FR-ACC-4, FR-ACC-5, FR-ACC-6 |
| F3 Edit bio | FR-PRO-1 |
| F4 Profile and background picture | FR-PRO-2 |
| F5 Favourite club | FR-PRO-3 |
| F6 View profiles | FR-PRO-4 |
| F7 Build initial squad | FR-SQD-1 to FR-SQD-4 |
| F8 Formation and line-up | FR-SQD-5, FR-SQD-6, FR-SQD-7 |
| F9 Transfers | FR-TRF-1 to FR-TRF-4, FR-TRF-6 |
| F10 Transfer history | FR-TRF-5 |
| F11 Player statistics | FR-DATA-2 |
| F12 View others' line-ups | FR-STD-2 |
| F13 Gameweek scoring | FR-GW-1, FR-GW-2, FR-SCO-1 to FR-SCO-4, FR-SCO-6 |
| F14 Accumulated points | FR-SCO-5 |
| F15 Global standings | FR-STD-1 |
| F16 Gameweek history | FR-STD-2 |
| F17 Follow / unfollow | FR-SOC-1 |
| F18 Followers and following | FR-SOC-2 |
| F19 Create post | FR-SOC-3 |
| F20 Post history | FR-SOC-8 |
| F21 Home feed | FR-SOC-7 |
| F22 Like / unlike | FR-SOC-6 |
| F23 Reply to posts | FR-SOC-5 |
| F24 Edit / delete posts and replies | FR-SOC-4, FR-SOC-5 |
| F25 Club and player browsing | FR-DATA-1, FR-DATA-3, FR-DATA-4 |

## Open decisions

| ID | Decision | Proposed default |
| --- | --- | --- |
| OPEN-1 | Password policy | 12+ characters plus a breached-password check |
| OPEN-2 | Sell price | Current price, no fee |
| OPEN-3 | Transfer limits and costs | Unlimited and free in the MVP |
| OPEN-4 | Scoring rules | FootyCouch-owned versioned rules from raw statistics |
| OPEN-5 | Auto-subs, captaincy, chips | Post-MVP |
| OPEN-6 | Standings tie-breaker | Shared rank, no tie-breaker |
| OPEN-7 | Private leagues | Post-MVP |
| OPEN-8 | Replies to replies, likes on replies | Post-MVP |
| OPEN-9 | Reporting and moderation | Before any public release |
| OPEN-10 | Fixtures page | Not in the MVP |
