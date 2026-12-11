# Changelog: rules/nba

Every change to `RULES.md` or `config.yaml`. A `CONFIRM` value changes only on Eric's explicit message (date recorded). An `UNVALIDATED` value changes only with evidence: source, N, date range, method, CI (RULES §17).

## 0.6.14 · 2026-12-11

- RULES §1 item 7, §3.1, R-4.2, R-9.1, R-14.3; config `platform.data_source` and `platform.automated_access`; CLAUDE.md invariant 8: a supervised read-only capture in Eric's own Chrome may stand in for his screenshot, for the platform board and for the official injury report. Eric 2026-12-11: 「改規則讓你可以代抓」; scope and evidence chosen by Eric the same day: 盤口和傷病報告都可以, 一定要附截圖.
  - Conditions: Eric is logged in himself and asks for each capture; read only, never credentials, bets, stakes or account controls; one capture per request, never scheduled; a screenshot of the page with its clock (or the injury PDF, or screenshots of its pages with the report time) must reach the analysis session, and without it the capture is not used.
  - Why the image is required: the analysis session cannot see Eric's Chrome, and P2 provenance needs something to check the transcription against (R-6.6: board misreads are the main source of large false EVs).
  - Unchanged: nothing in this environment fetches the platform or NBA hosts; no WAF is worked around; screenshots and PDFs stay out of git.
- Consequence for bets: none by itself; it widens where a board or an injury report may come from, under the same checks.

## 0.6.13 · 2026-11-25

- R-14.5: the US close now prices a ticket the way the pass did. Tier A when the close quotes every point the ticket needs; otherwise Tier B (R-6.4), the validated family pinned to the close's main line. Eric 2026-11-25: 「收盤 CLV改用 Tier B 換算」.
  - Why: with Tier A only, the close rarely quotes the platform's line, so most spread and total sides had no `CLV_US`. Of the 58 `clv` rows written 2026-11-23 to 11-25, 36 had no value; every one of those was a spread or total. Recomputed from the snapshots still on disk, 22 of the 36 now have a Tier B value; the other 14 stay N/A, their close main line having fewer than 8 books.
  - Same gates as the pass: the main line needs `anchor.consensus_min_books` books and must lie within `tiers.tier_b_max_gap` of every leg; a comparison that does not move one way (VALIDATION.md §5 L8), or a family that cannot be pinned, leaves CLV N/A. Moneylines stay Tier A.
  - Applies to `track` and `settle` alike. Each new `clv` row (schema `bethero-nba-clv/2`) records `close_tier` A or B. Rows from 0.6.12 without a value are recomputed while their snapshot is on disk; the others stay N/A.
  - Caveat: a Tier B CLV carries the translation's own error (σ_translate, R-12.3), so it is noisier than a Tier A one; the report does not mix them silently, since the tier is in each row.
- Consequence for bets: none; CLV is measured after the bet and changes no gate, threshold or stake.

## 0.6.12 · 2026-11-23

- R-14.3: every US close is now written to the ledger as a `clv` row, so `CLV_US` accumulates across sessions. Eric 2026-11-23: 「長期累積CLV」.
  - Why: raw Odds API snapshots are never committed (D5; their terms forbid redistribution), and a cloud container loses `data/raw` on restart. The 2026-11-23 tracking report found only 5 snapshots on disk and `CLV_US` for 10 of 878 settled sides.
  - What a row holds: `CLV_US`, the priced decision's sequence and hash, and the snapshot's retrieval time, SHA-256 and the game's commence time. These are derived values; no quote is stored.
  - `fetch odds` and `analyze --live` write the rows after each pull; `python -m bethero_nba.track --record-clv` writes any missing ones. `track` reads the rows first and falls back to snapshots on disk.
  - The window and the CLV formula are unchanged (R-14.3, R-14.5). Closes before 2026-11-23 whose snapshots are gone stay N/A; none is imputed.
- Consequence for bets: none; CLV is measured after the bet and decides nothing until the go-live review.

## 0.6.11 · 2026-11-17

- R-16.7 (new): each report lists the day's top `report.top_list_size` = 5 markets by EV (new, CONFIRMED). It shows the better side of each market, with what stopped it, under 各場 EV.
  - Eric 2026-11-17 asked for a daily top 5 from CLV, EV and line, then chose this observation list (「加」).
  - Claude advised against a recommendation list. Over the 20 slates to 11-16, betting the top 5 by EV each day gave 100 sides, 44.5–54.25, return −12.7% (−32% to +6%, date-block bootstrap); 65% of those sides had EV below 0.
  - CLV is known only after the close, so it cannot rank sides before the bet.
- Consequence for bets: none. A row without ★ is not a bet; the list creates and sizes nothing.

## 0.6.10 · 2026-11-09

- R-14.6: new command `python -m bethero_nba.track` for the results part of the weekly review. Eric 2026-11-09 asked for the win rates above EV +1%, 0% and −1%, then 「做成固定指令」.
  - Every priced side counts once: the latest decision for its game, market and side, across passes.
  - Results come from ESPN's box-score finals via sportsdataverse, only for games whose two box scores pass the R-9.3 checks. Appendix B now lists this second use.
  - `CLV_US` comes from the last stored US snapshot inside the R-14.3 close window; without one it is N/A.
  - Intervals: Wilson for the win rate; date-block bootstrap (`bias.bootstrap`) for the mean return and CLV.
  - Reports go to `reports/tracking/`.
- Consequence for bets: none; the report is descriptive and changes no gate or threshold.

## 0.6.9 · 2026-11-05

- R-14.3: `settle` now applies the close window. Before, it took any `--close-odds` snapshot for CLV_US, whatever its time (ERRATA E-014).
  - A snapshot outside `snapshots.close_snapshot_window_min` before tip, or after it, is not the close, so CLV is N/A.
  - Stricter reading, flagged to Eric: tip has two readings, the board's and the Odds API commence time, and the snapshot must fall within the window before both.
  - Found after the 2026-11-03 close pull came 15.6 minutes before the platform tip. The close pull is now timed about 8 minutes before the platform tip; the 2026-11-05 pull fell inside the window under both readings.
- Consequence for bets: none. `settle` has not run on any slate, because no shadow bet has been made.

## 0.6.8 · 2026-11-03

- `us_odds.max_calls_per_day` 2 → 3, now CONFIRMED (Eric 2026-11-03: 「同意」).
  - Why: the three 11:05 (Taipei) games of the 2026-11-02 ET slate were not on his 06:04 screenshot. By the time their screenshot came, the morning close pull had used one of the UTC day's two pulls, so analysing them would have left no pull for that evening's regular pass. Claude put the choice to Eric, since the credits are his.
  - The plan stays two pulls a day (the screenshot pass and the close pull). A third is the exception: 482 credits were left on 2026-11-03 against about 336 for two pulls a day to month end. `us_odds.min_remaining_reserve` still applies.
- Consequence for bets: none by itself; it only lets a third US snapshot be taken on a day that needs one.

## 0.6.7 · 2026-10-28

- VALIDATION.md §5 tested a second fix for large spreads after §4's failed (0.6.6). Eric 2026-10-28: 「好，去改善大讓分的換算」. The criteria were pre-declared and committed (654a917) before anything was computed. The games are R8's: 336 holdout spreads with laid lines of 12+ points.
  - The family: pooled shifted empirical. As the shifted family, but each game, not each bucket, carries the kernel weight, so one- or two-game buckets no longer decide the mixture.
  - **T5 passed.** Its translation is within tolerance at every offset: largest |a(o)| 0.0256 against 0.0528 to 0.0534.
  - **T4 failed.** At 116 of 405 line and p_ref combinations it cannot be anchored, or anchors without moving one way (home lines −20 to −13.5 and +10.5 to +18.5).
  - As declared, `distribution.comparison_fallback` stays none; only its source changes. This was the second family tried on the same games.
- R-6.4, stricter (§5 L8, declared before the run, whatever it gave): a comparison family that anchors without moving one way across its search window counts as not anchored, so with no fallback the leg gets `NB-TIER-C`. Why: there the anchored comparison is erratic, and σ_translate's model term rests on it (ERRATA E-012).
- R-6.4: the fair line comes from the selected family even when the comparison cannot be anchored (R-5.6). Before, it fell back to `L_ref` (ERRATA E-013).
- Reports give an L8 stop its own reason, 「換算失敗：比較分布在這條線不單調」. A family that cannot be anchored keeps 「換算失敗：分布對不上美盤機率」.
- `validate` now also writes R9; R1–R8 are unchanged.
- Consequence for bets: none so far. Replaying the last pass of each of the five slates (264 decisions, stored US snapshots):
  - Three handicaps move from Tier B to `NB-TIER-C`: SAS@DAL +15.5 (10-24 slate), CHI@BOS −14.5 (10-26) and BKN@BOS −12.5 (10-27). All were non-bets; the best EV was +0.7%.
  - SAC@SAS (10-27) and SAS@UTA (10-28) record the normal family's fair line, 18.68 and 13.5 (was `L_ref`, 18.5 and 13.5). Both stay `NB-TIER-C`, and no other decision changes.
  - Ahead, at the consensus probabilities of a main line (0.47 to 0.53), L8 stops Tier B at home lines of 12.5 to 17.5 points: 202 of 2,441 holdout spreads games (8.3%) closed at such a line. Another 82 (3.4%) were at lines where the comparison could not be anchored at all, which already stopped them. The largest wrong-way move is 0.4 pp. Totals: 9 games (0.4%), all at 251.5 to 253.

## 0.6.6 · 2026-10-28

- VALIDATION.md §4 tested a fix for large spreads. Eric 2026-10-28: 「好，去改善大讓分的換算」. The criteria were pre-declared and committed (02b7c4c) before anything was computed.
  - **T1 passed.** Anchored at laid lines of 12+ points, the selected normal family translates within tolerance: max |a(o)| 0.0184 against 0.0535, holdout N = 336.
  - **T2 failed.** The shifted empirical family rises somewhere at 150 of 405 line and p_ref combinations.
  - **T3 failed.** a(−1.5) = −0.0531 against a tolerance of 0.0529.
  - As declared, nothing changes. New `distribution.comparison_fallback` = none (RULE), and spreads where the empirical family cannot be anchored still stop at `NB-TIER-C`.
- R-6.4 names the new key. `validate` now also writes R8, and R1–R7 are unchanged.
- ERRATA E-012: the empirical family's docstring claimed the mixture stays centred, and the anchoring docstring claimed the cover moves one way. Neither holds where history is sparse.
- Consequence for bets: none. No market changes status, and the three earlier large-spread markets priced at Tier B were non-bets for other reasons.

## 0.6.5 · 2026-10-28

- Provenance only; no rule or value changed.
  - Appendix A: the referee posting time now cites the page's own statement, "Referee assignments are posted at approximately 9:00am ET each game day", seen on Eric's screenshot of the 2026-10-27 page. The 10:00 ET time rule (0.6.4) keeps an hour of margin.
  - Appendix B: official.nba.com still refuses this environment (Akamai 403 "Access Denied", one request on 2026-10-28, after Eric asked whether Claude could read the page). Nothing works around it.
  - The first commit of this version (`19f740e`) left `config.yaml` unparseable; fixed in the next commit (ERRATA E-011).

## 0.6.4 · 2026-10-27

- R-4.5(b): referee assignments count as posted from `snapshots.referee_assignments_posted_by_et` = "10:00" ET on the game date (new, CONFIRMED). Eric 2026-10-27 chose 「B 改用時間規則 (建議)」 over keeping the daily screenshot.
  - Why: he asked whether Claude could fetch the assignments. No compliant automatic source exists:
    - official.nba.com refuses this environment, and nothing fetches NBA hosts;
    - the sportsdataverse officials file lists completed games only (52 games; none of that day's 4 at 14:17 ET).

    The NBA posts assignments about 9:00 a.m. ET (Appendix A).
  - The daily referee screenshot is no longer needed. One that shows an earlier posting still counts (`--referees-posted-at`); a later one never delays it. The pass records `referees_posted_at` and `referees_evidence` (`time_rule` or `screenshot`).
  - Risk Eric accepted: if the NBA posts late, a pass after 10:00 ET counts the assignments as posted before they are.
- Consequence for bets: past passes are not re-run, and their ledger rows keep the screenshot times.
  - For evening games, the game-day injury report (1 p.m. local) comes later than 10:00 ET, so the rule rarely decides anything.
  - For afternoon tips, a pass before 10:00 ET is now PRELIMINARY even when assignments were up at 9:00, unless a screenshot shows them.

## 0.6.3 · 2026-10-27

- R-9.3: listed players' minutes now come automatically from ESPN's box scores as sportsdataverse publishes them (`injuries.minutes_source`, RULE, value changed). Eric 2026-10-27 asked 「沒有其他的方法查上場時間嗎?」.
  - Evidence (Appendix B):
    - CC BY 4.0, no key, refreshed daily in season.
    - Checked 2026-10-27: all 52 final games present; in all 104 team box scores the points equal the team's score and the minutes fill the game.
    - All 18 players listed Questionable or Doubtful on the 10-24 and 10-26 reports (two-way assignments aside) matched one ESPN player.
  - `analyze --live` downloads the two season files when a listed player needs minutes; `--box-scores` re-uses stored ones; `python -m bethero_nba.boxscores` checks them.
  - A player's minutes are supplied only if his name matches one player of his team and every game his team played before the slate is final and passes both checks. New `injuries.box_score_check` (FACT, game length; Appendix A) and `injuries.box_score_minutes_tolerance_per_player` = 0.5 (RULE, ESPN gives whole minutes).
  - Stricter: a game with 0 minutes is not a game played.
- Eric's screenshot transcription stays as the fallback and wins for the players it names. It may not come from a Sports Reference site, whose terms forbid using its data with AI (ERRATA E-009).
- R-16.6: blockers show what their minutes showed (games played, or average). The screenshot request appears only when no blocker's minutes are known; otherwise the line says they are key until their status changes. Every report that uses the box scores ends with the CC BY credit.
- Appendix B: the API-Sports game with 266 minutes went to overtime; the earlier text called it a 240-minute game (ERRATA E-010).
- Consequence for bets: none yet. No team has played 10 games, so every listed player stays key. By the ESPN schedule, teams play their 10th game between 11-06 and 11-11; clearances can start the day after.

## 0.6.2 · 2026-10-27

- R-9.3: listed players' minutes now come from Eric's game-log screenshots.
  - New `injuries.minutes_source`, RULE. The screenshot is transcribed to `data/minutes/<slate>.json` and read by `analyze --minutes`. The pass records the file's SHA-256, and the report names each cleared player with his average.
  - Why: Eric 2026-10-27 asked for a free minutes source whose terms allow it, to clear bench players (「要放行替補，需要一個免費、而且使用條款允許的上場時間來源」), and opened the domains for API-Sports, which Claude had recommended. Probed before use, it cannot serve (Appendix B, ERRATA E-008):
    - its free plan gives only a three-day window of games;
    - 5 of the 10 team box scores it gave for 2026-10-26 UTC left out players.
  - New `injuries.minutes_screenshot_from_et` = "06:00", RULE. A transcription counts only if the screenshot was taken on the slate's ET date from then on, and before the pass. Stricter: the previous night's games must be in the log.
- R-9.3, stricter (flagged to Eric): the average is over his last 10 games played this season. Fewer than 10 games is not that average, so such a player counts as key. Before, a shorter list was averaged as given.
- R-16.6 (new): under 什麼會改變建議, one line per game whose markets pass every per-market gate and are held only by listed key players, with what to send to clear them.
- Consequence for bets so far: none. Across the passes for the 2026-10-23, 10-24 and 10-26 slates, 48 ledger decisions stopped at `NB-STATUS`.
  - The best EV among them was +0.8% (worst de-vig method), against `gates.min_ev` 4%.
  - 46 also failed `NB-EV` and 2 were `NB-TIER-C`, so the injury gate alone held none of them.

## 0.6.1 · 2026-10-27

- R-16.5: every report has a 各場 EV section (Eric 2026-10-27: 「以後每天都列出各場ev」). One row per game gives:
  - the EV of both sides of each market (worst de-vig method, %), with the better side's noise;
  - ★ for a qualifying shadow bet;
  - a short tag for any stop other than EV;
  - the US main lines.

  It is informational only; no gate changed. The §16 template shows it.

## 0.6.0 · 2026-10-25

- New notation `platform.notation.pickem_zero`, CONFIRMED (Eric 2026-10-25: 「0是平手盤，誰贏誰贏」). A handicap of `0` is a pick'em: no handicap, the winner wins. Overtime decides every game, so it never pushes. A bare N of 1 or more stays UNCONFIRMED (`NB-FORMAT`).
- New `injuries.waived_slates` = ["2026-10-24"], CONFIRMED (Eric 2026-10-25: 「今天放行所有傷病」).
  - For that slate, the injury blocks are logged but do not block: the report-age `NB-STALE` (R-9.2) and listed key players `NB-STATUS` (R-9.4).
  - Decisions record `waivers: [injury]`. Their shadow bets are reported but excluded from go-live readiness (stricter, flagged to Eric).
  - The FINAL-eligibility of R-4.5 (game-day report published, referees posted) still applies.

## 0.5.5 · 2026-10-23

- `snapshots.require_referee_assignments` stays true; its label changes from RULE to CONFIRMED.
  - Eric 2026-10-23 chose 「A 每天傳截圖」: he sends a screenshot of the referee-assignments page every day.
  - The other option, assuming assignments are posted after 10 a.m. ET, was declined.
  - official.nba.com refuses this environment, so the screenshot is the only evidence.

## 0.5.4 · 2026-10-23

- New `injuries.nonblocking_reasons` = ["G League - Two-Way"], CONFIRMED (Eric 2026-10-23: 「B不擋」). A Questionable or Doubtful listing with that reason no longer blocks its game (R-9.4).
  - In the 2026-10-23 07:15 AM ET report, this alone had blocked 2 of 12 games (ATL@CHA, NYK@BOS).
  - The cost: a two-way player who is really in the rotation is no longer caught.

## 0.5.3 · 2026-10-23

- R-9.1: the official injury report now enters as the PDF Eric saves in his browser.
  - `injuries.read_pdf` cuts rows at the table's rules, carries game and team down, and joins wrapped and page-split reasons. It reads NOT YET SUBMITTED rows and refuses any layout it has not seen.
  - Built and checked on the real 2026-10-23 07:15 AM ET report: 85 player rows and 16 not-submitted rows, all as printed.
  - `analyze --injury-pdf --referees-posted-at` uses it, and the pass records the PDF's SHA-256. `python -m bethero_nba.injuries <pdf>` prints what the gates see.
- R-4.5: how one report shows a team's game-day status (all three conditions must hold):
  - it is published at or after 1 p.m. on the game date, both in the game city and in the team's own city;
  - the team is not marked NOT YET SUBMITTED;
  - a team absent from its game's block filed with nothing to report.
- `teams.py`: "LA Clippers", the NBA's own spelling, is an alias of LAC.
- Dependency: `pdfplumber` (MIT).

## 0.5.2 · 2026-10-23

- Eric 2026-10-23: 「1.嚴格版 2.模型先關」.
  - New section `golive`, all CONFIRMED: `min_bets` 30, `min_slate_days` 20, `ci` 0.95 (mean `CLV_US` > 0 with the CI entirely above 0), `require_prospective` true. These are readiness only; R-12.7 still needs his go-live message. `settle` prints readiness on every run (`clv.golive_check`).
  - `model.status` `"OFF"`: RULE → CONFIRMED.
- R-9.3: a player listed Questionable or Doubtful whose recent minutes are not supplied counts as key. Before, a transcription without minutes blocked every game, even games with no such player. Now the official report alone settles games where neither team lists one, and minutes are needed only to clear a bench player. No game that a listed key player blocks can pass.
- VALIDATION.md §3 records the accepted conditions. README explains where the official report is and what to send.

## 0.5.1 · 2026-10-23

- `model.status` stays `"OFF"`; its label changes from `CONFIRM` to `RULE`. `CONFIRM` means "the value shown is the stricter default", and OFF is not the stricter value: a model that is on can only block more bets. The source now says that turning it on needs in-season results and a run-time fit in `analyze` first (ERRATA E-006).
- R-8.5 defines "built" as that run-time fit. README and VALIDATION.md §1 say the same.

## 0.5.0 · 2026-10-23

Phase 3 validation. The criteria were committed before any data was loaded (VALIDATION.md §0, `b529ba6`), and the addendum before any statistic was computed (§0.7, `68696d8`). Every value below follows from those rules, with its evidence in VALIDATION.md. Lines come from a dataset that does not state their timing (D1).

- `distribution.status` UNAVAILABLE → VALIDATED, with a new key `distribution.validated_markets` = [spreads, totals] (VALIDATED). Both markets pass V3 at every offset up to their gap and V4 (R3: holdout 2023-24 and 2024-25, N = 2,441 / 2,438; residual SD 13.55 / 17.54).
- `distribution.train_seasons` = 2014-15 to 2022-23 without 2020-21 (N = 9,400) and `distribution.holdout_seasons` = 2023-24, 2024-25 (S1, R2). Status RULE.
- `distribution.smoothing_bandwidth` null → spread 2.0, total 3.0 (V1, leave one season out).
- `distribution.selected_method` null → normal for both (V2: holdout log loss 0.75262 vs 0.75512 empirical for spreads, 0.73466 vs 0.75169 for totals).
- `tiers.tier_b_max_gap` UNVALIDATED → VALIDATED, value unchanged at spread 1.5 and total 2.0 (Gap rule). VALIDATION.md §0.3 replaced the Phase 1 plan, which was to use the de-vig method spread, with a binomial calibration test.
- `anchor.devig_display_method` UNVALIDATED → VALIDATED, value unchanged at shin (DV1: lowest holdout log loss, N = 2,441). The three methods differ by less than one standard error; gating stays worst-case.
- `model.prior_shrinkage_k_games` null → 5 (M1, the edge of the declared grid).
- `model.model_veto_pts` {3.0, 6.0} → {5.4, 7.0} and `model.model_downgrade_pts` {1.5, 3.0} → {3.5, 4.5} (M3: 80th and 60th percentiles of |model − closing| on holdout, N = 2,371, rounded down). These are looser than the placeholders. `model.status` stays OFF, now `CONFIRM`: Eric decides.
- RULES:
  - R-6.4: Tier B only for validated markets, from matching `data/dist/` files, failing closed when a family cannot anchor.
  - R-7.2, R-7.4: the dataset in use, and the validation criteria.
  - R-8.3: k was chosen with a zero prior.
  - R-8.6: the deadline split is not evaluated.
  - Appendix B: us+us2 counts, NBA hosts behind Akamai, the SBR archive gone, the dataset in use.
- Code:
  - `history.py`, the source adapter, pinned by SHA-256.
  - `validate.py`, rewritten to the criteria (ERRATA E-004).
  - `data/dist/*.json`, aggregate family counts.
  - `analyze`: loads Tier B and refuses family files that disagree with the config.
  - The report lists which codes blocked the slate.

## 0.4.0 · 2026-10-23

- `anchor.regions` [us] → [us, us2], CONFIRMED (Eric 2026-10-23: 「確認，加開 us2」). A pull now costs 6 credits and returns 14–15 books per game.
- `us_odds.monthly_credit_budget` 500: CONFIRM → FACT (response headers 2026-10-21: used 84 + remaining 416).
- `us_odds.max_calls_per_day` 4 → 2 (UNVALIDATED, stricter): 2 pulls × 6 credits × 30 days = 360 of 500.
- `anchor.consensus_min_books` stays 8 (Eric chose us2 over a lower bar); rationale updated.
- Code: spread line keys no longer split a pick'em into `-0.0` and `0.0`.

## 0.3.0 · 2026-10-21

Phase 1 approved by Eric (「確認，開始 Phase 2」). Clarifications found while implementing Phase 2; no threshold value changed.

- R-4.7: raw Odds API responses stay out of git (`data/raw/` ignored). The Odds API's terms forbid redistributing its data as dumps and the repository is public; the ledger keeps hash, time and redacted URL.
- R-5.3: the worst case is the method giving the ticket its lowest EV (identical to the lowest probability for one-leg tickets).
- R-5.6: while the distribution is unvalidated, the fair line is approximated by `L_ref` (`fair_source = l_ref`); it can only block or label.
- R-9.1: the injury report enters as a JSON transcription until it can be fetched and its PDF layout has been tested on a real copy.
- §10: `TRAVEL_TZ` logs no distance until a sourced arena table exists; `CUP_GROUP` is date-based (assumed for 2026); `CUP_KNOCKOUT` needs an explicit knockout list.
- R-16.2: the worst acceptable line is searched in tail steps of 5 (0.025 points), 獨贏 prices in steps of 0.01.
- §16 and §18: the worst acceptable line in the worked example is 讓 5-30, not 讓 5平 (ERRATA E-003).
- Appendix B: observed book counts for region `us` (9 books; the most-quoted line 3–9) and the 30 team names checked against the API. Appendix D: ported modules with source commits.
- config: `anchor.regions` and `anchor.consensus_min_books` rationales record the book-count observation; the values stay until Eric decides.

## 0.2.0 · 2026-10-21

- Tail lines `N+XX` and `N-XX` confirmed. Eric corrected his earlier 「沒有部份輸贏」 the same day: 「會有部分輸贏的狀況，規則跟A一樣」, i.e. WAS `5+50` at 0.95 with WAS winning by exactly 5 pays +47.5 per 100 on WAS and −50 per 100 on MIL. `cfg:platform.notation.tail_line` moves from `UNCONFIRMED` to `CONFIRMED`; tail lines are priced as two legs (RULES §3.2) and enter the bias monitor at their effective line.
- R-12.2 and R-12.5 spell out partial outcomes; the report template's no-bet example now shows a tail line stopped at `NB-TIER-C`.

## 0.1.0 · 2026-10-21

Initial Phase 1 draft (Claude), awaiting Eric's approval.

- Platform facts from Eric's answers of 2026-10-21 and his screenshot of two games (ORL–ATL, WAS–MIL): same platform as MLB/NPB, Hong Kong odds, overtime counts, no postponements, bankroll 100,000 separate from baseball, platform has no bet limit, screenshots are the only platform source, free data only.
- `X.5` and `N平` notation confirmed. `N±XX` tail lines left `UNCONFIRMED` (→ `NB-SETTLEMENT`) because the same-platform NPB rule (partial settlement at exactly N) conflicts with Eric's 「沒有部份輸贏」.
- Policy values mirror the NPB profile and are marked `CONFIRM`: `kelly_fraction` 0.25, `min_ev` 0.04, `min_divergence_pp` 3.0, `max_bet_pct` 0.01, `daily_cap_pct` 0.05. The 1% and 5% caps are kept although Eric wrote 「無上限」, read as the platform's limit (stricter reading, flagged).
- Data-dependent thresholds proposed as `UNVALIDATED` with rationales.
- Season facts re-checked through web-search summaries (RULES Appendix A).
- `pilot.py` does not exist; its role is defined as R-4.7, with a repository-URL User-Agent instead of an email.
