# Model health

Rebuilt 2026-12-18 by the nightly grading run. Back to [TODAY.md](TODAY.md).

## Verdict: **SAME**

Last 7 days 4.7% better than baseline, 30 days 4.1%: steady.

How to read this: the model is judged against a simple rule anyone could use, each player's average over his last 10 games. "% better" is how much smaller the model's average miss is. Watch the trend, not single days: one game day is mostly noise.

## Projection accuracy (players the model had at 90%+ to play)

| window                      |   game days |   players |   minutes miss |   minutes % better than last-10 |   minutes lean (+ = too high) |   points miss |   points % better than last-10 |   points lean (+ = too high) |
|:----------------------------|------------:|----------:|---------------:|--------------------------------:|------------------------------:|--------------:|-------------------------------:|-----------------------------:|
| Last 7 days                 |           6 |       736 |           4.86 |                            12.6 |                          1.61 |          4.97 |                            4.7 |                         0.65 |
| Last 30 days                |          27 |      3107 |           4.7  |                            13.5 |                          1.24 |          4.89 |                            4.1 |                         0.69 |
| Season                      |          46 |      5664 |           4.91 |                            12.8 |                          1.49 |          5    |                            3.5 |                         0.76 |
| Backtest (held-out 2025-26) |             |           |                |                            15.4 |                               |               |                            5.4 |                              |

Live should sit near the backtest line. Well below it for weeks means the model is doing worse on new games than it did in testing (overfitting or something broke).

## Best bets (EV ≥ 5%, odds ≤ 4)

**Main record: the final list.** The bets still in TODAY.md's best-bets table on the last update before each game's tip (after lineups and injury news), graded at the price shown then.

Each table shows two ways of counting: units at a flat 1-unit stake on every bet (so results compare cleanly), and profit at the sheet's suggested stake, the quarter-Kelly % of bankroll capped at 2% that TODAY.md shows on every bet. ROI (sheet stakes) is that profit divided by the total staked. Rows are the last 7 days, last 30 days and whole season; a longer period only gets its own row once it holds more bets than the shorter one.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     15 |     9 |            11.88 |           79.2 |                  15.7 |                                  5.5  |                   35.1 |
| Last 30 days |     58 |    32 |            17.64 |           30.4 |                  80.9 |                                 16.25 |                   20.1 |
| Whole season |    101 |    50 |            17.56 |           17.4 |                 138.5 |                                 17.88 |                   12.9 |

<details><summary>Every final-list bet (101)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-16  | MIN to win                                | LAL @ MIN | draftkings  |   2.01 | +15.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-16  | TOR to win                                | SAS @ TOR | draftkings  |   2.2  | +7.0%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-16  | Kevin Huerter PTS over 9.5 (10+)          | PHX @ DET | pointsbetau |   2    | +6.9%  | 1.7%          | won      |             1    |                           1.72 |
| 2026-12-16  | Kevin Durant AST over 5.5 (6+)            | MIL @ HOU | draftkings  |   3.88 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-16  | Jayson Tatum REB over 9.5 (10+)           | WAS @ BOS | draftkings  |   3.57 | +5.7%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-16  | Tari Eason PR over 19.5 (20+)             | MIL @ HOU | draftkings  |   3.89 | +5.0%  | 0.4%          | won      |             2.89 |                           1.27 |
| 2026-12-14  | Jalen Green PTS under 13.5                | NOP @ LAL | pointsbetau |   2.1  | +8.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-14  | Steven Adams REB over 7.5 (8+)            | NYK @ HOU | draftkings  |   3.8  | +6.1%  | 0.5%          | won      |             2.8  |                           1.51 |
| 2026-12-14  | Bones Hyland PTS over 19.5 (20+)          | MIN @ UTA | draftkings  |   3.66 | +5.4%  | 0.5%          | won      |             2.66 |                           1.36 |
| 2026-12-14  | Kel'el Ware PTS under 14.5                | MIL @ DAL | pointsbetau |   2    | +5.2%  | 1.3%          | won      |             1    |                           1.3  |
| 2026-12-14  | Baylor Scheierman PR over 19.5 (20+)      | WAS @ BOS | draftkings  |   3.89 | +5.2%  | 0.4%          | won      |             2.89 |                           1.3  |
| 2026-12-14  | Tari Eason PRA over 24.5 (25+)            | NYK @ HOU | draftkings  |   3.59 | +5.0%  | 0.5%          | won      |             2.59 |                           1.24 |
| 2026-12-13  | IND to win                                | DET @ IND | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.74 |
| 2026-12-13  | Precious Achiuwa PTS over 11.5 (12+)      | NOP @ SAC | draftkings  |   2.84 | +6.2%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-13  | Jared McCain PTS over 14.5 (15+)          | TOR @ OKC | draftkings  |   2.08 | +5.2%  | 1.2%          | won      |             1.08 |                           1.29 |
| 2026-12-10  | Precious Achiuwa PTS over 9.5 (10+)       | MIN @ SAC | draftkings  |   2.63 | +30.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-10  | Zaccharie Risacher PTS under 7.5          | POR @ DAL | pointsbetau |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.47 |
| 2026-12-10  | Terrence Shannon Jr. PA over 24.5 (25+)   | MIN @ SAC | draftkings  |   3.71 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-10  | Derrick Jones Jr. PTS over 8.5 (9+)       | HOU @ LAC | pointsbetau |   2.05 | +5.7%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-10  | Andrew Nembhard PA over 24.5 (25+)        | IND @ WAS | draftkings  |   3.8  | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-10  | Ja Morant PRA over 34.5 (35+)             | POR @ DAL | draftkings  |   3.48 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-06  | Amen Thompson PTS over 17.5 (18+)         | PHX @ HOU | draftkings  |   2.26 | +9.5%  | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-12-06  | MIN to win                                | LAC @ MIN | draftkings  |   1.46 | +6.6%  | 2.0%          | won      |             0.46 |                           0.92 |
| 2026-12-06  | Trey Lyles PTS over 7.5 (8+)              | LAC @ MIN | tab         |   1.85 | +6.4%  | 1.9%          | won      |             0.85 |                           1.61 |
| 2026-12-05  | Robert Williams III REB over 7.5 (8+)     | MEM @ POR | draftkings  |   3.58 | +5.0%  | 0.5%          | won      |             2.58 |                           1.26 |
| 2026-12-02  | NYK to win                                | NYK @ MIL | draftkings  |   1.51 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-02  | Luguentz Dort PTS over 9.5 (10+)          | IND @ ATL | draftkings  |   2.08 | +6.6%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-02  | Brook Lopez PTS over 11.5 (12+)           | MIN @ LAC | tab         |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.48 |
| 2026-12-02  | Derrick Jones Jr. PTS over 9.5 (10+)      | MIN @ LAC | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.44 |
| 2026-12-02  | Precious Achiuwa PRA over 19.5 (20+)      | SAC @ PHX | draftkings  |   3.67 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-02  | Ivica Zubac PTS under 13.5                | IND @ ATL | draftkings  |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.28 |
| 2026-12-01  | MIN to win                                | MIN @ POR | draftkings  |   2.5  | +11.1% | 1.8%          | won      |             1.5  |                           2.77 |
| 2026-12-01  | Buddy Hield PTS under 13.5                | NYK @ CHI | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-11-30  | John Collins PTS over 11.5 (12+)          | DEN @ DET | tab         |   1.8  | +8.8%  | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-30  | Neemias Queta PTS over 11.5 (12+)         | BOS @ DAL | draftkings  |   2.21 | +7.3%  | 1.5%          | won      |             1.21 |                           1.84 |
| 2026-11-29  | Jordan Poole PTS over 11.5 (12+)          | NOP @ POR | draftkings  |   2.28 | +11.8% | 2.0%          | won      |             1.28 |                           2.56 |
| 2026-11-29  | Donovan Clingan PTS over 11.5 (12+)       | NOP @ POR | draftkings  |   1.98 | +6.8%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-11-28  | CHI to win                                | IND @ CHI | draftkings  |   2.2  | +5.7%  | 1.2%          | won      |             1.2  |                           1.43 |
| 2026-11-27  | Brice Sensabaugh PTS over 11.5 (12+)      | DEN @ UTA | draftkings  |   2.38 | +8.4%  | 1.5%          | won      |             1.38 |                           2.11 |
| 2026-11-27  | Rudy Gobert PTS over 8.5 (9+)             | MEM @ MIN | pointsbetau |   2.05 | +5.1%  | 1.2%          | won      |             1.05 |                           1.28 |
| 2026-11-27  | Zaccharie Risacher PTS under 9.5          | DAL @ PHX | draftkings  |   2.01 | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-11-25  | CLE to win                                | CLE @ NYK | draftkings  |   2.51 | +14.8% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-25  | Tre Jones PTS over 11.5 (12+)             | CHI @ CHA | tab         |   2    | +6.8%  | 1.7%          | lost     |            -1    |                          -1.7  |
| 2026-11-25  | Jose Alvarado PTS over 7.5 (8+)           | CLE @ NYK | draftkings  |   2.59 | +6.4%  | 1.0%          | won      |             1.59 |                           1.61 |
| 2026-11-24  | DET to win                                | DET @ ORL | draftkings  |   2.24 | +22.1% | 2.0%          | won      |             1.24 |                           2.48 |
| 2026-11-24  | John Collins PTS over 10.5 (11+)          | DET @ ORL | sportsbet   |   2.05 | +6.3%  | 1.5%          | won      |             1.05 |                           1.56 |
| 2026-11-23  | SAS to win                                | SAS @ SAC | draftkings  |   1.32 | +9.4%  | 2.0%          | won      |             0.32 |                           0.64 |
| 2026-11-22  | Obi Toppin PTS over 11.5 (12+)            | IND @ NYK | draftkings  |   2.29 | +5.9%  | 1.1%          | lost     |            -1    |                          -1.15 |
| 2026-11-21  | Taylor Hendricks PTS over 9.5 (10+)       | MEM @ MIN | draftkings  |   2.46 | +24.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-21  | NYK to win                                | POR @ NYK | draftkings  |   2.02 | +18.5% | 2.0%          | won      |             1.02 |                           2.04 |
| 2026-11-20  | Malik Monk PTS over 11.5 (12+)            | SAC @ LAL | draftkings  |   2.42 | +13.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-20  | Jamison Battle PTS over 11.5 (12+)        | TOR @ DET | draftkings  |   2.6  | +7.9%  | 1.2%          | lost     |            -1    |                          -1.23 |
| 2026-11-20  | DEN to win                                | HOU @ DEN | draftkings  |   2.03 | +7.3%  | 1.8%          | won      |             1.03 |                           1.83 |
| 2026-11-20  | Egor Demin PTS over 11.5 (12+)            | ORL @ BKN | draftkings  |   2.5  | +6.5%  | 1.1%          | lost     |            -1    |                          -1.08 |
| 2026-11-18  | PHI to win                                | PHI @ ORL | draftkings  |   2.46 | +11.9% | 2.0%          | won      |             1.46 |                           2.92 |
| 2026-11-18  | Javonte Green PTS over 7.5 (8+)           | DET @ NOP | tab         |   1.8  | +11.3% | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-18  | Collin Murray-Boyles PTS over 14.5 (15+)  | WAS @ TOR | betright    |   2.05 | +8.7%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-18  | Kevin Huerter PTS over 14.5 (15+)         | DET @ NOP | sportsbet   |   2.05 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2026-11-17  | Sion James PTS over 7.5 (8+)              | CHA @ LAL | draftkings  |   2.56 | +28.2% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-17  | POR to win                                | POR @ MIN | draftkings  |   2.5  | +11.8% | 2.0%          | lost     |            -1    |                          -1.98 |
| 2026-11-16  | Danny Wolf PTS over 9.5 (10+)             | PHI @ BKN | draftkings  |   2.68 | +30.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-16  | Meleek Thomas PTS over 12.5 (13+)         | CHI @ CLE | unibet      |   2.12 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-11-15  | Ryan Kalkbrenner PTS over 4.5 (5+)        | CHA @ LAC | pointsbetau |   2.1  | +7.2%  | 1.6%          | won      |             1.1  |                           1.79 |
| 2026-11-15  | Dylan Cardwell PTS over 5.5 (6+)          | OKC @ SAC | pointsbetau |   2.05 | +6.7%  | 1.6%          | won      |             1.05 |                           1.67 |
| 2026-11-15  | Josh Okogie PTS over 4.5 (5+)             | SAS @ UTA | draftkings  |   1.98 | +6.4%  | 1.6%          | won      |             0.98 |                           1.59 |
| 2026-11-15  | MIL to win                                | ATL @ MIL | draftkings  |   3.81 | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-11-14  | Day'Ron Sharpe PTS over 9.5 (10+)         | BKN @ MEM | pointsbetau |   2.05 | +7.2%  | 1.7%          | won      |             1.05 |                           1.78 |
| 2026-11-14  | Cedric Coward PTS over 14.5 (15+)         | BKN @ MEM | pointsbetau |   1.95 | +5.5%  | 1.5%          | won      |             0.95 |                           1.39 |
| 2026-11-13  | Nic Claxton PTS over 9.5 (10+)            | ATL @ CHI | draftkings  |   2.78 | +8.5%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-11-13  | Aday Mara PTS under 11.5                  | OKC @ LAC | draftkings  |   2.06 | +6.5%  | 1.5%          | won      |             1.06 |                           1.63 |
| 2026-11-11  | Kenrich Williams PTS over 9.5 (10+)       | OKC @ POR | draftkings  |   2.81 | +13.5% | 1.9%          | won      |             1.81 |                           3.37 |
| 2026-11-10  | Scoot Henderson PTS over 11.5 (12+)       | OKC @ POR | draftkings  |   2.74 | +13.2% | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-11-10  | Isaiah Collier PTS over 11.5 (12+)        | MIA @ UTA | draftkings  |   2.55 | +8.7%  | 1.4%          | won      |             1.55 |                           2.17 |
| 2026-11-09  | Jamison Battle PTS over 9.5 (10+)         | MEM @ TOR | draftkings  |   2.22 | +19.0% | 2.0%          | won      |             1.22 |                           2.44 |
| 2026-11-08  | Brice Sensabaugh PTS over 9.5 (10+)       | UTA @ MIN | draftkings  |   2.53 | +30.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-07  | Meleek Thomas 3PM over 1.5 (2+)           | NYK @ CLE | draftkings  |   2.43 | +22.3% | 2.0%          | won      |             1.43 |                           2.86 |
| 2026-11-07  | ORL to win                                | ORL @ GSW | draftkings  |   3.5  | +5.5%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-11-02  | CHA to win                                | DET @ CHA | draftkings  |   2.82 | +8.0%  | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-11-01  | Gui Santos PTS over 9.5 (10+)             | LAC @ GSW | draftkings  |   2.4  | +21.8% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-01  | Nolan Traore PTS under 12.5               | BKN @ IND | draftkings  |   1.99 | +7.0%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-11-01  | Rui Hachimura PTS under 15.5              | LAC @ GSW | draftkings  |   1.97 | +6.6%  | 1.7%          | lost     |            -1    |                          -1.7  |
| 2026-11-01  | Scottie Barnes AST over 7.5 (8+)          | TOR @ LAL | draftkings  |   3.73 | +6.5%  | 0.6%          | lost     |            -1    |                          -0.59 |
| 2026-11-01  | Jamal Shead PTS over 6.5 (7+)             | TOR @ LAL | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.45 |
| 2026-11-01  | Aaron Nesmith PTS over 12.5 (13+)         | BKN @ IND | pointsbetau |   2.05 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-11-01  | Gui Santos REB over 5.5 (6+)              | LAC @ GSW | draftkings  |   3.81 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.48 |
| 2026-10-31  | Zach Edey PTS over 8.5 (9+)               | SAC @ MEM | pointsbetau |   2.05 | +11.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-10-31  | Donovan Clingan PTS over 11.5 (12+)       | POR @ UTA | draftkings  |   2.26 | +8.2%  | 1.6%          | lost     |            -1    |                          -1.63 |
| 2026-10-31  | Donovan Clingan BLK over 2.5 (3+)         | POR @ UTA | draftkings  |   3.66 | +7.0%  | 0.7%          | lost     |            -1    |                          -0.66 |
| 2026-10-31  | Jaylen Wells PTS over 11.5 (12+)          | SAC @ MEM | unibet      |   1.66 | +6.2%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-10-31  | Trey Murphy III AST over 3.5 (4+)         | ATL @ NOP | draftkings  |   2.22 | +6.1%  | 1.3%          | won      |             1.22 |                           1.54 |
| 2026-10-31  | Saddiq Bey PRA over 24.5 (25+)            | ATL @ NOP | draftkings  |   3.5  | +5.7%  | 0.6%          | won      |             2.5  |                           1.43 |
| 2026-10-31  | Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ HOU | draftkings  |   3.83 | +5.6%  | 0.5%          | lost     |            -1    |                          -0.49 |
| 2026-10-30  | Jarace Walker PTS over 10.5 (11+)         | IND @ MIA | pointsbetau |   2    | +7.3%  | 1.8%          | won      |             1    |                           1.82 |
| 2026-10-30  | Pascal Siakam AST over 5.5 (6+)           | IND @ MIA | draftkings  |   3.66 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-10-29  | Kingston Flemings PTS under 8.5           | CLE @ ATL | tab         |   2    | +8.5%  | 2.0%          | won      |             1    |                           2    |
| 2026-10-29  | Damian Lillard AST over 5.5 (6+)          | MEM @ POR | draftkings  |   3.87 | +6.4%  | 0.6%          | lost     |            -1    |                          -0.56 |
| 2026-10-29  | Ja Morant AST over 7.5 (8+)               | MEM @ POR | draftkings  |   3.25 | +5.4%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-10-28  | Darius Garland PTS over 29.5 (30+)        | LAL @ LAC | draftkings  |   3.67 | +5.8%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-10-28  | Jarace Walker REB over 6.5 (7+)           | PHI @ IND | draftkings  |   3.43 | +5.8%  | 0.6%          | won      |             2.43 |                           1.46 |
| 2026-10-28  | IND +5.5                                  | PHI @ IND | unibet      |   1.95 | +5.4%  | 1.4%          | won      |             0.95 |                           1.34 |

</details>

## Long shots (EV ≥ 5%, odds above 4)

TODAY.md's long-shot table, graded the same way: the final pre-tip list at the price shown then, 1 unit flat. Expect long losing runs; judge it over hundreds of bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    142 |     3 |           -97.4  |          -68.6 |                  41.6 |                                -31.39 |                  -75.4 |
| Last 30 days |    603 |    45 |            -4.47 |           -0.7 |                 159.9 |                                -18.41 |                  -11.5 |
| Whole season |    902 |    60 |          -104.47 |          -11.6 |                 241.8 |                                -34.04 |                  -14.1 |

<details><summary>Every long shot (902)</summary>

| date (US)   | bet                                         | game      | book       |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------------|:----------|:-----------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-17  | Andrew Nembhard AST over 11.5 (12+)         | POR @ IND | draftkings |  14.6  | +16.8% | 0.3%          | lost     |               -1 |                          -0.31 |
| 2026-12-17  | Nikola Jokic AST over 15.5 (16+)            | ATL @ DEN | draftkings |  23    | +15.1% | 0.2%          | lost     |               -1 |                          -0.17 |
| 2026-12-17  | Andrew Nembhard AST over 9.5 (10+)          | POR @ IND | draftkings |   6.01 | +11.3% | 0.6%          | lost     |               -1 |                          -0.56 |
| 2026-12-17  | Nikola Jokic AST over 13.5 (14+)            | ATL @ DEN | draftkings |  10.1  | +10.5% | 0.3%          | lost     |               -1 |                          -0.29 |
| 2026-12-17  | Cooper Flagg PRA over 64.5 (65+)            | DAL @ PHI | draftkings |  24    | +8.6%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-17  | Ja Morant PRA over 44.5 (45+)               | POR @ IND | draftkings |  13.2  | +8.4%  | 0.2%          | lost     |               -1 |                          -0.17 |
| 2026-12-17  | Onyeka Okongwu PTS over 29.5 (30+)          | ATL @ DEN | draftkings |  22    | +7.9%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-17  | Daniel Gafford REB over 13.5 (14+)          | DAL @ PHI | draftkings |  16.2  | +7.0%  | 0.1%          | lost     |               -1 |                          -0.11 |
| 2026-12-17  | Jamal Murray PTS over 39.5 (40+)            | ATL @ DEN | draftkings |  19.2  | +6.9%  | 0.1%          | lost     |               -1 |                          -0.1  |
| 2026-12-17  | Onyeka Okongwu PTS over 24.5 (25+)          | ATL @ DEN | draftkings |   9    | +6.9%  | 0.2%          | lost     |               -1 |                          -0.22 |
| 2026-12-17  | Deni Avdija PTS over 39.5 (40+)             | POR @ IND | draftkings |  14.6  | +6.7%  | 0.1%          | lost     |               -1 |                          -0.12 |
| 2026-12-17  | Jamal Murray PA over 44.5 (45+)             | ATL @ DEN | draftkings |  15    | +6.3%  | 0.1%          | lost     |               -1 |                          -0.11 |
| 2026-12-17  | Daniel Gafford REB over 11.5 (12+)          | DAL @ PHI | draftkings |   7.4  | +6.2%  | 0.2%          | lost     |               -1 |                          -0.24 |
| 2026-12-17  | T.J. McConnell AST over 9.5 (10+)           | POR @ IND | draftkings |  17.8  | +5.9%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-17  | Deni Avdija PTS over 44.5 (45+)             | POR @ IND | draftkings |  28    | +5.8%  | 0.1%          | lost     |               -1 |                          -0.05 |
| 2026-12-17  | Ja Morant PTS over 34.5 (35+)               | POR @ IND | draftkings |  16.4  | +5.5%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-17  | Cooper Flagg PR over 49.5 (50+)             | DAL @ PHI | draftkings |  11.8  | +5.1%  | 0.1%          | lost     |               -1 |                          -0.12 |
| 2026-12-16  | Andrew Nembhard AST over 11.5 (12+)         | GSW @ IND | draftkings |  19    | +60.6% | 0.8%          | lost     |               -1 |                          -0.84 |
| 2026-12-16  | Amen Thompson PRA over 39.5 (40+)           | MIL @ HOU | draftkings |  16.8  | +39.5% | 0.6%          | lost     |               -1 |                          -0.62 |
| 2026-12-16  | Draymond Green PA over 19.5 (20+)           | GSW @ IND | draftkings |  16.4  | +32.7% | 0.5%          | lost     |               -1 |                          -0.53 |
| 2026-12-16  | Draymond Green PRA over 24.5 (25+)          | GSW @ IND | draftkings |  11.4  | +32.5% | 0.8%          | lost     |               -1 |                          -0.78 |
| 2026-12-16  | Amen Thompson PTS over 29.5 (30+)           | MIL @ HOU | draftkings |  28    | +32.1% | 0.3%          | lost     |               -1 |                          -0.3  |
| 2026-12-16  | RJ Barrett REB over 9.5 (10+)               | SAS @ TOR | draftkings |  17.8  | +29.7% | 0.4%          | lost     |               -1 |                          -0.44 |
| 2026-12-16  | Draymond Green AST over 9.5 (10+)           | GSW @ IND | draftkings |  15.8  | +27.6% | 0.5%          | lost     |               -1 |                          -0.47 |
| 2026-12-16  | Amen Thompson PTS over 24.5 (25+)           | MIL @ HOU | draftkings |  11.2  | +27.0% | 0.7%          | lost     |               -1 |                          -0.66 |
| 2026-12-16  | Victor Wembanyama PRA over 69.5 (70+)       | SAS @ TOR | draftkings |  24    | +24.0% | 0.3%          | lost     |               -1 |                          -0.26 |
| 2026-12-16  | Kel'el Ware AST over 3.5 (4+)               | MIL @ HOU | draftkings |  14    | +23.7% | 0.5%          | lost     |               -1 |                          -0.46 |
| 2026-12-16  | Scottie Barnes AST over 11.5 (12+)          | SAS @ TOR | draftkings |  26    | +23.5% | 0.2%          | lost     |               -1 |                          -0.24 |
| 2026-12-16  | Mitchell Robinson REB over 13.5 (14+)       | WAS @ BOS | draftkings |  13.8  | +22.8% | 0.4%          | lost     |               -1 |                          -0.44 |
| 2026-12-16  | Scottie Barnes AST over 9.5 (10+)           | SAS @ TOR | draftkings |  10.5  | +22.5% | 0.6%          | lost     |               -1 |                          -0.59 |
| 2026-12-16  | Pascal Siakam AST over 7.5 (8+)             | GSW @ IND | draftkings |  25    | +22.4% | 0.2%          | lost     |               -1 |                          -0.23 |
| 2026-12-16  | Neemias Queta REB over 13.5 (14+)           | WAS @ BOS | draftkings |  17.6  | +22.4% | 0.3%          | lost     |               -1 |                          -0.34 |
| 2026-12-16  | Victor Wembanyama PRA over 64.5 (65+)       | SAS @ TOR | draftkings |  14.6  | +22.2% | 0.4%          | lost     |               -1 |                          -0.41 |
| 2026-12-16  | Kevin Huerter PRA over 24.5 (25+)           | PHX @ DET | draftkings |   9.6  | +22.1% | 0.6%          | lost     |               -1 |                          -0.64 |
| 2026-12-16  | Draymond Green PRA over 29.5 (30+)          | GSW @ IND | draftkings |  26    | +21.7% | 0.2%          | lost     |               -1 |                          -0.22 |
| 2026-12-16  | Amen Thompson AST over 7.5 (8+)             | MIL @ HOU | draftkings |  25    | +21.6% | 0.2%          | lost     |               -1 |                          -0.23 |
| 2026-12-16  | Pascal Siakam AST over 5.5 (6+)             | GSW @ IND | draftkings |   7.9  | +21.3% | 0.8%          | lost     |               -1 |                          -0.77 |
| 2026-12-16  | RJ Barrett PRA over 39.5 (40+)              | SAS @ TOR | draftkings |  13.6  | +20.6% | 0.4%          | lost     |               -1 |                          -0.41 |
| 2026-12-16  | Amen Thompson AST over 5.5 (6+)             | MIL @ HOU | draftkings |   7.7  | +19.8% | 0.7%          | lost     |               -1 |                          -0.74 |
| 2026-12-16  | Kevin Durant PTS over 39.5 (40+)            | MIL @ HOU | draftkings |  29    | +19.7% | 0.2%          | lost     |               -1 |                          -0.18 |
| 2026-12-16  | RJ Barrett PTS over 34.5 (35+)              | SAS @ TOR | draftkings |  28    | +19.1% | 0.2%          | lost     |               -1 |                          -0.18 |
| 2026-12-16  | Kevin Huerter PRA over 29.5 (30+)           | PHX @ DET | draftkings |  22    | +18.0% | 0.2%          | lost     |               -1 |                          -0.21 |
| 2026-12-15  | Victor Wembanyama PTS over 54.5 (55+)       | SAS @ CLE | draftkings |  29    | +33.0% | 0.3%          | lost     |               -1 |                          -0.29 |
| 2026-12-15  | Victor Wembanyama PTS over 49.5 (50+)       | SAS @ CLE | draftkings |  15.6  | +25.4% | 0.4%          | lost     |               -1 |                          -0.44 |
| 2026-12-15  | Victor Wembanyama PA over 59.5 (60+)        | SAS @ CLE | draftkings |  26    | +16.2% | 0.2%          | lost     |               -1 |                          -0.16 |
| 2026-12-15  | Victor Wembanyama PRA over 69.5 (70+)       | SAS @ CLE | draftkings |  14.4  | +15.9% | 0.3%          | lost     |               -1 |                          -0.3  |
| 2026-12-15  | Ja Morant AST over 11.5 (12+)               | DEN @ POR | draftkings |  16.6  | +14.5% | 0.2%          | lost     |               -1 |                          -0.23 |
| 2026-12-15  | Ja Morant PRA over 44.5 (45+)               | DEN @ POR | draftkings |  14.6  | +13.7% | 0.2%          | lost     |               -1 |                          -0.25 |
| 2026-12-15  | Ja Morant PA over 39.5 (40+)                | DEN @ POR | draftkings |  13    | +13.3% | 0.3%          | lost     |               -1 |                          -0.28 |
| 2026-12-15  | Victor Wembanyama PTS over 44.5 (45+)       | SAS @ CLE | draftkings |   7.7  | +12.7% | 0.5%          | lost     |               -1 |                          -0.47 |
| 2026-12-15  | Ja Morant PA over 44.5 (45+)                | DEN @ POR | draftkings |  25    | +10.1% | 0.1%          | lost     |               -1 |                          -0.1  |
| 2026-12-15  | Victor Wembanyama PRA over 64.5 (65+)       | SAS @ CLE | draftkings |   8.1  | +9.2%  | 0.3%          | lost     |               -1 |                          -0.32 |
| 2026-12-15  | Ja Morant AST over 9.5 (10+)                | DEN @ POR | draftkings |   6.45 | +9.0%  | 0.4%          | lost     |               -1 |                          -0.41 |
| 2026-12-15  | Ja Morant PRA over 49.5 (50+)               | DEN @ POR | draftkings |  26    | +8.8%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-15  | Scoot Henderson AST over 5.5 (6+)           | DEN @ POR | draftkings |   9.1  | +8.2%  | 0.2%          | lost     |               -1 |                          -0.25 |
| 2026-12-15  | Ja Morant PRA over 39.5 (40+)               | DEN @ POR | draftkings |   6.77 | +7.7%  | 0.3%          | lost     |               -1 |                          -0.33 |
| 2026-12-15  | Ja Morant PTS over 34.5 (35+)               | DEN @ POR | draftkings |  20    | +7.7%  | 0.1%          | lost     |               -1 |                          -0.1  |
| 2026-12-15  | Stephon Castle PA over 44.5 (45+)           | SAS @ CLE | draftkings |  26    | +6.9%  | 0.1%          | lost     |               -1 |                          -0.07 |
| 2026-12-15  | Robert Williams III REB over 11.5 (12+)     | DEN @ POR | draftkings |  12.8  | +6.5%  | 0.1%          | lost     |               -1 |                          -0.14 |
| 2026-12-15  | Donovan Clingan REB over 19.5 (20+)         | DEN @ POR | draftkings |  16.4  | +5.8%  | 0.1%          | lost     |               -1 |                          -0.09 |
| 2026-12-15  | Deni Avdija PTS over 44.5 (45+)             | DEN @ POR | draftkings |  26    | +5.6%  | 0.1%          | lost     |               -1 |                          -0.06 |
| 2026-12-15  | Victor Wembanyama PR over 59.5 (60+)        | SAS @ CLE | draftkings |   7.2  | +5.5%  | 0.2%          | lost     |               -1 |                          -0.22 |
| 2026-12-15  | Donovan Clingan REB over 17.5 (18+)         | DEN @ POR | draftkings |   9    | +5.2%  | 0.2%          | lost     |               -1 |                          -0.16 |
| 2026-12-15  | Stephon Castle PTS over 34.5 (35+)          | SAS @ CLE | draftkings |  17.8  | +5.0%  | 0.1%          | lost     |               -1 |                          -0.07 |
| 2026-12-14  | Kevin Durant AST over 9.5 (10+)             | NYK @ HOU | draftkings |  20.4  | +26.6% | 0.3%          | lost     |               -1 |                          -0.34 |
| 2026-12-14  | Egor Demin AST over 5.5 (6+)                | BKN @ DET | draftkings |  16.6  | +20.5% | 0.3%          | lost     |               -1 |                          -0.33 |
| 2026-12-14  | Anthony Davis PA over 34.5 (35+)            | WAS @ BOS | draftkings |  12.6  | +18.8% | 0.4%          | lost     |               -1 |                          -0.41 |
| 2026-12-14  | Anthony Davis PA over 39.5 (40+)            | WAS @ BOS | draftkings |  25    | +18.1% | 0.2%          | lost     |               -1 |                          -0.19 |
| 2026-12-14  | Kevin Durant AST over 7.5 (8+)              | NYK @ HOU | draftkings |   7    | +18.0% | 0.8%          | lost     |               -1 |                          -0.75 |
| 2026-12-14  | Tyler Herro PRA over 49.5 (50+)             | MIL @ DAL | draftkings |  18.6  | +15.9% | 0.2%          | lost     |               -1 |                          -0.23 |
| 2026-12-14  | Jaren Jackson Jr. PRA over 29.5 (30+)       | MIN @ UTA | draftkings |  13.4  | +15.3% | 0.3%          | lost     |               -1 |                          -0.31 |
| 2026-12-14  | Devin Booker PA over 49.5 (50+)             | ATL @ PHX | draftkings |  26    | +15.1% | 0.1%          | lost     |               -1 |                          -0.15 |
| 2026-12-14  | Joel Embiid PA over 39.5 (40+)              | PHI @ ORL | draftkings |  16.2  | +14.6% | 0.2%          | lost     |               -1 |                          -0.24 |
| 2026-12-14  | Anthony Davis AST over 5.5 (6+)             | WAS @ BOS | draftkings |  15.6  | +14.3% | 0.2%          | lost     |               -1 |                          -0.25 |
| 2026-12-14  | Jaren Jackson Jr. PA over 24.5 (25+)        | MIN @ UTA | draftkings |  14.4  | +13.8% | 0.3%          | lost     |               -1 |                          -0.26 |
| 2026-12-14  | Bones Hyland PTS over 29.5 (30+)            | MIN @ UTA | draftkings |  18.2  | +13.8% | 0.2%          | lost     |               -1 |                          -0.2  |
| 2026-12-14  | Jaren Jackson Jr. PR over 24.5 (25+)        | MIN @ UTA | draftkings |   8.4  | +13.7% | 0.5%          | lost     |               -1 |                          -0.46 |
| 2026-12-14  | Jaren Jackson Jr. PTS over 24.5 (25+)       | MIN @ UTA | draftkings |  21    | +13.4% | 0.2%          | lost     |               -1 |                          -0.17 |
| 2026-12-14  | Scottie Barnes PTS over 44.5 (45+)          | TOR @ CHA | draftkings |  21    | +13.1% | 0.2%          | lost     |               -1 |                          -0.16 |
| 2026-12-14  | Jaren Jackson Jr. PRA over 24.5 (25+)       | MIN @ UTA | draftkings |   6.36 | +13.1% | 0.6%          | lost     |               -1 |                          -0.61 |
| 2026-12-14  | Julius Randle AST over 7.5 (8+)             | BKN @ DET | draftkings |  13    | +12.9% | 0.3%          | lost     |               -1 |                          -0.27 |
| 2026-12-14  | Anthony Davis PTS over 34.5 (35+)           | WAS @ BOS | draftkings |  18.2  | +12.8% | 0.2%          | lost     |               -1 |                          -0.19 |
| 2026-12-14  | Devin Booker PA over 44.5 (45+)             | ATL @ PHX | draftkings |  13.4  | +12.7% | 0.3%          | lost     |               -1 |                          -0.26 |
| 2026-12-14  | Scottie Barnes PA over 49.5 (50+)           | TOR @ CHA | draftkings |  18.4  | +12.5% | 0.2%          | lost     |               -1 |                          -0.18 |
| 2026-12-14  | Anthony Davis PR over 44.5 (45+)            | WAS @ BOS | draftkings |  11.4  | +12.3% | 0.3%          | lost     |               -1 |                          -0.3  |
| 2026-12-14  | Jaren Jackson Jr. PTS over 19.5 (20+)       | MIN @ UTA | draftkings |   8.6  | +12.0% | 0.4%          | lost     |               -1 |                          -0.4  |
| 2026-12-14  | Anthony Davis PRA over 49.5 (50+)           | WAS @ BOS | draftkings |  13.6  | +12.0% | 0.2%          | lost     |               -1 |                          -0.24 |
| 2026-12-14  | Jaren Jackson Jr. PR over 29.5 (30+)        | MIN @ UTA | draftkings |  17.4  | +11.8% | 0.2%          | lost     |               -1 |                          -0.18 |
| 2026-12-14  | Jaren Jackson Jr. PA over 19.5 (20+)        | MIN @ UTA | draftkings |   6.22 | +11.7% | 0.6%          | lost     |               -1 |                          -0.56 |
| 2026-12-13  | LAC to win                                  | LAC @ SAS | draftkings |   4.3  | +27.6% | 2.0%          | lost     |               -1 |                          -2    |
| 2026-12-13  | Jayson Tatum PA over 49.5 (50+)             | BOS @ BKN | draftkings |  16.6  | +26.3% | 0.4%          | lost     |               -1 |                          -0.42 |
| 2026-12-13  | Tobias Harris REB over 7.5 (8+)             | LAC @ SAS | draftkings |  15.6  | +23.0% | 0.4%          | lost     |               -1 |                          -0.39 |
| 2026-12-13  | Jayson Tatum PR over 54.5 (55+)             | BOS @ BKN | draftkings |  21    | +22.3% | 0.3%          | lost     |               -1 |                          -0.28 |
| 2026-12-13  | Shai Gilgeous-Alexander AST over 9.5 (10+)  | TOR @ OKC | draftkings |  12.6  | +21.6% | 0.5%          | lost     |               -1 |                          -0.47 |
| 2026-12-13  | Jayson Tatum PR over 49.5 (50+)             | BOS @ BKN | draftkings |  12.2  | +20.8% | 0.5%          | lost     |               -1 |                          -0.46 |
| 2026-12-13  | Day'Ron Sharpe AST over 7.5 (8+)            | BOS @ BKN | draftkings |  20.6  | +18.5% | 0.2%          | lost     |               -1 |                          -0.24 |
| 2026-12-13  | Jayson Tatum PA over 54.5 (55+)             | BOS @ BKN | draftkings |  25    | +17.7% | 0.2%          | lost     |               -1 |                          -0.18 |
| 2026-12-13  | Shai Gilgeous-Alexander AST over 11.5 (12+) | TOR @ OKC | draftkings |  29    | +17.3% | 0.1%          | lost     |               -1 |                          -0.15 |
| 2026-12-13  | Andrew Nembhard AST over 11.5 (12+)         | DET @ IND | draftkings |  14.6  | +15.3% | 0.3%          | lost     |               -1 |                          -0.28 |
| 2026-12-13  | Kevin Durant PA over 39.5 (40+)             | HOU @ CHI | draftkings |  17.6  | +14.6% | 0.2%          | lost     |               -1 |                          -0.22 |

</details>

## Check news first (EV ≥ 5%, odds ≤ 4)

TODAY.md's "check news first" table: bets that clear the bar but where the model and market disagree by more than 15 points, so something may be missing. Final pre-tip list at the price shown then. Kept apart from best bets; if this stays unprofitable, the flag is doing its job.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     39 |    14 |            -2.97 |           -7.6 |                  49.3 |                                 -4.73 |                   -9.6 |
| Last 30 days |    148 |    71 |            23.97 |           16.2 |                 194.3 |                                 43.32 |                   22.3 |
| Whole season |    234 |   111 |            21.75 |            9.3 |                 322.7 |                                 46.91 |                   14.5 |

<details><summary>Every check-news bet (234)</summary>

| date (US)   | bet                                         | game      | book         |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------------|:----------|:-------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-16  | Andrew Nembhard AST over 7.5 (8+)           | GSW @ IND | draftkings   |   3.25 | +17.4% | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-16  | Kevin Huerter PRA over 19.5 (20+)           | PHX @ DET | draftkings   |   3.91 | +13.5% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Mitchell Robinson REB over 9.5 (10+)        | WAS @ BOS | draftkings   |   3.89 | +13.4% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Amen Thompson PRA over 29.5 (30+)           | MIL @ HOU | draftkings   |   3.32 | +12.2% | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-16  | Scottie Barnes AST over 7.5 (8+)            | SAS @ TOR | draftkings   |   3.87 | +9.7%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-16  | Neemias Queta REB over 9.5 (10+)            | WAS @ BOS | draftkings   |   3.89 | +9.4%  | 0.8%          | won      |             2.89 |                           2.37 |
| 2026-12-16  | RJ Barrett REB over 5.5 (6+)                | SAS @ TOR | draftkings   |   2.61 | +8.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-16  | Kevin Huerter PR over 14.5 (15+)            | PHX @ DET | draftkings   |   2.84 | +7.7%  | 1.0%          | lost     |            -1    |                          -1.04 |
| 2026-12-16  | RJ Barrett RA over 8.5 (9+)                 | SAS @ TOR | draftkings   |   2.11 | +7.1%  | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-16  | Andrew Nembhard RA over 8.5 (9+)            | GSW @ IND | draftkings   |   1.97 | +7.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-16  | Saddiq Bey PRA over 19.5 (20+)              | NYK @ NOP | draftkings   |   3.8  | +6.9%  | 0.6%          | won      |             2.8  |                           1.74 |
| 2026-12-16  | Kel'el Ware AST over 1.5 (2+)               | MIL @ HOU | draftkings   |   2.5  | +6.3%  | 1.1%          | won      |             1.5  |                           1.58 |
| 2026-12-16  | Saddiq Bey PTS over 8.5 (9+)                | NYK @ NOP | ladbrokes_au |   1.88 | +6.2%  | 1.8%          | won      |             0.88 |                           1.55 |
| 2026-12-16  | Mitchell Robinson REB over 7.5 (8+)         | WAS @ BOS | draftkings   |   2.25 | +6.1%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-16  | Victor Wembanyama AST over 3.5 (4+)         | SAS @ TOR | draftkings   |   3.06 | +5.8%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-16  | Pascal Siakam AST over 3.5 (4+)             | GSW @ IND | draftkings   |   2.46 | +5.7%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-16  | Draymond Green PA over 10.5 (11+)           | GSW @ IND | draftkings   |   2.02 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.34 |
| 2026-12-16  | Draymond Green AST over 5.5 (6+)            | GSW @ IND | draftkings   |   2.48 | +5.4%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-16  | Amen Thompson AST over 3.5 (4+)             | MIL @ HOU | draftkings   |   2.4  | +5.3%  | 0.9%          | won      |             1.4  |                           1.32 |
| 2026-12-16  | Saddiq Bey PA over 14.5 (15+)               | NYK @ NOP | draftkings   |   3.27 | +5.2%  | 0.6%          | won      |             2.27 |                           1.32 |
| 2026-12-16  | Draymond Green PRA over 14.5 (15+)          | GSW @ IND | draftkings   |   1.83 | +5.1%  | 1.6%          | lost     |            -1    |                          -1.55 |
| 2026-12-15  | Sam Merrill 3PM under 1.5                   | SAS @ CLE | draftkings   |   2.24 | +5.9%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-12-14  | Jaren Jackson Jr. PR over 19.5 (20+)        | MIN @ UTA | draftkings   |   3.99 | +9.3%  | 0.8%          | lost     |            -1    |                          -0.78 |
| 2026-12-14  | Jaren Jackson Jr. PRA over 19.5 (20+)       | MIN @ UTA | draftkings   |   3.17 | +7.9%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-14  | HOU to win                                  | NYK @ HOU | draftkings   |   1.87 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-14  | Anthony Davis AST over 3.5 (4+)             | WAS @ BOS | draftkings   |   3.92 | +7.5%  | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-14  | Jaren Jackson Jr. PTS over 14.5 (15+)       | MIN @ UTA | draftkings   |   3.61 | +7.3%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-14  | Santi Aldama PTS under 9.5                  | MIL @ DAL | pointsbetau  |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-14  | Draymond Green AST under 5.5                | GSW @ MEM | draftkings   |   2.15 | +6.5%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-14  | Jaren Jackson Jr. PA over 14.5 (15+)        | MIN @ UTA | draftkings   |   2.82 | +5.9%  | 0.8%          | won      |             1.82 |                           1.47 |
| 2026-12-14  | Kevin Durant AST over 5.5 (6+)              | NYK @ HOU | draftkings   |   2.62 | +5.3%  | 0.8%          | lost     |            -1    |                          -0.81 |
| 2026-12-13  | Alex Caruso PTS over 9.5 (10+)              | TOR @ OKC | draftkings   |   2.46 | +12.5% | 2.0%          | won      |             1.46 |                           2.92 |
| 2026-12-13  | Alex Caruso PTS over 8.5 (9+)               | TOR @ OKC | pointsbetau  |   2.05 | +6.2%  | 1.5%          | won      |             1.05 |                           1.55 |
| 2026-12-13  | Kevin Huerter PTS over 9.5 (10+)            | DET @ IND | pointsbetau  |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.4  |
| 2026-12-13  | Kenrich Williams PTS over 7.5 (8+)          | TOR @ OKC | pointsbetau  |   1.87 | +5.5%  | 1.6%          | lost     |            -1    |                          -1.58 |
| 2026-12-12  | Jamal Murray STL over 1.5 (2+)              | DEN @ UTA | draftkings   |   2.7  | +25.1% | 2.0%          | won      |             1.7  |                           3.4  |
| 2026-12-12  | Meleek Thomas 3PM under 1.5                 | GSW @ CLE | draftkings   |   2.39 | +7.9%  | 1.4%          | won      |             1.39 |                           1.97 |
| 2026-12-12  | Charles Bassey PTS under 10.5               | GSW @ CLE | pointsbetau  |   2    | +7.6%  | 1.9%          | lost     |            -1    |                          -1.91 |
| 2026-12-12  | Meleek Thomas PTS under 10.5                | GSW @ CLE | pointsbetau  |   1.95 | +7.3%  | 1.9%          | won      |             0.95 |                           1.82 |
| 2026-12-10  | Andrew Nembhard AST over 7.5 (8+)           | IND @ WAS | draftkings   |   3.3  | +14.0% | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-10  | Bones Hyland PTS over 19.5 (20+)            | MIN @ SAC | draftkings   |   3.54 | +7.7%  | 0.8%          | won      |             2.54 |                           1.93 |
| 2026-12-10  | Scoot Henderson PTS over 19.5 (20+)         | POR @ DAL | draftkings   |   3.74 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-10  | Kevin Huerter PTS over 10.5 (11+)           | DET @ PHI | pointsbetau  |   2.05 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-10  | Jusuf Nurkic AST under 5.5                  | UTA @ LAL | draftkings   |   1.94 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-10  | Kel'el Ware PR under 24.5                   | TOR @ MIL | draftkings   |   1.85 | +5.4%  | 1.6%          | won      |             0.85 |                           1.33 |
| 2026-12-10  | Ousmane Dieng AST under 2.5                 | TOR @ MIL | draftkings   |   2.24 | +5.3%  | 1.1%          | won      |             1.24 |                           1.33 |
| 2026-12-10  | Precious Achiuwa REB over 5.5 (6+)          | MIN @ SAC | draftkings   |   2.94 | +5.1%  | 0.7%          | won      |             1.94 |                           1.28 |
| 2026-12-10  | Kel'el Ware PRA under 24.5                  | TOR @ MIL | draftkings   |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.27 |
| 2026-12-10  | Bones Hyland PA over 24.5 (25+)             | MIN @ SAC | draftkings   |   3.11 | +5.0%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-10  | Kel'el Ware PRA under 26.5                  | TOR @ MIL | draftkings   |   1.8  | +5.0%  | 1.6%          | won      |             0.8  |                           1.26 |
| 2026-12-07  | Andrew Nembhard AST over 7.5 (8+)           | MIA @ IND | draftkings   |   2.98 | +11.1% | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-07  | Jamal Shead PA over 14.5 (15+)              | CHA @ TOR | draftkings   |   2.97 | +10.8% | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-07  | Jamal Shead PTS over 9.5 (10+)              | CHA @ TOR | draftkings   |   3.28 | +8.6%  | 0.9%          | lost     |            -1    |                          -0.94 |
| 2026-12-07  | Andrew Wiggins PRA over 19.5 (20+)          | MIA @ IND | draftkings   |   3.69 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-07  | Stephen Curry PTS under 24.5                | GSW @ NOP | pointsbetau  |   1.9  | +6.2%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-07  | Jamal Shead PRA over 14.5 (15+)             | CHA @ TOR | draftkings   |   2.19 | +6.0%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-07  | Jamal Shead PR over 9.5 (10+)               | CHA @ TOR | draftkings   |   2.34 | +5.9%  | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-12-07  | Andrew Wiggins PA over 14.5 (15+)           | MIA @ IND | draftkings   |   3.13 | +5.7%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-07  | Andrew Wiggins PTS over 9.5 (10+)           | MIA @ IND | sportsbet    |   1.96 | +5.5%  | 1.4%          | won      |             0.96 |                           1.36 |
| 2026-12-07  | Tre Jones RA under 11.5                     | BKN @ CHI | draftkings   |   2.03 | +5.3%  | 1.3%          | won      |             1.03 |                           1.32 |
| 2026-12-07  | Tre Jones PTS under 16.5                    | BKN @ CHI | betright     |   1.96 | +5.2%  | 1.4%          | won      |             0.96 |                           1.3  |
| 2026-12-07  | Jamal Shead PTS over 6.5 (7+)               | CHA @ TOR | pointsbetau  |   1.87 | +5.2%  | 1.5%          | lost     |            -1    |                          -1.49 |
| 2026-12-07  | Andrew Nembhard AST over 6.5 (7+)           | MIA @ IND | draftkings   |   2.11 | +5.1%  | 1.1%          | lost     |            -1    |                          -1.14 |
| 2026-12-07  | Tre Jones PA under 25.5                     | BKN @ CHI | draftkings   |   1.93 | +5.0%  | 1.3%          | won      |             0.93 |                           1.25 |
| 2026-12-06  | Joan Beringer REB over 7.5 (8+)             | LAC @ MIN | draftkings   |   3.22 | +24.6% | 2.0%          | won      |             2.22 |                           4.44 |
| 2026-12-06  | Joan Beringer PR over 11.5 (12+)            | LAC @ MIN | draftkings   |   1.88 | +11.1% | 2.0%          | won      |             0.88 |                           1.76 |
| 2026-12-06  | Joan Beringer PTS over 5.5 (6+)             | LAC @ MIN | tab          |   1.87 | +10.1% | 2.0%          | won      |             0.87 |                           1.74 |
| 2026-12-06  | Joan Beringer REB over 5.5 (6+)             | LAC @ MIN | draftkings   |   1.82 | +8.4%  | 2.0%          | won      |             0.82 |                           1.64 |
| 2026-12-06  | Joan Beringer PR over 9.5 (10+)             | LAC @ MIN | draftkings   |   1.84 | +8.2%  | 2.0%          | won      |             0.84 |                           1.68 |
| 2026-12-06  | Joan Beringer PTS over 4.5 (5+)             | LAC @ MIN | draftkings   |   1.96 | +8.2%  | 2.0%          | won      |             0.96 |                           1.92 |
| 2026-12-06  | Kevin Durant PRA over 34.5 (35+)            | PHX @ HOU | draftkings   |   3.5  | +5.6%  | 0.6%          | lost     |            -1    |                          -0.56 |
| 2026-12-06  | Cam Thomas PTS under 12.5                   | MIL @ UTA | pointsbetau  |   2    | +5.6%  | 1.4%          | won      |             1    |                           1.39 |
| 2026-12-05  | Scoot Henderson PRA over 24.5 (25+)         | MEM @ POR | draftkings   |   3.42 | +12.6% | 1.3%          | lost     |            -1    |                          -1.3  |
| 2026-12-05  | Robert Williams III PTS over 4.5 (5+)       | MEM @ POR | unibet       |   1.94 | +6.8%  | 1.8%          | lost     |            -1    |                          -1.79 |
| 2026-12-05  | Robert Williams III PR over 14.5 (15+)      | MEM @ POR | draftkings   |   3.53 | +6.3%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-04  | Daniel Gafford PTS over 7.5 (8+)            | SAS @ DAL | sportsbet    |   2.08 | +7.4%  | 1.7%          | won      |             1.08 |                           1.85 |
| 2026-12-03  | Jrue Holiday AST over 5.5 (6+)              | UTA @ POR | draftkings   |   3.12 | +6.5%  | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-03  | Scoot Henderson AST over 3.5 (4+)           | UTA @ POR | draftkings   |   3.75 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-02  | Precious Achiuwa PR over 14.5 (15+)         | SAC @ PHX | draftkings   |   2.66 | +10.7% | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-02  | James Wiseman REB under 8.5                 | NYK @ MIL | draftkings   |   2.01 | +9.7%  | 2.0%          | won      |             1.01 |                           2.02 |
| 2026-12-02  | Precious Achiuwa REB over 5.5 (6+)          | SAC @ PHX | draftkings   |   2.59 | +8.0%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-02  | Precious Achiuwa PTS over 9.5 (10+)         | SAC @ PHX | draftkings   |   2.81 | +7.3%  | 1.0%          | lost     |            -1    |                          -1.01 |
| 2026-12-02  | Landry Shamet PTS over 9.5 (10+)            | NYK @ MIL | pointsbetau  |   2    | +6.8%  | 1.7%          | won      |             1    |                           1.7  |
| 2026-12-02  | Isaiah Joe PTS under 16.5                   | MEM @ DET | neds         |   1.94 | +6.4%  | 1.7%          | won      |             0.94 |                           1.59 |
| 2026-12-01  | Scoot Henderson AST over 3.5 (4+)           | MIN @ POR | draftkings   |   3.89 | +8.2%  | 0.7%          | lost     |            -1    |                          -0.71 |
| 2026-12-01  | Scoot Henderson PA over 19.5 (20+)          | MIN @ POR | draftkings   |   3.1  | +6.4%  | 0.8%          | lost     |            -1    |                          -0.76 |
| 2026-12-01  | Reed Sheppard PA under 15.5                 | TOR @ HOU | draftkings   |   1.79 | +6.3%  | 2.0%          | won      |             0.79 |                           1.58 |
| 2026-12-01  | Jrue Holiday PTS over 13.5 (14+)            | MIN @ POR | pointsbetau  |   1.95 | +5.7%  | 1.5%          | lost     |            -1    |                          -1.5  |
| 2026-12-01  | Tyrese Proctor AST under 3.5                | IND @ CLE | draftkings   |   2.23 | +5.4%  | 1.1%          | won      |             1.23 |                           1.34 |
| 2026-11-30  | Jake LaRavia REB over 1.5 (2+)              | LAL @ HOU | draftkings   |   2.53 | +20.1% | 2.0%          | won      |             1.53 |                           3.06 |
| 2026-11-30  | Duncan Robinson PA over 19.5 (20+)          | DEN @ DET | draftkings   |   3.9  | +11.8% | 1.0%          | lost     |            -1    |                          -1.01 |
| 2026-11-30  | Marvin Bagley III PTS over 6.5 (7+)         | DEN @ DET | tab          |   1.85 | +9.1%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-30  | Quentin Grimes PRA under 19.5               | LAL @ HOU | draftkings   |   1.93 | +8.3%  | 2.0%          | won      |             0.93 |                           1.86 |
| 2026-11-30  | Quentin Grimes PA under 16.5                | LAL @ HOU | draftkings   |   1.87 | +7.3%  | 2.0%          | won      |             0.87 |                           1.74 |
| 2026-11-30  | Brayden Burries REB over 7.5 (8+)           | SAS @ MIL | draftkings   |   3.71 | +7.3%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-11-30  | Shai Gilgeous-Alexander PTS over 34.5 (35+) | OKC @ BKN | draftkings   |   3.23 | +7.3%  | 0.8%          | lost     |            -1    |                          -0.82 |
| 2026-11-30  | Quentin Grimes PA under 17.5                | LAL @ HOU | draftkings   |   1.81 | +7.2%  | 2.0%          | won      |             0.81 |                           1.62 |
| 2026-11-30  | Duncan Robinson PR over 19.5 (20+)          | DEN @ DET | draftkings   |   3.59 | +7.2%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-11-30  | Quentin Grimes PRA under 20.5               | LAL @ HOU | draftkings   |   1.83 | +7.2%  | 2.0%          | won      |             0.83 |                           1.66 |
| 2026-11-30  | Quentin Grimes PTS under 13.5               | LAL @ HOU | draftkings   |   1.9  | +6.9%  | 1.9%          | won      |             0.9  |                           1.72 |

</details>

## Not on Sportsbet (EV ≥ 5%, odds ≤ 4)

TODAY.md's "not on Sportsbet" table: bets that meet the best-bets rules (EV ≥ 5%, odds ≤ 4, no news flag), but in a market Sportsbet doesn't list (bookie_markets.json), so only other books have them. Final pre-tip list at the price shown then.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |      4 |     4 |             7.94 |          198.5 |                   3.6 |                                  5.76 |                  160   |
| Last 30 days |     16 |     9 |             5.79 |           36.2 |                  19.8 |                                  4.38 |                   22.1 |
| Whole season |     25 |    12 |             3.09 |           12.4 |                  32   |                                  1.29 |                    4   |

<details><summary>Every not-on-Sportsbet bet (25)</summary>

| date (US)   | bet                                 | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-17  | Andrew Nembhard AST over 8.5 (9+)   | POR @ IND | draftkings  |   3.87 | +6.2%  | 0.5%          | won      |             2.87 |                           1.55 |
| 2026-12-13  | Andrew Nembhard AST over 8.5 (9+)   | DET @ IND | draftkings  |   3.92 | +5.9%  | 0.5%          | won      |             2.92 |                           1.46 |
| 2026-12-13  | Allen Graves PTS under 7.5          | TOR @ OKC | pointsbetau |   2.05 | +5.5%  | 1.3%          | won      |             1.05 |                           1.38 |
| 2026-12-12  | Dominick Barlow PTS under 7.5       | ORL @ PHI | pointsbetau |   2.1  | +5.5%  | 1.2%          | won      |             1.1  |                           1.38 |
| 2026-12-10  | Kris Dunn PTS over 5.5 (6+)         | HOU @ LAC | draftkings  |   2.37 | +6.7%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-08  | Baylor Scheierman PTS over 5.5 (6+) | BOS @ ATL | draftkings  |   2.54 | +8.6%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-07  | Noah Clowney PTS over 11.5 (12+)    | BKN @ CHI | draftkings  |   3.77 | +5.1%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-02  | Goga Bitadze PTS under 5.5          | ORL @ DAL | draftkings  |   2.06 | +5.6%  | 1.3%          | won      |             1.06 |                           1.41 |
| 2026-11-27  | Joan Beringer PTS over 5.5 (6+)     | MEM @ MIN | tab         |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-11-21  | Caleb Martin PTS under 6.5          | LAC @ DAL | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-11-20  | Danny Wolf PTS over 5.5 (6+)        | ORL @ BKN | tab         |   1.85 | +8.4%  | 2.0%          | won      |             0.85 |                           1.7  |
| 2026-11-20  | Marcus Smart PTS over 5.5 (6+)      | HOU @ DEN | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-11-19  | Isaiah Stewart PTS under 9.5        | GSW @ MEM | draftkings  |   1.99 | +5.9%  | 1.5%          | won      |             0.99 |                           1.47 |
| 2026-11-19  | Bones Hyland PTS under 8.5          | NYK @ MIN | tab         |   2    | +5.7%  | 1.4%          | won      |             1    |                           1.42 |
| 2026-11-18  | Jake LaRavia PTS over 7.5 (8+)      | UTA @ LAL | draftkings  |   2.79 | +9.7%  | 1.4%          | lost     |            -1    |                          -1.36 |
| 2026-11-18  | Josh Green PTS under 4.5            | UTA @ LAL | draftkings  |   1.93 | +5.3%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-11-14  | Yves Missi PTS under 5.5            | DEN @ NOP | draftkings  |   2.2  | +8.1%  | 1.7%          | won      |             1.2  |                           2.02 |
| 2026-11-11  | Gui Santos PTS over 7.5 (8+)        | GSW @ HOU | draftkings  |   2.67 | +22.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-10  | Bennett Stirtz PTS over 6.5 (7+)    | OKC @ POR | pointsbetau |   2.05 | +5.3%  | 1.3%          | won      |             1.05 |                           1.32 |
| 2026-11-09  | Ryan Kalkbrenner PTS under 7.5      | CLE @ CHA | draftkings  |   1.99 | +5.6%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-11-01  | Keon Ellis PTS over 6.5 (7+)        | BKN @ IND | pointsbetau |   2.05 | +7.6%  | 1.8%          | lost     |            -1    |                          -1.82 |
| 2026-10-31  | Jrue Holiday AST over 6.5 (7+)      | POR @ UTA | draftkings  |   3.61 | +6.2%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-10-31  | Julian Champagnie PTS under 10.5    | MIN @ SAS | tab         |   2    | +5.7%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-10-30  | Leonard Miller PTS under 8.5        | CHI @ BOS | pointsbetau |   2.05 | +5.9%  | 1.4%          | won      |             1.05 |                           1.47 |
| 2026-10-29  | Derik Queen PR over 24.5 (25+)      | SAC @ NOP | draftkings  |   3.58 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.64 |

</details>

## Best bets: any time in the day (secondary)

**Any time in the day.** Every bet that showed in the table at any point, graded at the first price it showed at. Bets that dropped off before tip (news, price moves) count here.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |   avg CLV % |   beat closing % |   bets with an Aussie close |   avg CLV vs Aussie close % |   beat Aussie close % |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|------------:|-----------------:|----------------------------:|----------------------------:|----------------------:|
| Last 7 days  |     36 |    16 |            11.19 |           31.1 |                  23.8 |                                  1.43 |                    6   |        -2   |             33.3 |                           9 |                         5.1 |                  66.7 |
| Last 30 days |    122 |    53 |             3.01 |            2.5 |                 104.9 |                                  3.62 |                    3.5 |         1   |             48.4 |                          53 |                         4.6 |                  52.8 |
| Whole season |    230 |    95 |             3.67 |            1.6 |                 184.3 |                                  1.7  |                    0.9 |         2.2 |             51.3 |                          96 |                         5.3 |                  54.2 |

<details><summary>Every bet that showed at any time (odds = first price shown) (230)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-16  | MIN to win                                | LAL @ MIN | draftkings  |   1.9  | +15.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-16  | Kevin Huerter PRA over 19.5 (20+)         | PHX @ DET | draftkings  |   3.76 | +13.5% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Scottie Barnes AST over 7.5 (8+)          | SAS @ TOR | draftkings  |   3.51 | +9.7%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-16  | Neemias Queta REB over 9.5 (10+)          | WAS @ BOS | draftkings  |   3.38 | +9.4%  | 0.8%          | won      |             2.38 |                           1.95 |
| 2026-12-16  | TOR to win                                | SAS @ TOR | draftkings  |   2.2  | +7.0%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-16  | Saddiq Bey PRA over 19.5 (20+)            | NYK @ NOP | draftkings  |   3.76 | +6.9%  | 0.6%          | won      |             2.76 |                           1.71 |
| 2026-12-16  | Kevin Durant AST over 5.5 (6+)            | MIL @ HOU | draftkings  |   3.72 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-16  | Jayson Tatum REB over 9.5 (10+)           | WAS @ BOS | draftkings  |   3.57 | +5.7%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-16  | Tari Eason PR over 19.5 (20+)             | MIL @ HOU | draftkings  |   3.91 | +5.0%  | 0.4%          | won      |             2.91 |                           1.28 |
| 2026-12-16  | Daniss Jenkins PRA over 29.5 (30+)        | PHX @ DET | draftkings  |   3.37 | +4.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-16  | Anthony Davis AST over 3.5 (4+)           | WAS @ BOS | draftkings  |   3.99 | +4.1%  | 0.4%          | lost     |            -1    |                          -0.37 |
| 2026-12-16  | Ayo Dosunmu AST over 5.5 (6+)             | LAL @ MIN | draftkings  |   3.97 | +3.8%  | 0.3%          | lost     |            -1    |                          -0.34 |
| 2026-12-16  | Yves Missi PTS over 4.5 (5+)              | NYK @ NOP | draftkings  |   2.28 | +1.4%  | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-16  | Jabari Smith Jr. PTS over 13.5 (14+)      | MIL @ HOU | draftkings  |   1.98 | -0.5%  | 0.0%          | won      |             0.98 |                           0    |
| 2026-12-16  | BKN to win                                | DAL @ BKN | draftkings  |   2.59 | -2.5%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-16  | Kevin Huerter PTS over 9.5 (10+)          | PHX @ DET | draftkings  |   2.06 | -5.1%  | 0.0%          | won      |             1.06 |                           0    |
| 2026-12-14  | Egor Demin AST over 3.5 (4+)              | BKN @ DET | draftkings  |   3.87 | +8.7%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-14  | Jalen Green PTS under 13.5                | NOP @ LAL | pointsbetau |   2.1  | +8.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-14  | Anthony Davis AST over 3.5 (4+)           | WAS @ BOS | draftkings  |   3.48 | +7.5%  | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-14  | Steven Adams REB over 7.5 (8+)            | NYK @ HOU | draftkings  |   3.8  | +6.1%  | 0.5%          | won      |             2.8  |                           1.51 |
| 2026-12-14  | Bones Hyland PTS over 19.5 (20+)          | MIN @ UTA | draftkings  |   3.66 | +5.4%  | 0.5%          | won      |             2.66 |                           1.36 |
| 2026-12-14  | Kel'el Ware PTS under 14.5                | MIL @ DAL | pointsbetau |   2    | +5.2%  | 1.3%          | won      |             1    |                           1.3  |
| 2026-12-14  | Baylor Scheierman PR over 19.5 (20+)      | WAS @ BOS | draftkings  |   3.9  | +5.2%  | 0.4%          | won      |             2.9  |                           1.3  |
| 2026-12-14  | Tari Eason PRA over 24.5 (25+)            | NYK @ HOU | draftkings  |   3.59 | +5.0%  | 0.5%          | won      |             2.59 |                           1.24 |
| 2026-12-14  | Pelle Larsson PTS under 10.5              | MIA @ CHI | pointsbetau |   2.05 | +4.5%  | 1.1%          | won      |             1.05 |                           1.13 |
| 2026-12-14  | Anthony Davis PRA over 39.5 (40+)         | WAS @ BOS | draftkings  |   3.81 | +2.8%  | 0.3%          | lost     |            -1    |                          -0.26 |
| 2026-12-14  | Sam Hauser REB over 5.5 (6+)              | WAS @ BOS | draftkings  |   3.87 | +2.3%  | 0.2%          | lost     |            -1    |                          -0.19 |
| 2026-12-14  | CHI to win                                | MIA @ CHI | draftkings  |   3.68 | -0.5%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-14  | BOS to win                                | WAS @ BOS | draftkings  |   1.38 | -2.1%  | 0.0%          | won      |             0.38 |                           0    |
| 2026-12-14  | Luguentz Dort PTS over 9.5 (10+)          | ATL @ PHX | sportsbet   |   2.05 | -2.2%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-14  | Jabari Smith Jr. REB over 7.5 (8+)        | NYK @ HOU | draftkings  |   3.95 | -2.7%  | 0.0%          | won      |             2.95 |                           0    |
| 2026-12-13  | LAC to win                                | LAC @ SAS | draftkings  |   3.84 | +27.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-13  | IND to win                                | DET @ IND | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.74 |
| 2026-12-13  | Precious Achiuwa PTS over 11.5 (12+)      | NOP @ SAC | draftkings  |   2.84 | +6.2%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-13  | Jared McCain PTS over 14.5 (15+)          | TOR @ OKC | draftkings  |   2.08 | +5.2%  | 1.2%          | won      |             1.08 |                           1.29 |
| 2026-12-13  | Kevin Durant PA over 29.5 (30+)           | HOU @ CHI | draftkings  |   3.72 | +0.6%  | 0.1%          | won      |             2.72 |                           0.16 |
| 2026-12-10  | Precious Achiuwa PTS over 9.5 (10+)       | MIN @ SAC | draftkings  |   2.6  | +30.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-10  | Zaccharie Risacher PTS under 7.5          | POR @ DAL | pointsbetau |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.47 |
| 2026-12-10  | Terrence Shannon Jr. PA over 24.5 (25+)   | MIN @ SAC | draftkings  |   3.71 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-10  | Derrick Jones Jr. PTS over 8.5 (9+)       | HOU @ LAC | pointsbetau |   2.05 | +5.7%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-10  | Kevin Huerter PTS over 10.5 (11+)         | DET @ PHI | pointsbetau |   2.05 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-10  | Andrew Nembhard PA over 24.5 (25+)        | IND @ WAS | draftkings  |   3.8  | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-10  | Ja Morant PRA over 34.5 (35+)             | POR @ DAL | draftkings  |   3.48 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-10  | Evan Mobley PTS over 12.5 (13+)           | CLE @ MIA | pointsbetau |   2.05 | +4.3%  | 1.0%          | lost     |            -1    |                          -1.02 |
| 2026-12-10  | Alex Sarr PTS over 8.5 (9+)               | IND @ WAS | pointsbetau |   1.95 | +4.1%  | 1.1%          | lost     |            -1    |                          -1.08 |
| 2026-12-10  | Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ PHX | draftkings  |   3.91 | +3.5%  | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-07  | MIA to win                                | MIA @ IND | draftkings  |   2.43 | -6.1%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-06  | Amen Thompson PTS over 17.5 (18+)         | PHX @ HOU | draftkings  |   2.26 | +9.5%  | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-12-06  | MIN to win                                | LAC @ MIN | draftkings  |   1.46 | +6.6%  | 2.0%          | won      |             0.46 |                           0.92 |
| 2026-12-06  | Trey Lyles PTS over 7.5 (8+)              | LAC @ MIN | tab         |   1.85 | +6.4%  | 1.9%          | won      |             0.85 |                           1.61 |
| 2026-12-06  | De'Andre Hunter PTS under 15.5            | SAC @ DEN | tab         |   1.95 | +4.9%  | 1.3%          | lost     |            -1    |                          -1.29 |
| 2026-12-06  | Brandon Ingram PTS under 19.5             | LAC @ MIN | betright    |   1.92 | +4.3%  | 1.2%          | lost     |            -1    |                          -1.17 |
| 2026-12-06  | James Harden PA over 29.5 (30+)           | ORL @ CLE | draftkings  |   3.75 | +3.7%  | 0.4%          | lost     |            -1    |                          -0.35 |
| 2026-12-06  | LAL to win                                | LAL @ OKC | draftkings  |   2.03 | -2.6%  | 0.0%          | won      |             1.03 |                           0    |
| 2026-12-06  | Donovan Mitchell STL over 1.5 (2+)        | ORL @ CLE | draftkings  |   2.17 | -3.8%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-06  | LAC to win                                | LAC @ MIN | draftkings  |   3.71 | -24.2% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-05  | Robert Williams III PTS over 4.5 (5+)     | MEM @ POR | unibet      |   1.94 | +6.8%  | 1.8%          | lost     |            -1    |                          -1.79 |
| 2026-12-05  | Robert Williams III REB over 7.5 (8+)     | MEM @ POR | draftkings  |   3.58 | +5.0%  | 0.5%          | won      |             2.58 |                           1.26 |
| 2026-12-05  | Paul George PTS under 17.5                | BOS @ DET | pointsbetau |   2.05 | +4.4%  | 1.0%          | won      |             1.05 |                           1.09 |
| 2026-12-03  | Scoot Henderson AST over 3.5 (4+)         | UTA @ POR | draftkings  |   3.67 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-02  | NYK to win                                | NYK @ MIL | draftkings  |   1.49 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-02  | Landry Shamet PTS over 9.5 (10+)          | NYK @ MIL | pointsbetau |   2    | +6.8%  | 1.7%          | won      |             1    |                           1.7  |
| 2026-12-02  | Luguentz Dort PTS over 9.5 (10+)          | IND @ ATL | draftkings  |   2.08 | +6.6%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-02  | Brook Lopez PTS over 11.5 (12+)           | MIN @ LAC | tab         |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.48 |
| 2026-12-02  | Derrick Jones Jr. PTS over 9.5 (10+)      | MIN @ LAC | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.44 |
| 2026-12-02  | Precious Achiuwa PRA over 19.5 (20+)      | SAC @ PHX | draftkings  |   3.67 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-02  | Ivica Zubac PTS under 13.5                | IND @ ATL | draftkings  |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.28 |
| 2026-12-02  | Precious Achiuwa PTS over 8.5 (9+)        | SAC @ PHX | draftkings  |   2.02 | +4.4%  | 1.1%          | lost     |            -1    |                          -1.09 |
| 2026-12-02  | PHI to win                                | DEN @ PHI | draftkings  |   3.35 | -2.5%  | 0.0%          | won      |             2.35 |                           0    |
| 2026-12-02  | DET to win                                | MEM @ DET | draftkings  |   1.65 | -4.7%  | 0.0%          | won      |             0.65 |                           0    |
| 2026-12-01  | MIN to win                                | MIN @ POR | draftkings  |   2.45 | +11.1% | 1.8%          | won      |             1.45 |                           2.68 |
| 2026-12-01  | Buddy Hield PTS under 13.5                | NYK @ CHI | unibet      |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-12-01  | Tyrese Haliburton PTS over 13.5 (14+)     | IND @ CLE | pointsbetau |   2.1  | +3.3%  | 0.8%          | lost     |            -1    |                          -0.75 |
| 2026-12-01  | Keyonte George AST over 7.5 (8+)          | UTA @ GSW | draftkings  |   3.9  | +1.7%  | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-01  | Rudy Gobert PA over 10.5 (11+)            | MIN @ POR | draftkings  |   2    | -2.0%  | 0.0%          | won      |             1    |                           0    |
| 2026-12-01  | Jaden McDaniels STL over 1.5 (2+)         | MIN @ POR | draftkings  |   2.21 | -4.6%  | 0.0%          | won      |             1.21 |                           0    |
| 2026-12-01  | ATL to win                                | ATL @ MIA | draftkings  |   2.26 | -4.6%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-01  | CLE to win                                | IND @ CLE | draftkings  |   1.83 | -4.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-11-30  | John Collins PTS over 11.5 (12+)          | DEN @ DET | tab         |   1.8  | +8.8%  | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-30  | Neemias Queta PTS over 11.5 (12+)         | BOS @ DAL | draftkings  |   2.21 | +7.3%  | 1.5%          | won      |             1.21 |                           1.84 |
| 2026-11-30  | Cameron Johnson AST over 3.5 (4+)         | DEN @ DET | draftkings  |   3.95 | +4.0%  | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-11-30  | BOS to win                                | BOS @ DAL | draftkings  |   1.83 | -3.3%  | 0.0%          | won      |             0.83 |                           0    |
| 2026-11-30  | SAS to win                                | SAS @ MIL | draftkings  |   1.29 | -3.9%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-11-29  | Jordan Poole PTS over 11.5 (12+)          | NOP @ POR | draftkings  |   2.25 | +11.8% | 2.0%          | won      |             1.25 |                           2.5  |
| 2026-11-29  | Donovan Clingan PTS over 11.5 (12+)       | NOP @ POR | draftkings  |   1.98 | +6.8%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-11-28  | CHI to win                                | IND @ CHI | draftkings  |   2.2  | +5.7%  | 1.2%          | won      |             1.2  |                           1.43 |
| 2026-11-28  | Wendell Carter Jr. PTS over 11.5 (12+)    | ORL @ WAS | draftkings  |   2    | +2.2%  | 0.6%          | won      |             1    |                           0.58 |
| 2026-11-28  | WAS to win                                | ORL @ WAS | draftkings  |   2.64 | -3.9%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-11-27  | Brice Sensabaugh PTS over 11.5 (12+)      | DEN @ UTA | draftkings  |   2.38 | +8.4%  | 1.5%          | won      |             1.38 |                           2.11 |
| 2026-11-27  | Rudy Gobert PTS over 8.5 (9+)             | MEM @ MIN | pointsbetau |   2.05 | +5.1%  | 1.2%          | won      |             1.05 |                           1.28 |
| 2026-11-27  | Zaccharie Risacher PTS under 9.5          | DAL @ PHX | draftkings  |   2.01 | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-11-25  | CLE to win                                | CLE @ NYK | draftkings  |   2.45 | +14.8% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-25  | Tre Jones PTS over 11.5 (12+)             | CHI @ CHA | tab         |   2    | +6.8%  | 1.7%          | lost     |            -1    |                          -1.7  |
| 2026-11-25  | Jose Alvarado PTS over 7.5 (8+)           | CLE @ NYK | draftkings  |   2.59 | +6.4%  | 1.0%          | won      |             1.59 |                           1.61 |
| 2026-11-25  | Alperen Sengun REB over 8.5 (9+)          | PHX @ HOU | draftkings  |   2.08 | -4.3%  | 0.0%          | won      |             1.08 |                           0    |
| 2026-11-25  | PHI to win                                | MIA @ PHI | draftkings  |   2.06 | -6.1%  | 0.0%          | won      |             1.06 |                           0    |
| 2026-11-24  | DET to win                                | DET @ ORL | draftkings  |   2.19 | +22.1% | 2.0%          | won      |             1.19 |                           2.38 |
| 2026-11-24  | John Collins PTS over 10.5 (11+)          | DET @ ORL | sportsbet   |   2.05 | +6.3%  | 1.5%          | won      |             1.05 |                           1.56 |
| 2026-11-24  | Zaccharie Risacher PTS over 7.5 (8+)      | DAL @ DEN | pointsbetau |   2    | +2.6%  | 0.7%          | won      |             1    |                           0.65 |
| 2026-11-23  | SAS to win                                | SAS @ SAC | draftkings  |   1.32 | +9.4%  | 2.0%          | won      |             0.32 |                           0.64 |

</details>

CLV vs Aussie close uses the Australian books' own closing prices (Sportsbet, TAB, PointsBet and others, margin removed, averaged) for the same bet, where they priced it. That's the market you bet into, so it's the more relevant test; Aussie books often only list points props, so coverage is partial.

CLV (closing-line value) compares the price taken with the final no-vig market price before tip. Positive CLV over a few hundred bets is the earliest reliable sign of a real edge; ROI swings for months.

## Best player props per game (main lines)

The "Best player props" box in each game's section of TODAY.md: every main-line prop with positive EV, no news flag and offered at Sportsbet, as listed on the last update before tip, graded at the price shown then. These include edges under 5%, so expect a thinner margin than best bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    180 |   104 |            25.79 |           14.3 |                  68.2 |                                 15.82 |                   23.2 |
| Last 30 days |    697 |   361 |            16.86 |            2.4 |                 279.4 |                                  9.51 |                    3.4 |
| Whole season |   1130 |   566 |            -8.81 |           -0.8 |                 449   |                                  8.45 |                    1.9 |

<details><summary>Every graded game prop (1130)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV    | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-17  | Corey Kispert PTS over 9.5 (10+)          | ATL @ DEN | pointsbetau |   1.95 | +3.3% | 0.9%          | won      |             0.95 |                           0.81 |
| 2026-12-17  | Luguentz Dort PTS under 10.5              | ATL @ DEN | draftkings  |   2.01 | +2.6% | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-17  | Tyrese Maxey PTS under 23.5               | DAL @ PHI | unibet      |   1.88 | +2.1% | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-17  | DeMar DeRozan PTS under 11.5              | ATL @ DEN | draftkings  |   1.97 | +1.2% | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-17  | Sidy Cissoko PTS over 7.5 (8+)            | POR @ IND | pointsbetau |   2.1  | +1.0% | 0.2%          | won      |             1.1  |                           0.26 |
| 2026-12-17  | Naji Marshall PTS over 12.5 (13+)         | DAL @ PHI | unibet      |   2.04 | +1.0% | 0.2%          | won      |             1.04 |                           0.25 |
| 2026-12-17  | Luguentz Dort PTS under 11.5              | ATL @ DEN | betright    |   1.8  | +1.0% | 0.3%          | won      |             0.8  |                           0.24 |
| 2026-12-17  | Daniel Gafford 3PM over 0.5 (1+)          | DAL @ PHI | draftkings  |   3.97 | +0.7% | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-17  | Onyeka Okongwu PTS over 14.5 (15+)        | ATL @ DEN | betright    |   1.86 | +0.4% | 0.1%          | won      |             0.86 |                           0.09 |
| 2026-12-17  | Nikola Jokic PTS under 26.5               | ATL @ DEN | unibet      |   1.87 | +0.3% | 0.1%          | lost     |            -1    |                          -0.08 |
| 2026-12-17  | Luguentz Dort 3PM under 1.5               | ATL @ DEN | draftkings  |   2.24 | +0.2% | 0.1%          | won      |             1.24 |                           0.06 |
| 2026-12-17  | Andrew Nembhard AST over 6.5 (7+)         | POR @ IND | draftkings  |   1.93 | +0.2% | 0.1%          | won      |             0.93 |                           0.06 |
| 2026-12-17  | Santi Aldama PTS over 6.5 (7+)            | DAL @ PHI | neds        |   1.88 | +0.1% | 0.0%          | won      |             0.88 |                           0.04 |
| 2026-12-17  | Dyson Daniels RA under 15.5               | ATL @ DEN | draftkings  |   1.94 | +0.0% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-16  | Kevin Huerter PTS over 9.5 (10+)          | PHX @ DET | pointsbetau |   2    | +6.9% | 1.7%          | won      |             1    |                           1.72 |
| 2026-12-16  | Walker Kessler PTS under 11.5             | LAL @ MIN | sportsbet   |   1.96 | +4.1% | 1.1%          | won      |             0.96 |                           1.04 |
| 2026-12-16  | Jalen Duren PTS under 12.5                | PHX @ DET | sportsbet   |   1.96 | +3.3% | 0.9%          | won      |             0.96 |                           0.84 |
| 2026-12-16  | RJ Barrett PTS over 16.5 (17+)            | SAS @ TOR | pointsbetau |   1.87 | +3.2% | 0.9%          | won      |             0.87 |                           0.81 |
| 2026-12-16  | Egor Demin PTS over 8.5 (9+)              | DAL @ BKN | sportsbet   |   2    | +2.7% | 0.7%          | won      |             1    |                           0.67 |
| 2026-12-16  | Jalen Duren PTS under 13.5                | PHX @ DET | draftkings  |   1.93 | +2.6% | 0.7%          | won      |             0.93 |                           0.64 |
| 2026-12-16  | Jamal Shead PTS over 6.5 (7+)             | SAS @ TOR | pointsbetau |   2    | +2.5% | 0.6%          | lost     |            -1    |                          -0.63 |
| 2026-12-16  | Andrew Nembhard PTS over 12.5 (13+)       | GSW @ IND | sportsbet   |   1.96 | +2.4% | 0.6%          | lost     |            -1    |                          -0.63 |
| 2026-12-16  | Dylan Harper PTS under 18.5               | SAS @ TOR | betright    |   1.92 | +2.3% | 0.6%          | won      |             0.92 |                           0.57 |
| 2026-12-16  | Brandon Williams PTS over 10.5 (11+)      | GSW @ IND | sportsbet   |   1.96 | +2.2% | 0.6%          | won      |             0.96 |                           0.56 |
| 2026-12-16  | Tari Eason PTS over 9.5 (10+)             | MIL @ HOU | draftkings  |   2.02 | +2.1% | 0.5%          | won      |             1.02 |                           0.53 |
| 2026-12-16  | Charles Bassey PTS under 10.5             | GSW @ IND | draftkings  |   1.93 | +2.1% | 0.6%          | won      |             0.93 |                           0.52 |
| 2026-12-16  | Keegan Murray PTS under 11.5              | SAC @ OKC | draftkings  |   1.99 | +2.0% | 0.5%          | won      |             0.99 |                           0.5  |
| 2026-12-16  | Kel'el Ware PTS over 13.5 (14+)           | MIL @ HOU | draftkings  |   1.99 | +1.9% | 0.5%          | lost     |            -1    |                          -0.48 |
| 2026-12-16  | Quentin Grimes PTS over 9.5 (10+)         | LAL @ MIN | draftkings  |   1.99 | +1.8% | 0.5%          | won      |             0.99 |                           0.46 |
| 2026-12-16  | Naji Marshall PTS over 8.5 (9+)           | DAL @ BKN | sportsbet   |   2.02 | +1.8% | 0.4%          | won      |             1.02 |                           0.45 |
| 2026-12-16  | Jaylen Wells PTS over 9.5 (10+)           | MIA @ MEM | sportsbet   |   2    | +1.7% | 0.4%          | won      |             1    |                           0.43 |
| 2026-12-16  | Daniss Jenkins PTS over 16.5 (17+)        | PHX @ DET | draftkings  |   1.97 | +1.6% | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-16  | Aaron Nesmith AST over 2.5 (3+)           | GSW @ IND | draftkings  |   2.43 | +1.5% | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-16  | Yves Missi PTS over 4.5 (5+)              | NYK @ NOP | draftkings  |   2.19 | +1.4% | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-16  | Jalen Suggs PTS under 14.5                | CLE @ ORL | draftkings  |   1.92 | +1.4% | 0.4%          | won      |             0.92 |                           0.35 |
| 2026-12-16  | Victor Wembanyama BLK under 2.5           | SAS @ TOR | draftkings  |   2.32 | +1.3% | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-16  | Allen Graves 3PM under 0.5                | SAS @ TOR | draftkings  |   2.78 | +1.2% | 0.2%          | won      |             1.78 |                           0.3  |
| 2026-12-16  | Ja'Kobe Walter PTS over 9.5 (10+)         | SAS @ TOR | betright    |   1.96 | +1.2% | 0.3%          | won      |             0.96 |                           0.3  |
| 2026-12-16  | Mikel Brown Jr. PTS under 16.5            | DAL @ BKN | betright    |   1.83 | +1.1% | 0.3%          | lost     |            -1    |                          -0.33 |
| 2026-12-16  | Tari Eason PTS over 8.5 (9+)              | MIL @ HOU | pointsbetau |   1.8  | +1.0% | 0.3%          | won      |             0.8  |                           0.25 |
| 2026-12-16  | Tre Jones PTS under 12.5                  | UTA @ CHI | draftkings  |   1.88 | +0.9% | 0.3%          | lost     |            -1    |                          -0.26 |
| 2026-12-16  | AJ Dybantsa PTS under 16.5                | WAS @ BOS | sportsbet   |   1.96 | +0.9% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-16  | Kevin Durant RA over 9.5 (10+)            | MIL @ HOU | draftkings  |   2.12 | +0.8% | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-16  | Fred VanVleet PTS over 10.5 (11+)         | MIL @ HOU | sportsbet   |   1.88 | +0.8% | 0.2%          | won      |             0.88 |                           0.2  |
| 2026-12-16  | Obi Toppin AST over 1.5 (2+)              | GSW @ IND | draftkings  |   2.46 | +0.8% | 0.1%          | won      |             1.46 |                           0.19 |
| 2026-12-16  | Daniel Gafford 3PM over 0.5 (1+)          | DAL @ BKN | draftkings  |   3.91 | +0.7% | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-16  | Oso Ighodaro REB over 4.5 (5+)            | PHX @ DET | draftkings  |   2.09 | +0.7% | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-16  | Brandin Podziemski PTS over 16.5 (17+)    | GSW @ IND | betright    |   1.96 | +0.7% | 0.2%          | won      |             0.96 |                           0.16 |
| 2026-12-16  | Mikel Brown Jr. PTS under 15.5            | DAL @ BKN | draftkings  |   1.95 | +0.6% | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-16  | Zach Edey PTS under 9.5                   | MIA @ MEM | draftkings  |   2.05 | +0.5% | 0.1%          | won      |             1.05 |                           0.14 |
| 2026-12-16  | Zach LaVine PTS under 17.5                | SAC @ OKC | betright    |   1.85 | +0.5% | 0.1%          | won      |             0.85 |                           0.13 |
| 2026-12-16  | Santi Aldama PTS under 7.5                | DAL @ BKN | draftkings  |   1.97 | +0.5% | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-16  | Anthony Davis AST over 2.5 (3+)           | WAS @ BOS | draftkings  |   2.15 | +0.4% | 0.1%          | won      |             1.15 |                           0.11 |
| 2026-12-16  | Sam Hauser PTS under 7.5                  | WAS @ BOS | draftkings  |   1.98 | +0.4% | 0.1%          | lost     |            -1    |                          -0.11 |
| 2026-12-16  | Oso Ighodaro PTS over 4.5 (5+)            | PHX @ DET | draftkings  |   1.88 | +0.4% | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-16  | Keegan Murray PRA under 18.5              | SAC @ OKC | draftkings  |   1.97 | +0.4% | 0.1%          | won      |             0.97 |                           0.1  |
| 2026-12-16  | Darius Garland PTS under 19.5             | LAC @ CHA | betright    |   1.88 | +0.4% | 0.1%          | won      |             0.88 |                           0.09 |
| 2026-12-16  | Peyton Watson PTS under 9.5               | CLE @ ORL | betright    |   2.05 | +0.3% | 0.1%          | won      |             1.05 |                           0.08 |
| 2026-12-16  | Shai Gilgeous-Alexander AST over 5.5 (6+) | SAC @ OKC | draftkings  |   2.03 | +0.3% | 0.1%          | lost     |            -1    |                          -0.07 |
| 2026-12-16  | Amen Thompson PTS over 15.5 (16+)         | MIL @ HOU | betright    |   1.91 | +0.3% | 0.1%          | lost     |            -1    |                          -0.08 |
| 2026-12-16  | Oso Ighodaro RA over 6.5 (7+)             | PHX @ DET | draftkings  |   1.97 | +0.2% | 0.1%          | won      |             0.97 |                           0.05 |
| 2026-12-16  | Max Strus RA under 6.5                    | LAC @ CHA | draftkings  |   1.97 | +0.2% | 0.1%          | won      |             0.97 |                           0.05 |
| 2026-12-16  | Rui Hachimura PTS under 12.5              | LAC @ CHA | draftkings  |   1.99 | +0.2% | 0.0%          | won      |             0.99 |                           0.04 |
| 2026-12-16  | Andrew Nembhard PA over 19.5 (20+)        | GSW @ IND | draftkings  |   1.93 | +0.2% | 0.0%          | lost     |            -1    |                          -0.04 |
| 2026-12-16  | Noah Clowney PTS over 9.5 (10+)           | DAL @ BKN | draftkings  |   2.02 | +0.0% | 0.0%          | lost     |            -1    |                          -0.01 |
| 2026-12-16  | Miles Bridges PTS over 14.5 (15+)         | PHX @ DET | draftkings  |   2.02 | +0.0% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-15  | Carter Bryant PTS over 6.5 (7+)           | SAS @ CLE | unibet      |   1.92 | +1.5% | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-15  | Aaron Gordon PTS over 8.5 (9+)            | DEN @ POR | pointsbetau |   1.8  | +1.3% | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-15  | Toumani Camara PTS over 13.5 (14+)        | DEN @ POR | pointsbetau |   2    | +1.2% | 0.3%          | lost     |            -1    |                          -0.29 |
| 2026-12-15  | Peyton Watson PTS under 10.5              | SAS @ CLE | pointsbetau |   2    | +0.9% | 0.2%          | won      |             1    |                           0.23 |
| 2026-12-15  | Donovan Mitchell PTS under 25.5           | SAS @ CLE | betright    |   1.9  | +0.9% | 0.3%          | won      |             0.9  |                           0.23 |
| 2026-12-15  | Aaron Gordon PTS over 9.5 (10+)           | DEN @ POR | sportsbet   |   2    | +0.9% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-15  | Ja Morant PTS over 19.5 (20+)             | DEN @ POR | sportsbet   |   1.96 | +0.4% | 0.1%          | won      |             0.96 |                           0.1  |
| 2026-12-15  | Devin Vassell PTS over 13.5 (14+)         | SAS @ CLE | pointsbetau |   2    | +0.3% | 0.1%          | won      |             1    |                           0.08 |
| 2026-12-15  | Julian Champagnie 3PM under 2.5           | SAS @ CLE | draftkings  |   2.13 | +0.2% | 0.1%          | won      |             1.13 |                           0.06 |
| 2026-12-15  | Evan Mobley PTS over 14.5 (15+)           | SAS @ CLE | sportsbet   |   1.96 | +0.1% | 0.0%          | lost     |            -1    |                          -0.04 |
| 2026-12-14  | Jalen Green PTS under 13.5                | NOP @ LAL | pointsbetau |   2.1  | +8.0% | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-14  | Kel'el Ware PTS under 14.5                | MIL @ DAL | pointsbetau |   2    | +5.2% | 1.3%          | won      |             1    |                           1.3  |
| 2026-12-14  | Pelle Larsson PTS under 10.5              | MIA @ CHI | pointsbetau |   2.05 | +4.5% | 1.1%          | won      |             1.05 |                           1.13 |
| 2026-12-14  | Baylor Scheierman PTS over 9.5 (10+)      | WAS @ BOS | draftkings  |   2.02 | +4.0% | 1.0%          | won      |             1.02 |                           0.99 |
| 2026-12-14  | Bones Hyland PTS over 14.5 (15+)          | MIN @ UTA | sportsbet   |   1.96 | +3.6% | 0.9%          | won      |             0.96 |                           0.9  |
| 2026-12-14  | Collin Gillespie PTS under 10.5           | ATL @ PHX | draftkings  |   1.98 | +3.2% | 0.8%          | lost     |            -1    |                          -0.82 |
| 2026-12-14  | Darryn Peterson PTS under 14.5            | MIN @ UTA | sportsbet   |   1.96 | +3.1% | 0.8%          | won      |             0.96 |                           0.78 |
| 2026-12-14  | Coby White PTS under 20.5                 | TOR @ CHA | draftkings  |   1.93 | +2.9% | 0.8%          | lost     |            -1    |                          -0.76 |
| 2026-12-14  | Giannis Antetokounmpo PTS under 29.5      | MIA @ CHI | betright    |   2    | +2.9% | 0.7%          | won      |             1    |                           0.71 |
| 2026-12-14  | Naji Marshall PTS under 12.5              | MIL @ DAL | betright    |   1.9  | +2.5% | 0.7%          | won      |             0.9  |                           0.62 |
| 2026-12-14  | Karl-Anthony Towns PTS under 20.5         | NYK @ HOU | pointsbetau |   1.95 | +2.5% | 0.7%          | won      |             0.95 |                           0.62 |
| 2026-12-14  | Daniss Jenkins PTS over 14.5 (15+)        | BKN @ DET | pointsbetau |   1.83 | +2.4% | 0.7%          | won      |             0.83 |                           0.6  |
| 2026-12-14  | Stephen Curry PTS under 24.5              | GSW @ MEM | draftkings  |   1.93 | +2.3% | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-14  | Klay Thompson PTS under 13.5              | MIA @ CHI | draftkings  |   1.86 | +2.3% | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-14  | Draymond Green PTS over 4.5 (5+)          | GSW @ MEM | draftkings  |   2.02 | +2.3% | 0.6%          | won      |             1.02 |                           0.57 |
| 2026-12-14  | Sam Hauser PTS over 10.5 (11+)            | WAS @ BOS | pointsbetau |   2.05 | +2.0% | 0.5%          | won      |             1.05 |                           0.49 |
| 2026-12-14  | Yves Missi PTS over 4.5 (5+)              | NOP @ LAL | pointsbetau |   2.05 | +1.9% | 0.5%          | won      |             1.05 |                           0.49 |
| 2026-12-14  | Isaiah Joe PTS under 16.5                 | BKN @ DET | pointsbetau |   2    | +1.9% | 0.5%          | won      |             1    |                           0.47 |
| 2026-12-14  | Tyrese Maxey PTS under 23.5               | PHI @ ORL | betright    |   1.95 | +1.8% | 0.5%          | won      |             0.95 |                           0.46 |
| 2026-12-14  | Bilal Coulibaly PTS over 5.5 (6+)         | WAS @ BOS | sportsbet   |   1.9  | +1.8% | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-14  | Noah Clowney PTS over 8.5 (9+)            | BKN @ DET | pointsbetau |   1.9  | +1.7% | 0.5%          | won      |             0.9  |                           0.43 |
| 2026-12-14  | Hugo Gonzalez PTS over 5.5 (6+)           | WAS @ BOS | pointsbetau |   1.9  | +1.7% | 0.5%          | won      |             0.9  |                           0.41 |
| 2026-12-14  | Desmond Bane PTS over 19.5 (20+)          | PHI @ ORL | draftkings  |   1.97 | +1.6% | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-14  | Marcus Smart PTS over 10.5 (11+)          | NYK @ HOU | draftkings  |   2.02 | +1.4% | 0.3%          | lost     |            -1    |                          -0.33 |

</details>

## Day by day (last 30)

Sanity flags are the automatic checks on the day's last projections (see TODAY.md): a rising count means something in the inputs is going wrong.

| date       |   games |   players | minutes miss (model / last-10)   | points miss (model / last-10)   |   points lean | sanity flags         |
|:-----------|--------:|----------:|:---------------------------------|:--------------------------------|--------------:|:---------------------|
| 2026-12-17 |       3 |        55 | 6.31 / 7.33                      | 5.35 / 5.85                     |          0.82 | 0 (none)             |
| 2026-12-16 |      13 |       226 | 5.09 / 5.53                      | 4.76 / 4.97                     |          0.97 | 0 (none)             |
| 2026-12-15 |       2 |        29 | 2.56 / 4.46                      | 3.00 / 3.28                     |         -0.18 | 0 (none)             |
| 2026-12-14 |      11 |       191 | 4.87 / 5.53                      | 5.37 / 5.60                     |          0.46 | 0 (none)             |
| 2026-12-13 |       6 |        99 | 4.59 / 5.55                      | 4.79 / 5.00                     |          0.41 | 0 (none)             |
| 2026-12-12 |       8 |       136 | 4.55 / 5.16                      | 5.15 / 5.39                     |          0.7  | 0 (none)             |
| 2026-12-11 |       1 |        17 | 5.38 / 5.74                      | 4.75 / 5.53                     |          1.67 | 0 (none)             |
| 2026-12-10 |      13 |       229 | 4.28 / 4.65                      | 4.57 / 4.76                     |          0.32 | 0 (none)             |
| 2026-12-08 |       2 |        37 | 4.46 / 4.88                      | 3.74 / 3.75                     |          0.71 | 0 (none)             |
| 2026-12-07 |       4 |        71 | 4.88 / 5.28                      | 5.71 / 5.38                     |          0.62 | 0 (none)             |
| 2026-12-06 |       7 |       117 | 4.15 / 4.96                      | 4.78 / 5.11                     |          0.31 | 0 (none)             |
| 2026-12-05 |       2 |        35 | 4.27 / 5.52                      | 3.92 / 4.02                     |         -0.41 | 0 (none)             |
| 2026-12-04 |       2 |        37 | 5.68 / 6.61                      | 5.33 / 5.67                     |         -0.22 | 0 (none)             |
| 2026-12-03 |       3 |        51 | 3.79 / 4.38                      | 4.59 / 4.62                     |          0.08 | 0 (none)             |
| 2026-12-02 |      11 |       193 | 5.39 / 6.26                      | 5.49 / 5.78                     |          0.96 | 0 (none)             |
| 2026-12-01 |       8 |       141 | 3.99 / 4.88                      | 4.79 / 4.95                     |          0.67 | 0 (none)             |
| 2026-11-30 |       7 |       130 | 6.67 / 8.30                      | 5.41 / 6.12                     |          1.56 | 0 (none)             |
| 2026-11-29 |      10 |       175 | 3.74 / 4.22                      | 4.59 / 4.75                     |          0.4  | 0 (none)             |
| 2026-11-28 |       5 |        88 | 7.97 / 8.03                      | 6.39 / 6.24                     |          2.19 | 1 (player minutes 1) |
| 2026-11-27 |      11 |       199 | 4.37 / 5.01                      | 4.05 / 4.38                     |          1.27 | 0 (none)             |
| 2026-11-25 |       9 |       161 | 3.87 / 4.64                      | 4.42 / 4.55                     |          0.41 | 0 (none)             |
| 2026-11-24 |       3 |        57 | 4.01 / 4.26                      | 4.89 / 5.01                     |          0.43 | 0 (none)             |
| 2026-11-23 |      10 |       180 | 4.32 / 5.21                      | 4.61 / 4.83                     |          0.15 | 0 (none)             |
| 2026-11-22 |       7 |       121 | 5.08 / 6.04                      | 5.49 / 5.60                     |          1.01 | 0 (none)             |
| 2026-11-21 |       6 |       106 | 5.17 / 6.05                      | 5.33 / 5.28                     |          1.65 | 0 (none)             |
| 2026-11-20 |       9 |       153 | 3.80 / 4.60                      | 5.18 / 5.25                     |          0.32 | 0 (none)             |
| 2026-11-19 |       4 |        73 | 4.60 / 5.51                      | 4.05 / 4.61                     |          0.26 | 0 (none)             |
| 2026-11-18 |      12 |       210 | 5.29 / 5.80                      | 4.77 / 5.19                     |          0.88 | 0 (none)             |
| 2026-11-17 |       5 |        90 | 4.59 / 6.02                      | 5.03 / 5.37                     |          0.25 | 0 (none)             |
| 2026-11-16 |       8 |       138 | 4.73 / 5.04                      | 4.83 / 5.00                     |          0.62 | 0 (none)             |
