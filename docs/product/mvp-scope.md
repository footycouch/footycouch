# MVP Scope

Status: **draft for owner review** (issue #3). Requirement IDs refer to [functional requirements](functional-requirements.md). Inputs include the approved [product vision](vision.md) (#1, PR #14) and the draft legacy inventory (#2), including owner-approved exceptions E1–E5.

## In the MVP

The MVP is legacy parity, done correctly. Local development is supported; there is no public MVP deployment.

- **Accounts:** FR-ACC-1 to FR-ACC-4 and FR-ACC-6. FR-ACC-5 (login rate limiting) is deferred to post-MVP and revisited before public access.
- **Profiles:** FR-PRO-1 to FR-PRO-4.
- **Squads and transfers:** FR-SQD-1 to FR-SQD-7, FR-TRF-1 to FR-TRF-6.
- **Gameweeks, scoring and standings:** FR-GW-1, FR-GW-2, FR-SCO-1 to FR-SCO-6, FR-STD-1, FR-STD-2.
- **Social:** FR-SOC-1 to FR-SOC-8, including owner-only edit and delete of one's own posts and replies (E2).
- **Football data:** FR-DATA-1 to FR-DATA-4, using synthetic or licensed data only (#5).
- **Clients:** responsive web for desktop and mobile; FR-API-1.

The MVP is complete when every legacy feature in the traceability matrix is met by its requirements and their acceptance tests pass (#11).

## Not in the MVP

| Item | Why | When |
| --- | --- | --- |
| AI participants (FR-API-2) and any LLM dependency | Confirmed in the approved vision | Post-MVP |
| Native mobile apps | Confirmed in the approved vision | Post-MVP |
| Public deployment | Confirmed in the approved vision; also blocked on data rights (#5) | Optional later decision, not an MVP objective |
| Private leagues (OPEN-7) | Not in legacy | Owner-approved post-MVP deferral |
| Auto-subs, captaincy, chips (OPEN-5) | Not in legacy | Post-MVP, if approved |
| Replies to replies, likes on replies (OPEN-8) | Never worked end-to-end in legacy (E4) | Owner-approved post-MVP deferral |
| Fixtures page (OPEN-10) | Legacy placeholder only (E3) | Owner-approved post-MVP deferral |
| Dedicated reporting and moderation (OPEN-9) | Not in legacy | Post-MVP; safeguards before any later public access |
| Login and API rate limiting (FR-ACC-5, NFR-25) | Owner-approved deferral | Post-MVP; revisit before public access |
| Player photos, club badges, kits | Need licences (E5) | After licensing; MVP uses neutral placeholders |
| Monetisation | No monetisation in the MVP (approved vision) | Optional future decision, not a committed objective |

## Changes from legacy behaviour

These keep each legacy capability but change how it works. E1 and E2 are owner-approved:

- Server-enforced rules for budget, club limit, squad shape and transfers (legacy enforced them in the browser).
- Real authentication; the acting user always comes from the credential.
- Invalid `5-3-3` replaced with `5-3-2`, and `5-2-3` added, giving the eight legal formations in FR-SQD-5 (E1).
- Owner-only, auth-checked edit and delete of one's own posts and replies, with a UI (E2). Post deletion is approved new scope, not legacy parity.
- Transfer history becomes viewable (D16).
- Scoring from FootyCouch's rules and data, with provisional and final states.
