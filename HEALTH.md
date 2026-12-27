# Model health

Rebuilt 2026-12-27 by the nightly grading run. Back to [TODAY.md](TODAY.md).

## Verdict: **SAME**

Last 7 days 2.0% better than baseline, 30 days 3.7%: steady.

How to read this: the model is judged against a simple rule anyone could use, each player's average over his last 10 games. "% better" is how much smaller the model's average miss is. Watch the trend, not single days: one game day is mostly noise.

## Projection accuracy (players the model had at 90%+ to play)

| window                      |   game days |   players |   minutes miss |   minutes % better than last-10 |   minutes lean (+ = too high) |   points miss |   points % better than last-10 |   points lean (+ = too high) |
|:----------------------------|------------:|----------:|---------------:|--------------------------------:|------------------------------:|--------------:|-------------------------------:|-----------------------------:|
| Last 7 days                 |           5 |       687 |           5    |                             7.7 |                          1.8  |          5.07 |                            2   |                         0.84 |
| Last 30 days                |          27 |      3179 |           4.88 |                            11.5 |                          1.49 |          5    |                            3.7 |                         0.72 |
| Season                      |          54 |      6786 |           4.9  |                            12.3 |                          1.51 |          5    |                            3.4 |                         0.76 |
| Backtest (held-out 2025-26) |             |           |                |                            15.4 |                               |               |                            5.4 |                              |

Live should sit near the backtest line. Well below it for weeks means the model is doing worse on new games than it did in testing (overfitting or something broke).

## Best bets (EV ≥ 5%, odds ≤ 4)

**Main record: the final list.** The bets still in TODAY.md's best-bets table on the last update before each game's tip (after lineups and injury news), graded at the price shown then.

Each table shows two ways of counting: units at a flat 1-unit stake on every bet (so results compare cleanly), and profit at the sheet's suggested stake, the quarter-Kelly % of bankroll capped at 2% that TODAY.md shows on every bet. ROI (sheet stakes) is that profit divided by the total staked. Rows are the last 7 days, last 30 days and whole season; a longer period only gets its own row once it holds more bets than the shorter one.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     27 |    11 |            -0.92 |           -3.4 |                  35.7 |                                 -3.91 |                  -10.9 |
| Last 30 days |     81 |    38 |            11.9  |           14.7 |                 101.8 |                                  5.94 |                    5.8 |
| Whole season |    141 |    64 |            11.33 |            8   |                 188.2 |                                  7.79 |                    4.1 |

<details><summary>Every final-list bet (141)</summary>

| date (US)   | bet                                      | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:-----------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-26  | Will Riley PTS over 9.5 (10+)            | POR @ WAS | tab         |   1.9  | +9.8%  | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-26  | Grant Williams PTS over 8.5 (9+)         | CHA @ ATL | draftkings  |   2.06 | +8.5%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-26  | Ace Bailey PTS over 14.5 (15+)           | IND @ UTA | draftkings  |   2.21 | +8.1%  | 1.7%          | lost     |            -1    |                          -1.68 |
| 2026-12-26  | Keaton Wagler PTS under 15.5             | MEM @ LAC | tab         |   1.95 | +7.9%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-26  | Zuby Ejiofor REB over 5.5 (6+)           | CHA @ ATL | draftkings  |   3.84 | +5.9%  | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-25  | Julian Strawther PTS under 10.5          | DEN @ GSW | tab         |   1.95 | +5.4%  | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-25  | Josh Hart PTS over 8.5 (9+)              | SAS @ NYK | pointsbetau |   2    | +5.0%  | 1.2%          | won      |             1    |                           1.25 |
| 2026-12-23  | LAC to win                               | GSW @ LAC | draftkings  |   2.8  | +7.5%  | 1.1%          | won      |             1.8  |                           1.89 |
| 2026-12-23  | PHI to win                               | HOU @ PHI | draftkings  |   3.05 | +5.6%  | 0.7%          | lost     |            -1    |                          -0.68 |
| 2026-12-23  | Will Riley PTS over 9.5 (10+)            | CLE @ WAS | draftkings  |   2.09 | +5.5%  | 1.2%          | lost     |            -1    |                          -1.25 |
| 2026-12-23  | Anthony Black PTS over 11.5 (12+)        | CHA @ ORL | unibet      |   1.91 | +5.4%  | 1.5%          | won      |             0.91 |                           1.36 |
| 2026-12-23  | Saddiq Bey PTS over 14.5 (15+)           | OKC @ NOP | draftkings  |   2.34 | +5.4%  | 1.0%          | won      |             1.34 |                           1.35 |
| 2026-12-23  | Dominick Barlow PTS under 7.5            | HOU @ PHI | tab         |   1.95 | +5.3%  | 1.4%          | won      |             0.95 |                           1.32 |
| 2026-12-22  | Anthony Davis AST over 3.5 (4+)          | TOR @ WAS | draftkings  |   3.88 | +6.6%  | 0.6%          | lost     |            -1    |                          -0.57 |
| 2026-12-22  | Morez Johnson Jr. PTS under 10.5         | DAL @ GSW | tab         |   1.95 | +5.5%  | 1.5%          | lost     |            -1    |                          -1.45 |
| 2026-12-21  | Cameron Boozer PTS over 14.5 (15+)       | MEM @ NOP | draftkings  |   2.97 | +35.7% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-21  | Moritz Wagner PTS over 7.5 (8+)          | POR @ BKN | tab         |   1.95 | +8.0%  | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-21  | Carter Bryant PTS over 8.5 (9+)          | MIL @ SAS | pointsbetau |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-21  | Max Strus PTS over 10.5 (11+)            | DEN @ LAC | sportsbet   |   2.05 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.38 |
| 2026-12-21  | Jrue Holiday AST over 5.5 (6+)           | POR @ BKN | draftkings  |   3.58 | +5.6%  | 0.5%          | won      |             2.58 |                           1.39 |
| 2026-12-21  | Mikal Bridges PTS over 19.5 (20+)        | NYK @ CLE | draftkings  |   3.82 | +5.3%  | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-21  | Carter Bryant PRA over 19.5 (20+)        | MIL @ SAS | draftkings  |   3.65 | +5.1%  | 0.5%          | won      |             2.65 |                           1.27 |
| 2026-12-20  | MIL to win                               | GSW @ MIL | draftkings  |   3.59 | +48.4% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Alex Sarr PTS over 11.5 (12+)            | WAS @ BKN | draftkings  |   2.82 | +16.2% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | AJ Green PTS over 7.5 (8+)               | GSW @ MIL | pointsbetau |   1.87 | +11.6% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-20  | Bam Adebayo PTS over 19.5 (20+)          | SAC @ MIA | draftkings  |   2.09 | +7.4%  | 1.7%          | won      |             1.09 |                           1.84 |
| 2026-12-20  | Darius Garland PTS over 18.5 (19+)       | IND @ LAC | pointsbetau |   2    | +6.7%  | 1.7%          | lost     |            -1    |                          -1.67 |
| 2026-12-20  | Baylor Scheierman PTS over 6.5 (7+)      | DET @ BOS | draftkings  |   2.01 | +5.8%  | 1.4%          | lost     |            -1    |                          -1.44 |
| 2026-12-20  | Sam Hauser PTS over 9.5 (10+)            | DET @ BOS | draftkings  |   3.94 | +5.1%  | 0.4%          | lost     |            -1    |                          -0.43 |
| 2026-12-20  | Jusuf Nurkic PR over 19.5 (20+)          | UTA @ CLE | draftkings  |   3.49 | +5.1%  | 0.5%          | lost     |            -1    |                          -0.51 |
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
| 2026-12-01  | Buddy Hield PTS under 13.5               | NYK @ CHI | unibet      |   1.95 | +5.0%  | 1.3%          | won      |             0.95 |                           1.25 |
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

</details>

## Long shots (EV ≥ 5%, odds above 4)

TODAY.md's long-shot table, graded the same way: the final pre-tip list at the price shown then, 1 unit flat. Expect long losing runs; judge it over hundreds of bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    133 |     4 |           -81.8  |          -61.5 |                  37.8 |                                -26.34 |                  -69.6 |
| Last 30 days |    618 |    36 |          -176.67 |          -28.6 |                 177.9 |                                -51.85 |                  -29.1 |
| Whole season |   1100 |    68 |          -212.88 |          -19.4 |                 299.3 |                                -63.85 |                  -21.3 |

<details><summary>Every long shot (1100)</summary>

| date (US)   | bet                                         | game      | book       |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------------|:----------|:-----------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-26  | Trae Young PA over 39.5 (40+)               | POR @ WAS | draftkings |  14.4  | +32.6% | 0.6%          | lost     |             -1   |                          -0.61 |
| 2026-12-26  | Trae Young PA over 44.5 (45+)               | POR @ WAS | draftkings |  26    | +30.3% | 0.3%          | lost     |             -1   |                          -0.3  |
| 2026-12-26  | Brook Lopez AST over 3.5 (4+)               | MEM @ LAC | draftkings |  13    | +20.4% | 0.4%          | lost     |             -1   |                          -0.42 |
| 2026-12-26  | Baba Miller AST over 5.5 (6+)               | MEM @ LAC | draftkings |  20.4  | +20.1% | 0.3%          | lost     |             -1   |                          -0.26 |
| 2026-12-26  | T.J. McConnell AST over 9.5 (10+)           | IND @ UTA | draftkings |  13    | +19.6% | 0.4%          | lost     |             -1   |                          -0.41 |
| 2026-12-26  | Brook Lopez PRA over 24.5 (25+)             | MEM @ LAC | draftkings |   8.8  | +19.2% | 0.6%          | lost     |             -1   |                          -0.61 |
| 2026-12-26  | Pascal Siakam PA over 39.5 (40+)            | IND @ UTA | draftkings |  16    | +18.4% | 0.3%          | lost     |             -1   |                          -0.31 |
| 2026-12-26  | Brook Lopez REB over 7.5 (8+)               | MEM @ LAC | draftkings |  13.2  | +17.2% | 0.4%          | lost     |             -1   |                          -0.35 |
| 2026-12-26  | T.J. McConnell AST over 11.5 (12+)          | IND @ UTA | draftkings |  27    | +16.4% | 0.2%          | lost     |             -1   |                          -0.16 |
| 2026-12-26  | Brook Lopez PRA over 29.5 (30+)             | MEM @ LAC | draftkings |  19.8  | +16.4% | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-26  | Trae Young AST over 15.5 (16+)              | POR @ WAS | draftkings |  23    | +16.1% | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-26  | AJ Dybantsa PRA over 44.5 (45+)             | POR @ WAS | draftkings |  15.8  | +16.0% | 0.3%          | lost     |             -1   |                          -0.27 |
| 2026-12-26  | Andrew Nembhard AST over 13.5 (14+)         | IND @ UTA | draftkings |  13    | +15.8% | 0.3%          | lost     |             -1   |                          -0.33 |
| 2026-12-26  | Trae Young AST over 13.5 (14+)              | POR @ WAS | draftkings |  10.8  | +15.0% | 0.4%          | lost     |             -1   |                          -0.38 |
| 2026-12-26  | AJ Dybantsa PRA over 39.5 (40+)             | POR @ WAS | draftkings |   8.1  | +14.5% | 0.5%          | lost     |             -1   |                          -0.51 |
| 2026-12-26  | Trae Young PR over 34.5 (35+)               | POR @ WAS | draftkings |  14.8  | +14.1% | 0.3%          | lost     |             -1   |                          -0.26 |
| 2026-12-26  | Andrew Nembhard AST over 15.5 (16+)         | IND @ UTA | draftkings |  28    | +14.0% | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-26  | Jrue Holiday AST over 9.5 (10+)             | POR @ WAS | draftkings |  23    | +12.7% | 0.1%          | lost     |             -1   |                          -0.14 |
| 2026-12-26  | Obi Toppin AST over 3.5 (4+)                | IND @ UTA | draftkings |  11.4  | +12.2% | 0.3%          | lost     |             -1   |                          -0.29 |
| 2026-12-26  | Jrue Holiday AST over 7.5 (8+)              | POR @ WAS | draftkings |   8.3  | +11.6% | 0.4%          | lost     |             -1   |                          -0.4  |
| 2026-12-26  | Zuby Ejiofor REB over 7.5 (8+)              | CHA @ ATL | draftkings |  10.3  | +11.5% | 0.3%          | lost     |             -1   |                          -0.31 |
| 2026-12-26  | T.J. McConnell AST over 7.5 (8+)            | IND @ UTA | draftkings |   5.49 | +11.4% | 0.6%          | lost     |             -1   |                          -0.64 |
| 2026-12-26  | Trae Young PR over 29.5 (30+)               | POR @ WAS | draftkings |   6.89 | +11.2% | 0.5%          | lost     |             -1   |                          -0.48 |
| 2026-12-26  | AJ Dybantsa PR over 39.5 (40+)              | POR @ WAS | draftkings |  13.6  | +10.5% | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-26  | Cooper Flagg PTS over 49.5 (50+)            | PHX @ DAL | draftkings |  27    | +9.9%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-25  | Shai Gilgeous-Alexander PTS over 49.5 (50+) | OKC @ MIN | draftkings |  21    | +24.1% | 0.3%          | lost     |             -1   |                          -0.3  |
| 2026-12-25  | Shai Gilgeous-Alexander PA over 59.5 (60+)  | OKC @ MIN | draftkings |  27    | +18.4% | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-25  | Ayo Dosunmu PA over 39.5 (40+)              | OKC @ MIN | draftkings |  23    | +17.7% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-25  | Shai Gilgeous-Alexander PA over 54.5 (55+)  | OKC @ MIN | draftkings |  14.6  | +13.5% | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-25  | Shai Gilgeous-Alexander PR over 54.5 (55+)  | OKC @ MIN | draftkings |  17    | +12.7% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-25  | Shai Gilgeous-Alexander PTS over 54.5 (55+) | OKC @ MIN | draftkings |  29    | +12.3% | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-25  | Shai Gilgeous-Alexander PTS over 44.5 (45+) | OKC @ MIN | draftkings |   9.9  | +12.0% | 0.3%          | lost     |             -1   |                          -0.34 |
| 2026-12-25  | Karl-Anthony Towns PRA over 54.5 (55+)      | SAS @ NYK | draftkings |  17.8  | +7.8%  | 0.1%          | lost     |             -1   |                          -0.12 |
| 2026-12-25  | VJ Edgecombe AST over 7.5 (8+)              | PHI @ LAL | draftkings |  11.2  | +7.5%  | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-25  | Jaden McDaniels PR over 39.5 (40+)          | OKC @ MIN | draftkings |  15    | +7.5%  | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-25  | Yaxel Lendeborg AST over 7.5 (8+)           | DEN @ GSW | draftkings |  10.6  | +7.3%  | 0.2%          | won      |              9.6 |                           1.82 |
| 2026-12-25  | Rudy Gobert PRA over 34.5 (35+)             | OKC @ MIN | draftkings |   8.4  | +6.5%  | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-25  | Karl-Anthony Towns PTS over 34.5 (35+)      | SAS @ NYK | draftkings |  18.8  | +6.2%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-25  | Karl-Anthony Towns PRA over 49.5 (50+)      | SAS @ NYK | draftkings |   9.4  | +6.2%  | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-25  | Shai Gilgeous-Alexander PR over 49.5 (50+)  | OKC @ MIN | draftkings |   8.8  | +6.1%  | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-25  | Jalen Brunson AST over 9.5 (10+)            | SAS @ NYK | draftkings |   8.6  | +6.0%  | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-25  | Jaden McDaniels PTS over 34.5 (35+)         | OKC @ MIN | draftkings |  20.6  | +5.8%  | 0.1%          | lost     |             -1   |                          -0.07 |
| 2026-12-25  | Shai Gilgeous-Alexander AST over 9.5 (10+)  | OKC @ MIN | draftkings |  14.4  | +5.7%  | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-25  | Jalen Brunson AST over 11.5 (12+)           | SAS @ NYK | draftkings |  22    | +5.5%  | 0.1%          | lost     |             -1   |                          -0.07 |
| 2026-12-25  | Rudy Gobert AST over 5.5 (6+)               | OKC @ MIN | draftkings |  19.6  | +5.5%  | 0.1%          | lost     |             -1   |                          -0.07 |
| 2026-12-25  | Charles Bassey REB over 11.5 (12+)          | DEN @ GSW | draftkings |  12.4  | +5.4%  | 0.1%          | lost     |             -1   |                          -0.12 |
| 2026-12-25  | Jaden McDaniels REB over 9.5 (10+)          | OKC @ MIN | draftkings |   7.4  | +5.4%  | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-25  | Austin Reaves PA over 54.5 (55+)            | PHI @ LAL | draftkings |  18.4  | +5.0%  | 0.1%          | lost     |             -1   |                          -0.07 |
| 2026-12-23  | Baba Miller PA over 19.5 (20+)              | GSW @ LAC | draftkings |  15.2  | +38.4% | 0.7%          | lost     |             -1   |                          -0.68 |
| 2026-12-23  | Shai Gilgeous-Alexander PRA over 64.5 (65+) | OKC @ NOP | draftkings |  25    | +29.7% | 0.3%          | lost     |             -1   |                          -0.31 |
| 2026-12-23  | Shai Gilgeous-Alexander PTS over 54.5 (55+) | OKC @ NOP | draftkings |  31    | +29.0% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-23  | Devin Booker AST over 9.5 (10+)             | IND @ PHX | draftkings |  17.6  | +25.4% | 0.4%          | lost     |             -1   |                          -0.38 |
| 2026-12-23  | Shai Gilgeous-Alexander PA over 59.5 (60+)  | OKC @ NOP | draftkings |  22    | +24.6% | 0.3%          | lost     |             -1   |                          -0.29 |
| 2026-12-23  | Baba Miller PRA over 24.5 (25+)             | GSW @ LAC | draftkings |  11.2  | +24.1% | 0.6%          | lost     |             -1   |                          -0.59 |
| 2026-12-23  | Baba Miller PTS over 19.5 (20+)             | GSW @ LAC | draftkings |  26    | +23.6% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-23  | Devin Booker PA over 54.5 (55+)             | IND @ PHX | draftkings |  21    | +22.9% | 0.3%          | lost     |             -1   |                          -0.29 |
| 2026-12-23  | Devin Booker PR over 49.5 (50+)             | IND @ PHX | draftkings |  16.8  | +21.9% | 0.4%          | lost     |             -1   |                          -0.35 |
| 2026-12-23  | Giannis Antetokounmpo PA over 54.5 (55+)    | CHI @ MIA | draftkings |  24    | +21.5% | 0.2%          | lost     |             -1   |                          -0.23 |
| 2026-12-23  | Shai Gilgeous-Alexander PR over 59.5 (60+)  | OKC @ NOP | draftkings |  27    | +20.4% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-23  | Devin Booker PA over 49.5 (50+)             | IND @ PHX | draftkings |  11.6  | +19.4% | 0.5%          | lost     |             -1   |                          -0.46 |
| 2026-12-23  | Giannis Antetokounmpo PTS over 49.5 (50+)   | CHI @ MIA | draftkings |  31    | +19.2% | 0.2%          | lost     |             -1   |                          -0.16 |
| 2026-12-23  | Devin Booker PTS over 49.5 (50+)            | IND @ PHX | draftkings |  24    | +18.5% | 0.2%          | lost     |             -1   |                          -0.2  |
| 2026-12-23  | Cooper Flagg PTS over 49.5 (50+)            | DAL @ SAC | draftkings |  27    | +17.7% | 0.2%          | lost     |             -1   |                          -0.17 |
| 2026-12-23  | Shai Gilgeous-Alexander PA over 54.5 (55+)  | OKC @ NOP | draftkings |  11.8  | +17.2% | 0.4%          | lost     |             -1   |                          -0.4  |
| 2026-12-23  | Baba Miller PRA over 29.5 (30+)             | GSW @ LAC | draftkings |  24    | +17.1% | 0.2%          | lost     |             -1   |                          -0.19 |
| 2026-12-23  | Domantas Sabonis REB over 19.5 (20+)        | DAL @ SAC | draftkings |  18.4  | +16.6% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-23  | Josh Giddey AST over 13.5 (14+)             | CHI @ MIA | draftkings |  11.6  | +16.2% | 0.4%          | lost     |             -1   |                          -0.38 |
| 2026-12-23  | Josh Giddey AST over 15.5 (16+)             | CHI @ MIA | draftkings |  24    | +16.0% | 0.2%          | lost     |             -1   |                          -0.17 |
| 2026-12-23  | Kevin Durant PA over 44.5 (45+)             | HOU @ PHI | draftkings |  22    | +15.9% | 0.2%          | lost     |             -1   |                          -0.19 |
| 2026-12-23  | Scoot Henderson AST over 5.5 (6+)           | POR @ BOS | draftkings |  10.3  | +15.9% | 0.4%          | lost     |             -1   |                          -0.43 |
| 2026-12-23  | Brook Lopez PRA over 24.5 (25+)             | GSW @ LAC | draftkings |   8.1  | +15.3% | 0.5%          | won      |              7.1 |                           3.83 |
| 2026-12-23  | Trae Young AST over 13.5 (14+)              | CLE @ WAS | draftkings |  10.4  | +15.2% | 0.4%          | lost     |             -1   |                          -0.4  |
| 2026-12-23  | Giannis Antetokounmpo PA over 49.5 (50+)    | CHI @ MIA | draftkings |  12.8  | +14.7% | 0.3%          | lost     |             -1   |                          -0.31 |
| 2026-12-22  | Shai Gilgeous-Alexander PA over 59.5 (60+)  | DET @ OKC | draftkings |  26    | +23.1% | 0.2%          | lost     |             -1   |                          -0.23 |
| 2026-12-22  | Shai Gilgeous-Alexander PRA over 64.5 (65+) | DET @ OKC | draftkings |  25    | +22.7% | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-22  | Trae Young AST over 13.5 (14+)              | TOR @ WAS | draftkings |  16.6  | +21.1% | 0.3%          | lost     |             -1   |                          -0.34 |
| 2026-12-22  | Trae Young AST over 15.5 (16+)              | TOR @ WAS | draftkings |  30    | +17.3% | 0.1%          | lost     |             -1   |                          -0.15 |
| 2026-12-22  | Anthony Davis PA over 39.5 (40+)            | TOR @ WAS | draftkings |  16.2  | +16.9% | 0.3%          | lost     |             -1   |                          -0.28 |
| 2026-12-22  | Shai Gilgeous-Alexander PTS over 54.5 (55+) | DET @ OKC | draftkings |  30    | +14.9% | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-22  | Shai Gilgeous-Alexander AST over 9.5 (10+)  | DET @ OKC | draftkings |  10.4  | +13.7% | 0.4%          | lost     |             -1   |                          -0.36 |
| 2026-12-22  | Trae Young AST over 11.5 (12+)              | TOR @ WAS | draftkings |   7.1  | +13.6% | 0.6%          | lost     |             -1   |                          -0.56 |
| 2026-12-22  | Anthony Davis AST over 5.5 (6+)             | TOR @ WAS | draftkings |  14.8  | +12.3% | 0.2%          | lost     |             -1   |                          -0.22 |
| 2026-12-22  | Brandin Podziemski PR over 39.5 (40+)       | DAL @ GSW | draftkings |  26    | +10.9% | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-22  | Shai Gilgeous-Alexander AST over 11.5 (12+) | DET @ OKC | draftkings |  25    | +10.5% | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-22  | Anthony Davis PRA over 54.5 (55+)           | TOR @ WAS | draftkings |  15.6  | +10.2% | 0.2%          | lost     |             -1   |                          -0.18 |
| 2026-12-22  | Brandin Podziemski PA over 39.5 (40+)       | DAL @ GSW | draftkings |  24    | +10.1% | 0.1%          | won      |             23   |                           2.53 |
| 2026-12-22  | Jared McCain PTS over 29.5 (30+)            | DET @ OKC | draftkings |  18.8  | +9.6%  | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-22  | Anthony Davis PTS over 39.5 (40+)           | TOR @ WAS | draftkings |  22    | +9.3%  | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-22  | Shai Gilgeous-Alexander PR over 59.5 (60+)  | DET @ OKC | draftkings |  25    | +8.8%  | 0.1%          | lost     |             -1   |                          -0.09 |
| 2026-12-22  | Daniel Gafford PRA over 29.5 (30+)          | DAL @ GSW | draftkings |   8.5  | +8.7%  | 0.3%          | won      |              7.5 |                           2.17 |
| 2026-12-22  | Anthony Davis PA over 34.5 (35+)            | TOR @ WAS | draftkings |   6.99 | +8.6%  | 0.4%          | lost     |             -1   |                          -0.36 |
| 2026-12-22  | RJ Barrett PA over 44.5 (45+)               | TOR @ WAS | draftkings |  16.4  | +7.9%  | 0.1%          | lost     |             -1   |                          -0.13 |
| 2026-12-22  | Daniel Gafford PRA over 34.5 (35+)          | DAL @ GSW | draftkings |  19    | +7.5%  | 0.1%          | lost     |             -1   |                          -0.1  |
| 2026-12-22  | Anthony Davis BLK over 3.5 (4+)             | TOR @ WAS | draftkings |   9.3  | +7.0%  | 0.2%          | lost     |             -1   |                          -0.21 |
| 2026-12-22  | Trae Young PRA over 39.5 (40+)              | TOR @ WAS | draftkings |  10.3  | +7.0%  | 0.2%          | lost     |             -1   |                          -0.19 |
| 2026-12-22  | Trae Young PA over 39.5 (40+)               | TOR @ WAS | draftkings |  16.2  | +6.9%  | 0.1%          | lost     |             -1   |                          -0.11 |
| 2026-12-22  | Anthony Davis PRA over 49.5 (50+)           | TOR @ WAS | draftkings |   8.1  | +6.7%  | 0.2%          | lost     |             -1   |                          -0.24 |
| 2026-12-22  | Jared McCain PTS over 24.5 (25+)            | DET @ OKC | draftkings |   7.7  | +6.6%  | 0.2%          | lost     |             -1   |                          -0.25 |
| 2026-12-21  | Ja Morant PRA over 44.5 (45+)               | POR @ BKN | draftkings |  19    | +36.6% | 0.5%          | lost     |             -1   |                          -0.51 |
| 2026-12-21  | Ja Morant PA over 39.5 (40+)                | POR @ BKN | draftkings |  16.8  | +36.0% | 0.6%          | lost     |             -1   |                          -0.57 |

</details>

## Check news first (EV ≥ 5%, odds ≤ 4)

TODAY.md's "check news first" table: bets that clear the bar but where the model and market disagree by more than 15 points, so something may be missing. Final pre-tip list at the price shown then. Kept apart from best bets; if this stays unprofitable, the flag is doing its job.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |     44 |    22 |             3.63 |            8.2 |                  59.8 |                                  8.6  |                   14.4 |
| Last 30 days |    186 |    87 |            19.82 |           10.7 |                 240.9 |                                 35.97 |                   14.9 |
| Whole season |    298 |   143 |            31.58 |           10.6 |                 406.6 |                                 58.66 |                   14.4 |

<details><summary>Every check-news bet (298)</summary>

| date (US)   | bet                                   | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:--------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-26  | Brook Lopez PRA over 19.5 (20+)       | MEM @ LAC | draftkings  |   3.78 | +12.1% | 1.1%          | lost     |            -1    |                          -1.09 |
| 2026-12-26  | Trae Young PA over 29.5 (30+)         | POR @ WAS | draftkings  |   3.31 | +11.1% | 1.2%          | lost     |            -1    |                          -1.2  |
| 2026-12-26  | AJ Dybantsa PRA over 34.5 (35+)       | POR @ WAS | draftkings  |   4    | +7.3%  | 0.6%          | lost     |            -1    |                          -0.61 |
| 2026-12-26  | Brook Lopez PTS over 9.5 (10+)        | MEM @ LAC | sportsbet   |   2.05 | +6.9%  | 1.6%          | won      |             1.05 |                           1.72 |
| 2026-12-26  | Alex Sarr PRA over 18.5 (19+)         | POR @ WAS | draftkings  |   1.96 | +6.8%  | 1.8%          | won      |             0.96 |                           1.69 |
| 2026-12-26  | Alex Sarr PA over 12.5 (13+)          | POR @ WAS | draftkings  |   1.99 | +6.4%  | 1.6%          | won      |             0.99 |                           1.6  |
| 2026-12-26  | Brook Lopez PTS over 8.5 (9+)         | MEM @ LAC | pointsbetau |   1.87 | +5.9%  | 1.7%          | won      |             0.87 |                           1.48 |
| 2026-12-26  | Alex Sarr PTS over 10.5 (11+)         | POR @ WAS | draftkings  |   1.91 | +5.2%  | 1.4%          | won      |             0.91 |                           1.29 |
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
| 2026-12-21  | Harrison Barnes PA over 9.5 (10+)     | MIL @ SAS | draftkings  |   2.51 | +5.9%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-21  | Baba Miller PR over 14.5 (15+)        | DEN @ LAC | draftkings  |   2.71 | +5.8%  | 0.9%          | lost     |            -1    |                          -0.85 |
| 2026-12-20  | Anthony Davis AST over 3.5 (4+)       | WAS @ BKN | draftkings  |   3.65 | +9.5%  | 0.9%          | lost     |            -1    |                          -0.9  |
| 2026-12-20  | Kyle Kuzma PR over 24.5 (25+)         | GSW @ MIL | draftkings  |   3.84 | +9.5%  | 0.8%          | lost     |            -1    |                          -0.83 |
| 2026-12-20  | Kyle Kuzma PTS over 14.5 (15+)        | GSW @ MIL | pointsbetau |   2.05 | +6.4%  | 1.5%          | lost     |            -1    |                          -1.52 |
| 2026-12-20  | Zuby Ejiofor REB over 5.5 (6+)        | OKC @ ATL | draftkings  |   3.31 | +6.2%  | 0.7%          | lost     |            -1    |                          -0.67 |
| 2026-12-20  | AJ Green 3PM under 2.5                | GSW @ MIL | draftkings  |   2.17 | +5.9%  | 1.2%          | won      |             1.17 |                           1.46 |
| 2026-12-20  | Mitchell Robinson PR under 15.5       | DET @ BOS | draftkings  |   1.92 | +5.8%  | 1.6%          | lost     |            -1    |                          -1.58 |
| 2026-12-20  | Trae Young PA over 29.5 (30+)         | WAS @ BKN | draftkings  |   3.32 | +5.5%  | 0.6%          | won      |             2.32 |                           1.39 |
| 2026-12-20  | Isaiah Joe PTS under 14.5             | DET @ BOS | sportsbet   |   1.96 | +5.5%  | 1.4%          | won      |             0.96 |                           1.38 |
| 2026-12-20  | Oso Ighodaro REB over 5.5 (6+)        | PHX @ MEM | draftkings  |   3.15 | +5.0%  | 0.6%          | won      |             2.15 |                           1.27 |
| 2026-12-19  | Santi Aldama REB over 5.5 (6+)        | CHI @ DAL | draftkings  |   2.75 | +8.4%  | 1.2%          | won      |             1.75 |                           2.1  |
| 2026-12-19  | Ryan Kalkbrenner PTS over 4.5 (5+)    | POR @ CHA | draftkings  |   2.08 | +8.4%  | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-19  | Santi Aldama PR over 19.5 (20+)       | CHI @ DAL | draftkings  |   3.35 | +7.2%  | 0.8%          | lost     |            -1    |                          -0.77 |
| 2026-12-19  | Santi Aldama PRA over 19.5 (20+)      | CHI @ DAL | draftkings  |   2.49 | +5.8%  | 1.0%          | lost     |            -1    |                          -0.97 |
| 2026-12-19  | Nikola Jokic PTS under 25.5           | LAL @ DEN | tab         |   1.95 | +5.1%  | 1.3%          | won      |             0.95 |                           1.27 |
| 2026-12-18  | Jusuf Nurkic PTS over 6.5 (7+)        | UTA @ BOS | pointsbetau |   2.1  | +9.9%  | 2.0%          | won      |             1.1  |                           2.2  |
| 2026-12-18  | Sam Hauser PR over 14.5 (15+)         | UTA @ BOS | draftkings  |   3.83 | +9.0%  | 0.8%          | won      |             2.83 |                           2.26 |
| 2026-12-18  | Sam Hauser PTS over 9.5 (10+)         | UTA @ BOS | draftkings  |   3.06 | +6.5%  | 0.8%          | won      |             2.06 |                           1.63 |
| 2026-12-18  | Nikola Vucevic REB under 6.5          | ORL @ BKN | draftkings  |   2.01 | +6.4%  | 1.6%          | lost     |            -1    |                          -1.59 |
| 2026-12-18  | Sam Merrill 3PM under 1.5             | CLE @ DET | draftkings  |   2.42 | +5.8%  | 1.0%          | lost     |            -1    |                          -1.03 |
| 2026-12-18  | Dylan Harper PTS under 18.5           | CHI @ SAS | draftkings  |   1.98 | +5.5%  | 1.4%          | lost     |            -1    |                          -1.39 |
| 2026-12-18  | Sam Hauser PA over 9.5 (10+)          | UTA @ BOS | draftkings  |   2.34 | +5.3%  | 1.0%          | won      |             1.34 |                           1.33 |
| 2026-12-18  | Isaiah Jackson RA over 6.5 (7+)       | LAC @ MIA | draftkings  |   2.07 | +5.2%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-18  | Isaiah Jackson PR over 13.5 (14+)     | LAC @ MIA | draftkings  |   1.76 | +5.2%  | 1.7%          | lost     |            -1    |                          -1.71 |
| 2026-12-18  | Sam Hauser PTS over 6.5 (7+)          | UTA @ BOS | draftkings  |   1.91 | +5.1%  | 1.4%          | won      |             0.91 |                           1.27 |
| 2026-12-18  | Isaiah Jackson PRA over 13.5 (14+)    | LAC @ MIA | draftkings  |   1.97 | +5.1%  | 1.3%          | lost     |            -1    |                          -1.31 |
| 2026-12-18  | Dennis Schroder PA under 15.5         | OKC @ CHA | draftkings  |   1.79 | +5.0%  | 1.6%          | won      |             0.79 |                           1.26 |
| 2026-12-16  | Andrew Nembhard AST over 7.5 (8+)     | GSW @ IND | draftkings  |   3.25 | +17.4% | 1.9%          | lost     |            -1    |                          -1.94 |
| 2026-12-16  | Kevin Huerter PRA over 19.5 (20+)     | PHX @ DET | draftkings  |   3.91 | +13.5% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Mitchell Robinson REB over 9.5 (10+)  | WAS @ BOS | draftkings  |   3.89 | +13.4% | 1.2%          | lost     |            -1    |                          -1.16 |
| 2026-12-16  | Amen Thompson PRA over 29.5 (30+)     | MIL @ HOU | draftkings  |   3.32 | +12.2% | 1.3%          | lost     |            -1    |                          -1.32 |
| 2026-12-16  | Scottie Barnes AST over 7.5 (8+)      | SAS @ TOR | draftkings  |   3.87 | +9.7%  | 0.8%          | lost     |            -1    |                          -0.84 |
| 2026-12-16  | Neemias Queta REB over 9.5 (10+)      | WAS @ BOS | draftkings  |   3.89 | +9.4%  | 0.8%          | won      |             2.89 |                           2.37 |
| 2026-12-16  | RJ Barrett REB over 5.5 (6+)          | SAS @ TOR | draftkings  |   2.61 | +8.1%  | 1.3%          | lost     |            -1    |                          -1.26 |
| 2026-12-16  | Kevin Huerter PR over 14.5 (15+)      | PHX @ DET | draftkings  |   2.84 | +7.7%  | 1.0%          | lost     |            -1    |                          -1.04 |
| 2026-12-16  | RJ Barrett RA over 8.5 (9+)           | SAS @ TOR | draftkings  |   2.11 | +7.1%  | 1.6%          | lost     |            -1    |                          -1.61 |
| 2026-12-16  | Andrew Nembhard RA over 8.5 (9+)      | GSW @ IND | draftkings  |   1.97 | +7.0%  | 1.8%          | lost     |            -1    |                          -1.81 |
| 2026-12-16  | Saddiq Bey PRA over 19.5 (20+)        | NYK @ NOP | draftkings  |   3.8  | +6.9%  | 0.6%          | won      |             2.8  |                           1.74 |
| 2026-12-16  | Kel'el Ware AST over 1.5 (2+)         | MIL @ HOU | draftkings  |   2.5  | +6.3%  | 1.1%          | won      |             1.5  |                           1.58 |
| 2026-12-16  | Saddiq Bey PTS over 8.5 (9+)          | NYK @ NOP | neds        |   1.88 | +6.2%  | 1.8%          | won      |             0.88 |                           1.55 |
| 2026-12-16  | Mitchell Robinson REB over 7.5 (8+)   | WAS @ BOS | draftkings  |   2.25 | +6.1%  | 1.2%          | lost     |            -1    |                          -1.22 |
| 2026-12-16  | Victor Wembanyama AST over 3.5 (4+)   | SAS @ TOR | draftkings  |   3.06 | +5.8%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-16  | Pascal Siakam AST over 3.5 (4+)       | GSW @ IND | draftkings  |   2.46 | +5.7%  | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-16  | Draymond Green PA over 10.5 (11+)     | GSW @ IND | draftkings  |   2.02 | +5.5%  | 1.3%          | lost     |            -1    |                          -1.34 |
| 2026-12-16  | Draymond Green AST over 5.5 (6+)      | GSW @ IND | draftkings  |   2.48 | +5.4%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-16  | Amen Thompson AST over 3.5 (4+)       | MIL @ HOU | draftkings  |   2.4  | +5.3%  | 0.9%          | won      |             1.4  |                           1.32 |
| 2026-12-16  | Saddiq Bey PA over 14.5 (15+)         | NYK @ NOP | draftkings  |   3.27 | +5.2%  | 0.6%          | won      |             2.27 |                           1.32 |
| 2026-12-16  | Draymond Green PRA over 14.5 (15+)    | GSW @ IND | draftkings  |   1.83 | +5.1%  | 1.6%          | lost     |            -1    |                          -1.55 |
| 2026-12-15  | Sam Merrill 3PM under 1.5             | SAS @ CLE | draftkings  |   2.24 | +5.9%  | 1.2%          | lost     |            -1    |                          -1.19 |
| 2026-12-14  | Jaren Jackson Jr. PR over 19.5 (20+)  | MIN @ UTA | draftkings  |   3.99 | +9.3%  | 0.8%          | lost     |            -1    |                          -0.78 |
| 2026-12-14  | Jaren Jackson Jr. PRA over 19.5 (20+) | MIN @ UTA | draftkings  |   3.17 | +7.9%  | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-14  | HOU to win                            | NYK @ HOU | draftkings  |   1.87 | +7.9%  | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-14  | Anthony Davis AST over 3.5 (4+)       | WAS @ BOS | draftkings  |   3.92 | +7.5%  | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-14  | Jaren Jackson Jr. PTS over 14.5 (15+) | MIN @ UTA | draftkings  |   3.61 | +7.3%  | 0.7%          | lost     |            -1    |                          -0.7  |
| 2026-12-14  | Santi Aldama PTS under 9.5            | MIL @ DAL | pointsbetau |   2.05 | +6.5%  | 1.5%          | won      |             1.05 |                           1.62 |
| 2026-12-14  | Draymond Green AST under 5.5          | GSW @ MEM | draftkings  |   2.15 | +6.5%  | 1.4%          | lost     |            -1    |                          -1.4  |
| 2026-12-14  | Jaren Jackson Jr. PA over 14.5 (15+)  | MIN @ UTA | draftkings  |   2.82 | +5.9%  | 0.8%          | won      |             1.82 |                           1.47 |
| 2026-12-14  | Kevin Durant AST over 5.5 (6+)        | NYK @ HOU | draftkings  |   2.62 | +5.3%  | 0.8%          | lost     |            -1    |                          -0.81 |
| 2026-12-13  | Alex Caruso PTS over 9.5 (10+)        | TOR @ OKC | draftkings  |   2.46 | +12.5% | 2.0%          | won      |             1.46 |                           2.92 |
| 2026-12-13  | Alex Caruso PTS over 8.5 (9+)         | TOR @ OKC | pointsbetau |   2.05 | +6.2%  | 1.5%          | won      |             1.05 |                           1.55 |
| 2026-12-13  | Kevin Huerter PTS over 9.5 (10+)      | DET @ IND | pointsbetau |   1.87 | +5.6%  | 1.6%          | won      |             0.87 |                           1.4  |
| 2026-12-13  | Kenrich Williams PTS over 7.5 (8+)    | TOR @ OKC | pointsbetau |   1.87 | +5.5%  | 1.6%          | lost     |            -1    |                          -1.58 |
| 2026-12-12  | Jamal Murray STL over 1.5 (2+)        | DEN @ UTA | draftkings  |   2.7  | +25.1% | 2.0%          | won      |             1.7  |                           3.4  |

</details>

## Not on Sportsbet (EV ≥ 5%, odds ≤ 4)

TODAY.md's "not on Sportsbet" table: bets that meet the best-bets rules (EV ≥ 5%, odds ≤ 4, no news flag), but in a market Sportsbet doesn't list (bookie_markets.json), so only other books have them. Final pre-tip list at the price shown then.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |      8 |     2 |            -2.13 |          -26.6 |                   9.2 |                                 -2.98 |                  -32.6 |
| Last 30 days |     21 |     8 |             0.82 |            3.9 |                  23.1 |                                 -1.97 |                   -8.5 |
| Whole season |     37 |    15 |            -1.09 |           -2.9 |                  45.7 |                                 -3.39 |                   -7.4 |

<details><summary>Every not-on-Sportsbet bet (37)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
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
| Last 7 days  |     57 |    23 |             2    |            3.5 |                  48.2 |                                 -9.32 |                  -19.3 |         1.3 |             50.9 |                          29 |                         1.3 |                  37.9 |
| Last 30 days |    175 |    72 |             7.06 |            4   |                 141.7 |                                -12.28 |                   -8.7 |         0.4 |             45.7 |                          75 |                         3.7 |                  49.3 |
| Whole season |    314 |   127 |             3.25 |            1   |                 251.1 |                                -14.5  |                   -5.8 |         2   |             51.6 |                         134 |                         4.9 |                  51.5 |

<details><summary>Every bet that showed at any time (odds = first price shown) (314)</summary>

| date (US)   | bet                                       | game      | book        |   odds | EV     | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:------------------------------------------|:----------|:------------|-------:|:-------|:--------------|:---------|-----------------:|-------------------------------:|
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
| 2026-12-20  | Onyeka Okongwu REB over 9.5 (10+)         | OKC @ ATL | draftkings  |   3.56 | +4.6%  | 0.5%          | won      |             2.56 |                           1.18 |
| 2026-12-20  | Kingston Flemings PTS under 12.5          | OKC @ ATL | pointsbetau |   2.05 | +4.2%  | 1.0%          | lost     |            -1    |                          -1    |
| 2026-12-20  | Isaiah Joe PTS under 14.5                 | DET @ BOS | draftkings  |   1.98 | +2.7%  | 0.7%          | won      |             0.98 |                           0.73 |
| 2026-12-20  | Kyle Kuzma AST over 3.5 (4+)              | GSW @ MIL | draftkings  |   3.9  | -2.2%  | 0.0%          | won      |             2.9  |                           0    |
| 2026-12-20  | BKN to win                                | WAS @ BKN | draftkings  |   1.83 | -2.7%  | 0.0%          | won      |             0.83 |                           0    |
| 2026-12-20  | TOR to win                                | HOU @ TOR | draftkings  |   3.62 | -4.9%  | 0.0%          | won      |             2.62 |                           0    |
| 2026-12-20  | Ryan Rollins STL over 1.5 (2+)            | GSW @ MIL | draftkings  |   2.5  | -5.6%  | 0.0%          | won      |             1.5  |                           0    |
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

</details>

CLV vs Aussie close uses the Australian books' own closing prices (Sportsbet, TAB, PointsBet and others, margin removed, averaged) for the same bet, where they priced it. That's the market you bet into, so it's the more relevant test; Aussie books often only list points props, so coverage is partial.

CLV (closing-line value) compares the price taken with the final no-vig market price before tip. Positive CLV over a few hundred bets is the earliest reliable sign of a real edge; ROI swings for months.

## Best player props per game (main lines)

The "Best player props" box in each game's section of TODAY.md: every main-line prop with positive EV, no news flag and offered at Sportsbet, as listed on the last update before tip, graded at the price shown then. These include edges under 5%, so expect a thinner margin than best bets.

| period       |   bets |   won |   profit (units) |   ROI % (flat) |   staked (% bankroll) |   profit at sheet stakes (% bankroll) |   ROI % (sheet stakes) |
|:-------------|-------:|------:|-----------------:|---------------:|----------------------:|--------------------------------------:|-----------------------:|
| Last 7 days  |    242 |   116 |           -12.16 |           -5   |                 116.1 |                                 -6.1  |                   -5.3 |
| Last 30 days |    862 |   442 |            12.29 |            1.4 |                 359.4 |                                  7.57 |                    2.1 |
| Whole season |   1491 |   744 |           -16.23 |           -1.1 |                 609.6 |                                  1.98 |                    0.3 |

<details><summary>Every graded game prop (1491)</summary>

| date (US)   | bet                                    | game      | book         |   odds | EV    | sheet stake   | result   |   units (1 flat) |   profit at stake (% bankroll) |
|:------------|:---------------------------------------|:----------|:-------------|-------:|:------|:--------------|:---------|-----------------:|-------------------------------:|
| 2026-12-26  | Will Riley PTS over 9.5 (10+)          | POR @ WAS | tab          |   1.9  | +9.8% | 2.0%          | won      |             0.9  |                           1.8  |
| 2026-12-26  | Grant Williams PTS over 8.5 (9+)       | CHA @ ATL | draftkings   |   2.06 | +8.5% | 2.0%          | lost     |            -1    |                          -2    |
| 2026-12-26  | Ace Bailey PTS over 14.5 (15+)         | IND @ UTA | draftkings   |   2.21 | +8.1% | 1.7%          | lost     |            -1    |                          -1.68 |
| 2026-12-26  | Keaton Wagler PTS under 15.5           | MEM @ LAC | tab          |   1.95 | +7.9% | 2.0%          | won      |             0.95 |                           1.9  |
| 2026-12-26  | Cameron Boozer PTS under 12.5          | MEM @ LAC | unibet       |   2    | +4.6% | 1.2%          | won      |             1    |                           1.16 |
| 2026-12-26  | Collin Gillespie PTS over 9.5 (10+)    | PHX @ DAL | pointsbetau  |   2.05 | +4.0% | 1.0%          | won      |             1.05 |                           1.01 |
| 2026-12-26  | Ryan Kalkbrenner PTS under 8.5         | CHA @ ATL | tab          |   1.95 | +3.8% | 1.0%          | won      |             0.95 |                           0.94 |
| 2026-12-26  | Mikel Brown Jr. PTS under 17.5         | NOP @ BKN | sportsbet    |   2    | +3.6% | 0.9%          | lost     |            -1    |                          -0.91 |
| 2026-12-26  | Norman Powell PTS under 20.5           | DET @ CHI | pointsbetau  |   2    | +3.6% | 0.9%          | lost     |            -1    |                          -0.89 |
| 2026-12-26  | Donovan Clingan PTS over 10.5 (11+)    | POR @ WAS | pointsbetau  |   2.05 | +3.4% | 0.8%          | won      |             1.05 |                           0.84 |
| 2026-12-26  | Alex Sarr PTS over 12.5 (13+)          | POR @ WAS | sportsbet    |   1.9  | +3.1% | 0.9%          | won      |             0.9  |                           0.79 |
| 2026-12-26  | Daniel Gafford PTS over 12.5 (13+)     | PHX @ DAL | draftkings   |   2.03 | +2.6% | 0.6%          | lost     |            -1    |                          -0.64 |
| 2026-12-26  | Ausar Thompson PTS under 12.5          | DET @ CHI | tab          |   1.95 | +2.6% | 0.7%          | won      |             0.95 |                           0.66 |
| 2026-12-26  | Onyeka Okongwu PTS over 15.5 (16+)     | CHA @ ATL | sportsbet    |   2.08 | +2.3% | 0.5%          | won      |             1.08 |                           0.57 |
| 2026-12-26  | Cam Spencer PTS under 16.5             | MEM @ LAC | draftkings   |   1.89 | +2.1% | 0.6%          | lost     |            -1    |                          -0.6  |
| 2026-12-26  | Scoot Henderson PTS over 12.5 (13+)    | POR @ WAS | pointsbetau  |   2    | +2.1% | 0.5%          | lost     |            -1    |                          -0.52 |
| 2026-12-26  | Trae Young PTS over 17.5 (18+)         | POR @ WAS | neds         |   1.9  | +2.0% | 0.6%          | lost     |            -1    |                          -0.56 |
| 2026-12-26  | Immanuel Quickley PTS under 18.5       | TOR @ ORL | pointsbetau  |   2    | +2.0% | 0.5%          | won      |             1    |                           0.49 |
| 2026-12-26  | Andrew Nembhard PTS over 14.5 (15+)    | IND @ UTA | draftkings   |   2.06 | +1.9% | 0.5%          | lost     |            -1    |                          -0.46 |
| 2026-12-26  | Daniss Jenkins PTS under 15.5          | DET @ CHI | tab          |   1.95 | +1.9% | 0.5%          | won      |             0.95 |                           0.47 |
| 2026-12-26  | Julius Randle PTS under 22.5           | NOP @ BKN | tab          |   1.87 | +1.7% | 0.5%          | lost     |            -1    |                          -0.5  |
| 2026-12-26  | Zach Edey PTS under 9.5                | MEM @ LAC | pointsbetau  |   2.05 | +1.5% | 0.4%          | won      |             1.05 |                           0.38 |
| 2026-12-26  | Khaman Maluach PTS under 8.5           | PHX @ DAL | tab          |   1.85 | +1.5% | 0.4%          | lost     |            -1    |                          -0.44 |
| 2026-12-26  | Baba Miller PTS over 8.5 (9+)          | MEM @ LAC | betright     |   1.85 | +1.3% | 0.4%          | won      |             0.85 |                           0.33 |
| 2026-12-26  | Keaton Wagler PTS under 14.5           | MEM @ LAC | pointsbetau  |   2    | +1.3% | 0.3%          | won      |             1    |                           0.33 |
| 2026-12-26  | Ivica Zubac PTS under 13.5             | IND @ UTA | tab          |   1.9  | +1.3% | 0.4%          | lost     |            -1    |                          -0.35 |
| 2026-12-26  | Jeremiah Fears PTS under 14.5          | NOP @ BKN | draftkings   |   1.94 | +1.2% | 0.3%          | lost     |            -1    |                          -0.33 |
| 2026-12-26  | Derik Queen PTS under 9.5              | NOP @ BKN | pointsbetau  |   2    | +1.2% | 0.3%          | won      |             1    |                           0.29 |
| 2026-12-26  | RJ Barrett PTS over 19.5 (20+)         | TOR @ ORL | draftkings   |   1.97 | +1.1% | 0.3%          | won      |             0.97 |                           0.26 |
| 2026-12-26  | Josh Giddey PTS under 10.5             | DET @ CHI | sportsbet    |   2.02 | +1.1% | 0.3%          | lost     |            -1    |                          -0.26 |
| 2026-12-26  | Morez Johnson Jr. PTS under 11.5       | PHX @ DAL | pointsbetau  |   1.95 | +1.0% | 0.3%          | won      |             0.95 |                           0.26 |
| 2026-12-26  | Dejounte Murray PTS under 14.5         | PHX @ DAL | neds         |   1.88 | +0.9% | 0.3%          | won      |             0.88 |                           0.24 |
| 2026-12-26  | Ivica Zubac PTS under 12.5             | IND @ UTA | sportsbet    |   1.96 | +0.9% | 0.2%          | lost     |            -1    |                          -0.24 |
| 2026-12-26  | Dyson Daniels PTS over 9.5 (10+)       | CHA @ ATL | pointsbetau  |   2    | +0.8% | 0.2%          | won      |             1    |                           0.2  |
| 2026-12-26  | Kingston Flemings PTS under 11.5       | CHA @ ATL | betright     |   2    | +0.8% | 0.2%          | lost     |            -1    |                          -0.2  |
| 2026-12-26  | Anthony Black PTS over 12.5 (13+)      | TOR @ ORL | unibet       |   1.93 | +0.8% | 0.2%          | won      |             0.93 |                           0.2  |
| 2026-12-26  | Jakob Poeltl PTS under 10.5            | TOR @ ORL | tab          |   1.95 | +0.8% | 0.2%          | won      |             0.95 |                           0.19 |
| 2026-12-26  | Wendell Carter Jr. PTS over 11.5 (12+) | TOR @ ORL | pointsbetau  |   2.05 | +0.7% | 0.2%          | lost     |            -1    |                          -0.18 |
| 2026-12-26  | Jrue Holiday RA over 8.5 (9+)          | POR @ WAS | draftkings   |   2.1  | +0.7% | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-26  | Jaxson Hayes PTS under 8.5             | IND @ UTA | draftkings   |   1.96 | +0.6% | 0.1%          | lost     |            -1    |                          -0.15 |
| 2026-12-26  | Caleb Martin PTS over 9.5 (10+)        | PHX @ DAL | draftkings   |   2.35 | +0.5% | 0.1%          | won      |             1.35 |                           0.14 |
| 2026-12-26  | Desmond Bane PTS over 20.5 (21+)       | TOR @ ORL | pointsbetau  |   2.05 | +0.5% | 0.1%          | won      |             1.05 |                           0.14 |
| 2026-12-26  | Onyeka Okongwu PTS over 14.5 (15+)     | CHA @ ATL | pointsbetau  |   1.9  | +0.5% | 0.1%          | won      |             0.9  |                           0.13 |
| 2026-12-26  | Ace Bailey PTS over 13.5 (14+)         | IND @ UTA | draftkings   |   1.96 | +0.3% | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-26  | Jamal Shead PTS over 8.5 (9+)          | TOR @ ORL | draftkings   |   1.97 | +0.1% | 0.0%          | lost     |            -1    |                          -0.03 |
| 2026-12-26  | Josh Giddey PTS under 11.5             | DET @ CHI | tab          |   1.85 | +0.1% | 0.0%          | won      |             0.85 |                           0.03 |
| 2026-12-26  | Cedric Coward PTS under 19.5           | MEM @ LAC | draftkings   |   1.95 | +0.1% | 0.0%          | won      |             0.95 |                           0.03 |
| 2026-12-26  | Tristan da Silva PTS over 13.5 (14+)   | TOR @ ORL | sportsbet    |   2.02 | +0.0% | 0.0%          | won      |             1.02 |                           0.01 |
| 2026-12-26  | Jrue Holiday AST over 4.5 (5+)         | POR @ WAS | draftkings   |   2.04 | +0.0% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-26  | Cooper Flagg PTS under 30.5            | PHX @ DAL | betright     |   1.94 | +0.0% | 0.0%          | lost     |            -1    |                          -0    |
| 2026-12-25  | Julian Strawther PTS under 10.5        | DEN @ GSW | tab          |   1.95 | +5.4% | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-25  | Josh Hart PTS over 8.5 (9+)            | SAS @ NYK | pointsbetau  |   2    | +5.0% | 1.2%          | won      |             1    |                           1.25 |
| 2026-12-25  | Anfernee Simons PTS over 6.5 (7+)      | PHI @ LAL | draftkings   |   2.01 | +4.1% | 1.0%          | won      |             1.01 |                           1.02 |
| 2026-12-25  | Klay Thompson PTS under 13.5           | MIA @ BOS | tab          |   1.95 | +3.1% | 0.8%          | won      |             0.95 |                           0.77 |
| 2026-12-25  | Stephen Curry PTS under 26.5           | DEN @ GSW | pointsbetau  |   2    | +2.5% | 0.6%          | won      |             1    |                           0.63 |
| 2026-12-25  | Ryan Conwell PTS under 7.5             | MIA @ BOS | tab          |   1.87 | +2.3% | 0.7%          | won      |             0.87 |                           0.57 |
| 2026-12-25  | Dylan Harper PTS under 17.5            | SAS @ NYK | draftkings   |   1.98 | +2.2% | 0.6%          | won      |             0.98 |                           0.55 |
| 2026-12-25  | Davion Mitchell PTS under 12.5         | MIA @ BOS | tab          |   2    | +2.1% | 0.5%          | won      |             1    |                           0.52 |
| 2026-12-25  | Yaxel Lendeborg PTS under 19.5         | DEN @ GSW | unibet       |   1.88 | +1.9% | 0.5%          | won      |             0.88 |                           0.48 |
| 2026-12-25  | Neemias Queta PTS under 10.5           | MIA @ BOS | tab          |   1.95 | +1.8% | 0.5%          | lost     |            -1    |                          -0.47 |
| 2026-12-25  | Dylan Harper PTS under 18.5            | SAS @ NYK | betright     |   1.85 | +1.5% | 0.4%          | won      |             0.85 |                           0.38 |
| 2026-12-25  | Nikola Jokic PTS under 24.5            | DEN @ GSW | tab          |   1.95 | +1.3% | 0.4%          | won      |             0.95 |                           0.33 |
| 2026-12-25  | Walker Kessler PTS under 12.5          | PHI @ LAL | sportsbet    |   1.96 | +1.3% | 0.3%          | won      |             0.96 |                           0.32 |
| 2026-12-25  | Victor Wembanyama PTS under 29.5       | SAS @ NYK | draftkings   |   1.93 | +1.2% | 0.3%          | lost     |            -1    |                          -0.32 |
| 2026-12-25  | Rudy Gobert AST over 2.5 (3+)          | OKC @ MIN | draftkings   |   2.5  | +1.1% | 0.2%          | won      |             1.5  |                           0.29 |
| 2026-12-25  | Austin Reaves PTS under 28.5           | PHI @ LAL | betright     |   2    | +1.0% | 0.2%          | won      |             1    |                           0.24 |
| 2026-12-25  | Jalen Brunson PTS under 25.5           | SAS @ NYK | betright     |   1.95 | +1.0% | 0.2%          | lost     |            -1    |                          -0.25 |
| 2026-12-25  | Giannis Antetokounmpo PTS under 25.5   | MIA @ BOS | pointsbetau  |   2    | +0.9% | 0.2%          | won      |             1    |                           0.23 |
| 2026-12-25  | Donte DiVincenzo PTS over 8.5 (9+)     | OKC @ MIN | pointsbetau  |   2.05 | +0.9% | 0.2%          | won      |             1.05 |                           0.21 |
| 2026-12-25  | Baylor Scheierman PTS over 6.5 (7+)    | MIA @ BOS | draftkings   |   2    | +0.8% | 0.2%          | won      |             1    |                           0.19 |
| 2026-12-25  | Kenrich Williams PTS over 8.5 (9+)     | OKC @ MIN | pointsbetau  |   1.8  | +0.8% | 0.2%          | lost     |            -1    |                          -0.23 |
| 2026-12-25  | Bennett Stirtz PTS over 8.5 (9+)       | OKC @ MIN | draftkings   |   2.04 | +0.7% | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-25  | Gui Santos PTS under 9.5               | DEN @ GSW | tab          |   1.9  | +0.6% | 0.2%          | lost     |            -1    |                          -0.16 |
| 2026-12-25  | Collin Sexton PTS under 13.5           | PHI @ LAL | neds         |   1.87 | +0.3% | 0.1%          | lost     |            -1    |                          -0.09 |
| 2026-12-25  | Dylan Harper RA under 9.5              | SAS @ NYK | draftkings   |   2.08 | +0.2% | 0.1%          | lost     |            -1    |                          -0.06 |
| 2026-12-25  | Quentin Grimes RA under 7.5            | PHI @ LAL | draftkings   |   2.07 | +0.2% | 0.1%          | won      |             1.07 |                           0.05 |
| 2026-12-25  | Pelle Larsson PTS under 9.5            | MIA @ BOS | pointsbetau  |   2.05 | +0.1% | 0.0%          | won      |             1.05 |                           0.02 |
| 2026-12-23  | Will Riley PTS over 9.5 (10+)          | CLE @ WAS | draftkings   |   2.09 | +5.5% | 1.2%          | lost     |            -1    |                          -1.25 |
| 2026-12-23  | Anthony Black PTS over 11.5 (12+)      | CHA @ ORL | unibet       |   1.91 | +5.4% | 1.5%          | won      |             0.91 |                           1.36 |
| 2026-12-23  | Saddiq Bey PTS over 14.5 (15+)         | OKC @ NOP | draftkings   |   2.34 | +5.4% | 1.0%          | won      |             1.34 |                           1.35 |
| 2026-12-23  | Dominick Barlow PTS under 7.5          | HOU @ PHI | tab          |   1.95 | +5.3% | 1.4%          | won      |             0.95 |                           1.32 |
| 2026-12-23  | Will Riley PTS over 7.5 (8+)           | CLE @ WAS | unibet       |   1.83 | +4.7% | 1.4%          | lost     |            -1    |                          -1.43 |
| 2026-12-23  | Jerami Grant PTS under 10.5            | TOR @ MEM | tab          |   2    | +4.3% | 1.1%          | lost     |            -1    |                          -1.07 |
| 2026-12-23  | Morez Johnson Jr. PTS under 11.5       | DAL @ SAC | draftkings   |   2.01 | +4.3% | 1.1%          | lost     |            -1    |                          -1.06 |
| 2026-12-23  | Nic Claxton PTS under 9.5              | CHI @ MIA | tab          |   2    | +4.0% | 1.0%          | won      |             1    |                           1.01 |
| 2026-12-23  | Luka Doncic PTS under 34.5             | DEN @ LAL | tab          |   1.95 | +4.0% | 1.1%          | won      |             0.95 |                           1.01 |
| 2026-12-23  | Evan Mobley PTS over 16.5 (17+)        | CLE @ WAS | tab          |   2    | +3.9% | 1.0%          | lost     |            -1    |                          -0.97 |
| 2026-12-23  | Dylan Harper PTS under 18.5            | SAS @ BKN | betright     |   1.96 | +3.8% | 1.0%          | lost     |            -1    |                          -0.98 |
| 2026-12-23  | Collin Sexton PTS over 7.5 (8+)        | DEN @ LAL | tab          |   1.87 | +3.5% | 1.0%          | won      |             0.87 |                           0.86 |
| 2026-12-23  | Trey Murphy III PTS under 15.5         | SAS @ BKN | tab          |   1.9  | +3.3% | 0.9%          | won      |             0.9  |                           0.83 |
| 2026-12-23  | Ja'Kobe Walter PTS over 11.5 (12+)     | TOR @ MEM | pointsbetau  |   2.05 | +3.3% | 0.8%          | lost     |            -1    |                          -0.78 |
| 2026-12-23  | Julius Randle PTS under 18.5           | SAS @ BKN | sportsbet    |   2.02 | +3.1% | 0.8%          | lost     |            -1    |                          -0.75 |
| 2026-12-23  | Christian Braun PTS under 10.5         | DEN @ LAL | pointsbetau  |   2    | +2.9% | 0.7%          | won      |             1    |                           0.72 |
| 2026-12-23  | Daniel Gafford PTS over 11.5 (12+)     | DAL @ SAC | sportsbet    |   1.9  | +2.7% | 0.8%          | won      |             0.9  |                           0.68 |
| 2026-12-23  | Alex Sarr PTS under 12.5               | CLE @ WAS | tab          |   1.95 | +2.7% | 0.7%          | won      |             0.95 |                           0.67 |
| 2026-12-23  | Kobe Sanders PTS under 8.5             | GSW @ LAC | tab          |   1.95 | +2.5% | 0.7%          | lost     |            -1    |                          -0.65 |
| 2026-12-23  | Rui Hachimura PTS under 12.5           | DEN @ LAL | pointsbetau  |   2    | +2.4% | 0.6%          | won      |             1    |                           0.59 |
| 2026-12-23  | Isaiah Stewart PTS under 9.5           | TOR @ MEM | betright     |   1.96 | +2.2% | 0.6%          | won      |             0.96 |                           0.55 |
| 2026-12-23  | Onyeka Okongwu PTS over 14.5 (15+)     | DET @ ATL | sportsbet    |   1.96 | +2.1% | 0.5%          | won      |             0.96 |                           0.52 |
| 2026-12-23  | Julius Randle PTS under 19.5           | SAS @ BKN | ladbrokes_au |   1.85 | +1.9% | 0.6%          | won      |             0.85 |                           0.48 |

</details>

## Day by day (last 30)

Sanity flags are the automatic checks on the day's last projections (see TODAY.md): a rising count means something in the inputs is going wrong.

| date       |   games |   players | minutes miss (model / last-10)   | points miss (model / last-10)   |   points lean | sanity flags         |
|:-----------|--------:|----------:|:---------------------------------|:--------------------------------|--------------:|:---------------------|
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
| 2026-11-29 |      10 |       175 | 3.74 / 4.22                      | 4.59 / 4.75                     |          0.4  | 0 (none)             |
| 2026-11-28 |       5 |        88 | 7.97 / 8.03                      | 6.39 / 6.24                     |          2.19 | 1 (player minutes 1) |
| 2026-11-27 |      11 |       199 | 4.37 / 5.01                      | 4.05 / 4.38                     |          1.27 | 0 (none)             |
| 2026-11-25 |       9 |       161 | 3.87 / 4.64                      | 4.42 / 4.55                     |          0.41 | 0 (none)             |
| 2026-11-24 |       3 |        57 | 4.01 / 4.26                      | 4.89 / 5.01                     |          0.43 | 0 (none)             |
