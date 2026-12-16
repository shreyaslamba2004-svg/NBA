# NBA model · Tue 15 Dec 2026 (US date)

Updated **Wed 16 Dec, 02:58 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-15/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ja Morant AST over 11.5 (12+) | DEN @ POR | draftkings | 17.40 | 15.20 | 9.53 | 10.5% | 5.4% | 6.6% | +14.5% | +82.6% | 0.2% |
| Ja Morant AST over 9.5 (10+) | DEN @ POR | draftkings | 6.76 | 6.19 | 4.22 | 23.7% | 13.8% | 16.2% | +9.2% | +60.0% | 0.4% |
| Scoot Henderson AST over 5.5 (6+) | DEN @ POR | draftkings | 10.00 | 9.39 | 6.73 | 14.9% | 9.3% | 10.7% | +6.5% | +48.6% | 0.2% |
| Ja Morant PRA over 44.5 (45+) | DEN @ POR | draftkings | 14.20 | 13.51 | 9.95 | 10.1% | 6.6% | 7.4% | +5.1% | +42.7% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ POR | Wed 16 Dec 15:00 | 115.3–113.8 | DEN 54% | 1.85 / 2.18 | POR +1.5 | 228.5 | POR +2.5 covers 52%; o234.5 39% |

### DEN @ POR
Out: Jrue Holiday (POR), Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Aaron Gordon PTS over 8.5 (9+) | DEN @ POR | pointsbetau | 1.80 | 1.78 | 1.51 | 66.2% | 53.2% | 56.3% | +1.4% | +19.2% | 0.4% |
| Aaron Gordon PTS over 9.5 (10+) | DEN @ POR | betright | 2.00 | 1.98 | 1.72 | 58.1% | 48.1% | 50.4% | +0.9% | +16.2% | 0.2% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 100% | 36.5<br><sub>36,39,35,32,30</sub> | 25.0<br><sub>28,18,30,18,19</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 11.0<br><sub>18,13,13,4,5</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>5,11,10,7,10</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>2,1,2,2,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.8 | 0.8 | 3.4 | 45.2 |
| Jamal Murray | 100% | 36.2<br><sub>-,36,31,37,32</sub> | 23.5<br><sub>-,39,15,17,31</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>-,3,3,2,5</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.0<br><sub>-,3,6,7,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.6<br><sub>-,7,1,1,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.3 | 32.7 |
| Christian Braun | 100% | 32.6<br><sub>-,34,34,30,29</sub> | 11.7<br><sub>-,7,7,10,19</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>-,5,2,4,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>-,2,2,4,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>-,0,1,1,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 1.0 | 18.3 |
| Aaron Gordon | 100% | 29.2<br><sub>-,21,31,18,26</sub> | 11.3<br><sub>-,3,9,2,5</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>-,2,7,3,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>-,2,4,5,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>-,1,1,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.8 | 0.5 | 1.1 | 18.9 |
| Cameron Johnson | 100% | 28.9<br><sub>36,31,18,21,23</sub> | 12.0<br><sub>18,11,3,13,13</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,3,3,1,5</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.4<br><sub>1,3,2,0,8</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.8<br><sub>1,3,1,3,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 1.1 | 18.0 |
| DeMar DeRozan | 98% | 21.4<br><sub>-,10,30,23,21</sub> | 10.3<br><sub>-,6,19,15,9</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>-,0,5,2,1</sub> |  | 2.3<br><sub>-,0,2,3,4</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.2<br><sub>-,0,0,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 14.6 |
| Trevon Brazile | 99% | 18.1<br><sub>28,16,17,20,22</sub> | 5.6<br><sub>7,5,5,15,9</sub> | 4.5 · 4.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>11,2,2,1,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 0.6<br><sub>0,0,0,0,2</sub> |  | 0.6<br><sub>1,1,1,1,2</sub> |  | 0.6 | 0.6 | 0.6 | 10.3 |
| Julian Strawther | 88% | 15.7<br><sub>28,17,14,23,16</sub> | 7.3<br><sub>16,4,7,17,17</sub> | 7.5 · 8.5<br><sub>o 45% · u 55%</sub> | 2.3<br><sub>1,4,6,5,5</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>4,1,2,2,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>4,0,2,3,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.5 | 0.1 | 0.7 | 10.6 |
| Marvin Bagley III | 99% | 14.6<br><sub>27,8,13,12,15</sub> | 6.9<br><sub>5,2,9,5,8</sub> |  | 4.2<br><sub>7,2,4,3,2</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.4 | 0.5 | 0.6 | 11.7 |
| Ryan Nembhard | 86% | 13.5<br><sub>35,15,17,11,16</sub> | 4.2<br><sub>9,4,11,0,5</sub> |  | 1.2<br><sub>3,1,1,2,0</sub> |  | 2.2<br><sub>8,2,3,2,3</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.5 | 0.1 | 1.0 | 7.6 |
| Tyus Jones | 64% | 7.0<br><sub>11,-,-,4,3</sub> | 1.6<br><sub>2,-,-,0,0</sub> |  | 0.6<br><sub>0,-,-,0,0</sub> |  | 1.1<br><sub>3,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.4 |
| Zeke Nnaji | 63% | 6.8<br><sub>3,4,-,4,3</sub> | 2.5<br><sub>0,2,-,3,2</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 0.3<br><sub>1,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.2 |
| Alpha Diallo | 63% | 6.6<br><sub>9,9,-,4,3</sub> | 2.2<br><sub>2,2,-,2,0</sub> |  | 1.0<br><sub>0,2,-,1,1</sub> |  | 0.4<br><sub>0,1,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 100% | 34.4<br><sub>35,33,39,33,35</sub> | 24.4<br><sub>20,27,23,27,25</sub> | 25.5 · 25.5<br><sub>o 47% · u 53%</sub> | 7.5<br><sub>15,8,9,9,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 7.3<br><sub>7,10,5,4,11</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>0,3,4,3,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.5 | 3.7 | 39.3 |
| Toumani Camara | 100% | 34.4<br><sub>38,34,37,32,37</sub> | 14.8<br><sub>26,18,5,17,20</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>4,8,6,4,4</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>0,1,3,3,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>6,4,1,4,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 1.4 | 22.0 |
| Ja Morant | 100% | 33.1<br><sub>29,26,33,32,39</sub> | 20.3<br><sub>12,14,26,12,20</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>4,1,3,3,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 7.4<br><sub>3,4,1,0,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,2,4,0,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.3 | 3.3 | 31.4 |
| Donovan Clingan | 100% | 30.0<br><sub>35,31,28,27,31</sub> | 12.3<br><sub>17,13,12,6,10</sub> | 12.5 · 12.5<br><sub>o 45% · u 55%</sub> | 12.5<br><sub>13,14,6,10,12</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>3,1,2,3,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,0,2,0,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.6 | 1.7 | 1.3 | 27.6 |
| Scoot Henderson | 99% | 28.6<br><sub>28,33,34,21,25</sub> | 14.6<br><sub>11,26,15,9,19</sub> | 14.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,3,3,3,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>0,4,3,1,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 2.1 | 21.0 |
| Sidy Cissoko | 99% | 28.1<br><sub>25,28,21,27,29</sub> | 8.2<br><sub>4,2,2,14,3</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,4,4,2,7</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,2,3,3,5</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1<br><sub>0,0,0,4,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.1 | 14.4 |
| Jayson Kent | 100% | 23.1<br><sub>-,6,7,8,26</sub> | 8.0<br><sub>-,3,0,3,14</sub> |  | 3.2<br><sub>-,2,0,1,4</sub> |  | 0.7<br><sub>-,0,0,0,0</sub> |  | 1.4<br><sub>-,1,0,1,4</sub> |  | 0.7 | 0.1 | 0.9 | 11.8 |
| Robert Williams III | 88% | 16.7<br><sub>-,-,17,19,13</sub> | 5.5<br><sub>-,-,0,3,0</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>-,-,10,10,2</sub> |  | 1.2<br><sub>-,-,1,0,1</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 13.3 |
| Chris Youngblood | 72% | 10.3<br><sub>-,8,8,14,-</sub> | 4.2<br><sub>-,0,5,0,-</sub> |  | 1.3<br><sub>-,2,0,2,-</sub> |  | 0.7<br><sub>-,0,0,0,-</sub> |  | 0.5<br><sub>-,0,1,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| Micah Potter | 88% | 10.1<br><sub>12,16,10,16,5</sub> | 3.8<br><sub>0,3,0,2,3</sub> |  | 2.9<br><sub>4,5,2,5,1</sub> |  | 0.8<br><sub>0,3,1,2,0</sub> |  | 0.4<br><sub>0,0,0,0,1</sub> |  | 0.2 | 0.2 | 0.4 | 7.4 |
| Branden Carlson | 64% | 7.0<br><sub>9,-,2,5,-</sub> | 1.9<br><sub>4,-,0,0,-</sub> |  | 1.8<br><sub>2,-,1,2,-</sub> |  | 0.3<br><sub>0,-,0,1,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 4.1 |
| John Tonje | 63% | 6.1<br><sub>-,-,2,5,-</sub> | 2.2<br><sub>-,-,0,2,-</sub> |  | 1.2<br><sub>-,-,0,1,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.2<br><sub>-,-,0,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-15/`._
