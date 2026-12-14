# Product Vision

Status: **draft** (issue #1, milestone v0.0.0 - Documentation). Approving review: not yet recorded.

This page records what FootyCouch is for, what the first release must achieve, and what it deliberately leaves out. It is the input to every other v0.0.0 document. Items marked **Confirmed** were agreed in issue #1 or in the decisions below. Items marked **Proposed** need approval before they bind later work.

## Vision

FootyCouch is a fantasy football game with a social layer, built for people first. Players build a squad of real footballers, score points from real match performance, compete in standings, and follow, post, like and comment around the game. It should give fans something engaging to do between gameweeks, and a reason to compete with each other.

The product is a greenfield rebuild of the [legacy FootyCouch](https://github.com/FerdiHS/footycouch) student project: a new Rust backend and a new frontend (technology choice owned by #7). The legacy app is a functional reference only. The rebuild keeps every legacy feature as minimum MVP scope and puts it on engineering that can grow into a public commercial product.

## Confirmed decisions

| Area | Decision |
| --- | --- |
| Rebuild | Greenfield rebuild of both backend (Rust) and frontend. The frontend technology choice remains subject to owner approval in #7 (PR #20). Every legacy feature is minimum MVP scope; removing or deferring one needs explicit product-owner approval. Use the legacy app as a functional reference only; no reuse of legacy code or assets, no data migration, and no API/schema compatibility requirement. |
| Audience | Human players first. |
| Product | Human accounts, fantasy football and social interaction. |
| Clients | Responsive web for desktop and mobile. Native apps come later. |
| Ownership | FootyCouch owns accounts, squads, competitions and standings internally. |
| Competition | English Premier League only for the MVP. Expansion is unlikely and is not a committed requirement. |
| Football data | Official FPL data remains preferred; justified alternative providers are acceptable. Keep the integration replaceable, without a multi-provider system. Public accessibility is not permission. Development uses synthetic or appropriately licensed data and does not wait on contact with the Premier League. Resolve applicable usage rights before integrating restricted live data, and commercial rights before public launch (#5, #15). |
| Environment | Local development and testing only until the MVP is complete. |
| Leagues | Global standings for the MVP. Private and friend leagues are post-MVP. |
| Moderation | No dedicated moderation system in the local MVP. Appropriate safeguards are required before public users. Ordinary authentication, authorisation and security stay in the MVP (#4). |
| AI | No AI participants and no LLM dependency in the MVP. Future AI participants are optional and post-MVP (see below). |
| Business | An eventual public commercial product. No monetisation in the MVP; the future business model is a separate decision after the MVP. |
| Approval | One author and one independent human reviewer per documentation PR. Hansen and Ferdinand review each other's work. Decisions are recorded in the document; formal approval is the pull-request review. The workflow is #12. |
| Separation | Quantitative research is a separate effort, outside this product. |

## Objectives

**Proposed.** Each objective is testable by the documents and milestones named next to it. A proposed objective does not override a confirmed decision above.

1. **Full legacy parity.** The MVP does everything the legacy app did. Removing or deferring a legacy feature needs explicit product-owner approval. The legacy audit (#2) and the traceability matrix (#3) show it.
2. **One set of rules for every client.** Every action goes through the same public API, rules and permissions, whoever the caller is, including a future AI participant. The API requirements (#6) define them.
3. **Correct and explainable scoring.** Points, transfers and standings follow written rules that players can check. The functional requirements (#3) and the domain model (#9) define them.
4. **Runs on owner hardware.** The whole stack, including tests, runs locally with no paid cloud services and no AI spend. The non-functional requirements (#4) and the technology stack (#7) cover this.
5. **Built to be maintained.** Tests, CI, reviewed changes and recorded decisions come before features. The testing strategy (#11) and engineering standards (#12) define them, and v0.1.0 - Repository Maintainability implements them.
6. **Ready for a lawful launch.** Data licensing, privacy and the safeguards required before public users are understood before any public release. Detailed moderation logic is deferred (#3, #4). The data-source research (#5) and the non-functional requirements (#4) cover this.

## MVP and post-MVP

| | MVP | Post-MVP |
| --- | --- | --- |
| Players | Human accounts only | Optional AI participants alongside humans |
| Clients | Responsive desktop and mobile web | Native apps; external clients, including agents, through the same API |
| Competition | English Premier League only. No multi-competition platform. | Expansion is not committed; reconsider after the MVP |
| Standings | Global standings | Private and friend leagues |
| Environment | Local development and testing | Public deployment, after usage rights, commercial rights and safeguards for public users |
| AI | None, and no LLM dependency | AI participants, under the rules below |
| Moderation | No dedicated moderation system. Authentication, authorisation and security still apply (#4). | Appropriate safeguards required before public users; the dedicated moderation system and detailed rules are deferred (#3, #4). |
| Revenue | None | Business model decided separately after the MVP |

### Future AI participants (post-MVP)

**Confirmed principles** for when AI participants are introduced:

- They use the same APIs, game rules and permissions as humans. They get no privileged access, internal shortcuts or direct database access.
- They are clearly identified as AI to everyone who sees them. Specific labelling and human opt-out rules are deferred until the post-MVP AI participation design.
- They can have distinct personalities and capabilities, within those same rules.

The MVP's only obligation is to avoid designs that would later force privileged paths for agents. It does not build, run or pay for any AI participant.

## Non-goals

**Confirmed:**

- Native mobile apps in the MVP.
- Any LLM dependency, or executing AI participants, in the MVP.
- Public deployment before MVP completion.
- Migrating legacy data, or staying compatible with the legacy API or schema.
- Reusing legacy code or assets.
- Monetisation in the local MVP.
- Any competition other than the English Premier League, or a multi-competition platform, in the MVP.
- Private or friend leagues in the MVP.
- A dedicated moderation system in the local MVP.
- Quantitative research features. That work is separate.

**Proposed:**

- New product features beyond legacy parity in the MVP, unless the owner approves them.
- Real-money gambling or prizes, and any other restriction on a future revenue model.

## Decisions

Agreed for this revision. Each item is **Confirmed**. Unresolved detail is marked **Deferred** and points at the issue or document that owns it.

1. **Monetisation.** No monetisation in the local MVP. Any future business model is a separate decision after the MVP. **Deferred:** which model, and which revenue restrictions apply. No issue owns that later decision. MVP scope tracks monetisation under #3 (`docs/product/mvp-scope.md`). Revenue restrictions such as gambling or prizes stay **Proposed** above.
2. **Data rights.** Official FPL remains preferred. A justified alternative provider is acceptable. Keep the integration replaceable, without a multi-provider system. Development uses synthetic or appropriately licensed data and does not wait on contact with the Premier League. Public accessibility is not permission. Resolve applicable usage rights before integrating restricted live data, and commercial rights before public launch. **Deferred:** provider choice and the rights analysis, in #5 and #15 (`docs/research/football-data-sources.md`).
3. **Competition scope.** The MVP is the English Premier League only, as one competition. Expansion is unlikely and is not a committed requirement. **Deferred:** whether to add a competition after the MVP. No issue owns that reconsideration. MVP functional scope is #3. Provider consequences of a single competition are in #5 and #15.
4. **Private and friend leagues.** Post-MVP. Global standings are enough for legacy parity. **Deferred:** league design, in #3 (`docs/product/functional-requirements.md`, OPEN-7 / FR-STD-3, and `docs/product/mvp-scope.md`).
5. **Moderation and reporting.** The dedicated moderation system waits until after the local MVP. Appropriate safeguards are required before the product is opened to public users. Detailed moderation logic is a later decision. Ordinary MVP authentication, authorisation and security still apply (#4). **Deferred:** the moderation design, in #3 (`docs/product/functional-requirements.md`, OPEN-9 / FR-SOC-9) and #4 (`docs/architecture/non-functional-requirements.md`, NFR-38).
6. **AI.** No AI participants and no LLM dependency in the MVP. Future AI participants are clearly identified and use the same APIs, game rules and permissions as humans, with no privileged access. **Deferred:** specific labelling and human opt-out rules, to the post-MVP AI participation design. No issue owns that design yet. #3 (FR-API-2) is the requirements entry for future agents.
7. **Approval.** One author and one independent human reviewer per documentation PR. Hansen and Ferdinand review each other's work. Agreed decisions are recorded in the document; formal approval is the pull-request review. Disagreements are resolved before merge. Ferdinand retains product-owner responsibility for fundamental product direction. That responsibility still requires the independent review. **Deferred:** the contribution workflow that carries this, in #12 (`docs/engineering/engineering-standards.md`).

## Related documents

The following are planned under milestone v0.0.0:

- Legacy audit and rebuild strategy (#2)
- Functional requirements and MVP scope (#3)
- Non-functional requirements (#4)
- Football data sources (#5, pull request #15)
- API requirements (#6)
- Technology stack (#7, pull request #20)
- System architecture (#8)
- Domain model and database schema (#9)
- API contracts (#10)
- Testing strategy (#11)
- Engineering standards (#12)
