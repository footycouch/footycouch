# Football Data Sources

Status: **research draft for owner review** (issue #5, milestone v0.0.0 - Documentation).
Evidence gathered: 2026-12-05. This is engineering research, not legal advice.

## Summary

1. **Official FPL data is technically easy to use, but its terms don't allow FootyCouch to use it without permission.** The endpoints are public, unauthenticated and rich enough for FPL-style scoring. However, the FPL Terms & Conditions forbid:
   - automated access to extract information
   - commercial exploitation of information obtained through the game
   - any use of game data without the Premier League's prior written consent

   That covers more than the "commercial rights before launch" constraint in #1. Even local development use is in tension with the automated-access clause. The project needs an owner decision on this before any ingestion work.
2. **No free source we verified offers per-player match statistics under a licence that clearly permits FootyCouch's use.** Fixtures, results and standings are available freely: openfootball is public domain, and football-data.org has a free tier. Player-level stats (minutes, assists, clean sheets, saves, bonus) come only from FPL or paid providers.
3. **Recommendation (for approval):**
   - Design a provider-neutral internal data model and compute scoring ourselves from raw match statistics.
   - Use synthetic fixtures for all development and tests.
   - Treat live FPL access as blocked until the Premier League gives written consent, or until the owner accepts a documented, limited exception for local research.
   - Ask the Premier League about licensing in parallel, and evaluate a licensed commercial provider before launch.

## What FootyCouch needs

These requirements come from the legacy app (`FerdiHS/footycouch` at `7b2f207`) and from #1. The functional requirements (#3) will confirm them.

| Need | Used for | Legacy source |
| --- | --- | --- |
| Player list: name, club, position, price, availability | Squad building, transfers, budget | `backend/config/fplapi.js` (`bootstrap-static`), `backend/command/controller.js` |
| Clubs | Display, favourite team, per-club squad limits | `/teams` routes |
| Gameweeks with deadlines | Locking squads, scoring windows | Hard-coded cron list in `backend/command/scheduler.js` |
| Points per player per gameweek | Scoring and standings | `event_points` from `bootstrap-static` (`scheduler.js`) |
| Fixtures and results | Match schedule page | `frontend/src/components/MatchSchedule.js` |
| Player statistics | Statistics page | `frontend/src/components/Statistic.js` |

**Legacy findings relevant to the rebuild:**
- The legacy app copied FPL's computed `event_points` instead of scoring from statistics. That makes it depend on FPL's scoring rules as well as FPL's data.
- It hard-coded 38 gameweek deadlines as cron expressions with no year, so they had to be edited by hand every season.
- It hot-linked Premier League club badges and FPL shirt images (`resources.premierleague.com`, `fantasy.premierleague.com/dist/img`) from `Profile.js` and `TeamManagement.js`. Those are Premier League and club trade marks (clause 29 below). The rebuild must not reuse them without permission.

## Official FPL (preferred, per #1)

### Endpoints

Endpoints were verified by direct unauthenticated GET requests on 2026-12-05, during gameweek 14 of 2026/27. None is documented or supported by the Premier League. They can change without notice.

| Endpoint (`https://fantasy.premierleague.com/api/...`) | Content observed | `cache-control` observed |
| --- | --- | --- |
| `bootstrap-static/` | 679 players (`elements`), 20 clubs, 38 gameweeks (`events`, with `deadline_time`), position rules (`element_types`), `game_settings` (squad size 15, 11 starters, max 3 per club, budget 1000 in units of 0.1m), and per-player season stats, prices and availability news | `max-age=300, stale-while-revalidate=3600` |
| `fixtures/` | 380 season fixtures: kickoff, scores, `finished`/`finished_provisional`, difficulty, per-fixture stat events | `no-cache, no-store` |
| `event/{gw}/live/` | Per player for one gameweek: minutes, goals, assists, clean sheets, saves, cards, bonus, `bps`, expected-goals metrics, `total_points` | `no-cache, no-store` |
| `element-summary/{player}/` | One player's fixtures, per-match history this season, and past-season totals (`history_past`) | not checked |
| `event-status/` | Processing state per day: `bonus_added`, points status | not checked |
| `entry/{id}/` and related | **Real FPL managers' public profiles.** Personal data with no use for FootyCouch. Do not call or store. | |

- **Coverage:** Premier League only, current season. Prior seasons appear only as per-player season totals.
- **Update frequency:**
  - Not published.
  - The response headers suggest `bootstrap-static` is cached for about five minutes at the CDN, and live and fixture data aren't cached by the client.
  - `event-status` shows when bonus points are confirmed, which is later than the final whistle.
- **Rate limits:** none published, and the responses carried no rate-limit headers. Treat this as unknown: poll conservatively and back off on errors.
- **Reliability:** no SLA. It is known to be unavailable while the game updates between gameweeks. The terms give no availability commitment (clauses 31-32).

### Terms

These are the 2026/27 Fantasy Premier League Terms & Conditions, read on 2026-12-05 from <https://fantasy.premierleague.com/help/terms>.

| Clause | Effect for FootyCouch |
| --- | --- |
| 28(b) | A player must not "exploit any information or other material obtained through the Game for commercial purposes" unless the provider permits it. A commercial FootyCouch needs a licence. |
| 28(d) | A player must not "use automated systems to access the Game and extract information". Scheduled ingestion is exactly this. The clause binds registered players. Whether it reaches unauthenticated API calls is a legal question, but it shows the Premier League does not grant automated access. |
| 29 | The Premier League owns "any Game data", graphics, trade marks, logos and images, which "must not be used ... without the prior written consent of the Premier League". Club marks need each club's consent. |
| 13, 28(g) | Commercial mini-leagues are forbidden. This matters if FootyCouch ever builds on FPL leagues. |
| 32 | The Premier League may modify or discontinue the game at any time. |

**What follows:**
- No public licence covers FootyCouch's use of FPL data.
- Local, non-commercial experimentation is the lowest-risk use, but it is still not clearly permitted under 28(d) and 29.
- Storing, redistributing or displaying FPL data or images in a public product needs written consent from the Premier League, and from the clubs for club marks.
- The legacy app's public Vercel deployment would not meet this standard. The rebuild should not repeat it.

## Alternatives

| Source | Verified coverage | Player match stats | Cost | Licence / terms | Fit |
| --- | --- | --- | --- | --- | --- |
| [openfootball](https://github.com/openfootball/football.json) (`football.json`, `england`) | Premier League and many other leagues; England from 2000-01; fixtures and results; squad lists in `england` | No | Free | `football.json` is CC0-1.0 ("dedicated to the public domain"). `england` states public domain; its LICENSE file wasn't checked. | Good for fixtures, results and synthetic test data. Not enough for scoring. Updates depend on volunteers (`football.json` regenerates daily at 05:00 UTC). |
| [football-data.org](https://www.football-data.org/coverage) free tier | 12 competitions including the Premier League; fixtures, delayed scores, standings | No (free tier) | Free, 10 calls/min | Only a 2018 terms copy was found (on the registration page). It requires attribution ("Football data provided by the Football-Data.org API"), one application per key, no keys in open-source repos, and no referencing the data after cancellation. It states nothing explicit about commercial use. | Good secondary source for fixtures and results. |
| football-data.org paid | Same competitions or more. "Deep Data" adds line-ups, substitutions, goal scorers, cards and squads. | Partial: no assists, saves or bonus listed | €29/month and up ([pricing](https://www.football-data.org/pricing)) | Same 2018 terms. Commercial rights would need confirming in writing. | Could support a simplified scoring model, but not FPL-equivalent scoring. |
| API-Football | Not verified: its terms and pricing pages returned HTTP 403 | Unknown | Unknown | Unknown | Needs a manual check before it's considered. |
| Licensed commercial providers (for example official Premier League data licensees) | Not researched | Expected | Paid, likely significant | Contract | The likely route to a lawful public launch with FPL-equivalent statistics. Needs separate research and owner budget. [[TODO: need source]] |

## Proposed integration design (no implementation)

1. **Provider-neutral internal model.** FootyCouch owns `Player`, `Club`, `Gameweek`, `Fixture` and `PlayerMatchStats` with internal IDs. Each provider record maps through an `external_ref (provider, provider_id)` table, so changing provider doesn't touch accounts, squads or scoring history.
2. **Score from statistics, not provider points.** Store raw per-match statistics and compute points with FootyCouch's own versioned scoring rules (#3, #9). That removes the dependency on FPL's scoring IP and on `total_points`/`bonus`. Whether to replicate FPL's bonus system (`bps`) is an owner decision.
3. **Snapshot ingestion through an adapter.**
   - A background job (#8) fetches, validates and stores immutable snapshots, then derives internal records.
   - Scoring reads only internal data, so a provider outage delays updates without corrupting standings.
   - The job respects provider caching (for FPL, at most one `bootstrap-static` request per five minutes) and backs off on errors.
   - It never runs on a user request.
4. **Finalisation.** A gameweek's scores are provisional until the provider marks them final (for FPL, `event-status` `bonus_added` and finished fixtures). Corrections after finalisation are recorded as new score versions, never silent edits.
5. **Test fixtures.**
   - Synthetic data: invented players and clubs, generated statistics.
   - openfootball (CC0) results, where real fixtures help.
   - **No recorded FPL responses in the repository.** That would be reproduction under clause 29.
   - Contract tests pin each adapter's expected response shape using synthetic payloads.
6. **Assets.** No club badges, kits or player photos without a licence. Use neutral generated placeholders.

## Risks

| Risk | Likelihood | Impact | Mitigation |
| --- | --- | --- | --- |
| FPL terms prohibit the intended use | Certain without consent | Blocks launch; legal exposure | Get written consent, or switch to a licensed provider before launch; keep the model provider-neutral |
| FPL endpoints change or block clients | Medium | Ingestion breaks | Adapter plus contract tests; snapshots; graceful degradation |
| No free source has scoring-grade statistics | High | Can't score without a paid provider | Decide scoring scope early (#3); budget for a provider |
| Volunteer-maintained data lags | Medium | Late results | Use only as a secondary source |
| Trade mark use (badges, kits) | High if copied from legacy | Legal | Placeholders until licensed |

## Questions for the owner

1. **Local FPL use:** may development fetch live FPL data at all, given clause 28(d)? Or should the MVP run entirely on synthetic and CC0 data until consent is obtained?
2. **Licensing contact:** should we ask the Premier League about licensing now, before the MVP is complete?
3. **Scoring model:** replicate FPL's scoring (including bonus and BPS), or define FootyCouch's own rules from statistics we can license?
4. **Budget:** is a paid data provider acceptable before launch? If so, roughly what ceiling?
5. **Competitions:** Premier League only, or a design that allows other leagues later? This affects provider choice.
6. **Images:** confirm that player photos, club badges and kits are out of scope until licensed.

## Sources

- FPL Terms & Conditions 2026/27: <https://fantasy.premierleague.com/help/terms> (read 2026-12-05)
- FPL API responses: `https://fantasy.premierleague.com/api/{bootstrap-static,fixtures,event/14/live,element-summary/1,event-status}/` (requested 2026-12-05; not stored in this repository)
- football-data.org: <https://www.football-data.org/pricing>, <https://www.football-data.org/coverage>, terms on <https://www.football-data.org/client/register> (read 2026-12-05)
- openfootball: <https://github.com/openfootball/football.json>, <https://github.com/openfootball/england> (read 2026-12-05)
- Legacy FootyCouch: <https://github.com/FerdiHS/footycouch/tree/7b2f2078547f7072e09ef9d301f136ff909c266d>
