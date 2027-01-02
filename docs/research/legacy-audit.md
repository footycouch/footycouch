# Legacy Audit

Status: **draft for owner review** (issue #2, milestone v0.0.0 - Documentation). Builds on the approved product vision (#1, PR #14). This audit itself remains a draft until its own pull-request review records approval.

Audited source: [`FerdiHS/footycouch` at `7b2f207`](https://github.com/FerdiHS/footycouch/tree/7b2f2078547f7072e09ef9d301f136ff909c266d) (last commit 2023-08-28). Every `path:line` below refers to that commit. This audit describes the legacy app so the rebuild can be specified. It copies no legacy code or assets.

Companion documents:
- [Legacy feature inventory](../product/legacy-feature-inventory.md): every feature with its disposition, including owner-approved exceptions E1–E5.
- [Rebuild strategy](../architecture/rebuild-strategy.md): how the rebuild uses these findings.

## Summary

- The legacy app is a student project: an Express + MySQL backend and a React frontend. It has 21 documented core features: accounts, profiles, squad building, transfers, standings, follows, posts, likes and comments.
- It has **no authentication on the server**. Any caller can change any user's squad, profile, follows and posts, and two endpoints return password hashes.
- Game rules (budget, club limit, transfer accounting) are enforced **only in the browser**. The server stores whatever balance and points the client sends.
- Scoring copies FPL's `event_points`. It works only from August to December, because of a year bug in the scheduler, and it updates the wrong row in the gameweek history table.
- There are 26 backend unit tests, all with the database mocked. They pass, but the mocks hide at least one real bug. There are no frontend, integration or scoring tests, and no CI.
- Conclusion: the rebuild should treat the legacy app as a **feature list, not a specification**. Its rules need redefining (#3), not porting.

## Architecture

| Part | Technology | Source |
| --- | --- | --- |
| Backend | Node.js, Express 4, `mysql` callback API, `node-cron`, `bcrypt`, Cloudinary SDK | `backend/package.json`, `backend/index.js` |
| Database | MySQL / MariaDB. Partial phpMyAdmin dumps only. | `backend/*.sql` |
| Frontend | React 18 (Create React App), React Router 6, axios | `frontend/package.json`, `frontend/src/App.js` |
| Football data | FPL `bootstrap-static`, fetched on every player or club request with no cache | `backend/config/fplapi.js:4`, `backend/command/controller.js:358-446` |
| Images | Cloudinary uploads for profile, background and post images | `backend/config/cloudinary.js`, `backend/command/controller.js:170-246, 670-724` |
| Hosting | Backend on Railway (`footycouch-production.up.railway.app`, hard-coded 61 times in the frontend), with an earlier Vercel config. Frontend on Vercel. | `backend/vercel.json`, `frontend/src/components/*.js` |
| Background jobs | In-process cron, started when the server starts | `backend/index.js:31-32`, `backend/command/scheduler.js` |

Layering: `router.js` maps routes to `controller.js`, which calls `service.js` for SQL. There is no validation, auth or domain layer. Business rules live in React components.

## User journeys

1. **Sign up and log in.** Sign-up checks that the two passwords match and that the username is free, then stores a bcrypt hash (`controller.js:49-86`). Login returns the full user row (`controller.js:138-168`). The frontend stores the **username** in `localStorage` as its "token" and looks up the user ID from it (`frontend/src/components/Token.js:11-21`).
2. **Build a squad.** The user picks 15 players (2 GK, 5 DEF, 5 MID, 3 FWD) within a 100.0m budget, with at most 3 per club. The browser checks both rules (`components/Transfer.js:52-75, 114`). The squad is saved with formation `4-4-2` (`Transfer.js:90-91`).
3. **Pick a formation and line-up.** The user chooses one of 7 formations (`components/TeamManagement.js:41-49`) and swaps starters and bench, then saves the full squad (`TeamManagement.js:192`).
4. **Transfer players.** For each changed slot, the browser posts the new balance and unchanged points (`Transfer.js:76-88`), then re-saves the whole squad, which **resets the formation to `4-4-2`** (`Transfer.js:90`). Transfers are unlimited and free.
5. **Score.** At each hard-coded gameweek deadline, a job snapshots every squad into `teams` (`scheduler.js:45-69`). A daily job adds starters' FPL `event_points` to the snapshot and the user total, then recomputes a global ranking (`scheduler.js:71-161`).
6. **Compare.** The home page and profiles show the global ranking (`components/Home.js:25`, `components/Profile.js:23`). Users view each other's profiles, line-ups and gameweek history (`pages/UsersPage.js`, `components/PastHistory.js`).
7. **Socialise.** Users follow and unfollow each other, post text with an optional image, like posts and reply to posts. The home feed shows the user's own posts and those of followed users (`service.js:441-455`).

## API inventory

All 43 routes are in `backend/command/router.js:49-91`. None requires authentication.

| Group | Routes | Notes |
| --- | --- | --- |
| Accounts | `POST /signup`, `POST /login` | Login returns the password hash (`controller.js:159`) |
| Users | `GET /users`, `GET /users/:username`, `GET /users/id/:id`, `POST /users/update/:username`, `POST /users/update/id/:id`, `POST /users/id/:id/favteam` | `GET /users/:username` and `/users/id/:id` return every column, **including the password hash** (`service.js:49, 62`) |
| Images | `POST /users/:username/image`, `GET /users/:username/image`, `POST /users/:username/background` | The body `image` string goes straight to Cloudinary |
| Follows | `POST`/`DELETE /users/:follower/follow/:followed`, `GET /users/following/:id`, `GET /users/follower/:id` | Identity comes from the URL |
| Squads | `POST /teams/add/:username`, `/teams/add/id/:id`, `/teams/set/:username`, `/teams/set/id/:id`, `GET /teams/gameweek/:gameweek`, `GET /teams/users/:id` | `add` stores the client's `balance` |
| Transfers | `POST /users/id/:id/transfer` | Stores the client's `balance` and `points` |
| Football data | `GET /players`, `/players/id/:id`, `/players/{goalkeeper,defender,midfielder,foward}`, `GET /teams`, `/teams/id/:id`, `/teams/:shortName` | Proxies FPL with no cache. `/teams` means Premier League clubs here, but user squads under `/teams/add`. |
| Posts | `POST`/`GET /users/id/:id/post`, `PUT /post/:id`, `GET /post/:id`, `GET /post/following/:id` | Edit has no UI. There is no post-delete endpoint. |
| Replies | `POST /reply/:replying_to`, `GET /reply/:replying_to`, `PUT /reply/:id`, `DELETE /reply/:id` | Edit and delete have no UI |
| Likes | `POST`/`DELETE /users/:id/like/:liked`, `GET /like/:liked` | Replies can't be liked: `type` is hard-coded to post (`controller.js:843, 871, 886`) |

## Data model

The repository includes dumps for only `users`, `follows` and `transfers` (`backend/*.sql`). The code also uses `teams`, `posts`, `replies` and `likes`, plus `users.ranking`, `users.background_picture` and `users.fav_team` (`service.js`), none of which are in a dump. The `users` dump is not valid SQL: `'profile_picture'` is single-quoted (`users.sql:37`). So the full legacy schema **can't be reconstructed from the repository**. The model below is inferred from queries.

| Entity | Fields (inferred) | Notes |
| --- | --- | --- |
| `users` | id, username (unique), password hash, bio, profile/background picture URLs, fav_team, balance (default 1000), points, ranking, formation, 15 player slots `gk_1`..`fow_3` | Account, profile, current squad and score in one row |
| `teams` | id, user, gameweek, formation, 15 player slots, `total_points`, 15 `*_points` | Gameweek snapshot of a squad |
| `transfers` | id, user, position slot, player_in, player_out, created_at | Audit trail only; no cost |
| `follows` | id, follower_id, followed_id, timestamp | No unique constraint on the pair |
| `posts` | id, user, content, image, created_at, updated_at | |
| `replies` | id, user, type (post or reply), replying_to, content | Polymorphic reference with no foreign key |
| `likes` | id, user, type, liked | Polymorphic reference with no foreign key |

Player and club IDs are FPL IDs, stored with no foreign key or local copy.

## Game rules as implemented

| Rule | Legacy behaviour | Source |
| --- | --- | --- |
| Squad | 2 GK, 5 DEF, 5 MID, 3 FWD | `Transfer.js:40-43` |
| Budget | 1000 (in 0.1m units, so 100.0m), checked only in the browser | `users.sql:38`, `Transfer.js:114` |
| Club limit | At most 3 players per club, checked only in the browser | `Transfer.js:72` |
| Formations | `4-4-2`, `4-3-3`, `4-5-1`, `3-5-2`, `3-4-3`, `5-4-1`, `5-3-3`. **`5-3-3` fields 12 players.** | `TeamManagement.js:41-49` |
| Transfers | Unlimited and free; no deadline lock | `Transfer.js:76-88` |
| Deadline | 38 hard-coded cron times with no year (2022/23 shape) | `scheduler.js:4-43` |
| Scoring | Sum of starters' FPL `event_points`. Bench players, including `gk_2`, never count. No captain, vice-captain, chips or automatic substitutions. | `scheduler.js:89-137` |
| Standings | One global ranking by total points | `scheduler.js:149-157`, `service.js:73-84` |

## Integrations

- **FPL `bootstrap-static`**: called on every football-data request and by the scoring job, with no cache, timeout, retry or error handler. A failed fetch leaves the HTTP request hanging (`controller.js:358-446`). Licensing is covered in football data sources (#5, [PR #15](https://github.com/footycouch/footycouch/pull/15)).
- **Premier League images**: hot-linked club badges and shirts (`components/Profile.js`, `components/TeamManagement.js`). These are trade marks and are not reusable.
- **Cloudinary**: user images. This is a legacy dependency. The rebuild's storage must work for local development; the actual storage choice is deferred (#4, #7). Cloudinary is not a reason to require local-only storage.

## Technical debt and defects

| # | Finding | Source |
| --- | --- | --- |
| D1 | Scoring runs only from August to December: deadlines are compared using the current year, so from January every August deadline is "in the future" and the job scores gameweek 0, which has no snapshots | `scheduler.js:73-82` |
| D2 | Points are written to `teams` row `id = user id`, not the snapshot's own ID, so another user's history row is updated | `scheduler.js:138`, `service.js:372-387` |
| D3 | Users' totals are read-modify-written concurrently, and the whole ranking is recomputed once per squad | `scheduler.js:142-157` |
| D4 | The scheduler throws if a squad player is missing from FPL data (`find(...)` is undefined), or on a database error (`results.status` on undefined) | `scheduler.js:51, 95-136` |
| D5 | Saving transfers resets the chosen formation to `4-4-2` | `Transfer.js:90` |
| D6 | `5-3-3` is offered, but it fields 12 players | `TeamManagement.js:48` |
| D7 | The duplicate-like check passes its arguments in the wrong order, so it never finds the existing like | `controller.js:843`, `service.js:561` |
| D8 | Replies to replies and likes on replies are in the API comments, but they never worked end-to-end. `addReply` accepts the caller's `type` (`controller.js:781-784`); `getReplies` hard-codes the post type (`controller.js:797-799`); likes are post-only (`controller.js:843, 871, 886`). Creation can accept a nested-reply type, but retrieval and the UI do not support it. | `controller.js:781-784, 797-799, 843, 871, 886` |
| D9 | A transfer runs two unsequenced queries, outside a transaction, and can attempt two responses | `controller.js:649-667` |
| D10 | Some error paths never respond (`controller.js:92-93`) or call `res.status()` with no code (`controller.js:107`). "Not found" is returned as 403. | `controller.js` |
| D11 | The feed has no ordering or pagination | `service.js:441-455` |
| D12 | The backend URL is hard-coded throughout the frontend, with stale localhost and Vercel alternatives | `frontend/src/components/*.js` |
| D13 | The match schedule page is a placeholder | `components/MatchSchedule.js:1-3` |
| D14 | The schema dumps are incomplete and invalid (see Data model) | `backend/*.sql` |
| D15 | Duplicate by-username and by-ID routes for the same operations | `router.js:62-67` |
| D16 | Transfers are recorded but never read: no route or page shows transfer history, although the README lists it | `service.js:319-330`, `router.js` |

## Security gaps

| # | Finding | Source |
| --- | --- | --- |
| S1 | **No server-side authentication or authorisation.** Login issues no session or token. Every write takes the acting user from the URL or body, so anyone can act as anyone. | `router.js:49-91` |
| S2 | The frontend "token" is the username in `localStorage` | `Token.js:17-20` |
| S3 | **Password hashes are returned** by login and by user lookup | `controller.js:114, 134, 159`; `service.js:49, 62` |
| S4 | **SQL injection**: the transfer `position` from the request body is concatenated into the column list | `service.js:391` |
| S5 | The server trusts client-supplied `balance` and `points`, so budgets and scores can be set to any value | `controller.js:448-514, 642-668` |
| S6 | 200 MB request bodies are accepted, and any `image` string is passed to Cloudinary's uploader | `index.js:22-24`; `controller.js:170-246` |
| S7 | The password policy (8+ characters, mixed case, digit) is checked only in the browser | `Register.js:33-37` |
| S8 | No rate limiting, account lockout, content limits or moderation | whole backend |
| S9 | Errors are logged with `console.log` only; there is no audit trail of who changed what | whole backend |

## Testing gaps

- 26 backend Jest tests across 6 files (`backend/__tests__/`, `backend/test-reports/test-results.xml`: 26 tests, 0 failures). They cover signup, login, follow, like, add post and the FPL proxy.
- Every test mocks the service layer, so no SQL runs. That is why D7 passes `like.test.js`.
- No tests for squads, transfers, scoring, the scheduler, standings, replies or images.
- No frontend tests, despite Testing Library being installed.
- No integration or end-to-end tests, no CI, and no lint configuration beyond Create React App defaults.

## External client compatibility

Future external clients, including agents (#1), need to use the same API as the web app. The legacy API can't serve that role:

- There is no credential to give a client (S1, S2).
- Rules live in the browser, so a second client would have to reimplement them, or could bypass them (S5).
- Responses are inconsistent (`data`, `results`, bare objects, 403 for not found) and unversioned.
- It exposes FPL's response shapes directly, tying clients to FPL's field names.

**Uncertainties:**
- The deployed database may differ from the code (D14). The rebuild doesn't need it, because there is no data migration (#1).
- How the deployed scheduler behaved on Railway (process restarts, time zone) is unknown. The cron times have no time zone (`scheduler.js:47`).
- Which features users actually used is unknown. There is no analytics.
