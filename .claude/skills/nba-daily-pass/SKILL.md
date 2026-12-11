---
name: nba-daily-pass
description: Run one NBA slate end to end. Use when Eric sends a platform screenshot, an official injury report PDF or a referee-assignments screenshot, or asks to analyze, close or settle a slate. Covers transcribing the board, committing it before tip, the analysis pass, the close pull and settlement.
---

# NBA daily pass

Follow `CLAUDE.md` invariants throughout. The mode is shadow: every stake is a 影子注額 and is never presented as a bet to place.

## 1. Transcribe the board

Eric's screenshot is the platform source, or a supervised capture in his Chrome that arrives with a screenshot of the page and its clock (RULES §1 item 7, R-4.2). A capture that arrives as text only is not used: ask for the image.

- **Slate.** `slate_et` is the US Eastern date of the games. Tips on the board are Taipei times: subtract 12 hours until 2026-11-01, and 13 hours from 2026-11-02 to 2027-03-13.
- **`platform_ts`.**
  - If the phone clock is visible, use it, with `ts_source: screenshot_clock`.
  - Otherwise use the time the image arrived, with `received`.
  - If neither is known, use `unknown` and `null`; every market then becomes `NB-STALE`.
- **Each game.**
  - Map Chinese names to tricodes with `src/bethero_nba/teams.py`; `[主]` is home.
  - `handicap.row` is the team whose row shows the number.
  - Copy notation exactly as shown (`2.5`, `5平`, `5+50`, `大238.5`), and write prices as shown, in Hong Kong odds. `-` means not offered.
- **Anything not read with certainty goes into `unresolved`** (e.g. `"handicap.text"`). Never guess a digit and never flip a row to match the US market (R-6.6).
- **Save the file.** Write it to `data/boards/<slate_et>/<platform_ts as YYYYMMDDTHHMMSS+0800>.json` in the README format. Show Eric the 抄盤核對 lines from the report so he can catch misreads.
- **Commit and push the board before the first tip it covers** (R-14.2).

## 2. Injury report and referees

- **The report.** Eric saves the official PDF in his browser; never fetch NBA hosts.
  - Check it first with `python -m bethero_nba.injuries <pdf>`.
  - It must be at most `snapshots.injury_report_max_age_min` old at analysis time.
  - Game-day statuses count only from a report published at or after 1 p.m. local on game day (R-4.5).
- **Referees.** Assignments count as posted from `snapshots.referee_assignments_posted_by_et` (10:00 ET) on game day (R-4.5; Eric 2026-10-27), so no screenshot is needed. Only if Eric sends a referee-assignments screenshot showing an earlier time, pass its clock as `--referees-posted-at` (ISO-8601, `+08:00`).
- **If `read_pdf` raises `ReportFormatError`.** The layout changed: stop, tell Eric, and do not hand-patch the reading. A JSON transcription (README) is the fallback.
- **Minutes (R-9.3).** With an injury source, `analyze --live` downloads ESPN's box scores (sportsdataverse) when a listed player needs minutes, and checks every game first.
  - Relay any `box scores not used` or `no box-score minutes for` line, and the report's 只差傷病 lines.
  - Only when a 只差傷病 line asks for a screenshot, ask Eric for each named player's game log this season, with the phone clock visible and not from Basketball-Reference (its terms forbid AI use).
  - Transcribe his games played this season, oldest first, to `data/minutes/<slate_et>.json` (README format), with names as the injury report prints them. Commit it and re-run with `--minutes`, plus `--odds` and `--box-scores` with the stored files.
  - It counts only if taken on the slate's ET date from `injuries.minutes_screenshot_from_et` on. Never fill minutes from memory or any other source; with fewer than 10 games the player stays key.

## 3. Analysis pass

```powershell
py -m bethero_nba.analyze --board <board.json> --live --injury-pdf <pdf>
```

- **`--live` costs 6 credits.** The budget guard allows `us_odds.max_calls_per_day` odds pulls per UTC day and keeps a reserve. If it refuses, report that; never bypass it.
- **`--exposure-used`** is shadow stake already logged today on this slate.
- **Reply to Eric in 繁體中文** from the generated report (`reports/<slate>/`):
  - qualifying shadow bets with EV ± σ, stake and worst acceptable line;
  - then the report's 各場 EV table, every game and both sides of each market (R-16.5; Eric 2026-10-27: 「以後每天都列出各場ev」);
  - then the report's EV top-5 observation list (R-16.7), saying it is not a recommendation;
  - then each no-bet with its code;
  - then what would change the decision, including any 只差傷病 line and its screenshot request.

  Do not add opinions, trends or narratives (RULES §1).
- **Commit** the ledger rows and the report.

## 4. Close and settle

- **Close.** Near the main tip window, run `py -m bethero_nba.fetch odds --live`; it uses the day's second pull. Ask Eric for a last pre-tip screenshot if he can take one.
  - While any game of the slate is still to tip, keep one pull of that UTC day in reserve for a final pass on it (Eric may send a late screenshot), unless he says he will not (ERRATA E-015).
- **Settle within 3 days**, because the scores endpoint only reaches back 3 days:

  ```powershell
  py -m bethero_nba.fetch scores --live --days-from 3
  py -m bethero_nba.settle --slate <slate_et> --scores <scores .json.gz> --close-odds <close .json.gz> --close-board <last board>
  ```

  - Raw snapshots live only in `data/raw/` on the machine that pulled them. `fetch odds` writes each close to the ledger as a `clv` row (R-14.3), so commit `logs/ledger.jsonl` with the usage log after every close pull. If the close snapshot is gone and no row exists, CLV is N/A and is never imputed.
  - Relay `settle`'s pause line and go-live readiness line.
  - If the pause rule fires (R-14.7), set `mode: paused` through the `nba-rule-change` skill and tell Eric.
  - Readiness never switches the mode; only Eric's go-live message does (R-12.7).
- **Track weekly** (R-14.6, `cfg:clv.review_weekday`, Taipei) or whenever Eric asks: run `py -m bethero_nba.track --live`.
  - Relay its EV-threshold table: win rate, return and CLV_US, each with its range and N.
  - Say plainly when N is too small to conclude anything.
  - Commit `reports/tracking/`.
