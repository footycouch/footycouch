# FootyCouch Product Vision

- **Status:** Approved by product owner (2026-12-06)
- **Target milestone:** v0.0.0 - Documentation

## Vision

FootyCouch helps football fans stay engaged between matches through fantasy football, friendly competition, and social interaction around the sport. It is a human-first product intended to become a public commercial service, with the MVP focused on a responsive web experience.

## Objectives

- Give football fans a way to stay engaged with the sport between matchdays.
- Bring fantasy team management, competition, and social interaction together in one product.
- Rebuild the legacy product with a greenfield Rust backend and improved engineering while retaining all legacy functionality as the minimum MVP scope.
- Keep a path open to an eventual public commercial product without making unapproved business or provider commitments.

## Confirmed direction

### MVP

- The MVP is human-first and supports human accounts, fantasy football, and social interaction.
- FootyCouch owns its internal accounts, squads, competitions, and standings.
- The web experience is responsive for desktop and mobile browsers. Native apps are a later consideration.
- The backend is a greenfield Rust rebuild. All legacy functionality is the minimum MVP scope; detailed inventory and any proposed scope exceptions belong to the legacy audit in [Issue #2](https://github.com/footycouch/footycouch/issues/2). Feature removal or deferral requires explicit product-owner approval.
- Development and testing remain local until MVP completion. This vision does not set a public launch date.
- Official Fantasy Premier League (FPL) data is preferred. An alternative source needs justification, and commercial rights for the chosen data are required before public launch.
- The MVP has no LLM dependency and does not include AI participants.

### Future direction

- FootyCouch is intended eventually to be a public commercial product. Its monetisation model remains undecided.
- Optional AI participants may be considered after the MVP. If introduced, they use the same APIs, rules, and permissions as human participants, are clearly identified as AI, and have distinct personalities and capabilities. They receive no privileged access.
- Native applications may be considered after the responsive web product.

## Non-goals

- Building native applications as part of the MVP.
- Requiring an LLM or running AI participants in the MVP.
- Giving future AI participants different or elevated permissions.
- Preserving legacy API or schema compatibility, or migrating historical data; legacy functionality is the feature-scope baseline only.
- Including quantitative research in the FootyCouch product.
- Selecting a monetisation model or committing to a specific external football-data provider in this vision.

## Open questions

- Which external football-data source will be selected, and what usage and commercial rights will be available? FPL is preferred but is not yet a confirmed provider commitment.
- What monetisation model, if any, will support the eventual commercial product?
- What frontend technology will be used? The Rust backend is confirmed; the frontend choice remains open.
- What detailed feature, journey, and game-rule inventory defines legacy parity? Issue #2 covers that audit after this vision is approved.
- What timing and specific capabilities will be considered for optional AI participants after the MVP?

## Related decisions

- [Issue #1](https://github.com/footycouch/footycouch/issues/1) is the authority for this vision and requires product-owner approval.
- [Issue #2](https://github.com/footycouch/footycouch/issues/2) starts after Issue #1 is approved and records the legacy feature inventory and rebuild strategy.
- [Issue #3](https://github.com/footycouch/footycouch/issues/3) translates the approved vision and legacy audit into functional requirements and MVP scope.
