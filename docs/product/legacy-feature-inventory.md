# Legacy Feature Inventory

Status: **draft for owner review** (issue #2). Source: `FerdiHS/footycouch` at `7b2f207`. Evidence and defect IDs (D*, S*) are in the [legacy audit](../research/legacy-audit.md). Inputs include the approved [product vision](vision.md) (#1, PR #14). This inventory itself remains a draft until its own pull-request review records approval.

Per the approved vision, every legacy feature is minimum MVP scope. Dispositions:
- **Retain**: rebuild the same user-visible behaviour.
- **Redesign**: keep the capability, but change how it works, to fix a defect or meet a confirmed decision.
- **Exception**: remove, defer or change scope. Removing or deferring a legacy feature needs explicit owner approval. E1–E5 below are now recorded as owner-approved decisions from FerdiHS's review of PR #16.

## Features

| ID | Feature | Legacy behaviour | Source | Disposition | Rebuild notes |
| --- | --- | --- | --- | --- | --- |
| F1 | Sign up | Username and password, confirmed twice | `controller.js:49-86`, `Register.js` | Redesign | Server-side password policy (S7). Rate limiting is deferred to post-MVP and revisited before public access (#4). S8 remains a historical finding. Dedicated moderation is also post-MVP. |
| F2 | Log in / log out | Username stored as "token" in the browser | `controller.js:138-168`, `Token.js` | Redesign | Real sessions or tokens, usable by external clients (S1, S2) |
| F3 | Edit bio | Free text | `router.js:62-63` | Retain | Length limit |
| F4 | Profile and background picture | Uploaded to Cloudinary | `controller.js:170-246` | Redesign | Storage must work for local development; the actual storage choice is deferred (#4, #7). Size, type and security limits (S6). Cloudinary is a legacy dependency, not a reason to require local-only storage. |
| F5 | Favourite club | Stored club ID | `router.js:57` | Retain | References internal club records (#5) |
| F6 | View own and other profiles | Profile, ranking, points, line-up, followers | `Profile.js`, `User.js` | Retain | Never return passwords or hashes; do not disclose session credentials outside the authentication flow (S3) |
| F7 | Build initial squad | 15 players, 100.0m, max 3 per club | `Transfer.js:52-75` | Redesign | Rules enforced on the server (S5) |
| F8 | Choose formation and line-up | 7 formations, starters and bench | `TeamManagement.js` | Redesign | Replace invalid `5-3-3` with `5-3-2` and add `5-2-3` (D6, see E1). Exhaustive legal set: `3-4-3`, `3-5-2`, `4-3-3`, `4-4-2`, `4-5-1`, `5-2-3`, `5-3-2`, `5-4-1`. Prefer one server-owned formation rule over duplicated lists. Keep the chosen formation after transfers (D5). |
| F9 | Transfers | Unlimited, free, any time | `Transfer.js:76-88`, `controller.js:642-668` | Redesign | Server-calculated balance; atomic (D9, S4, S5). Limits and costs are a #3 decision |
| F10 | Transfer history (own and others) | Listed in the README, but only written: no route reads `transfers` and no page shows it | `service.js:319-330`, `router.js` | Redesign | Build the read side so the README feature actually exists |
| F11 | Player statistics | FPL fields shown in a pop-up | `Statistic.js` | Redesign | Licensed data in a provider-neutral model (#5) |
| F12 | View others' line-ups | Current and past squads | `UsersPage.js`, `PastHistory.js` | Retain | |
| F13 | Gameweek scoring | Starters' FPL `event_points` | `scheduler.js:71-161` | Redesign | Scoring rules owned by FootyCouch, gameweeks from data, correct history (D1-D4; #5) |
| F14 | Accumulated points | Total on the user | `users.points` | Retain | Derived from scored gameweeks, never client-supplied |
| F15 | Global standings | One ranking by total points | `scheduler.js:149-157`, `Home.js` | Retain | Ranking computed once per update (D3) |
| F16 | Gameweek history | Past squads and points per gameweek | `GET /teams/users/:id`, `PastHistory.js` | Retain | |
| F17 | Follow / unfollow | One-way follows | `router.js:58-59` | Retain | Unique per pair; acting user from the session |
| F18 | Followers and following (own and others) | Lists | `router.js:60-61`, `UserFollow.js` | Retain | |
| F19 | Create post | Text and optional image | `controller.js:670-724` | Retain | Content and image size, type and security limits (S6). User uploads stay in the MVP (see E5). |
| F20 | Post history | User's own posts | `GET /users/id/:id/post` | Retain | |
| F21 | Home feed | Own and followed users' posts | `service.js:441-455` | Redesign | Ordered and paginated (D11) |
| F22 | Like / unlike | Posts only | `controller.js:841-895` | Redesign | One like per user per item, enforced by the database (D7) |
| F23 | Reply to posts | Replies to posts | `controller.js:781-808` | Retain | |
| F24 | Edit / delete posts and replies | API-only post edit, reply edit and reply delete; no post-delete endpoint and no UI | `router.js:80-88` | Redesign | Owner-only, auth-checked edit and delete of one's own posts and replies, with UI (see E2). Post deletion is approved new scope, not legacy parity. |
| F25 | Club and player browsing | FPL proxy by position and club | `router.js:70-78` | Redesign | Served from internal data (#5) |

All 21 core features listed in the legacy README are covered above. The rest come from the code.

## Owner-approved exceptions

These items were proposed as exceptions and are now recorded as owner-approved decisions. They remain listed here so #3 can carry the scope.

| ID | Decision | Reason |
| --- | --- | --- |
| E1 | Replace invalid `5-3-3` with `5-3-2`, and add `5-2-3`. Support the exhaustive legal set `3-4-3`, `3-5-2`, `4-3-3`, `4-4-2`, `4-5-1`, `5-2-3`, `5-3-2`, `5-4-1`. | Legacy `5-3-3` fields 12 players (D6). With 1 GK, 3–5 DEF, 2–5 MID, 1–3 FWD and 11 starters, those eight formations are the unique legal set. Prefer one server-owned rule. #11 should unit-test all 8 legal formations, invalid ones including `5-3-3`, uniqueness and completeness, 11 starters + 4 bench, and preservation after transfers. |
| E2 | MVP UI plus owner-only, auth-checked edit and delete of one's own posts and replies. | Legacy `router.js:80-88` has post edit, reply edit and reply delete, but no post-delete endpoint, and none of these had a UI. Post deletion is approved new scope, not existing parity. |
| E3 | Real fixtures / match schedule page is planned post-MVP. | The legacy page was a placeholder (D13). Owner-approved deferral, not a rejection. |
| E4 | Nested replies and likes on replies are planned post-MVP. | Creation can accept a nested-reply type, but retrieval and the UI never supported it end-to-end (D8). Owner-approved deferral, not a rejection. |
| E5 | No unlicensed player photos, club badges or official kits in the MVP. Use original neutral placeholders: player initials, a generic shape with a club abbreviation, and a generic shirt with no official colours, sponsors or branding. | Trade marks and Premier League images (#5). Placeholders can be replaced once properly licensed. User-uploaded profile, background and post images (F4, F19) stay, with size, type and security limits. |
