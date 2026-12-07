# NBA model · Sun 06 Dec 2026 (US date)

Updated **Mon 07 Dec, 12:39 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-06/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| De'Andre Hunter PTS under 15.5 | SAC @ DEN | tab | 1.95 | 1.85 | 1.61 | 62.1% | 51.9% | 54.1% | +5.7% | +21.3% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic PTS over 39.5 (40+) | SAC @ DEN | draftkings | 17.40 | 15.82 | 10.29 | 9.7% | 5.4% | 6.3% | +9.9% | +69.0% | 0.1% |
| Jamal Murray PA over 44.5 (45+) | SAC @ DEN | draftkings | 13.00 | 11.99 | 8.03 | 12.5% | 7.2% | 8.3% | +8.4% | +61.9% | 0.2% |
| Jamal Murray PA over 49.5 (50+) | SAC @ DEN | draftkings | 24.00 | 22.17 | 14.90 | 6.7% | 3.9% | 4.5% | +8.2% | +61.0% | 0.1% |
| Jamal Murray PTS over 39.5 (40+) | SAC @ DEN | draftkings | 16.00 | 14.79 | 9.94 | 10.1% | 5.8% | 6.8% | +8.2% | +61.0% | 0.1% |
| SAC to win | SAC @ DEN | betfair_ex_au | 7.65 | 7.08 | 6.66 | 15.0% | 14.1% | 14.1% | +8.1% | +14.8% | 0.3% |
| Jamal Murray PTS over 44.5 (45+) | SAC @ DEN | draftkings | 30.00 | 28.09 | 19.46 | 5.1% | 3.1% | 3.6% | +6.7% | +54.2% | 0.1% |
| Jamal Murray PRA over 49.5 (50+) | SAC @ DEN | draftkings | 12.40 | 11.63 | 8.06 | 12.4% | 7.5% | 8.6% | +6.6% | +53.8% | 0.1% |
| Nikola Jokic AST over 15.5 (16+) | SAC @ DEN | draftkings | 20.40 | 19.34 | 13.70 | 7.3% | 4.6% | 5.2% | +5.5% | +48.9% | 0.1% |
| Domantas Sabonis PTS over 24.5 (25+) | SAC @ DEN | draftkings | 12.40 | 11.76 | 8.38 | 11.9% | 7.5% | 8.5% | +5.4% | +48.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAC @ DEN | Mon 07 Dec 13:00 | 107.0–121.7 | SAC 15% | 6.66 / 1.18 | DEN -14.5 | 228.5 | DEN -14.5 covers 51%; o230.5 46% |

### SAC @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| De'Andre Hunter PTS under 15.5 | SAC @ DEN | tab | 1.95 | 1.85 | 1.61 | 62.1% | 51.9% | 54.1% | +5.7% | +21.3% | 1.5% |
| Maxime Raynaud PTS over 6.5 (7+) | SAC @ DEN | pointsbetau | 2.00 | 1.97 | 1.71 | 58.4% | 48.7% | 50.8% | +1.6% | +16.8% | 0.4% |
| Domantas Sabonis PTS over 14.5 (15+) | SAC @ DEN | draftkings | 2.06 | 2.03 | 1.92 | 52.0% | 48.5% | 49.3% | +1.5% | +7.2% | 0.4% |
| De'Andre Hunter PTS under 14.5 | SAC @ DEN | pointsbetau | 2.00 | 2.00 | 1.78 | 56.3% | 48.4% | 50.1% | +0.2% | +12.6% | 0.0% |

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 100% | 36.5<br><sub>33,37,38,40,34</sub> | 23.2<br><sub>12,22,31,32,23</sub> | 24.5 · 24.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,4,6,2,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.4<br><sub>4,9,5,7,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,3,2,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.9 | 0.3 | 3.3 | 34.1 |
| De'Andre Hunter | 100% | 33.9<br><sub>38,39,30,36,35</sub> | 14.4<br><sub>15,15,4,7,9</sub> | 14.5 · 15.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>7,7,3,1,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>8,3,1,3,2</sub> |  | 1.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.6 | 21.2 |
| Keegan Murray | 100% | 32.2<br><sub>39,42,18,34,30</sub> | 12.6<br><sub>14,18,2,14,6</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>2,4,2,7,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,2,0,1,3</sub> |  | 1.4<br><sub>2,2,0,1,0</sub> |  | 0.8 | 0.9 | 1.0 | 19.2 |
| Domantas Sabonis | 100% | 30.7<br><sub>30,37,31,16,33</sub> | 15.8<br><sub>20,27,14,6,21</sub> | 13.5 · 14.5<br><sub>o 49% · u 51%</sub> | 11.8<br><sub>12,10,19,7,11</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>8,6,3,2,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 2.5 | 33.0 |
| Precious Achiuwa | 100% | 22.9<br><sub>10,17,20,35,7</sub> | 10.5<br><sub>9,11,18,14,2</sub> |  | 6.0<br><sub>3,4,4,8,2</sub> |  | 1.4<br><sub>0,2,1,4,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.8 | 0.7 | 1.0 | 17.9 |
| Emanuel Sharp | 99% | 20.9<br><sub>13,25,28,12,29</sub> | 6.6<br><sub>0,9,9,6,17</sub> | 7.5 · 7.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>1,2,2,0,4</sub> |  | 1.2<br><sub>2,3,2,0,1</sub> |  | 1.0<br><sub>0,3,2,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.2 | 0.8 | 9.6 |
| Leaky Black | 96% | 17.3<br><sub>13,20,19,9,22</sub> | 4.2<br><sub>3,3,0,2,9</sub> |  | 2.8<br><sub>3,4,5,2,4</sub> |  | 1.2<br><sub>3,2,1,1,2</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.9 | 0.4 | 0.4 | 8.2 |
| Maxime Raynaud | 96% | 17.3<br><sub>-,-,-,-,11</sub> | 8.3<br><sub>-,-,-,-,6</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 14.5 |
| Malik Monk | 64% | 16.2<br><sub>16,13,27,-,-</sub> | 8.2<br><sub>15,5,15,-,-</sub> |  | 1.6<br><sub>3,0,3,-,-</sub> |  | 2.9<br><sub>4,4,1,-,-</sub> |  | 1.0<br><sub>4,0,3,-,-</sub> |  | 0.5 | 0.2 | 1.3 | 12.6 |
| Dylan Cardwell | 98% | 14.2<br><sub>11,9,16,30,6</sub> | 3.7<br><sub>0,0,2,10,0</sub> |  | 5.0<br><sub>7,3,4,10,1</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.6 |
| Daeqwon Plowden | 63% | 14.2<br><sub>1,-,-,14,19</sub> | 5.2<br><sub>1,-,-,2,2</sub> |  | 1.6<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.5 |
| Gabe Vincent | 86% | 13.5<br><sub>3,-,13,14,14</sub> | 5.2<br><sub>0,-,3,12,6</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 1.1<br><sub>0,-,0,0,1</sub> |  | 0.7<br><sub>0,-,1,3,2</sub> |  | 0.5 | 0.1 | 0.5 | 7.6 |
| Mason Plumlee | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.8 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 100% | 35.6<br><sub>33,36,39,36,39</sub> | 25.9<br><sub>18,17,24,28,18</sub> | 24.5 · 23.5<br><sub>o 49% · u 51%</sub> | 12.3<br><sub>11,9,8,18,13</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>5,15,4,5,11</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.8 | 3.3 | 47.9 |
| Jamal Murray | 100% | 35.4<br><sub>36,35,34,-,36</sub> | 26.1<br><sub>20,36,18,-,39</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>2,5,3,-,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>3,1,4,-,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>2,3,0,-,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.7 | 2.2 | 36.2 |
| Christian Braun | 100% | 31.3<br><sub>29,32,31,-,34</sub> | 12.9<br><sub>15,20,11,-,7</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 4.5<br><sub>2,8,5,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 46% · u 53%</sub> | 1.4<br><sub>3,2,1,-,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.2 | 0.4 | 0.9 | 20.2 |
| Cameron Johnson | 100% | 30.4<br><sub>34,28,27,36,31</sub> | 14.0<br><sub>17,14,10,18,11</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,2,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.3 | 1.1 | 20.4 |
| Aaron Gordon | 100% | 28.3<br><sub>24,28,31,-,21</sub> | 12.2<br><sub>1,8,13,-,3</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>3,6,5,-,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>3,4,0,-,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0<br><sub>0,0,1,-,1</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.4 | 1.1 | 19.7 |
| Julian Strawther | 76% | 17.8<br><sub>-,15,17,28,17</sub> | 8.7<br><sub>-,5,12,16,4</sub> | 7.5 · 8.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>-,3,1,1,4</sub> |  | 1.4<br><sub>-,2,2,4,1</sub> |  | 1.2<br><sub>-,1,1,4,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.3 |
| DeMar DeRozan | 97% | 17.7<br><sub>17,22,21,-,10</sub> | 9.1<br><sub>9,10,6,-,6</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>5,2,2,-,0</sub> |  | 2.2<br><sub>1,0,2,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 13.1 |
| Trevon Brazile | 99% | 16.4<br><sub>12,4,8,28,16</sub> | 4.5<br><sub>0,0,2,7,5</sub> |  | 4.2<br><sub>3,0,4,11,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.4 |
| Marvin Bagley III | 99% | 13.7<br><sub>12,12,9,27,8</sub> | 6.7<br><sub>9,6,7,5,2</sub> |  | 4.2<br><sub>3,5,3,7,2</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.2<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 11.6 |
| Ryan Nembhard | 67% | 12.8<br><sub>-,10,11,35,15</sub> | 4.6<br><sub>-,2,2,9,4</sub> |  | 1.4<br><sub>-,0,1,3,1</sub> |  | 2.5<br><sub>-,3,2,8,2</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.4 |
| Alpha Diallo | 52% | 8.5<br><sub>3,-,-,9,9</sub> | 3.1<br><sub>2,-,-,2,2</sub> |  | 1.2<br><sub>1,-,-,0,2</sub> |  | 0.6<br><sub>1,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 5.0 |
| Tyus Jones | 58% | 8.3<br><sub>12,-,-,11,-</sub> | 2.0<br><sub>2,-,-,2,-</sub> |  | 0.8<br><sub>2,-,-,0,-</sub> |  | 1.6<br><sub>1,-,-,3,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Zeke Nnaji | 52% | 7.7<br><sub>3,-,-,3,4</sub> | 2.5<br><sub>1,-,-,0,2</sub> |  | 1.7<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.4 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-06/`._
