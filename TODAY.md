# NBA model · Wed 23 Dec 2026 (US date)

Updated **Thu 24 Dec, 02:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-23/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAC to win | GSW @ LAC | draftkings | 2.86 | 2.60 | 2.48 | 40.3% | 38.4% | 38.4% | +9.8% | +15.2% | 1.3% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PA over 19.5 (20+) | GSW @ LAC | draftkings | 15.20 | 10.99 | 5.20 | 19.2% | 6.2% | 9.1% | +38.4% | +192.2% | 0.7% |
| Baba Miller PRA over 24.5 (25+) | GSW @ LAC | draftkings | 11.20 | 9.03 | 4.89 | 20.5% | 8.3% | 11.1% | +24.1% | +129.1% | 0.6% |
| Baba Miller PTS over 19.5 (20+) | GSW @ LAC | draftkings | 26.00 | 21.05 | 11.46 | 8.7% | 3.6% | 4.8% | +23.6% | +126.8% | 0.2% |
| Baba Miller PRA over 29.5 (30+) | GSW @ LAC | draftkings | 24.00 | 20.49 | 12.12 | 8.2% | 3.9% | 4.9% | +17.1% | +98.0% | 0.2% |
| Domantas Sabonis REB over 19.5 (20+) | DAL @ SAC | draftkings | 18.40 | 15.77 | 9.39 | 10.7% | 5.1% | 6.3% | +16.6% | +95.9% | 0.2% |
| Domantas Sabonis REB over 17.5 (18+) | DAL @ SAC | draftkings | 9.90 | 8.64 | 5.29 | 18.9% | 9.4% | 11.6% | +14.6% | +87.1% | 0.4% |
| Baba Miller PR over 24.5 (25+) | GSW @ LAC | draftkings | 17.40 | 15.31 | 9.53 | 10.5% | 5.4% | 6.5% | +13.6% | +82.5% | 0.2% |
| Baba Miller PR over 19.5 (20+) | GSW @ LAC | draftkings | 6.69 | 5.93 | 3.73 | 26.8% | 14.0% | 16.9% | +12.8% | +79.2% | 0.6% |
| Cooper Flagg PA over 59.5 (60+) | DAL @ SAC | draftkings | 23.00 | 20.79 | 13.54 | 7.4% | 4.1% | 4.8% | +10.7% | +69.9% | 0.1% |
| De'Andre Hunter AST over 3.5 (4+) | DAL @ SAC | draftkings | 7.40 | 6.69 | 4.37 | 22.9% | 12.6% | 14.9% | +10.6% | +69.5% | 0.4% |
| Domantas Sabonis PRA over 44.5 (45+) | DAL @ SAC | draftkings | 12.80 | 11.74 | 7.89 | 12.7% | 7.3% | 8.5% | +9.0% | +62.3% | 0.2% |
| Darius Garland AST over 11.5 (12+) | GSW @ LAC | draftkings | 11.40 | 10.48 | 7.07 | 14.1% | 8.2% | 9.5% | +8.8% | +61.3% | 0.2% |
| Domantas Sabonis REB over 15.5 (16+) | DAL @ SAC | draftkings | 5.26 | 4.84 | 3.28 | 30.5% | 17.8% | 20.6% | +8.6% | +60.6% | 0.5% |
| Daniel Gafford REB over 13.5 (14+) | DAL @ SAC | draftkings | 19.00 | 17.51 | 11.85 | 8.4% | 4.9% | 5.7% | +8.6% | +60.3% | 0.1% |
| Daniel Gafford PR over 34.5 (35+) | DAL @ SAC | draftkings | 17.80 | 16.53 | 11.39 | 8.8% | 5.2% | 6.0% | +7.6% | +56.2% | 0.1% |
| Daniel Gafford REB over 11.5 (12+) | DAL @ SAC | draftkings | 8.40 | 7.84 | 5.44 | 18.4% | 11.1% | 12.8% | +7.2% | +54.3% | 0.2% |
| Cooper Flagg PA over 54.5 (55+) | DAL @ SAC | draftkings | 12.40 | 11.61 | 8.13 | 12.3% | 7.5% | 8.6% | +6.8% | +52.4% | 0.1% |
| Domantas Sabonis PRA over 49.5 (50+) | DAL @ SAC | draftkings | 25.00 | 23.42 | 16.46 | 6.1% | 3.7% | 4.3% | +6.7% | +51.9% | 0.1% |
| Daniel Gafford PR over 29.5 (30+) | DAL @ SAC | draftkings | 7.60 | 7.14 | 5.03 | 19.9% | 12.3% | 14.0% | +6.5% | +51.2% | 0.2% |
| Daniel Gafford BLK over 3.5 (4+) | DAL @ SAC | draftkings | 13.60 | 12.77 | 9.00 | 11.1% | 6.9% | 7.8% | +6.5% | +51.1% | 0.1% |
| Daniel Gafford BLK over 2.5 (3+) | DAL @ SAC | draftkings | 5.83 | 5.51 | 3.93 | 25.4% | 16.0% | 18.2% | +5.9% | +48.4% | 0.3% |
| Domantas Sabonis PRA over 39.5 (40+) | DAL @ SAC | draftkings | 6.11 | 5.79 | 4.15 | 24.1% | 15.3% | 17.3% | +5.6% | +47.2% | 0.3% |
| De'Andre Hunter AST over 5.5 (6+) | DAL @ SAC | draftkings | 30.00 | 28.41 | 20.46 | 4.9% | 3.1% | 3.5% | +5.5% | +46.6% | 0.1% |
| Luka Doncic AST over 11.5 (12+) | DEN @ LAL | draftkings | 8.30 | 7.89 | 5.70 | 17.5% | 11.3% | 12.7% | +5.2% | +45.7% | 0.2% |
| Darius Garland AST over 13.5 (14+) | GSW @ LAC | draftkings | 25.00 | 23.75 | 17.21 | 5.8% | 3.7% | 4.2% | +5.2% | +45.2% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Domantas Sabonis REB over 14.5 (15+) | DAL @ SAC | draftkings | 3.95 | 3.72 | 2.64 | 38.0% | 23.7% | 26.9% | +6.2% | +49.9% | 0.5% |
| Derrick Jones Jr. PTS under 7.5 | DEN @ LAL | tab | 2.00 | 1.90 | 1.77 | 56.4% | 51.5% | 52.6% | +5.2% | +12.7% | 1.3% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 9.5 (10+) | GSW @ LAC | draftkings | 2.59 | 2.41 | 1.67 | 60.0% | 36.1% | 41.5% | +7.4% | +55.3% | 1.2% |
| Baba Miller PA over 9.5 (10+) | GSW @ LAC | draftkings | 1.85 | 1.75 | 1.28 | 78.4% | 50.9% | 57.1% | +5.5% | +44.8% | 1.6% |
| Nikola Jokic PTS under 23.5 | DEN @ LAL | betright | 1.98 | 1.88 | 1.48 | 67.6% | 48.9% | 53.2% | +5.3% | +33.9% | 1.4% |
| Baba Miller PR over 14.5 (15+) | GSW @ LAC | draftkings | 2.60 | 2.47 | 1.80 | 55.7% | 35.9% | 40.4% | +5.1% | +44.8% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ LAL | Thu 24 Dec 14:00 | 111.6–118.2 | DEN 32% | 3.10 / 1.48 | LAL -6.5 | 229.5 | LAL -2.5 covers 62%; o232.5 44% |
| DAL @ SAC | Thu 24 Dec 14:00 | 116.9–111.0 | DAL 66% | 1.51 / 2.97 | SAC +6.5 | 227.5 | SAC +7.5 covers 54%; o227.5 51% |
| GSW @ LAC | Thu 24 Dec 14:30 | 114.8–111.5 | GSW 60% | 1.67 / 2.48 | LAC +3.5 | 226.5 | LAC +6.5 covers 58%; o229.5 43% |

### DEN @ LAL
Out: Trevon Brazile (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic PTS under 34.5 | DEN @ LAL | tab | 1.95 | 1.88 | 1.62 | 61.5% | 50.9% | 53.3% | +4.0% | +20.2% | 1.1% |
| Collin Sexton PTS over 7.5 (8+) | DEN @ LAL | tab | 1.87 | 1.81 | 2.14 | 46.8% | 57.8% | 55.3% | +3.5% | -12.4% | 1.0% |
| Christian Braun PTS under 10.5 | DEN @ LAL | pointsbetau | 2.00 | 1.94 | 1.68 | 59.6% | 49.0% | 51.4% | +2.9% | +19.3% | 0.7% |
| Rui Hachimura PTS under 12.5 | DEN @ LAL | pointsbetau | 2.00 | 1.95 | 1.60 | 62.7% | 47.8% | 51.2% | +2.4% | +25.3% | 0.6% |
| Cameron Johnson PTS under 11.5 | DEN @ LAL | draftkings | 1.85 | 1.83 | 1.57 | 63.7% | 52.0% | 54.7% | +1.4% | +18.2% | 0.4% |
| Rui Hachimura 3PM under 1.5 | DEN @ LAL | draftkings | 2.43 | 2.40 | 1.90 | 52.7% | 38.5% | 41.7% | +1.2% | +28.0% | 0.2% |
| Quentin Grimes PTS over 9.5 (10+) | DEN @ LAL | betright | 1.98 | 1.97 | 1.75 | 57.2% | 49.0% | 50.8% | +0.7% | +13.3% | 0.2% |
| Austin Reaves PTS under 23.5 | DEN @ LAL | sportsbet | 1.96 | 1.95 | 1.72 | 58.3% | 49.1% | 51.2% | +0.4% | +14.3% | 0.1% |
| Luka Doncic PTS under 33.5 | DEN @ LAL | pointsbetau | 2.00 | 1.99 | 1.71 | 58.5% | 47.7% | 50.2% | +0.4% | +17.1% | 0.1% |
| DeMar DeRozan PTS over 7.5 (8+) | DEN @ LAL | sportsbet | 2.00 | 2.00 | 1.89 | 53.0% | 49.1% | 50.0% | +0.1% | +6.1% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 32.7<br><sub>32,33,39,39,26</sub> | 20.1<br><sub>31,20,33,29,15</sub> | 23.5 · 23.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>5,2,5,7,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.8<br><sub>4,2,10,10,5</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>5,2,4,3,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 2.3 | 29.6 |
| Nikola Jokic | 99% | 32.6<br><sub>30,34,39,37,29</sub> | 20.7<br><sub>19,30,29,18,13</sub> | 24.5 · 23.5<br><sub>o 45% · u 55%</sub> | 9.3<br><sub>5,5,11,4,8</sub> | 10.5<br><sub>o 46% · u 54%</sub> | 8.3<br><sub>10,6,9,7,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.2<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.5 | 0.6 | 3.4 | 38.3 |
| Christian Braun | 99% | 27.7<br><sub>29,32,33,33,19</sub> | 10.0<br><sub>19,9,6,9,4</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>2,7,3,5,4</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.4<br><sub>2,1,3,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>3,1,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.0 |
| Rui Hachimura | 99% | 26.0<br><sub>-,-,-,33,22</sub> | 11.5<br><sub>-,-,-,9,23</sub> | 12.5 · 13.5<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>-,-,-,6,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>-,-,-,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,1,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.3 | 1.0 | 17.2 |
| Cameron Johnson | 99% | 25.0<br><sub>23,26,27,29,20</sub> | 10.4<br><sub>13,9,8,14,12</sub> | 11.5 · 11.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>5,3,3,5,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.0<br><sub>8,2,1,0,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.2 | 1.0 | 15.5 |
| Derrick Jones Jr. | 99% | 20.6<br><sub>-,-,-,21,18</sub> | 7.5<br><sub>-,-,-,12,9</sub> | 7.5 · 7.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>-,-,-,3,11</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>-,-,-,1,0</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.8 | 0.6 | 0.9 | 11.8 |
| DeMar DeRozan | 98% | 17.9<br><sub>21,22,21,13,17</sub> | 8.7<br><sub>9,17,12,4,9</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,4,4,4,4</sub> |  | 2.2<br><sub>4,1,4,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.6 | 0.2 | 1.0 | 12.8 |
| Kris Dunn | 99% | 17.2<br><sub>-,-,-,16,20</sub> | 4.5<br><sub>-,-,-,5,4</sub> | 3.5 · 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>-,-,-,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>-,-,-,2,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>-,-,-,1,1</sub> |  | 1.3 | 0.2 | 1.0 | 9.6 |
| Julian Strawther | 93% | 14.0<br><sub>16,16,22,9,17</sub> | 6.7<br><sub>17,10,10,0,13</sub> |  | 1.9<br><sub>5,1,1,2,3</sub> |  | 1.2<br><sub>1,4,2,1,1</sub> |  | 0.8<br><sub>2,0,2,0,1</sub> |  | 0.4 | 0.1 | 0.8 | 9.8 |
| Marvin Bagley III | 99% | 14.0<br><sub>15,14,20,11,19</sub> | 7.0<br><sub>8,10,6,6,13</sub> |  | 3.8<br><sub>2,1,5,2,6</sub> |  | 0.6<br><sub>0,2,0,0,1</sub> |  | 0.3<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 11.4 |
| Spencer Jones | 80% | 10.9<br><sub>-,-,-,-,9</sub> | 2.7<br><sub>-,-,-,-,6</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,2</sub> |  | 0.2 | 0.2 | 0.5 | 4.6 |
| Ryan Nembhard | 76% | 9.0<br><sub>16,15,9,-,9</sub> | 2.9<br><sub>5,5,0,-,2</sub> |  | 0.9<br><sub>0,2,2,-,0</sub> |  | 1.9<br><sub>3,3,2,-,4</sub> |  | 0.1<br><sub>1,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.7 | 5.8 |
| Bryce Hopkins | 52% | 7.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.7 |
| Alpha Diallo | 52% | 6.2<br><sub>3,-,-,-,9</sub> | 2.1<br><sub>0,-,-,-,3</sub> |  | 1.0<br><sub>1,-,-,-,2</sub> |  | 0.4<br><sub>0,-,-,-,0</sub> |  | 0.1<br><sub>0,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.5 |
| Tyus Jones | 52% | 6.1<br><sub>3,-,-,-,5</sub> | 1.6<br><sub>0,-,-,-,0</sub> |  | 0.6<br><sub>0,-,-,-,2</sub> |  | 1.1<br><sub>0,-,-,-,1</sub> |  | 0.1<br><sub>0,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.3 |
| DaRon Holmes II | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.0 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.3<br><sub>-,35,37,-,36</sub> | 32.4<br><sub>-,42,42,-,39</sub> | 33.5 · 34.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>-,4,7,-,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>-,4,11,-,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>-,8,6,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8 | 0.5 | 4.0 | 47.9 |
| Austin Reaves | 99% | 35.9<br><sub>36,39,38,36,37</sub> | 22.7<br><sub>31,35,35,27,16</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,10,7,4,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>10,4,8,8,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,5,6,4,0</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.4 | 2.8 | 33.0 |
| Walker Kessler | 99% | 31.1<br><sub>34,34,30,35,34</sub> | 11.7<br><sub>10,7,12,12,17</sub> | 12.5 · 11.5<br><sub>o 46% · u 54%</sub> | 11.5<br><sub>10,12,8,13,20</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>2,4,3,0,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.0 | 1.4 | 25.3 |
| Jake LaRavia | 99% | 26.7<br><sub>29,28,34,37,33</sub> | 8.0<br><sub>15,6,11,13,9</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>8,4,2,2,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,4,3,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.9<br><sub>2,0,2,2,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.3 | 0.5 | 0.9 | 14.2 |
| Quentin Grimes | 99% | 26.4<br><sub>40,32,31,37,20</sub> | 11.1<br><sub>19,14,9,25,3</sub> | 8.5 · 9.5<br><sub>o 51% · u 49%</sub> | 3.0<br><sub>8,4,2,3,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>5,1,3,7,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>5,3,3,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 1.3 | 16.9 |
| Ziaire Williams | 99% | 19.0<br><sub>17,13,20,32,23</sub> | 7.2<br><sub>4,3,3,14,5</sub> | 5.5 · 6.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>3,3,1,6,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,0,0,3,1</sub> |  | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.9 | 0.2 | 0.6 | 10.6 |
| Matisse Thybulle | 99% | 18.6<br><sub>27,25,6,-,23</sub> | 5.3<br><sub>9,0,0,-,3</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>2,4,0,-,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,2,0,-,3</sub> |  | 0.7<br><sub>1,0,0,-,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.7 | 0.5 | 0.6 | 8.4 |
| Collin Sexton | 99% | 14.3<br><sub>18,11,17,23,12</sub> | 7.9<br><sub>9,6,8,14,10</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>1,1,3,2,1</sub> |  | 1.8<br><sub>4,1,2,4,1</sub> |  | 0.8<br><sub>3,0,1,0,2</sub> |  | 0.5 | 0.1 | 1.1 | 11.3 |
| Sandro Mamukelashvili | 99% | 13.8<br><sub>22,17,9,19,11</sub> | 6.1<br><sub>9,4,0,6,5</sub> |  | 2.9<br><sub>3,0,2,6,2</sub> |  | 1.0<br><sub>1,3,1,2,0</sub> |  | 0.7<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.3 | 0.5 | 10.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jarred Vanderbilt | 67% | 8.2<br><sub>4,-,-,11,11</sub> | 2.0<br><sub>2,-,-,0,2</sub> |  | 2.5<br><sub>3,-,-,5,4</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.1 | 0.3 | 5.2 |
| Carson Cooper | 35% | 6.8<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Kevon Looney | 8% | 6.7<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.6 |
| Adou Thiero | 80% | 6.6<br><sub>11,8,19,-,-</sub> | 2.2<br><sub>3,4,11,-,-</sub> |  | 1.4<br><sub>1,1,1,-,-</sub> |  | 0.5<br><sub>1,0,1,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.1 |
| Cameron Carr | 38% | 5.9<br><sub>-,-,-,8,-</sub> | 2.6<br><sub>-,-,-,3,-</sub> |  | 0.8<br><sub>-,-,-,2,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Jaden Hardy | 8% | 5.8<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.2 |
| Bronny James | 30% | 5.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 2.3 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |

</details>


### DAL @ SAC
Out: Leaky Black (SAC), Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Kyrie Irving (DAL), Dereck Lively II (DAL), Naji Marshall (DAL), P.J. Washington (DAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Morez Johnson Jr. PTS under 11.5 | DAL @ SAC | draftkings | 2.01 | 1.93 | 1.76 | 56.7% | 50.4% | 51.9% | +4.3% | +14.0% | 1.1% |
| Daniel Gafford PTS over 11.5 (12+) | DAL @ SAC | pointsbetau | 1.90 | 1.85 | 1.56 | 64.3% | 51.1% | 54.0% | +2.7% | +22.1% | 0.8% |
| Precious Achiuwa PTS under 11.5 | DAL @ SAC | draftkings | 1.97 | 1.94 | 1.77 | 56.3% | 50.0% | 51.5% | +1.5% | +11.0% | 0.4% |
| Daniel Gafford BLK over 1.5 (2+) | DAL @ SAC | draftkings | 2.50 | 2.48 | 2.00 | 50.0% | 37.5% | 40.3% | +0.7% | +24.9% | 0.1% |

<details><summary>DAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cooper Flagg | 99% | 36.9<br><sub>38,41,39,33,37</sub> | 31.3<br><sub>35,35,19,48,29</sub> | 30.5 · 29.5<br><sub>o 50% · u 50%</sub> | 7.3<br><sub>7,7,13,7,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.1<br><sub>11,13,13,8,7</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>2,1,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.8 | 1.3 | 3.7 | 46.6 |
| Daniel Gafford | 99% | 29.7<br><sub>29,30,27,20,33</sub> | 14.6<br><sub>16,9,18,7,13</sub> | 12.5 · 11.5<br><sub>o 51% · u 49%</sub> | 8.4<br><sub>11,7,8,5,13</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,3,0,0,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.5<br><sub>1,0,0,1,1</sub> | 0.5<br><sub>o 32% · u 68%</sub> | 1.1 | 1.7 | 1.5 | 25.3 |
| Zaccharie Risacher | 99% | 29.6<br><sub>28,26,22,33,29</sub> | 12.1<br><sub>18,13,12,15,20</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>2,3,3,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>0,1,1,2,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 1.0 | 1.1 | 18.3 |
| Morez Johnson Jr. | 99% | 28.7<br><sub>22,30,8,35,31</sub> | 11.3<br><sub>2,12,3,14,16</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 6.6<br><sub>8,9,2,9,13</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>1,1,1,5,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.6 | 1.4 | 20.6 |
| Caleb Martin | 99% | 28.1<br><sub>28,36,24,28,26</sub> | 8.8<br><sub>4,11,2,7,16</sub> | 8.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>2,4,3,3,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.1<br><sub>4,2,3,5,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,2,0,1,4</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 1.1 | 15.9 |
| Santi Aldama | 99% | 25.9<br><sub>15,15,39,25,19</sub> | 12.4<br><sub>3,10,23,7,6</sub> | 12.5 · 10.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>1,1,9,8,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,0,5,4,3</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 1.4<br><sub>0,1,3,1,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.6 | 1.2 | 20.4 |
| Max Christie | 99% | 25.2<br><sub>12,4,12,12,30</sub> | 10.9<br><sub>6,0,3,3,22</sub> |  | 2.8<br><sub>1,1,1,2,2</sub> |  | 1.5<br><sub>0,0,0,0,3</sub> |  | 1.9<br><sub>2,0,1,0,6</sub> |  | 0.6 | 0.4 | 0.9 | 15.2 |
| Walter Clayton Jr. | 99% | 20.9<br><sub>21,9,15,19,17</sub> | 9.0<br><sub>16,5,11,14,3</sub> |  | 2.3<br><sub>2,0,1,0,1</sub> |  | 3.4<br><sub>1,2,4,2,5</sub> |  | 1.3<br><sub>2,1,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 14.7 |
| Sergio de Larrea | 52% | 13.2<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Marcus Sasser | 52% | 13.2<br><sub>1,-,9,2,-</sub> | 5.2<br><sub>0,-,0,0,-</sub> |  | 1.1<br><sub>0,-,0,0,-</sub> |  | 1.6<br><sub>0,-,0,0,-</sub> |  | 0.6<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 7.9 |
| Moussa Cisse | 67% | 12.1<br><sub>1,-,19,10,5</sub> | 4.0<br><sub>2,-,2,3,0</sub> |  | 4.8<br><sub>0,-,9,6,5</sub> |  | 0.3<br><sub>0,-,0,1,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 9.2 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.3<br><sub>38,34,37,33,29</sub> | 23.2<br><sub>36,10,20,25,17</sub> | 23.5 · 23.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,3,3,3,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.9<br><sub>5,7,11,13,6</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>7,0,1,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.5 | 34.9 |
| De'Andre Hunter | 98% | 35.8<br><sub>34,33,36,38,27</sub> | 15.8<br><sub>14,14,12,18,18</sub> | 13.5 · 13.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>2,7,6,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 2.3<br><sub>3,4,2,3,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 2.0 | 23.3 |
| Zach LaVine | 96% | 32.1<br><sub>32,29,27,34,18</sub> | 18.8<br><sub>20,14,24,19,7</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>8,3,2,4,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.7<br><sub>3,2,0,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>3,4,5,3,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 2.0 | 25.1 |
| Domantas Sabonis | 99% | 31.9<br><sub>19,21,37,36,22</sub> | 15.0<br><sub>6,12,22,20,9</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 13.4<br><sub>7,10,19,15,9</sub> | 11.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>1,2,3,3,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.8 | 0.4 | 2.6 | 33.1 |
| Precious Achiuwa | 99% | 28.3<br><sub>25,17,37,34,24</sub> | 11.4<br><sub>8,12,21,8,7</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>6,8,11,5,2</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>0,1,2,1,3</sub> |  | 0.4<br><sub>0,0,1,0,1</sub> |  | 1.0 | 0.9 | 1.2 | 20.3 |
| Maxime Raynaud | 98% | 20.2<br><sub>24,23,11,12,21</sub> | 9.4<br><sub>16,10,6,4,9</sub> |  | 5.9<br><sub>6,9,4,4,7</sub> |  | 1.6<br><sub>5,0,2,1,4</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.4 | 1.1 | 16.9 |
| Emanuel Sharp | 99% | 19.0<br><sub>19,19,13,13,26</sub> | 5.6<br><sub>2,7,3,2,3</sub> |  | 1.8<br><sub>1,1,4,2,2</sub> |  | 1.1<br><sub>1,1,0,2,1</sub> |  | 0.8<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.3 | 0.7 | 8.4 |
| Malik Monk | 88% | 16.1<br><sub>8,19,11,10,19</sub> | 8.2<br><sub>0,12,7,6,12</sub> |  | 1.6<br><sub>0,2,2,0,1</sub> |  | 2.8<br><sub>0,2,3,0,4</sub> |  | 1.1<br><sub>0,1,1,2,1</sub> |  | 0.5 | 0.2 | 1.2 | 12.6 |
| Gabe Vincent | 96% | 14.1<br><sub>15,16,11,13,15</sub> | 5.0<br><sub>0,8,0,5,8</sub> |  | 1.1<br><sub>4,0,0,2,1</sub> |  | 1.4<br><sub>1,2,2,1,1</sub> |  | 0.7<br><sub>0,1,0,1,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.5 |
| Dylan Cardwell | 80% | 13.2<br><sub>5,4,-,5,15</sub> | 3.7<br><sub>2,0,-,0,10</sub> |  | 4.8<br><sub>0,1,-,4,9</sub> |  | 0.8<br><sub>0,0,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.6 | 9.2 |
| Daeqwon Plowden | 67% | 11.7<br><sub>2,7,-,2,10</sub> | 4.4<br><sub>5,3,-,0,1</sub> |  | 1.4<br><sub>1,0,-,0,2</sub> |  | 0.6<br><sub>0,1,-,0,1</sub> |  | 0.6<br><sub>0,1,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.3 |
| Alex Karaban | 52% | 9.3<br><sub>-,3,-,-,-</sub> | 1.0<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 2.8 |

</details>


### GSW @ LAC
Out: Bradley Beal (LAC), Isaiah Jackson (LAC), Keaton Wagler (LAC), Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephen Curry PTS under 26.5 | GSW @ LAC | tab | 1.87 | 1.84 | 1.60 | 62.5% | 51.9% | 54.3% | +1.5% | +16.8% | 0.4% |
| Yaxel Lendeborg PTS under 17.5 | GSW @ LAC | sportsbet | 2.00 | 1.97 | 1.65 | 60.6% | 47.8% | 50.7% | +1.4% | +21.3% | 0.4% |
| Darius Garland PTS over 19.5 (20+) | GSW @ LAC | draftkings | 2.04 | 2.02 | 2.04 | 49.0% | 49.8% | 49.6% | +1.2% | -0.1% | 0.3% |
| Brandin Podziemski PTS under 15.5 | GSW @ LAC | tab | 1.95 | 1.95 | 1.81 | 55.2% | 50.2% | 51.3% | +0.2% | +7.8% | 0.1% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.0<br><sub>30,31,37,34,33</sub> | 15.5<br><sub>4,26,14,15,29</sub> | 15.5 · 14.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,4,6,5,4</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 4.1<br><sub>5,4,4,3,11</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>1,2,2,3,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 1.8 | 24.3 |
| Yaxel Lendeborg | 100% | 30.3<br><sub>33,29,29,34,33</sub> | 16.5<br><sub>12,15,6,26,13</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>8,5,2,6,4</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>3,4,6,4,6</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,1,0,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.6 | 2.5 | 27.1 |
| Stephen Curry | 100% | 29.0<br><sub>33,-,34,31,-</sub> | 24.5<br><sub>40,-,19,31,-</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,-,7,2,-</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,-,7,6,-</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 4.1<br><sub>8,-,2,6,-</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.3 | 2.5 | 32.6 |
| Gui Santos | 100% | 24.1<br><sub>22,25,27,24,27</sub> | 10.1<br><sub>6,16,12,2,18</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,2,4,5,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>3,2,2,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>0,2,0,0,4</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.3 | 1.4 | 16.9 |
| Draymond Green | 100% | 23.3<br><sub>32,25,-,-,-</sub> | 5.1<br><sub>10,0,-,-,-</sub> | 4.5 · 4.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>4,2,-,-,-</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>7,5,-,-,-</sub> | 6.5<br><sub>o 41% · u 59%</sub> | 0.6<br><sub>1,0,-,-,-</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.5 | 2.2 | 14.2 |
| Charles Bassey | 99% | 21.8<br><sub>15,19,24,29,30</sub> | 10.1<br><sub>5,4,8,13,13</sub> |  | 8.1<br><sub>2,6,4,13,13</sub> |  | 1.4<br><sub>1,2,4,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.3 | 19.6 |
| Will Richard | 86% | 17.3<br><sub>-,21,13,16,25</sub> | 5.2<br><sub>-,6,12,3,15</sub> |  | 2.2<br><sub>-,3,1,6,2</sub> |  | 1.0<br><sub>-,0,1,0,1</sub> |  | 0.6<br><sub>-,0,4,1,1</sub> |  | 0.8 | 0.2 | 0.7 | 8.5 |
| Brandon Williams | 98% | 16.5<br><sub>15,17,18,19,16</sub> | 9.9<br><sub>22,11,12,11,4</sub> |  | 2.0<br><sub>1,3,0,3,1</sub> |  | 2.3<br><sub>0,1,2,2,3</sub> |  | 0.7<br><sub>3,1,0,0,0</sub> |  | 0.7 | 0.3 | 1.4 | 14.2 |
| Gary Payton II | 98% | 15.1<br><sub>14,17,24,19,13</sub> | 5.9<br><sub>4,4,18,11,4</sub> |  | 2.8<br><sub>1,4,3,7,3</sub> |  | 1.3<br><sub>3,1,3,5,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.2 | 0.8 | 9.9 |
| Georges Niang | 99% | 14.3<br><sub>16,14,14,17,15</sub> | 5.7<br><sub>7,2,2,2,11</sub> |  | 2.0<br><sub>1,3,1,1,2</sub> |  | 1.1<br><sub>2,0,3,3,3</sub> |  | 0.8<br><sub>1,0,0,0,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.8 |
| Al Horford | 99% | 13.1<br><sub>5,15,22,18,-</sub> | 4.2<br><sub>0,5,9,2,-</sub> |  | 2.8<br><sub>0,0,6,3,-</sub> |  | 1.4<br><sub>0,1,4,1,-</sub> |  | 0.5<br><sub>0,1,3,0,-</sub> |  | 0.3 | 0.6 | 0.4 | 8.5 |
| LJ Cryer | 52% | 11.6<br><sub>-,15,-,-,15</sub> | 5.5<br><sub>-,10,-,-,5</sub> |  | 1.0<br><sub>-,4,-,-,2</sub> |  | 1.1<br><sub>-,0,-,-,1</sub> |  | 0.9<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.1 | 0.5 | 7.7 |
| Graham Ike | 64% | 8.5<br><sub>-,6,-,-,18</sub> | 3.3<br><sub>-,1,-,-,4</sub> |  | 1.9<br><sub>-,1,-,-,2</sub> |  | 1.2<br><sub>-,2,-,-,4</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.4 |
| Malevy Leons | 52% | 7.2<br><sub>-,7,-,-,14</sub> | 2.2<br><sub>-,6,-,-,2</sub> |  | 1.4<br><sub>-,0,-,-,3</sub> |  | 0.5<br><sub>-,1,-,-,0</sub> |  | 0.1<br><sub>-,1,-,-,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 100% | 33.6<br><sub>38,23,27,37,-</sub> | 20.3<br><sub>28,10,16,18,-</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>4,1,2,3,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 8.0<br><sub>7,6,7,13,-</sub> | 6.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>1,2,2,1,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.2 | 3.5 | 30.9 |
| Brandon Ingram | 100% | 30.6<br><sub>41,26,9,30,24</sub> | 18.2<br><sub>22,12,5,22,6</sub> | 19.5 · 19.5<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>6,4,4,3,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>6,1,3,2,0</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>1,1,0,3,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.9 | 0.7 | 2.7 | 27.1 |
| Aaron Gordon | 100% | 28.2<br><sub>-,-,-,-,23</sub> | 11.7<br><sub>-,-,-,-,13</sub> | 13.5 · 13.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>-,-,-,-,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.9 | 0.5 | 1.4 | 19.8 |
| Max Strus | 99% | 27.9<br><sub>24,20,26,36,20</sub> | 9.5<br><sub>3,3,8,25,5</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>9,3,2,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>1,0,2,2,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,1,2,7,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.1 | 1.3 | 16.8 |
| Baba Miller | 100% | 26.6<br><sub>-,16,31,26,23</sub> | 11.6<br><sub>-,4,7,15,7</sub> | 7.5 · –<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>-,2,5,9,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>-,1,3,3,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7<br><sub>-,0,1,0,0</sub> |  | 1.0 | 0.7 | 1.7 | 19.1 |
| Brook Lopez | 99% | 25.8<br><sub>27,22,18,28,20</sub> | 12.3<br><sub>0,7,9,21,12</sub> | 10.5 · 10.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,3,2,8,0</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>2,0,2,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>0,1,3,3,4</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 1.0 | 1.1 | 19.0 |
| Yanic Konan Niederhauser | 100% | 25.3<br><sub>-,-,20,-,20</sub> | 9.1<br><sub>-,-,9,-,10</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>-,-,7,-,6</sub> |  | 0.8<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,1</sub> |  | 0.6 | 1.3 | 1.7 | 16.1 |
| Kobe Sanders | 96% | 22.5<br><sub>14,24,26,29,19</sub> | 8.1<br><sub>6,9,6,9,4</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,3,2,0,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>1,2,0,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2<br><sub>2,3,0,1,0</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 1.1 | 12.4 |
| Gradey Dick | 67% | 17.7<br><sub>-,9,18,17,19</sub> | 7.2<br><sub>-,9,5,5,2</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>-,2,0,6,11</sub> |  | 1.1<br><sub>-,0,0,2,3</sub> |  | 0.7<br><sub>-,1,1,1,0</sub> |  | 0.7 | 0.1 | 0.8 | 11.5 |
| Jalen Pickett | 48% | 16.7<br><sub>-,-,12,-,23</sub> | 5.7<br><sub>-,-,8,-,5</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 2.9<br><sub>-,-,3,-,5</sub> |  | 0.8<br><sub>-,-,2,-,1</sub> |  | 0.4 | 0.1 | 0.9 | 10.5 |
| Cam Christie | 58% | 11.4<br><sub>-,-,15,-,9</sub> | 4.5<br><sub>-,-,7,-,11</sub> |  | 1.6<br><sub>-,-,1,-,3</sub> |  | 0.9<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,1,-,3</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Nick Martinelli | 63% | 11.2<br><sub>-,3,11,-,9</sub> | 4.5<br><sub>-,0,4,-,6</sub> |  | 2.7<br><sub>-,1,5,-,1</sub> |  | 0.9<br><sub>-,0,3,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 8.2 |
| Zeke Nnaji | 47% | 9.8<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.4 | 0.5 | 5.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-23/`._
