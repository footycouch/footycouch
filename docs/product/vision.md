# Product Vision

Status: **approved** (issue #1, milestone v0.0.0 - Documentation). Approving review: FerdiHS, [review 6444156896](https://github.com/footycouch/footycouch/pull/14#pullrequestreview-6444156896), Dec 21, 2026, on `2e09c38`.

This page records what FootyCouch is for, what the first release must achieve, and what it deliberately leaves out. It is the input to every other v0.0.0 document. Items marked **Confirmed** are agreed decisions. Where a decision below revises earlier direction in #1, the decision here supersedes it. Items marked **Approved** are accepted. Items marked **Deferred** are not decided now.

## Vision

FootyCouch is a fantasy football game with a social layer, built for people first. Players build a squad of real footballers, score points from real match performance, compete in standings, and follow, post, like and comment around the game. It should give fans something engaging to do between gameweeks, and a reason to compete with each other.

The product is a greenfield rebuild of the [legacy FootyCouch](https://github.com/FerdiHS/footycouch) student project: a new Rust backend and a new frontend (technology choice owned by #7). The legacy app is a functional reference only. The rebuild keeps every legacy feature as minimum MVP scope.

## Confirmed decisions

| Area | Decision |
| --- | --- |
| Rebuild | Greenfield rebuild of both backend (Rust) and frontend. The frontend technology choice remains subject to owner approval in #7 (PR #20). Every legacy feature is minimum MVP scope; removing or deferring one needs explicit product-owner approval. Use the legacy app as a functional reference only; no reuse of legacy code or assets, no data migration, and no API/schema compatibility requirement. |
| Audience | Human players first. |
| Product | Human accounts, fantasy football and social interaction. |
| Clients | Responsive web for desktop and mobile. Native apps come later. |
| Ownership | FootyCouch owns accounts, squads, competitions and standings internally. |
| Competition | English Premier League only for the MVP. Expansion is unlikely and is not a committed requirement. |
| Football data | Official FPL data remains preferred; justified alternative providers are acceptable. Keep the integration replaceable, without a multi-provider system. Public accessibility is not permission. Development uses synthetic or appropriately licensed data and does not wait on contact with the Premier League. Resolve applicable usage rights before integrating restricted live data (#5, #15). If a public launch is later pursued, resolve the necessary rights before release. |
| Environment | Local development is supported. Codex-assisted development, including Codex cloud execution and usage, is allowed. No public deployment in the MVP. Hosting and execution strategy are deferred. |
| Leagues | Global standings for the MVP. Private and friend leagues are post-MVP. |
| Moderation | No dedicated moderation system in the MVP. Baseline authentication, authorisation, security and privacy stay in the MVP (#4). If public access is later pursued, appropriate safeguards before public access. The dedicated moderation design is deferred (#3, #4). |
| AI | No AI participants and no LLM dependency in the MVP. Future AI participants are optional and post-MVP (see below). |
| Business | No monetisation in the MVP. Commercialisation and a public launch are optional future decisions, not committed objectives. |
| Approval | One author and one independent human reviewer per documentation PR. Hansen and Ferdinand review each other's work. Decisions are recorded in the document; formal approval is the pull-request review. The workflow is #12. |
| Separation | Quantitative research is a separate effort, outside this product. |

## Objectives

**Approved**, except items marked **Deferred**. Each approved objective is testable by the documents and milestones named next to it. An approved or deferred item does not override a confirmed decision above.

1. **Full legacy parity.** **Approved.** The MVP does everything the legacy app did. Removing or deferring a legacy feature needs explicit product-owner approval. The legacy audit (#2) and the traceability matrix (#3) show it.
2. **One set of rules for client-facing actions.** **Approved.** Every player-facing action, and every equivalent external-client action, goes through the same API, rules and permissions, including a future AI participant. Future AI participants get no privileged shortcuts. Internal scheduled processing, maintenance and authorised administrative work are not required to use those player-facing endpoints. The API requirements (#6) define the client-facing rules.
3. **Correct and explainable scoring.** **Approved.** Points, transfers and standings follow written rules that players can check. The functional requirements (#3) and the domain model (#9) define them.
4. **Development environment.** **Deferred.** Local development remains supported, and Codex-assisted development, including Codex cloud execution and usage, is allowed. Local-only execution, no paid cloud services, and zero AI spend are not mandatory. The hosting and execution strategy is deferred (#4, #7). The MVP product itself still has no LLM dependency or AI participants.
5. **Built to be maintained.** **Approved.** Tests, CI, reviewed changes and recorded decisions come before features. The testing strategy (#11) and engineering standards (#12) define them, and v0.1.0 - Repository Maintainability implements them.
6. **Public-launch readiness.** **Deferred.** Public or commercial launch preparation is not an MVP objective unless a public release is explicitly decided later. Development uses synthetic or appropriately licensed data. Applicable rights are resolved before restricted data use. Baseline authentication, authorisation, security and privacy obligations still apply (#4). If a public launch is pursued, the necessary rights and safeguards are resolved before release (#3, #4, #5, #15).

## MVP and post-MVP

| | MVP | Post-MVP |
| --- | --- | --- |
| Players | Human accounts only | Optional AI participants alongside humans |
| Clients | Responsive desktop and mobile web | Native apps; external clients, including agents, through the same API |
| Competition | English Premier League only. No multi-competition platform. | Expansion is not committed; reconsider after the MVP |
| Standings | Global standings | Private and friend leagues |
| Environment | Local development supported. Codex cloud execution allowed. No public deployment. | Hosting and public deployment are optional later decisions, not committed. If public access is pursued, necessary rights and safeguards are resolved first. |
| AI | None, and no LLM dependency | AI participants, under the rules below |
| Moderation | No dedicated moderation system. Authentication, authorisation, security and privacy still apply (#4). | If public access is pursued, appropriate safeguards before public access; the dedicated moderation system and detailed rules are deferred (#3, #4). |
| Revenue | None | Optional future business-model decision. Not a committed milestone. |

### Future AI participants (post-MVP)

**Confirmed principles** for when AI participants are introduced:

- They use the same APIs, game rules and permissions as humans. They get no privileged access, internal shortcuts or direct database access.
- They are clearly identified as AI to everyone who sees them. Specific labelling and human opt-out rules are deferred until the post-MVP AI participation design.
- They can have distinct personalities and capabilities, within those same rules.

The MVP's only obligation is to avoid designs that would later force privileged paths for agents. It does not build or run any AI participant.

## Non-goals

**Confirmed:**

- Native mobile apps in the MVP.
- Any LLM dependency, or executing AI participants, in the MVP.
- Public deployment before MVP completion.
- Migrating legacy data, or staying compatible with the legacy API or schema.
- Reusing legacy code or assets.
- Monetisation in the MVP.
- Any competition other than the English Premier League, or a multi-competition platform, in the MVP.
- Private or friend leagues in the MVP.
- A dedicated moderation system in the MVP.
- Quantitative research features. That work is separate.

**Approved:**

- New product features beyond legacy parity in the MVP, unless the owner approves them.

**Deferred:**

- Real-money gambling or prizes, and any other restriction on a future revenue model. These are considered only if monetisation is later pursued.

## Decisions

Agreed for this revision. The confirmed part of each item supersedes the relevant earlier direction in #1 where they differ. Unresolved detail is marked **Deferred** and points at the issue or document that owns it. Downstream documents #3, #4, #5 (and pull request #15), #6 and #7 will carry these decisions as appropriate. This page does not change those documents.

1. **Monetisation.** No monetisation in the MVP. Commercialisation is an optional future decision, unlikely at present, and not a committed objective. **Deferred:** any future business model, and any restriction on a future revenue model, including real-money gambling or prizes. No issue owns that later decision. MVP scope tracks monetisation under #3 (`docs/product/mvp-scope.md`).
2. **Data rights.** Official FPL remains preferred. A justified alternative provider is acceptable. Keep the integration replaceable, without a multi-provider system. Development uses synthetic or appropriately licensed data and does not wait on contact with the Premier League. Public accessibility is not permission. Resolve applicable usage rights before integrating restricted live data. If a public launch is later pursued, resolve the necessary rights before release. **Deferred:** provider choice and the rights analysis, in #5 and #15 (`docs/research/football-data-sources.md`).
3. **Competition scope.** The MVP is the English Premier League only, as one competition. Expansion is unlikely and is not a committed requirement. **Deferred:** whether to add a competition after the MVP. No issue owns that reconsideration. MVP functional scope is #3. Provider consequences of a single competition are in #5 and #15.
4. **Private and friend leagues.** Post-MVP. Global standings are enough for legacy parity. **Deferred:** league design, in #3 (`docs/product/functional-requirements.md`, OPEN-7 / FR-STD-3, and `docs/product/mvp-scope.md`).
5. **Moderation and reporting.** The dedicated moderation system waits until after the MVP. If public access is later pursued, appropriate safeguards before public access. Detailed moderation logic is a later decision. Ordinary MVP authentication, authorisation, security and privacy still apply (#4). **Deferred:** the moderation design, in #3 (`docs/product/functional-requirements.md`, OPEN-9 / FR-SOC-9) and #4 (`docs/architecture/non-functional-requirements.md`, NFR-38).
6. **AI.** No AI participants and no LLM dependency in the MVP. Future AI participants are clearly identified and use the same APIs, game rules and permissions as humans, with no privileged access. **Deferred:** specific labelling and human opt-out rules, to the post-MVP AI participation design. No issue owns that design yet. #3 (FR-API-2) is the requirements entry for future agents.
7. **Approval.** One author and one independent human reviewer per documentation PR. Hansen and Ferdinand review each other's work. Agreed decisions are recorded in the document; formal approval is the pull-request review. Disagreements are resolved before merge. Ferdinand retains product-owner responsibility for fundamental product direction. That responsibility still requires the independent review. **Deferred:** the contribution workflow that carries this, in #12 (`docs/engineering/engineering-standards.md`).
8. **Development environment.** Local development remains supported. Codex-assisted development, including Codex cloud execution and usage, is allowed. Local-only execution, a ban on paid cloud services, and zero AI spend are not mandatory. Non-public development and testing stay distinct from public deployment. **Deferred:** the hosting and execution strategy, in #4 and #7. The MVP product itself still has no LLM dependency or AI participants.
9. **Public launch.** A public or commercial launch is an optional future decision, not an MVP objective. Development uses synthetic or appropriately licensed data. Applicable rights are resolved before restricted data use. Baseline authentication, authorisation, security and privacy obligations still apply. **Deferred:** if a public launch is pursued, the necessary rights and safeguards are resolved before release (#3, #4, #5, #15).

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
