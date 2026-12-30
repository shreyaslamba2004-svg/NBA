# NBA model · Tue 29 Dec 2026 (US date)

Updated **Wed 30 Dec, 01:28 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Egor Demin PTS under 9.5 | BKN @ POR | tab | 2.00 | 1.90 | 1.71 | 58.4% | 50.7% | 52.7% | +5.3% | +16.8% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PR over 34.5 (35+) | BKN @ POR | draftkings | 18.40 | 15.08 | 8.97 | 11.2% | 5.1% | 6.6% | +22.0% | +105.1% | 0.3% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAL | draftkings | 17.20 | 14.68 | 9.23 | 10.8% | 5.4% | 6.8% | +17.2% | +86.3% | 0.3% |
| Kevin Durant AST over 7.5 (8+) | HOU @ LAL | draftkings | 20.20 | 17.24 | 10.87 | 9.2% | 4.6% | 5.8% | +17.1% | +85.8% | 0.2% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAL | draftkings | 15.40 | 13.35 | 8.61 | 11.6% | 6.1% | 7.5% | +15.3% | +78.9% | 0.3% |
| Deni Avdija AST over 9.5 (10+) | BKN @ POR | draftkings | 11.20 | 9.72 | 6.27 | 16.0% | 8.3% | 10.3% | +15.3% | +78.7% | 0.4% |
| Domantas Sabonis AST over 7.5 (8+) | PHI @ SAC | draftkings | 13.00 | 11.67 | 7.94 | 12.6% | 7.2% | 8.6% | +11.4% | +63.7% | 0.2% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAL | draftkings | 5.83 | 5.24 | 3.57 | 28.0% | 16.0% | 19.1% | +11.3% | +63.3% | 0.6% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ LAL | draftkings | 27.00 | 24.51 | 17.04 | 5.9% | 3.5% | 4.1% | +10.1% | +58.4% | 0.1% |
| Day'Ron Sharpe STL over 3.5 (4+) | BKN @ POR | draftkings | 16.60 | 15.15 | 10.61 | 9.4% | 5.6% | 6.6% | +9.6% | +56.4% | 0.1% |
| Deni Avdija AST over 11.5 (12+) | BKN @ POR | draftkings | 27.00 | 24.69 | 17.40 | 5.8% | 3.5% | 4.0% | +9.2% | +55.2% | 0.1% |
| Kevin Durant PTS over 39.5 (40+) | HOU @ LAL | draftkings | 31.00 | 28.41 | 19.99 | 5.0% | 3.0% | 3.5% | +9.2% | +55.1% | 0.1% |
| Darius Acuff Jr. AST over 11.5 (12+) | PHI @ SAC | draftkings | 10.20 | 9.35 | 6.59 | 15.2% | 9.2% | 10.7% | +9.2% | +54.8% | 0.2% |
| Deni Avdija AST over 7.5 (8+) | BKN @ POR | draftkings | 4.38 | 4.03 | 2.86 | 34.9% | 21.3% | 24.8% | +8.7% | +52.9% | 0.6% |
| Day'Ron Sharpe STL over 2.5 (3+) | BKN @ POR | draftkings | 6.90 | 6.36 | 4.53 | 22.1% | 13.5% | 15.7% | +8.5% | +52.2% | 0.4% |
| Precious Achiuwa AST over 3.5 (4+) | PHI @ SAC | draftkings | 13.40 | 12.44 | 8.98 | 11.1% | 7.0% | 8.0% | +7.7% | +49.2% | 0.2% |
| Domantas Sabonis PA over 29.5 (30+) | PHI @ SAC | draftkings | 13.60 | 12.69 | 9.25 | 10.8% | 6.9% | 7.9% | +7.2% | +47.0% | 0.1% |
| Tyrese Maxey AST over 9.5 (10+) | PHI @ SAC | draftkings | 13.60 | 12.71 | 9.29 | 10.8% | 6.9% | 7.9% | +7.0% | +46.4% | 0.1% |
| Alperen Sengun AST over 11.5 (12+) | HOU @ LAL | draftkings | 17.20 | 16.08 | 11.75 | 8.5% | 5.4% | 6.2% | +7.0% | +46.4% | 0.1% |
| Alperen Sengun PTS over 39.5 (40+) | HOU @ LAL | draftkings | 27.00 | 25.25 | 18.51 | 5.4% | 3.5% | 4.0% | +6.9% | +45.8% | 0.1% |
| Deni Avdija PA over 44.5 (45+) | BKN @ POR | draftkings | 17.00 | 15.95 | 11.74 | 8.5% | 5.5% | 6.3% | +6.6% | +44.9% | 0.1% |
| Scoot Henderson AST over 5.5 (6+) | BKN @ POR | draftkings | 27.00 | 25.38 | 18.74 | 5.3% | 3.5% | 3.9% | +6.4% | +44.1% | 0.1% |
| Domantas Sabonis AST over 5.5 (6+) | PHI @ SAC | draftkings | 4.28 | 4.04 | 3.00 | 33.3% | 21.8% | 24.8% | +6.0% | +42.6% | 0.5% |
| Fred VanVleet AST over 9.5 (10+) | HOU @ LAL | draftkings | 15.00 | 14.18 | 10.59 | 9.4% | 6.2% | 7.0% | +5.8% | +41.7% | 0.1% |
| Alperen Sengun AST over 9.5 (10+) | HOU @ LAL | draftkings | 6.92 | 6.57 | 4.95 | 20.2% | 13.5% | 15.2% | +5.3% | +39.9% | 0.2% |
| Darius Acuff Jr. AST over 13.5 (14+) | PHI @ SAC | draftkings | 23.00 | 21.83 | 16.48 | 6.1% | 4.1% | 4.6% | +5.3% | +39.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 2.5 (3+) | BKN @ POR | draftkings | 3.38 | 3.18 | 2.35 | 42.6% | 27.7% | 31.5% | +6.4% | +43.9% | 0.7% |
| Kevin Durant AST over 4.5 (5+) | HOU @ LAL | draftkings | 3.29 | 3.11 | 2.33 | 42.9% | 28.4% | 32.1% | +5.7% | +41.2% | 0.6% |
| Damian Lillard PTS under 17.5 | BKN @ POR | pointsbetau | 2.00 | 1.90 | 1.60 | 62.6% | 49.1% | 52.6% | +5.1% | +25.3% | 1.3% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Reed Sheppard 3PM under 1.5 | HOU @ LAL | draftkings | 2.31 | Tari Eason | 57.3% | 66.6% | +6.5% |
| Ja Morant PR over 24.5 (25+) | BKN @ POR | draftkings | 3.53 | Branden Carlson | 46.6% | 38.6% | +5.9% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PTS over 8.5 (9+) | BKN @ POR | sportsbet | 1.96 | 1.86 | 1.53 | 65.4% | 49.9% | 53.9% | +5.7% | +28.3% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BKN @ POR | Wed 30 Dec 14:00 | 107.0–114.9 | BKN 29% | 3.48 / 1.40 | POR -7.5 | 221.5 | POR -9.5 covers 46%; o223.5 46% |
| PHI @ SAC | Wed 30 Dec 14:00 | 111.8–110.5 | PHI 54% | 1.86 / 2.17 | SAC +1.5 | 222.5 | SAC +8.5 covers 70%; o227.5 39% |
| HOU @ LAL | Wed 30 Dec 14:30 | 112.7–109.0 | HOU 60% | 1.66 / 2.51 | LAL +3.5 | 221.5 | LAL +2.5 covers 46%; o224.5 44% |

### BKN @ POR
Out: Vit Krejci (POR), Shaedon Sharpe (POR), Chris Youngblood (POR), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Egor Demin PTS under 9.5 | BKN @ POR | tab | 2.00 | 1.90 | 1.71 | 58.4% | 50.7% | 52.7% | +5.3% | +16.8% | 1.3% |
| Donovan Clingan PTS under 10.5 | BKN @ POR | tab | 1.95 | 1.91 | 1.86 | 53.7% | 51.8% | 52.3% | +2.1% | +4.8% | 0.6% |
| Deni Avdija AST over 5.5 (6+) | BKN @ POR | draftkings | 1.98 | 1.96 | 1.61 | 62.0% | 47.3% | 51.1% | +1.1% | +22.8% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.0–114.9 | BKN 29% | 3.48 / 1.40 | POR -7.5 | 221.5 | POR -9.5 covers 46%; o223.5 46% |
| Expected (weighted by chance each plays) | 107.3–114.7 | BKN 30% | 3.33 / 1.43 | POR -7.5 | 221.5 | POR -9.5 covers 44%; o223.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Branden Carlson (POR) | Questionable | 55% | 6.8 | 2.1 | 1.7 | 0.3 | 0.1 | 0.2 | 0.3 | 0.3 | 4.1 | small |
| John Tonje (POR) | Questionable | 55% | 5.8 | 2.9 | 1.4 | 0.6 | 0.2 | 0.2 | 0.1 | 0.4 | 4.9 | small |
| Jayson Kent (POR) | Questionable | 55% | 11.5 | 4.0 | 1.6 | 0.3 | 0.5 | 0.4 | 0.1 | 0.4 | 6.0 | small |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.3<br><sub>38,22,39,39,30</sub> | 20.9<br><sub>15,10,19,33,23</sub> | 20.5 · 21.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>8,5,14,9,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>8,1,5,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>2,1,0,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 3.0 | 31.4 |
| Trey Murphy III | 99% | 31.5<br><sub>33,-,35,35,26</sub> | 15.4<br><sub>22,-,13,27,9</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,-,7,5,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>2,-,1,3,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>5,-,3,4,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.5 | 1.4 | 22.1 |
| Mikel Brown Jr. | 99% | 28.8<br><sub>32,-,36,31,28</sub> | 15.0<br><sub>20,-,12,23,10</sub> | 17.5 · 16.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>8,-,1,6,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>4,-,5,4,5</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.1<br><sub>4,-,2,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 2.3 | 21.6 |
| Day'Ron Sharpe | 99% | 26.1<br><sub>27,-,24,29,28</sub> | 10.2<br><sub>11,-,7,6,11</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>6,-,7,8,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>2,-,2,5,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.3<br><sub>1,-,0,0,1</sub> |  | 1.6 | 1.0 | 1.5 | 22.1 |
| Danny Wolf | 98% | 23.1<br><sub>21,25,22,29,24</sub> | 8.2<br><sub>5,8,7,0,8</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,4,4,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>1,3,0,2,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.5 | 1.1 | 15.3 |
| Egor Demin | 99% | 20.1<br><sub>25,30,21,17,19</sub> | 9.2<br><sub>17,19,11,9,9</sub> | 8.5 · 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>6,2,2,0,2</sub> |  | 2.3<br><sub>4,2,0,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>5,3,3,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 1.5 | 13.6 |
| Noah Clowney | 99% | 16.8<br><sub>9,24,4,9,22</sub> | 5.8<br><sub>0,7,0,0,10</sub> |  | 2.7<br><sub>1,4,3,0,6</sub> |  | 0.9<br><sub>0,4,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 0.6 | 0.5 | 0.7 | 9.4 |
| Tyler Bilodeau | 67% | 15.5<br><sub>-,32,17,23,16</sub> | 5.4<br><sub>-,19,6,9,8</sub> |  | 2.7<br><sub>-,6,3,5,2</sub> |  | 0.8<br><sub>-,4,0,1,0</sub> |  | 0.7<br><sub>-,4,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 8.8 |
| Keon Ellis | 67% | 15.1<br><sub>18,22,-,-,14</sub> | 4.1<br><sub>3,13,-,-,6</sub> |  | 1.6<br><sub>0,2,-,-,3</sub> |  | 0.9<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,1</sub> |  | 0.8 | 0.4 | 0.5 | 6.6 |
| Grant Nelson | 98% | 13.0<br><sub>9,24,13,15,12</sub> | 2.9<br><sub>4,4,3,1,2</sub> |  | 2.7<br><sub>1,2,2,6,1</sub> |  | 2.0<br><sub>1,7,2,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.6 | 7.5 |
| Jordan Poole | 98% | 11.3<br><sub>16,18,9,4,5</sub> | 5.9<br><sub>3,17,5,2,0</sub> |  | 1.1<br><sub>1,3,1,0,0</sub> |  | 1.2<br><sub>1,2,2,0,0</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.2 |
| Moritz Wagner | 98% | 11.1<br><sub>13,17,11,4,8</sub> | 6.0<br><sub>5,9,4,0,3</sub> |  | 2.6<br><sub>6,5,2,1,1</sub> |  | 1.1<br><sub>4,3,2,2,0</sub> |  | 0.5<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 9.7 |
| Joshua Jefferson | 88% | 7.5<br><sub>-,26,8,5,5</sub> | 2.2<br><sub>-,6,3,3,0</sub> |  | 1.7<br><sub>-,9,1,1,2</sub> |  | 0.4<br><sub>-,1,1,0,1</sub> |  | 0.2<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Josh Minott | 38% | 7.3<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>-,-,-,-,7</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 5.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 35.5<br><sub>40,32,44,34,35</sub> | 23.6<br><sub>16,12,27,9,13</sub> | 22.5 · 22.5<br><sub>o 49% · u 51%</sub> | 7.7<br><sub>12,6,12,6,9</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 6.6<br><sub>9,6,9,4,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.6 | 3.6 | 37.9 |
| Toumani Camara | 99% | 35.0<br><sub>39,31,41,35,37</sub> | 14.7<br><sub>23,13,25,16,24</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>3,5,7,7,11</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,1,2,2,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>7,3,6,2,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.5 | 1.4 | 21.9 |
| Ja Morant | 84% | 33.1<br><sub>39,17,-,36,39</sub> | 21.1<br><sub>31,11,-,35,12</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>3,1,-,8,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.8<br><sub>7,5,-,9,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>4,1,-,3,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 3.0 | 31.5 |
| Jrue Holiday | 86% | 30.4<br><sub>34,28,36,29,29</sub> | 13.7<br><sub>9,14,15,13,15</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>9,3,2,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>6,6,5,4,4</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 2.1<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 2.2 | 22.7 |
| Donovan Clingan | 99% | 26.3<br><sub>31,21,31,24,18</sub> | 11.0<br><sub>4,13,9,22,10</sub> | 9.5 · 10.5<br><sub>o 48% · u 52%</sub> | 10.2<br><sub>10,8,6,14,10</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,0,1,1,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.7 | 1.9 | 1.1 | 22.9 |
| Damian Lillard | 38% | 25.9<br><sub>-,-,-,-,-</sub> | 16.9<br><sub>-,-,-,-,-</sub> | 17.5 · 18.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.8 | 23.9 |
| Scoot Henderson | 99% | 25.6<br><sub>29,32,37,25,18</sub> | 11.7<br><sub>18,11,7,9,14</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>3,3,4,3,1</sub> |  | 2.5<br><sub>3,0,4,0,1</sub> |  | 1.6<br><sub>2,3,1,2,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.2 | 1.6 | 16.8 |
| Sidy Cissoko | 99% | 21.1<br><sub>14,24,27,12,22</sub> | 5.5<br><sub>2,1,11,0,2</sub> |  | 2.7<br><sub>2,1,1,2,2</sub> |  | 1.4<br><sub>1,2,2,1,2</sub> |  | 0.7<br><sub>0,0,3,0,0</sub> |  | 0.8 | 0.4 | 0.7 | 9.6 |
| Robert Williams III | 72% | 15.1<br><sub>21,9,19,17,-</sub> | 5.1<br><sub>10,4,3,6,-</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>10,3,8,10,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 0.8<br><sub>2,0,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 1.1 | 0.7 | 12.1 |
| Gary Trent Jr. | 67% | 14.7<br><sub>-,-,-,11,16</sub> | 6.0<br><sub>-,-,-,0,3</sub> |  | 1.1<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.1 | 0.5 | 7.7 |
| Micah Potter | 64% | 9.4<br><sub>-,6,15,-,10</sub> | 3.8<br><sub>-,4,7,-,2</sub> |  | 2.6<br><sub>-,2,3,-,4</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,2,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.9 |
| Yang Hansen | 63% | 6.4<br><sub>-,6,-,3,7</sub> | 2.2<br><sub>-,4,-,0,2</sub> |  | 1.5<br><sub>-,2,-,0,1</sub> |  | 0.5<br><sub>-,2,-,1,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.3 |

</details>


### PHI @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Jaylen Brown (PHI), Ariel Hukporti (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maxime Raynaud PTS over 6.5 (7+) | PHI @ SAC | unibet | 1.93 | 1.89 | 1.71 | 58.4% | 51.0% | 52.9% | +1.9% | +12.5% | 0.5% |
| De'Andre Hunter PTS over 13.5 (14+) | PHI @ SAC | pointsbetau | 2.05 | 2.02 | 1.91 | 52.4% | 48.4% | 49.4% | +1.4% | +7.4% | 0.3% |
| Precious Achiuwa AST over 1.5 (2+) | PHI @ SAC | draftkings | 2.41 | 2.38 | 1.97 | 50.8% | 38.9% | 42.0% | +1.2% | +22.5% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.8–110.5 | PHI 54% | 1.86 / 2.17 | SAC +1.5 | 222.5 | SAC +8.5 covers 70%; o227.5 39% |
| Expected (weighted by chance each plays) | 113.7–109.5 | PHI 62% | 1.61 / 2.65 | SAC +4.5 | 223.5 | SAC +8.5 covers 62%; o227.5 42% |
| if LeBron James plays | 113.4–109.1 | PHI 62% | 1.61 / 2.64 | SAC +4.5 | 222.5 | SAC +8.5 covers 62%; o227.5 39% |
| if Joel Embiid plays | 113.0–108.7 | PHI 62% | 1.61 / 2.65 | SAC +4.5 | 221.5 | SAC +8.5 covers 62%; o227.5 38% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LeBron James (PHI) | Questionable | 55% | 33.9 | 22.9 | 6.8 | 7.3 | 1.9 | 1.2 | 0.6 | 2.8 | 37.0 | full tables below |
| Joel Embiid (PHI) | Questionable | 55% | 32.9 | 26.6 | 8.9 | 5.3 | 0.8 | 1.0 | 1.2 | 3.3 | 40.8 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 37.8<br><sub>33,36,31,37,39</sub> | 31.1<br><sub>31,18,17,29,39</sub> | 27.5 · 26.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>4,3,2,4,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.6 | 2.8 | 41.7 |
| VJ Edgecombe | 99% | 37.2<br><sub>40,37,29,31,37</sub> | 19.8<br><sub>16,9,7,21,16</sub> | 15.5 · 14.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>3,0,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.5 | 2.2 | 31.8 |
| Dean Wade | 91% | 27.0<br><sub>23,21,23,22,21</sub> | 5.7<br><sub>3,6,6,5,5</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>5,1,5,4,3</sub> |  | 1.9<br><sub>4,1,2,3,0</sub> |  | 0.8<br><sub>1,2,2,1,1</sub> |  | 1.0 | 0.5 | 0.6 | 12.4 |
| Dominick Barlow | 91% | 26.8<br><sub>18,14,13,23,26</sub> | 10.0<br><sub>2,4,4,10,6</sub> |  | 5.6<br><sub>4,2,1,4,4</sub> |  | 1.4<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.0 | 17.0 |
| Kentavious Caldwell-Pope | 99% | 26.7<br><sub>16,22,20,17,21</sub> | 8.5<br><sub>0,3,5,6,6</sub> |  | 2.9<br><sub>1,3,4,3,1</sub> |  | 2.0<br><sub>2,1,1,0,1</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> |  | 1.1 | 0.3 | 0.9 | 13.4 |
| Anfernee Simons | 99% | 26.7<br><sub>12,14,26,18,20</sub> | 14.2<br><sub>2,5,12,9,17</sub> |  | 2.2<br><sub>1,0,2,1,4</sub> |  | 2.2<br><sub>0,0,2,4,1</sub> |  | 2.6<br><sub>0,1,2,3,5</sub> |  | 0.6 | 0.1 | 1.2 | 18.6 |
| Adem Bona | 99% | 20.9<br><sub>4,25,19,17,14</sub> | 6.1<br><sub>0,4,8,4,2</sub> |  | 6.0<br><sub>0,3,5,2,5</sub> |  | 0.8<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.3 | 1.0 | 12.9 |
| Jabari Walker | 76% | 16.7<br><sub>-,6,20,5,-</sub> | 6.5<br><sub>-,1,9,0,-</sub> |  | 4.3<br><sub>-,1,1,3,-</sub> |  | 0.9<br><sub>-,0,0,1,-</sub> |  | 0.6<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.2 | 0.6 | 11.8 |
| Justin Edwards | 58% | 13.6<br><sub>-,-,7,4,-</sub> | 6.0<br><sub>-,-,5,0,-</sub> |  | 1.7<br><sub>-,-,2,1,-</sub> |  | 0.9<br><sub>-,-,1,0,-</sub> |  | 0.8<br><sub>-,-,1,0,-</sub> |  | 0.6 | 0.2 | 0.5 | 8.7 |
| Labaron Philon Jr. | 58% | 12.0<br><sub>-,-,7,4,-</sub> | 5.4<br><sub>-,-,0,0,-</sub> |  | 1.4<br><sub>-,-,0,0,-</sub> |  | 1.6<br><sub>-,-,2,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 8.3 |
| Rayan Rupert | 58% | 11.7<br><sub>-,-,5,-,-</sub> | 4.9<br><sub>-,-,2,-,-</sub> |  | 2.5<br><sub>-,-,1,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.7 | 0.1 | 0.6 | 8.4 |
| Tacko Fall | 63% | 11.4<br><sub>-,-,8,4,-</sub> | 4.4<br><sub>-,-,2,6,-</sub> |  | 3.4<br><sub>-,-,0,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.9 | 0.6 | 8.3 |
| Caleb Love | 63% | 8.3<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.7 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.1<br><sub>37,33,29,42,36</sub> | 25.3<br><sub>20,25,17,28,37</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 8.2<br><sub>11,13,6,11,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 3.5 | 37.1 |
| De'Andre Hunter | 98% | 34.5<br><sub>36,38,27,25,36</sub> | 14.6<br><sub>12,18,18,5,9</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.7 | 22.1 |
| Zach LaVine | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.8<br><sub>24,19,7,25,19</sub> | 17.5 · 18.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.5 |
| Domantas Sabonis | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.2<br><sub>22,20,9,14,25</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 12.6<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.4 | 2.6 | 32.5 |
| Precious Achiuwa | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.4<br><sub>21,8,7,18,8</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.6 |
| Maxime Raynaud | 98% | 18.8<br><sub>11,12,21,12,18</sub> | 8.2<br><sub>6,4,9,4,6</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.1 |
| Emanuel Sharp | 99% | 16.0<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.5<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk | 91% | 15.4<br><sub>11,10,19,18,13</sub> | 7.7<br><sub>7,6,12,9,7</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.6<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.9 |
| Daeqwon Plowden | 80% | 13.1<br><sub>-,2,10,13,14</sub> | 4.5<br><sub>-,0,1,3,3</sub> |  | 1.8<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Gabe Vincent | 96% | 12.6<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.2<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Dylan Cardwell | 67% | 11.0<br><sub>-,5,15,-,1</sub> | 2.9<br><sub>-,0,10,-,0</sub> |  | 4.2<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.7 |
| Alex Karaban | 38% | 8.8<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.9 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey (PHI) | 98% | 37.0<br><sub>33,36,31,37,39</sub> | 28.6<br><sub>31,18,17,29,39</sub> | 27.5 · 26.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>4,3,2,4,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.6 | 2.5 | 38.6 |
| VJ Edgecombe (PHI) | 99% | 36.1<br><sub>40,37,29,31,37</sub> | 16.7<br><sub>16,9,7,21,16</sub> | 15.5 · 14.5<br><sub>o 53% · u 47%</sub> | 5.5<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,0,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.5 | 1.9 | 27.6 |
| Joel Embiid (PHI) | 100% | 32.9<br><sub>31,-,-,-,31</sub> | 26.6<br><sub>30,-,-,-,16</sub> | 22.5 · 23.5 | 8.9<br><sub>3,-,-,-,10</sub> | 8.5 | 5.3<br><sub>1,-,-,-,4</sub> | 3.5 | 0.8<br><sub>1,-,-,-,1</sub> |  | 1.0 | 1.2 | 3.3 | 40.8 |
| Dean Wade (PHI) | 91% | 25.2<br><sub>23,21,23,22,21</sub> | 4.7<br><sub>3,6,6,5,5</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,1,5,4,3</sub> |  | 1.7<br><sub>4,1,2,3,0</sub> |  | 0.7<br><sub>1,2,2,1,1</sub> |  | 0.9 | 0.4 | 0.5 | 10.7 |
| Dominick Barlow (PHI) | 91% | 24.0<br><sub>18,14,13,23,26</sub> | 8.0<br><sub>2,4,4,10,6</sub> |  | 4.8<br><sub>4,2,1,4,4</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.0 | 0.8 | 13.9 |
| Kentavious Caldwell-Pope (PHI) | 99% | 23.9<br><sub>16,22,20,17,21</sub> | 6.2<br><sub>0,3,5,6,6</sub> |  | 2.4<br><sub>1,3,4,3,1</sub> |  | 1.7<br><sub>2,1,1,0,1</sub> |  | 0.8<br><sub>0,1,1,2,1</sub> |  | 1.0 | 0.3 | 0.7 | 10.3 |
| Anfernee Simons (PHI) | 99% | 22.8<br><sub>12,14,26,18,20</sub> | 10.4<br><sub>2,5,12,9,17</sub> |  | 1.9<br><sub>1,0,2,1,4</sub> |  | 1.8<br><sub>0,0,2,4,1</sub> |  | 1.9<br><sub>0,1,2,3,5</sub> |  | 0.5 | 0.1 | 0.8 | 14.0 |
| Adem Bona (PHI) | 99% | 15.7<br><sub>4,25,19,17,14</sub> | 4.0<br><sub>0,4,8,4,2</sub> |  | 4.3<br><sub>0,3,5,2,5</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.8 | 8.9 |
| Jabari Walker (PHI) | 76% | 13.5<br><sub>-,6,20,5,-</sub> | 4.7<br><sub>-,1,9,0,-</sub> |  | 3.4<br><sub>-,1,1,3,-</sub> |  | 0.8<br><sub>-,0,0,1,-</sub> |  | 0.4<br><sub>-,0,2,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 8.9 |
| Justin Edwards (PHI) | 58% | 11.4<br><sub>-,-,7,4,-</sub> | 4.6<br><sub>-,-,5,0,-</sub> |  | 1.4<br><sub>-,-,2,1,-</sub> |  | 0.8<br><sub>-,-,1,0,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 6.8 |
| Labaron Philon Jr. (PHI) | 58% | 8.7<br><sub>-,-,7,4,-</sub> | 3.6<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,0,0,-</sub> |  | 1.1<br><sub>-,-,2,1,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Rayan Rupert (PHI) | 58% | 8.2<br><sub>-,-,5,-,-</sub> | 3.0<br><sub>-,-,2,-,-</sub> |  | 1.7<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.4 |
| Tacko Fall (PHI) | 63% | 7.4<br><sub>-,-,8,4,-</sub> | 2.6<br><sub>-,-,2,6,-</sub> |  | 2.2<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.7 | 0.5 | 5.1 |
| Caleb Love (PHI) | 63% | 6.8<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.8 |
| Darius Acuff Jr. (SAC) | 99% | 37.1<br><sub>37,33,29,42,36</sub> | 25.1<br><sub>20,25,17,28,37</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 8.1<br><sub>11,13,6,11,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.3 | 3.4 | 36.9 |
| De'Andre Hunter (SAC) | 98% | 34.6<br><sub>36,38,27,25,36</sub> | 14.6<br><sub>12,18,18,5,9</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.7 | 0.3 | 1.7 | 22.0 |
| Zach LaVine (SAC) | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.6<br><sub>24,19,7,25,19</sub> | 17.5 · 18.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.4 |
| Domantas Sabonis (SAC) | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.2<br><sub>22,20,9,14,25</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 12.5<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.4 | 2.6 | 32.4 |
| Precious Achiuwa (SAC) | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.2<br><sub>21,8,7,18,8</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.4 |
| Maxime Raynaud (SAC) | 98% | 18.8<br><sub>11,12,21,12,18</sub> | 8.1<br><sub>6,4,9,4,6</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.1 |
| Emanuel Sharp (SAC) | 99% | 16.0<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.4<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk (SAC) | 91% | 15.4<br><sub>11,10,19,18,13</sub> | 7.6<br><sub>7,6,12,9,7</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.5<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.7 |
| Daeqwon Plowden (SAC) | 80% | 13.0<br><sub>-,2,10,13,14</sub> | 4.5<br><sub>-,0,1,3,3</sub> |  | 1.7<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.9 |
| Gabe Vincent (SAC) | 96% | 12.5<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.1<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Dylan Cardwell (SAC) | 67% | 11.0<br><sub>-,5,15,-,1</sub> | 2.9<br><sub>-,0,10,-,0</sub> |  | 4.2<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.8 |
| Alex Karaban (SAC) | 38% | 8.9<br><sub>-,-,-,-,-</sub> | 1.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 2.9 |

</details>

<details><summary>if LeBron James plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey (PHI) | 98% | 36.8<br><sub>33,36,31,37,39</sub> | 29.3<br><sub>31,18,17,29,39</sub> | 27.5 · 26.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>4,3,2,4,8</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.6 | 2.4 | 39.1 |
| VJ Edgecombe (PHI) | 99% | 35.9<br><sub>40,37,29,31,37</sub> | 17.4<br><sub>16,9,7,21,16</sub> | 15.5 · 14.5<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>3,0,1,1,4</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.4 | 1.9 | 28.3 |
| LeBron James (PHI) | 100% | 33.9<br><sub>38,34,-,32,-</sub> | 22.9<br><sub>21,21,-,24,-</sub> | 19.5 · 19.5 | 6.8<br><sub>7,5,-,12,-</sub> | 6.5 | 7.3<br><sub>6,9,-,6,-</sub> | 6.5 | 1.9<br><sub>3,5,-,2,-</sub> | 1.5 | 1.2 | 0.6 | 2.8 | 37.0 |
| Dean Wade (PHI) | 91% | 23.8<br><sub>23,21,23,22,21</sub> | 4.7<br><sub>3,6,6,5,5</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,1,5,4,3</sub> |  | 1.6<br><sub>4,1,2,3,0</sub> |  | 0.7<br><sub>1,2,2,1,1</sub> |  | 0.9 | 0.4 | 0.5 | 10.3 |
| Kentavious Caldwell-Pope (PHI) | 99% | 23.6<br><sub>16,22,20,17,21</sub> | 6.3<br><sub>0,3,5,6,6</sub> |  | 2.4<br><sub>1,3,4,3,1</sub> |  | 1.7<br><sub>2,1,1,0,1</sub> |  | 0.9<br><sub>0,1,1,2,1</sub> |  | 1.0 | 0.3 | 0.7 | 10.4 |
| Anfernee Simons (PHI) | 99% | 23.0<br><sub>12,14,26,18,20</sub> | 11.1<br><sub>2,5,12,9,17</sub> |  | 1.8<br><sub>1,0,2,1,4</sub> |  | 1.7<br><sub>0,0,2,4,1</sub> |  | 2.0<br><sub>0,1,2,3,5</sub> |  | 0.6 | 0.1 | 0.8 | 14.6 |
| Dominick Barlow (PHI) | 91% | 21.5<br><sub>18,14,13,23,26</sub> | 7.4<br><sub>2,4,4,10,6</sub> |  | 4.5<br><sub>4,2,1,4,4</sub> |  | 0.9<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 0.8 | 12.8 |
| Adem Bona (PHI) | 99% | 17.4<br><sub>4,25,19,17,14</sub> | 4.7<br><sub>0,4,8,4,2</sub> |  | 4.7<br><sub>0,3,5,2,5</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.8 | 10.0 |
| Jabari Walker (PHI) | 76% | 12.3<br><sub>-,6,20,5,-</sub> | 4.7<br><sub>-,1,9,0,-</sub> |  | 3.1<br><sub>-,1,1,3,-</sub> |  | 0.7<br><sub>-,0,0,1,-</sub> |  | 0.3<br><sub>-,0,2,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 8.5 |
| Justin Edwards (PHI) | 58% | 9.6<br><sub>-,-,7,4,-</sub> | 4.0<br><sub>-,-,5,0,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.6<br><sub>-,-,1,0,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.8 |
| Labaron Philon Jr. (PHI) | 58% | 9.1<br><sub>-,-,7,4,-</sub> | 3.8<br><sub>-,-,0,0,-</sub> |  | 1.0<br><sub>-,-,0,0,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Rayan Rupert (PHI) | 58% | 8.5<br><sub>-,-,5,-,-</sub> | 3.2<br><sub>-,-,2,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.7 |
| Tacko Fall (PHI) | 63% | 8.2<br><sub>-,-,8,4,-</sub> | 2.9<br><sub>-,-,2,6,-</sub> |  | 2.4<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.7 | 0.5 | 5.6 |
| Caleb Love (PHI) | 63% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.9 |
| Darius Acuff Jr. (SAC) | 99% | 37.1<br><sub>37,33,29,42,36</sub> | 25.3<br><sub>20,25,17,28,37</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 8.2<br><sub>11,13,6,11,5</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 3.4 | 37.1 |
| De'Andre Hunter (SAC) | 98% | 34.6<br><sub>36,38,27,25,36</sub> | 14.6<br><sub>12,18,18,5,9</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.7 | 22.0 |
| Zach LaVine (SAC) | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.6<br><sub>24,19,7,25,19</sub> | 17.5 · 18.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.3 | 2.1 | 25.4 |
| Domantas Sabonis (SAC) | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.1<br><sub>22,20,9,14,25</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 12.5<br><sub>19,15,9,7,12</sub> | 12.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.4 | 2.6 | 32.3 |
| Precious Achiuwa (SAC) | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.3<br><sub>21,8,7,18,8</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.4 |
| Maxime Raynaud (SAC) | 98% | 18.7<br><sub>11,12,21,12,18</sub> | 8.1<br><sub>6,4,9,4,6</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.0 |
| Emanuel Sharp (SAC) | 99% | 16.0<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.5<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk (SAC) | 91% | 15.3<br><sub>11,10,19,18,13</sub> | 7.6<br><sub>7,6,12,9,7</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.5<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.7 |
| Daeqwon Plowden (SAC) | 80% | 13.0<br><sub>-,2,10,13,14</sub> | 4.5<br><sub>-,0,1,3,3</sub> |  | 1.7<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.9 |
| Gabe Vincent (SAC) | 96% | 12.6<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.1<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.4 |
| Dylan Cardwell (SAC) | 67% | 10.9<br><sub>-,5,15,-,1</sub> | 2.9<br><sub>-,0,10,-,0</sub> |  | 4.1<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.7 |
| Alex Karaban (SAC) | 38% | 8.8<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.9 |

</details>


### HOU @ LAL
**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 3.5 (4+) | HOU @ LAL | draftkings | 2.05 | 2.02 | 1.65 | 60.6% | 45.7% | 49.5% | +1.5% | +24.3% | 0.4% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.7–109.0 | HOU 60% | 1.66 / 2.51 | LAL +3.5 | 221.5 | LAL +2.5 covers 46%; o224.5 44% |
| Expected (weighted by chance each plays) | 112.3–110.6 | HOU 55% | 1.82 / 2.21 | LAL +2.5 | 222.5 | LAL +2.5 covers 51%; o224.5 46% |
| if Tari Eason plays | 112.6–109.2 | HOU 60% | 1.67 / 2.48 | LAL +3.5 | 221.5 | LAL +2.5 covers 46%; o224.5 44% |
| if Luka Doncic plays | 111.9–111.2 | HOU 52% | 1.92 / 2.09 | LAL +1.5 | 223.5 | LAL +2.5 covers 54%; o224.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 24.8 | 10.1 | 5.7 | 1.4 | 1.1 | 1.4 | 0.8 | 1.4 | 17.2 | full tables below |
| Luka Doncic (LAL) | Questionable | 55% | 35.2 | 31.3 | 6.0 | 7.4 | 4.1 | 1.7 | 0.4 | 4.3 | 44.8 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 99% | 37.3<br><sub>30,29,35,30,36</sub> | 23.5<br><sub>21,16,21,26,18</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.7 | 3.1 | 32.9 |
| Alperen Sengun | 91% | 37.0<br><sub>26,34,36,32,40</sub> | 23.5<br><sub>15,25,26,27,36</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.8<br><sub>6,5,10,11,18</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.8 | 3.4 | 40.5 |
| Amen Thompson | 98% | 35.6<br><sub>21,32,31,30,32</sub> | 17.2<br><sub>10,16,4,20,11</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.1 | 28.2 |
| Fred VanVleet | 88% | 33.1<br><sub>24,27,34,24,31</sub> | 12.4<br><sub>11,9,22,2,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,7,3,2,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 1.5 | 21.0 |
| Jabari Smith Jr. | 99% | 32.5<br><sub>24,29,12,-,29</sub> | 14.4<br><sub>14,13,6,-,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>2,1,1,-,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.7 | 1.2 | 22.4 |
| Marcus Smart | 97% | 23.6<br><sub>19,23,21,29,16</sub> | 8.2<br><sub>7,22,4,16,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,0,6,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 1.6 | 13.6 |
| Reed Sheppard | 99% | 20.2<br><sub>21,21,20,17,16</sub> | 8.6<br><sub>13,12,6,3,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,1,2,2,1</sub> |  | 2.2<br><sub>4,1,3,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.3 | 1.0 | 12.7 |
| Steven Adams | 64% | 14.3<br><sub>9,-,-,13,6</sub> | 3.8<br><sub>2,-,-,2,1</sub> |  | 5.2<br><sub>5,-,-,4,2</sub> |  | 0.8<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.7 |
| Clint Capela | 52% | 11.9<br><sub>14,14,10,-,-</sub> | 3.2<br><sub>4,2,4,-,-</sub> |  | 4.3<br><sub>6,5,9,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.5 | 8.1 |
| Bogdan Bogdanovic | 76% | 11.4<br><sub>10,-,6,13,5</sub> | 3.8<br><sub>0,-,0,3,0</sub> |  | 1.3<br><sub>0,-,0,3,0</sub> |  | 1.1<br><sub>0,-,0,3,1</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Isaiah Crawford | 67% | 8.2<br><sub>9,3,-,5,1</sub> | 2.3<br><sub>0,0,-,0,0</sub> |  | 1.8<br><sub>1,2,-,2,1</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| Oscar Tshiebwe | 52% | 7.7<br><sub>-,-,-,-,1</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.1<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 6.3 |
| Jae'Sean Tate | 76% | 7.1<br><sub>6,3,6,5,1</sub> | 2.3<br><sub>0,1,0,4,0</sub> |  | 1.7<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.0<br><sub>36,37,27,34,36</sub> | 27.7<br><sub>27,16,18,25,40</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.4<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 3.7 | 38.4 |
| Quentin Grimes | 99% | 33.1<br><sub>37,20,22,32,36</sub> | 16.1<br><sub>25,3,4,18,23</sub> |  | 3.3<br><sub>3,3,4,2,3</sub> |  | 3.7<br><sub>7,0,2,5,5</sub> |  | 2.1<br><sub>2,0,0,3,3</sub> |  | 0.9 | 0.3 | 2.1 | 23.0 |
| Walker Kessler | 99% | 32.5<br><sub>35,34,25,28,34</sub> | 11.6<br><sub>12,17,5,7,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.8<br><sub>13,20,4,15,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.7 | 24.6 |
| Jake LaRavia | 99% | 27.0<br><sub>37,33,18,28,24</sub> | 8.1<br><sub>13,9,4,5,8</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,5,3,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 1.2 | 14.1 |
| Matisse Thybulle | 99% | 25.1<br><sub>-,23,16,27,29</sub> | 7.3<br><sub>-,3,0,13,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,3,0,0,2</sub> |  | 1.1<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 2.5 | 0.7 | 1.0 | 11.1 |
| Ziaire Williams | 99% | 20.1<br><sub>32,23,18,19,18</sub> | 8.0<br><sub>14,5,16,4,10</sub> |  | 2.5<br><sub>6,3,1,2,4</sub> |  | 1.1<br><sub>3,1,0,0,2</sub> |  | 1.1<br><sub>3,1,2,0,2</sub> |  | 0.9 | 0.2 | 0.8 | 11.6 |
| Collin Sexton | 99% | 20.0<br><sub>23,12,13,20,20</sub> | 12.9<br><sub>14,10,10,14,11</sub> |  | 2.0<br><sub>2,1,0,4,1</sub> |  | 2.6<br><sub>4,1,1,5,1</sub> |  | 1.2<br><sub>0,2,2,2,1</sub> |  | 0.7 | 0.1 | 1.8 | 17.6 |
| Sandro Mamukelashvili | 99% | 16.7<br><sub>19,11,16,13,16</sub> | 7.5<br><sub>6,5,7,7,6</sub> |  | 3.4<br><sub>6,2,6,1,4</sub> |  | 1.2<br><sub>2,0,0,0,3</sub> |  | 0.8<br><sub>0,1,2,1,0</sub> |  | 0.6 | 0.3 | 0.7 | 12.1 |
| Carson Cooper | 48% | 11.4<br><sub>-,-,-,-,14</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,5</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.1 |
| Adou Thiero | 88% | 11.4<br><sub>-,-,16,9,12</sub> | 3.5<br><sub>-,-,3,0,3</sub> |  | 2.2<br><sub>-,-,6,1,3</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.5 | 0.4 | 0.6 | 6.3 |
| Jarred Vanderbilt | 64% | 10.3<br><sub>11,11,11,14,-</sub> | 2.3<br><sub>0,2,0,2,-</sub> |  | 3.1<br><sub>5,4,6,6,-</sub> |  | 0.8<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.2 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Jaden Hardy | 47% | 7.9<br><sub>-,-,6,6,-</sub> | 4.3<br><sub>-,-,6,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.8 |
| Kevon Looney | 30% | 7.4<br><sub>-,-,7,-,-</sub> | 1.4<br><sub>-,-,2,-,-</sub> |  | 2.5<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.2 | 4.4 |
| Bronny James | 48% | 6.9<br><sub>-,-,9,6,-</sub> | 2.1<br><sub>-,-,0,7,-</sub> |  | 0.7<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.1 |
| Chris Manon | 47% | 5.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant (HOU) | 99% | 37.4<br><sub>30,29,35,30,36</sub> | 23.5<br><sub>21,16,21,26,18</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 5.0<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.7 | 3.1 | 32.9 |
| Alperen Sengun (HOU) | 91% | 37.0<br><sub>26,34,36,32,40</sub> | 23.5<br><sub>15,25,26,27,36</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.8<br><sub>6,5,10,11,18</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.8 | 3.3 | 40.4 |
| Amen Thompson (HOU) | 98% | 35.5<br><sub>21,32,31,30,32</sub> | 17.2<br><sub>10,16,4,20,11</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.1 | 28.2 |
| Fred VanVleet (HOU) | 88% | 33.1<br><sub>24,27,34,24,31</sub> | 12.3<br><sub>11,9,22,2,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,7,3,2,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 1.5 | 20.9 |
| Jabari Smith Jr. (HOU) | 99% | 32.5<br><sub>24,29,12,-,29</sub> | 14.3<br><sub>14,13,6,-,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>2,1,1,-,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.7 | 1.2 | 22.4 |
| Marcus Smart (HOU) | 97% | 23.5<br><sub>19,23,21,29,16</sub> | 8.1<br><sub>7,22,4,16,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,0,6,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.4 | 1.6 | 13.6 |
| Reed Sheppard (HOU) | 99% | 20.4<br><sub>21,21,20,17,16</sub> | 8.7<br><sub>13,12,6,3,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>3,1,2,2,1</sub> |  | 2.2<br><sub>4,1,3,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.3 | 1.0 | 12.8 |
| Steven Adams (HOU) | 64% | 14.2<br><sub>9,-,-,13,6</sub> | 3.7<br><sub>2,-,-,2,1</sub> |  | 5.1<br><sub>5,-,-,4,2</sub> |  | 0.8<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.7 |
| Clint Capela (HOU) | 52% | 11.9<br><sub>14,14,10,-,-</sub> | 3.2<br><sub>4,2,4,-,-</sub> |  | 4.3<br><sub>6,5,9,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.7 | 0.5 | 8.1 |
| Bogdan Bogdanovic (HOU) | 76% | 11.3<br><sub>10,-,6,13,5</sub> | 3.8<br><sub>0,-,0,3,0</sub> |  | 1.3<br><sub>0,-,0,3,0</sub> |  | 1.1<br><sub>0,-,0,3,1</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.1 |
| Isaiah Crawford (HOU) | 67% | 8.2<br><sub>9,3,-,5,1</sub> | 2.3<br><sub>0,0,-,0,0</sub> |  | 1.7<br><sub>1,2,-,2,1</sub> |  | 0.4<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| Oscar Tshiebwe (HOU) | 52% | 7.6<br><sub>-,-,-,-,1</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 6.3 |
| Jae'Sean Tate (HOU) | 76% | 7.1<br><sub>6,3,6,5,1</sub> | 2.3<br><sub>0,1,0,4,0</sub> |  | 1.7<br><sub>1,2,5,1,0</sub> |  | 0.5<br><sub>0,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Luka Doncic (LAL) | 100% | 35.2<br><sub>-,36,24,-,-</sub> | 31.3<br><sub>-,39,24,-,-</sub> | 31.5 · – | 6.0<br><sub>-,6,2,-,-</sub> | 5.5 | 7.4<br><sub>-,7,8,-,-</sub> | 6.5 | 4.1<br><sub>-,5,4,-,-</sub> | 3.5 | 1.7 | 0.4 | 4.3 | 44.8 |
| Austin Reaves (LAL) | 99% | 35.2<br><sub>36,37,27,34,36</sub> | 22.8<br><sub>27,16,18,25,40</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 5.3<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 3.0 | 32.1 |
| Walker Kessler (LAL) | 99% | 29.9<br><sub>35,34,25,28,34</sub> | 9.7<br><sub>12,17,5,7,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.3<br><sub>13,20,4,15,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.4 | 21.7 |
| Quentin Grimes (LAL) | 99% | 28.5<br><sub>37,20,22,32,36</sub> | 11.7<br><sub>25,3,4,18,23</sub> |  | 2.8<br><sub>3,3,4,2,3</sub> |  | 2.7<br><sub>7,0,2,5,5</sub> |  | 1.7<br><sub>2,0,0,3,3</sub> |  | 0.7 | 0.3 | 1.5 | 17.2 |
| Jake LaRavia (LAL) | 99% | 24.6<br><sub>37,33,18,28,24</sub> | 6.6<br><sub>13,9,4,5,8</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>2,5,3,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 0.9 | 12.0 |
| Matisse Thybulle (LAL) | 99% | 20.2<br><sub>-,23,16,27,29</sub> | 5.3<br><sub>-,3,0,13,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>-,3,0,0,2</sub> |  | 0.8<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.9 | 0.6 | 0.7 | 8.3 |
| Ziaire Williams (LAL) | 99% | 17.1<br><sub>32,23,18,19,18</sub> | 5.9<br><sub>14,5,16,4,10</sub> |  | 2.1<br><sub>6,3,1,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>3,1,2,0,2</sub> |  | 0.7 | 0.2 | 0.6 | 8.9 |
| Collin Sexton (LAL) | 99% | 15.6<br><sub>23,12,13,20,20</sub> | 8.7<br><sub>14,10,10,14,11</sub> |  | 1.6<br><sub>2,1,0,4,1</sub> |  | 1.8<br><sub>4,1,1,5,1</sub> |  | 0.9<br><sub>0,2,2,2,1</sub> |  | 0.6 | 0.1 | 1.3 | 12.1 |
| Sandro Mamukelashvili (LAL) | 99% | 14.9<br><sub>19,11,16,13,16</sub> | 5.9<br><sub>6,5,7,7,6</sub> |  | 3.1<br><sub>6,2,6,1,4</sub> |  | 1.0<br><sub>2,0,0,0,3</sub> |  | 0.6<br><sub>0,1,2,1,0</sub> |  | 0.5 | 0.3 | 0.5 | 9.9 |
| AK Okereke (LAL) | 23% | 8.8<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Carson Cooper (LAL) | 48% | 8.6<br><sub>-,-,-,-,14</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,5</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.3 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Adou Thiero (LAL) | 88% | 8.6<br><sub>-,-,16,9,12</sub> | 2.5<br><sub>-,-,3,0,3</sub> |  | 1.7<br><sub>-,-,6,1,3</sub> |  | 0.4<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 4.6 |
| Jarred Vanderbilt (LAL) | 64% | 7.7<br><sub>11,11,11,14,-</sub> | 1.6<br><sub>0,2,0,2,-</sub> |  | 2.4<br><sub>5,4,6,6,-</sub> |  | 0.6<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.5 |
| Kevon Looney (LAL) | 30% | 6.4<br><sub>-,-,7,-,-</sub> | 1.3<br><sub>-,-,2,-,-</sub> |  | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Jaden Hardy (LAL) | 47% | 6.2<br><sub>-,-,6,6,-</sub> | 3.5<br><sub>-,-,6,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,2,1,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Bronny James (LAL) | 48% | 5.7<br><sub>-,-,9,6,-</sub> | 1.8<br><sub>-,-,0,7,-</sub> |  | 0.6<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.7 |
| Chris Manon (LAL) | 47% | 5.2<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun (HOU) | 91% | 36.3<br><sub>26,34,36,32,40</sub> | 22.6<br><sub>15,25,26,27,36</sub> | 21.5 · –<br><sub>o 50% · u 50%</sub> | 9.6<br><sub>6,5,10,11,18</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.8 | 3.2 | 39.2 |
| Kevin Durant (HOU) | 99% | 36.1<br><sub>30,29,35,30,36</sub> | 22.2<br><sub>21,16,21,26,18</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.7 | 3.0 | 31.3 |
| Amen Thompson (HOU) | 98% | 34.6<br><sub>21,32,31,30,32</sub> | 16.1<br><sub>10,16,4,20,11</sub> | 16.5 · –<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.6 | 2.1 | 26.9 |
| Fred VanVleet (HOU) | 88% | 31.4<br><sub>24,27,34,24,31</sub> | 11.5<br><sub>11,9,22,2,8</sub> | 11.5 · –<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>5,7,3,2,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.4 | 1.4 | 20.0 |
| Jabari Smith Jr. (HOU) | 99% | 30.5<br><sub>24,29,12,-,29</sub> | 13.2<br><sub>14,13,6,-,13</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,1,1,-,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.6 | 0.7 | 1.1 | 20.8 |
| Tari Eason (HOU) | 100% | 24.8<br><sub>20,26,28,28,25</sub> | 10.1<br><sub>15,15,13,12,11</sub> |  | 5.7<br><sub>5,7,3,7,7</sub> |  | 1.4<br><sub>3,2,2,1,1</sub> |  | 1.1<br><sub>1,3,3,3,0</sub> |  | 1.4 | 0.8 | 1.4 | 17.2 |
| Marcus Smart (HOU) | 97% | 20.0<br><sub>19,23,21,29,16</sub> | 6.8<br><sub>7,22,4,16,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,0,6,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 1.5 | 11.4 |
| Reed Sheppard (HOU) | 99% | 17.5<br><sub>21,21,20,17,16</sub> | 7.4<br><sub>13,12,6,3,4</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>3,1,2,2,1</sub> |  | 2.0<br><sub>4,1,3,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 0.9 | 11.0 |
| Steven Adams (HOU) | 64% | 11.4<br><sub>9,-,-,13,6</sub> | 3.0<br><sub>2,-,-,2,1</sub> |  | 4.3<br><sub>5,-,-,4,2</sub> |  | 0.6<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.8 |
| Clint Capela (HOU) | 52% | 9.0<br><sub>14,14,10,-,-</sub> | 2.5<br><sub>4,2,4,-,-</sub> |  | 3.3<br><sub>6,5,9,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.5 | 0.4 | 6.3 |
| Bogdan Bogdanovic (HOU) | 76% | 8.2<br><sub>10,-,6,13,5</sub> | 2.9<br><sub>0,-,0,3,0</sub> |  | 0.9<br><sub>0,-,0,3,0</sub> |  | 0.8<br><sub>0,-,0,3,1</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Oscar Tshiebwe (HOU) | 52% | 6.1<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Isaiah Crawford (HOU) | 67% | 5.7<br><sub>9,3,-,5,1</sub> | 1.8<br><sub>0,0,-,0,0</sub> |  | 1.3<br><sub>1,2,-,2,1</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.3 |
| Jae'Sean Tate (HOU) | 76% | 5.7<br><sub>6,3,6,5,1</sub> | 2.0<br><sub>0,1,0,4,0</sub> |  | 1.4<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Austin Reaves (LAL) | 99% | 37.1<br><sub>36,37,27,34,36</sub> | 27.8<br><sub>27,16,18,25,40</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 6.4<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 3.7 | 38.5 |
| Quentin Grimes (LAL) | 99% | 33.1<br><sub>37,20,22,32,36</sub> | 16.1<br><sub>25,3,4,18,23</sub> |  | 3.3<br><sub>3,3,4,2,3</sub> |  | 3.7<br><sub>7,0,2,5,5</sub> |  | 2.1<br><sub>2,0,0,3,3</sub> |  | 0.9 | 0.3 | 2.1 | 23.1 |
| Walker Kessler (LAL) | 99% | 32.5<br><sub>35,34,25,28,34</sub> | 11.6<br><sub>12,17,5,7,5</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 10.9<br><sub>13,20,4,15,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.0 | 1.7 | 24.7 |
| Jake LaRavia (LAL) | 99% | 26.9<br><sub>37,33,18,28,24</sub> | 8.1<br><sub>13,9,4,5,8</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,5,3,5,4</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.3 | 0.5 | 1.2 | 14.0 |
| Matisse Thybulle (LAL) | 99% | 25.2<br><sub>-,23,16,27,29</sub> | 7.3<br><sub>-,3,0,13,4</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>-,3,0,0,2</sub> |  | 1.1<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 2.5 | 0.7 | 1.0 | 11.1 |
| Ziaire Williams (LAL) | 99% | 20.2<br><sub>32,23,18,19,18</sub> | 8.0<br><sub>14,5,16,4,10</sub> |  | 2.5<br><sub>6,3,1,2,4</sub> |  | 1.1<br><sub>3,1,0,0,2</sub> |  | 1.1<br><sub>3,1,2,0,2</sub> |  | 0.9 | 0.2 | 0.8 | 11.5 |
| Collin Sexton (LAL) | 99% | 20.1<br><sub>23,12,13,20,20</sub> | 12.9<br><sub>14,10,10,14,11</sub> |  | 2.0<br><sub>2,1,0,4,1</sub> |  | 2.6<br><sub>4,1,1,5,1</sub> |  | 1.2<br><sub>0,2,2,2,1</sub> |  | 0.7 | 0.1 | 1.8 | 17.5 |
| Sandro Mamukelashvili (LAL) | 99% | 16.7<br><sub>19,11,16,13,16</sub> | 7.4<br><sub>6,5,7,7,6</sub> |  | 3.4<br><sub>6,2,6,1,4</sub> |  | 1.2<br><sub>2,0,0,0,3</sub> |  | 0.8<br><sub>0,1,2,1,0</sub> |  | 0.6 | 0.3 | 0.7 | 12.0 |
| Carson Cooper (LAL) | 48% | 11.4<br><sub>-,-,-,-,14</sub> | 2.9<br><sub>-,-,-,-,0</sub> |  | 3.2<br><sub>-,-,-,-,5</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.3 | 0.6 | 7.1 |
| Adou Thiero (LAL) | 88% | 11.4<br><sub>-,-,16,9,12</sub> | 3.5<br><sub>-,-,3,0,3</sub> |  | 2.2<br><sub>-,-,6,1,3</sub> |  | 0.6<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.5 | 0.5 | 0.6 | 6.3 |
| Jarred Vanderbilt (LAL) | 64% | 10.3<br><sub>11,11,11,14,-</sub> | 2.3<br><sub>0,2,0,2,-</sub> |  | 3.2<br><sub>5,4,6,6,-</sub> |  | 0.8<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.7 | 0.2 | 0.4 | 6.2 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.9 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jaden Hardy (LAL) | 47% | 8.0<br><sub>-,-,6,6,-</sub> | 4.4<br><sub>-,-,6,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,2,1,-</sub> |  | 0.6<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.6 | 5.9 |
| Kevon Looney (LAL) | 30% | 7.5<br><sub>-,-,7,-,-</sub> | 1.5<br><sub>-,-,2,-,-</sub> |  | 2.5<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Bronny James (LAL) | 48% | 6.9<br><sub>-,-,9,6,-</sub> | 2.0<br><sub>-,-,0,7,-</sub> |  | 0.7<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.1 |
| Chris Manon (LAL) | 47% | 5.8<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-29/`._
