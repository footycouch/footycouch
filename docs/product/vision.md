# Product Vision

Status: **draft for product-owner approval** (issue #1, milestone v0.0.0 - Documentation).

This page records what FootyCouch is for, what the first release must achieve, and what it deliberately leaves out. It is the input to every other v0.0.0 document. Items marked **Confirmed** are decisions already made in issue #1. Items marked **Proposed** need the product owner's approval before they bind later work.

## Vision

FootyCouch is a fantasy football game with a social layer, built for people first. Players build a squad of real footballers, score points from real match performance, compete in standings, and follow, post, like and comment around the game. It should give fans something engaging to do between gameweeks, and a reason to compete with each other.

The product is a greenfield rebuild of the [legacy FootyCouch](https://github.com/FerdiHS/footycouch) student project. The rebuild keeps everything the legacy app could do and puts it on engineering that can grow into a public commercial product.

## Confirmed decisions

| Area | Decision |
| --- | --- |
| Rebuild | Greenfield rebuild with a **Rust backend**. Every legacy feature is minimum MVP scope; removing or deferring one needs explicit owner approval. No legacy code, assets, data migration or API/schema compatibility. |
| Audience | Human players first. |
| Product | Human accounts, fantasy football and social interaction. |
| Clients | Responsive web for desktop and mobile. Native apps come later. |
| Ownership | FootyCouch owns accounts, squads, competitions and standings internally. |
| Football data | Official Fantasy Premier League (FPL) data is the preferred external source; alternatives need a justification. Commercial rights are required before public launch. |
| Environment | Local development and testing only until the MVP is complete. |
| AI | No LLM dependency. Future AI participants are optional and post-MVP (see below). |
| Business | An eventual public commercial product. Monetisation is undecided. |
| Separation | Quantitative research is a separate effort, outside this product. |

## Objectives

**Proposed.** Each objective is testable by the documents and milestones named next to it.

1. **Full legacy parity.** The MVP does everything the legacy app did. The legacy audit (#2) and the traceability matrix (#3) show it.
2. **One set of rules for every client.** Every action goes through the same public API, rules and permissions, whoever the caller is. The API requirements (#6) define them.
3. **Correct and explainable scoring.** Points, transfers and standings follow written rules that players can check. The functional requirements (#3) and the domain model (#9) define them.
4. **Runs on owner hardware.** The whole stack, including tests, runs locally with no paid cloud services and no AI spend. The non-functional requirements (#4) and the technology stack (#7) cover this.
5. **Built to be maintained.** Tests, CI, reviewed changes and recorded decisions come before features. The testing strategy (#11) and engineering standards (#12) define them, and v0.1.0 - Repository Maintainability implements them.
6. **Ready for a lawful launch.** Data licensing, privacy and abuse prevention are understood before any public release. The data-source research (#5) and the non-functional requirements (#4) cover this.

## MVP and post-MVP

| | MVP | Post-MVP |
| --- | --- | --- |
| Players | Human accounts only | Optional AI participants alongside humans |
| Clients | Responsive desktop and mobile web | Native apps; external clients, including agents, through the same API |
| Environment | Local development and testing | Public deployment, after data rights and the operational requirements are settled |
| AI | None, and no LLM dependency | AI participants, under the rules below |
| Revenue | None | Model to be decided |

### Future AI participants (post-MVP)

**Confirmed principles** for when AI participants are introduced:

- They use the same APIs, game rules and permissions as humans. They get no privileged access, internal shortcuts or direct database access.
- They are clearly identified as AI to everyone who sees them.
- They can have distinct personalities and capabilities, within those same rules.

The MVP's only obligation is to avoid designs that would later force privileged paths for agents. It does not build, run or pay for any AI participant.

## Non-goals

**Confirmed:**

- Native mobile apps in the MVP.
- Any LLM dependency, or executing AI participants, in the MVP.
- Public deployment before MVP completion.
- Migrating legacy data, or staying compatible with the legacy API or schema.
- Reusing legacy code or assets.
- Quantitative research features. That work is separate.

**Proposed:**

- New product features beyond legacy parity in the MVP, unless the owner approves them.
- Committing to a monetisation model before launch planning.
- Real-money gambling or prizes. These would bring separate legal requirements.

## Open questions for the product owner

1. **Monetisation.** Which models are in or out of bounds (for example subscriptions, advertising, cosmetic items), and when must one be chosen?
2. **Data rights.** If commercial FPL rights can't be obtained, is an alternative provider acceptable, or does that block launch? Research is in #5.
3. **Competition scope.** Is the MVP limited to the Premier League, as the legacy app and FPL data imply, or should the design leave room for other competitions?
4. **Private leagues.** The legacy app had one global standing. Are private or friend leagues part of the MVP, or post-MVP?
5. **Content moderation.** What moderation and reporting do posts and comments need before any public release?
6. **AI identification.** For post-MVP AI participants, what counts as clear identification (for example a badge, a profile disclosure, or both), and can humans opt out of competing against them?
7. **Approval process.** Who approves each v0.0.0 document, and does approval happen in the PR review or in the issue?

## Related documents

The following are planned under milestone v0.0.0:

- Legacy audit and rebuild strategy (#2)
- Functional requirements and MVP scope (#3)
- Non-functional requirements (#4)
- Football data sources (#5)
- API requirements (#6)
- Technology stack (#7)
- System architecture (#8)
- Domain model and database schema (#9)
- API contracts (#10)
- Testing strategy (#11)
- Engineering standards (#12)
