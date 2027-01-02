# Model health

Rebuilt 2027-01-02 by the nightly grading run. Back to [TODAY.md](TODAY.md).

## Verdict: **SAME**

Last 7 days 2.7% better than baseline, 30 days 3.2%: steady.

How to read this: the model is judged against a simple rule anyone could use, each player's average over his last 10 games. "% better" is how much smaller the model's average miss is. Watch the trend, not single days: one game day is mostly noise.

## Projection accuracy (players the model had at 90%+ to play)

| window                      |   game days |   players |   minutes miss |   minutes % better than last-10 |   minutes lean (+ = too high) |   points miss |   points % better than last-10 |   points lean (+ = too high) |
|:----------------------------|------------:|----------:|---------------:|--------------------------------:|------------------------------:|--------------:|-------------------------------:|-----------------------------:|
| Last 7 days                 |           6 |       777 |           4.83 |                            13.8 |                          2.02 |          5.03 |                            2.7 |                         0.81 |
| Last 30 days                |          27 |      3178 |           4.8  |                            11.6 |                          1.53 |          4.96 |                            3.2 |                         0.68 |
| Season                      |          60 |      7563 |           4.89 |                            12.4 |                          1.56 |          5    |                            3.3 |                         0.77 |
| Backtest (held-out 2025-26) |             |           |                |                            15.4 |                               |               |                            5.4 |                              |

Live should sit near the backtest line. Well below it for weeks means the model is doing worse on new games than it did in testing (overfitting or something broke).

## Best bets (EV ≥ 5%, odds ≤ 4)

**Main record: the final list.** The bets still in TODAY.md's best-bets table on the last update before each game's tip (after lineups and injury news), graded at the price shown then.

Each table shows two ways of counting: units at a flat 1-unit stake on every bet (so results compare cleanly), and profit at the sheet's suggested stake, the quarter-Kelly % of bankroll capped at 2% that TODAY.md shows on every bet. ROI (sheet stakes) is that profit divided by the total staked. Rows are the last 7 days, last 30 days and whole season; a longer period only gets its own row once it holds more bets than the shorter one.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     33 |    13 |             0.62 |            1.9 |                  41.3 |                                  2.24 |                    5.4 |
| Last 30 days |     97 |    39 |             4.21 |            4.3 |                 117.3 |                                 -5.75 |                   -4.9 |
| Whole season |    173 |    76 |            11    |            6.4 |                 227.5 |                                  8.14 |                    3.6 |

<details><summary>Every final-list bet (173)</summary>

| date (US)   | bet                                     | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:----------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2027-01-01  | UTA to win                              | BOS @ UTA | draftkings  |   3.93 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2027-01-01  | Tobias Harris PTS over 11.5 (12+)       | SAS @ WAS | unibet      |   2.07 | +7.7%  | 1.8%          | won      |             1.07 |                           1.92 |
| 2027-01-01  | Santi Aldama PRA over 29.5 (30+)        | DAL @ HOU | draftkings  |   3.92 | +7.1%  | 0.6%          | won      |             2.92 |                           1.78 |
| 2027-01-01  | Morez Johnson Jr. PR over 24.5 (25+)    | DAL @ HOU | draftkings  |   3.63 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.63 |
| 2027-01-01  | Luke Kornet PTS over 4.5 (5+)           | SAS @ WAS | pointsbetau |   2.15 | +6.3%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2027-01-01  | Trae Young PTS over 17.5 (18+)          | SAS @ WAS | pointsbetau |   2    | +6.2%  | 1.5%          | lost     |            -1    |                          -1.54 |
| 2027-01-01  | Dominick Barlow PTS under 7.5           | PHI @ MIL | draftkings  |   2.07 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2027-01-01  | Trae Young PR over 24.5 (25+)           | SAS @ WAS | draftkings  |   3.17 | +5.4%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2027-01-01  | Fred VanVleet PTS over 10.5 (11+)       | DAL @ HOU | pointsbetau |   2    | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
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

</details>

## Long shots (EV ≥ 5%, odds above 4)

TODAY.md's long-shot table, graded the same way: the final pre-tip list at the price shown then, 1 unit flat. Expect long losing runs; judge it over hundreds of bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    150 |    10 |             1    |            0.7 |                  55.5 |                                  7.93 |                   14.3 |
| Last 30 days |    615 |    34 |          -172.84 |          -28.1 |                 189.9 |                                -49    |                  -25.8 |
| Whole season |   1244 |    78 |          -205.88 |          -16.5 |                 352.6 |                                -53.84 |                  -15.3 |

<details><summary>Every long shot (1244)</summary>

| date (US)   | bet                                         | game      | book       |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------------|:----------|:-----------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2027-01-01  | Victor Wembanyama PRA over 69.5 (70+)       | SAS @ WAS | draftkings |  24    | +57.8% | 0.6%          | lost     |             -1   |                          -0.63 |
| 2027-01-01  | Victor Wembanyama PA over 54.5 (55+)        | SAS @ WAS | draftkings |  23    | +54.9% | 0.6%          | lost     |             -1   |                          -0.62 |
| 2027-01-01  | Victor Wembanyama PTS over 49.5 (50+)       | SAS @ WAS | draftkings |  22    | +54.3% | 0.7%          | lost     |             -1   |                          -0.65 |
| 2027-01-01  | Victor Wembanyama PA over 49.5 (50+)        | SAS @ WAS | draftkings |  12.6  | +41.1% | 0.9%          | lost     |             -1   |                          -0.89 |
| 2027-01-01  | Trae Young AST over 13.5 (14+)              | SAS @ WAS | draftkings |  16.4  | +36.9% | 0.6%          | lost     |             -1   |                          -0.6  |
| 2027-01-01  | Victor Wembanyama PTS over 44.5 (45+)       | SAS @ WAS | draftkings |  10.7  | +33.4% | 0.9%          | lost     |             -1   |                          -0.86 |
| 2027-01-01  | Morez Johnson Jr. PA over 24.5 (25+)        | DAL @ HOU | draftkings |  12.2  | +31.8% | 0.7%          | lost     |             -1   |                          -0.71 |
| 2027-01-01  | Max Christie PTS over 19.5 (20+)            | DAL @ HOU | draftkings |  10.7  | +30.0% | 0.8%          | lost     |             -1   |                          -0.77 |
| 2027-01-01  | Max Christie PRA over 29.5 (30+)            | DAL @ HOU | draftkings |  19.8  | +29.2% | 0.4%          | lost     |             -1   |                          -0.39 |
| 2027-01-01  | Max Christie PTS over 24.5 (25+)            | DAL @ HOU | draftkings |  26    | +28.0% | 0.3%          | lost     |             -1   |                          -0.28 |
| 2027-01-01  | Trae Young PRA over 49.5 (50+)              | SAS @ WAS | draftkings |  27    | +27.4% | 0.3%          | lost     |             -1   |                          -0.26 |
| 2027-01-01  | Santi Aldama AST over 5.5 (6+)              | DAL @ HOU | draftkings |  15.4  | +27.2% | 0.5%          | lost     |             -1   |                          -0.47 |
| 2027-01-01  | AJ Dybantsa PRA over 44.5 (45+)             | SAS @ WAS | draftkings |  17.4  | +26.0% | 0.4%          | lost     |             -1   |                          -0.4  |
| 2027-01-01  | Santi Aldama REB over 9.5 (10+)             | DAL @ HOU | draftkings |  12.8  | +25.0% | 0.5%          | lost     |             -1   |                          -0.53 |
| 2027-01-01  | AJ Dybantsa PTS over 34.5 (35+)             | SAS @ WAS | draftkings |  28    | +24.2% | 0.2%          | lost     |             -1   |                          -0.22 |
| 2027-01-01  | Morez Johnson Jr. PTS over 24.5 (25+)       | DAL @ HOU | draftkings |  24    | +24.1% | 0.3%          | lost     |             -1   |                          -0.26 |
| 2027-01-01  | Morez Johnson Jr. PA over 29.5 (30+)        | DAL @ HOU | draftkings |  27    | +23.9% | 0.2%          | lost     |             -1   |                          -0.23 |
| 2027-01-01  | Kevin Durant PA over 39.5 (40+)             | DAL @ HOU | draftkings |  19.2  | +21.9% | 0.3%          | lost     |             -1   |                          -0.3  |
| 2027-01-01  | Morez Johnson Jr. AST over 5.5 (6+)         | DAL @ HOU | draftkings |  13.6  | +21.2% | 0.4%          | lost     |             -1   |                          -0.42 |
| 2027-01-01  | Morez Johnson Jr. PTS over 19.5 (20+)       | DAL @ HOU | draftkings |   8.7  | +21.2% | 0.7%          | lost     |             -1   |                          -0.69 |
| 2027-01-01  | Luke Kornet REB over 9.5 (10+)              | SAS @ WAS | draftkings |  17.2  | +20.5% | 0.3%          | lost     |             -1   |                          -0.32 |
| 2027-01-01  | AJ Dybantsa PTS over 29.5 (30+)             | SAS @ WAS | draftkings |  12.2  | +20.2% | 0.4%          | lost     |             -1   |                          -0.45 |
| 2027-01-01  | AJ Dybantsa PRA over 39.5 (40+)             | SAS @ WAS | draftkings |   8.4  | +19.7% | 0.7%          | lost     |             -1   |                          -0.66 |
| 2027-01-01  | Kevin Durant PTS over 34.5 (35+)            | DAL @ HOU | draftkings |  18.8  | +19.7% | 0.3%          | lost     |             -1   |                          -0.28 |
| 2027-01-01  | Joel Embiid PA over 39.5 (40+)              | PHI @ MIL | draftkings |  15.6  | +19.6% | 0.3%          | lost     |             -1   |                          -0.34 |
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

</details>

## Check news first (EV ≥ 5%, odds ≤ 4)

TODAY.md's "check news first" table: bets that clear the bar but where the model and market disagree by more than 15 points, so something may be missing. Final pre-tip list at the price shown then. Kept apart from best bets; if this stays unprofitable, the flag is doing its job.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     68 |    36 |            18.08 |           26.6 |                  93.3 |                                 20.85 |                   22.3 |
| Last 30 days |    206 |    97 |            22.97 |           11.2 |                 270.9 |                                 31.73 |                   11.7 |
| Whole season |    362 |   176 |            47.83 |           13.2 |                 494   |                                 76.11 |                   15.4 |

<details><summary>Every check-news bet (362)</summary>

| date (US)   | bet                                   | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2027-01-01  | Max Christie PTS over 11.5 (12+)      | DAL @ HOU | draftkings  |   2.42 | +22.7% | 2.0%          | lost     |            -1    |                          -2    |
| 2027-01-01  | Max Christie PRA over 19.5 (20+)      | DAL @ HOU | draftkings  |   3.89 | +18.0% | 1.6%          | lost     |            -1    |                          -1.55 |
| 2027-01-01  | Max Christie PTS over 14.5 (15+)      | DAL @ HOU | draftkings  |   3.97 | +16.4% | 1.4%          | lost     |            -1    |                          -1.38 |
| 2027-01-01  | Morez Johnson Jr. AST over 3.5 (4+)   | DAL @ HOU | draftkings  |   3.58 | +10.2% | 1.0%          | won      |             2.58 |                           2.55 |
| 2027-01-01  | Trae Young AST over 9.5 (10+)         | SAS @ WAS | draftkings  |   3.18 | +9.9%  | 1.1%          | lost     |            -1    |                          -1.14 |
| 2027-01-01  | AJ Dybantsa PRA over 34.5 (35+)       | SAS @ WAS | draftkings  |   3.93 | +9.3%  | 0.8%          | won      |             2.93 |                           2.31 |
| 2027-01-01  | Alex Sarr PA over 19.5 (20+)          | SAS @ WAS | draftkings  |   3.83 | +9.2%  | 0.8%          | lost     |            -1    |                          -0.81 |
| 2027-01-01  | Victor Wembanyama PA over 39.5 (40+)  | SAS @ WAS | draftkings  |   3.26 | +7.7%  | 0.9%          | lost     |            -1    |                          -0.85 |
| 2027-01-01  | Victor Wembanyama PRA over 49.5 (50+) | SAS @ WAS | draftkings  |   2.73 | +7.6%  | 1.1%          | lost     |            -1    |                          -1.1  |
| 2027-01-01  | Morez Johnson Jr. PTS over 14.5 (15+) | DAL @ HOU | draftkings  |   2.98 | +7.3%  | 0.9%          | lost     |            -1    |                          -0.92 |
| 2027-01-01  | Max Christie PRA over 14.5 (15+)      | DAL @ HOU | draftkings  |   1.93 | +7.2%  | 1.9%          | lost     |            -1    |                          -1.92 |
| 2027-01-01  | Santi Aldama RA over 7.5 (8+)         | DAL @ HOU | draftkings  |   1.97 | +7.1%  | 1.8%          | won      |             0.97 |                           1.77 |
| 2027-01-01  | Max Christie PA over 11.5 (12+)       | DAL @ HOU | draftkings  |   1.92 | +7.0%  | 1.9%          | lost     |            -1    |                          -1.92 |
| 2027-01-01  | Luke Kornet REB over 5.5 (6+)         | SAS @ WAS | draftkings  |   3.04 | +6.7%  | 0.8%          | lost     |            -1    |                          -0.82 |
| 2027-01-01  | Gradey Dick REB over 3.5 (4+)         | LAC @ TOR | draftkings  |   3.03 | +6.7%  | 0.8%          | lost     |            -1    |                          -0.82 |
| 2027-01-01  | Anfernee Simons PTS under 10.5        | PHI @ MIL | sportsbet   |   1.96 | +6.2%  | 1.6%          | won      |             0.96 |                           1.56 |
| 2027-01-01  | Bub Carrington PRA over 11.5 (12+)    | SAS @ WAS | draftkings  |   1.92 | +6.1%  | 1.7%          | won      |             0.92 |                           1.54 |
| 2027-01-01  | Max Christie PR over 12.5 (13+)       | DAL @ HOU | draftkings  |   1.83 | +5.9%  | 1.8%          | lost     |            -1    |                          -1.76 |
| 2027-01-01  | Santi Aldama REB over 5.5 (6+)        | DAL @ HOU | draftkings  |   2.25 | +5.8%  | 1.2%          | won      |             1.25 |                           1.46 |
| 2027-01-01  | Max Christie PTS over 9.5 (10+)       | DAL @ HOU | draftkings  |   1.82 | +5.8%  | 1.8%          | lost     |            -1    |                          -1.78 |
| 2027-01-01  | Santi Aldama PRA over 20.5 (21+)      | DAL @ HOU | draftkings  |   1.81 | +5.6%  | 1.8%          | won      |             0.81 |                           1.42 |
| 2027-01-01  | Anfernee Simons PTS under 11.5        | PHI @ MIL | unibet      |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.4  |
| 2027-01-01  | Zaccharie Risacher REB over 5.5 (6+)  | DAL @ HOU | draftkings  |   2.89 | +5.4%  | 0.7%          | won      |             1.89 |                           1.36 |
| 2027-01-01  | Santi Aldama AST over 2.5 (3+)        | DAL @ HOU | draftkings  |   2.22 | +5.4%  | 1.1%          | won      |             1.22 |                           1.35 |
| 2027-01-01  | Santi Aldama PR over 18.5 (19+)       | DAL @ HOU | draftkings  |   1.89 | +5.4%  | 1.5%          | won      |             0.89 |                           1.34 |
| 2026-12-31  | Maxime Raynaud REB over 5.5 (6+)      | BKN @ SAC | draftkings  |   3.04 | +5.3%  | 0.6%          | won      |             2.04 |                           1.31 |
| 2026-12-30  | Derik Queen REB over 7.5 (8+)         | NOP @ DET | draftkings  |   2.87 | +9.8%  | 1.3%          | won      |             1.87 |                           2.45 |
| 2026-12-30  | Jamal Shead RA under 11.5             | WAS @ TOR | draftkings  |   2    | +6.4%  | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-30  | Brice Sensabaugh PR over 14.5 (15+)   | NYK @ UTA | draftkings  |   3.1  | +5.7%  | 0.7%          | won      |             2.1  |                           1.41 |
| 2026-12-30  | Derik Queen RA over 7.5 (8+)          | NOP @ DET | draftkings  |   1.76 | +5.2%  | 1.7%          | won      |             0.76 |                           1.3  |
| 2026-12-29  | Ryan Kalkbrenner PTS over 4.5 (5+)    | ORL @ CHA | draftkings  |   2.07 | +8.8%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-29  | Cameron Boozer PTS under 14.5         | SAS @ MEM | tab         |   1.95 | +8.6%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-29  | Bennett Stirtz PRA over 14.5 (15+)    | MIL @ OKC | draftkings  |   2.22 | +7.0%  | 1.4%          | won      |             1.22 |                           1.76 |
| 2026-12-29  | Ryan Kalkbrenner REB over 5.5 (6+)    | ORL @ CHA | draftkings  |   2.79 | +6.9%  | 1.0%          | lost     |            -1    |                          -0.96 |
| 2026-12-29  | Scoot Henderson PTS over 8.5 (9+)     | BKN @ POR | sportsbet   |   1.96 | +6.6%  | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-29  | Dean Wade 3PM under 0.5               | PHI @ SAC | draftkings  |   2.61 | +6.0%  | 0.9%          | lost     |            -1    |                          -0.93 |
| 2026-12-29  | Bennett Stirtz PTS over 8.5 (9+)      | MIL @ OKC | pointsbetau |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.39 |
| 2026-12-29  | Keaton Wagler RA under 7.5            | LAC @ IND | draftkings  |   1.97 | +5.4%  | 1.4%          | won      |             0.97 |                           1.34 |
| 2026-12-29  | AJ Green 3PM under 2.5                | MIL @ OKC | draftkings  |   2.28 | +5.0%  | 1.0%          | won      |             1.28 |                           1.25 |
| 2026-12-28  | Brandon Williams PA over 19.5 (20+)   | GSW @ PHX | draftkings  |   3.99 | +16.1% | 1.3%          | won      |             2.99 |                           4.01 |
| 2026-12-28  | Brandon Williams PR over 19.5 (20+)   | GSW @ PHX | draftkings  |   3.98 | +13.4% | 1.1%          | won      |             2.98 |                           3.37 |
| 2026-12-28  | Brandon Williams PTS over 14.5 (15+)  | GSW @ PHX | draftkings  |   3.02 | +9.5%  | 1.2%          | won      |             2.02 |                           2.36 |
| 2026-12-28  | Charles Bassey PTS under 11.5         | GSW @ PHX | pointsbetau |   2    | +8.9%  | 2.0%          | won      |             1    |                           2    |
| 2026-12-28  | Brandon Williams PTS over 11.5 (12+)  | GSW @ PHX | pointsbetau |   2    | +7.6%  | 1.9%          | won      |             1    |                           1.89 |
| 2026-12-28  | Gary Payton II REB over 3.5 (4+)      | GSW @ PHX | draftkings  |   2.23 | +5.9%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-12-28  | Charles Bassey PR under 20.5          | GSW @ PHX | draftkings  |   1.96 | +5.6%  | 1.5%          | won      |             0.96 |                           1.39 |
| 2026-12-28  | Gary Payton II PR over 10.5 (11+)     | GSW @ PHX | draftkings  |   1.96 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-27  | T.J. McConnell PA over 19.5 (20+)     | IND @ DEN | draftkings  |   3.56 | +12.3% | 1.2%          | lost     |            -1    |                          -1.2  |
| 2026-12-27  | Brayden Burries PA over 19.5 (20+)    | MIL @ ORL | draftkings  |   3.68 | +11.5% | 1.1%          | lost     |            -1    |                          -1.07 |
| 2026-12-27  | Dominick Barlow PTS under 8.5         | PHI @ LAC | draftkings  |   1.97 | +8.1%  | 2.0%          | won      |             0.97 |                           1.94 |
| 2026-12-27  | T.J. McConnell AST over 5.5 (6+)      | IND @ DEN | draftkings  |   2.36 | +8.1%  | 1.5%          | lost     |            -1    |                          -1.48 |
| 2026-12-27  | Luke Kornet RA under 8.5              | ATL @ SAS | draftkings  |   1.94 | +7.5%  | 2.0%          | won      |             0.94 |                           1.86 |
| 2026-12-27  | Tre Johnson PTS under 9.5             | WAS @ CLE | pointsbetau |   2.05 | +7.4%  | 1.8%          | won      |             1.05 |                           1.85 |
| 2026-12-27  | Max Strus PR over 19.5 (20+)          | PHI @ LAC | draftkings  |   3.43 | +7.0%  | 0.7%          | won      |             2.43 |                           1.75 |
| 2026-12-27  | Anthony Davis AST over 3.5 (4+)       | WAS @ CLE | draftkings  |   3.79 | +6.9%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-27  | Quentin Grimes PRA under 28.5         | MEM @ LAL | draftkings  |   1.93 | +6.8%  | 1.8%          | lost     |            -1    |                          -1.84 |
| 2026-12-27  | Quentin Grimes PTS under 20.5         | MEM @ LAL | draftkings  |   1.92 | +6.6%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-27  | T.J. McConnell RA over 7.5 (8+)       | IND @ DEN | draftkings  |   2.04 | +6.4%  | 1.5%          | won      |             1.04 |                           1.59 |
| 2026-12-27  | Quentin Grimes PR under 24.5          | MEM @ LAL | draftkings  |   1.88 | +6.1%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-12-27  | Jaylen Brown PTS under 22.5           | PHI @ LAC | betright    |   1.95 | +5.8%  | 1.5%          | won      |             0.95 |                           1.43 |
| 2026-12-27  | Brayden Burries AST over 3.5 (4+)     | MIL @ ORL | draftkings  |   2.58 | +5.7%  | 0.9%          | lost     |            -1    |                          -0.9  |
| 2026-12-27  | Quentin Grimes PA under 25.5          | MEM @ LAL | draftkings  |   1.79 | +5.5%  | 1.7%          | lost     |            -1    |                          -1.74 |
| 2026-12-27  | Kenrich Williams PRA over 24.5 (25+)  | OKC @ HOU | draftkings  |   3.51 | +5.5%  | 0.5%          | lost     |            -1    |                          -0.55 |
| 2026-12-27  | Luke Kornet REB under 6.5             | ATL @ SAS | draftkings  |   1.87 | +5.4%  | 1.6%          | won      |             0.87 |                           1.35 |
| 2026-12-27  | Grayson Allen PR over 19.5 (20+)      | CHA @ MIA | draftkings  |   2.61 | +5.3%  | 0.8%          | won      |             1.61 |                           1.32 |
| 2026-12-26  | Brook Lopez PRA over 19.5 (20+)       | MEM @ LAC | draftkings  |   3.78 | +12.1% | 1.1%          | lost     |            -1    |                          -1.09 |
| 2026-12-26  | Trae Young PA over 29.5 (30+)         | POR @ WAS | draftkings  |   3.31 | +11.1% | 1.2%          | lost     |            -1    |                          -1.2  |
| 2026-12-26  | AJ Dybantsa PRA over 34.5 (35+)       | POR @ WAS | draftkings  |   4    | +7.3%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-26  | Brook Lopez PTS over 9.5 (10+)        | MEM @ LAC | sportsbet   |   2.05 | +6.9%  | 1.6%          | won      |             1.05 |                           1.72 |
| 2026-12-26  | Alex Sarr PRA over 18.5 (19+)         | POR @ WAS | draftkings  |   1.96 | +6.8%  | 1.8%          | won      |             0.96 |                           1.69 |
| 2026-12-26  | Alex Sarr PA over 12.5 (13+)          | POR @ WAS | draftkings  |   1.99 | +6.4%  | 1.6%          | won      |             0.99 |                           1.6  |
| 2026-12-26  | Brook Lopez PTS over 8.5 (9+)         | MEM @ LAC | pointsbetau |   1.87 | +5.9%  | 1.7%          | won      |             0.87 |                           1.48 |
| 2026-12-26  | Alex Sarr PR over 16.5 (17+)          | POR @ WAS | draftkings  |   1.86 | +5.0%  | 1.5%          | won      |             0.86 |                           1.26 |
| 2026-12-25  | Jaylen Brown PTS under 22.5           | PHI @ LAL | tab         |   1.95 | +7.4%  | 1.9%          | won      |             0.95 |                           1.85 |
| 2026-12-25  | Quentin Grimes PTS under 17.5         | PHI @ LAL | pointsbetau |   1.9  | +5.9%  | 1.7%          | lost     |            -1    |                          -1.65 |
| 2026-12-25  | Tyrese Maxey PTS under 25.5           | PHI @ LAL | betright    |   1.9  | +5.3%  | 1.5%          | lost     |            -1    |                          -1.46 |
| 2026-12-25  | LeBron James PTS under 19.5           | PHI @ LAL | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-23  | Brook Lopez PRA over 19.5 (20+)       | GSW @ LAC | draftkings  |   3.58 | +10.2% | 1.0%          | won      |             2.58 |                           2.55 |
| 2026-12-23  | Baba Miller PTS over 9.5 (10+)        | GSW @ LAC | draftkings  |   2.59 | +7.4%  | 1.2%          | won      |             1.59 |                           1.86 |
| 2026-12-23  | Mikel Brown Jr. PTS under 16.5        | SAS @ BKN | tab         |   1.9  | +7.3%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-23  | Bilal Coulibaly PTS over 5.5 (6+)     | CLE @ WAS | pointsbetau |   2    | +6.7%  | 1.7%          | won      |             1    |                           1.67 |
| 2026-12-23  | Jamal Shead PA over 19.5 (20+)        | TOR @ MEM | draftkings  |   3.66 | +6.2%  | 0.6%          | lost     |            -1    |                          -0.59 |
| 2026-12-23  | Mikel Brown Jr. PA under 21.5         | SAS @ BKN | draftkings  |   1.83 | +5.4%  | 1.6%          | won      |             0.83 |                           1.35 |
| 2026-12-23  | Scoot Henderson AST over 3.5 (4+)     | POR @ BOS | draftkings  |   2.98 | +5.4%  | 0.7%          | won      |             1.98 |                           1.35 |
| 2026-12-23  | Nikola Jokic PTS under 23.5           | DEN @ LAL | betright    |   1.98 | +5.3%  | 1.4%          | won      |             0.98 |                           1.32 |
| 2026-12-23  | Mikel Brown Jr. PRA under 24.5        | SAS @ BKN | draftkings  |   1.81 | +5.1%  | 1.6%          | won      |             0.81 |                           1.28 |
| 2026-12-21  | James Wiseman REB over 5.5 (6+)       | NYK @ CLE | draftkings  |   3.33 | +13.1% | 1.4%          | lost     |            -1    |                          -1.41 |
| 2026-12-21  | Harrison Barnes PRA over 14.5 (15+)   | MIL @ SAS | draftkings  |   3.91 | +12.8% | 1.1%          | lost     |            -1    |                          -1.1  |
| 2026-12-21  | Baba Miller PTS over 9.5 (10+)        | DEN @ LAC | draftkings  |   2.91 | +11.8% | 1.6%          | lost     |            -1    |                          -1.55 |
| 2026-12-21  | Ja Morant PRA over 34.5 (35+)         | POR @ BKN | draftkings  |   3.92 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-21  | James Wiseman PR over 9.5 (10+)       | NYK @ CLE | draftkings  |   2.32 | +9.5%  | 1.8%          | lost     |            -1    |                          -1.8  |
| 2026-12-21  | Harrison Barnes PTS over 6.5 (7+)     | MIL @ SAS | pointsbetau |   2.05 | +9.3%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | Carter Bryant PR over 14.5 (15+)      | MIL @ SAS | draftkings  |   2.79 | +8.7%  | 1.2%          | won      |             1.79 |                           2.17 |
| 2026-12-21  | James Wiseman PRA over 9.5 (10+)      | NYK @ CLE | draftkings  |   2.09 | +7.6%  | 1.8%          | lost     |            -1    |                          -1.75 |
| 2026-12-21  | Ja Morant PA over 29.5 (30+)          | POR @ BKN | draftkings  |   3.27 | +7.2%  | 0.8%          | lost     |            -1    |                          -0.8  |
| 2026-12-21  | Luke Kornet PRA under 16.5            | MIL @ SAS | draftkings  |   1.97 | +7.0%  | 1.8%          | won      |             0.97 |                           1.75 |
| 2026-12-21  | Baba Miller PA over 9.5 (10+)         | DEN @ LAC | draftkings  |   1.92 | +6.7%  | 1.8%          | won      |             0.92 |                           1.69 |
| 2026-12-21  | Harrison Barnes PR over 9.5 (10+)     | MIL @ SAS | draftkings  |   2.19 | +6.6%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Mikal Bridges PRA over 24.5 (25+)     | NYK @ CLE | draftkings  |   2.63 | +6.4%  | 1.0%          | won      |             1.63 |                           1.6  |
| 2026-12-21  | Luke Kornet PR under 14.5             | MIL @ SAS | draftkings  |   1.93 | +6.0%  | 1.6%          | won      |             0.93 |                           1.5  |

</details>

## Not on Sportsbet (EV ≥ 5%, odds ≤ 4)

TODAY.md's "not on Sportsbet" table: bets that meet the best-bets rules (EV ≥ 5%, odds ≤ 4, no news flag), but in a market Sportsbet doesn't list (bookie_markets.json), so only other books have them. Final pre-tip list at the price shown then.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |      6 |     5 |             7.24 |          120.7 |                   6.2 |                                  6.97 |                  111.7 |
| Last 30 days |     24 |    11 |             7    |           29.2 |                  24.6 |                                  2.98 |                   12.1 |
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
| Last 7 days  |     65 |    24 |             0.9  |            1.4 |                  57.6 |                                  2.69 |                    4.7 |         2.2 |             46.2 |                          29 |                         2.2 |                  44.8 |
| Last 30 days |    206 |    76 |            -0.31 |           -0.2 |                 167.6 |                                -24.44 |                  -14.6 |         0.9 |             46.1 |                          86 |                         3.4 |                  47.7 |
| Whole season |    376 |   149 |             3.2  |            0.9 |                 305.5 |                                -14.87 |                   -4.9 |         2   |             50.8 |                         161 |                         4.5 |                  50.9 |

<details><summary>Every bet that showed at any time (odds = first price shown) (376)</summary>

| date (US)   | bet                                   | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2027-01-01  | UTA to win                            | BOS @ UTA | draftkings  |   3.93 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2027-01-01  | Joel Embiid AST over 5.5 (6+)         | PHI @ MIL | draftkings  |   4    | +8.0%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2027-01-01  | Tobias Harris PTS over 11.5 (12+)     | SAS @ WAS | unibet      |   2.07 | +7.7%  | 1.8%          | won      |             1.07 |                           1.92 |
| 2027-01-01  | Santi Aldama PRA over 29.5 (30+)      | DAL @ HOU | draftkings  |   3.92 | +7.1%  | 0.6%          | won      |             2.92 |                           1.78 |
| 2027-01-01  | Morez Johnson Jr. PR over 24.5 (25+)  | DAL @ HOU | draftkings  |   3.52 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.63 |
| 2027-01-01  | Luke Kornet PTS over 4.5 (5+)         | SAS @ WAS | pointsbetau |   2.15 | +6.3%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2027-01-01  | Trae Young PTS over 17.5 (18+)        | SAS @ WAS | pointsbetau |   2    | +6.2%  | 1.5%          | lost     |            -1    |                          -1.54 |
| 2027-01-01  | Dominick Barlow PTS under 7.5         | PHI @ MIL | draftkings  |   2.08 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2027-01-01  | Trae Young PR over 24.5 (25+)         | SAS @ WAS | draftkings  |   3.17 | +5.4%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2027-01-01  | Fred VanVleet PTS over 10.5 (11+)     | DAL @ HOU | pointsbetau |   2    | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2027-01-01  | AJ Dybantsa PR over 29.5 (30+)        | SAS @ WAS | draftkings  |   3.32 | +4.3%  | 0.5%          | won      |             2.32 |                           1.14 |
| 2027-01-01  | Kobe Sanders PTS over 7.5 (8+)        | LAC @ TOR | draftkings  |   1.99 | +4.3%  | 1.1%          | lost     |            -1    |                          -1.12 |
| 2027-01-01  | Santi Aldama PTS over 19.5 (20+)      | DAL @ HOU | draftkings  |   3.9  | +3.7%  | 0.3%          | won      |             2.9  |                           0.93 |
| 2027-01-01  | Morez Johnson Jr. PTS over 12.5 (13+) | DAL @ HOU | pointsbetau |   2    | +3.6%  | 0.9%          | lost     |            -1    |                          -0.9  |
| 2027-01-01  | Naji Marshall PR over 24.5 (25+)      | DAL @ HOU | draftkings  |   3.79 | +0.7%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2027-01-01  | Max Christie PR over 19.5 (20+)       | DAL @ HOU | draftkings  |   3.75 | +0.6%  | 0.1%          | lost     |            -1    |                          -0.05 |
| 2027-01-01  | Bub Carrington REB over 3.5 (4+)      | SAS @ WAS | draftkings  |   3.82 | -2.3%  | 0.0%          | lost     |            -1    |                          -0    |
| 2027-01-01  | Max Strus 3PM over 1.5 (2+)           | LAC @ TOR | draftkings  |   2.2  | -5.8%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-31  | Kenrich Williams PTS over 9.5 (10+)   | MIA @ OKC | draftkings  |   2.56 | +19.9% | 2.0%          | won      |             1.56 |                           3.12 |
| 2026-12-31  | Ryan Kalkbrenner PTS over 4.5 (5+)    | SAS @ CHA | draftkings  |   2.1  | +10.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-31  | Nate Ament PTS under 9.5              | MIL @ ATL | draftkings  |   2    | +5.4%  | 1.4%          | lost     |            -1    |                          -1.36 |
| 2026-12-31  | Jalen Brunson PTS over 25.5 (26+)     | NYK @ PHX | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-31  | CJ McCollum PA over 19.5 (20+)        | MIL @ ATL | draftkings  |   3.98 | +5.0%  | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-31  | Marvin Bagley III REB over 5.5 (6+)   | DEN @ MIN | draftkings  |   3.29 | +4.5%  | 0.5%          | won      |             2.29 |                           1.15 |
| 2026-12-31  | Quentin Grimes AST over 3.5 (4+)      | LAL @ NOP | draftkings  |   3.67 | +4.4%  | 0.4%          | lost     |            -1    |                          -0.42 |
| 2026-12-31  | Quentin Grimes REB over 3.5 (4+)      | LAL @ NOP | draftkings  |   3.11 | +3.8%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-30  | GSW to win                            | HOU @ GSW | draftkings  |   2.84 | +9.1%  | 1.2%          | won      |             1.84 |                           2.26 |
| 2026-12-30  | Trae Young PA over 34.5 (35+)         | WAS @ TOR | draftkings  |   3.98 | +7.1%  | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-30  | Brice Sensabaugh PR over 14.5 (15+)   | NYK @ UTA | draftkings  |   3.06 | +5.7%  | 0.7%          | won      |             2.06 |                           1.38 |
| 2026-12-30  | Brandon Williams PRA over 24.5 (25+)  | HOU @ GSW | draftkings  |   3.98 | +5.0%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-30  | Miles Bridges AST over 3.5 (4+)       | PHI @ PHX | draftkings  |   3.89 | +2.1%  | 0.2%          | won      |             2.89 |                           0.61 |
| 2026-12-30  | Jeremiah Fears STL over 1.5 (2+)      | NOP @ DET | draftkings  |   3.6  | -1.4%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-30  | Tre Johnson REB over 3.5 (4+)         | WAS @ TOR | draftkings  |   3.85 | -7.3%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-30  | Bryce McGowens PTS over 7.5 (8+)      | NOP @ DET | tab         |   2    | -8.6%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | MEM to win                            | SAS @ MEM | draftkings  |   3.08 | +13.5% | 1.7%          | lost     |            -1    |                          -1.72 |
| 2026-12-29  | Naji Marshall REB over 3.5 (4+)       | MIA @ DAL | draftkings  |   3.94 | +10.8% | 0.8%          | lost     |            -1    |                          -0.76 |
| 2026-12-29  | Ryan Kalkbrenner PTS over 4.5 (5+)    | ORL @ CHA | draftkings  |   2.08 | +8.8%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-29  | Cameron Boozer PTS under 14.5         | SAS @ MEM | tab         |   1.95 | +8.6%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-29  | Tyrese Maxey PTS under 27.5           | PHI @ SAC | betright    |   1.98 | +8.1%  | 2.0%          | won      |             0.98 |                           1.96 |
| 2026-12-29  | Anfernee Simons PTS under 10.5        | PHI @ SAC | tab         |   1.95 | +7.2%  | 1.9%          | won      |             0.95 |                           1.8  |
| 2026-12-29  | Walker Kessler PTS under 10.5         | HOU @ LAL | betright    |   2    | +5.7%  | 1.4%          | lost     |            -1    |                          -1.41 |
| 2026-12-29  | Kevin Durant PRA over 34.5 (35+)      | HOU @ LAL | draftkings  |   3.48 | +5.4%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-29  | Egor Demin PTS under 9.5              | BKN @ POR | tab         |   2    | +5.4%  | 1.3%          | won      |             1    |                           1.34 |
| 2026-12-29  | Max Strus PTS over 8.5 (9+)           | LAC @ IND | pointsbetau |   2.05 | +5.3%  | 1.3%          | won      |             1.05 |                           1.33 |
| 2026-12-29  | Ousmane Dieng PRA over 19.5 (20+)     | MIL @ OKC | draftkings  |   3.78 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-29  | Jrue Holiday PRA over 24.5 (25+)      | BKN @ POR | draftkings  |   3.87 | +5.2%  | 0.4%          | won      |             2.87 |                           1.29 |
| 2026-12-29  | Kobe Sanders PTS over 7.5 (8+)        | LAC @ IND | tab         |   1.8  | +2.8%  | 0.9%          | lost     |            -1    |                          -0.87 |
| 2026-12-29  | Tyler Herro AST over 5.5 (6+)         | MIL @ OKC | draftkings  |   3.27 | -1.4%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | LAC to win                            | LAC @ IND | draftkings  |   3.97 | -5.2%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-29  | Brayden Burries AST over 3.5 (4+)     | MIL @ OKC | draftkings  |   3.23 | -7.1%  | 0.0%          | won      |             2.23 |                           0    |
| 2026-12-28  | Brandon Williams REB over 3.5 (4+)    | GSW @ PHX | draftkings  |   3.62 | +7.5%  | 0.7%          | won      |             2.62 |                           1.7  |
| 2026-12-28  | Khaman Maluach PTS under 8.5          | GSW @ PHX | tab         |   1.95 | +5.2%  | 1.4%          | won      |             0.95 |                           1.29 |
| 2026-12-28  | Devin Booker PTS under 30.5           | GSW @ PHX | unibet      |   1.92 | +4.7%  | 1.3%          | lost     |            -1    |                          -1.28 |
| 2026-12-28  | Miles Bridges AST over 3.5 (4+)       | GSW @ PHX | draftkings  |   3.52 | +4.2%  | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-27  | Brice Sensabaugh PTS over 11.5 (12+)  | UTA @ SAC | draftkings  |   2.44 | +16.9% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-27  | Nikola Topic PTS over 11.5 (12+)      | OKC @ HOU | draftkings  |   2.59 | +12.6% | 2.0%          | won      |             1.59 |                           3.13 |
| 2026-12-27  | Will Riley PTS over 11.5 (12+)        | WAS @ CLE | draftkings  |   2.4  | +7.8%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-27  | Anthony Davis AST over 3.5 (4+)       | WAS @ CLE | draftkings  |   3.61 | +6.9%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2026-12-27  | Cameron Boozer PTS under 12.5         | MEM @ LAL | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-27  | Grayson Allen PTS over 19.5 (20+)     | CHA @ MIA | draftkings  |   3.81 | +4.3%  | 0.4%          | won      |             2.81 |                           1.12 |
| 2026-12-27  | Carter Bryant PTS over 6.5 (7+)       | ATL @ SAS | draftkings  |   2.06 | +3.5%  | 0.8%          | won      |             1.06 |                           0.89 |
| 2026-12-27  | LAL to win                            | MEM @ LAL | draftkings  |   2.04 | -0.9%  | 0.0%          | won      |             1.04 |                           0    |
| 2026-12-26  | Will Riley PTS over 9.5 (10+)         | POR @ WAS | tab         |   1.9  | +9.8%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-26  | Grant Williams PTS over 8.5 (9+)      | CHA @ ATL | draftkings  |   2.03 | +8.5%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-26  | Ace Bailey PTS over 14.5 (15+)        | IND @ UTA | draftkings  |   2.17 | +8.1%  | 1.7%          | lost     |            -1    |                          -1.68 |
| 2026-12-26  | Keaton Wagler PTS under 15.5          | MEM @ LAC | tab         |   1.95 | +7.9%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-26  | Zuby Ejiofor REB over 5.5 (6+)        | CHA @ ATL | draftkings  |   3.82 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-26  | Cameron Boozer PTS under 12.5         | MEM @ LAC | unibet      |   2    | +4.6%  | 1.2%          | won      |             1    |                           1.16 |
| 2026-12-26  | Scoot Henderson PA over 19.5 (20+)    | POR @ WAS | draftkings  |   3.7  | +3.3%  | 0.3%          | lost     |            -1    |                          -0.34 |
| 2026-12-26  | Alex Sarr PTS over 11.5 (12+)         | POR @ WAS | pointsbetau |   1.87 | +2.7%  | 0.8%          | won      |             0.87 |                           0.68 |
| 2026-12-26  | WAS to win                            | POR @ WAS | draftkings  |   3.49 | -2.4%  | 0.0%          | won      |             2.49 |                           0    |
| 2026-12-26  | CHI to win                            | DET @ CHI | draftkings  |   2.6  | -4.0%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-26  | Bilal Coulibaly PTS over 9.5 (10+)    | POR @ WAS | tab         |   2    | -7.3%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-25  | Julian Strawther PTS under 10.5       | DEN @ GSW | tab         |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-25  | Sam Hauser PTS over 5.5 (6+)          | MIA @ BOS | neds        |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.42 |
| 2026-12-25  | Josh Hart PTS over 8.5 (9+)           | SAS @ NYK | pointsbetau |   2    | +5.0%  | 1.2%          | won      |             1    |                           1.25 |
| 2026-12-25  | NYK to win                            | SAS @ NYK | draftkings  |   2.71 | -5.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-25  | OKC to win                            | OKC @ MIN | draftkings  |   2.77 | -6.7%  | 0.0%          | won      |             1.77 |                           0    |
| 2026-12-25  | LAL to win                            | PHI @ LAL | draftkings  |   1.96 | -10.2% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | LAC to win                            | GSW @ LAC | draftkings  |   2.86 | +7.5%  | 1.1%          | won      |             1.86 |                           1.95 |
| 2026-12-23  | PHI to win                            | HOU @ PHI | draftkings  |   2.96 | +5.6%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-23  | Will Riley PTS over 9.5 (10+)         | CLE @ WAS | draftkings  |   2.09 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.25 |
| 2026-12-23  | Anthony Black PTS over 11.5 (12+)     | CHA @ ORL | unibet      |   1.91 | +5.4%  | 1.5%          | won      |             0.91 |                           1.36 |
| 2026-12-23  | Saddiq Bey PTS over 14.5 (15+)        | OKC @ NOP | draftkings  |   2.34 | +5.4%  | 1.0%          | won      |             1.34 |                           1.35 |
| 2026-12-23  | Dominick Barlow PTS under 7.5         | HOU @ PHI | tab         |   1.95 | +5.3%  | 1.4%          | won      |             0.95 |                           1.32 |
| 2026-12-23  | Will Riley PTS over 7.5 (8+)          | CLE @ WAS | unibet      |   1.83 | +4.7%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-23  | SAC to win                            | DAL @ SAC | draftkings  |   3.42 | -0.1%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Ja'Kobe Walter PTS over 11.5 (12+)    | TOR @ MEM | draftkings  |   2.11 | -0.7%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Immanuel Quickley PTS over 19.5 (20+) | TOR @ MEM | draftkings  |   2.09 | -2.9%  | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-23  | Marcus Smart PTS over 8.5 (9+)        | HOU @ PHI | pointsbetau |   2.05 | -5.1%  | 0.0%          | won      |             1.05 |                           0    |
| 2026-12-23  | UTA to win                            | UTA @ NYK | draftkings  |   3.49 | -5.3%  | 0.0%          | won      |             2.49 |                           0    |
| 2026-12-22  | Anthony Davis AST over 3.5 (4+)       | TOR @ WAS | draftkings  |   3.59 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-22  | Morez Johnson Jr. PTS under 10.5      | DAL @ GSW | tab         |   1.95 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-21  | Cameron Boozer PTS over 14.5 (15+)    | MEM @ NOP | draftkings  |   2.97 | +35.7% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | James Wiseman PR over 14.5 (15+)      | NYK @ CLE | draftkings  |   3.99 | +23.1% | 1.2%          | lost     |            -1    |                          -1.17 |
| 2026-12-21  | Ja Morant PRA over 34.5 (35+)         | POR @ BKN | draftkings  |   3.93 | +9.8%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-21  | Moritz Wagner PTS over 7.5 (8+)       | POR @ BKN | tab         |   1.95 | +8.0%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-21  | Carter Bryant PTS over 8.5 (9+)       | MIL @ SAS | pointsbetau |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-21  | Max Strus PTS over 10.5 (11+)         | DEN @ LAC | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Jrue Holiday AST over 5.5 (6+)        | POR @ BKN | draftkings  |   3.76 | +5.6%  | 0.5%          | won      |             2.76 |                           1.49 |

</details>

CLV vs Aussie close uses the Australian books' own closing prices (Sportsbet, TAB, PointsBet and others, margin removed, averaged) for the same bet, where they priced it. That's the market you bet into, so it's the more relevant test; Aussie books often only list points props, so coverage is partial.

CLV (closing-line value) compares the price taken with the final no-vig market price before tip. Positive CLV over a few hundred bets is the earliest reliable sign of a real edge; ROI swings for months.

## Best player props per game (main lines)

The "Best player props" box in each game's section of TODAY.md: every main-line prop with positive EV, no news flag and offered at Sportsbet, as listed on the last update before tip, graded at the price shown then. These include edges under 5%, so expect a thinner margin than best bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    376 |   191 |            -0.84 |           -0.2 |                 160.7 |                                  2.01 |                    1.3 |
| Last 30 days |   1044 |   526 |            -5.48 |           -0.5 |                 444.6 |                                 -2.58 |                   -0.6 |
| Whole season |   1839 |   916 |           -26.78 |           -1.5 |                 758.7 |                                 -1.27 |                   -0.2 |

<details><summary>Every graded game prop (1839)</summary>

| date (US)   | bet                                     | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:----------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2027-01-01  | Tobias Harris PTS over 11.5 (12+)       | SAS @ WAS | unibet      |   2.07 | +7.7%  | 1.8%          | won      |             1.07 |                           1.92 |
| 2027-01-01  | Luke Kornet PTS over 4.5 (5+)           | SAS @ WAS | pointsbetau |   2.15 | +6.3%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2027-01-01  | Trae Young PTS over 17.5 (18+)          | SAS @ WAS | pointsbetau |   2    | +6.2%  | 1.5%          | lost     |            -1    |                          -1.54 |
| 2027-01-01  | Dominick Barlow PTS under 7.5           | PHI @ MIL | draftkings  |   2.07 | +5.6%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2027-01-01  | Fred VanVleet PTS over 10.5 (11+)       | DAL @ HOU | pointsbetau |   2    | +5.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2027-01-01  | Aaron Gordon PTS under 13.5             | LAC @ TOR | pointsbetau |   2    | +4.6%  | 1.1%          | won      |             1    |                           1.15 |
| 2027-01-01  | Jaylen Brown PTS over 20.5 (21+)        | PHI @ MIL | pointsbetau |   2.05 | +4.4%  | 1.1%          | won      |             1.05 |                           1.1  |
| 2027-01-01  | Alex Sarr PTS over 13.5 (14+)           | SAS @ WAS | sportsbet   |   2    | +4.4%  | 1.1%          | lost     |            -1    |                          -1.09 |
| 2027-01-01  | Kobe Sanders PTS over 7.5 (8+)          | LAC @ TOR | draftkings  |   1.96 | +4.3%  | 1.1%          | lost     |            -1    |                          -1.12 |
| 2027-01-01  | Cam Thomas PTS under 12.5               | BOS @ UTA | unibet      |   1.88 | +4.0%  | 1.1%          | lost     |            -1    |                          -1.15 |
| 2027-01-01  | Cam Thomas PTS under 11.5               | BOS @ UTA | sportsbet   |   2.02 | +3.5%  | 0.9%          | lost     |            -1    |                          -0.86 |
| 2027-01-01  | Isaiah Joe PTS under 15.5               | ORL @ DET | tab         |   1.95 | +3.5%  | 0.9%          | won      |             0.95 |                           0.86 |
| 2027-01-01  | Zaccharie Risacher PTS over 12.5 (13+)  | DAL @ HOU | pointsbetau |   2    | +3.2%  | 0.8%          | won      |             1    |                           0.81 |
| 2027-01-01  | Allen Graves PTS under 8.5              | LAC @ TOR | tab         |   1.95 | +2.9%  | 0.8%          | won      |             0.95 |                           0.72 |
| 2027-01-01  | Duncan Robinson PTS over 13.5 (14+)     | ORL @ DET | sportsbet   |   2.08 | +2.7%  | 0.6%          | lost     |            -1    |                          -0.63 |
| 2027-01-01  | Ousmane Dieng PTS over 7.5 (8+)         | PHI @ MIL | sportsbet   |   1.96 | +2.6%  | 0.7%          | lost     |            -1    |                          -0.69 |
| 2027-01-01  | Brook Lopez PTS over 10.5 (11+)         | LAC @ TOR | tab         |   2    | +2.6%  | 0.7%          | lost     |            -1    |                          -0.65 |
| 2027-01-01  | Brook Lopez PTS over 9.5 (10+)          | LAC @ TOR | pointsbetau |   1.8  | +2.6%  | 0.8%          | lost     |            -1    |                          -0.8  |
| 2027-01-01  | Keaton Wagler PTS under 14.5            | LAC @ TOR | pointsbetau |   2    | +2.5%  | 0.6%          | lost     |            -1    |                          -0.62 |
| 2027-01-01  | Victor Wembanyama PTS over 30.5 (31+)   | SAS @ WAS | tab         |   1.95 | +2.2%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2027-01-01  | Max Strus PTS over 8.5 (9+)             | LAC @ TOR | unibet      |   1.91 | +2.2%  | 0.6%          | won      |             0.91 |                           0.55 |
| 2027-01-01  | Kevin Huerter PTS over 9.5 (10+)        | ORL @ DET | pointsbetau |   2.05 | +2.2%  | 0.5%          | won      |             1.05 |                           0.54 |
| 2027-01-01  | Kel'el Ware PTS under 16.5              | PHI @ MIL | tab         |   1.95 | +1.9%  | 0.5%          | lost     |            -1    |                          -0.51 |
| 2027-01-01  | Keyonte George PTS over 18.5 (19+)      | BOS @ UTA | tab         |   1.95 | +1.8%  | 0.5%          | lost     |            -1    |                          -0.48 |
| 2027-01-01  | Alperen Sengun PTS under 22.5           | DAL @ HOU | unibet      |   1.92 | +1.8%  | 0.5%          | won      |             0.92 |                           0.45 |
| 2027-01-01  | AJ Dybantsa PTS over 17.5 (18+)         | SAS @ WAS | pointsbetau |   1.87 | +1.5%  | 0.4%          | won      |             0.87 |                           0.37 |
| 2027-01-01  | LeBron James PTS over 16.5 (17+)        | PHI @ MIL | unibet      |   1.95 | +1.4%  | 0.4%          | won      |             0.95 |                           0.36 |
| 2027-01-01  | Santi Aldama PTS over 14.5 (15+)        | DAL @ HOU | pointsbetau |   1.9  | +1.4%  | 0.4%          | won      |             0.9  |                           0.34 |
| 2027-01-01  | Tre Johnson PTS over 12.5 (13+)         | SAS @ WAS | sportsbet   |   2.05 | +1.1%  | 0.3%          | won      |             1.05 |                           0.27 |
| 2027-01-01  | Luke Kornet PTS under 4.5               | SAS @ WAS | tab         |   2    | +1.1%  | 0.3%          | won      |             1    |                           0.28 |
| 2027-01-01  | Tobias Harris PTS over 10.5 (11+)       | SAS @ WAS | sportsbet   |   1.8  | +1.0%  | 0.3%          | won      |             0.8  |                           0.25 |
| 2027-01-01  | Jaren Jackson Jr. PTS over 11.5 (12+)   | BOS @ UTA | sportsbet   |   1.85 | +1.0%  | 0.3%          | lost     |            -1    |                          -0.29 |
| 2027-01-01  | AJ Dybantsa AST over 3.5 (4+)           | SAS @ WAS | draftkings  |   2.2  | +0.9%  | 0.2%          | won      |             1.2  |                           0.24 |
| 2027-01-01  | Devin Vassell PTS over 12.5 (13+)       | SAS @ WAS | pointsbetau |   1.83 | +0.9%  | 0.3%          | won      |             0.83 |                           0.23 |
| 2027-01-01  | Collin Murray-Boyles PTS under 16.5     | LAC @ TOR | pointsbetau |   1.9  | +0.9%  | 0.2%          | lost     |            -1    |                          -0.25 |
| 2027-01-01  | Fred VanVleet PA over 15.5 (16+)        | DAL @ HOU | draftkings  |   1.96 | +0.9%  | 0.2%          | lost     |            -1    |                          -0.22 |
| 2027-01-01  | Morez Johnson Jr. 3PM over 0.5 (1+)     | DAL @ HOU | draftkings  |   2.53 | +0.8%  | 0.1%          | lost     |            -1    |                          -0.13 |
| 2027-01-01  | Isaiah Joe 3PM under 2.5                | ORL @ DET | draftkings  |   2.26 | +0.8%  | 0.2%          | won      |             1.26 |                           0.2  |
| 2027-01-01  | Paul Reed PTS over 9.5 (10+)            | ORL @ DET | pointsbetau |   2.05 | +0.8%  | 0.2%          | lost     |            -1    |                          -0.19 |
| 2027-01-01  | Immanuel Quickley PTS over 18.5 (19+)   | LAC @ TOR | tab         |   1.95 | +0.8%  | 0.2%          | won      |             0.95 |                           0.19 |
| 2027-01-01  | Victor Wembanyama AST over 3.5 (4+)     | SAS @ WAS | draftkings  |   2.21 | +0.8%  | 0.2%          | lost     |            -1    |                          -0.16 |
| 2027-01-01  | Tobias Harris PA over 13.5 (14+)        | SAS @ WAS | draftkings  |   1.99 | +0.8%  | 0.2%          | won      |             0.99 |                           0.19 |
| 2027-01-01  | Brice Sensabaugh PTS under 12.5         | BOS @ UTA | draftkings  |   1.86 | +0.7%  | 0.2%          | won      |             0.86 |                           0.17 |
| 2027-01-01  | Santi Aldama RA over 8.5 (9+)           | DAL @ HOU | draftkings  |   1.87 | +0.6%  | 0.2%          | won      |             0.87 |                           0.16 |
| 2027-01-01  | Keaton Wagler PR under 18.5             | LAC @ TOR | draftkings  |   1.96 | +0.6%  | 0.1%          | lost     |            -1    |                          -0.15 |
| 2027-01-01  | Fred VanVleet PR over 12.5 (13+)        | DAL @ HOU | draftkings  |   1.85 | +0.6%  | 0.2%          | lost     |            -1    |                          -0.17 |
| 2027-01-01  | Bub Carrington PTS over 7.5 (8+)        | SAS @ WAS | draftkings  |   1.93 | +0.5%  | 0.1%          | won      |             0.93 |                           0.13 |
| 2027-01-01  | Naji Marshall PRA over 23.5 (24+)       | DAL @ HOU | draftkings  |   1.95 | +0.5%  | 0.1%          | lost     |            -1    |                          -0.13 |
| 2027-01-01  | AJ Dybantsa RA over 10.5 (11+)          | SAS @ WAS | draftkings  |   2.04 | +0.4%  | 0.1%          | won      |             1.04 |                           0.1  |
| 2027-01-01  | Santi Aldama PA over 17.5 (18+)         | DAL @ HOU | draftkings  |   1.91 | +0.4%  | 0.1%          | won      |             0.91 |                           0.11 |
| 2027-01-01  | Tristan da Silva 3PM under 2.5          | ORL @ DET | draftkings  |   1.96 | +0.4%  | 0.1%          | won      |             0.96 |                           0.1  |
| 2027-01-01  | Naji Marshall STL over 1.5 (2+)         | DAL @ HOU | draftkings  |   2.44 | +0.4%  | 0.1%          | lost     |            -1    |                          -0.06 |
| 2027-01-01  | AJ Dybantsa PA over 21.5 (22+)          | SAS @ WAS | draftkings  |   1.92 | +0.4%  | 0.1%          | won      |             0.92 |                           0.08 |
| 2027-01-01  | Aaron Gordon PRA under 22.5             | LAC @ TOR | draftkings  |   1.88 | +0.3%  | 0.1%          | won      |             0.88 |                           0.09 |
| 2027-01-01  | Santi Aldama PTS over 15.5 (16+)        | DAL @ HOU | tab         |   2    | +0.3%  | 0.1%          | won      |             1    |                           0.07 |
| 2027-01-01  | Keaton Wagler PTS under 15.5            | LAC @ TOR | draftkings  |   1.8  | +0.2%  | 0.1%          | lost     |            -1    |                          -0.08 |
| 2027-01-01  | Fred VanVleet RA over 7.5 (8+)          | DAL @ HOU | draftkings  |   2.07 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.05 |
| 2027-01-01  | Amen Thompson PTS over 15.5 (16+)       | DAL @ HOU | pointsbetau |   1.95 | +0.2%  | 0.1%          | won      |             0.95 |                           0.06 |
| 2027-01-01  | Victor Wembanyama RA over 14.5 (15+)    | SAS @ WAS | draftkings  |   1.78 | +0.2%  | 0.1%          | lost     |            -1    |                          -0.07 |
| 2027-01-01  | AJ Dybantsa PR over 24.5 (25+)          | SAS @ WAS | draftkings  |   1.84 | +0.2%  | 0.1%          | won      |             0.84 |                           0.05 |
| 2027-01-01  | Trae Young PR over 19.5 (20+)           | SAS @ WAS | draftkings  |   1.79 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.04 |
| 2027-01-01  | Keaton Wagler PR under 19.5             | LAC @ TOR | draftkings  |   1.79 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.04 |
| 2027-01-01  | Aaron Gordon PA under 16.5              | LAC @ TOR | draftkings  |   1.92 | +0.1%  | 0.0%          | won      |             0.92 |                           0.02 |
| 2027-01-01  | Alex Sarr 3PM over 1.5 (2+)             | SAS @ WAS | draftkings  |   2.06 | +0.1%  | 0.0%          | lost     |            -1    |                          -0.01 |
| 2027-01-01  | Joel Embiid RA over 12.5 (13+)          | PHI @ MIL | draftkings  |   1.92 | +0.0%  | 0.0%          | lost     |            -1    |                          -0.01 |
| 2026-12-31  | Kenrich Williams PTS over 9.5 (10+)     | MIA @ OKC | draftkings  |   2.56 | +19.9% | 2.0%          | won      |             1.56 |                           3.12 |
| 2026-12-31  | Ryan Kalkbrenner PTS over 4.5 (5+)      | SAS @ CHA | draftkings  |   2.1  | +10.1% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-31  | Jalen Brunson PTS over 25.5 (26+)       | NYK @ PHX | pointsbetau |   1.95 | +5.2%  | 1.4%          | lost     |            -1    |                          -1.37 |
| 2026-12-31  | CJ McCollum PTS over 11.5 (12+)         | MIL @ ATL | draftkings  |   2.01 | +4.7%  | 1.2%          | won      |             1.01 |                           1.17 |
| 2026-12-31  | Evan Mobley PTS under 17.5              | LAC @ CLE | tab         |   1.95 | +4.2%  | 1.1%          | lost     |            -1    |                          -1.11 |
| 2026-12-31  | Nate Ament PTS under 9.5                | MIL @ ATL | pointsbetau |   2    | +4.1%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-31  | Marvin Bagley III PTS over 6.5 (7+)     | DEN @ MIN | unibet      |   1.97 | +3.7%  | 1.0%          | lost     |            -1    |                          -0.96 |
| 2026-12-31  | Aaron Gordon PTS under 13.5             | LAC @ CLE | betright    |   2    | +3.2%  | 0.8%          | won      |             1    |                           0.81 |
| 2026-12-31  | Bennett Stirtz PTS over 8.5 (9+)        | MIA @ OKC | draftkings  |   1.93 | +2.9%  | 0.8%          | won      |             0.93 |                           0.72 |
| 2026-12-31  | Quentin Grimes PTS over 10.5 (11+)      | LAL @ NOP | neds        |   1.88 | +2.7%  | 0.8%          | won      |             0.88 |                           0.68 |
| 2026-12-31  | Nikola Jokic PTS under 26.5             | DEN @ MIN | sportsbet   |   1.96 | +2.5%  | 0.6%          | won      |             0.96 |                           0.61 |
| 2026-12-31  | Donte DiVincenzo PTS over 10.5 (11+)    | DEN @ MIN | sportsbet   |   2.02 | +2.4%  | 0.6%          | lost     |            -1    |                          -0.58 |
| 2026-12-31  | Kelly Oubre Jr. PTS under 13.5          | ORL @ IND | pointsbetau |   1.95 | +2.4%  | 0.6%          | won      |             0.95 |                           0.59 |
| 2026-12-31  | Egor Demin PTS under 8.5                | BKN @ SAC | draftkings  |   2    | +2.3%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-31  | Zach LaVine PTS under 17.5              | BKN @ SAC | pointsbetau |   2.05 | +2.3%  | 0.5%          | lost     |            -1    |                          -0.54 |
| 2026-12-31  | Collin Gillespie PTS under 12.5         | NYK @ PHX | tab         |   1.95 | +2.2%  | 0.6%          | won      |             0.95 |                           0.54 |
| 2026-12-31  | Klay Thompson PTS under 13.5            | MIA @ OKC | unibet      |   1.88 | +2.1%  | 0.6%          | won      |             0.88 |                           0.53 |
| 2026-12-31  | Dyson Daniels PTS under 11.5            | MIL @ ATL | pointsbetau |   2.05 | +2.0%  | 0.5%          | won      |             1.05 |                           0.49 |
| 2026-12-31  | Trey Murphy III PTS under 16.5          | BKN @ SAC | pointsbetau |   2    | +1.8%  | 0.4%          | lost     |            -1    |                          -0.45 |
| 2026-12-31  | Pascal Siakam PTS over 20.5 (21+)       | ORL @ IND | pointsbetau |   2    | +1.6%  | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-31  | Moussa Diabate PTS over 8.5 (9+)        | SAS @ CHA | draftkings  |   1.93 | +1.6%  | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-31  | Kingston Flemings PTS under 12.5        | MIL @ ATL | draftkings  |   1.93 | +1.6%  | 0.4%          | won      |             0.93 |                           0.41 |
| 2026-12-31  | Julius Randle PTS under 23.5            | BKN @ SAC | tab         |   1.9  | +1.6%  | 0.4%          | won      |             0.9  |                           0.4  |
| 2026-12-31  | Precious Achiuwa PTS over 11.5 (12+)    | BKN @ SAC | pointsbetau |   2.1  | +1.6%  | 0.4%          | lost     |            -1    |                          -0.36 |
| 2026-12-31  | Nickeil Alexander-Walker PTS under 22.5 | MIL @ ATL | pointsbetau |   2    | +1.6%  | 0.4%          | lost     |            -1    |                          -0.4  |
| 2026-12-31  | Brook Lopez PTS over 10.5 (11+)         | LAC @ CLE | draftkings  |   1.97 | +1.6%  | 0.4%          | lost     |            -1    |                          -0.41 |
| 2026-12-31  | Collin Gillespie 3PM under 2.5          | NYK @ PHX | draftkings  |   2.11 | +1.5%  | 0.3%          | won      |             1.11 |                           0.37 |
| 2026-12-31  | Devin Booker PTS under 28.5             | NYK @ PHX | betright    |   1.94 | +1.2%  | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-31  | Julian Strawther PTS under 12.5         | DEN @ MIN | betright    |   1.94 | +1.0%  | 0.3%          | lost     |            -1    |                          -0.27 |
| 2026-12-31  | Mikel Brown Jr. 3PM under 2.5           | BKN @ SAC | draftkings  |   2.14 | +1.0%  | 0.2%          | lost     |            -1    |                          -0.21 |
| 2026-12-31  | Ayo Dosunmu PTS over 18.5 (19+)         | DEN @ MIN | sportsbet   |   2    | +0.9%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-31  | Wendell Carter Jr. RA over 9.5 (10+)    | ORL @ IND | draftkings  |   1.95 | +0.9%  | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-31  | Danny Wolf PTS over 8.5 (9+)            | BKN @ SAC | draftkings  |   2.04 | +0.7%  | 0.2%          | won      |             1.04 |                           0.18 |
| 2026-12-31  | Aaron Gordon PTS under 14.5             | LAC @ CLE | pointsbetau |   1.83 | +0.6%  | 0.2%          | won      |             0.83 |                           0.16 |
| 2026-12-31  | Andrew Nembhard PTS under 12.5          | ORL @ IND | pointsbetau |   1.95 | +0.6%  | 0.2%          | won      |             0.95 |                           0.15 |

</details>

## Day by day (last 30)

Sanity flags are the automatic checks on the day's last projections (see TODAY.md): a rising count means something in the inputs is going wrong.

| date       |   games |   players | minutes miss (model / last-10)   | points miss (model / last-10)   |   points lean | sanity flags         |
|:-----------|--------:|----------:|:---------------------------------|:--------------------------------|--------------:|:---------------------|
| 2027-01-01 |       6 |        92 | 5.00 / 6.01                      | 5.41 / 5.64                     |          1.27 | 0 (none)             |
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
