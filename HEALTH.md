# Model health

Rebuilt 2027-01-01 by the nightly grading run. Back to [TODAY.md](TODAY.md).

## Verdict: **SAME**

Last 7 days 1.6% better than baseline, 30 days 3.2%: steady.

How to read this: the model is judged against a simple rule anyone could use, each player's average over his last 10 games. "% better" is how much smaller the model's average miss is. Watch the trend, not single days: one game day is mostly noise.

## Projection accuracy (players the model had at 90%+ to play)

| window                      |   game days |   players |   minutes miss |   minutes % better than last-10 |   minutes lean (+ = too high) |   points miss |   points % better than last-10 |   points lean (+ = too high) |
|:----------------------------|------------:|----------:|---------------:|--------------------------------:|------------------------------:|--------------:|-------------------------------:|-----------------------------:|
| Last 7 days                 |           6 |       821 |           4.74 |                            13.4 |                          1.73 |          5    |                            1.6 |                         0.69 |
| Last 30 days                |          27 |      3137 |           4.77 |                            11.4 |                          1.46 |          4.94 |                            3.2 |                         0.65 |
| Season                      |          59 |      7471 |           4.89 |                            12.4 |                          1.54 |          5    |                            3.3 |                         0.76 |
| Backtest (held-out 2025-26) |             |           |                |                            15.4 |                               |               |                            5.4 |                              |

Live should sit near the backtest line. Well below it for weeks means the model is doing worse on new games than it did in testing (overfitting or something broke).

## Best bets (EV ≥ 5%, odds ≤ 4)

**Main record: the final list.** The bets still in TODAY.md's best-bets table on the last update before each game's tip (after lineups and injury news), graded at the price shown then.

Each table shows two ways of counting: units at a flat 1-unit stake on every bet (so results compare cleanly), and profit at the sheet's suggested stake, the quarter-Kelly % of bankroll capped at 2% that TODAY.md shows on every bet. ROI (sheet stakes) is that profit divided by the total staked. Rows are the last 7 days, last 30 days and whole season; a longer period only gets its own row once it holds more bets than the shorter one.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     29 |    12 |             0.53 |            1.8 |                  39   |                                  2.29 |                    5.9 |
| Last 30 days |     94 |    40 |             7.21 |            7.7 |                 115.5 |                                 -1.71 |                   -1.5 |
| Whole season |    164 |    74 |            14.01 |            8.5 |                 217.6 |                                 12.01 |                    5.5 |

<details><summary>Every final-list bet (164)</summary>

| date (US)   | bet                                     | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:----------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-31  | Kenrich Williams PTS over 9.5 (10+)     | MIA @ OKC | draftkings  |   2.56 | +19.9% | 2.0%          | won      |             1.56 |                           3.12 |
| 2026-12-31  | Ryan Kalkbrenner PTS over 4.5 (5+)      | SAS @ CHA | draftkings  |   2.1  | +10.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-31  | Nate Ament PTS under 9.5                | MIL @ ATL | draftkings  |   2    | +5.4%  | 1.4%          | lost     |            -1    |                          -1.36 |
| 2026-12-31  | Jalen Brunson PTS over 25.5 (26+)       | NYK @ PHX | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-31  | CJ McCollum PA over 19.5 (20+)          | MIL @ ATL | draftkings  |   3.98 | +5.0%  | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-30  | GSW to win                              | HOU @ GSW | draftkings  |   2.84 | +9.1%  | 1.2%          | won      |             1.84 |                           2.26 |
| 2026-12-30  | Trae Young PA over 34.5 (35+)           | WAS @ TOR | draftkings  |   3.99 | +7.1%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-30  | Brandon Williams PRA over 24.5 (25+)    | HOU @ GSW | draftkings  |   3.31 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-29  | MEM to win                              | SAS @ MEM | draftkings  |   2.96 | +13.5% | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-29  | Tyrese Maxey PTS under 27.5             | PHI @ SAC | betright    |   1.98 | +8.1%  | 2.0%          | won      |             0.98 |                           1.96 |
| 2026-12-29  | Anfernee Simons PTS under 10.5          | PHI @ SAC | tab         |   1.95 | +7.2%  | 1.9%          | won      |             0.95 |                           1.8  |
| 2026-12-29  | Walker Kessler PTS under 10.5           | HOU @ LAL | betright    |   2    | +5.7%  | 1.4%          | lost     |            -1    |                          -1.41 |
| 2026-12-29  | Kevin Durant PRA over 34.5 (35+)        | HOU @ LAL | draftkings  |   3.5  | +5.4%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-29  | Egor Demin PTS under 9.5                | BKN @ POR | tab         |   2    | +5.4%  | 1.3%          | won      |             1    |                           1.34 |
| 2026-12-29  | Max Strus PTS over 8.5 (9+)             | LAC @ IND | pointsbetau |   2.05 | +5.3%  | 1.3%          | won      |             1.05 |                           1.33 |
| 2026-12-29  | Ousmane Dieng PRA over 19.5 (20+)       | MIL @ OKC | draftkings  |   3.78 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-29  | Jrue Holiday PRA over 24.5 (25+)        | BKN @ POR | draftkings  |   3.87 | +5.2%  | 0.4%          | won      |             2.87 |                           1.29 |
| 2026-12-28  | Brandon Williams REB over 3.5 (4+)      | GSW @ PHX | draftkings  |   3.89 | +7.5%  | 0.7%          | won      |             2.89 |                           1.88 |
| 2026-12-28  | Khaman Maluach PTS under 8.5            | GSW @ PHX | tab         |   1.95 | +5.2%  | 1.4%          | won      |             0.95 |                           1.29 |
| 2026-12-27  | Brice Sensabaugh PTS over 11.5 (12+)    | UTA @ SAC | draftkings  |   2.44 | +16.9% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-27  | Nikola Topic PTS over 11.5 (12+)        | OKC @ HOU | draftkings  |   2.59 | +12.6% | 2.0%          | won      |             1.59 |                           3.13 |
| 2026-12-27  | Will Riley PTS over 11.5 (12+)          | WAS @ CLE | draftkings  |   2.4  | +7.8%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-27  | Cameron Boozer PTS under 12.5           | MEM @ LAL | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-26  | Will Riley PTS over 9.5 (10+)           | POR @ WAS | tab         |   1.9  | +9.8%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-26  | Grant Williams PTS over 8.5 (9+)        | CHA @ ATL | draftkings  |   2.06 | +8.5%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-26  | Ace Bailey PTS over 14.5 (15+)          | IND @ UTA | draftkings  |   2.21 | +8.1%  | 1.7%          | lost     |            -1    |                          -1.68 |
| 2026-12-26  | Keaton Wagler PTS under 15.5            | MEM @ LAC | tab         |   1.95 | +7.9%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-26  | Zuby Ejiofor REB over 5.5 (6+)          | CHA @ ATL | draftkings  |   3.84 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-25  | Julian Strawther PTS under 10.5         | DEN @ GSW | tab         |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-25  | Josh Hart PTS over 8.5 (9+)             | SAS @ NYK | pointsbetau |   2    | +5.0%  | 1.2%          | won      |             1    |                           1.25 |
| 2026-12-23  | LAC to win                              | GSW @ LAC | draftkings  |   2.8  | +7.5%  | 1.1%          | won      |             1.8  |                           1.89 |
| 2026-12-23  | PHI to win                              | HOU @ PHI | draftkings  |   3.05 | +5.6%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-23  | Will Riley PTS over 9.5 (10+)           | CLE @ WAS | draftkings  |   2.09 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.25 |
| 2026-12-23  | Anthony Black PTS over 11.5 (12+)       | CHA @ ORL | unibet      |   1.91 | +5.4%  | 1.5%          | won      |             0.91 |                           1.36 |
| 2026-12-23  | Saddiq Bey PTS over 14.5 (15+)          | OKC @ NOP | draftkings  |   2.34 | +5.4%  | 1.0%          | won      |             1.34 |                           1.35 |
| 2026-12-23  | Dominick Barlow PTS under 7.5           | HOU @ PHI | tab         |   1.95 | +5.3%  | 1.4%          | won      |             0.95 |                           1.32 |
| 2026-12-22  | Anthony Davis AST over 3.5 (4+)         | TOR @ WAS | draftkings  |   3.88 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-22  | Morez Johnson Jr. PTS under 10.5        | DAL @ GSW | tab         |   1.95 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-21  | Cameron Boozer PTS over 14.5 (15+)      | MEM @ NOP | draftkings  |   2.97 | +35.7% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | Moritz Wagner PTS over 7.5 (8+)         | POR @ BKN | tab         |   1.95 | +8.0%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-21  | Carter Bryant PTS over 8.5 (9+)         | MIL @ SAS | pointsbetau |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-21  | Max Strus PTS over 10.5 (11+)           | DEN @ LAC | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Jrue Holiday AST over 5.5 (6+)          | POR @ BKN | draftkings  |   3.58 | +5.6%  | 0.5%          | won      |             2.58 |                           1.39 |
| 2026-12-21  | Mikal Bridges PTS over 19.5 (20+)       | NYK @ CLE | draftkings  |   3.82 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-21  | Carter Bryant PRA over 19.5 (20+)       | MIL @ SAS | draftkings  |   3.65 | +5.1%  | 0.5%          | won      |             2.65 |                           1.27 |
| 2026-12-20  | MIL to win                              | GSW @ MIL | draftkings  |   3.59 | +48.4% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Alex Sarr PTS over 11.5 (12+)           | WAS @ BKN | draftkings  |   2.82 | +16.2% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | AJ Green PTS over 7.5 (8+)              | GSW @ MIL | pointsbetau |   1.87 | +11.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Bam Adebayo PTS over 19.5 (20+)         | SAC @ MIA | draftkings  |   2.09 | +7.4%  | 1.7%          | won      |             1.09 |                           1.84 |
| 2026-12-20  | Darius Garland PTS over 18.5 (19+)      | IND @ LAC | pointsbetau |   2    | +6.7%  | 1.7%          | lost     |            -1    |                          -1.67 |
| 2026-12-20  | Baylor Scheierman PTS over 6.5 (7+)     | DET @ BOS | draftkings  |   2.01 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.44 |
| 2026-12-20  | Sam Hauser PTS over 9.5 (10+)           | DET @ BOS | draftkings  |   3.94 | +5.1%  | 0.4%          | lost     |            -1    |                          -0.43 |
| 2026-12-20  | Jusuf Nurkic PR over 19.5 (20+)         | UTA @ CLE | draftkings  |   3.49 | +5.1%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-19  | Santi Aldama PTS over 11.5 (12+)        | CHI @ DAL | draftkings  |   2.18 | +14.0% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-19  | LAL to win                              | LAL @ DEN | unibet      |   3.45 | +5.1%  | 0.5%          | won      |             2.45 |                           1.3  |
| 2026-12-19  | Scoot Henderson PTS over 11.5 (12+)     | POR @ CHA | draftkings  |   2.15 | +5.1%  | 1.1%          | won      |             1.15 |                           1.29 |
| 2026-12-18  | AJ Green PTS over 9.5 (10+)             | PHX @ MIL | draftkings  |   2.89 | +18.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-18  | Quentin Grimes PTS over 11.5 (12+)      | LAL @ MIN | draftkings  |   2.53 | +7.8%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-18  | Bam Adebayo PTS over 24.5 (25+)         | LAC @ MIA | draftkings  |   3.77 | +6.8%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-18  | MIL to win                              | PHX @ MIL | draftkings  |   3.21 | +6.0%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-18  | Oso Ighodaro AST over 3.5 (4+)          | PHX @ MIL | draftkings  |   3.6  | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Karl-Anthony Towns PRA over 44.5 (45+)  | NYK @ WAS | draftkings  |   3.58 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-18  | Neemias Queta REB over 9.5 (10+)        | UTA @ BOS | draftkings  |   3.85 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-16  | MIN to win                              | LAL @ MIN | draftkings  |   2.01 | +15.3% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-16  | TOR to win                              | SAS @ TOR | draftkings  |   2.2  | +7.0%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-16  | Kevin Huerter PTS over 9.5 (10+)        | PHX @ DET | pointsbetau |   2    | +6.9%  | 1.7%          | won      |             1    |                           1.72 |
| 2026-12-16  | Kevin Durant AST over 5.5 (6+)          | MIL @ HOU | draftkings  |   3.88 | +6.7%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-16  | Jayson Tatum REB over 9.5 (10+)         | WAS @ BOS | draftkings  |   3.57 | +5.7%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-16  | Tari Eason PR over 19.5 (20+)           | MIL @ HOU | draftkings  |   3.89 | +5.0%  | 0.4%          | won      |             2.89 |                           1.27 |
| 2026-12-14  | Jalen Green PTS under 13.5              | NOP @ LAL | pointsbetau |   2.1  | +8.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-14  | Steven Adams REB over 7.5 (8+)          | NYK @ HOU | draftkings  |   3.8  | +6.1%  | 0.5%          | won      |             2.8  |                           1.51 |
| 2026-12-14  | Bones Hyland PTS over 19.5 (20+)        | MIN @ UTA | draftkings  |   3.66 | +5.4%  | 0.5%          | won      |             2.66 |                           1.36 |
| 2026-12-14  | Kel'el Ware PTS under 14.5              | MIL @ DAL | pointsbetau |   2    | +5.2%  | 1.3%          | won      |             1    |                           1.3  |
| 2026-12-14  | Baylor Scheierman PR over 19.5 (20+)    | WAS @ BOS | draftkings  |   3.89 | +5.2%  | 0.4%          | won      |             2.89 |                           1.3  |
| 2026-12-14  | Tari Eason PRA over 24.5 (25+)          | NYK @ HOU | draftkings  |   3.59 | +5.0%  | 0.5%          | won      |             2.59 |                           1.24 |
| 2026-12-13  | IND to win                              | DET @ IND | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.74 |
| 2026-12-13  | Precious Achiuwa PTS over 11.5 (12+)    | NOP @ SAC | draftkings  |   2.84 | +6.2%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-13  | Jared McCain PTS over 14.5 (15+)        | TOR @ OKC | draftkings  |   2.08 | +5.2%  | 1.2%          | won      |             1.08 |                           1.29 |
| 2026-12-10  | Precious Achiuwa PTS over 9.5 (10+)     | MIN @ SAC | draftkings  |   2.63 | +30.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-10  | Zaccharie Risacher PTS under 7.5        | POR @ DAL | pointsbetau |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.47 |
| 2026-12-10  | Terrence Shannon Jr. PA over 24.5 (25+) | MIN @ SAC | draftkings  |   3.71 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-10  | Derrick Jones Jr. PTS over 8.5 (9+)     | HOU @ LAC | pointsbetau |   2.05 | +5.7%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-10  | Andrew Nembhard PA over 24.5 (25+)      | IND @ WAS | draftkings  |   3.8  | +5.2%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-10  | Ja Morant PRA over 34.5 (35+)           | POR @ DAL | draftkings  |   3.48 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-06  | Amen Thompson PTS over 17.5 (18+)       | PHX @ HOU | draftkings  |   2.26 | +9.5%  | 1.9%          | lost     |            -1    |                          -1.89 |
| 2026-12-06  | MIN to win                              | LAC @ MIN | draftkings  |   1.46 | +6.6%  | 2.0%          | won      |             0.46 |                           0.92 |
| 2026-12-06  | Trey Lyles PTS over 7.5 (8+)            | LAC @ MIN | tab         |   1.85 | +6.4%  | 1.9%          | won      |             0.85 |                           1.61 |
| 2026-12-05  | Robert Williams III REB over 7.5 (8+)   | MEM @ POR | draftkings  |   3.58 | +5.0%  | 0.5%          | won      |             2.58 |                           1.26 |
| 2026-12-02  | NYK to win                              | NYK @ MIL | draftkings  |   1.51 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-02  | Luguentz Dort PTS over 9.5 (10+)        | IND @ ATL | draftkings  |   2.08 | +6.6%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-02  | Brook Lopez PTS over 11.5 (12+)         | MIN @ LAC | tab         |   2    | +5.9%  | 1.5%          | won      |             1    |                           1.48 |
| 2026-12-02  | Derrick Jones Jr. PTS over 9.5 (10+)    | MIN @ LAC | pointsbetau |   2.05 | +5.8%  | 1.4%          | won      |             1.05 |                           1.44 |
| 2026-12-02  | Precious Achiuwa PRA over 19.5 (20+)    | SAC @ PHX | draftkings  |   3.67 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-02  | Ivica Zubac PTS under 13.5              | IND @ ATL | draftkings  |   1.94 | +5.1%  | 1.4%          | won      |             0.94 |                           1.28 |
| 2026-12-01  | MIN to win                              | MIN @ POR | draftkings  |   2.5  | +11.1% | 1.8%          | won      |             1.5  |                           2.77 |
| 2026-12-01  | Buddy Hield PTS under 13.5              | NYK @ CHI | tab         |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
| 2026-11-30  | John Collins PTS over 11.5 (12+)        | DEN @ DET | tab         |   1.8  | +8.8%  | 2.0%          | won      |             0.8  |                           1.6  |
| 2026-11-30  | Neemias Queta PTS over 11.5 (12+)       | BOS @ DAL | draftkings  |   2.21 | +7.3%  | 1.5%          | won      |             1.21 |                           1.84 |
| 2026-11-29  | Jordan Poole PTS over 11.5 (12+)        | NOP @ POR | draftkings  |   2.28 | +11.8% | 2.0%          | won      |             1.28 |                           2.56 |
| 2026-11-29  | Donovan Clingan PTS over 11.5 (12+)     | NOP @ POR | draftkings  |   1.98 | +6.8%  | 1.7%          | lost     |            -1    |                          -1.72 |

</details>

## Long shots (EV ≥ 5%, odds above 4)

TODAY.md's long-shot table, graded the same way: the final pre-tip list at the price shown then, 1 unit flat. Expect long losing runs; judge it over hundreds of bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    154 |    12 |            23.6  |           15.3 |                  51.2 |                                 16.71 |                   32.6 |
| Last 30 days |    613 |    37 |          -137.3  |          -22.4 |                 184.8 |                                -33.3  |                  -18   |
| Whole season |   1219 |    79 |          -164.88 |          -13.5 |                 340.5 |                                -39.19 |                  -11.5 |

<details><summary>Every long shot (1219)</summary>

| date (US)   | bet                                         | game      | book       |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------------|:----------|:-----------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-31  | Shai Gilgeous-Alexander PA over 59.5 (60+)  | MIA @ OKC | draftkings |  27    | +46.2% | 0.4%          | lost     |             -1   |                          -0.44 |
| 2026-12-31  | Shai Gilgeous-Alexander PRA over 64.5 (65+) | MIA @ OKC | draftkings |  26    | +41.4% | 0.4%          | lost     |             -1   |                          -0.41 |
| 2026-12-31  | Jalen Brunson PRA over 54.5 (55+)           | NYK @ PHX | draftkings |  22    | +37.2% | 0.4%          | lost     |             -1   |                          -0.44 |
| 2026-12-31  | Jalen Brunson PRA over 49.5 (50+)           | NYK @ PHX | draftkings |  11.4  | +27.0% | 0.7%          | lost     |             -1   |                          -0.65 |
| 2026-12-31  | Luka Doncic PTS over 54.5 (55+)             | LAL @ NOP | draftkings |  22    | +25.1% | 0.3%          | lost     |             -1   |                          -0.3  |
| 2026-12-31  | Jalen Brunson PR over 49.5 (50+)            | NYK @ PHX | draftkings |  22    | +19.0% | 0.2%          | lost     |             -1   |                          -0.23 |
| 2026-12-31  | Pascal Siakam PA over 39.5 (40+)            | ORL @ IND | draftkings |  17.6  | +18.5% | 0.3%          | lost     |             -1   |                          -0.28 |
| 2026-12-31  | Kel'el Ware AST over 3.5 (4+)               | MIL @ ATL | draftkings |   7.1  | +17.2% | 0.7%          | won      |              6.1 |                           4.27 |
| 2026-12-31  | Jalen Brunson PR over 44.5 (45+)            | NYK @ PHX | draftkings |  12    | +16.9% | 0.4%          | lost     |             -1   |                          -0.38 |
| 2026-12-31  | Karl-Anthony Towns AST over 7.5 (8+)        | NYK @ PHX | draftkings |  16.2  | +16.3% | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-31  | Luka Doncic PTS over 49.5 (50+)             | LAL @ NOP | draftkings |  11.2  | +14.9% | 0.4%          | lost     |             -1   |                          -0.37 |
| 2026-12-31  | Jalen Brunson PRA over 44.5 (45+)           | NYK @ PHX | draftkings |   5.54 | +13.7% | 0.8%          | lost     |             -1   |                          -0.75 |
| 2026-12-31  | Karl-Anthony Towns PA over 39.5 (40+)       | NYK @ PHX | draftkings |  17.2  | +12.7% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-31  | Kel'el Ware AST over 5.5 (6+)               | MIL @ ATL | draftkings |  28    | +12.4% | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-31  | Pascal Siakam PRA over 44.5 (45+)           | ORL @ IND | draftkings |  14.8  | +11.8% | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-31  | Maxime Raynaud REB over 7.5 (8+)            | BKN @ SAC | draftkings |   6.77 | +10.3% | 0.4%          | lost     |             -1   |                          -0.45 |
| 2026-12-31  | Karl-Anthony Towns AST over 5.5 (6+)        | NYK @ PHX | draftkings |   5.04 | +9.8%  | 0.6%          | lost     |             -1   |                          -0.61 |
| 2026-12-31  | Bam Adebayo REB over 13.5 (14+)             | MIA @ OKC | draftkings |  12.2  | +9.7%  | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-31  | Quentin Grimes AST over 5.5 (6+)            | LAL @ NOP | draftkings |  14    | +9.4%  | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-31  | Bennett Stirtz PRA over 24.5 (25+)          | MIA @ OKC | draftkings |  14.2  | +9.4%  | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-31  | Victor Wembanyama PA over 49.5 (50+)        | SAS @ CHA | draftkings |  19.2  | +9.3%  | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-31  | Victor Wembanyama PTS over 49.5 (50+)       | SAS @ CHA | draftkings |  29    | +9.2%  | 0.1%          | lost     |             -1   |                          -0.08 |
| 2026-12-31  | CJ McCollum PA over 24.5 (25+)              | MIL @ ATL | draftkings |   9.2  | +8.9%  | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-31  | Marvin Bagley III REB over 7.5 (8+)         | DEN @ MIN | draftkings |   7.4  | +8.7%  | 0.3%          | lost     |             -1   |                          -0.34 |
| 2026-12-31  | Maxime Raynaud REB over 9.5 (10+)           | BKN @ SAC | draftkings |  15.6  | +8.6%  | 0.1%          | lost     |             -1   |                          -0.15 |
| 2026-12-30  | Trae Young AST over 15.5 (16+)              | WAS @ TOR | draftkings |  24    | +26.0% | 0.3%          | lost     |             -1   |                          -0.28 |
| 2026-12-30  | Jabari Smith Jr. PTS over 29.5 (30+)        | HOU @ GSW | draftkings |  23    | +25.3% | 0.3%          | lost     |             -1   |                          -0.29 |
| 2026-12-30  | Trae Young PA over 44.5 (45+)               | WAS @ TOR | draftkings |  18    | +24.7% | 0.4%          | lost     |             -1   |                          -0.36 |
| 2026-12-30  | Trae Young AST over 13.5 (14+)              | WAS @ TOR | draftkings |  10.9  | +20.9% | 0.5%          | lost     |             -1   |                          -0.53 |
| 2026-12-30  | Brandon Williams PRA over 34.5 (35+)        | HOU @ GSW | draftkings |  15.4  | +20.0% | 0.4%          | lost     |             -1   |                          -0.35 |
| 2026-12-30  | Derik Queen REB over 11.5 (12+)             | NOP @ DET | draftkings |  10.6  | +18.2% | 0.5%          | lost     |             -1   |                          -0.47 |
| 2026-12-30  | Trae Young PA over 39.5 (40+)               | WAS @ TOR | draftkings |   8.6  | +17.7% | 0.6%          | lost     |             -1   |                          -0.58 |
| 2026-12-30  | Amen Thompson PTS over 29.5 (30+)           | HOU @ GSW | draftkings |  15    | +15.2% | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-30  | Devin Booker PA over 54.5 (55+)             | PHI @ PHX | draftkings |  22    | +15.1% | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-30  | Brandon Williams AST over 7.5 (8+)          | HOU @ GSW | draftkings |  21    | +15.0% | 0.2%          | lost     |             -1   |                          -0.19 |
| 2026-12-30  | Trae Young PRA over 49.5 (50+)              | WAS @ TOR | draftkings |  18    | +14.9% | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-30  | Alperen Sengun PA over 44.5 (45+)           | HOU @ GSW | draftkings |  12.6  | +14.2% | 0.3%          | lost     |             -1   |                          -0.31 |
| 2026-12-30  | Alex Sarr AST over 3.5 (4+)                 | WAS @ TOR | draftkings |   7.9  | +14.1% | 0.5%          | lost     |             -1   |                          -0.51 |
| 2026-12-30  | Derik Queen REB over 13.5 (14+)             | NOP @ DET | draftkings |  20    | +14.0% | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-30  | Brandon Williams PA over 29.5 (30+)         | HOU @ GSW | draftkings |  15.6  | +14.0% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-30  | AJ Dybantsa PA over 39.5 (40+)              | WAS @ TOR | draftkings |  22    | +13.5% | 0.2%          | lost     |             -1   |                          -0.16 |
| 2026-12-30  | Brandon Williams PRA over 29.5 (30+)        | HOU @ GSW | draftkings |   6.99 | +12.9% | 0.5%          | lost     |             -1   |                          -0.54 |
| 2026-12-30  | Alperen Sengun PA over 49.5 (50+)           | HOU @ GSW | draftkings |  23    | +12.7% | 0.1%          | lost     |             -1   |                          -0.14 |
| 2026-12-30  | Brandon Williams PRA over 39.5 (40+)        | HOU @ GSW | draftkings |  27    | +12.7% | 0.1%          | lost     |             -1   |                          -0.12 |
| 2026-12-30  | AJ Dybantsa PA over 34.5 (35+)              | WAS @ TOR | draftkings |  10.4  | +12.2% | 0.3%          | lost     |             -1   |                          -0.32 |
| 2026-12-30  | Trae Young PA over 49.5 (50+)               | WAS @ TOR | draftkings |  27    | +11.9% | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-30  | Brandon Williams AST over 5.5 (6+)          | HOU @ GSW | draftkings |   6.74 | +11.8% | 0.5%          | lost     |             -1   |                          -0.51 |
| 2026-12-30  | Devin Booker PA over 49.5 (50+)             | PHI @ PHX | draftkings |  11.8  | +11.5% | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-30  | Gui Santos AST over 5.5 (6+)                | HOU @ GSW | draftkings |   8.2  | +11.5% | 0.4%          | lost     |             -1   |                          -0.4  |
| 2026-12-30  | Derik Queen AST over 5.5 (6+)               | NOP @ DET | draftkings |  17    | +11.5% | 0.2%          | won      |             16   |                           2.88 |
| 2026-12-29  | Ja Morant PTS over 29.5 (30+)               | BKN @ POR | draftkings |  15.4  | +26.8% | 0.5%          | lost     |             -1   |                          -0.47 |
| 2026-12-29  | Bennett Stirtz PRA over 24.5 (25+)          | MIL @ OKC | draftkings |  13.4  | +26.0% | 0.5%          | lost     |             -1   |                          -0.53 |
| 2026-12-29  | Joel Embiid PTS over 39.5 (40+)             | PHI @ SAC | draftkings |  27    | +24.6% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-29  | Kevin Durant AST over 7.5 (8+)              | HOU @ LAL | draftkings |  21    | +23.6% | 0.3%          | lost     |             -1   |                          -0.29 |
| 2026-12-29  | Shai Gilgeous-Alexander PRA over 64.5 (65+) | MIL @ OKC | draftkings |  27    | +23.2% | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-29  | Kevin Durant PA over 39.5 (40+)             | HOU @ LAL | draftkings |  17.2  | +23.2% | 0.4%          | lost     |             -1   |                          -0.36 |
| 2026-12-29  | Kevin Durant PRA over 44.5 (45+)            | HOU @ LAL | draftkings |  15.4  | +21.1% | 0.4%          | lost     |             -1   |                          -0.37 |
| 2026-12-29  | Ja Morant PRA over 44.5 (45+)               | BKN @ POR | draftkings |  21    | +20.4% | 0.3%          | lost     |             -1   |                          -0.26 |
| 2026-12-29  | Kasparas Jakucionis AST over 7.5 (8+)       | MIL @ OKC | draftkings |  20.6  | +19.8% | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-29  | Cooper Flagg PA over 59.5 (60+)             | MIA @ DAL | draftkings |  20.6  | +19.7% | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-29  | Cooper Flagg PTS over 49.5 (50+)            | MIA @ DAL | draftkings |  24    | +19.4% | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-29  | SAC to win                                  | PHI @ SAC | draftkings |   4.67 | +19.2% | 1.3%          | lost     |             -1   |                          -1.31 |
| 2026-12-29  | Ja Morant PA over 39.5 (40+)                | BKN @ POR | draftkings |  18.8  | +19.2% | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-29  | Deni Avdija AST over 9.5 (10+)              | BKN @ POR | draftkings |  11.6  | +18.6% | 0.4%          | lost     |             -1   |                          -0.44 |
| 2026-12-29  | Joel Embiid PRA over 49.5 (50+)             | PHI @ SAC | draftkings |  12.4  | +17.2% | 0.4%          | lost     |             -1   |                          -0.38 |
| 2026-12-29  | Scoot Henderson AST over 3.5 (4+)           | BKN @ POR | draftkings |   7.3  | +17.0% | 0.7%          | lost     |             -1   |                          -0.68 |
| 2026-12-29  | Joel Embiid PRA over 54.5 (55+)             | PHI @ SAC | draftkings |  22    | +16.9% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-29  | Kasparas Jakucionis AST over 5.5 (6+)       | MIL @ OKC | draftkings |   7    | +16.4% | 0.7%          | lost     |             -1   |                          -0.69 |
| 2026-12-29  | Kevin Durant AST over 5.5 (6+)              | HOU @ LAL | draftkings |   6.12 | +15.8% | 0.8%          | lost     |             -1   |                          -0.77 |
| 2026-12-29  | Bennett Stirtz REB over 5.5 (6+)            | MIL @ OKC | draftkings |  17.8  | +15.5% | 0.2%          | lost     |             -1   |                          -0.23 |
| 2026-12-29  | Cooper Flagg PTS over 44.5 (45+)            | MIA @ DAL | draftkings |  12.4  | +15.1% | 0.3%          | lost     |             -1   |                          -0.33 |
| 2026-12-29  | Ryan Kalkbrenner REB over 9.5 (10+)         | ORL @ CHA | draftkings |  13.4  | +14.9% | 0.3%          | lost     |             -1   |                          -0.3  |
| 2026-12-29  | Kevin Durant PRA over 39.5 (40+)            | HOU @ LAL | draftkings |   7.3  | +14.6% | 0.6%          | lost     |             -1   |                          -0.58 |
| 2026-12-29  | Ryan Kalkbrenner REB over 7.5 (8+)          | ORL @ CHA | draftkings |   6.09 | +13.9% | 0.7%          | lost     |             -1   |                          -0.68 |
| 2026-12-29  | Kevin Durant PTS over 39.5 (40+)            | HOU @ LAL | draftkings |  30    | +13.7% | 0.1%          | lost     |             -1   |                          -0.12 |
| 2026-12-28  | Brandon Williams PA over 29.5 (30+)         | GSW @ PHX | draftkings |  20.8  | +33.1% | 0.4%          | won      |             19.8 |                           8.32 |
| 2026-12-28  | Brandon Williams PTS over 24.5 (25+)        | GSW @ PHX | draftkings |  19.6  | +32.5% | 0.4%          | won      |             18.6 |                           8.18 |
| 2026-12-28  | Brandon Williams PRA over 34.5 (35+)        | GSW @ PHX | draftkings |  24    | +31.8% | 0.4%          | won      |             23   |                           8.05 |
| 2026-12-28  | Brandon Williams PR over 29.5 (30+)         | GSW @ PHX | draftkings |  22    | +28.3% | 0.3%          | won      |             21   |                           7.14 |
| 2026-12-28  | Brandon Williams PA over 24.5 (25+)         | GSW @ PHX | draftkings |   9.2  | +27.8% | 0.9%          | won      |              8.2 |                           6.97 |
| 2026-12-28  | Gary Payton II REB over 7.5 (8+)            | GSW @ PHX | draftkings |  17    | +27.7% | 0.4%          | lost     |             -1   |                          -0.43 |
| 2026-12-28  | Brandon Williams PR over 24.5 (25+)         | GSW @ PHX | draftkings |   9.2  | +23.5% | 0.7%          | won      |              8.2 |                           5.9  |
| 2026-12-28  | Brandon Williams AST over 5.5 (6+)          | GSW @ PHX | draftkings |   8.8  | +14.9% | 0.5%          | lost     |             -1   |                          -0.48 |
| 2026-12-28  | Brandon Williams REB over 5.5 (6+)          | GSW @ PHX | draftkings |  13.8  | +12.9% | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-28  | Gary Payton II PA over 19.5 (20+)           | GSW @ PHX | draftkings |  16    | +12.5% | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-28  | Gary Payton II PA over 14.5 (15+)           | GSW @ PHX | draftkings |   5.35 | +10.3% | 0.6%          | lost     |             -1   |                          -0.59 |
| 2026-12-28  | Miles Bridges AST over 5.5 (6+)             | GSW @ PHX | draftkings |  13.2  | +10.3% | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-28  | Brandon Williams AST over 7.5 (8+)          | GSW @ PHX | draftkings |  25    | +8.3%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-28  | Devin Booker AST over 9.5 (10+)             | GSW @ PHX | draftkings |  17.6  | +7.6%  | 0.1%          | lost     |             -1   |                          -0.12 |
| 2026-12-28  | Jamal Murray PA over 49.5 (50+)             | MIN @ DEN | draftkings |  17.6  | +6.0%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-28  | Jamal Murray PTS over 44.5 (45+)            | MIN @ DEN | draftkings |  22    | +5.8%  | 0.1%          | lost     |             -1   |                          -0.07 |
| 2026-12-28  | Jakob Poeltl AST over 3.5 (4+)              | NOP @ TOR | draftkings |   9.5  | +5.6%  | 0.2%          | won      |              8.5 |                           1.44 |
| 2026-12-28  | Jamal Murray PRA over 54.5 (55+)            | MIN @ DEN | draftkings |  16.6  | +5.4%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-28  | Dejounte Murray AST over 7.5 (8+)           | GSW @ PHX | draftkings |  15.6  | +5.1%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-27  | T.J. McConnell AST over 11.5 (12+)          | IND @ DEN | draftkings |  28    | +51.9% | 0.5%          | lost     |             -1   |                          -0.48 |
| 2026-12-27  | T.J. McConnell PA over 29.5 (30+)           | IND @ DEN | draftkings |  19.4  | +32.2% | 0.4%          | lost     |             -1   |                          -0.44 |
| 2026-12-27  | Joel Embiid PTS over 34.5 (35+)             | PHI @ LAC | draftkings |  27    | +26.5% | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-27  | Brayden Burries PA over 24.5 (25+)          | MIL @ ORL | draftkings |   9.6  | +24.7% | 0.7%          | lost     |             -1   |                          -0.72 |
| 2026-12-27  | T.J. McConnell REB over 5.5 (6+)            | IND @ DEN | draftkings |  16.8  | +24.4% | 0.4%          | lost     |             -1   |                          -0.39 |
| 2026-12-27  | Brayden Burries PA over 29.5 (30+)          | MIL @ ORL | draftkings |  22    | +24.4% | 0.3%          | lost     |             -1   |                          -0.29 |

</details>

## Check news first (EV ≥ 5%, odds ≤ 4)

TODAY.md's "check news first" table: bets that clear the bar but where the model and market disagree by more than 15 points, so something may be missing. Final pre-tip list at the price shown then. Kept apart from best bets; if this stays unprofitable, the flag is doing its job.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     49 |    29 |            18.51 |           37.8 |                  67.9 |                                 25.59 |                   37.7 |
| Last 30 days |    188 |    90 |            22.54 |           12   |                 248.1 |                                 35.15 |                   14.2 |
| Whole season |    338 |   166 |            47.45 |           14   |                 461.9 |                                 78.11 |                   16.9 |

<details><summary>Every check-news bet (338)</summary>

| date (US)   | bet                                  | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:-------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-31  | Maxime Raynaud REB over 5.5 (6+)     | BKN @ SAC | draftkings  |   3.04 | +5.3%  | 0.6%          | won      |             2.04 |                           1.31 |
| 2026-12-30  | Derik Queen REB over 7.5 (8+)        | NOP @ DET | draftkings  |   2.87 | +9.8%  | 1.3%          | won      |             1.87 |                           2.45 |
| 2026-12-30  | Jamal Shead RA under 11.5            | WAS @ TOR | draftkings  |   2    | +6.4%  | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-30  | Brice Sensabaugh PR over 14.5 (15+)  | NYK @ UTA | draftkings  |   3.1  | +5.7%  | 0.7%          | won      |             2.1  |                           1.41 |
| 2026-12-30  | Derik Queen RA over 7.5 (8+)         | NOP @ DET | draftkings  |   1.76 | +5.2%  | 1.7%          | won      |             0.76 |                           1.3  |
| 2026-12-29  | Ryan Kalkbrenner PTS over 4.5 (5+)   | ORL @ CHA | draftkings  |   2.07 | +8.8%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-29  | Cameron Boozer PTS under 14.5        | SAS @ MEM | tab         |   1.95 | +8.6%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-29  | Bennett Stirtz PRA over 14.5 (15+)   | MIL @ OKC | draftkings  |   2.22 | +7.0%  | 1.4%          | won      |             1.22 |                           1.76 |
| 2026-12-29  | Ryan Kalkbrenner REB over 5.5 (6+)   | ORL @ CHA | draftkings  |   2.79 | +6.9%  | 1.0%          | lost     |            -1    |                          -0.96 |
| 2026-12-29  | Scoot Henderson PTS over 8.5 (9+)    | BKN @ POR | sportsbet   |   1.96 | +6.6%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-29  | Dean Wade 3PM under 0.5              | PHI @ SAC | draftkings  |   2.61 | +6.0%  | 0.9%          | lost     |            -1    |                          -0.93 |
| 2026-12-29  | Bennett Stirtz PTS over 8.5 (9+)     | MIL @ OKC | pointsbetau |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.39 |
| 2026-12-29  | Keaton Wagler RA under 7.5           | LAC @ IND | draftkings  |   1.97 | +5.4%  | 1.4%          | won      |             0.97 |                           1.34 |
| 2026-12-29  | AJ Green 3PM under 2.5               | MIL @ OKC | draftkings  |   2.28 | +5.0%  | 1.0%          | won      |             1.28 |                           1.25 |
| 2026-12-28  | Brandon Williams PA over 19.5 (20+)  | GSW @ PHX | draftkings  |   3.99 | +16.1% | 1.3%          | won      |             2.99 |                           4.01 |
| 2026-12-28  | Brandon Williams PR over 19.5 (20+)  | GSW @ PHX | draftkings  |   3.98 | +13.4% | 1.1%          | won      |             2.98 |                           3.37 |
| 2026-12-28  | Brandon Williams PTS over 14.5 (15+) | GSW @ PHX | draftkings  |   3.02 | +9.5%  | 1.2%          | won      |             2.02 |                           2.36 |
| 2026-12-28  | Charles Bassey PTS under 11.5        | GSW @ PHX | pointsbetau |   2    | +8.9%  | 2.0%          | won      |             1    |                           2    |
| 2026-12-28  | Brandon Williams PTS over 11.5 (12+) | GSW @ PHX | pointsbetau |   2    | +7.6%  | 1.9%          | won      |             1    |                           1.89 |
| 2026-12-28  | Gary Payton II REB over 3.5 (4+)     | GSW @ PHX | draftkings  |   2.23 | +5.9%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-12-28  | Charles Bassey PR under 20.5         | GSW @ PHX | draftkings  |   1.96 | +5.6%  | 1.5%          | won      |             0.96 |                           1.39 |
| 2026-12-28  | Gary Payton II PR over 10.5 (11+)    | GSW @ PHX | draftkings  |   1.96 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-27  | T.J. McConnell PA over 19.5 (20+)    | IND @ DEN | draftkings  |   3.56 | +12.3% | 1.2%          | lost     |            -1    |                          -1.2  |
| 2026-12-27  | Brayden Burries PA over 19.5 (20+)   | MIL @ ORL | draftkings  |   3.68 | +11.5% | 1.1%          | lost     |            -1    |                          -1.07 |
| 2026-12-27  | Dominick Barlow PTS under 8.5        | PHI @ LAC | draftkings  |   1.97 | +8.1%  | 2.0%          | won      |             0.97 |                           1.94 |
| 2026-12-27  | T.J. McConnell AST over 5.5 (6+)     | IND @ DEN | draftkings  |   2.36 | +8.1%  | 1.5%          | lost     |            -1    |                          -1.48 |
| 2026-12-27  | Luke Kornet RA under 8.5             | ATL @ SAS | draftkings  |   1.94 | +7.5%  | 2.0%          | won      |             0.94 |                           1.86 |
| 2026-12-27  | Tre Johnson PTS under 9.5            | WAS @ CLE | pointsbetau |   2.05 | +7.4%  | 1.8%          | won      |             1.05 |                           1.85 |
| 2026-12-27  | Max Strus PR over 19.5 (20+)         | PHI @ LAC | draftkings  |   3.43 | +7.0%  | 0.7%          | won      |             2.43 |                           1.75 |
| 2026-12-27  | Anthony Davis AST over 3.5 (4+)      | WAS @ CLE | draftkings  |   3.79 | +6.9%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-27  | Quentin Grimes PRA under 28.5        | MEM @ LAL | draftkings  |   1.93 | +6.8%  | 1.8%          | lost     |            -1    |                          -1.84 |
| 2026-12-27  | Quentin Grimes PTS under 20.5        | MEM @ LAL | draftkings  |   1.92 | +6.6%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-27  | T.J. McConnell RA over 7.5 (8+)      | IND @ DEN | draftkings  |   2.04 | +6.4%  | 1.5%          | won      |             1.04 |                           1.59 |
| 2026-12-27  | Quentin Grimes PR under 24.5         | MEM @ LAL | draftkings  |   1.88 | +6.1%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-12-27  | Jaylen Brown PTS under 22.5          | PHI @ LAC | betright    |   1.95 | +5.8%  | 1.5%          | won      |             0.95 |                           1.43 |
| 2026-12-27  | Brayden Burries AST over 3.5 (4+)    | MIL @ ORL | draftkings  |   2.58 | +5.7%  | 0.9%          | lost     |            -1    |                          -0.9  |
| 2026-12-27  | Quentin Grimes PA under 25.5         | MEM @ LAL | draftkings  |   1.79 | +5.5%  | 1.7%          | lost     |            -1    |                          -1.74 |
| 2026-12-27  | Kenrich Williams PRA over 24.5 (25+) | OKC @ HOU | draftkings  |   3.51 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-27  | Luke Kornet REB under 6.5            | ATL @ SAS | draftkings  |   1.87 | +5.4%  | 1.6%          | won      |             0.87 |                           1.35 |
| 2026-12-27  | Grayson Allen PR over 19.5 (20+)     | CHA @ MIA | draftkings  |   2.61 | +5.3%  | 0.8%          | won      |             1.61 |                           1.32 |
| 2026-12-26  | Brook Lopez PRA over 19.5 (20+)      | MEM @ LAC | draftkings  |   3.78 | +12.1% | 1.1%          | lost     |            -1    |                          -1.09 |
| 2026-12-26  | Trae Young PA over 29.5 (30+)        | POR @ WAS | draftkings  |   3.31 | +11.1% | 1.2%          | lost     |            -1    |                          -1.2  |
| 2026-12-26  | AJ Dybantsa PRA over 34.5 (35+)      | POR @ WAS | draftkings  |   4    | +7.3%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-26  | Brook Lopez PTS over 9.5 (10+)       | MEM @ LAC | sportsbet   |   2.05 | +6.9%  | 1.6%          | won      |             1.05 |                           1.72 |
| 2026-12-26  | Alex Sarr PRA over 18.5 (19+)        | POR @ WAS | draftkings  |   1.96 | +6.8%  | 1.8%          | won      |             0.96 |                           1.69 |
| 2026-12-26  | Alex Sarr PA over 12.5 (13+)         | POR @ WAS | draftkings  |   1.99 | +6.4%  | 1.6%          | won      |             0.99 |                           1.6  |
| 2026-12-26  | Brook Lopez PTS over 8.5 (9+)        | MEM @ LAC | pointsbetau |   1.87 | +5.9%  | 1.7%          | won      |             0.87 |                           1.48 |
| 2026-12-26  | Alex Sarr PTS over 10.5 (11+)        | POR @ WAS | draftkings  |   1.91 | +5.2%  | 1.4%          | won      |             0.91 |                           1.29 |
| 2026-12-26  | Alex Sarr PR over 16.5 (17+)         | POR @ WAS | draftkings  |   1.86 | +5.0%  | 1.5%          | won      |             0.86 |                           1.26 |
| 2026-12-25  | Jaylen Brown PTS under 22.5          | PHI @ LAL | tab         |   1.95 | +7.4%  | 1.9%          | won      |             0.95 |                           1.85 |
| 2026-12-25  | Quentin Grimes PTS under 17.5        | PHI @ LAL | pointsbetau |   1.9  | +5.9%  | 1.7%          | lost     |            -1    |                          -1.65 |
| 2026-12-25  | Tyrese Maxey PTS under 25.5          | PHI @ LAL | betright    |   1.9  | +5.3%  | 1.5%          | lost     |            -1    |                          -1.46 |
| 2026-12-25  | LeBron James PTS under 19.5          | PHI @ LAL | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-23  | Brook Lopez PRA over 19.5 (20+)      | GSW @ LAC | draftkings  |   3.58 | +10.2% | 1.0%          | won      |             2.58 |                           2.55 |
| 2026-12-23  | Baba Miller PTS over 9.5 (10+)       | GSW @ LAC | draftkings  |   2.59 | +7.4%  | 1.2%          | won      |             1.59 |                           1.86 |
| 2026-12-23  | Mikel Brown Jr. PTS under 16.5       | SAS @ BKN | tab         |   1.9  | +7.3%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-23  | Bilal Coulibaly PTS over 5.5 (6+)    | CLE @ WAS | pointsbetau |   2    | +6.7%  | 1.7%          | won      |             1    |                           1.67 |
| 2026-12-23  | Jamal Shead PA over 19.5 (20+)       | TOR @ MEM | draftkings  |   3.66 | +6.2%  | 0.6%          | lost     |            -1    |                          -0.59 |
| 2026-12-23  | Mikel Brown Jr. PA under 21.5        | SAS @ BKN | draftkings  |   1.83 | +5.4%  | 1.6%          | won      |             0.83 |                           1.35 |
| 2026-12-23  | Scoot Henderson AST over 3.5 (4+)    | POR @ BOS | draftkings  |   2.98 | +5.4%  | 0.7%          | won      |             1.98 |                           1.35 |
| 2026-12-23  | Nikola Jokic PTS under 23.5          | DEN @ LAL | betright    |   1.98 | +5.3%  | 1.4%          | won      |             0.98 |                           1.32 |
| 2026-12-23  | Mikel Brown Jr. PRA under 24.5       | SAS @ BKN | draftkings  |   1.81 | +5.1%  | 1.6%          | won      |             0.81 |                           1.28 |
| 2026-12-21  | James Wiseman REB over 5.5 (6+)      | NYK @ CLE | draftkings  |   3.33 | +13.1% | 1.4%          | lost     |            -1    |                          -1.41 |
| 2026-12-21  | Harrison Barnes PRA over 14.5 (15+)  | MIL @ SAS | draftkings  |   3.91 | +12.8% | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-12-21  | Baba Miller PTS over 9.5 (10+)       | DEN @ LAC | draftkings  |   2.91 | +11.8% | 1.6%          | lost     |            -1    |                          -1.55 |
| 2026-12-21  | Ja Morant PRA over 34.5 (35+)        | POR @ BKN | draftkings  |   3.92 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-21  | James Wiseman PR over 9.5 (10+)      | NYK @ CLE | draftkings  |   2.32 | +9.5%  | 1.8%          | lost     |            -1    |                          -1.8  |
| 2026-12-21  | Harrison Barnes PTS over 6.5 (7+)    | MIL @ SAS | pointsbetau |   2.05 | +9.3%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | Carter Bryant PR over 14.5 (15+)     | MIL @ SAS | draftkings  |   2.79 | +8.7%  | 1.2%          | won      |             1.79 |                           2.17 |
| 2026-12-21  | James Wiseman PRA over 9.5 (10+)     | NYK @ CLE | draftkings  |   2.09 | +7.6%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-12-21  | Ja Morant PA over 29.5 (30+)         | POR @ BKN | draftkings  |   3.27 | +7.2%  | 0.8%          | lost     |            -1    |                          -0.8  |
| 2026-12-21  | Luke Kornet PRA under 16.5           | MIL @ SAS | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.75 |
| 2026-12-21  | Baba Miller PA over 9.5 (10+)        | DEN @ LAC | draftkings  |   1.92 | +6.7%  | 1.8%          | won      |             0.92 |                           1.69 |
| 2026-12-21  | Harrison Barnes PR over 9.5 (10+)    | MIL @ SAS | draftkings  |   2.19 | +6.6%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Mikal Bridges PRA over 24.5 (25+)    | NYK @ CLE | draftkings  |   2.63 | +6.4%  | 1.0%          | won      |             1.63 |                           1.6  |
| 2026-12-21  | Luke Kornet PR under 14.5            | MIL @ SAS | draftkings  |   1.93 | +6.0%  | 1.6%          | won      |             0.93 |                           1.5  |
| 2026-12-21  | Harrison Barnes PA over 9.5 (10+)    | MIL @ SAS | draftkings  |   2.51 | +5.9%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-21  | Baba Miller PR over 14.5 (15+)       | DEN @ LAC | draftkings  |   2.71 | +5.8%  | 0.9%          | lost     |            -1    |                          -0.85 |
| 2026-12-20  | Anthony Davis AST over 3.5 (4+)      | WAS @ BKN | draftkings  |   3.65 | +9.5%  | 0.9%          | lost     |            -1    |                          -0.9  |
| 2026-12-20  | Kyle Kuzma PR over 24.5 (25+)        | GSW @ MIL | draftkings  |   3.84 | +9.5%  | 0.8%          | lost     |            -1    |                          -0.83 |
| 2026-12-20  | Kyle Kuzma PTS over 14.5 (15+)       | GSW @ MIL | pointsbetau |   2.05 | +6.4%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-20  | Zuby Ejiofor REB over 5.5 (6+)       | OKC @ ATL | draftkings  |   3.31 | +6.2%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-20  | AJ Green 3PM under 2.5               | GSW @ MIL | draftkings  |   2.17 | +5.9%  | 1.2%          | won      |             1.17 |                           1.46 |
| 2026-12-20  | Mitchell Robinson PR under 15.5      | DET @ BOS | draftkings  |   1.92 | +5.8%  | 1.6%          | lost     |            -1    |                          -1.58 |
| 2026-12-20  | Trae Young PA over 29.5 (30+)        | WAS @ BKN | draftkings  |   3.32 | +5.5%  | 0.6%          | won      |             2.32 |                           1.39 |
| 2026-12-20  | Isaiah Joe PTS under 14.5            | DET @ BOS | sportsbet   |   1.96 | +5.5%  | 1.4%          | won      |             0.96 |                           1.38 |
| 2026-12-20  | Oso Ighodaro REB over 5.5 (6+)       | PHX @ MEM | draftkings  |   3.15 | +5.0%  | 0.6%          | won      |             2.15 |                           1.27 |
| 2026-12-19  | Santi Aldama REB over 5.5 (6+)       | CHI @ DAL | draftkings  |   2.75 | +8.4%  | 1.2%          | won      |             1.75 |                           2.1  |
| 2026-12-19  | Ryan Kalkbrenner PTS over 4.5 (5+)   | POR @ CHA | draftkings  |   2.08 | +8.4%  | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-19  | Santi Aldama PR over 19.5 (20+)      | CHI @ DAL | draftkings  |   3.35 | +7.2%  | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-19  | Santi Aldama PRA over 19.5 (20+)     | CHI @ DAL | draftkings  |   2.49 | +5.8%  | 1.0%          | lost     |            -1    |                          -0.97 |
| 2026-12-19  | Nikola Jokic PTS under 25.5          | LAL @ DEN | tab         |   1.95 | +5.1%  | 1.3%          | won      |             0.95 |                           1.27 |
| 2026-12-18  | Jusuf Nurkic PTS over 6.5 (7+)       | UTA @ BOS | pointsbetau |   2.1  | +9.9%  | 2.0%          | won      |             1.1  |                           2.2  |
| 2026-12-18  | Sam Hauser PR over 14.5 (15+)        | UTA @ BOS | draftkings  |   3.83 | +9.0%  | 0.8%          | won      |             2.83 |                           2.26 |
| 2026-12-18  | Sam Hauser PTS over 9.5 (10+)        | UTA @ BOS | draftkings  |   3.06 | +6.5%  | 0.8%          | won      |             2.06 |                           1.63 |
| 2026-12-18  | Nikola Vucevic REB under 6.5         | ORL @ BKN | draftkings  |   2.01 | +6.4%  | 1.6%          | lost     |            -1    |                          -1.59 |
| 2026-12-18  | Sam Merrill 3PM under 1.5            | CLE @ DET | draftkings  |   2.42 | +5.8%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-18  | Dylan Harper PTS under 18.5          | CHI @ SAS | draftkings  |   1.98 | +5.5%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-18  | Sam Hauser PA over 9.5 (10+)         | UTA @ BOS | draftkings  |   2.34 | +5.3%  | 1.0%          | won      |             1.34 |                           1.33 |
| 2026-12-18  | Isaiah Jackson RA over 6.5 (7+)      | LAC @ MIA | draftkings  |   2.07 | +5.2%  | 1.2%          | lost     |            -1    |                          -1.22 |

</details>

## Not on Sportsbet (EV ≥ 5%, odds ≤ 4)

TODAY.md's "not on Sportsbet" table: bets that meet the best-bets rules (EV ≥ 5%, odds ≤ 4, no news flag), but in a market Sportsbet doesn't list (bookie_markets.json), so only other books have them. Final pre-tip list at the price shown then.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |      6 |     5 |             7.24 |          120.7 |                   6.2 |                                  6.97 |                  111.7 |
| Last 30 days |     25 |    12 |             8.06 |           32.2 |                  25.9 |                                  4.39 |                   16.9 |
| Whole season |     42 |    19 |             5.15 |           12.3 |                  49.9 |                                  1.58 |                    3.2 |

<details><summary>Every not-on-Sportsbet bet (42)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-30  | Brice Sensabaugh PTS over 11.5 (12+)      | NYK @ UTA | draftkings  |   3.46 | +6.4%  | 0.7%          | won      |             2.46 |                           1.6  |
| 2026-12-30  | Brandon Williams AST over 4.5 (5+)        | HOU @ GSW | draftkings  |   3.81 | +6.3%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-30  | Deandre Ayton PTS under 6.5               | WAS @ TOR | pointsbetau |   2    | +5.5%  | 1.4%          | won      |             1    |                           1.38 |
| 2026-12-30  | Dean Wade PTS under 4.5                   | PHI @ PHX | pointsbetau |   2.1  | +5.1%  | 1.2%          | won      |             1.1  |                           1.28 |
| 2026-12-27  | Joel Embiid REB over 8.5 (9+)             | PHI @ LAC | draftkings  |   3.68 | +5.2%  | 0.5%          | won      |             2.68 |                           1.29 |
| 2026-12-26  | Max Christie PTS over 6.5 (7+)            | PHX @ DAL | sportsbet   |   2    | +8.3%  | 2.0%          | won      |             1    |                           2    |
| 2026-12-25  | Matisse Thybulle PTS under 6.5            | PHI @ LAL | tab         |   1.95 | +5.9%  | 1.6%          | lost     |            -1    |                          -1.56 |
| 2026-12-25  | Sam Hauser PTS over 5.5 (6+)              | MIA @ BOS | neds        |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-12-23  | Domantas Sabonis REB over 14.5 (15+)      | DAL @ SAC | draftkings  |   3.95 | +6.2%  | 0.5%          | lost     |            -1    |                          -0.53 |
| 2026-12-23  | Derrick Jones Jr. PTS under 7.5           | DEN @ LAL | tab         |   2    | +5.2%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2026-12-21  | Carter Bryant PTS over 11.5 (12+)         | MIL @ SAS | draftkings  |   3.87 | +6.4%  | 0.6%          | won      |             2.87 |                           1.61 |
| 2026-12-21  | Sidy Cissoko PTS over 5.5 (6+)            | POR @ BKN | draftkings  |   2.1  | +5.4%  | 1.2%          | lost     |            -1    |                          -1.23 |
| 2026-12-20  | Pascal Siakam AST over 4.5 (5+)           | IND @ LAC | draftkings  |   3.75 | +6.0%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-20  | Immanuel Quickley AST over 8.5 (9+)       | HOU @ TOR | draftkings  |   3.8  | +5.9%  | 0.5%          | lost     |            -1    |                          -0.53 |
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
| Last 7 days  |     57 |    24 |             5.72 |           10   |                  52.5 |                                  4.08 |                    7.8 |         2.5 |             49.1 |                          28 |                         1.7 |                  39.3 |
| Last 30 days |    198 |    78 |             7.47 |            3.8 |                 164.8 |                                -18.78 |                  -11.4 |         1   |             46.5 |                          85 |                         3.4 |                  45.9 |
| Whole season |    358 |   145 |             7.99 |            2.2 |                 291.7 |                                -10    |                   -3.4 |         2.2 |             51.7 |                         154 |                         4.7 |                  50.6 |

<details><summary>Every bet that showed at any time (odds = first price shown) (358)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-31  | Kenrich Williams PTS over 9.5 (10+)       | MIA @ OKC | draftkings  |   2.56 | +19.9% | 2.0%          | won      |             1.56 |                           3.12 |
| 2026-12-31  | Ryan Kalkbrenner PTS over 4.5 (5+)        | SAS @ CHA | draftkings  |   2.1  | +10.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-31  | Jalen Brunson PTS over 25.5 (26+)         | NYK @ PHX | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-31  | CJ McCollum PA over 19.5 (20+)            | MIL @ ATL | draftkings  |   3.98 | +5.0%  | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-31  | Marvin Bagley III REB over 5.5 (6+)       | DEN @ MIN | draftkings  |   3.29 | +4.5%  | 0.5%          | won      |             2.29 |                           1.15 |
| 2026-12-31  | Quentin Grimes AST over 3.5 (4+)          | LAL @ NOP | draftkings  |   3.67 | +4.4%  | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-31  | Nate Ament PTS under 9.5                  | MIL @ ATL | pointsbetau |   2    | +4.1%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-31  | Quentin Grimes REB over 3.5 (4+)          | LAL @ NOP | draftkings  |   3.11 | +3.8%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-30  | GSW to win                                | HOU @ GSW | draftkings  |   2.84 | +9.1%  | 1.2%          | won      |             1.84 |                           2.26 |
| 2026-12-30  | Trae Young PA over 34.5 (35+)             | WAS @ TOR | draftkings  |   3.98 | +7.1%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-30  | Brice Sensabaugh PR over 14.5 (15+)       | NYK @ UTA | draftkings  |   3.06 | +5.7%  | 0.7%          | won      |             2.06 |                           1.38 |
| 2026-12-30  | Brandon Williams PRA over 24.5 (25+)      | HOU @ GSW | draftkings  |   3.98 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-30  | Miles Bridges AST over 3.5 (4+)           | PHI @ PHX | draftkings  |   3.89 | +2.1%  | 0.2%          | won      |             2.89 |                           0.61 |
| 2026-12-30  | Jeremiah Fears STL over 1.5 (2+)          | NOP @ DET | draftkings  |   3.6  | -1.4%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-30  | Tre Johnson REB over 3.5 (4+)             | WAS @ TOR | draftkings  |   3.85 | -7.3%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-30  | Bryce McGowens PTS over 7.5 (8+)          | NOP @ DET | tab         |   2    | -8.6%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | MEM to win                                | SAS @ MEM | draftkings  |   3.08 | +13.5% | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-29  | Naji Marshall REB over 3.5 (4+)           | MIA @ DAL | draftkings  |   3.94 | +10.8% | 0.8%          | lost     |            -1    |                          -0.76 |
| 2026-12-29  | Ryan Kalkbrenner PTS over 4.5 (5+)        | ORL @ CHA | draftkings  |   2.08 | +8.8%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-29  | Cameron Boozer PTS under 14.5             | SAS @ MEM | tab         |   1.95 | +8.6%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-29  | Tyrese Maxey PTS under 27.5               | PHI @ SAC | betright    |   1.98 | +8.1%  | 2.0%          | won      |             0.98 |                           1.96 |
| 2026-12-29  | Anfernee Simons PTS under 10.5            | PHI @ SAC | tab         |   1.95 | +7.2%  | 1.9%          | won      |             0.95 |                           1.8  |
| 2026-12-29  | Walker Kessler PTS under 10.5             | HOU @ LAL | betright    |   2    | +5.7%  | 1.4%          | lost     |            -1    |                          -1.41 |
| 2026-12-29  | Kevin Durant PRA over 34.5 (35+)          | HOU @ LAL | draftkings  |   3.48 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-29  | Egor Demin PTS under 9.5                  | BKN @ POR | tab         |   2    | +5.4%  | 1.3%          | won      |             1    |                           1.34 |
| 2026-12-29  | Max Strus PTS over 8.5 (9+)               | LAC @ IND | pointsbetau |   2.05 | +5.3%  | 1.3%          | won      |             1.05 |                           1.33 |
| 2026-12-29  | Ousmane Dieng PRA over 19.5 (20+)         | MIL @ OKC | draftkings  |   3.78 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-29  | Jrue Holiday PRA over 24.5 (25+)          | BKN @ POR | draftkings  |   3.87 | +5.2%  | 0.4%          | won      |             2.87 |                           1.29 |
| 2026-12-29  | Kobe Sanders PTS over 7.5 (8+)            | LAC @ IND | tab         |   1.8  | +2.8%  | 0.9%          | lost     |            -1    |                          -0.87 |
| 2026-12-29  | Tyler Herro AST over 5.5 (6+)             | MIL @ OKC | draftkings  |   3.27 | -1.4%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | LAC to win                                | LAC @ IND | draftkings  |   3.97 | -5.2%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | Brayden Burries AST over 3.5 (4+)         | MIL @ OKC | draftkings  |   3.23 | -7.1%  | 0.0%          | won      |             2.23 |                           0    |
| 2026-12-28  | Brandon Williams REB over 3.5 (4+)        | GSW @ PHX | draftkings  |   3.62 | +7.5%  | 0.7%          | won      |             2.62 |                           1.7  |
| 2026-12-28  | Khaman Maluach PTS under 8.5              | GSW @ PHX | tab         |   1.95 | +5.2%  | 1.4%          | won      |             0.95 |                           1.29 |
| 2026-12-28  | Devin Booker PTS under 30.5               | GSW @ PHX | unibet      |   1.92 | +4.7%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-28  | Miles Bridges AST over 3.5 (4+)           | GSW @ PHX | draftkings  |   3.52 | +4.2%  | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-27  | Brice Sensabaugh PTS over 11.5 (12+)      | UTA @ SAC | draftkings  |   2.44 | +16.9% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-27  | Nikola Topic PTS over 11.5 (12+)          | OKC @ HOU | draftkings  |   2.59 | +12.6% | 2.0%          | won      |             1.59 |                           3.13 |
| 2026-12-27  | Will Riley PTS over 11.5 (12+)            | WAS @ CLE | draftkings  |   2.4  | +7.8%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-27  | Anthony Davis AST over 3.5 (4+)           | WAS @ CLE | draftkings  |   3.61 | +6.9%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-27  | Cameron Boozer PTS under 12.5             | MEM @ LAL | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-27  | Grayson Allen PTS over 19.5 (20+)         | CHA @ MIA | draftkings  |   3.81 | +4.3%  | 0.4%          | won      |             2.81 |                           1.12 |
| 2026-12-27  | Carter Bryant PTS over 6.5 (7+)           | ATL @ SAS | draftkings  |   2.06 | +3.5%  | 0.8%          | won      |             1.06 |                           0.89 |
| 2026-12-27  | LAL to win                                | MEM @ LAL | draftkings  |   2.04 | -0.9%  | 0.0%          | won      |             1.04 |                           0    |
| 2026-12-26  | Will Riley PTS over 9.5 (10+)             | POR @ WAS | tab         |   1.9  | +9.8%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-26  | Grant Williams PTS over 8.5 (9+)          | CHA @ ATL | draftkings  |   2.03 | +8.5%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-26  | Ace Bailey PTS over 14.5 (15+)            | IND @ UTA | draftkings  |   2.17 | +8.1%  | 1.7%          | lost     |            -1    |                          -1.68 |
| 2026-12-26  | Keaton Wagler PTS under 15.5              | MEM @ LAC | tab         |   1.95 | +7.9%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-26  | Zuby Ejiofor REB over 5.5 (6+)            | CHA @ ATL | draftkings  |   3.82 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-26  | Cameron Boozer PTS under 12.5             | MEM @ LAC | unibet      |   2    | +4.6%  | 1.2%          | won      |             1    |                           1.16 |
| 2026-12-26  | Scoot Henderson PA over 19.5 (20+)        | POR @ WAS | draftkings  |   3.7  | +3.3%  | 0.3%          | lost     |            -1    |                          -0.34 |
| 2026-12-26  | Alex Sarr PTS over 11.5 (12+)             | POR @ WAS | pointsbetau |   1.87 | +2.7%  | 0.8%          | won      |             0.87 |                           0.68 |
| 2026-12-26  | WAS to win                                | POR @ WAS | draftkings  |   3.49 | -2.4%  | 0.0%          | won      |             2.49 |                           0    |
| 2026-12-26  | CHI to win                                | DET @ CHI | draftkings  |   2.6  | -4.0%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-26  | Bilal Coulibaly PTS over 9.5 (10+)        | POR @ WAS | tab         |   2    | -7.3%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-25  | Julian Strawther PTS under 10.5           | DEN @ GSW | tab         |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-25  | Sam Hauser PTS over 5.5 (6+)              | MIA @ BOS | neds        |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-12-25  | Josh Hart PTS over 8.5 (9+)               | SAS @ NYK | pointsbetau |   2    | +5.0%  | 1.2%          | won      |             1    |                           1.25 |
| 2026-12-25  | NYK to win                                | SAS @ NYK | draftkings  |   2.71 | -5.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-25  | OKC to win                                | OKC @ MIN | draftkings  |   2.77 | -6.7%  | 0.0%          | won      |             1.77 |                           0    |
| 2026-12-25  | LAL to win                                | PHI @ LAL | draftkings  |   1.96 | -10.2% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | LAC to win                                | GSW @ LAC | draftkings  |   2.86 | +7.5%  | 1.1%          | won      |             1.86 |                           1.95 |
| 2026-12-23  | PHI to win                                | HOU @ PHI | draftkings  |   2.96 | +5.6%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-23  | Will Riley PTS over 9.5 (10+)             | CLE @ WAS | draftkings  |   2.09 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.25 |
| 2026-12-23  | Anthony Black PTS over 11.5 (12+)         | CHA @ ORL | unibet      |   1.91 | +5.4%  | 1.5%          | won      |             0.91 |                           1.36 |
| 2026-12-23  | Saddiq Bey PTS over 14.5 (15+)            | OKC @ NOP | draftkings  |   2.34 | +5.4%  | 1.0%          | won      |             1.34 |                           1.35 |
| 2026-12-23  | Dominick Barlow PTS under 7.5             | HOU @ PHI | tab         |   1.95 | +5.3%  | 1.4%          | won      |             0.95 |                           1.32 |
| 2026-12-23  | Will Riley PTS over 7.5 (8+)              | CLE @ WAS | unibet      |   1.83 | +4.7%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-23  | SAC to win                                | DAL @ SAC | draftkings  |   3.42 | -0.1%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Ja'Kobe Walter PTS over 11.5 (12+)        | TOR @ MEM | draftkings  |   2.11 | -0.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Immanuel Quickley PTS over 19.5 (20+)     | TOR @ MEM | draftkings  |   2.09 | -2.9%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Marcus Smart PTS over 8.5 (9+)            | HOU @ PHI | pointsbetau |   2.05 | -5.1%  | 0.0%          | won      |             1.05 |                           0    |
| 2026-12-23  | UTA to win                                | UTA @ NYK | draftkings  |   3.49 | -5.3%  | 0.0%          | won      |             2.49 |                           0    |
| 2026-12-22  | Anthony Davis AST over 3.5 (4+)           | TOR @ WAS | draftkings  |   3.59 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-22  | Morez Johnson Jr. PTS under 10.5          | DAL @ GSW | tab         |   1.95 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-21  | Cameron Boozer PTS over 14.5 (15+)        | MEM @ NOP | draftkings  |   2.97 | +35.7% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | James Wiseman PR over 14.5 (15+)          | NYK @ CLE | draftkings  |   3.99 | +23.1% | 1.2%          | lost     |            -1    |                          -1.17 |
| 2026-12-21  | Ja Morant PRA over 34.5 (35+)             | POR @ BKN | draftkings  |   3.93 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-21  | Moritz Wagner PTS over 7.5 (8+)           | POR @ BKN | tab         |   1.95 | +8.0%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-21  | Carter Bryant PTS over 8.5 (9+)           | MIL @ SAS | pointsbetau |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-21  | Max Strus PTS over 10.5 (11+)             | DEN @ LAC | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Jrue Holiday AST over 5.5 (6+)            | POR @ BKN | draftkings  |   3.76 | +5.6%  | 0.5%          | won      |             2.76 |                           1.49 |
| 2026-12-21  | Mikal Bridges PTS over 19.5 (20+)         | NYK @ CLE | draftkings  |   3.83 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-21  | Carter Bryant PRA over 19.5 (20+)         | MIL @ SAS | draftkings  |   3.65 | +5.1%  | 0.5%          | won      |             2.65 |                           1.27 |
| 2026-12-21  | Stephon Castle AST over 9.5 (10+)         | MIL @ SAS | draftkings  |   3.9  | -1.4%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-21  | BKN to win                                | POR @ BKN | draftkings  |   3.79 | -4.0%  | 0.0%          | won      |             2.79 |                           0    |
| 2026-12-21  | SAS to win                                | MIL @ SAS | draftkings  |   1.28 | -6.1%  | 0.0%          | won      |             0.28 |                           0    |
| 2026-12-20  | MIL to win                                | GSW @ MIL | draftkings  |   3.11 | +48.4% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Alex Sarr PTS over 11.5 (12+)             | WAS @ BKN | draftkings  |   2.69 | +16.2% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | AJ Green PTS over 7.5 (8+)                | GSW @ MIL | pointsbetau |   1.87 | +11.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Kyle Kuzma PTS over 19.5 (20+)            | GSW @ MIL | draftkings  |   3.89 | +9.2%  | 0.7%          | lost     |            -1    |                          -0.73 |
| 2026-12-20  | Bam Adebayo PTS over 19.5 (20+)           | SAC @ MIA | draftkings  |   2.05 | +7.4%  | 1.7%          | won      |             1.05 |                           1.77 |
| 2026-12-20  | Darius Garland PTS over 18.5 (19+)        | IND @ LAC | pointsbetau |   2    | +6.7%  | 1.7%          | lost     |            -1    |                          -1.67 |
| 2026-12-20  | Zuby Ejiofor REB over 5.5 (6+)            | OKC @ ATL | draftkings  |   3.31 | +6.2%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-20  | Baylor Scheierman PTS over 6.5 (7+)       | DET @ BOS | draftkings  |   2.01 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.44 |
| 2026-12-20  | Trae Young PA over 29.5 (30+)             | WAS @ BKN | draftkings  |   3.33 | +5.5%  | 0.6%          | won      |             2.33 |                           1.4  |
| 2026-12-20  | Sam Hauser PTS over 9.5 (10+)             | DET @ BOS | draftkings  |   3.94 | +5.1%  | 0.4%          | lost     |            -1    |                          -0.43 |
| 2026-12-20  | Jusuf Nurkic PR over 19.5 (20+)           | UTA @ CLE | draftkings  |   3.49 | +5.1%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2026-12-20  | Shai Gilgeous-Alexander AST over 7.5 (8+) | OKC @ ATL | draftkings  |   3.96 | +4.8%  | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-20  | Ivica Zubac PTS under 14.5                | IND @ LAC | tab         |   1.95 | +4.8%  | 1.2%          | lost     |            -1    |                          -1.25 |

</details>

CLV vs Aussie close uses the Australian books' own closing prices (Sportsbet, TAB, PointsBet and others, margin removed, averaged) for the same bet, where they priced it. That's the market you bet into, so it's the more relevant test; Aussie books often only list points props, so coverage is partial.

CLV (closing-line value) compares the price taken with the final no-vig market price before tip. Positive CLV over a few hundred bets is the earliest reliable sign of a real edge; ROI swings for months.

## Best player props per game (main lines)

The "Best player props" box in each game's section of TODAY.md: every main-line prop with positive EV, no news flag and offered at Sportsbet, as listed on the last update before tip, graded at the price shown then. These include edges under 5%, so expect a thinner margin than best bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    343 |   172 |            -4.43 |           -1.3 |                 149.4 |                                  3.85 |                    2.6 |
| Last 30 days |   1014 |   518 |             8.9  |            0.9 |                 430.5 |                                  4.45 |                    1   |
| Whole season |   1774 |   883 |           -26.44 |           -1.5 |                 729.5 |                                  2.58 |                    0.4 |

<details><summary>Every graded game prop (1774)</summary>

| date (US)   | bet                                     | game      | book         |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:----------------------------------------|:----------|:-------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-31  | Kenrich Williams PTS over 9.5 (10+)     | MIA @ OKC | draftkings   |   2.56 | +19.9% | 2.0%          | won      |             1.56 |                           3.12 |
| 2026-12-31  | Ryan Kalkbrenner PTS over 4.5 (5+)      | SAS @ CHA | draftkings   |   2.1  | +10.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-31  | Jalen Brunson PTS over 25.5 (26+)       | NYK @ PHX | pointsbetau  |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-31  | CJ McCollum PTS over 11.5 (12+)         | MIL @ ATL | draftkings   |   2.01 | +4.7%  | 1.2%          | won      |             1.01 |                           1.17 |
| 2026-12-31  | Evan Mobley PTS under 17.5              | LAC @ CLE | tab          |   1.95 | +4.2%  | 1.1%          | lost     |            -1    |                          -1.11 |
| 2026-12-31  | Nate Ament PTS under 9.5                | MIL @ ATL | pointsbetau  |   2    | +4.1%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-31  | Marvin Bagley III PTS over 6.5 (7+)     | DEN @ MIN | unibet       |   1.97 | +3.7%  | 1.0%          | lost     |            -1    |                          -0.96 |
| 2026-12-31  | Aaron Gordon PTS under 13.5             | LAC @ CLE | betright     |   2    | +3.2%  | 0.8%          | won      |             1    |                           0.81 |
| 2026-12-31  | Bennett Stirtz PTS over 8.5 (9+)        | MIA @ OKC | draftkings   |   1.93 | +2.9%  | 0.8%          | won      |             0.93 |                           0.72 |
| 2026-12-31  | Quentin Grimes PTS over 10.5 (11+)      | LAL @ NOP | neds         |   1.88 | +2.7%  | 0.8%          | won      |             0.88 |                           0.68 |
| 2026-12-31  | Nikola Jokic PTS under 26.5             | DEN @ MIN | sportsbet    |   1.96 | +2.5%  | 0.6%          | won      |             0.96 |                           0.61 |
| 2026-12-31  | Donte DiVincenzo PTS over 10.5 (11+)    | DEN @ MIN | sportsbet    |   2.02 | +2.4%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-31  | Kelly Oubre Jr. PTS under 13.5          | ORL @ IND | pointsbetau  |   1.95 | +2.4%  | 0.6%          | won      |             0.95 |                           0.59 |
| 2026-12-31  | Egor Demin PTS under 8.5                | BKN @ SAC | draftkings   |   2    | +2.3%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-31  | Zach LaVine PTS under 17.5              | BKN @ SAC | pointsbetau  |   2.05 | +2.3%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-31  | Collin Gillespie PTS under 12.5         | NYK @ PHX | tab          |   1.95 | +2.2%  | 0.6%          | won      |             0.95 |                           0.54 |
| 2026-12-31  | Klay Thompson PTS under 13.5            | MIA @ OKC | unibet       |   1.88 | +2.1%  | 0.6%          | won      |             0.88 |                           0.53 |
| 2026-12-31  | Dyson Daniels PTS under 11.5            | MIL @ ATL | pointsbetau  |   2.05 | +2.0%  | 0.5%          | won      |             1.05 |                           0.49 |
| 2026-12-31  | Trey Murphy III PTS under 16.5          | BKN @ SAC | pointsbetau  |   2    | +1.8%  | 0.4%          | lost     |            -1    |                          -0.45 |
| 2026-12-31  | Pascal Siakam PTS over 20.5 (21+)       | ORL @ IND | sportsbet    |   2    | +1.6%  | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-31  | Moussa Diabate PTS over 8.5 (9+)        | SAS @ CHA | draftkings   |   1.93 | +1.6%  | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-31  | Kingston Flemings PTS under 12.5        | MIL @ ATL | draftkings   |   1.93 | +1.6%  | 0.4%          | won      |             0.93 |                           0.41 |
| 2026-12-31  | Julius Randle PTS under 23.5            | BKN @ SAC | tab          |   1.9  | +1.6%  | 0.4%          | won      |             0.9  |                           0.4  |
| 2026-12-31  | Precious Achiuwa PTS over 11.5 (12+)    | BKN @ SAC | pointsbetau  |   2.1  | +1.6%  | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-12-31  | Nickeil Alexander-Walker PTS under 22.5 | MIL @ ATL | pointsbetau  |   2    | +1.6%  | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-31  | Brook Lopez PTS over 10.5 (11+)         | LAC @ CLE | draftkings   |   1.97 | +1.6%  | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-31  | Collin Gillespie 3PM under 2.5          | NYK @ PHX | draftkings   |   2.11 | +1.5%  | 0.3%          | won      |             1.11 |                           0.37 |
| 2026-12-31  | Devin Booker PTS under 28.5             | NYK @ PHX | betright     |   1.94 | +1.2%  | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-31  | Julian Strawther PTS under 12.5         | DEN @ MIN | betright     |   1.94 | +1.0%  | 0.3%          | lost     |            -1    |                          -0.27 |
| 2026-12-31  | Mikel Brown Jr. 3PM under 2.5           | BKN @ SAC | draftkings   |   2.14 | +1.0%  | 0.2%          | lost     |            -1    |                          -0.21 |
| 2026-12-31  | Ayo Dosunmu PTS over 18.5 (19+)         | DEN @ MIN | sportsbet    |   2    | +0.9%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-31  | Wendell Carter Jr. RA over 9.5 (10+)    | ORL @ IND | draftkings   |   1.95 | +0.9%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-31  | Danny Wolf PTS over 8.5 (9+)            | BKN @ SAC | draftkings   |   2.04 | +0.7%  | 0.2%          | won      |             1.04 |                           0.18 |
| 2026-12-31  | Aaron Gordon PTS under 14.5             | LAC @ CLE | pointsbetau  |   1.83 | +0.6%  | 0.2%          | won      |             0.83 |                           0.16 |
| 2026-12-31  | Andrew Nembhard PTS under 12.5          | ORL @ IND | pointsbetau  |   1.95 | +0.6%  | 0.2%          | won      |             0.95 |                           0.15 |
| 2026-12-31  | AJ Green 3PM under 2.5                  | MIL @ ATL | draftkings   |   2.08 | +0.6%  | 0.1%          | lost     |            -1    |                          -0.14 |
| 2026-12-31  | Andrew Nembhard PTS under 13.5          | ORL @ IND | tab          |   1.85 | +0.6%  | 0.2%          | won      |             0.85 |                           0.14 |
| 2026-12-31  | Quentin Grimes AST over 2.5 (3+)        | LAL @ NOP | draftkings   |   2.08 | +0.6%  | 0.1%          | won      |             1.08 |                           0.14 |
| 2026-12-31  | Karl-Anthony Towns AST over 3.5 (4+)    | NYK @ PHX | draftkings   |   1.9  | +0.6%  | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-31  | Dylan Harper PTS under 18.5             | SAS @ CHA | betright     |   1.92 | +0.5%  | 0.1%          | won      |             0.92 |                           0.13 |
| 2026-12-31  | Mikel Brown Jr. PRA under 24.5          | BKN @ SAC | draftkings   |   1.86 | +0.4%  | 0.1%          | won      |             0.86 |                           0.11 |
| 2026-12-31  | Brandon Ingram PTS under 18.5           | LAC @ CLE | betright     |   1.96 | +0.4%  | 0.1%          | won      |             0.96 |                           0.11 |
| 2026-12-31  | CJ McCollum PR over 13.5 (14+)          | MIL @ ATL | draftkings   |   1.88 | +0.4%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-31  | CJ McCollum PA over 13.5 (14+)          | MIL @ ATL | draftkings   |   1.78 | +0.4%  | 0.1%          | won      |             0.78 |                           0.1  |
| 2026-12-31  | Mikel Brown Jr. PR under 19.5           | BKN @ SAC | draftkings   |   1.94 | +0.3%  | 0.1%          | won      |             0.94 |                           0.08 |
| 2026-12-31  | Marvin Bagley III PR over 10.5 (11+)    | DEN @ MIN | draftkings   |   1.85 | +0.3%  | 0.1%          | won      |             0.85 |                           0.09 |
| 2026-12-31  | Sam Merrill PTS over 9.5 (10+)          | LAC @ CLE | betright     |   1.94 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.08 |
| 2026-12-31  | Trey Lyles PRA over 15.5 (16+)          | DEN @ MIN | draftkings   |   1.85 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-31  | Kris Dunn PA under 11.5                 | DEN @ MIN | draftkings   |   1.79 | +0.3%  | 0.1%          | won      |             0.79 |                           0.08 |
| 2026-12-31  | CJ McCollum PA over 14.5 (15+)          | MIL @ ATL | draftkings   |   1.97 | +0.3%  | 0.1%          | won      |             0.97 |                           0.07 |
| 2026-12-31  | Rudy Gobert PTS under 12.5              | DEN @ MIN | tab          |   1.95 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.07 |
| 2026-12-31  | Ousmane Dieng PTS over 7.5 (8+)         | MIL @ ATL | sportsbet    |   1.88 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-31  | Quentin Grimes PR over 13.5 (14+)       | LAL @ NOP | draftkings   |   1.79 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.05 |
| 2026-12-31  | Julian Champagnie PTS over 9.5 (10+)    | SAS @ CHA | pointsbetau  |   2.1  | +0.1%  | 0.0%          | won      |             1.1  |                           0.03 |
| 2026-12-31  | Quentin Grimes PA over 13.5 (14+)       | LAL @ NOP | draftkings   |   1.85 | +0.1%  | 0.0%          | won      |             0.85 |                           0.03 |
| 2026-12-31  | Grayson Allen PTS under 14.5            | SAS @ CHA | tab          |   1.85 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.03 |
| 2026-12-31  | Jaden McDaniels RA over 9.5 (10+)       | DEN @ MIN | draftkings   |   2.03 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.02 |
| 2026-12-31  | Keegan Murray PTS under 10.5            | BKN @ SAC | pointsbetau  |   2    | +0.1%  | 0.0%          | won      |             1    |                           0.01 |
| 2026-12-31  | Derik Queen RA under 11.5               | LAL @ NOP | draftkings   |   2.01 | +0.0%  | 0.0%          | lost     |            -1    |                          -0.01 |
| 2026-12-31  | Trendon Watford REB under 4.5           | LAL @ NOP | draftkings   |   1.99 | +0.0%  | 0.0%          | won      |             0.99 |                           0.01 |
| 2026-12-31  | Maxime Raynaud PTS over 7.5 (8+)        | BKN @ SAC | draftkings   |   1.98 | +0.0%  | 0.0%          | won      |             0.98 |                           0.01 |
| 2026-12-31  | Trey Lyles REB over 5.5 (6+)            | DEN @ MIN | draftkings   |   2.04 | +0.0%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-31  | Kel'el Ware PTS under 16.5              | MIL @ ATL | tab          |   1.9  | +0.0%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-31  | Grayson Allen PR under 17.5             | SAS @ CHA | draftkings   |   1.87 | +0.0%  | 0.0%          | lost     |            -1    |                          -0.01 |
| 2026-12-31  | CJ McCollum PTS over 10.5 (11+)         | MIL @ ATL | draftkings   |   1.79 | +0.0%  | 0.0%          | won      |             0.79 |                           0    |
| 2026-12-30  | Derik Queen PTS over 9.5 (10+)          | NOP @ DET | sportsbet    |   1.96 | +4.9%  | 1.3%          | won      |             0.96 |                           1.22 |
| 2026-12-30  | Collin Murray-Boyles PTS under 16.5     | WAS @ TOR | tab          |   1.95 | +4.2%  | 1.1%          | won      |             0.95 |                           1.04 |
| 2026-12-30  | Brandon Williams PTS over 13.5 (14+)    | HOU @ GSW | pointsbetau  |   2    | +4.1%  | 1.0%          | won      |             1    |                           1.03 |
| 2026-12-30  | VJ Edgecombe PTS under 15.5             | PHI @ PHX | pointsbetau  |   2.05 | +3.9%  | 0.9%          | won      |             1.05 |                           0.98 |
| 2026-12-30  | Payton Pritchard PTS under 15.5         | BOS @ CHI | draftkings   |   1.94 | +3.9%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-30  | Karl-Anthony Towns PTS under 20.5       | NYK @ UTA | draftkings   |   1.97 | +3.7%  | 1.0%          | won      |             0.97 |                           0.93 |
| 2026-12-30  | Georges Niang PTS over 6.5 (7+)         | HOU @ GSW | ladbrokes_au |   1.91 | +3.2%  | 0.9%          | won      |             0.91 |                           0.81 |
| 2026-12-30  | OG Anunoby PTS under 15.5               | NYK @ UTA | draftkings   |   1.99 | +3.1%  | 0.8%          | lost     |            -1    |                          -0.8  |
| 2026-12-30  | Matas Buzelis PTS over 14.5 (15+)       | BOS @ CHI | draftkings   |   2.2  | +2.6%  | 0.5%          | won      |             1.2  |                           0.65 |
| 2026-12-30  | Karl-Anthony Towns BLK under 0.5        | NYK @ UTA | draftkings   |   2.57 | +2.5%  | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-30  | Gui Santos PTS over 10.5 (11+)          | HOU @ GSW | sportsbet    |   1.96 | +2.4%  | 0.6%          | won      |             0.96 |                           0.6  |
| 2026-12-30  | Duncan Robinson PTS under 14.5          | NOP @ DET | tab          |   2    | +2.4%  | 0.6%          | won      |             1    |                           0.6  |
| 2026-12-30  | Jamal Shead PTS under 10.5              | WAS @ TOR | tab          |   1.95 | +2.2%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-30  | Tre Jones PTS over 10.5 (11+)           | BOS @ CHI | draftkings   |   2.02 | +2.2%  | 0.5%          | won      |             1.02 |                           0.55 |
| 2026-12-30  | Brandin Podziemski PTS over 16.5 (17+)  | HOU @ GSW | pointsbetau  |   1.95 | +2.2%  | 0.6%          | won      |             0.95 |                           0.54 |
| 2026-12-30  | Khaman Maluach PTS under 8.5            | PHI @ PHX | pointsbetau  |   1.87 | +2.0%  | 0.6%          | won      |             0.87 |                           0.5  |
| 2026-12-30  | Bilal Coulibaly PTS under 8.5           | WAS @ TOR | tab          |   2    | +1.3%  | 0.3%          | lost     |            -1    |                          -0.33 |
| 2026-12-30  | Brandon Williams AST over 3.5 (4+)      | HOU @ GSW | draftkings   |   2.28 | +1.3%  | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-30  | Jamison Battle PTS over 9.5 (10+)       | WAS @ TOR | unibet       |   1.87 | +1.3%  | 0.4%          | lost     |            -1    |                          -0.37 |
| 2026-12-30  | Neemias Queta PTS under 11.5            | BOS @ CHI | tab          |   1.95 | +1.2%  | 0.3%          | won      |             0.95 |                           0.29 |
| 2026-12-30  | Nic Claxton RA under 8.5                | BOS @ CHI | draftkings   |   2.08 | +1.2%  | 0.3%          | lost     |            -1    |                          -0.27 |
| 2026-12-30  | Charles Bassey PR under 19.5            | HOU @ GSW | draftkings   |   1.94 | +0.9%  | 0.2%          | won      |             0.94 |                           0.22 |
| 2026-12-30  | Jayson Tatum PTS under 27.5             | BOS @ CHI | tab          |   1.95 | +0.8%  | 0.2%          | won      |             0.95 |                           0.2  |
| 2026-12-30  | Alex Sarr PTS over 13.5 (14+)           | WAS @ TOR | betright     |   1.89 | +0.8%  | 0.2%          | won      |             0.89 |                           0.2  |
| 2026-12-30  | Isaiah Joe PTS under 15.5               | NOP @ DET | betright     |   1.96 | +0.8%  | 0.2%          | lost     |            -1    |                          -0.2  |
| 2026-12-30  | Jakob Poeltl PTS over 12.5 (13+)        | WAS @ TOR | betright     |   1.92 | +0.7%  | 0.2%          | won      |             0.92 |                           0.17 |
| 2026-12-30  | Derrick White PTS under 13.5            | BOS @ CHI | betright     |   2    | +0.7%  | 0.2%          | won      |             1    |                           0.17 |
| 2026-12-30  | Payton Pritchard PA under 19.5          | BOS @ CHI | draftkings   |   1.94 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.14 |
| 2026-12-30  | Payton Pritchard PRA under 23.5         | BOS @ CHI | draftkings   |   1.85 | +0.4%  | 0.1%          | lost     |            -1    |                          -0.12 |
| 2026-12-30  | Gui Santos RA over 7.5 (8+)             | HOU @ GSW | draftkings   |   1.99 | +0.4%  | 0.1%          | won      |             0.99 |                           0.09 |
| 2026-12-30  | Brandon Williams RA over 5.5 (6+)       | HOU @ GSW | draftkings   |   1.83 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.1  |
| 2026-12-30  | Trae Young PA over 28.5 (29+)           | WAS @ TOR | draftkings   |   1.91 | +0.3%  | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-30  | Nic Claxton PTS under 8.5               | BOS @ CHI | sportsbet    |   2.02 | +0.3%  | 0.1%          | won      |             1.02 |                           0.07 |
| 2026-12-30  | Yaxel Lendeborg PTS over 18.5 (19+)     | HOU @ GSW | sportsbet    |   2.02 | +0.2%  | 0.1%          | won      |             1.02 |                           0.06 |
| 2026-12-30  | Kentavious Caldwell-Pope PTS under 5.5  | PHI @ PHX | pointsbetau  |   1.9  | +0.1%  | 0.0%          | lost     |            -1    |                          -0.04 |

</details>

## Day by day (last 30)

Sanity flags are the automatic checks on the day's last projections (see TODAY.md): a rising count means something in the inputs is going wrong.

| date       |   games |   players | minutes miss (model / last-10)   | points miss (model / last-10)   |   points lean | sanity flags         |
|:-----------|--------:|----------:|:---------------------------------|:--------------------------------|--------------:|:---------------------|
| 2026-12-31 |       9 |       154 | 4.72 / 5.52                      | 5.02 / 4.93                     |          0.2  | 0 (none)             |
| 2026-12-30 |       6 |       107 | 5.36 / 6.29                      | 5.08 / 5.29                     |          1.07 | 1 (player minutes 1) |
| 2026-12-29 |       9 |       159 | 4.81 / 5.63                      | 5.01 / 5.23                     |          0.86 | 0 (none)             |
| 2026-12-28 |       4 |        69 | 4.04 / 4.60                      | 4.60 / 4.63                     |          0.12 | 0 (none)             |
| 2026-12-27 |      12 |       196 | 4.84 / 5.43                      | 5.00 / 5.21                     |          1.12 | 0 (none)             |
| 2026-12-26 |       8 |       136 | 4.39 / 5.08                      | 5.09 / 4.94                     |          0.4  | 0 (none)             |
| 2026-12-25 |       5 |        85 | 4.39 / 4.66                      | 4.65 / 4.87                     |          0.94 | 0 (none)             |
| 2026-12-23 |      15 |       249 | 5.26 / 5.68                      | 5.19 / 5.19                     |          0.81 | 0 (none)             |
| 2026-12-22 |       3 |        47 | 4.11 / 4.38                      | 5.64 / 5.45                     |         -0.34 | 0 (none)             |
| 2026-12-21 |      10 |       170 | 5.65 / 5.96                      | 4.93 / 5.42                     |          1.53 | 0 (none)             |
| 2026-12-20 |      10 |       162 | 3.41 / 4.27                      | 4.48 / 4.79                     |          0.39 | 0 (none)             |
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
