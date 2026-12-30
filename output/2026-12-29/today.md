# NBA model · Tue 29 Dec 2026 (US date)

Updated **Wed 30 Dec, 02:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey PTS under 27.5 | PHI @ SAC | betright | 1.98 | 1.83 | 1.56 | 64.1% | 51.3% | 54.6% | +8.1% | +26.9% | 2.0% |
| Anfernee Simons PTS under 10.5 | PHI @ SAC | tab | 1.95 | 1.82 | 1.53 | 65.4% | 51.3% | 54.9% | +7.2% | +27.6% | 1.9% |
| Walker Kessler PTS under 10.5 | HOU @ LAL | betright | 2.00 | 1.89 | 1.62 | 61.7% | 49.7% | 52.8% | +5.6% | +23.3% | 1.4% |
| Egor Demin PTS under 9.5 | BKN @ POR | tab | 2.00 | 1.90 | 1.71 | 58.4% | 50.7% | 52.7% | +5.4% | +16.8% | 1.3% |
| Jrue Holiday PRA over 24.5 (25+) | BKN @ POR | draftkings | 3.87 | 3.68 | 2.78 | 36.0% | 24.1% | 27.2% | +5.2% | +39.4% | 0.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant PTS over 29.5 (30+) | BKN @ POR | draftkings | 15.40 | 12.15 | 6.88 | 14.5% | 6.1% | 8.2% | +26.8% | +123.8% | 0.5% |
| Joel Embiid PTS over 39.5 (40+) | PHI @ SAC | draftkings | 27.00 | 21.69 | 12.56 | 8.0% | 3.5% | 4.6% | +24.6% | +114.9% | 0.2% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAL | draftkings | 17.40 | 14.37 | 8.63 | 11.6% | 5.4% | 7.0% | +21.1% | +101.6% | 0.3% |
| Kevin Durant AST over 7.5 (8+) | HOU @ LAL | draftkings | 21.00 | 17.36 | 10.47 | 9.6% | 4.5% | 5.8% | +20.9% | +100.6% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAL | draftkings | 15.80 | 13.16 | 7.99 | 12.5% | 5.9% | 7.6% | +20.2% | +97.7% | 0.3% |
| SAC to win | PHI @ SAC | draftkings | 4.67 | 3.92 | 2.93 | 34.2% | 25.5% | 25.5% | +19.2% | +59.5% | 1.3% |
| Deni Avdija AST over 9.5 (10+) | BKN @ POR | draftkings | 11.60 | 9.78 | 6.06 | 16.5% | 8.1% | 10.2% | +18.6% | +91.5% | 0.4% |
| Joel Embiid PRA over 49.5 (50+) | PHI @ SAC | draftkings | 12.40 | 10.58 | 6.67 | 15.0% | 7.5% | 9.4% | +17.2% | +86.0% | 0.4% |
| Scoot Henderson AST over 3.5 (4+) | BKN @ POR | draftkings | 7.30 | 6.24 | 3.93 | 25.4% | 12.8% | 16.0% | +17.0% | +85.5% | 0.7% |
| Joel Embiid PRA over 54.5 (55+) | PHI @ SAC | draftkings | 22.00 | 18.83 | 11.89 | 8.4% | 4.2% | 5.3% | +16.9% | +85.0% | 0.2% |
| Darius Acuff Jr. AST over 11.5 (12+) | PHI @ SAC | draftkings | 10.70 | 9.47 | 6.30 | 15.9% | 8.7% | 10.6% | +13.0% | +69.8% | 0.3% |
| Deni Avdija AST over 11.5 (12+) | BKN @ POR | draftkings | 27.00 | 23.92 | 15.95 | 6.3% | 3.5% | 4.2% | +12.9% | +69.3% | 0.1% |
| Ja Morant PTS over 24.5 (25+) | BKN @ POR | draftkings | 5.82 | 5.17 | 3.46 | 28.9% | 16.1% | 19.3% | +12.5% | +68.0% | 0.7% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAL | draftkings | 6.12 | 5.44 | 3.65 | 27.4% | 15.3% | 18.4% | +12.4% | +67.7% | 0.6% |
| Day'Ron Sharpe STL over 3.5 (4+) | BKN @ POR | draftkings | 17.80 | 15.87 | 10.68 | 9.4% | 5.2% | 6.3% | +12.2% | +66.7% | 0.2% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ LAL | draftkings | 7.40 | 6.61 | 4.46 | 22.4% | 12.6% | 15.1% | +12.0% | +66.0% | 0.5% |
| Kevin Durant PA over 34.5 (35+) | HOU @ LAL | draftkings | 7.70 | 6.88 | 4.64 | 21.5% | 12.1% | 14.5% | +12.0% | +65.9% | 0.4% |
| Deni Avdija PA over 44.5 (45+) | BKN @ POR | draftkings | 17.40 | 15.60 | 10.60 | 9.4% | 5.4% | 6.4% | +11.6% | +64.2% | 0.2% |
| Jrue Holiday AST over 7.5 (8+) | BKN @ POR | draftkings | 10.80 | 9.72 | 6.65 | 15.0% | 8.6% | 10.3% | +11.1% | +62.4% | 0.3% |
| Day'Ron Sharpe STL over 2.5 (3+) | BKN @ POR | draftkings | 7.20 | 6.51 | 4.48 | 22.3% | 13.0% | 15.4% | +10.7% | +60.8% | 0.4% |
| Jrue Holiday PRA over 29.5 (30+) | BKN @ POR | draftkings | 9.20 | 8.31 | 5.72 | 17.5% | 10.2% | 12.0% | +10.7% | +60.8% | 0.3% |
| Domantas Sabonis AST over 7.5 (8+) | PHI @ SAC | draftkings | 12.80 | 11.66 | 8.12 | 12.3% | 7.3% | 8.6% | +9.9% | +57.6% | 0.2% |
| Darius Acuff Jr. AST over 13.5 (14+) | PHI @ SAC | draftkings | 24.00 | 21.83 | 15.24 | 6.6% | 3.9% | 4.6% | +9.8% | +57.5% | 0.1% |
| Scoot Henderson AST over 5.5 (6+) | BKN @ POR | draftkings | 27.00 | 24.63 | 17.26 | 5.8% | 3.5% | 4.1% | +9.6% | +56.4% | 0.1% |
| Deni Avdija AST over 7.5 (8+) | BKN @ POR | draftkings | 4.38 | 4.00 | 2.80 | 35.7% | 21.3% | 25.0% | +9.6% | +56.4% | 0.7% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 4.5 (5+) | HOU @ LAL | draftkings | 3.36 | 3.16 | 2.34 | 42.8% | 27.8% | 31.6% | +6.4% | +43.8% | 0.7% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PTS over 8.5 (9+) | BKN @ POR | sportsbet | 1.96 | 1.84 | 1.49 | 67.3% | 49.9% | 54.4% | +6.6% | +32.0% | 1.7% |
| Reed Sheppard 3PM under 1.5 | HOU @ LAL | draftkings | 2.31 | 2.17 | 1.61 | 62.1% | 40.5% | 46.0% | +6.3% | +43.5% | 1.2% |
| Dean Wade 3PM under 0.5 | PHI @ SAC | draftkings | 2.61 | 2.46 | 1.83 | 54.5% | 35.8% | 40.6% | +6.0% | +42.4% | 0.9% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| BKN @ POR | Wed 30 Dec 14:00 | 107.2–115.0 | BKN 29% | 3.43 / 1.41 | POR -7.5 | 222.5 | POR -10.5 covers 42%; o223.5 47% |
| PHI @ SAC | Wed 30 Dec 14:00 | 115.6–110.0 | PHI 66% | 1.52 / 2.93 | SAC +5.5 | 225.5 | SAC +10.5 covers 64%; o227.5 46% |
| HOU @ LAL | Wed 30 Dec 14:30 | 111.9–111.2 | HOU 52% | 1.92 / 2.09 | LAL +1.5 | 223.5 | LAL +1.5 covers 51%; o225.5 45% |

### BKN @ POR
Out: Jayson Kent (POR), Vit Krejci (POR), Shaedon Sharpe (POR), Chris Youngblood (POR), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Egor Demin PTS under 9.5 | BKN @ POR | tab | 2.00 | 1.90 | 1.71 | 58.4% | 50.7% | 52.7% | +5.4% | +16.8% | 1.3% |
| Ja Morant PTS over 16.5 (17+) | BKN @ POR | pointsbetau | 1.87 | 1.83 | 1.52 | 65.6% | 51.0% | 54.8% | +2.4% | +22.7% | 0.7% |
| Donovan Clingan PTS under 10.5 | BKN @ POR | tab | 1.95 | 1.93 | 1.93 | 51.9% | 51.8% | 51.8% | +1.2% | +1.3% | 0.3% |
| Egor Demin 3PM under 1.5 | BKN @ POR | draftkings | 1.99 | 1.97 | 1.62 | 61.9% | 47.0% | 50.8% | +1.1% | +23.2% | 0.3% |
| Ja Morant PRA over 26.5 (27+) | BKN @ POR | draftkings | 1.88 | 1.86 | 1.56 | 64.3% | 50.1% | 53.7% | +0.8% | +20.7% | 0.2% |
| Ja Morant PTS over 17.5 (18+) | BKN @ POR | draftkings | 1.95 | 1.94 | 1.65 | 60.5% | 48.6% | 51.6% | +0.8% | +18.1% | 0.2% |
| Jrue Holiday PRA over 19.5 (20+) | BKN @ POR | draftkings | 1.97 | 1.96 | 1.62 | 61.6% | 47.4% | 51.1% | +0.6% | +21.4% | 0.2% |
| Toumani Camara PTS over 12.5 (13+) | BKN @ POR | draftkings | 1.93 | 1.92 | 1.67 | 59.8% | 49.6% | 52.2% | +0.5% | +15.2% | 0.1% |
| Deni Avdija RA over 12.5 (13+) | BKN @ POR | draftkings | 1.87 | 1.86 | 1.56 | 64.2% | 50.1% | 53.7% | +0.4% | +20.0% | 0.1% |
| Jrue Holiday PA over 15.5 (16+) | BKN @ POR | draftkings | 1.93 | 1.93 | 1.61 | 62.2% | 48.3% | 51.9% | +0.3% | +20.3% | 0.1% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.3<br><sub>38,22,39,39,30</sub> | 20.9<br><sub>15,10,19,33,23</sub> | 20.5 · 21.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>8,5,14,9,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>8,1,5,3,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>2,1,0,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 3.0 | 31.4 |
| Trey Murphy III | 99% | 31.6<br><sub>33,-,35,35,26</sub> | 15.5<br><sub>22,-,13,27,9</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>0,-,7,5,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>2,-,1,3,0</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>5,-,3,4,0</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.5 | 0.5 | 1.4 | 22.1 |
| Mikel Brown Jr. | 99% | 28.8<br><sub>32,-,36,31,28</sub> | 15.0<br><sub>20,-,12,23,10</sub> | 17.5 · 16.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>8,-,1,6,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>4,-,5,4,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>4,-,2,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.1 | 2.3 | 21.6 |
| Day'Ron Sharpe | 99% | 26.1<br><sub>27,-,24,29,28</sub> | 10.2<br><sub>11,-,7,6,11</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 8.4<br><sub>6,-,7,8,8</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 3.5<br><sub>2,-,2,5,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.3<br><sub>1,-,0,0,1</sub> |  | 1.6 | 1.0 | 1.5 | 22.1 |
| Danny Wolf | 98% | 23.0<br><sub>21,25,22,29,24</sub> | 8.2<br><sub>5,8,7,0,8</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,4,4,7</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>1,3,0,2,4</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.5 | 1.1 | 15.3 |
| Egor Demin | 99% | 20.0<br><sub>25,30,21,17,19</sub> | 9.2<br><sub>17,19,11,9,9</sub> | 8.5 · 9.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>6,2,2,0,2</sub> |  | 2.3<br><sub>4,2,0,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3<br><sub>5,3,3,1,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.3 | 1.5 | 13.5 |
| Noah Clowney | 99% | 16.7<br><sub>9,24,4,9,22</sub> | 5.8<br><sub>0,7,0,0,10</sub> |  | 2.7<br><sub>1,4,3,0,6</sub> |  | 0.9<br><sub>0,4,0,0,0</sub> |  | 0.7<br><sub>0,1,0,0,2</sub> |  | 0.6 | 0.5 | 0.7 | 9.4 |
| Tyler Bilodeau | 67% | 15.6<br><sub>-,32,17,23,16</sub> | 5.4<br><sub>-,19,6,9,8</sub> |  | 2.7<br><sub>-,6,3,5,2</sub> |  | 0.8<br><sub>-,4,0,1,0</sub> |  | 0.7<br><sub>-,4,2,2,2</sub> |  | 0.4 | 0.3 | 0.7 | 8.9 |
| Keon Ellis | 67% | 15.0<br><sub>18,22,-,-,14</sub> | 4.1<br><sub>3,13,-,-,6</sub> |  | 1.6<br><sub>0,2,-,-,3</sub> |  | 0.9<br><sub>0,0,-,-,1</sub> |  | 0.4<br><sub>0,1,-,-,1</sub> |  | 0.9 | 0.4 | 0.5 | 6.6 |
| Grant Nelson | 98% | 13.1<br><sub>9,24,13,15,12</sub> | 2.9<br><sub>4,4,3,1,2</sub> |  | 2.7<br><sub>1,2,2,6,1</sub> |  | 2.0<br><sub>1,7,2,2,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.7 | 0.6 | 7.6 |
| Jordan Poole | 98% | 11.3<br><sub>16,18,9,4,5</sub> | 5.9<br><sub>3,17,5,2,0</sub> |  | 1.1<br><sub>1,3,1,0,0</sub> |  | 1.2<br><sub>1,2,2,0,0</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.2 |
| Moritz Wagner | 98% | 11.1<br><sub>13,17,11,4,8</sub> | 5.9<br><sub>5,9,4,0,3</sub> |  | 2.6<br><sub>6,5,2,1,1</sub> |  | 1.1<br><sub>4,3,2,2,0</sub> |  | 0.5<br><sub>0,2,0,0,1</sub> |  | 0.5 | 0.2 | 0.7 | 9.6 |
| Joshua Jefferson | 88% | 7.5<br><sub>-,26,8,5,5</sub> | 2.2<br><sub>-,6,3,3,0</sub> |  | 1.7<br><sub>-,9,1,1,2</sub> |  | 0.4<br><sub>-,1,1,0,1</sub> |  | 0.1<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.1 | 0.3 | 4.3 |
| Josh Minott | 38% | 7.3<br><sub>-,-,-,-,5</sub> | 3.5<br><sub>-,-,-,-,7</sub> |  | 1.2<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.5 | 0.2 | 0.4 | 5.1 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 98% | 35.5<br><sub>40,32,44,34,35</sub> | 23.6<br><sub>16,12,27,9,13</sub> | 22.5 · 22.5<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>12,6,12,6,9</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 6.7<br><sub>9,6,9,4,5</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>2,0,1,0,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 3.6 | 38.0 |
| Toumani Camara | 99% | 35.1<br><sub>39,31,41,35,37</sub> | 14.8<br><sub>23,13,25,16,24</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>3,5,7,7,11</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>2,1,2,2,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>7,3,6,2,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.5 | 1.4 | 21.9 |
| Ja Morant | 84% | 32.8<br><sub>39,17,-,36,39</sub> | 20.7<br><sub>31,11,-,35,12</sub> | 17.5 · 16.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>3,1,-,8,3</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 6.8<br><sub>7,5,-,9,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>4,1,-,3,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.2 | 0.3 | 2.9 | 31.0 |
| Jrue Holiday | 86% | 30.0<br><sub>34,28,36,29,29</sub> | 13.5<br><sub>9,14,15,13,15</sub> | 10.5 · 11.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>9,3,2,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>6,6,5,4,4</sub> | 3.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>1,3,2,2,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.4 | 0.2 | 2.1 | 22.5 |
| Donovan Clingan | 99% | 26.2<br><sub>31,21,31,24,18</sub> | 11.0<br><sub>4,13,9,22,10</sub> | 9.5 · 10.5<br><sub>o 52% · u 48%</sub> | 10.1<br><sub>10,8,6,14,10</sub> | 10.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,0,1,1,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.6<br><sub>0,0,1,0,1</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.7 | 2.0 | 1.1 | 22.9 |
| Damian Lillard | 38% | 25.7<br><sub>-,-,-,-,-</sub> | 16.8<br><sub>-,-,-,-,-</sub> | 17.5 · 18.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.8 | 23.9 |
| Scoot Henderson | 99% | 25.3<br><sub>29,32,37,25,18</sub> | 11.6<br><sub>18,11,7,9,14</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 2.5<br><sub>3,3,4,3,1</sub> |  | 2.5<br><sub>3,0,4,0,1</sub> |  | 1.6<br><sub>2,3,1,2,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 1.6 | 16.7 |
| Sidy Cissoko | 99% | 21.0<br><sub>14,24,27,12,22</sub> | 5.5<br><sub>2,1,11,0,2</sub> |  | 2.7<br><sub>2,1,1,2,2</sub> |  | 1.4<br><sub>1,2,2,1,2</sub> |  | 0.7<br><sub>0,0,3,0,0</sub> |  | 0.8 | 0.3 | 0.8 | 9.6 |
| Robert Williams III | 72% | 14.7<br><sub>21,9,19,17,-</sub> | 5.0<br><sub>10,4,3,6,-</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 5.9<br><sub>10,3,8,10,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>2,0,0,1,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 1.0 | 0.6 | 11.7 |
| Gary Trent Jr. | 67% | 14.5<br><sub>-,-,-,11,16</sub> | 5.9<br><sub>-,-,-,0,3</sub> |  | 1.0<br><sub>-,-,-,2,1</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.6 | 0.1 | 0.5 | 7.5 |
| Micah Potter | 64% | 9.4<br><sub>-,6,15,-,10</sub> | 3.6<br><sub>-,4,7,-,2</sub> |  | 2.6<br><sub>-,2,3,-,4</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.3<br><sub>-,0,2,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 6.7 |
| Branden Carlson | 43% | 6.8<br><sub>-,11,-,-,-</sub> | 2.1<br><sub>-,4,-,-,-</sub> |  | 1.7<br><sub>-,2,-,-,-</sub> |  | 0.3<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.1 |
| Yang Hansen | 63% | 6.4<br><sub>-,6,-,3,7</sub> | 2.2<br><sub>-,4,-,0,2</sub> |  | 1.5<br><sub>-,2,-,0,1</sub> |  | 0.5<br><sub>-,2,-,1,0</sub> |  | 0.1<br><sub>-,0,-,0,0</sub> |  | 0.1 | 0.2 | 0.4 | 4.3 |

</details>


### PHI @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Jaylen Brown (PHI), Ariel Hukporti (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey PTS under 27.5 | PHI @ SAC | betright | 1.98 | 1.83 | 1.56 | 64.1% | 51.3% | 54.6% | +8.1% | +26.9% | 2.0% |
| Anfernee Simons PTS under 10.5 | PHI @ SAC | tab | 1.95 | 1.82 | 1.53 | 65.4% | 51.3% | 54.9% | +7.2% | +27.6% | 1.9% |
| Maxime Raynaud PTS over 6.5 (7+) | PHI @ SAC | unibet | 1.93 | 1.89 | 1.72 | 58.1% | 51.0% | 52.8% | +1.8% | +11.9% | 0.5% |
| De'Andre Hunter PTS over 13.5 (14+) | PHI @ SAC | pointsbetau | 2.05 | 2.03 | 1.89 | 53.0% | 48.1% | 49.3% | +1.1% | +8.6% | 0.3% |
| Darius Acuff Jr. RA over 10.5 (11+) | PHI @ SAC | draftkings | 2.03 | 2.02 | 1.67 | 59.9% | 46.1% | 49.6% | +0.7% | +21.6% | 0.2% |
| LeBron James PTS under 19.5 | PHI @ SAC | tab | 1.90 | 1.89 | 1.74 | 57.5% | 51.3% | 52.9% | +0.6% | +9.4% | 0.2% |
| Zach LaVine RA over 5.5 (6+) | PHI @ SAC | draftkings | 1.85 | 1.85 | 1.55 | 64.4% | 50.5% | 54.0% | +0.2% | +19.4% | 0.1% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 34.5<br><sub>33,36,31,37,39</sub> | 25.2<br><sub>31,18,17,29,39</sub> | 26.5 · 26.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>2,1,6,4,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>4,3,2,4,8</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>5,1,0,2,7</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.5 | 1.9 | 33.9 |
| VJ Edgecombe | 99% | 33.7<br><sub>40,37,29,31,37</sub> | 14.5<br><sub>16,9,7,21,16</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>5,7,1,6,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.7<br><sub>4,5,3,4,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,0,1,1,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5 | 0.4 | 1.4 | 24.1 |
| LeBron James | 99% | 32.2<br><sub>38,34,-,32,-</sub> | 19.0<br><sub>21,21,-,24,-</sub> | 18.5 · 19.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>7,5,-,12,-</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>6,9,-,6,-</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>3,5,-,2,-</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.5 | 2.5 | 31.6 |
| Joel Embiid | 99% | 31.1<br><sub>31,-,-,-,31</sub> | 24.3<br><sub>30,-,-,-,16</sub> | 21.5 · 23.5<br><sub>o 51% · u 49%</sub> | 8.3<br><sub>3,-,-,-,10</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>1,-,-,-,4</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>1,-,-,-,1</sub> |  | 0.9 | 1.1 | 2.8 | 37.0 |
| Dean Wade | 91% | 21.6<br><sub>23,21,23,22,21</sub> | 4.1<br><sub>3,6,6,5,5</sub> | 4.5 · 4.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>5,1,5,4,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.3<br><sub>4,1,2,3,0</sub> |  | 0.6<br><sub>1,2,2,1,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 0.4 | 9.0 |
| Kentavious Caldwell-Pope | 99% | 21.1<br><sub>16,22,20,17,21</sub> | 5.3<br><sub>0,3,5,6,6</sub> | 6.5 · –<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>1,3,4,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>2,1,1,0,1</sub> |  | 0.7<br><sub>0,1,1,2,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.3 | 0.6 | 8.8 |
| Anfernee Simons | 99% | 20.2<br><sub>12,14,26,18,20</sub> | 9.2<br><sub>2,5,12,9,17</sub> | 8.5 · –<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>1,0,2,1,4</sub> |  | 1.5<br><sub>0,0,2,4,1</sub> |  | 1.6<br><sub>0,1,2,3,5</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.5 | 0.1 | 0.6 | 12.3 |
| Dominick Barlow | 91% | 18.9<br><sub>18,14,13,23,26</sub> | 6.4<br><sub>2,4,4,10,6</sub> |  | 3.8<br><sub>4,2,1,4,4</sub> |  | 0.8<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.6 | 11.0 |
| Adem Bona | 99% | 14.1<br><sub>4,25,19,17,14</sub> | 3.8<br><sub>0,4,8,4,2</sub> |  | 3.8<br><sub>0,3,5,2,5</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 8.1 |
| Jabari Walker | 76% | 8.7<br><sub>-,6,20,5,-</sub> | 3.1<br><sub>-,1,9,0,-</sub> |  | 2.2<br><sub>-,1,1,3,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.2<br><sub>-,0,2,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.8 |
| Justin Edwards | 58% | 7.4<br><sub>-,-,7,4,-</sub> | 3.0<br><sub>-,-,5,0,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Rayan Rupert | 58% | 6.8<br><sub>-,-,5,-,-</sub> | 2.7<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 4.7 |
| Labaron Philon Jr. | 58% | 6.5<br><sub>-,-,7,4,-</sub> | 2.8<br><sub>-,-,0,0,-</sub> |  | 0.7<br><sub>-,-,0,0,-</sub> |  | 0.9<br><sub>-,-,2,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.4 |
| Tacko Fall | 63% | 6.2<br><sub>-,-,8,4,-</sub> | 2.4<br><sub>-,-,2,6,-</sub> |  | 1.9<br><sub>-,-,0,3,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.0<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.6 | 0.4 | 4.5 |
| Caleb Love | 63% | 5.9<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.2<br><sub>37,33,29,42,36</sub> | 25.4<br><sub>20,25,17,28,37</sub> | 23.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,1,3,0</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 8.2<br><sub>11,13,6,11,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,2,2,6,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.4 | 3.4 | 37.2 |
| De'Andre Hunter | 98% | 34.6<br><sub>36,38,27,25,36</sub> | 14.8<br><sub>12,18,18,5,9</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,4,5,3,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,3,1,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.9<br><sub>2,3,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.7 | 22.2 |
| Zach LaVine | 96% | 33.1<br><sub>27,34,18,33,36</sub> | 18.7<br><sub>24,19,7,25,19</sub> | 17.5 · 18.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>2,4,1,2,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>0,3,2,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>5,3,1,3,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 2.1 | 25.5 |
| Domantas Sabonis | 99% | 31.9<br><sub>37,36,22,36,29</sub> | 15.1<br><sub>22,20,9,14,25</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 12.6<br><sub>19,15,9,7,12</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>3,3,2,2,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.6 | 0.4 | 2.6 | 32.3 |
| Precious Achiuwa | 99% | 31.0<br><sub>37,34,24,42,33</sub> | 12.4<br><sub>21,8,7,18,8</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 7.4<br><sub>11,5,2,7,5</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>2,1,3,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.4<br><sub>1,0,1,0,0</sub> |  | 0.9 | 0.9 | 1.4 | 21.5 |
| Maxime Raynaud | 98% | 18.7<br><sub>11,12,21,12,18</sub> | 8.2<br><sub>6,4,9,4,6</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 5.3<br><sub>4,4,7,1,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,1,4,2,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.4 | 1.0 | 15.1 |
| Emanuel Sharp | 99% | 15.9<br><sub>13,13,26,14,13</sub> | 4.7<br><sub>3,2,3,5,0</sub> |  | 1.4<br><sub>4,2,2,1,0</sub> |  | 0.8<br><sub>0,2,1,0,0</sub> |  | 0.6<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Malik Monk | 91% | 15.5<br><sub>11,10,19,18,13</sub> | 7.6<br><sub>7,6,12,9,7</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,0,1,0,2</sub> |  | 2.5<br><sub>3,0,4,3,1</sub> |  | 1.0<br><sub>1,2,1,1,1</sub> |  | 0.4 | 0.2 | 1.2 | 11.8 |
| Daeqwon Plowden | 80% | 13.1<br><sub>-,2,10,13,14</sub> | 4.6<br><sub>-,0,1,3,3</sub> |  | 1.8<br><sub>-,0,2,2,5</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.6<br><sub>-,0,0,1,1</sub> |  | 0.4 | 0.1 | 0.5 | 7.0 |
| Gabe Vincent | 96% | 12.5<br><sub>11,13,15,5,12</sub> | 4.0<br><sub>0,5,8,0,3</sub> |  | 1.2<br><sub>0,2,1,0,2</sub> |  | 1.2<br><sub>2,1,1,1,2</sub> |  | 0.5<br><sub>0,1,1,0,1</sub> |  | 0.4 | 0.1 | 0.6 | 6.3 |
| Dylan Cardwell | 67% | 11.0<br><sub>-,5,15,-,1</sub> | 2.9<br><sub>-,0,10,-,0</sub> |  | 4.2<br><sub>-,4,9,-,0</sub> |  | 0.7<br><sub>-,0,0,-,0</sub> |  | 0.0<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.7 | 0.5 | 7.8 |
| Alex Karaban | 38% | 8.8<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 2.8 |

</details>


### HOU @ LAL
Out: Tari Eason (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 10.5 | HOU @ LAL | betright | 2.00 | 1.89 | 1.62 | 61.7% | 49.7% | 52.8% | +5.6% | +23.3% | 1.4% |
| Quentin Grimes PTS over 9.5 (10+) | HOU @ LAL | draftkings | 2.01 | 1.92 | 1.64 | 60.9% | 49.0% | 52.0% | +4.6% | +22.5% | 1.1% |
| Austin Reaves PTS under 24.5 | HOU @ LAL | betright | 1.92 | 1.87 | 1.57 | 63.5% | 50.1% | 53.5% | +2.7% | +21.8% | 0.7% |
| Reed Sheppard PTS under 8.5 | HOU @ LAL | draftkings | 1.88 | 1.86 | 1.66 | 60.1% | 51.6% | 53.8% | +1.4% | +13.4% | 0.4% |
| Luka Doncic PTS under 32.5 | HOU @ LAL | betright | 1.92 | 1.90 | 1.68 | 59.6% | 50.3% | 52.7% | +1.0% | +14.2% | 0.3% |
| Austin Reaves PR under 28.5 | HOU @ LAL | draftkings | 1.92 | 1.91 | 1.58 | 63.1% | 48.7% | 52.4% | +0.5% | +21.1% | 0.1% |
| Austin Reaves PA under 29.5 | HOU @ LAL | draftkings | 1.95 | 1.95 | 1.62 | 61.7% | 47.9% | 51.4% | +0.4% | +20.4% | 0.1% |
| Austin Reaves PTS under 23.5 | HOU @ LAL | tab | 1.95 | 1.95 | 1.67 | 59.7% | 48.4% | 51.3% | +0.2% | +16.6% | 0.1% |
| Jabari Smith Jr. PTS under 13.5 | HOU @ LAL | pointsbetau | 2.00 | 2.00 | 1.90 | 52.7% | 49.1% | 50.0% | +0.1% | +5.4% | 0.0% |
| Quentin Grimes 3PM over 1.5 (2+) | HOU @ LAL | draftkings | 2.35 | 2.35 | 1.99 | 50.2% | 39.9% | 42.6% | +0.0% | +17.9% | 0.0% |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 37.0<br><sub>30,29,35,30,36</sub> | 23.1<br><sub>21,16,21,26,18</sub> | 20.5 · 21.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.7 | 3.0 | 32.3 |
| Alperen Sengun | 100% | 36.8<br><sub>26,34,36,32,40</sub> | 23.1<br><sub>15,25,26,27,36</sub> | 21.5 · 21.5<br><sub>o 51% · u 49%</sub> | 9.8<br><sub>6,5,10,11,18</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.8 | 3.3 | 40.0 |
| Amen Thompson | 100% | 35.2<br><sub>21,32,31,30,32</sub> | 16.5<br><sub>10,16,4,20,11</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.1 | 27.4 |
| Fred VanVleet | 100% | 33.1<br><sub>24,27,34,24,31</sub> | 12.2<br><sub>11,9,22,2,8</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,7,3,2,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.4 | 1.5 | 20.9 |
| Jabari Smith Jr. | 100% | 32.0<br><sub>24,29,12,-,29</sub> | 13.9<br><sub>14,13,6,-,13</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,1,1,-,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.7 | 1.2 | 21.8 |
| Marcus Smart | 97% | 22.2<br><sub>19,23,21,29,16</sub> | 7.5<br><sub>7,22,4,16,0</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,0,6,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.5 | 12.6 |
| Reed Sheppard | 99% | 19.3<br><sub>21,21,20,17,16</sub> | 8.1<br><sub>13,12,6,3,4</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>3,1,2,2,1</sub> |  | 2.1<br><sub>4,1,3,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.3 | 1.0 | 12.0 |
| Steven Adams | 64% | 13.7<br><sub>9,-,-,13,6</sub> | 3.5<br><sub>2,-,-,2,1</sub> |  | 5.0<br><sub>5,-,-,4,2</sub> |  | 0.7<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.3 |
| Clint Capela | 52% | 11.8<br><sub>14,14,10,-,-</sub> | 3.2<br><sub>4,2,4,-,-</sub> |  | 4.2<br><sub>6,5,9,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.5 | 8.1 |
| Bogdan Bogdanovic | 76% | 10.9<br><sub>10,-,6,13,5</sub> | 3.7<br><sub>0,-,0,3,0</sub> |  | 1.2<br><sub>0,-,0,3,0</sub> |  | 1.0<br><sub>0,-,0,3,1</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Oscar Tshiebwe | 52% | 7.3<br><sub>-,-,-,-,1</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 6.3 |
| Isaiah Crawford | 67% | 7.2<br><sub>9,3,-,5,1</sub> | 2.0<br><sub>0,0,-,0,0</sub> |  | 1.5<br><sub>1,2,-,2,1</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jae'Sean Tate | 76% | 6.7<br><sub>6,3,6,5,1</sub> | 2.2<br><sub>0,1,0,4,0</sub> |  | 1.6<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 100% | 35.2<br><sub>-,36,24,-,-</sub> | 31.1<br><sub>-,39,24,-,-</sub> | 32.5 · 31.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,6,2,-,-</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 7.4<br><sub>-,7,8,-,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>-,5,4,-,-</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.7 | 0.4 | 4.3 | 44.5 |
| Austin Reaves | 100% | 35.0<br><sub>36,37,27,34,36</sub> | 22.4<br><sub>27,16,18,25,40</sub> | 24.5 · 24.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>8,6,4,6,9</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.4<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 3.0 | 31.7 |
| Walker Kessler | 100% | 30.0<br><sub>35,34,25,28,34</sub> | 9.7<br><sub>12,17,5,7,5</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>13,20,4,15,11</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.4 | 21.7 |
| Quentin Grimes | 99% | 28.5<br><sub>37,20,22,32,36</sub> | 11.7<br><sub>25,3,4,18,23</sub> | 9.5 · 8.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,3,4,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>7,0,2,5,5</sub> |  | 1.7<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.3 | 1.5 | 17.2 |
| Jake LaRavia | 100% | 25.2<br><sub>37,33,18,28,24</sub> | 6.7<br><sub>13,9,4,5,8</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,5,3,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 0.9 | 12.3 |
| Matisse Thybulle | 100% | 21.9<br><sub>-,23,16,27,29</sub> | 5.5<br><sub>-,3,0,13,4</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>-,3,0,0,2</sub> |  | 0.8<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 2.0 | 0.7 | 0.8 | 8.8 |
| Ziaire Williams | 99% | 17.1<br><sub>32,23,18,19,18</sub> | 5.9<br><sub>14,5,16,4,10</sub> |  | 2.2<br><sub>6,3,1,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>3,1,2,0,2</sub> |  | 0.7 | 0.2 | 0.6 | 8.9 |
| Collin Sexton | 99% | 15.7<br><sub>23,12,13,20,20</sub> | 8.8<br><sub>14,10,10,14,11</sub> |  | 1.6<br><sub>2,1,0,4,1</sub> |  | 1.8<br><sub>4,1,1,5,1</sub> |  | 0.9<br><sub>0,2,2,2,1</sub> |  | 0.6 | 0.1 | 1.3 | 12.2 |
| Sandro Mamukelashvili | 99% | 14.8<br><sub>19,11,16,13,16</sub> | 5.9<br><sub>6,5,7,7,6</sub> |  | 3.1<br><sub>6,2,6,1,4</sub> |  | 1.0<br><sub>2,0,0,0,3</sub> |  | 0.6<br><sub>0,1,2,1,0</sub> |  | 0.5 | 0.3 | 0.6 | 10.0 |
| Arthur Kaluma | 23% | 8.8<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Carson Cooper | 48% | 8.5<br><sub>-,-,-,-,14</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.3 |
| Adou Thiero | 88% | 8.5<br><sub>-,-,16,9,12</sub> | 2.5<br><sub>-,-,3,0,3</sub> |  | 1.7<br><sub>-,-,6,1,3</sub> |  | 0.5<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 4.6 |
| Jarred Vanderbilt | 64% | 7.8<br><sub>11,11,11,14,-</sub> | 1.7<br><sub>0,2,0,2,-</sub> |  | 2.4<br><sub>5,4,6,6,-</sub> |  | 0.6<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.6 |
| Kevon Looney | 30% | 6.5<br><sub>-,-,7,-,-</sub> | 1.3<br><sub>-,-,2,-,-</sub> |  | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Jaden Hardy | 47% | 6.2<br><sub>-,-,6,6,-</sub> | 3.5<br><sub>-,-,6,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,2,1,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Bronny James | 48% | 5.5<br><sub>-,-,9,6,-</sub> | 1.8<br><sub>-,-,0,7,-</sub> |  | 0.6<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.6 |
| Chris Manon | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-29/`._
