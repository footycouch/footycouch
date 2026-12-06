# MVP Scope

Status: **draft for owner review** (issue #3). Requirement IDs refer to [functional requirements](functional-requirements.md).

## In the MVP

The MVP is legacy parity, done correctly, running locally:

- **Accounts:** FR-ACC-1 to FR-ACC-6.
- **Profiles:** FR-PRO-1 to FR-PRO-4.
- **Squads and transfers:** FR-SQD-1 to FR-SQD-7, FR-TRF-1 to FR-TRF-6.
- **Gameweeks, scoring and standings:** FR-GW-1, FR-GW-2, FR-SCO-1 to FR-SCO-6, FR-STD-1, FR-STD-2.
- **Social:** FR-SOC-1 to FR-SOC-8.
- **Football data:** FR-DATA-1 to FR-DATA-4, using synthetic or licensed data only (#5).
- **Clients:** responsive web for desktop and mobile; FR-API-1.

The MVP is complete when every legacy feature in the traceability matrix is met by its requirements and their acceptance tests pass locally (#11).

## Not in the MVP

| Item | Why | When |
| --- | --- | --- |
| AI participants (FR-API-2) and any LLM dependency | Confirmed in #1 | Post-MVP |
| Native mobile apps | Confirmed in #1 | Post-MVP |
| Public deployment | Confirmed in #1; also blocked on data rights (#5) | After MVP completion |
| Private leagues (OPEN-7) | Not in legacy | Post-MVP, if approved |
| Auto-subs, captaincy, chips (OPEN-5) | Not in legacy | Post-MVP, if approved |
| Replies to replies, likes on replies (OPEN-8) | Never worked in legacy (E4) | Post-MVP, if approved |
| Fixtures page (OPEN-10) | Legacy placeholder only (E3) | If the owner wants it |
| Reporting and moderation (OPEN-9) | Not in legacy | Required before public release |
| Player photos, club badges, kits | Need licences (E5) | After licensing |
| Monetisation | Undecided (#1) | Launch planning |

## Changes from legacy behaviour

These keep each legacy capability but change how it works. All need owner approval as part of approving this document:

- Server-enforced rules for budget, club limit, squad shape and transfers (legacy enforced them in the browser).
- Real authentication; the acting user always comes from the credential.
- `5-3-3` removed (E1).
- Edit and delete for posts and replies get a UI (E2).
- Transfer history becomes viewable (D16).
- Scoring from FootyCouch's rules and data, with provisional and final states.
