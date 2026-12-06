# Legacy Feature Inventory

Status: **draft for owner review** (issue #2). Source: `FerdiHS/footycouch` at `7b2f207`. Evidence and defect IDs (D*, S*) are in the [legacy audit](../research/legacy-audit.md).

Per #1, every legacy feature is minimum MVP scope. Dispositions:
- **Retain**: rebuild the same user-visible behaviour.
- **Redesign**: keep the capability, but change how it works, to fix a defect or meet a confirmed decision.
- **Exception**: remove, defer or change scope. **Needs explicit owner approval.**

## Features

| ID | Feature | Legacy behaviour | Source | Disposition | Rebuild notes |
| --- | --- | --- | --- | --- | --- |
| F1 | Sign up | Username and password, confirmed twice | `controller.js:49-86`, `Register.js` | Redesign | Server-side password policy and rate limits (S7, S8) |
| F2 | Log in / log out | Username stored as "token" in the browser | `controller.js:138-168`, `Token.js` | Redesign | Real sessions or tokens, usable by external clients (S1, S2) |
| F3 | Edit bio | Free text | `router.js:62-63` | Retain | Length limit |
| F4 | Profile and background picture | Uploaded to Cloudinary | `controller.js:170-246` | Redesign | Local storage before MVP completion; size and type limits (S6) |
| F5 | Favourite club | Stored club ID | `router.js:57` | Retain | References internal club records (#5) |
| F6 | View own and other profiles | Profile, ranking, points, line-up, followers | `Profile.js`, `User.js` | Retain | Never expose credentials (S3) |
| F7 | Build initial squad | 15 players, 100.0m, max 3 per club | `Transfer.js:52-75` | Redesign | Rules enforced on the server (S5) |
| F8 | Choose formation and line-up | 7 formations, starters and bench | `TeamManagement.js` | Redesign | Remove `5-3-3` (D6, see E1); keep the chosen formation after transfers (D5) |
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
| F19 | Create post | Text and optional image | `controller.js:670-724` | Retain | Content and image limits (S6, S8) |
| F20 | Post history | User's own posts | `GET /users/id/:id/post` | Retain | |
| F21 | Home feed | Own and followed users' posts | `service.js:441-455` | Redesign | Ordered and paginated (D11) |
| F22 | Like / unlike | Posts only | `controller.js:841-895` | Redesign | One like per user per item, enforced by the database (D7) |
| F23 | Reply to posts | Replies to posts | `controller.js:781-808` | Retain | |
| F24 | Edit / delete posts and replies | API only, no UI | `router.js:82, 87-88` | Redesign | Owner-only, with UI (see E2) |
| F25 | Club and player browsing | FPL proxy by position and club | `router.js:70-78` | Redesign | Served from internal data (#5) |

All 21 core features listed in the legacy README are covered above. The rest come from the code.

## Exceptions for approval

| ID | Proposal | Reason |
| --- | --- | --- |
| E1 | Drop the `5-3-3` formation | It fields 12 players (D6). Keeping it would break the 11-player rule. |
| E2 | Add a UI for editing and deleting posts and replies | The legacy API had it, but users couldn't reach it. Proposed as parity, not a new feature. |
| E3 | Treat the match schedule page as **out of parity** | The legacy page was a placeholder (D13). Building a real fixtures page would be a new feature. Recommend including it in #3 only if the owner wants it. |
| E4 | Don't carry over replies to replies and likes on replies | The API comments mention them, but the code never supported them (D8). Recommend leaving them for #3 to decide. |
| E5 | No player photos, club badges or kits until licensed | Trade marks and Premier League images (#5). Neutral placeholders instead. |
