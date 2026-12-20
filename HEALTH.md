# Model health

Rebuilt 2026-12-20 by the nightly grading run. Back to [TODAY.md](TODAY.md).

## Verdict: **SAME**

Last 7 days 3.9% better than baseline, 30 days 3.9%: steady.

How to read this: the model is judged against a simple rule anyone could use, each player's average over his last 10 games. "% better" is how much smaller the model's average miss is. Watch the trend, not single days: one game day is mostly noise.

## Projection accuracy (players the model had at 90%+ to play)

| window                      |   game days |   players |   minutes miss |   minutes % better than last-10 |   minutes lean (+ = too high) |   points miss |   points % better than last-10 |   points lean (+ = too high) |
|:----------------------------|------------:|----------:|---------------:|--------------------------------:|------------------------------:|--------------:|-------------------------------:|-----------------------------:|
| Last 7 days                 |           6 |       774 |           5.17 |                            10.8 |                          1.89 |          5.03 |                            3.9 |                         0.73 |
| Last 30 days                |          27 |      3154 |           4.81 |                            12.8 |                          1.31 |          4.92 |                            3.9 |                         0.73 |
| Season                      |          48 |      5937 |           4.93 |                            12.6 |                          1.5  |          5.01 |                            3.5 |                         0.76 |
| Backtest (held-out 2025-26) |             |           |                |                            15.4 |                               |               |                            5.4 |                              |

Live should sit near the backtest line. Well below it for weeks means the model is doing worse on new games than it did in testing (overfitting or something broke).

## Best bets (EV ≥ 5%, odds ≤ 4)

**Main record: the final list.** The bets still in TODAY.md's best-bets table on the last update before each game's tip (after lineups and injury news), graded at the price shown then.

Each table shows two ways of counting: units at a flat 1-unit stake on every bet (so results compare cleanly), and profit at the sheet's suggested stake, the quarter-Kelly % of bankroll capped at 2% that TODAY.md shows on every bet. ROI (sheet stakes) is that profit divided by the total staked. Rows are the last 7 days, last 30 days and whole season; a longer period only gets its own row once it holds more bets than the shorter one.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     23 |     9 |             5.43 |           23.6 |                  22.4 |                                 -3.04 |                  -13.6 |
| Last 30 days |     64 |    32 |            12.98 |           20.3 |                  83.3 |                                  9.52 |                   11.4 |
| Whole season |    111 |    52 |            13.16 |           11.9 |                 148.3 |                                 12.37 |                    8.3 |

<details><summary>Every final-list bet (111)</summary>

| date (US)   | bet                                      | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:-----------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Santi Aldama PTS over 11.5 (12+)         | CHI @ DAL | draftkings  |   2.18 | +14.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-19  | LAL to win                               | LAL @ DEN | unibet      |   3.45 | +5.1%  | 0.5%          | won      |             2.45 |                           1.3  |
| 2026-12-19  | Scoot Henderson PTS over 11.5 (12+)      | POR @ CHA | draftkings  |   2.15 | +5.1%  | 1.1%          | won      |             1.15 |                           1.29 |
| 2026-12-18  | AJ Green PTS over 9.5 (10+)              | PHX @ MIL | draftkings  |   2.89 | +18.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-18  | Quentin Grimes PTS over 11.5 (12+)       | LAL @ MIN | draftkings  |   2.53 | +7.8%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-18  | Bam Adebayo PTS over 24.5 (25+)          | LAC @ MIA | draftkings  |   3.77 | +6.8%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-18  | MIL to win                               | PHX @ MIL | draftkings  |   3.21 | +6.0%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-18  | Oso Ighodaro AST over 3.5 (4+)           | PHX @ MIL | draftkings  |   3.6  | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Karl-Anthony Towns PRA over 44.5 (45+)   | NYK @ WAS | draftkings  |   3.58 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Neemias Queta REB over 9.5 (10+)         | UTA @ BOS | draftkings  |   3.85 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-16  | MIN to win                               | LAL @ MIN | draftkings  |   2.01 | +15.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-16  | TOR to win                               | SAS @ TOR | draftkings  |   2.2  | +7.0%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-16  | Kevin Huerter PTS over 9.5 (10+)         | PHX @ DET | pointsbetau |   2    | +6.9%  | 1.7%          | won      |             1    |                           1.72 |
| 2026-12-16  | Kevin Durant AST over 5.5 (6+)           | MIL @ HOU | draftkings  |   3.88 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-16  | Jayson Tatum REB over 9.5 (10+)          | WAS @ BOS | draftkings  |   3.57 | +5.7%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-16  | Tari Eason PR over 19.5 (20+)            | MIL @ HOU | draftkings  |   3.89 | +5.0%  | 0.4%          | won      |             2.89 |                           1.27 |
| 2026-12-14  | Jalen Green PTS under 13.5               | NOP @ LAL | pointsbetau |   2.1  | +8.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-14  | Steven Adams REB over 7.5 (8+)           | NYK @ HOU | draftkings  |   3.8  | +6.1%  | 0.5%          | won      |             2.8  |                           1.51 |
| 2026-12-14  | Bones Hyland PTS over 19.5 (20+)         | MIN @ UTA | draftkings  |   3.66 | +5.4%  | 0.5%          | won      |             2.66 |                           1.36 |
| 2026-12-14  | Kel'el Ware PTS under 14.5               | MIL @ DAL | pointsbetau |   2    | +5.2%  | 1.3%          | won      |             1    |                           1.3  |
| 2026-12-14  | Baylor Scheierman PR over 19.5 (20+)     | WAS @ BOS | draftkings  |   3.89 | +5.2%  | 0.4%          | won      |             2.89 |                           1.3  |
| 2026-12-14  | Tari Eason PRA over 24.5 (25+)           | NYK @ HOU | draftkings  |   3.59 | +5.0%  | 0.5%          | won      |             2.59 |                           1.24 |
| 2026-12-13  | IND to win                               | DET @ IND | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.74 |
| 2026-12-13  | Precious Achiuwa PTS over 11.5 (12+)     | NOP @ SAC | draftkings  |   2.84 | +6.2%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-13  | Jared McCain PTS over 14.5 (15+)         | TOR @ OKC | draftkings  |   2.08 | +5.2%  | 1.2%          | won      |             1.08 |                           1.29 |
| 2026-12-10  | Precious Achiuwa PTS over 9.5 (10+)      | MIN @ SAC | draftkings  |   2.63 | +30.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-10  | Zaccharie Risacher PTS under 7.5         | POR @ DAL | pointsbetau |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.47 |
| 2026-12-10  | Terrence Shannon Jr. PA over 24.5 (25+)  | MIN @ SAC | draftkings  |   3.71 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-10  | Derrick Jones Jr. PTS over 8.5 (9+)      | HOU @ LAC | pointsbetau |   2.05 | +5.7%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-10  | Andrew Nembhard PA over 24.5 (25+)       | IND @ WAS | draftkings  |   3.8  | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-10  | Ja Morant PRA over 34.5 (35+)            | POR @ DAL | draftkings  |   3.48 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-06  | Amen Thompson PTS over 17.5 (18+)        | PHX @ HOU | draftkings  |   2.26 | +9.5%  | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-12-06  | MIN to win                               | LAC @ MIN | draftkings  |   1.46 | +6.6%  | 2.0%          | won      |             0.46 |                           0.92 |
| 2026-12-06  | Trey Lyles PTS over 7.5 (8+)             | LAC @ MIN | tab         |   1.85 | +6.4%  | 1.9%          | won      |             0.85 |                           1.61 |
| 2026-12-05  | Robert Williams III REB over 7.5 (8+)    | MEM @ POR | draftkings  |   3.58 | +5.0%  | 0.5%          | won      |             2.58 |                           1.26 |
| 2026-12-02  | NYK to win                               | NYK @ MIL | draftkings  |   1.51 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-02  | Luguentz Dort PTS over 9.5 (10+)         | IND @ ATL | draftkings  |   2.08 | +6.6%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-02  | Brook Lopez PTS over 11.5 (12+)          | MIN @ LAC | tab         |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.48 |
| 2026-12-02  | Derrick Jones Jr. PTS over 9.5 (10+)     | MIN @ LAC | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.44 |
| 2026-12-02  | Precious Achiuwa PRA over 19.5 (20+)     | SAC @ PHX | draftkings  |   3.67 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-02  | Ivica Zubac PTS under 13.5               | IND @ ATL | draftkings  |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.28 |
| 2026-12-01  | MIN to win                               | MIN @ POR | draftkings  |   2.5  | +11.1% | 1.8%          | won      |             1.5  |                           2.77 |
| 2026-12-01  | Buddy Hield PTS under 13.5               | NYK @ CHI | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-11-30  | John Collins PTS over 11.5 (12+)         | DEN @ DET | tab         |   1.8  | +8.8%  | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-30  | Neemias Queta PTS over 11.5 (12+)        | BOS @ DAL | draftkings  |   2.21 | +7.3%  | 1.5%          | won      |             1.21 |                           1.84 |
| 2026-11-29  | Jordan Poole PTS over 11.5 (12+)         | NOP @ POR | draftkings  |   2.28 | +11.8% | 2.0%          | won      |             1.28 |                           2.56 |
| 2026-11-29  | Donovan Clingan PTS over 11.5 (12+)      | NOP @ POR | draftkings  |   1.98 | +6.8%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-11-28  | CHI to win                               | IND @ CHI | draftkings  |   2.2  | +5.7%  | 1.2%          | won      |             1.2  |                           1.43 |
| 2026-11-27  | Brice Sensabaugh PTS over 11.5 (12+)     | DEN @ UTA | draftkings  |   2.38 | +8.4%  | 1.5%          | won      |             1.38 |                           2.11 |
| 2026-11-27  | Rudy Gobert PTS over 8.5 (9+)            | MEM @ MIN | pointsbetau |   2.05 | +5.1%  | 1.2%          | won      |             1.05 |                           1.28 |
| 2026-11-27  | Zaccharie Risacher PTS under 9.5         | DAL @ PHX | draftkings  |   2.01 | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-11-25  | CLE to win                               | CLE @ NYK | draftkings  |   2.51 | +14.8% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-25  | Tre Jones PTS over 11.5 (12+)            | CHI @ CHA | tab         |   2    | +6.8%  | 1.7%          | lost     |            -1    |                          -1.7  |
| 2026-11-25  | Jose Alvarado PTS over 7.5 (8+)          | CLE @ NYK | draftkings  |   2.59 | +6.4%  | 1.0%          | won      |             1.59 |                           1.61 |
| 2026-11-24  | DET to win                               | DET @ ORL | draftkings  |   2.24 | +22.1% | 2.0%          | won      |             1.24 |                           2.48 |
| 2026-11-24  | John Collins PTS over 10.5 (11+)         | DET @ ORL | sportsbet   |   2.05 | +6.3%  | 1.5%          | won      |             1.05 |                           1.56 |
| 2026-11-23  | SAS to win                               | SAS @ SAC | draftkings  |   1.32 | +9.4%  | 2.0%          | won      |             0.32 |                           0.64 |
| 2026-11-22  | Obi Toppin PTS over 11.5 (12+)           | IND @ NYK | draftkings  |   2.29 | +5.9%  | 1.1%          | lost     |            -1    |                          -1.15 |
| 2026-11-21  | Taylor Hendricks PTS over 9.5 (10+)      | MEM @ MIN | draftkings  |   2.46 | +24.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-21  | NYK to win                               | POR @ NYK | draftkings  |   2.02 | +18.5% | 2.0%          | won      |             1.02 |                           2.04 |
| 2026-11-20  | Malik Monk PTS over 11.5 (12+)           | SAC @ LAL | draftkings  |   2.42 | +13.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-20  | Jamison Battle PTS over 11.5 (12+)       | TOR @ DET | draftkings  |   2.6  | +7.9%  | 1.2%          | lost     |            -1    |                          -1.23 |
| 2026-11-20  | DEN to win                               | HOU @ DEN | draftkings  |   2.03 | +7.3%  | 1.8%          | won      |             1.03 |                           1.83 |
| 2026-11-20  | Egor Demin PTS over 11.5 (12+)           | ORL @ BKN | draftkings  |   2.5  | +6.5%  | 1.1%          | lost     |            -1    |                          -1.08 |
| 2026-11-18  | PHI to win                               | PHI @ ORL | draftkings  |   2.46 | +11.9% | 2.0%          | won      |             1.46 |                           2.92 |
| 2026-11-18  | Javonte Green PTS over 7.5 (8+)          | DET @ NOP | tab         |   1.8  | +11.3% | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-18  | Collin Murray-Boyles PTS over 14.5 (15+) | WAS @ TOR | betright    |   2.05 | +8.7%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-18  | Kevin Huerter PTS over 14.5 (15+)        | DET @ NOP | sportsbet   |   2.05 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2026-11-17  | Sion James PTS over 7.5 (8+)             | CHA @ LAL | draftkings  |   2.56 | +28.2% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-17  | POR to win                               | POR @ MIN | draftkings  |   2.5  | +11.8% | 2.0%          | lost     |            -1    |                          -1.98 |
| 2026-11-16  | Danny Wolf PTS over 9.5 (10+)            | PHI @ BKN | draftkings  |   2.68 | +30.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-16  | Meleek Thomas PTS over 12.5 (13+)        | CHI @ CLE | unibet      |   2.12 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-11-15  | Ryan Kalkbrenner PTS over 4.5 (5+)       | CHA @ LAC | pointsbetau |   2.1  | +7.2%  | 1.6%          | won      |             1.1  |                           1.79 |
| 2026-11-15  | Dylan Cardwell PTS over 5.5 (6+)         | OKC @ SAC | pointsbetau |   2.05 | +6.7%  | 1.6%          | won      |             1.05 |                           1.67 |
| 2026-11-15  | Josh Okogie PTS over 4.5 (5+)            | SAS @ UTA | draftkings  |   1.98 | +6.4%  | 1.6%          | won      |             0.98 |                           1.59 |
| 2026-11-15  | MIL to win                               | ATL @ MIL | draftkings  |   3.81 | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-11-14  | Day'Ron Sharpe PTS over 9.5 (10+)        | BKN @ MEM | pointsbetau |   2.05 | +7.2%  | 1.7%          | won      |             1.05 |                           1.78 |
| 2026-11-14  | Cedric Coward PTS over 14.5 (15+)        | BKN @ MEM | pointsbetau |   1.95 | +5.5%  | 1.5%          | won      |             0.95 |                           1.39 |
| 2026-11-13  | Nic Claxton PTS over 9.5 (10+)           | ATL @ CHI | draftkings  |   2.78 | +8.5%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-11-13  | Aday Mara PTS under 11.5                 | OKC @ LAC | draftkings  |   2.06 | +6.5%  | 1.5%          | won      |             1.06 |                           1.63 |
| 2026-11-11  | Kenrich Williams PTS over 9.5 (10+)      | OKC @ POR | draftkings  |   2.81 | +13.5% | 1.9%          | won      |             1.81 |                           3.37 |
| 2026-11-10  | Scoot Henderson PTS over 11.5 (12+)      | OKC @ POR | draftkings  |   2.74 | +13.2% | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-11-10  | Isaiah Collier PTS over 11.5 (12+)       | MIA @ UTA | draftkings  |   2.55 | +8.7%  | 1.4%          | won      |             1.55 |                           2.17 |
| 2026-11-09  | Jamison Battle PTS over 9.5 (10+)        | MEM @ TOR | draftkings  |   2.22 | +19.0% | 2.0%          | won      |             1.22 |                           2.44 |
| 2026-11-08  | Brice Sensabaugh PTS over 9.5 (10+)      | UTA @ MIN | draftkings  |   2.53 | +30.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-07  | Meleek Thomas 3PM over 1.5 (2+)          | NYK @ CLE | draftkings  |   2.43 | +22.3% | 2.0%          | won      |             1.43 |                           2.86 |
| 2026-11-07  | ORL to win                               | ORL @ GSW | draftkings  |   3.5  | +5.5%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-11-02  | CHA to win                               | DET @ CHA | draftkings  |   2.82 | +8.0%  | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-11-01  | Gui Santos PTS over 9.5 (10+)            | LAC @ GSW | draftkings  |   2.4  | +21.8% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-01  | Nolan Traore PTS under 12.5              | BKN @ IND | draftkings  |   1.99 | +7.0%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-11-01  | Rui Hachimura PTS under 15.5             | LAC @ GSW | draftkings  |   1.97 | +6.6%  | 1.7%          | lost     |            -1    |                          -1.7  |
| 2026-11-01  | Scottie Barnes AST over 7.5 (8+)         | TOR @ LAL | draftkings  |   3.73 | +6.5%  | 0.6%          | lost     |            -1    |                          -0.59 |
| 2026-11-01  | Jamal Shead PTS over 6.5 (7+)            | TOR @ LAL | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.45 |
| 2026-11-01  | Aaron Nesmith PTS over 12.5 (13+)        | BKN @ IND | pointsbetau |   2.05 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-11-01  | Gui Santos REB over 5.5 (6+)             | LAC @ GSW | draftkings  |   3.81 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.48 |
| 2026-10-31  | Zach Edey PTS over 8.5 (9+)              | SAC @ MEM | pointsbetau |   2.05 | +11.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-10-31  | Donovan Clingan PTS over 11.5 (12+)      | POR @ UTA | draftkings  |   2.26 | +8.2%  | 1.6%          | lost     |            -1    |                          -1.63 |
| 2026-10-31  | Donovan Clingan BLK over 2.5 (3+)        | POR @ UTA | draftkings  |   3.66 | +7.0%  | 0.7%          | lost     |            -1    |                          -0.66 |
| 2026-10-31  | Jaylen Wells PTS over 11.5 (12+)         | SAC @ MEM | unibet      |   1.66 | +6.2%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-10-31  | Trey Murphy III AST over 3.5 (4+)        | ATL @ NOP | draftkings  |   2.22 | +6.1%  | 1.3%          | won      |             1.22 |                           1.54 |

</details>

## Long shots (EV ≥ 5%, odds above 4)

TODAY.md's long-shot table, graded the same way: the final pre-tip list at the price shown then, 1 unit flat. Expect long losing runs; judge it over hundreds of bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    143 |     4 |           -97.41 |          -68.1 |                  44.6 |                                -33.47 |                  -75.1 |
| Last 30 days |    611 |    42 |           -67.58 |          -11.1 |                 165.3 |                                -33.94 |                  -20.5 |
| Whole season |    952 |    62 |          -140.28 |          -14.7 |                 256.9 |                                -44.66 |                  -17.4 |

<details><summary>Every long shot (952)</summary>

| date (US)   | bet                                       | game      | book       |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:-----------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Santi Aldama REB over 9.5 (10+)           | CHI @ DAL | draftkings |  17.4  | +27.3% | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-19  | Ryan Kalkbrenner PRA over 19.5 (20+)      | POR @ CHA | draftkings |  13.8  | +18.2% | 0.4%          | lost     |            -1    |                          -0.35 |
| 2026-12-19  | Santi Aldama PRA over 29.5 (30+)          | CHI @ DAL | draftkings |  12.4  | +16.8% | 0.4%          | lost     |            -1    |                          -0.37 |
| 2026-12-19  | Santi Aldama PR over 24.5 (25+)           | CHI @ DAL | draftkings |   8    | +12.9% | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-19  | Ryan Kalkbrenner PTS over 9.5 (10+)       | POR @ CHA | draftkings |   8.2  | +12.0% | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-19  | Santi Aldama PR over 29.5 (30+)           | CHI @ DAL | draftkings |  18    | +11.6% | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-19  | Zuby Ejiofor REB over 9.5 (10+)           | ORL @ ATL | draftkings |  18.4  | +11.0% | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-19  | Kevin Porter Jr. AST over 7.5 (8+)        | ORL @ ATL | draftkings |  22    | +10.6% | 0.1%          | lost     |            -1    |                          -0.13 |
| 2026-12-19  | Ryan Kalkbrenner PA over 9.5 (10+)        | POR @ CHA | draftkings |   5.51 | +10.4% | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-19  | Zuby Ejiofor REB over 7.5 (8+)            | ORL @ ATL | draftkings |   7.2  | +9.6%  | 0.4%          | lost     |            -1    |                          -0.38 |
| 2026-12-19  | Ryan Kalkbrenner PR over 19.5 (20+)       | POR @ CHA | draftkings |  16.6  | +9.2%  | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-19  | Scoot Henderson PA over 24.5 (25+)        | POR @ CHA | draftkings |  14.4  | +9.2%  | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-19  | Daniel Gafford REB over 13.5 (14+)        | CHI @ DAL | draftkings |  16.2  | +9.1%  | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-19  | Ryan Kalkbrenner PR over 14.5 (15+)       | POR @ CHA | draftkings |   5.4  | +8.8%  | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-19  | Tre Jones PA over 24.5 (25+)              | CHI @ DAL | draftkings |   8.7  | +8.4%  | 0.3%          | won      |             7.7  |                           2.08 |
| 2026-12-19  | Daniel Gafford REB over 11.5 (12+)        | CHI @ DAL | draftkings |   7.5  | +8.2%  | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-19  | Santi Aldama PRA over 34.5 (35+)          | CHI @ DAL | draftkings |  24    | +7.9%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-19  | Kevin Porter Jr. AST over 5.5 (6+)        | ORL @ ATL | draftkings |   7    | +7.8%  | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-19  | Ryan Kalkbrenner PA over 14.5 (15+)       | POR @ CHA | draftkings |  20.8  | +7.6%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-19  | Cooper Flagg PTS over 49.5 (50+)          | CHI @ DAL | draftkings |  28    | +7.3%  | 0.1%          | lost     |            -1    |                          -0.07 |
| 2026-12-19  | Josh Giddey AST over 13.5 (14+)           | CHI @ DAL | draftkings |  12.8  | +7.3%  | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-19  | Scoot Henderson PA over 19.5 (20+)        | POR @ CHA | draftkings |   5.49 | +6.8%  | 0.4%          | won      |             4.49 |                           1.71 |
| 2026-12-19  | Corey Kispert REB over 5.5 (6+)           | ORL @ ATL | draftkings |   5.71 | +6.7%  | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-12-19  | Tre Jones PA over 29.5 (30+)              | CHI @ DAL | draftkings |  19.2  | +6.4%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-19  | Sandro Mamukelashvili AST over 3.5 (4+)   | LAL @ DEN | draftkings |  12    | +6.1%  | 0.1%          | lost     |            -1    |                          -0.14 |
| 2026-12-18  | Bam Adebayo PTS over 34.5 (35+)           | LAC @ MIA | draftkings |  22    | +31.0% | 0.4%          | lost     |            -1    |                          -0.37 |
| 2026-12-18  | Devin Booker PTS over 44.5 (45+)          | PHX @ MIL | draftkings |  26    | +29.5% | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-18  | Devin Booker PRA over 54.5 (55+)          | PHX @ MIL | draftkings |  23    | +27.9% | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-18  | Giannis Antetokounmpo PRA over 69.5 (70+) | LAC @ MIA | draftkings |  24    | +27.3% | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-18  | Jalen Brunson PTS over 44.5 (45+)         | NYK @ WAS | draftkings |  25    | +26.3% | 0.3%          | lost     |            -1    |                          -0.27 |
| 2026-12-18  | Giannis Antetokounmpo PTS over 44.5 (45+) | LAC @ MIA | draftkings |  21    | +25.9% | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-18  | Jalen Brunson PRA over 54.5 (55+)         | NYK @ WAS | draftkings |  19    | +24.9% | 0.4%          | lost     |            -1    |                          -0.35 |
| 2026-12-18  | Jalen Brunson PRA over 59.5 (60+)         | NYK @ WAS | draftkings |  27    | +24.9% | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-18  | Devin Booker PRA over 49.5 (50+)          | PHX @ MIL | draftkings |  12.6  | +23.8% | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-18  | Giannis Antetokounmpo PA over 54.5 (55+)  | LAC @ MIA | draftkings |  23    | +22.1% | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-18  | Karl-Anthony Towns PRA over 54.5 (55+)    | NYK @ WAS | draftkings |  13.4  | +21.1% | 0.4%          | lost     |            -1    |                          -0.43 |
| 2026-12-18  | Karl-Anthony Towns PA over 39.5 (40+)     | NYK @ WAS | draftkings |  14.6  | +20.5% | 0.4%          | lost     |            -1    |                          -0.38 |
| 2026-12-18  | Giannis Antetokounmpo REB over 19.5 (20+) | LAC @ MIA | draftkings |  17.6  | +20.4% | 0.3%          | lost     |            -1    |                          -0.31 |
| 2026-12-18  | Devin Booker PTS over 39.5 (40+)          | PHX @ MIL | draftkings |  12.6  | +20.4% | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-18  | Devin Booker PR over 49.5 (50+)           | PHX @ MIL | draftkings |  23    | +20.0% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-18  | Bam Adebayo PRA over 54.5 (55+)           | LAC @ MIA | draftkings |  26    | +19.9% | 0.2%          | lost     |            -1    |                          -0.2  |
| 2026-12-18  | Bam Adebayo PR over 44.5 (45+)            | LAC @ MIA | draftkings |  14.6  | +19.5% | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-12-18  | Bam Adebayo PTS over 29.5 (30+)           | LAC @ MIA | draftkings |   9    | +19.1% | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-18  | Devin Booker PR over 44.5 (45+)           | PHX @ MIL | draftkings |  12.8  | +18.7% | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-18  | Karl-Anthony Towns PTS over 39.5 (40+)    | NYK @ WAS | draftkings |  29    | +18.5% | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-18  | Karl-Anthony Towns PRA over 59.5 (60+)    | NYK @ WAS | draftkings |  23    | +18.4% | 0.2%          | lost     |            -1    |                          -0.21 |
| 2026-12-18  | Karl-Anthony Towns PA over 44.5 (45+)     | NYK @ WAS | draftkings |  27    | +18.3% | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-18  | Giannis Antetokounmpo PR over 59.5 (60+)  | LAC @ MIA | draftkings |  17    | +18.2% | 0.3%          | lost     |            -1    |                          -0.28 |
| 2026-12-18  | Giannis Antetokounmpo PTS over 39.5 (40+) | LAC @ MIA | draftkings |  10.3  | +18.0% | 0.5%          | lost     |            -1    |                          -0.48 |
| 2026-12-18  | Giannis Antetokounmpo PA over 49.5 (50+)  | LAC @ MIA | draftkings |  12.2  | +17.7% | 0.4%          | lost     |            -1    |                          -0.39 |
| 2026-12-17  | Andrew Nembhard AST over 11.5 (12+)       | POR @ IND | draftkings |  14.6  | +16.8% | 0.3%          | lost     |            -1    |                          -0.31 |
| 2026-12-17  | Nikola Jokic AST over 15.5 (16+)          | ATL @ DEN | draftkings |  23    | +15.1% | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-17  | Andrew Nembhard AST over 9.5 (10+)        | POR @ IND | draftkings |   6.01 | +11.3% | 0.6%          | lost     |            -1    |                          -0.56 |
| 2026-12-17  | Nikola Jokic AST over 13.5 (14+)          | ATL @ DEN | draftkings |  10.1  | +10.5% | 0.3%          | lost     |            -1    |                          -0.29 |
| 2026-12-17  | Cooper Flagg PRA over 64.5 (65+)          | DAL @ PHI | draftkings |  24    | +8.6%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-17  | Ja Morant PRA over 44.5 (45+)             | POR @ IND | draftkings |  13.2  | +8.4%  | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-17  | Onyeka Okongwu PTS over 29.5 (30+)        | ATL @ DEN | draftkings |  22    | +7.9%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-17  | Daniel Gafford REB over 13.5 (14+)        | DAL @ PHI | draftkings |  16.2  | +7.0%  | 0.1%          | lost     |            -1    |                          -0.11 |
| 2026-12-17  | Jamal Murray PTS over 39.5 (40+)          | ATL @ DEN | draftkings |  19.2  | +6.9%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-17  | Onyeka Okongwu PTS over 24.5 (25+)        | ATL @ DEN | draftkings |   9    | +6.9%  | 0.2%          | lost     |            -1    |                          -0.22 |
| 2026-12-17  | Deni Avdija PTS over 39.5 (40+)           | POR @ IND | draftkings |  14.6  | +6.7%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-17  | Jamal Murray PA over 44.5 (45+)           | ATL @ DEN | draftkings |  15    | +6.3%  | 0.1%          | lost     |            -1    |                          -0.11 |
| 2026-12-17  | Daniel Gafford REB over 11.5 (12+)        | DAL @ PHI | draftkings |   7.4  | +6.2%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-17  | T.J. McConnell AST over 9.5 (10+)         | POR @ IND | draftkings |  17.8  | +5.9%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-17  | Deni Avdija PTS over 44.5 (45+)           | POR @ IND | draftkings |  28    | +5.8%  | 0.1%          | lost     |            -1    |                          -0.05 |
| 2026-12-17  | Ja Morant PTS over 34.5 (35+)             | POR @ IND | draftkings |  16.4  | +5.5%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-17  | Cooper Flagg PR over 49.5 (50+)           | DAL @ PHI | draftkings |  11.8  | +5.1%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-16  | Andrew Nembhard AST over 11.5 (12+)       | GSW @ IND | draftkings |  19    | +60.6% | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-16  | Amen Thompson PRA over 39.5 (40+)         | MIL @ HOU | draftkings |  16.8  | +39.5% | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-16  | Draymond Green PA over 19.5 (20+)         | GSW @ IND | draftkings |  16.4  | +32.7% | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-16  | Draymond Green PRA over 24.5 (25+)        | GSW @ IND | draftkings |  11.4  | +32.5% | 0.8%          | lost     |            -1    |                          -0.78 |
| 2026-12-16  | Amen Thompson PTS over 29.5 (30+)         | MIL @ HOU | draftkings |  28    | +32.1% | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-16  | RJ Barrett REB over 9.5 (10+)             | SAS @ TOR | draftkings |  17.8  | +29.7% | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-16  | Draymond Green AST over 9.5 (10+)         | GSW @ IND | draftkings |  15.8  | +27.6% | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-16  | Amen Thompson PTS over 24.5 (25+)         | MIL @ HOU | draftkings |  11.2  | +27.0% | 0.7%          | lost     |            -1    |                          -0.66 |
| 2026-12-16  | Victor Wembanyama PRA over 69.5 (70+)     | SAS @ TOR | draftkings |  24    | +24.0% | 0.3%          | lost     |            -1    |                          -0.26 |
| 2026-12-16  | Kel'el Ware AST over 3.5 (4+)             | MIL @ HOU | draftkings |  14    | +23.7% | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-16  | Scottie Barnes AST over 11.5 (12+)        | SAS @ TOR | draftkings |  26    | +23.5% | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-16  | Mitchell Robinson REB over 13.5 (14+)     | WAS @ BOS | draftkings |  13.8  | +22.8% | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-16  | Scottie Barnes AST over 9.5 (10+)         | SAS @ TOR | draftkings |  10.5  | +22.5% | 0.6%          | lost     |            -1    |                          -0.59 |
| 2026-12-16  | Neemias Queta REB over 13.5 (14+)         | WAS @ BOS | draftkings |  17.6  | +22.4% | 0.3%          | lost     |            -1    |                          -0.34 |
| 2026-12-16  | Pascal Siakam AST over 7.5 (8+)           | GSW @ IND | draftkings |  25    | +22.4% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-16  | Victor Wembanyama PRA over 64.5 (65+)     | SAS @ TOR | draftkings |  14.6  | +22.2% | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-16  | Kevin Huerter PRA over 24.5 (25+)         | PHX @ DET | draftkings |   9.6  | +22.1% | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-16  | Draymond Green PRA over 29.5 (30+)        | GSW @ IND | draftkings |  26    | +21.7% | 0.2%          | lost     |            -1    |                          -0.22 |
| 2026-12-16  | Amen Thompson AST over 7.5 (8+)           | MIL @ HOU | draftkings |  25    | +21.6% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-16  | Pascal Siakam AST over 5.5 (6+)           | GSW @ IND | draftkings |   7.9  | +21.3% | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-16  | RJ Barrett PRA over 39.5 (40+)            | SAS @ TOR | draftkings |  13.6  | +20.6% | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-16  | Amen Thompson AST over 5.5 (6+)           | MIL @ HOU | draftkings |   7.7  | +19.8% | 0.7%          | lost     |            -1    |                          -0.74 |
| 2026-12-16  | Kevin Durant PTS over 39.5 (40+)          | MIL @ HOU | draftkings |  29    | +19.7% | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-16  | RJ Barrett PTS over 34.5 (35+)            | SAS @ TOR | draftkings |  28    | +19.1% | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-16  | Kevin Huerter PRA over 29.5 (30+)         | PHX @ DET | draftkings |  22    | +18.0% | 0.2%          | lost     |            -1    |                          -0.21 |
| 2026-12-15  | Victor Wembanyama PTS over 54.5 (55+)     | SAS @ CLE | draftkings |  29    | +33.0% | 0.3%          | lost     |            -1    |                          -0.29 |
| 2026-12-15  | Victor Wembanyama PTS over 49.5 (50+)     | SAS @ CLE | draftkings |  15.6  | +25.4% | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-15  | Victor Wembanyama PA over 59.5 (60+)      | SAS @ CLE | draftkings |  26    | +16.2% | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-15  | Victor Wembanyama PRA over 69.5 (70+)     | SAS @ CLE | draftkings |  14.4  | +15.9% | 0.3%          | lost     |            -1    |                          -0.3  |
| 2026-12-15  | Ja Morant AST over 11.5 (12+)             | DEN @ POR | draftkings |  16.6  | +14.5% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-15  | Ja Morant PRA over 44.5 (45+)             | DEN @ POR | draftkings |  14.6  | +13.7% | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-15  | Ja Morant PA over 39.5 (40+)              | DEN @ POR | draftkings |  13    | +13.3% | 0.3%          | lost     |            -1    |                          -0.28 |
| 2026-12-15  | Victor Wembanyama PTS over 44.5 (45+)     | SAS @ CLE | draftkings |   7.7  | +12.7% | 0.5%          | lost     |            -1    |                          -0.47 |

</details>

## Check news first (EV ≥ 5%, odds ≤ 4)

TODAY.md's "check news first" table: bets that clear the bar but where the model and market disagree by more than 15 points, so something may be missing. Final pre-tip list at the price shown then. Kept apart from best bets; if this stays unprofitable, the flag is doing its job.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     48 |    16 |            -5.66 |          -11.8 |                  57.4 |                                -12.92 |                  -22.5 |
| Last 30 days |    156 |    75 |            23.15 |           14.8 |                 206.5 |                                 43.4  |                   21   |
| Whole season |    251 |   119 |            24.48 |            9.8 |                 344.7 |                                 48.31 |                   14   |

<details><summary>Every check-news bet (251)</summary>

| date (US)   | bet                                    | game      | book         |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:---------------------------------------|:----------|:-------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Santi Aldama REB over 5.5 (6+)         | CHI @ DAL | draftkings   |   2.75 | +8.4%  | 1.2%          | won      |             1.75 |                           2.1  |
| 2026-12-19  | Ryan Kalkbrenner PTS over 4.5 (5+)     | POR @ CHA | draftkings   |   2.08 | +8.4%  | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-19  | Santi Aldama PR over 19.5 (20+)        | CHI @ DAL | draftkings   |   3.35 | +7.2%  | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-19  | Santi Aldama PRA over 19.5 (20+)       | CHI @ DAL | draftkings   |   2.49 | +5.8%  | 1.0%          | lost     |            -1    |                          -0.97 |
| 2026-12-19  | Nikola Jokic PTS under 25.5            | LAL @ DEN | tab          |   1.95 | +5.1%  | 1.3%          | won      |             0.95 |                           1.27 |
| 2026-12-18  | Jusuf Nurkic PTS over 6.5 (7+)         | UTA @ BOS | pointsbetau  |   2.1  | +9.9%  | 2.0%          | won      |             1.1  |                           2.2  |
| 2026-12-18  | Sam Hauser PR over 14.5 (15+)          | UTA @ BOS | draftkings   |   3.83 | +9.0%  | 0.8%          | won      |             2.83 |                           2.26 |
| 2026-12-18  | Sam Hauser PTS over 9.5 (10+)          | UTA @ BOS | draftkings   |   3.06 | +6.5%  | 0.8%          | won      |             2.06 |                           1.63 |
| 2026-12-18  | Nikola Vucevic REB under 6.5           | ORL @ BKN | draftkings   |   2.01 | +6.4%  | 1.6%          | lost     |            -1    |                          -1.59 |
| 2026-12-18  | Sam Merrill 3PM under 1.5              | CLE @ DET | draftkings   |   2.42 | +5.8%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-18  | Dylan Harper PTS under 18.5            | CHI @ SAS | draftkings   |   1.98 | +5.5%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-18  | Sam Hauser PA over 9.5 (10+)           | UTA @ BOS | draftkings   |   2.34 | +5.3%  | 1.0%          | won      |             1.34 |                           1.33 |
| 2026-12-18  | Isaiah Jackson RA over 6.5 (7+)        | LAC @ MIA | draftkings   |   2.07 | +5.2%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-18  | Isaiah Jackson PR over 13.5 (14+)      | LAC @ MIA | draftkings   |   1.76 | +5.2%  | 1.7%          | lost     |            -1    |                          -1.71 |
| 2026-12-18  | Sam Hauser PTS over 6.5 (7+)           | UTA @ BOS | draftkings   |   1.91 | +5.1%  | 1.4%          | won      |             0.91 |                           1.27 |
| 2026-12-18  | Isaiah Jackson PRA over 13.5 (14+)     | LAC @ MIA | draftkings   |   1.97 | +5.1%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2026-12-18  | Dennis Schroder PA under 15.5          | OKC @ CHA | draftkings   |   1.79 | +5.0%  | 1.6%          | won      |             0.79 |                           1.26 |
| 2026-12-16  | Andrew Nembhard AST over 7.5 (8+)      | GSW @ IND | draftkings   |   3.25 | +17.4% | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-16  | Kevin Huerter PRA over 19.5 (20+)      | PHX @ DET | draftkings   |   3.91 | +13.5% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Mitchell Robinson REB over 9.5 (10+)   | WAS @ BOS | draftkings   |   3.89 | +13.4% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Amen Thompson PRA over 29.5 (30+)      | MIL @ HOU | draftkings   |   3.32 | +12.2% | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-16  | Scottie Barnes AST over 7.5 (8+)       | SAS @ TOR | draftkings   |   3.87 | +9.7%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-16  | Neemias Queta REB over 9.5 (10+)       | WAS @ BOS | draftkings   |   3.89 | +9.4%  | 0.8%          | won      |             2.89 |                           2.37 |
| 2026-12-16  | RJ Barrett REB over 5.5 (6+)           | SAS @ TOR | draftkings   |   2.61 | +8.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-16  | Kevin Huerter PR over 14.5 (15+)       | PHX @ DET | draftkings   |   2.84 | +7.7%  | 1.0%          | lost     |            -1    |                          -1.04 |
| 2026-12-16  | RJ Barrett RA over 8.5 (9+)            | SAS @ TOR | draftkings   |   2.11 | +7.1%  | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-16  | Andrew Nembhard RA over 8.5 (9+)       | GSW @ IND | draftkings   |   1.97 | +7.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-16  | Saddiq Bey PRA over 19.5 (20+)         | NYK @ NOP | draftkings   |   3.8  | +6.9%  | 0.6%          | won      |             2.8  |                           1.74 |
| 2026-12-16  | Kel'el Ware AST over 1.5 (2+)          | MIL @ HOU | draftkings   |   2.5  | +6.3%  | 1.1%          | won      |             1.5  |                           1.58 |
| 2026-12-16  | Saddiq Bey PTS over 8.5 (9+)           | NYK @ NOP | ladbrokes_au |   1.88 | +6.2%  | 1.8%          | won      |             0.88 |                           1.55 |
| 2026-12-16  | Mitchell Robinson REB over 7.5 (8+)    | WAS @ BOS | draftkings   |   2.25 | +6.1%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-16  | Victor Wembanyama AST over 3.5 (4+)    | SAS @ TOR | draftkings   |   3.06 | +5.8%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-16  | Pascal Siakam AST over 3.5 (4+)        | GSW @ IND | draftkings   |   2.46 | +5.7%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-16  | Draymond Green PA over 10.5 (11+)      | GSW @ IND | draftkings   |   2.02 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.34 |
| 2026-12-16  | Draymond Green AST over 5.5 (6+)       | GSW @ IND | draftkings   |   2.48 | +5.4%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-16  | Amen Thompson AST over 3.5 (4+)        | MIL @ HOU | draftkings   |   2.4  | +5.3%  | 0.9%          | won      |             1.4  |                           1.32 |
| 2026-12-16  | Saddiq Bey PA over 14.5 (15+)          | NYK @ NOP | draftkings   |   3.27 | +5.2%  | 0.6%          | won      |             2.27 |                           1.32 |
| 2026-12-16  | Draymond Green PRA over 14.5 (15+)     | GSW @ IND | draftkings   |   1.83 | +5.1%  | 1.6%          | lost     |            -1    |                          -1.55 |
| 2026-12-15  | Sam Merrill 3PM under 1.5              | SAS @ CLE | draftkings   |   2.24 | +5.9%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-12-14  | Jaren Jackson Jr. PR over 19.5 (20+)   | MIN @ UTA | draftkings   |   3.99 | +9.3%  | 0.8%          | lost     |            -1    |                          -0.78 |
| 2026-12-14  | Jaren Jackson Jr. PRA over 19.5 (20+)  | MIN @ UTA | draftkings   |   3.17 | +7.9%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-14  | HOU to win                             | NYK @ HOU | draftkings   |   1.87 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-14  | Anthony Davis AST over 3.5 (4+)        | WAS @ BOS | draftkings   |   3.92 | +7.5%  | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-14  | Jaren Jackson Jr. PTS over 14.5 (15+)  | MIN @ UTA | draftkings   |   3.61 | +7.3%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-14  | Santi Aldama PTS under 9.5             | MIL @ DAL | pointsbetau  |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-14  | Draymond Green AST under 5.5           | GSW @ MEM | draftkings   |   2.15 | +6.5%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-14  | Jaren Jackson Jr. PA over 14.5 (15+)   | MIN @ UTA | draftkings   |   2.82 | +5.9%  | 0.8%          | won      |             1.82 |                           1.47 |
| 2026-12-14  | Kevin Durant AST over 5.5 (6+)         | NYK @ HOU | draftkings   |   2.62 | +5.3%  | 0.8%          | lost     |            -1    |                          -0.81 |
| 2026-12-13  | Alex Caruso PTS over 9.5 (10+)         | TOR @ OKC | draftkings   |   2.46 | +12.5% | 2.0%          | won      |             1.46 |                           2.92 |
| 2026-12-13  | Alex Caruso PTS over 8.5 (9+)          | TOR @ OKC | pointsbetau  |   2.05 | +6.2%  | 1.5%          | won      |             1.05 |                           1.55 |
| 2026-12-13  | Kevin Huerter PTS over 9.5 (10+)       | DET @ IND | pointsbetau  |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.4  |
| 2026-12-13  | Kenrich Williams PTS over 7.5 (8+)     | TOR @ OKC | pointsbetau  |   1.87 | +5.5%  | 1.6%          | lost     |            -1    |                          -1.58 |
| 2026-12-12  | Jamal Murray STL over 1.5 (2+)         | DEN @ UTA | draftkings   |   2.7  | +25.1% | 2.0%          | won      |             1.7  |                           3.4  |
| 2026-12-12  | Meleek Thomas 3PM under 1.5            | GSW @ CLE | draftkings   |   2.39 | +7.9%  | 1.4%          | won      |             1.39 |                           1.97 |
| 2026-12-12  | Charles Bassey PTS under 10.5          | GSW @ CLE | pointsbetau  |   2    | +7.6%  | 1.9%          | lost     |            -1    |                          -1.91 |
| 2026-12-12  | Meleek Thomas PTS under 10.5           | GSW @ CLE | draftkings   |   1.95 | +7.3%  | 1.9%          | won      |             0.95 |                           1.82 |
| 2026-12-10  | Andrew Nembhard AST over 7.5 (8+)      | IND @ WAS | draftkings   |   3.3  | +14.0% | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-10  | Bones Hyland PTS over 19.5 (20+)       | MIN @ SAC | draftkings   |   3.54 | +7.7%  | 0.8%          | won      |             2.54 |                           1.93 |
| 2026-12-10  | Scoot Henderson PTS over 19.5 (20+)    | POR @ DAL | draftkings   |   3.74 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-10  | Kevin Huerter PTS over 10.5 (11+)      | DET @ PHI | pointsbetau  |   2.05 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-10  | Jusuf Nurkic AST under 5.5             | UTA @ LAL | draftkings   |   1.94 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-10  | Kel'el Ware PR under 24.5              | TOR @ MIL | draftkings   |   1.85 | +5.4%  | 1.6%          | won      |             0.85 |                           1.33 |
| 2026-12-10  | Ousmane Dieng AST under 2.5            | TOR @ MIL | draftkings   |   2.24 | +5.3%  | 1.1%          | won      |             1.24 |                           1.33 |
| 2026-12-10  | Kel'el Ware PRA under 24.5             | TOR @ MIL | draftkings   |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.27 |
| 2026-12-10  | Precious Achiuwa REB over 5.5 (6+)     | MIN @ SAC | draftkings   |   2.94 | +5.1%  | 0.7%          | won      |             1.94 |                           1.28 |
| 2026-12-10  | Bones Hyland PA over 24.5 (25+)        | MIN @ SAC | draftkings   |   3.11 | +5.0%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-10  | Kel'el Ware PRA under 26.5             | TOR @ MIL | draftkings   |   1.8  | +5.0%  | 1.6%          | won      |             0.8  |                           1.26 |
| 2026-12-07  | Andrew Nembhard AST over 7.5 (8+)      | MIA @ IND | draftkings   |   2.98 | +11.1% | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-07  | Jamal Shead PA over 14.5 (15+)         | CHA @ TOR | draftkings   |   2.97 | +10.8% | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-07  | Jamal Shead PTS over 9.5 (10+)         | CHA @ TOR | draftkings   |   3.28 | +8.6%  | 0.9%          | lost     |            -1    |                          -0.94 |
| 2026-12-07  | Andrew Wiggins PRA over 19.5 (20+)     | MIA @ IND | draftkings   |   3.69 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-07  | Stephen Curry PTS under 24.5           | GSW @ NOP | pointsbetau  |   1.9  | +6.2%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-07  | Jamal Shead PRA over 14.5 (15+)        | CHA @ TOR | draftkings   |   2.19 | +6.0%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-07  | Jamal Shead PR over 9.5 (10+)          | CHA @ TOR | draftkings   |   2.34 | +5.9%  | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-12-07  | Andrew Wiggins PA over 14.5 (15+)      | MIA @ IND | draftkings   |   3.13 | +5.7%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-07  | Andrew Wiggins PTS over 9.5 (10+)      | MIA @ IND | sportsbet    |   1.96 | +5.5%  | 1.4%          | won      |             0.96 |                           1.36 |
| 2026-12-07  | Tre Jones RA under 11.5                | BKN @ CHI | draftkings   |   2.03 | +5.3%  | 1.3%          | won      |             1.03 |                           1.32 |
| 2026-12-07  | Tre Jones PTS under 16.5               | BKN @ CHI | betright     |   1.96 | +5.2%  | 1.4%          | won      |             0.96 |                           1.3  |
| 2026-12-07  | Jamal Shead PTS over 6.5 (7+)          | CHA @ TOR | ladbrokes_au |   1.87 | +5.2%  | 1.5%          | lost     |            -1    |                          -1.49 |
| 2026-12-07  | Andrew Nembhard AST over 6.5 (7+)      | MIA @ IND | draftkings   |   2.11 | +5.1%  | 1.1%          | lost     |            -1    |                          -1.14 |
| 2026-12-07  | Tre Jones PA under 25.5                | BKN @ CHI | draftkings   |   1.93 | +5.0%  | 1.3%          | won      |             0.93 |                           1.25 |
| 2026-12-06  | Joan Beringer REB over 7.5 (8+)        | LAC @ MIN | draftkings   |   3.22 | +24.6% | 2.0%          | won      |             2.22 |                           4.44 |
| 2026-12-06  | Joan Beringer PR over 11.5 (12+)       | LAC @ MIN | draftkings   |   1.88 | +11.1% | 2.0%          | won      |             0.88 |                           1.76 |
| 2026-12-06  | Joan Beringer PTS over 5.5 (6+)        | LAC @ MIN | tab          |   1.87 | +10.1% | 2.0%          | won      |             0.87 |                           1.74 |
| 2026-12-06  | Joan Beringer REB over 5.5 (6+)        | LAC @ MIN | draftkings   |   1.82 | +8.4%  | 2.0%          | won      |             0.82 |                           1.64 |
| 2026-12-06  | Joan Beringer PR over 9.5 (10+)        | LAC @ MIN | draftkings   |   1.84 | +8.2%  | 2.0%          | won      |             0.84 |                           1.68 |
| 2026-12-06  | Joan Beringer PTS over 4.5 (5+)        | LAC @ MIN | draftkings   |   1.96 | +8.2%  | 2.0%          | won      |             0.96 |                           1.92 |
| 2026-12-06  | Kevin Durant PRA over 34.5 (35+)       | PHX @ HOU | draftkings   |   3.5  | +5.6%  | 0.6%          | lost     |            -1    |                          -0.56 |
| 2026-12-06  | Cam Thomas PTS under 12.5              | MIL @ UTA | pointsbetau  |   2    | +5.6%  | 1.4%          | won      |             1    |                           1.39 |
| 2026-12-05  | Scoot Henderson PRA over 24.5 (25+)    | MEM @ POR | draftkings   |   3.42 | +12.6% | 1.3%          | lost     |            -1    |                          -1.3  |
| 2026-12-05  | Robert Williams III PTS over 4.5 (5+)  | MEM @ POR | unibet       |   1.94 | +6.8%  | 1.8%          | lost     |            -1    |                          -1.79 |
| 2026-12-05  | Robert Williams III PR over 14.5 (15+) | MEM @ POR | draftkings   |   3.53 | +6.3%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-04  | Daniel Gafford PTS over 7.5 (8+)       | SAS @ DAL | sportsbet    |   2.08 | +7.4%  | 1.7%          | won      |             1.08 |                           1.85 |
| 2026-12-03  | Jrue Holiday AST over 5.5 (6+)         | UTA @ POR | draftkings   |   3.12 | +6.5%  | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-03  | Scoot Henderson AST over 3.5 (4+)      | UTA @ POR | draftkings   |   3.75 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-02  | Precious Achiuwa PR over 14.5 (15+)    | SAC @ PHX | draftkings   |   2.66 | +10.7% | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-02  | James Wiseman REB under 8.5            | NYK @ MIL | draftkings   |   2.01 | +9.7%  | 2.0%          | won      |             1.01 |                           2.02 |
| 2026-12-02  | Precious Achiuwa REB over 5.5 (6+)     | SAC @ PHX | draftkings   |   2.59 | +8.0%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-02  | Precious Achiuwa PTS over 9.5 (10+)    | SAC @ PHX | draftkings   |   2.81 | +7.3%  | 1.0%          | lost     |            -1    |                          -1.01 |
| 2026-12-02  | Landry Shamet PTS over 9.5 (10+)       | NYK @ MIL | pointsbetau  |   2    | +6.8%  | 1.7%          | won      |             1    |                           1.7  |

</details>

## Not on Sportsbet (EV ≥ 5%, odds ≤ 4)

TODAY.md's "not on Sportsbet" table: bets that meet the best-bets rules (EV ≥ 5%, odds ≤ 4, no news flag), but in a market Sportsbet doesn't list (bookie_markets.json), so only other books have them. Final pre-tip list at the price shown then.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |      4 |     2 |             1.82 |           45.5 |                   4.5 |                                  0.39 |                    8.5 |
| Last 30 days |     15 |     8 |             4.75 |           31.7 |                  18.1 |                                  3.11 |                   17.2 |
| Whole season |     28 |    13 |             2.04 |            7.3 |                  36   |                                  0.13 |                    0.3 |

<details><summary>Every not-on-Sportsbet bet (28)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Goga Bitadze PTS under 9.5                | ORL @ ATL | tab         |   1.95 | +5.6%  | 1.5%          | won      |             0.95 |                           1.39 |
| 2026-12-18  | Nikola Jovic PTS over 5.5 (6+)            | LAC @ MIA | tab         |   1.95 | +13.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-18  | Giannis Antetokounmpo REB over 14.5 (15+) | LAC @ MIA | draftkings  |   3.47 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-17  | Andrew Nembhard AST over 8.5 (9+)         | POR @ IND | draftkings  |   3.87 | +6.2%  | 0.5%          | won      |             2.87 |                           1.55 |
| 2026-12-13  | Andrew Nembhard AST over 8.5 (9+)         | DET @ IND | draftkings  |   3.92 | +5.9%  | 0.5%          | won      |             2.92 |                           1.46 |
| 2026-12-13  | Allen Graves PTS under 7.5                | TOR @ OKC | pointsbetau |   2.05 | +5.5%  | 1.3%          | won      |             1.05 |                           1.38 |
| 2026-12-12  | Dominick Barlow PTS under 7.5             | ORL @ PHI | pointsbetau |   2.1  | +5.5%  | 1.2%          | won      |             1.1  |                           1.38 |
| 2026-12-10  | Kris Dunn PTS over 5.5 (6+)               | HOU @ LAC | draftkings  |   2.37 | +6.7%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-08  | Baylor Scheierman PTS over 5.5 (6+)       | BOS @ ATL | draftkings  |   2.54 | +8.6%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-07  | Noah Clowney PTS over 11.5 (12+)          | BKN @ CHI | draftkings  |   3.77 | +5.1%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-02  | Goga Bitadze PTS under 5.5                | ORL @ DAL | draftkings  |   2.06 | +5.6%  | 1.3%          | won      |             1.06 |                           1.41 |
| 2026-11-27  | Joan Beringer PTS over 5.5 (6+)           | MEM @ MIN | tab         |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-11-21  | Caleb Martin PTS under 6.5                | LAC @ DAL | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-11-20  | Danny Wolf PTS over 5.5 (6+)              | ORL @ BKN | tab         |   1.85 | +8.4%  | 2.0%          | won      |             0.85 |                           1.7  |
| 2026-11-20  | Marcus Smart PTS over 5.5 (6+)            | HOU @ DEN | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-11-19  | Isaiah Stewart PTS under 9.5              | GSW @ MEM | draftkings  |   1.99 | +5.9%  | 1.5%          | won      |             0.99 |                           1.47 |
| 2026-11-19  | Bones Hyland PTS under 8.5                | NYK @ MIN | tab         |   2    | +5.7%  | 1.4%          | won      |             1    |                           1.42 |
| 2026-11-18  | Jake LaRavia PTS over 7.5 (8+)            | UTA @ LAL | draftkings  |   2.79 | +9.7%  | 1.4%          | lost     |            -1    |                          -1.36 |
| 2026-11-18  | Josh Green PTS under 4.5                  | UTA @ LAL | draftkings  |   1.93 | +5.3%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-11-14  | Yves Missi PTS under 5.5                  | DEN @ NOP | draftkings  |   2.2  | +8.1%  | 1.7%          | won      |             1.2  |                           2.02 |
| 2026-11-11  | Gui Santos PTS over 7.5 (8+)              | GSW @ HOU | draftkings  |   2.67 | +22.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-11-10  | Bennett Stirtz PTS over 6.5 (7+)          | OKC @ POR | pointsbetau |   2.05 | +5.3%  | 1.3%          | won      |             1.05 |                           1.32 |
| 2026-11-09  | Ryan Kalkbrenner PTS under 7.5            | CLE @ CHA | draftkings  |   1.99 | +5.6%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-11-01  | Keon Ellis PTS over 6.5 (7+)              | BKN @ IND | pointsbetau |   2.05 | +7.6%  | 1.8%          | lost     |            -1    |                          -1.82 |
| 2026-10-31  | Jrue Holiday AST over 6.5 (7+)            | POR @ UTA | draftkings  |   3.61 | +6.2%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-10-31  | Julian Champagnie PTS under 10.5          | MIN @ SAS | tab         |   2    | +5.7%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-10-30  | Leonard Miller PTS under 8.5              | CHI @ BOS | pointsbetau |   2.05 | +5.9%  | 1.4%          | won      |             1.05 |                           1.47 |
| 2026-10-29  | Derik Queen PR over 24.5 (25+)            | SAC @ NOP | draftkings  |   3.58 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.64 |

</details>

## Best bets: any time in the day (secondary)

**Any time in the day.** Every bet that showed in the table at any point, graded at the first price it showed at. Bets that dropped off before tip (news, price moves) count here.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |   avg CLV % |   beat closing % |   bets with an Aussie close |   avg CLV vs Aussie close % |   beat Aussie close % |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|------------:|-----------------:|----------------------------:|----------------------------:|----------------------:|
| Last 7 days  |     54 |    18 |            -0.83 |           -1.5 |                  34.6 |                                 -9.31 |                  -26.9 |        -0.5 |             44.4 |                          15 |                         7.8 |                  60   |
| Last 30 days |    136 |    56 |            -1.5  |           -1.1 |                 111.5 |                                 -5.14 |                   -4.6 |         1.2 |             49.3 |                          57 |                         5.8 |                  54.4 |
| Whole season |    251 |   100 |            -3.58 |           -1.4 |                 198.1 |                                 -5.85 |                   -3   |         2.2 |             52.2 |                         103 |                         5.7 |                  54.4 |

<details><summary>Every bet that showed at any time (odds = first price shown) (251)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Santi Aldama PTS over 11.5 (12+)          | CHI @ DAL | draftkings  |   2.18 | +14.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-19  | LAL to win                                | LAL @ DEN | unibet      |   3.45 | +5.1%  | 0.5%          | won      |             2.45 |                           1.3  |
| 2026-12-19  | Scoot Henderson PTS over 11.5 (12+)       | POR @ CHA | draftkings  |   2.15 | +5.1%  | 1.1%          | won      |             1.15 |                           1.29 |
| 2026-12-18  | AJ Green PTS over 9.5 (10+)               | PHX @ MIL | draftkings  |   2.89 | +18.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-18  | Quentin Grimes PTS over 11.5 (12+)        | LAL @ MIN | draftkings  |   2.5  | +7.8%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-18  | Bam Adebayo PTS over 24.5 (25+)           | LAC @ MIA | draftkings  |   3.77 | +6.8%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-18  | MIL to win                                | PHX @ MIL | draftkings  |   3.33 | +6.0%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-18  | Oso Ighodaro AST over 3.5 (4+)            | PHX @ MIL | draftkings  |   3.55 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Karl-Anthony Towns PRA over 44.5 (45+)    | NYK @ WAS | draftkings  |   3.56 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Neemias Queta REB over 9.5 (10+)          | UTA @ BOS | draftkings  |   3.96 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-18  | Brook Lopez PTS over 9.5 (10+)            | LAC @ MIA | sportsbet   |   2.05 | +4.5%  | 1.1%          | lost     |            -1    |                          -1.08 |
| 2026-12-18  | Bam Adebayo PR over 34.5 (35+)            | LAC @ MIA | draftkings  |   3.47 | +4.5%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-18  | Lauri Markkanen PTS under 17.5            | UTA @ BOS | pointsbetau |   2.05 | +4.2%  | 1.0%          | won      |             1.05 |                           1.06 |
| 2026-12-18  | Karl-Anthony Towns PR over 39.5 (40+)     | NYK @ WAS | draftkings  |   3.58 | +2.9%  | 0.3%          | lost     |            -1    |                          -0.33 |
| 2026-12-18  | Brandon Williams PTS under 10.5           | GSW @ TOR | pointsbetau |   2.05 | +2.8%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-18  | Karl-Anthony Towns PA over 29.5 (30+)     | NYK @ WAS | draftkings  |   3.41 | +2.4%  | 0.3%          | lost     |            -1    |                          -0.28 |
| 2026-12-18  | Saddiq Bey PR over 19.5 (20+)             | SAC @ NOP | draftkings  |   3.89 | +1.5%  | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-18  | Kevin Durant REB over 5.5 (6+)            | HOU @ MEM | draftkings  |   3.35 | +0.7%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-18  | WAS to win                                | NYK @ WAS | draftkings  |   3.76 | -2.5%  | 0.0%          | won      |             2.76 |                           0    |
| 2026-12-18  | LAL to win                                | LAL @ MIN | draftkings  |   2.34 | -9.0%  | 0.0%          | won      |             1.34 |                           0    |
| 2026-12-18  | BKN to win                                | ORL @ BKN | draftkings  |   2.54 | -9.0%  | 0.0%          | lost     |            -1    |                          -0    |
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
| 2026-12-01  | Buddy Hield PTS under 13.5                | NYK @ CHI | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-12-01  | Tyrese Haliburton PTS over 13.5 (14+)     | IND @ CLE | pointsbetau |   2.1  | +3.3%  | 0.8%          | lost     |            -1    |                          -0.75 |
| 2026-12-01  | Keyonte George AST over 7.5 (8+)          | UTA @ GSW | draftkings  |   3.9  | +1.7%  | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-01  | Rudy Gobert PA over 10.5 (11+)            | MIN @ POR | draftkings  |   2    | -2.0%  | 0.0%          | won      |             1    |                           0    |
| 2026-12-01  | Jaden McDaniels STL over 1.5 (2+)         | MIN @ POR | draftkings  |   2.21 | -4.6%  | 0.0%          | won      |             1.21 |                           0    |
| 2026-12-01  | ATL to win                                | ATL @ MIA | draftkings  |   2.26 | -4.6%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-01  | CLE to win                                | IND @ CLE | draftkings  |   1.83 | -4.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-11-30  | John Collins PTS over 11.5 (12+)          | DEN @ DET | tab         |   1.8  | +8.8%  | 2.0%          | won      |             0.8  |                           1.6  |

</details>

CLV vs Aussie close uses the Australian books' own closing prices (Sportsbet, TAB, PointsBet and others, margin removed, averaged) for the same bet, where they priced it. That's the market you bet into, so it's the more relevant test; Aussie books often only list points props, so coverage is partial.

CLV (closing-line value) compares the price taken with the final no-vig market price before tip. Positive CLV over a few hundred bets is the earliest reliable sign of a real edge; ROI swings for months.

## Best player props per game (main lines)

The "Best player props" box in each game's section of TODAY.md: every main-line prop with positive EV, no news flag and offered at Sportsbet, as listed on the last update before tip, graded at the price shown then. These include edges under 5%, so expect a thinner margin than best bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    230 |   125 |            18.19 |            7.9 |                  82.7 |                                  7.28 |                    8.8 |
| Last 30 days |    738 |   379 |            10.93 |            1.5 |                 289   |                                  2.87 |                    1   |
| Whole season |   1226 |   615 |            -7.46 |           -0.6 |                 482.1 |                                  5.07 |                    1.1 |

<details><summary>Every graded game prop (1226)</summary>

| date (US)   | bet                                       | game      | book         |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:-------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-19  | Santi Aldama PTS over 11.5 (12+)          | CHI @ DAL | draftkings   |   2.18 | +14.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-19  | Scoot Henderson PTS over 11.5 (12+)       | POR @ CHA | draftkings   |   2.15 | +5.1%  | 1.1%          | won      |             1.15 |                           1.29 |
| 2026-12-19  | Wendell Carter Jr. PTS over 10.5 (11+)    | ORL @ ATL | pointsbetau  |   2.05 | +4.1%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-19  | Rui Hachimura PTS under 11.5              | LAL @ DEN | pointsbetau  |   2    | +3.5%  | 0.9%          | won      |             1    |                           0.87 |
| 2026-12-19  | Kingston Flemings PTS under 12.5          | ORL @ ATL | pointsbetau  |   2.05 | +3.0%  | 0.7%          | won      |             1.05 |                           0.76 |
| 2026-12-19  | Jamal Murray PTS under 23.5               | LAL @ DEN | pointsbetau  |   2    | +2.5%  | 0.6%          | lost     |            -1    |                          -0.63 |
| 2026-12-19  | Isaac Okoro PTS over 8.5 (9+)             | CHI @ DAL | ladbrokes_au |   1.87 | +2.4%  | 0.7%          | lost     |            -1    |                          -0.69 |
| 2026-12-19  | Scoot Henderson PTS over 10.5 (11+)       | POR @ CHA | sportsbet    |   1.92 | +2.1%  | 0.6%          | won      |             0.92 |                           0.52 |
| 2026-12-19  | Anthony Black PTS under 13.5              | ORL @ ATL | pointsbetau  |   2.05 | +2.0%  | 0.5%          | won      |             1.05 |                           0.5  |
| 2026-12-19  | Kingston Flemings PTS under 13.5          | ORL @ ATL | tab          |   1.87 | +1.9%  | 0.5%          | won      |             0.87 |                           0.47 |
| 2026-12-19  | Christian Braun PTS under 11.5            | LAL @ DEN | betright     |   1.96 | +1.7%  | 0.4%          | won      |             0.96 |                           0.43 |
| 2026-12-19  | Sandro Mamukelashvili AST over 1.5 (2+)   | LAL @ DEN | draftkings   |   2.42 | +1.2%  | 0.2%          | won      |             1.42 |                           0.3  |
| 2026-12-19  | Tristan da Silva 3PM under 2.5            | ORL @ ATL | draftkings   |   2.14 | +0.8%  | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-19  | Dyson Daniels PTS over 10.5 (11+)         | ORL @ ATL | ladbrokes_au |   1.85 | +0.6%  | 0.2%          | lost     |            -1    |                          -0.19 |
| 2026-12-19  | Daniel Gafford PTS over 14.5 (15+)        | CHI @ DAL | draftkings   |   2.2  | +0.6%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-19  | Corey Kispert REB over 3.5 (4+)           | ORL @ ATL | draftkings   |   2.11 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-19  | Ziaire Williams PTS over 8.5 (9+)         | LAL @ DEN | pointsbetau  |   2    | +0.5%  | 0.1%          | won      |             1    |                           0.12 |
| 2026-12-19  | Luguentz Dort PTS under 12.5              | ORL @ ATL | betright     |   1.92 | +0.4%  | 0.1%          | won      |             0.92 |                           0.11 |
| 2026-12-19  | Brandon Miller PTS under 19.5             | POR @ CHA | betright     |   1.9  | +0.4%  | 0.1%          | won      |             0.9  |                           0.1  |
| 2026-12-19  | Cameron Johnson PTS under 11.5            | LAL @ DEN | draftkings   |   1.89 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-19  | Jamal Murray PA under 29.5                | LAL @ DEN | draftkings   |   1.93 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.07 |
| 2026-12-19  | Desmond Bane PTS under 19.5               | ORL @ ATL | sportsbet    |   1.96 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-19  | Donovan Clingan PTS under 10.5            | POR @ CHA | tab          |   1.95 | +0.2%  | 0.1%          | won      |             0.95 |                           0.05 |
| 2026-12-19  | Nikola Jokic PTS under 24.5               | LAL @ DEN | draftkings   |   1.95 | +0.1%  | 0.0%          | won      |             0.95 |                           0.04 |
| 2026-12-19  | Corey Kispert PTS over 12.5 (13+)         | ORL @ ATL | pointsbetau  |   1.95 | +0.1%  | 0.0%          | won      |             0.95 |                           0.03 |
| 2026-12-19  | Scoot Henderson PR over 13.5 (14+)        | POR @ CHA | draftkings   |   1.99 | +0.1%  | 0.0%          | won      |             0.99 |                           0.03 |
| 2026-12-19  | Zuby Ejiofor REB over 4.5 (5+)            | ORL @ ATL | draftkings   |   2    | +0.1%  | 0.0%          | lost     |            -1    |                          -0.02 |
| 2026-12-18  | AJ Green PTS over 9.5 (10+)               | PHX @ MIL | draftkings   |   2.89 | +18.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-18  | Quentin Grimes PTS over 11.5 (12+)        | LAL @ MIN | draftkings   |   2.53 | +7.8%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-18  | Alex Sarr PTS under 11.5                  | NYK @ WAS | tab          |   2    | +4.5%  | 1.1%          | lost     |            -1    |                          -1.12 |
| 2026-12-18  | Lauri Markkanen PTS under 17.5            | UTA @ BOS | pointsbetau  |   2.05 | +4.2%  | 1.0%          | won      |             1.05 |                           1.06 |
| 2026-12-18  | Tristan da Silva PTS over 14.5 (15+)      | ORL @ BKN | draftkings   |   2.06 | +4.1%  | 1.0%          | lost     |            -1    |                          -0.96 |
| 2026-12-18  | Charles Bassey PTS under 10.5             | GSW @ TOR | draftkings   |   1.86 | +4.0%  | 1.2%          | won      |             0.86 |                           1    |
| 2026-12-18  | Saddiq Bey PTS over 11.5 (12+)            | SAC @ NOP | pointsbetau  |   2    | +3.9%  | 1.0%          | won      |             1    |                           0.97 |
| 2026-12-18  | Brandon Williams PTS under 10.5           | GSW @ TOR | pointsbetau  |   2.05 | +2.8%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-18  | Isaiah Jackson PTS over 7.5 (8+)          | LAC @ MIA | pointsbetau  |   1.9  | +2.8%  | 0.8%          | lost     |            -1    |                          -0.76 |
| 2026-12-18  | Saddiq Bey PTS over 10.5 (11+)            | SAC @ NOP | neds         |   1.85 | +2.5%  | 0.8%          | won      |             0.85 |                           0.64 |
| 2026-12-18  | LaMelo Ball PTS under 21.5                | LAL @ MIN | betright     |   1.9  | +2.5%  | 0.7%          | lost     |            -1    |                          -0.69 |
| 2026-12-18  | Zach Edey PTS under 9.5                   | HOU @ MEM | draftkings   |   2.01 | +2.1%  | 0.5%          | won      |             1.01 |                           0.53 |
| 2026-12-18  | Moussa Diabate PTS over 8.5 (9+)          | OKC @ CHA | draftkings   |   1.92 | +2.0%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-18  | Bam Adebayo PTS over 19.5 (20+)           | LAC @ MIA | draftkings   |   1.92 | +1.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-18  | Charles Bassey PTS under 9.5              | GSW @ TOR | pointsbetau  |   2.05 | +1.6%  | 0.4%          | won      |             1.05 |                           0.41 |
| 2026-12-18  | Darius Garland PTS over 19.5 (20+)        | LAC @ MIA | draftkings   |   2.04 | +1.6%  | 0.4%          | lost     |            -1    |                          -0.38 |
| 2026-12-18  | Austin Reaves PTS under 23.5              | LAL @ MIN | tab          |   1.95 | +1.5%  | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-18  | Evan Mobley PTS under 16.5                | CLE @ DET | tab          |   1.87 | +1.5%  | 0.4%          | won      |             0.87 |                           0.38 |
| 2026-12-18  | Anthony Black STL over 1.5 (2+)           | ORL @ BKN | draftkings   |   2.51 | +1.5%  | 0.2%          | won      |             1.51 |                           0.38 |
| 2026-12-18  | Ousmane Dieng PTS over 9.5 (10+)          | PHX @ MIL | pointsbetau  |   2    | +1.5%  | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-12-18  | Mikel Brown Jr. PTS under 16.5            | ORL @ BKN | pointsbetau  |   1.9  | +1.4%  | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-18  | John Collins PTS over 12.5 (13+)          | CLE @ DET | sportsbet    |   2.02 | +1.3%  | 0.3%          | won      |             1.02 |                           0.33 |
| 2026-12-18  | Isaiah Stewart PTS under 9.5              | HOU @ MEM | draftkings   |   1.98 | +1.2%  | 0.3%          | won      |             0.98 |                           0.31 |
| 2026-12-18  | Jaylen Wells PTS over 8.5 (9+)            | HOU @ MEM | pointsbetau  |   1.9  | +1.2%  | 0.3%          | lost     |            -1    |                          -0.34 |
| 2026-12-18  | Daniss Jenkins PTS under 16.5             | CLE @ DET | tab          |   1.9  | +1.1%  | 0.3%          | won      |             0.9  |                           0.29 |
| 2026-12-18  | Ja'Kobe Walter PTS over 11.5 (12+)        | GSW @ TOR | sportsbet    |   1.96 | +1.1%  | 0.3%          | won      |             0.96 |                           0.28 |
| 2026-12-18  | Brook Lopez REB over 4.5 (5+)             | LAC @ MIA | draftkings   |   2.08 | +1.0%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-18  | Allen Graves PTS under 9.5                | GSW @ TOR | draftkings   |   1.91 | +1.0%  | 0.3%          | lost     |            -1    |                          -0.27 |
| 2026-12-18  | Sam Merrill AST under 1.5                 | CLE @ DET | draftkings   |   2.37 | +0.9%  | 0.2%          | lost     |            -1    |                          -0.17 |
| 2026-12-18  | Josh Hart PTS over 9.5 (10+)              | NYK @ WAS | pointsbetau  |   2.05 | +0.9%  | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-18  | Cedric Coward PTS under 20.5              | HOU @ MEM | draftkings   |   1.89 | +0.9%  | 0.2%          | won      |             0.89 |                           0.21 |
| 2026-12-18  | Bobby Portis PTS over 8.5 (9+)            | LAC @ MIA | pointsbetau  |   2    | +0.8%  | 0.2%          | lost     |            -1    |                          -0.2  |
| 2026-12-18  | Zach LaVine PTS over 17.5 (18+)           | SAC @ NOP | pointsbetau  |   2    | +0.8%  | 0.2%          | won      |             1    |                           0.2  |
| 2026-12-18  | Josh Giddey PTS over 11.5 (12+)           | CHI @ SAS | draftkings   |   2.16 | +0.7%  | 0.2%          | won      |             1.16 |                           0.19 |
| 2026-12-18  | Peyton Watson PTS over 8.5 (9+)           | CLE @ DET | unibet       |   1.92 | +0.7%  | 0.2%          | won      |             0.92 |                           0.18 |
| 2026-12-18  | Tobias Harris PTS under 10.5              | CHI @ SAS | tab          |   1.9  | +0.7%  | 0.2%          | won      |             0.9  |                           0.18 |
| 2026-12-18  | Tari Eason PTS over 8.5 (9+)              | HOU @ MEM | sportsbet    |   1.96 | +0.7%  | 0.2%          | won      |             0.96 |                           0.18 |
| 2026-12-18  | Jaxson Hayes RA under 6.5                 | UTA @ BOS | draftkings   |   2.01 | +0.7%  | 0.2%          | won      |             1.01 |                           0.16 |
| 2026-12-18  | Amen Thompson PTS over 15.5 (16+)         | HOU @ MEM | pointsbetau  |   2    | +0.7%  | 0.2%          | won      |             1    |                           0.16 |
| 2026-12-18  | Ausar Thompson PTS under 11.5             | CLE @ DET | betright     |   2    | +0.6%  | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-18  | Christian Anderson PTS under 8.5          | OKC @ CHA | tab          |   1.95 | +0.6%  | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-18  | Rudy Gobert PTS over 8.5 (9+)             | LAL @ MIN | pointsbetau  |   1.9  | +0.6%  | 0.2%          | won      |             0.9  |                           0.14 |
| 2026-12-18  | Austin Reaves PTS under 24.5              | LAL @ MIN | pointsbetau  |   1.9  | +0.6%  | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-18  | Jordan Goodwin PTS under 9.5              | PHX @ MIL | tab          |   1.9  | +0.5%  | 0.1%          | won      |             0.9  |                           0.13 |
| 2026-12-18  | Walker Kessler PTS under 10.5             | LAL @ MIN | tab          |   1.95 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.14 |
| 2026-12-18  | Jeremiah Fears PTS over 14.5 (15+)        | SAC @ NOP | draftkings   |   1.98 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.13 |
| 2026-12-18  | Brook Lopez PR over 14.5 (15+)            | LAC @ MIA | draftkings   |   1.93 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.13 |
| 2026-12-18  | Karl-Anthony Towns PTS over 20.5 (21+)    | NYK @ WAS | pointsbetau  |   1.9  | +0.5%  | 0.1%          | won      |             0.9  |                           0.13 |
| 2026-12-18  | Ajay Mitchell PTS under 16.5              | OKC @ CHA | sportsbet    |   2    | +0.5%  | 0.1%          | won      |             1    |                           0.12 |
| 2026-12-18  | Jarrett Allen PTS under 11.5              | CLE @ DET | draftkings   |   1.98 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-18  | Grayson Allen PTS over 14.5 (15+)         | OKC @ CHA | draftkings   |   2.17 | +0.5%  | 0.1%          | won      |             1.17 |                           0.12 |
| 2026-12-18  | Giannis Antetokounmpo REB over 12.5 (13+) | LAC @ MIA | draftkings   |   2.08 | +0.4%  | 0.1%          | won      |             1.08 |                           0.12 |
| 2026-12-18  | Jamal Shead RA under 8.5                  | GSW @ TOR | draftkings   |   2.02 | +0.4%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-18  | Derik Queen PTS under 11.5                | SAC @ NOP | sportsbet    |   1.96 | +0.3%  | 0.1%          | won      |             0.96 |                           0.09 |
| 2026-12-18  | Derrick White PTS over 14.5 (15+)         | UTA @ BOS | pointsbetau  |   1.95 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-18  | Zion Williamson PTS under 23.5            | SAC @ NOP | pointsbetau  |   2    | +0.3%  | 0.1%          | won      |             1    |                           0.07 |
| 2026-12-18  | Ryan Rollins PTS under 16.5               | PHX @ MIL | pointsbetau  |   1.95 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.07 |
| 2026-12-18  | Miles Bridges PTS over 13.5 (14+)         | PHX @ MIL | pointsbetau  |   1.83 | +0.3%  | 0.1%          | won      |             0.83 |                           0.07 |
| 2026-12-18  | Charles Bassey PA under 11.5              | GSW @ TOR | draftkings   |   1.94 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-18  | Maxime Raynaud PTS over 8.5 (9+)          | SAC @ NOP | betright     |   1.88 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-18  | Dylan Harper PRA under 28.5               | CHI @ SAS | draftkings   |   1.93 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.05 |
| 2026-12-18  | Goga Bitadze PTS under 10.5               | ORL @ BKN | draftkings   |   1.85 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.04 |
| 2026-12-18  | James Harden PTS over 17.5 (18+)          | CLE @ DET | pointsbetau  |   2    | +0.1%  | 0.0%          | lost     |            -1    |                          -0.02 |
| 2026-12-18  | Karl-Anthony Towns RA over 16.5 (17+)     | NYK @ WAS | draftkings   |   1.95 | +0.1%  | 0.0%          | won      |             0.95 |                           0.03 |
| 2026-12-18  | Bobby Portis PR over 13.5 (14+)           | LAC @ MIA | draftkings   |   1.9  | +0.1%  | 0.0%          | lost     |            -1    |                          -0.03 |
| 2026-12-18  | Jamal Shead PRA under 18.5                | GSW @ TOR | draftkings   |   1.92 | +0.1%  | 0.0%          | won      |             0.92 |                           0.02 |
| 2026-12-18  | Dylan Harper PA under 23.5                | CHI @ SAS | draftkings   |   1.92 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.02 |
| 2026-12-18  | Jalen Brunson PTS over 26.5 (27+)         | NYK @ WAS | pointsbetau  |   1.9  | +0.0%  | 0.0%          | won      |             0.9  |                           0.01 |
| 2026-12-18  | Miles Bridges PRA over 23.5 (24+)         | PHX @ MIL | draftkings   |   1.93 | +0.0%  | 0.0%          | won      |             0.93 |                           0.01 |
| 2026-12-18  | Neemias Queta REB over 7.5 (8+)           | UTA @ BOS | draftkings   |   2.09 | +0.0%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-17  | Corey Kispert PTS over 9.5 (10+)          | ATL @ DEN | pointsbetau  |   1.95 | +3.3%  | 0.9%          | won      |             0.95 |                           0.81 |
| 2026-12-17  | Luguentz Dort PTS under 10.5              | ATL @ DEN | draftkings   |   2.01 | +2.6%  | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-17  | Tyrese Maxey PTS under 23.5               | DAL @ PHI | unibet       |   1.88 | +2.1%  | 0.6%          | lost     |            -1    |                          -0.6  |

</details>

## Day by day (last 30)

Sanity flags are the automatic checks on the day's last projections (see TODAY.md): a rising count means something in the inputs is going wrong.

| date       |   games |   players | minutes miss (model / last-10)   | points miss (model / last-10)   |   points lean | sanity flags         |
|:-----------|--------:|----------:|:---------------------------------|:--------------------------------|--------------:|:---------------------|
| 2026-12-19 |       4 |        70 | 5.85 / 6.40                      | 5.31 / 5.26                     |          1.36 | 0 (none)             |
| 2026-12-18 |      12 |       203 | 5.36 / 5.89                      | 5.12 / 5.28                     |          0.59 | 0 (none)             |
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
