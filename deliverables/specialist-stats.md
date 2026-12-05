# NHL pre-odds statistics handoff — 5 December 2026

**Scope.** This is Stage 1 statistical research only. It estimates forecast probabilities before observing prices; it does not select a wager, claim a market is currently available, or assess value. All times below are UTC.

## Evidence, model, and boundaries

### Sourced facts

The NHL public [schedule snapshot](https://api-web.nhle.com/v1/schedule/2026-12-05) and the seven linked game-center records were retrieved while each listed game was `FUT`. The schedule gives game IDs, teams, and UTC starts: [0467](https://api-web.nhle.com/v1/gamecenter/2026020467/landing), [0468](https://api-web.nhle.com/v1/gamecenter/2026020468/landing), [0469](https://api-web.nhle.com/v1/gamecenter/2026020469/landing), [0470](https://api-web.nhle.com/v1/gamecenter/2026020470/landing), [0471](https://api-web.nhle.com/v1/gamecenter/2026020471/landing), [0472](https://api-web.nhle.com/v1/gamecenter/2026020472/landing), and [0473](https://api-web.nhle.com/v1/gamecenter/2026020473/landing). The game-center responses contain no starter, line-up, or injury field at this pregame point.

The [NHL standings snapshot](https://api-web.nhle.com/v1/standings/now) reported `standingsDateTimeUtc` `2026-12-05T18:41:15Z`; records, goals for/against, and last-ten records cited below are from that response. Each club’s final games and dates are from its official NHL season schedule endpoint (linked with the club abbreviation in each event). These are factual observations, not forecasts.

### Inference model

This analyst model uses the standings snapshot’s league mean of **3.17 goals per team-game**. For each club’s season GF/game and GA/game, it adds ten league-average pseudo-games before combining the attacking club’s shrunken GF rate with the opponent’s shrunken GA rate (geometric mean); it then applies a 5% home/away scoring adjustment. A one-calendar-day rest advantage changes the rested club’s scoring mean by +1% and the other club’s by -1%; equal-rest matchups receive no rest change. A Poisson score model turns those expected goals into moneyline, game-total, and team-total probabilities; for a moneyline it allocates a tied regulation score 50/50 because no starting-goalie or overtime-strength input was observed.

This is an inference, not an NHL statistic. It uses season performance and opponent defence directly; last-ten form is an uncertainty adjustment (it prevents a tighter interval when it diverges from the season baseline), and final-game dates supply the rest adjustment. It shrinks the 26–31 game samples toward the league mean and applies no player, confirmed-lineup, travel, head-to-head, or weather adjustment: the supplied official pregame records do not establish those inputs. NHL games are arena events, but no venue-specific weather or ice-condition fact was observed, so weather is **not modelled**.

The supplied settled-history calibration record is not evidence about these games. Its small, selected samples do not justify a mechanical upward adjustment, so it is reflected only in deliberately wide probability intervals rather than changing the central estimates.

### Price and settlement boundary

The nominal 2.5, 3.5, and 5.5 thresholds below describe common NHL market types for comparison; their current availability is **not observed**. For every outcome: decimal odds = **not observed**; book = **not observed**; quote URL = **not observed**; implied probability = **not applicable**; EV = **no EV/BET**. Exact total/team-total treatment of overtime and shootouts, and any moneyline settlement rule, must be verified at the specific book before a later stage calculates EV. No push or Asian/quarter-line market is used here.

### Strength order (forecast strength, not value)

| Rank | Event | Primary forecast p | Overall risk | Why it is not a bet |
|---:|---|---:|---|---|
| 1 | 7 PHI–MIN | 0.75 | Moderate | Price, starter, line-up, and settlement inputs are unobserved. |
| 2 | 6 WPG–VGK | 0.67 | Moderate | Price and roster inputs are unobserved. |
| 3 | 5 TOR–CAR | 0.67 | Moderate | Price and roster inputs are unobserved. |
| 4 | 3 TBL–OTT | 0.64 | Moderate | Nominal team-total line and roster inputs are unobserved. |
| 5 | 1 NJD–PIT | 0.64 | Moderate | Total-line availability and roster inputs are unobserved. |
| 6 | 4 COL–NYR | 0.63 | High | The scoring projection is close and goalie information is unobserved. |
| 7 | 2 WSH–CGY | 0.61 | High | The projected matchup is near-even and roster information is unobserved. |

## 1. New Jersey Devils vs Pittsburgh Penguins

**Fact — start:** 2026-12-05T20:00Z, game 2026020467 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020467/landing)). New Jersey was 21-8-0, 111–84 goals, 8-2-0 in its last ten; Pittsburgh was 10-16-2, 85–99, 4-6-0 ([standings](https://api-web.nhle.com/v1/standings/now)). Both clubs last played 3 December, NJD winning 5–1 at Ottawa and PIT winning 3–2 at St. Louis ([NJD schedule](https://api-web.nhle.com/v1/club-schedule-season/NJD/20262027), [PIT schedule](https://api-web.nhle.com/v1/club-schedule-season/PIT/20262027)).

**Inference — model means:** NJD 3.37, PIT 3.17 goals (6.54 total). Both have the same two clear calendar days since their last game; no rest edge is applied.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Game total over 5.5 | 0.64 (0.54–0.73) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |
| Alternative | Devils team total over 2.5 | 0.65 (0.55–0.74) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |

Key evidence: New Jersey’s 3.83 GF/game meets Pittsburgh’s 3.54 GA/game, while both clubs’ last-ten samples are above a five-goal combined pace. Limitation: the public pregame record does not identify either starter or confirm that either nominal total is available, so this is a forecast only.

**Event verdict: NO BET (unpriced).**

## 2. Washington Capitals vs Calgary Flames

**Fact — start:** 2026-12-05T20:30Z, game 2026020468 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020468/landing)). Washington was 13-13-0, 90–94, 3-7-0 last ten; Calgary was 12-16-2, 73–100, 3-6-1 ([standings](https://api-web.nhle.com/v1/standings/now)). Both last played 3 December, Washington losing 4–2 at Edmonton and Calgary losing 4–0 to Buffalo ([WSH schedule](https://api-web.nhle.com/v1/club-schedule-season/WSH/20262027), [CGY schedule](https://api-web.nhle.com/v1/club-schedule-season/CGY/20262027)).

**Inference — model means:** WSH 3.17, CGY 3.17 goals (6.34 total). Both have the same rest interval; Calgary’s home venue adjustment is already in the model, but it does not break the central estimate.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Capitals team total over 2.5 | 0.61 (0.50–0.70) | not observed / not observed / not observed | n/a / no EV/BET | LOW; High |
| Alternative | Game total over 5.5 | 0.61 (0.50–0.70) | not observed / not observed / not observed | n/a / no EV/BET | LOW; High |

Key evidence: Washington’s 3.46 GF/game is paired with Calgary’s 3.33 GA/game, despite both teams bringing weak recent records. Limitation: equal projected means and missing goalie/line-up information make this the least stable forecast in the set.

**Event verdict: NO BET (unpriced).**

## 3. Tampa Bay Lightning vs Ottawa Senators

**Fact — start:** 2026-12-06T00:00Z, game 2026020469 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020469/landing)). Tampa Bay was 17-8-2, 91–79, 6-4-0 last ten; Ottawa was 18-9-3, 96–88, 6-3-1 ([standings](https://api-web.nhle.com/v1/standings/now)). Tampa’s final game was a 2–1 win at Montréal on 2 December; Ottawa lost 5–1 to New Jersey on 3 December ([TBL schedule](https://api-web.nhle.com/v1/club-schedule-season/TBL/20262027), [OTT schedule](https://api-web.nhle.com/v1/club-schedule-season/OTT/20262027)).

**Inference — model means:** TBL 3.02, OTT 3.21 goals (6.23 total). Tampa has one extra calendar day since its last game, producing the model’s documented +1%/−1% rest adjustment without changing the forecast ordering.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Lightning team total under 3.5 | 0.64 (0.54–0.73) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |
| Alternative | Game total over 5.5 | 0.59 (0.49–0.69) | not observed / not observed / not observed | n/a / no EV/BET | LOW; Moderate |

Key evidence: Tampa’s shrunken scoring mean is below three while Ottawa’s 3.20 GF/game and Tampa’s 2.93 GA/game keep the combined projection above 5.5. Limitation: the implied tension between the two market types depends on exact book settlement and starters, neither of which was observed.

**Event verdict: NO BET (unpriced).**

## 4. Colorado Avalanche vs New York Rangers

**Fact — start:** 2026-12-06T00:00Z, game 2026020470 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020470/landing)). Colorado was 18-7-3, 116–77, 8-1-1 last ten; the Rangers were 15-12-1, 82–78, 5-5-0 ([standings](https://api-web.nhle.com/v1/standings/now)). Colorado won 4–0 at Detroit and New York won 10–3 over San Jose on 3 December ([COL schedule](https://api-web.nhle.com/v1/club-schedule-season/COL/20262027), [NYR schedule](https://api-web.nhle.com/v1/club-schedule-season/NYR/20262027)).

**Inference — model means:** COL 3.18, NYR 3.07 goals (6.25 total). Equal rest is applied; Colorado’s much stronger season and form are partly counterbalanced by the Rangers’ 11-4-0 home record, which is an observed descriptive fact rather than a separate fitted input.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Rangers team total under 3.5 | 0.63 (0.52–0.72) | not observed / not observed / not observed | n/a / no EV/BET | LOW; High |
| Alternative | Game total over 5.5 | 0.59 (0.48–0.68) | not observed / not observed / not observed | n/a / no EV/BET | LOW; High |

Key evidence: Colorado’s 4.14 GF/game and 2.75 GA/game are elite in this sample, while the Rangers have scored 2.93 GF/game. Limitation: recent 10–3 and 4–0 results are single-game extremes and the unknown goaltenders materially widen both totals forecasts.

**Event verdict: NO BET (unpriced).**

## 5. Toronto Maple Leafs vs Carolina Hurricanes

**Fact — start:** 2026-12-06T00:00Z, game 2026020471 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020471/landing)). Toronto was 11-15-4, 91–100, 3-5-2 last ten; Carolina was 21-4-3, 113–61, 8-1-1 ([standings](https://api-web.nhle.com/v1/standings/now)). Toronto lost 2–1 to Florida and Carolina won 3–2 over Columbus on 3 December ([TOR schedule](https://api-web.nhle.com/v1/club-schedule-season/TOR/20262027), [CAR schedule](https://api-web.nhle.com/v1/club-schedule-season/CAR/20262027)).

**Inference — model means:** TOR 2.60, CAR 3.72 goals (6.32 total). Rest is equal; Carolina’s home scoring adjustment is modest compared with its strong season GF and GA profile.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Hurricanes moneyline | 0.67 (0.58–0.75) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |
| Alternative | Maple Leafs team total under 3.5 | 0.74 (0.65–0.82) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |

Key evidence: Carolina’s 4.04 GF/game and 2.18 GA/game contrast sharply with Toronto’s 3.33 GA/game and 3-5-2 recent record. Limitation: the moneyline estimate treats tied regulation results symmetrically and cannot account for the actual starting goalies.

**Event verdict: NO BET (unpriced).**

## 6. Winnipeg Jets vs Vegas Golden Knights

**Fact — start:** 2026-12-06T00:00Z, game 2026020472 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020472/landing)). Winnipeg was 14-11-5, 94–98, 5-3-2 last ten; Vegas was 17-7-6, 106–89, 4-2-4 ([standings](https://api-web.nhle.com/v1/standings/now)). Winnipeg lost 6–5 in a shootout at Utah on 2 December and Vegas beat Utah 6–1 on 3 December ([WPG schedule](https://api-web.nhle.com/v1/club-schedule-season/WPG/20262027), [VGK schedule](https://api-web.nhle.com/v1/club-schedule-season/VGK/20262027)).

**Inference — model means:** WPG 2.96, VGK 3.47 goals (6.43 total). Winnipeg has an extra calendar day since its final game, producing the model’s documented +1%/−1% rest adjustment because rest alone is weak evidence.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Golden Knights team total over 2.5 | 0.67 (0.57–0.76) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |
| Alternative | Game total over 5.5 | 0.62 (0.52–0.71) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |

Key evidence: Vegas has 3.53 GF/game and Winnipeg has conceded 3.27 GA/game, producing the second-highest home scoring mean in this slate. Limitation: Winnipeg’s extra rest and the unobserved starters mean the observed season aggregates may not describe the actual game roster.

**Event verdict: NO BET (unpriced).**

## 7. Philadelphia Flyers vs Minnesota Wild

**Fact — start:** 2026-12-06T01:00Z, game 2026020473 ([NHL game record](https://api-web.nhle.com/v1/gamecenter/2026020473/landing)). Philadelphia was 10-15-6, 80–105, 5-5-0 last ten; Minnesota was 20-5-6, 113–76, 6-2-2 ([standings](https://api-web.nhle.com/v1/standings/now)). Philadelphia lost 3–2 to the Islanders and Minnesota won 5–3 at Los Angeles on 3 December ([PHI schedule](https://api-web.nhle.com/v1/club-schedule-season/PHI/20262027), [MIN schedule](https://api-web.nhle.com/v1/club-schedule-season/MIN/20262027)).

**Inference — model means:** PHI 2.54, MIN 3.60 goals (6.14 total). Rest is equal; Minnesota’s home adjustment compounds a large season scoring and defensive differential, with shrinkage preventing the raw gap from being used at face value.

| Role | Forecast, conditional on that exact market being offered | p (model interval) | Odds / book / quote | Implied / EV | Confidence; risk |
|---|---|---:|---|---|---|
| Primary | Flyers team total under 3.5 | 0.75 (0.65–0.83) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |
| Alternative | Wild moneyline | 0.66 (0.57–0.74) | not observed / not observed / not observed | n/a / no EV/BET | MODERATE; Moderate |

Key evidence: Philadelphia’s 2.58 GF/game meets Minnesota’s 2.45 GA/game, while Minnesota owns a 113–76 season goal differential. Limitation: team-total certainty is sensitive to Philadelphia’s actual line-up and Minnesota’s starter, neither of which is present in the official pregame feed.

**Event verdict: NO BET (unpriced).**

## Cross-event warnings

The totals and team totals within a game are correlated, and a team’s moneyline and its opponent’s team-total under are usually correlated; they should not be treated as independent legs. Across the slate, common unobserved goaltending and late lineup news create shared model risk, so no parlay is proposed and forecasts from different books must never be combined as an executable price.

## Unanswered questions for a downstream stage

1. Which licensed book and jurisdiction will be used, and are the exact markets/lines live there?
2. What are the posted decimal odds, quote URLs, timestamps, and full settlement rules for every candidate?
3. Who are the confirmed starters, scratches, and injury-related availability changes close to puck drop?

## Agent

**Role:** statistics specialist. **Model:** shrunken season GF/GA Poisson scoring model with a modest venue adjustment and wide uncertainty intervals, documented above. **Work performed:** one analyst gathered the cited official NHL public data and calculated the displayed forecasts; no swarm or unrun agent is claimed. **Gaps:** no odds, bookmaker quote, settlement rule, confirmed line-up, starter, injury feed, player-level usage, travel, or venue-condition observation; therefore the report supplies no EV, tier, or bet.
