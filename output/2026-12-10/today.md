# NBA model · Thu 10 Dec 2026 (US date)

Updated **Fri 11 Dec, 01:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-10/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. PA over 34.5 (35+) | MIN @ SAC | draftkings | 19.40 | 16.34 | 9.39 | 10.7% | 4.8% | 6.1% | +18.8% | +106.6% | 0.3% |
| Trey Lyles REB over 9.5 (10+) | MIN @ SAC | draftkings | 12.00 | 10.18 | 5.94 | 16.8% | 7.8% | 9.8% | +17.8% | +102.0% | 0.4% |
| Kevin Durant AST over 7.5 (8+) | HOU @ LAC | draftkings | 18.20 | 15.65 | 9.31 | 10.7% | 5.1% | 6.4% | +16.3% | +95.5% | 0.2% |
| Terrence Shannon Jr. PA over 29.5 (30+) | MIN @ SAC | draftkings | 8.70 | 7.54 | 4.54 | 22.0% | 10.7% | 13.3% | +15.5% | +91.7% | 0.5% |
| Trey Lyles REB over 11.5 (12+) | MIN @ SAC | draftkings | 28.00 | 24.45 | 14.91 | 6.7% | 3.3% | 4.1% | +14.6% | +87.8% | 0.1% |
| Terrence Shannon Jr. PR over 34.5 (35+) | MIN @ SAC | draftkings | 16.80 | 14.95 | 9.44 | 10.6% | 5.6% | 6.7% | +12.4% | +78.0% | 0.2% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAC | draftkings | 19.00 | 17.21 | 11.25 | 8.9% | 4.9% | 5.8% | +10.4% | +68.9% | 0.1% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAC | draftkings | 5.54 | 5.03 | 3.30 | 30.3% | 16.9% | 19.9% | +10.2% | +68.0% | 0.6% |
| Bones Hyland AST over 9.5 (10+) | MIN @ SAC | draftkings | 22.00 | 20.04 | 13.26 | 7.5% | 4.2% | 5.0% | +9.7% | +65.9% | 0.1% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAC | draftkings | 15.00 | 13.68 | 9.05 | 11.1% | 6.2% | 7.3% | +9.7% | +65.8% | 0.2% |
| Bones Hyland AST over 7.5 (8+) | MIN @ SAC | draftkings | 8.10 | 7.40 | 4.90 | 20.4% | 11.5% | 13.5% | +9.5% | +65.2% | 0.3% |
| Terrence Shannon Jr. PR over 29.5 (30+) | MIN @ SAC | draftkings | 7.50 | 6.85 | 4.55 | 22.0% | 12.5% | 14.6% | +9.5% | +65.0% | 0.4% |
| Amen Thompson AST over 7.5 (8+) | HOU @ LAC | draftkings | 21.00 | 19.34 | 13.08 | 7.6% | 4.5% | 5.2% | +8.5% | +60.6% | 0.1% |
| Jaden McDaniels PTS over 34.5 (35+) | MIN @ SAC | draftkings | 27.00 | 25.13 | 17.30 | 5.8% | 3.5% | 4.0% | +7.5% | +56.1% | 0.1% |
| Domantas Sabonis REB over 17.5 (18+) | MIN @ SAC | draftkings | 12.00 | 11.25 | 7.88 | 12.7% | 7.8% | 8.9% | +6.7% | +52.3% | 0.1% |
| Amen Thompson AST over 5.5 (6+) | HOU @ LAC | draftkings | 6.22 | 5.83 | 4.09 | 24.5% | 15.0% | 17.1% | +6.6% | +52.1% | 0.3% |
| Jaden McDaniels PR over 39.5 (40+) | MIN @ SAC | draftkings | 16.40 | 15.43 | 10.91 | 9.2% | 5.7% | 6.5% | +6.2% | +50.3% | 0.1% |
| Jaden McDaniels PTS over 29.5 (30+) | MIN @ SAC | draftkings | 11.60 | 10.93 | 7.72 | 13.0% | 8.1% | 9.2% | +6.2% | +50.2% | 0.1% |
| Kevin Durant PA over 34.5 (35+) | HOU @ LAC | draftkings | 8.40 | 7.94 | 5.66 | 17.7% | 11.1% | 12.6% | +5.8% | +48.4% | 0.2% |
| Walker Kessler REB over 17.5 (18+) | UTA @ LAL | draftkings | 9.90 | 9.37 | 6.69 | 14.9% | 9.4% | 10.7% | +5.7% | +47.9% | 0.2% |
| Nikola Jokic AST over 15.5 (16+) | DEN @ GSW | draftkings | 16.40 | 15.55 | 11.15 | 9.0% | 5.7% | 6.4% | +5.5% | +47.0% | 0.1% |
| Jonathan Kuminga PRA over 39.5 (40+) | MIN @ SAC | draftkings | 15.40 | 14.62 | 10.51 | 9.5% | 6.1% | 6.8% | +5.3% | +46.5% | 0.1% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ LAC | draftkings | 6.92 | 6.58 | 4.76 | 21.0% | 13.5% | 15.2% | +5.1% | +45.5% | 0.2% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ LAC | draftkings | 26.00 | 24.75 | 17.92 | 5.6% | 3.6% | 4.0% | +5.0% | +45.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. PA over 24.5 (25+) | MIN @ SAC | draftkings | 3.75 | 3.53 | 2.49 | 40.1% | 24.9% | 28.3% | +6.2% | +50.4% | 0.6% |
| Jusuf Nurkic AST under 5.5 | UTA @ LAL | draftkings | 1.94 | 1.84 | 1.32 | 75.7% | 48.1% | 54.3% | +5.5% | +47.1% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ GSW | Fri 11 Dec 14:00 | 113.7–114.4 | DEN 48% | 2.07 / 1.94 | GSW -1.5 | 228.5 | GSW +2.5 covers 58%; o233.5 38% |
| UTA @ LAL | Fri 11 Dec 14:00 | 109.3–117.5 | UTA 28% | 3.55 / 1.39 | LAL -8.5 | 226.5 | LAL -5.5 covers 58%; o224.5 54% |
| MIN @ SAC | Fri 11 Dec 14:00 | 117.6–108.2 | MIN 75% | 1.33 / 4.00 | SAC +9.5 | 225.5 | SAC +10.5 covers 53%; o216.5 69% |
| HOU @ LAC | Fri 11 Dec 14:30 | 113.6–108.5 | HOU 64% | 1.56 / 2.79 | LAC +5.5 | 221.5 | LAC +9.5 covers 62%; o220.5 53% |

### DEN @ GSW
Out: Jimmy Butler III (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski PTS under 15.5 | DEN @ GSW | tab | 1.95 | 1.91 | 1.75 | 57.2% | 51.0% | 52.4% | +2.3% | +11.6% | 0.6% |
| Yaxel Lendeborg PTS under 18.5 | DEN @ GSW | sportsbet | 1.91 | 1.87 | 1.60 | 62.4% | 50.9% | 53.5% | +2.1% | +19.0% | 0.6% |
| Gui Santos PTS under 8.5 | DEN @ GSW | tab | 1.95 | 1.91 | 1.61 | 62.0% | 49.4% | 52.2% | +2.0% | +21.0% | 0.5% |
| Cameron Johnson PTS over 11.5 (12+) | DEN @ GSW | sportsbet | 1.96 | 1.94 | 1.96 | 51.1% | 51.8% | 51.7% | +1.3% | +0.2% | 0.3% |
| Stephen Curry PTS under 24.5 | DEN @ GSW | pointsbetau | 1.90 | 1.90 | 1.61 | 62.3% | 50.0% | 52.8% | +0.3% | +18.4% | 0.1% |
| De'Anthony Melton PTS under 8.5 | DEN @ GSW | tab | 1.95 | 1.95 | 1.96 | 51.0% | 51.3% | 51.2% | +0.0% | -0.5% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 37.2<br><sub>36,39,36,39,35</sub> | 24.8<br><sub>17,24,28,18,30</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>9,8,18,13,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 10.1<br><sub>15,4,5,11,10</sub> | 9.5<br><sub>o 49% · u 51%</sub> | 1.5<br><sub>2,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 3.6 | 47.2 |
| Jamal Murray | 99% | 36.4<br><sub>35,34,-,36,31</sub> | 23.7<br><sub>36,18,-,39,15</sub> | 22.5 · 22.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,3,-,3,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.8<br><sub>1,4,-,3,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>3,0,-,7,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.6 | 2.5 | 33.9 |
| Christian Braun | 99% | 33.2<br><sub>32,31,-,34,34</sub> | 12.2<br><sub>20,11,-,7,7</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>8,5,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,4,-,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>2,1,-,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 1.0 | 19.6 |
| Aaron Gordon | 99% | 29.7<br><sub>28,31,-,21,31</sub> | 12.2<br><sub>8,13,-,3,9</sub> | 11.5 · 10.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>6,5,-,2,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>4,0,-,2,4</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,1,-,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.6 | 0.5 | 1.3 | 20.1 |
| Cameron Johnson | 99% | 29.5<br><sub>28,27,36,31,18</sub> | 12.4<br><sub>14,10,18,11,3</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>2,3,3,3,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>3,3,1,3,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,1,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.3 | 1.2 | 18.6 |
| DeMar DeRozan | 98% | 21.5<br><sub>22,21,-,10,30</sub> | 10.4<br><sub>10,6,-,6,19</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,2,-,0,5</sub> |  | 2.4<br><sub>0,2,-,0,2</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.2 | 1.1 | 15.0 |
| Trevon Brazile | 99% | 16.2<br><sub>4,8,28,16,17</sub> | 4.5<br><sub>0,2,7,5,5</sub> |  | 3.7<br><sub>0,4,11,2,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.4 | 0.5 | 8.7 |
| Julian Strawther | 83% | 15.6<br><sub>15,17,28,17,14</sub> | 7.1<br><sub>5,12,16,4,7</sub> | 6.5 · 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,1,1,4,6</sub> |  | 1.2<br><sub>2,2,4,1,2</sub> |  | 0.9<br><sub>1,1,4,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.1 | 0.7 | 10.4 |
| Marvin Bagley III | 99% | 14.4<br><sub>12,9,27,8,13</sub> | 6.7<br><sub>6,7,5,2,9</sub> |  | 4.3<br><sub>5,3,7,2,4</sub> |  | 0.7<br><sub>1,1,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,1</sub> |  | 0.4 | 0.5 | 0.7 | 11.7 |
| Ryan Nembhard | 72% | 13.6<br><sub>10,11,35,15,17</sub> | 4.8<br><sub>2,2,9,4,11</sub> |  | 1.4<br><sub>0,1,3,1,1</sub> |  | 2.5<br><sub>3,2,8,2,3</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.2 | 0.9 | 8.6 |
| Tyus Jones | 52% | 7.6<br><sub>-,-,11,-,-</sub> | 1.8<br><sub>-,-,2,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.9 |
| Alpha Diallo | 52% | 7.3<br><sub>-,-,9,9,-</sub> | 2.5<br><sub>-,-,2,2,-</sub> |  | 1.2<br><sub>-,-,0,2,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.2 |
| Zeke Nnaji | 48% | 6.6<br><sub>-,-,3,4,-</sub> | 2.3<br><sub>-,-,0,2,-</sub> |  | 1.4<br><sub>-,-,0,1,-</sub> |  | 0.4<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 4.0 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 31.5<br><sub>32,35,34,36,37</sub> | 15.1<br><sub>13,16,24,21,12</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>2,4,2,3,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>6,4,2,5,1</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,3,5,3,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.3 | 1.4 | 23.5 |
| Yaxel Lendeborg | 99% | 30.5<br><sub>31,30,38,34,26</sub> | 17.1<br><sub>15,18,26,22,8</sub> | 18.5 · 18.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>8,7,8,8,9</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>2,2,6,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,1,3,4,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.7 | 2.8 | 27.8 |
| Stephen Curry | 98% | 26.1<br><sub>-,-,-,-,31</sub> | 22.7<br><sub>-,-,-,-,47</sub> | 25.5 · 25.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>-,-,-,-,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>-,-,-,-,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 3.5<br><sub>-,-,-,-,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.3 | 1.9 | 30.0 |
| Draymond Green | 98% | 23.6<br><sub>26,27,26,24,26</sub> | 5.4<br><sub>6,3,6,7,5</sub> | 4.5 · 4.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>4,5,5,0,10</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>11,2,2,1,9</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>2,0,2,1,0</sub> |  | 0.9 | 0.5 | 1.8 | 15.1 |
| De'Anthony Melton | 99% | 21.0<br><sub>27,27,30,24,22</sub> | 9.2<br><sub>24,17,3,13,6</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,7,6,1,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.8<br><sub>7,3,9,3,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>8,5,1,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.4 | 1.4 | 15.3 |
| Gui Santos | 98% | 16.8<br><sub>24,8,17,25,22</sub> | 7.8<br><sub>22,5,4,9,13</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>3,2,0,5,8</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.7<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>2,1,0,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.2 | 1.0 | 12.9 |
| Charles Bassey | 98% | 15.6<br><sub>22,23,23,22,18</sub> | 7.8<br><sub>10,12,17,7,14</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 6.2<br><sub>7,5,12,6,11</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.1 | 14.9 |
| Georges Niang | 99% | 15.6<br><sub>19,14,20,14,25</sub> | 6.7<br><sub>11,0,9,5,2</sub> |  | 2.3<br><sub>3,0,4,0,4</sub> |  | 1.0<br><sub>2,0,2,0,0</sub> |  | 1.1<br><sub>3,0,3,1,0</sub> |  | 0.3 | 0.1 | 0.6 | 10.0 |
| Brandon Williams | 93% | 14.3<br><sub>13,13,14,18,15</sub> | 8.9<br><sub>14,6,9,15,13</sub> |  | 1.9<br><sub>2,2,3,4,1</sub> |  | 2.5<br><sub>3,2,5,2,1</sub> |  | 0.5<br><sub>0,1,1,1,0</sub> |  | 0.6 | 0.2 | 1.2 | 13.4 |
| Al Horford | 99% | 11.3<br><sub>13,20,16,16,7</sub> | 3.9<br><sub>2,6,2,5,0</sub> |  | 2.5<br><sub>2,9,7,5,3</sub> |  | 1.3<br><sub>2,4,1,3,0</sub> |  | 0.5<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.6 | 0.3 | 7.7 |
| Will Richard | 99% | 11.3<br><sub>17,22,9,12,9</sub> | 3.6<br><sub>3,2,3,0,0</sub> |  | 1.4<br><sub>2,2,2,4,0</sub> |  | 0.8<br><sub>1,2,1,2,3</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.6 | 0.1 | 0.4 | 5.8 |
| Gary Payton II | 96% | 9.3<br><sub>17,17,12,14,-</sub> | 4.2<br><sub>9,7,2,6,-</sub> |  | 1.7<br><sub>3,3,1,2,-</sub> |  | 0.7<br><sub>1,2,1,0,-</sub> |  | 0.3<br><sub>1,1,0,0,-</sub> |  | 0.5 | 0.1 | 0.4 | 6.7 |
| LJ Cryer | 52% | 6.6<br><sub>-,2,-,-,-</sub> | 3.4<br><sub>-,2,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.8 |
| Graham Ike | 80% | 6.2<br><sub>-,-,-,-,2</sub> | 3.0<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.3 | 0.3 | 5.2 |
| Malevy Leons | 48% | 5.4<br><sub>-,2,-,-,-</sub> | 2.0<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.4 |

</details>


### UTA @ LAL
Out: Luka Doncic (LAL), Josh Green (UTA), Jaren Jackson Jr. (UTA), Svi Mykhailiuk (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Collin Sexton PTS under 13.5 | UTA @ LAL | tab | 1.95 | 1.90 | 1.64 | 60.8% | 50.1% | 52.5% | +2.5% | +18.7% | 0.7% |
| Keyonte George PTS under 19.5 | UTA @ LAL | tab | 1.87 | 1.86 | 1.68 | 59.7% | 52.1% | 53.8% | +0.6% | +11.5% | 0.2% |
| Collin Sexton AST under 2.5 | UTA @ LAL | draftkings | 2.17 | 2.16 | 1.75 | 57.0% | 43.1% | 46.2% | +0.2% | +23.8% | 0.1% |
| Jaxson Hayes PTS under 8.5 | UTA @ LAL | tab | 1.90 | 1.90 | 1.65 | 60.8% | 50.4% | 52.7% | +0.2% | +15.5% | 0.1% |
| Sandro Mamukelashvili PTS over 8.5 (9+) | UTA @ LAL | draftkings | 1.93 | 1.93 | 1.77 | 56.6% | 50.4% | 51.8% | +0.2% | +9.5% | 0.1% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 34.5<br><sub>38,39,40,40,36</sub> | 18.5<br><sub>25,32,18,19,22</sub> | 18.5 · 19.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>4,3,4,3,5</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>4,5,5,3,7</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>5,7,2,1,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 3.3 | 28.3 |
| Darryn Peterson | 99% | 31.9<br><sub>34,33,40,37,30</sub> | 15.4<br><sub>20,19,19,22,21</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,3,5,2,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.2<br><sub>3,2,4,3,6</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.6<br><sub>1,2,2,1,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.8 | 2.4 | 23.5 |
| Ace Bailey | 99% | 30.7<br><sub>24,34,34,38,32</sub> | 14.0<br><sub>8,18,26,13,23</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>3,6,6,8,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>1,3,0,4,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>1,4,3,1,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.8 | 1.9 | 21.1 |
| Lauri Markkanen | 98% | 28.2<br><sub>-,-,-,-,-</sub> | 17.3<br><sub>-,-,-,-,-</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 2.3<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.4 | 1.6 | 24.6 |
| Brice Sensabaugh | 99% | 23.9<br><sub>20,26,34,28,34</sub> | 12.8<br><sub>12,12,18,12,19</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,1,4,0,4</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>3,3,6,3,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,2,4,2,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.8 | 0.2 | 1.8 | 18.1 |
| Jaxson Hayes | 96% | 21.7<br><sub>22,20,28,25,26</sub> | 8.0<br><sub>12,1,6,16,18</sub> | 7.5 · 8.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>5,6,10,10,9</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>1,2,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 15.0 |
| Jusuf Nurkic | 91% | 19.8<br><sub>18,21,20,22,19</sub> | 7.8<br><sub>5,10,9,5,6</sub> | 6.5 · 7.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>6,13,7,4,8</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>11,13,9,2,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 0.5<br><sub>1,2,1,0,0</sub> |  | 0.9 | 0.4 | 1.7 | 19.3 |
| Isaiah Collier | 52% | 15.3<br><sub>-,-,-,-,18</sub> | 6.6<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,4</sub> |  | 3.9<br><sub>-,-,-,-,5</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.7 | 0.2 | 1.5 | 12.6 |
| Cam Thomas | 91% | 15.0<br><sub>-,-,16,19,14</sub> | 7.6<br><sub>-,-,5,17,4</sub> |  | 1.4<br><sub>-,-,1,0,2</sub> |  | 1.9<br><sub>-,-,2,2,3</sub> |  | 0.8<br><sub>-,-,1,2,1</sub> |  | 0.4 | 0.1 | 1.2 | 10.9 |
| Kyle Filipowski | 88% | 13.2<br><sub>21,14,9,13,16</sub> | 6.1<br><sub>6,4,8,0,10</sub> |  | 4.2<br><sub>6,7,5,4,7</sub> |  | 1.4<br><sub>5,2,0,0,0</sub> |  | 0.5<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.2 | 1.0 | 11.7 |
| Josh Okogie | 98% | 13.2<br><sub>12,20,16,17,13</sub> | 3.4<br><sub>1,8,3,5,2</sub> |  | 1.9<br><sub>0,2,2,3,0</sub> |  | 0.7<br><sub>0,0,1,1,3</sub> |  | 0.3<br><sub>0,1,1,1,0</sub> |  | 0.7 | 0.2 | 0.6 | 6.1 |
| Mo Bamba | 67% | 11.0<br><sub>-,4,-,-,3</sub> | 3.5<br><sub>-,2,-,-,0</sub> |  | 3.7<br><sub>-,2,-,-,0</sub> |  | 0.5<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3 | 0.6 | 0.5 | 7.7 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.3<br><sub>36,37,40,38,39</sub> | 29.0<br><sub>21,27,18,19,26</sub> | 29.5 · 29.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>8,8,0,4,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>1,6,4,4,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>5,3,3,2,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 3.3 | 39.8 |
| Walker Kessler | 99% | 32.7<br><sub>35,35,32,32,33</sub> | 13.9<br><sub>10,11,10,11,6</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 12.9<br><sub>13,16,12,10,11</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,2,1,0,6</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.1 | 1.8 | 29.1 |
| Quentin Grimes | 99% | 29.5<br><sub>26,24,22,32,21</sub> | 14.7<br><sub>9,7,6,14,14</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,1,1,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>1,0,4,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.8<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.8 | 21.6 |
| Jake LaRavia | 99% | 26.1<br><sub>34,26,25,19,21</sub> | 8.0<br><sub>10,5,5,2,11</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>3,6,7,4,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>0,2,2,2,1</sub> |  | 0.9<br><sub>2,1,1,0,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.3 | 0.5 | 1.2 | 14.8 |
| Matisse Thybulle | 99% | 24.2<br><sub>21,23,22,11,25</sub> | 8.2<br><sub>0,3,14,2,3</sub> | 7.5 · 7.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,2,4,1,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>2,0,0,0,2</sub> |  | 1.3<br><sub>0,1,2,0,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 2.3 | 0.8 | 1.1 | 12.4 |
| Ziaire Williams | 99% | 23.5<br><sub>16,20,17,25,26</sub> | 10.5<br><sub>0,5,7,20,17</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>2,4,5,4,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>3,0,0,1,2</sub> |  | 1.6<br><sub>0,1,1,5,5</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.3 | 0.9 | 15.1 |
| Sandro Mamukelashvili | 99% | 20.7<br><sub>13,16,28,17,14</sub> | 10.2<br><sub>3,1,17,7,6</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>4,2,6,2,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>0,2,2,1,0</sub> |  | 1.2<br><sub>1,0,5,1,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.5 | 0.9 | 16.8 |
| Collin Sexton | 99% | 18.4<br><sub>15,15,10,12,11</sub> | 12.7<br><sub>12,6,2,9,7</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>4,2,2,3,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>0,1,0,2,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,0,0,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.2 | 1.5 | 17.2 |
| Jarred Vanderbilt | 96% | 12.0<br><sub>6,9,8,9,9</sub> | 2.8<br><sub>0,0,0,0,0</sub> |  | 3.5<br><sub>1,1,3,3,0</sub> |  | 1.0<br><sub>0,0,0,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 7.3 |
| Cameron Carr | 48% | 9.1<br><sub>-,-,-,-,-</sub> | 3.9<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Kevon Looney | 23% | 9.1<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 3.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 5.9 |
| Carson Cooper | 35% | 8.6<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.9 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Adou Thiero | 58% | 8.0<br><sub>-,-,-,6,4</sub> | 2.4<br><sub>-,-,-,0,0</sub> |  | 1.9<br><sub>-,-,-,0,1</sub> |  | 0.7<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 4.9 |
| Jaden Hardy | 23% | 7.4<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Chris Manon | 52% | 6.3<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.6 |
| Bronny James | 38% | 5.8<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 2.5 |

</details>


### MIN @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Maxime Raynaud PTS over 6.5 (7+) | MIN @ SAC | unibet | 2.00 | 1.92 | 1.68 | 59.4% | 50.0% | 52.1% | +4.2% | +18.9% | 1.1% |
| Trey Lyles PTS over 8.5 (9+) | MIN @ SAC | pointsbetau | 2.00 | 1.95 | 1.65 | 60.7% | 48.6% | 51.3% | +2.6% | +21.3% | 0.7% |
| Terrence Shannon Jr. PTS over 16.5 (17+) | MIN @ SAC | pointsbetau | 2.00 | 1.96 | 1.66 | 60.2% | 48.4% | 51.0% | +2.0% | +20.3% | 0.5% |
| Bones Hyland PTS over 15.5 (16+) | MIN @ SAC | sportsbet | 1.91 | 1.88 | 1.57 | 63.8% | 50.0% | 53.1% | +1.4% | +21.9% | 0.4% |
| Terrence Shannon Jr. PTS over 15.5 (16+) | MIN @ SAC | ladbrokes_au | 1.83 | 1.82 | 1.53 | 65.3% | 52.1% | 55.1% | +1.0% | +19.8% | 0.3% |
| Bones Hyland AST over 4.5 (5+) | MIN @ SAC | draftkings | 2.11 | 2.10 | 1.70 | 58.8% | 44.5% | 47.7% | +0.7% | +24.0% | 0.1% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 76% | 35.6<br><sub>29,29,30,37,-</sub> | 20.4<br><sub>13,6,17,11,-</sub> | 17.5 · 17.5<br><sub>o 54% · u 46%</sub> | 6.6<br><sub>8,3,7,12,-</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>2,2,2,7,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>1,0,3,1,-</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5 | 0.9 | 2.1 | 30.8 |
| Jonathan Kuminga | 96% | 35.4<br><sub>40,32,35,34,38</sub> | 17.9<br><sub>19,14,20,16,21</sub> | 16.5 · 15.5<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>6,5,7,9,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>1,3,4,4,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 2.2 | 27.6 |
| Ayo Dosunmu | 99% | 35.2<br><sub>37,38,37,29,34</sub> | 21.1<br><sub>27,34,6,10,10</sub> | 18.5 · 18.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>4,6,4,2,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.5<br><sub>8,6,0,2,3</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>4,4,0,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 2.2 | 30.0 |
| Terrence Shannon Jr. | 99% | 33.0<br><sub>30,30,29,30,36</sub> | 19.4<br><sub>14,12,17,21,18</sub> | 15.5 · 16.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>6,4,1,2,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>4,4,2,1,5</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.1 | 1.8 | 27.3 |
| Rudy Gobert | 84% | 32.2<br><sub>35,26,29,-,32</sub> | 11.0<br><sub>13,15,13,-,9</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 11.5<br><sub>5,11,12,-,7</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>6,2,3,-,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.9 | 1.2 | 1.3 | 24.7 |
| Trey Lyles | 99% | 29.8<br><sub>23,21,24,20,36</sub> | 10.4<br><sub>5,9,11,5,17</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>3,6,9,3,10</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,2,3,0,0</sub> |  | 1.6<br><sub>1,1,3,1,3</sub> |  | 0.8 | 0.4 | 0.8 | 19.0 |
| Bones Hyland | 99% | 28.0<br><sub>28,24,22,25,28</sub> | 19.4<br><sub>16,15,16,32,17</sub> | 15.5 · 15.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>4,4,5,2,5</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>4,4,8,3,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>4,3,3,8,3</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.4 | 2.0 | 28.1 |
| Zyon Pullin | 80% | 14.1<br><sub>5,19,13,16,9</sub> | 5.2<br><sub>0,7,5,8,3</sub> |  | 1.8<br><sub>0,4,1,2,1</sub> |  | 2.0<br><sub>0,3,2,3,0</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 9.0 |
| Cody Williams | 63% | 11.8<br><sub>-,-,4,9,10</sub> | 1.0<br><sub>-,-,0,0,2</sub> |  | 1.5<br><sub>-,-,0,2,0</sub> |  | 0.4<br><sub>-,-,0,0,1</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 3.0 |
| Isaiah Evans | 25% | 7.4<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.5 |
| Johni Broome | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.7 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.8<br><sub>37,38,40,34,37</sub> | 25.4<br><sub>22,31,32,23,22</sub> | 23.5 · 24.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,6,2,3,3</sub> | 3.5<br><sub>o 42% · u 57%</sub> | 7.0<br><sub>9,5,7,4,5</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>3,2,2,4,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.4 | 3.6 | 35.9 |
| De'Andre Hunter | 96% | 34.2<br><sub>39,30,36,35,37</sub> | 14.5<br><sub>15,4,7,9,26</sub> | 13.5 · 14.5<br><sub>o 47% · u 53%</sub> | 4.8<br><sub>7,3,1,2,10</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,1,3,2,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>3,0,0,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 1.9 | 21.8 |
| Keegan Murray | 99% | 32.4<br><sub>42,18,34,30,36</sub> | 12.3<br><sub>18,2,14,6,17</sub> | 11.5 · 12.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>4,2,7,5,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>2,0,1,0,5</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 1.0 | 1.2 | 19.1 |
| Domantas Sabonis | 99% | 31.1<br><sub>37,31,16,33,30</sub> | 15.3<br><sub>27,14,6,21,8</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 12.3<br><sub>10,19,7,11,13</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>6,3,2,6,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.3 | 2.9 | 32.7 |
| Precious Achiuwa | 99% | 22.5<br><sub>17,20,35,7,30</sub> | 10.1<br><sub>11,18,14,2,9</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,4,8,2,5</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>2,1,4,0,2</sub> |  | 0.3<br><sub>1,1,0,0,0</sub> |  | 0.9 | 0.8 | 1.1 | 17.1 |
| Maxime Raynaud | 97% | 17.2<br><sub>-,-,-,11,15</sub> | 8.4<br><sub>-,-,-,6,4</sub> | 7.5 · 6.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>-,-,-,2,2</sub> |  | 1.2<br><sub>-,-,-,2,5</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 14.5 |
| Leaky Black | 96% | 16.2<br><sub>20,19,9,22,16</sub> | 3.6<br><sub>3,0,2,9,4</sub> |  | 2.7<br><sub>4,5,2,4,1</sub> |  | 1.1<br><sub>2,1,1,2,0</sub> |  | 0.3<br><sub>1,0,0,1,0</sub> |  | 1.0 | 0.4 | 0.5 | 7.4 |
| Malik Monk | 52% | 15.7<br><sub>13,27,-,-,-</sub> | 8.5<br><sub>5,15,-,-,-</sub> |  | 1.5<br><sub>0,3,-,-,-</sub> |  | 2.8<br><sub>4,1,-,-,-</sub> |  | 1.0<br><sub>0,3,-,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.8 |
| Emanuel Sharp | 99% | 14.7<br><sub>25,28,12,29,9</sub> | 4.5<br><sub>9,9,6,17,0</sub> |  | 1.2<br><sub>2,2,0,4,1</sub> |  | 0.8<br><sub>3,2,0,1,0</sub> |  | 0.6<br><sub>3,2,2,3,0</sub> |  | 0.7 | 0.2 | 0.7 | 6.5 |
| Gabe Vincent | 88% | 13.8<br><sub>-,13,14,14,15</sub> | 5.7<br><sub>-,3,12,6,9</sub> |  | 1.1<br><sub>-,1,1,0,0</sub> |  | 1.2<br><sub>-,0,0,1,5</sub> |  | 0.7<br><sub>-,1,3,2,1</sub> |  | 0.6 | 0.1 | 0.7 | 8.0 |
| Daeqwon Plowden | 67% | 13.2<br><sub>-,-,14,19,13</sub> | 4.6<br><sub>-,-,2,2,3</sub> |  | 1.5<br><sub>-,-,1,3,1</sub> |  | 0.6<br><sub>-,-,1,1,0</sub> |  | 0.6<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.1 | 0.5 | 6.7 |
| Dylan Cardwell | 98% | 11.7<br><sub>9,16,30,6,3</sub> | 3.2<br><sub>0,2,10,0,0</sub> |  | 4.2<br><sub>3,4,10,1,1</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 8.2 |
| Alex Karaban | 52% | 6.8<br><sub>2,-,-,-,-</sub> | 1.1<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>1,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.4 |

</details>


### HOU @ LAC
Out: Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson AST over 3.5 (4+) | HOU @ LAC | draftkings | 2.11 | 2.11 | 1.74 | 57.5% | 44.6% | 47.5% | +0.2% | +21.2% | 0.0% |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 36.0<br><sub>32,31,36,39,37</sub> | 22.6<br><sub>23,21,27,19,35</sub> | 20.5 · –<br><sub>o 52% · u 48%</sub> | 9.7<br><sub>11,7,3,10,12</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 7.2<br><sub>11,4,8,8,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>3,0,1,0,1</sub> |  | 1.3 | 0.9 | 3.1 | 39.5 |
| Kevin Durant | 99% | 35.7<br><sub>33,25,32,39,30</sub> | 21.8<br><sub>20,16,15,23,15</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 5.7<br><sub>10,2,4,6,1</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.5<br><sub>2,4,0,9,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,1,2,3,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.7 | 3.1 | 31.9 |
| Amen Thompson | 96% | 35.5<br><sub>36,26,39,36,31</sub> | 16.8<br><sub>18,20,22,18,11</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 7.0<br><sub>10,5,6,2,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,2,1,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>0,0,2,1,0</sub> |  | 1.5 | 0.7 | 2.2 | 27.9 |
| Jabari Smith Jr. | 99% | 33.8<br><sub>32,27,36,24,36</sub> | 14.9<br><sub>13,17,18,14,20</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 6.7<br><sub>4,6,11,4,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>1,0,2,0,3</sub> |  | 2.0<br><sub>2,4,2,2,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.7 | 1.3 | 23.6 |
| Fred VanVleet | 80% | 31.3<br><sub>34,23,32,-,24</sub> | 12.7<br><sub>13,13,9,-,9</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,3,1,-,2</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>6,3,10,-,8</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>3,3,2,-,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3 | 0.4 | 1.4 | 21.0 |
| Marcus Smart | 88% | 22.3<br><sub>18,21,25,28,25</sub> | 6.8<br><sub>4,6,2,11,2</sub> | 5.5 · –<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,3,1,2,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>3,6,5,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1 | 0.3 | 1.6 | 11.7 |
| Tari Eason | 99% | 20.9<br><sub>15,23,14,26,19</sub> | 8.3<br><sub>7,15,2,13,8</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,4,4,11,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,4,2,3,0</sub> |  | 0.9<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.5 | 1.1 | 14.8 |
| Reed Sheppard | 98% | 19.0<br><sub>15,19,16,21,24</sub> | 8.5<br><sub>7,9,13,12,18</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,3,1,1,2</sub> |  | 2.3<br><sub>1,6,0,1,3</sub> |  | 1.5<br><sub>1,2,3,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.4 | 1.0 | 12.7 |
| Steven Adams | 64% | 12.4<br><sub>16,-,-,16,9</sub> | 3.4<br><sub>6,-,-,1,3</sub> |  | 4.5<br><sub>7,-,-,3,2</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.6 | 8.7 |
| Bogdan Bogdanovic | 64% | 9.2<br><sub>10,13,-,12,-</sub> | 3.4<br><sub>5,2,-,8,-</sub> |  | 1.1<br><sub>0,3,-,1,-</sub> |  | 0.8<br><sub>1,2,-,0,-</sub> |  | 0.4<br><sub>1,0,-,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Clint Capela | 43% | 8.8<br><sub>-,8,12,-,-</sub> | 2.5<br><sub>-,2,2,-,-</sub> |  | 3.2<br><sub>-,3,4,-,-</sub> |  | 0.7<br><sub>-,2,1,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 6.4 |
| Quadir Copeland | 2% | 8.1 | 3.3 |  | 1.4 |  | 0.7 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 5.4 |
| Oscar Tshiebwe | 64% | 7.2<br><sub>-,7,-,-,-</sub> | 3.0<br><sub>-,0,-,-,-</sub> |  | 3.1<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 6.6 |
| Isaiah Crawford | 52% | 5.8<br><sub>-,5,-,-,2</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 1.2<br><sub>-,2,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.1<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Julian Phillips | 3% | 5.4 | 1.8 |  | 0.6 |  | 0.3 |  | 0.1 |  | 0.2 | 0.1 | 0.2 | 2.7 |
| Jae'Sean Tate | 52% | 5.4<br><sub>-,4,-,-,2</sub> | 1.8<br><sub>-,2,-,-,0</sub> |  | 1.2<br><sub>-,0,-,-,0</sub> |  | 0.4<br><sub>-,0,-,-,0</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.4 |
| Bruce Thornton | 52% | 5.4<br><sub>-,6,-,-,2</sub> | 2.5<br><sub>-,6,-,-,0</sub> |  | 0.2<br><sub>-,0,-,-,0</sub> |  | 0.3<br><sub>-,0,-,-,0</sub> |  | 0.2<br><sub>-,2,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.0<br><sub>32,30,34,-,37</sub> | 19.3<br><sub>15,8,18,-,35</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,7,6,-,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>3,4,9,-,4</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>0,0,4,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.1 | 0.8 | 2.6 | 28.8 |
| Darius Garland | 99% | 30.3<br><sub>32,34,33,20,32</sub> | 18.2<br><sub>19,10,28,8,16</sub> | 18.5 · –<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>3,1,2,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 6.5<br><sub>9,8,7,8,7</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,1,5,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.2 | 2.9 | 27.2 |
| Rui Hachimura | 99% | 28.6<br><sub>38,33,32,-,24</sub> | 13.1<br><sub>14,19,17,-,7</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.5<br><sub>7,7,2,-,2</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>4,2,1,-,0</sub> |  | 1.6<br><sub>4,3,3,-,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 1.0 | 19.0 |
| Derrick Jones Jr. | 99% | 27.1<br><sub>29,26,28,33,30</sub> | 10.3<br><sub>12,16,11,27,9</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>3,7,3,7,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,2,0,0,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.1<br><sub>1,1,0,4,0</sub> |  | 1.2 | 0.8 | 1.0 | 15.3 |
| Brook Lopez | 99% | 23.6<br><sub>28,28,15,29,26</sub> | 11.8<br><sub>17,14,6,26,1</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>6,6,4,11,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,3,2,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,1,2,4,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.9 | 1.1 | 18.2 |
| Max Strus | 99% | 23.5<br><sub>23,25,30,28,24</sub> | 7.4<br><sub>9,12,3,3,10</sub> | 7.5 · –<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>6,3,5,5,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>3,4,4,3,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>3,4,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 1.0 | 13.7 |
| Kris Dunn | 99% | 21.8<br><sub>22,21,24,28,21</sub> | 5.8<br><sub>2,9,2,5,5</sub> | 4.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>7,2,7,2,6</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.0<br><sub>4,3,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 0.5<br><sub>0,1,0,0,1</sub> |  | 1.4 | 0.3 | 1.0 | 12.0 |
| Keaton Wagler | 99% | 18.5<br><sub>14,19,15,29,17</sub> | 9.4<br><sub>5,4,9,29,9</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>4,2,2,3,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.1<br><sub>0,4,1,4,1</sub> |  | 0.9<br><sub>0,0,1,4,0</sub> |  | 0.5 | 0.1 | 1.5 | 14.0 |
| Isaiah Jackson | 99% | 14.9<br><sub>10,17,17,14,22</sub> | 6.7<br><sub>9,11,10,11,10</sub> |  | 4.3<br><sub>5,4,6,5,4</sub> |  | 1.2<br><sub>1,2,0,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.8 | 0.8 | 0.8 | 12.2 |
| Kobe Sanders | 88% | 12.4<br><sub>3,6,-,30,7</sub> | 4.5<br><sub>0,0,-,7,2</sub> |  | 1.4<br><sub>0,2,-,5,1</sub> |  | 1.0<br><sub>0,0,-,2,0</sub> |  | 0.5<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.9 |
| Gradey Dick | 52% | 9.1<br><sub>-,-,-,11,-</sub> | 3.7<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Baba Miller | 58% | 8.2<br><sub>-,-,12,18,-</sub> | 3.7<br><sub>-,-,0,4,-</sub> |  | 1.3<br><sub>-,-,2,6,-</sub> |  | 0.9<br><sub>-,-,1,2,-</sub> |  | 0.2<br><sub>-,-,0,1,-</sub> |  | 0.3 | 0.2 | 0.5 | 5.8 |
| Jalen Pickett | 35% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.7 |
| Blake Wesley | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-10/`._
