# NBA model · Mon 28 Dec 2026 (US date)

Updated **Tue 29 Dec, 02:43 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-28/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray PA over 49.5 (50+) | MIN @ DEN | draftkings | 17.60 | 16.61 | 12.37 | 8.1% | 5.3% | 6.0% | +6.0% | +42.3% | 0.1% |
| Jamal Murray PTS over 44.5 (45+) | MIN @ DEN | draftkings | 22.00 | 20.79 | 15.54 | 6.4% | 4.2% | 4.8% | +5.8% | +41.6% | 0.1% |
| Jamal Murray PRA over 54.5 (55+) | MIN @ DEN | draftkings | 16.60 | 15.75 | 11.86 | 8.4% | 5.6% | 6.3% | +5.4% | +40.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ DEN | Tue 29 Dec 14:30 | 113.0–119.5 | MIN 32% | 3.09 / 1.48 | DEN -6.5 | 232.5 | DEN -6.5 covers 51%; o229.5 56% |

### MIN @ DEN
Out: Trevon Brazile (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donte DiVincenzo PTS over 10.5 (11+) | MIN @ DEN | sportsbet | 2.08 | 2.01 | 1.76 | 56.9% | 47.4% | 49.8% | +3.7% | +18.3% | 0.9% |
| Derrick Jones Jr. PTS under 10.5 | MIN @ DEN | sportsbet | 2.00 | 1.93 | 1.69 | 59.1% | 49.3% | 51.8% | +3.6% | +18.2% | 0.9% |
| Rudy Gobert PTS over 11.5 (12+) | MIN @ DEN | pointsbetau | 2.10 | 2.06 | 2.02 | 49.5% | 48.1% | 48.4% | +1.7% | +3.9% | 0.4% |
| Donte DiVincenzo PTS over 9.5 (10+) | MIN @ DEN | pointsbetau | 1.87 | 1.84 | 1.56 | 64.1% | 51.1% | 54.4% | +1.7% | +19.8% | 0.5% |
| Julian Strawther 3PM under 1.5 | MIN @ DEN | draftkings | 2.11 | 2.11 | 1.76 | 56.7% | 44.3% | 47.5% | +0.2% | +19.6% | 0.0% |
| Christian Braun PTS under 10.5 | MIN @ DEN | pointsbetau | 2.00 | 2.00 | 1.88 | 53.1% | 49.0% | 50.0% | +0.1% | +6.2% | 0.0% |
| Trey Lyles PTS over 9.5 (10+) | MIN @ DEN | draftkings | 2.02 | 2.02 | 1.83 | 54.7% | 47.8% | 49.5% | +0.1% | +10.5% | 0.0% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 35.7<br><sub>39,32,36,36,33</sub> | 19.5<br><sub>24,13,9,22,22</sub> | 18.5 · 19.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>8,4,6,5,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>4,0,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>2,1,0,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.7 | 2.2 | 29.6 |
| Ayo Dosunmu | 99% | 35.5<br><sub>39,24,36,35,34</sub> | 19.3<br><sub>16,7,14,18,8</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,2,2,7,2</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>4,1,6,4,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.5 | 2.2 | 28.1 |
| Rudy Gobert | 96% | 33.5<br><sub>40,36,40,33,36</sub> | 12.2<br><sub>13,13,23,10,17</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 11.4<br><sub>10,14,18,13,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,6,3,5,0</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.0 | 1.6 | 26.2 |
| LaMelo Ball | 99% | 33.3<br><sub>32,35,31,35,32</sub> | 22.9<br><sub>28,39,11,21,15</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>3,4,5,6,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.6<br><sub>8,7,8,4,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>2,6,1,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.2 | 3.4 | 35.5 |
| Trey Lyles | 99% | 28.0<br><sub>17,22,20,27,23</sub> | 10.8<br><sub>2,7,8,9,5</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>4,5,3,6,11</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>4,1,0,3,2</sub> |  | 1.6<br><sub>0,1,2,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 0.9 | 19.1 |
| Donte DiVincenzo | 96% | 26.5<br><sub>-,-,-,24,-</sub> | 12.2<br><sub>-,-,-,13,-</sub> | 10.5 · 10.5<br><sub>o 54% · u 46%</sub> | 3.4<br><sub>-,-,-,0,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.2<br><sub>-,-,-,3,-</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.2<br><sub>-,-,-,4,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.4 | 18.8 |
| Zyon Pullin | 96% | 20.0<br><sub>3,19,5,24,18</sub> | 7.8<br><sub>0,7,0,9,4</sub> |  | 2.4<br><sub>0,1,2,1,2</sub> |  | 3.0<br><sub>1,4,3,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 13.1 |
| Cody Williams | 48% | 15.1<br><sub>-,-,-,-,16</sub> | 4.2<br><sub>-,-,-,-,11</sub> |  | 2.0<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,3</sub> |  | 0.5 | 0.3 | 0.6 | 6.9 |
| Isaiah Evans | 43% | 14.1<br><sub>-,-,-,-,18</sub> | 5.7<br><sub>-,-,-,-,7</sub> |  | 2.4<br><sub>-,-,-,-,5</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.0 |
| Johni Broome | 86% | 12.9<br><sub>3,2,-,10,12</sub> | 4.1<br><sub>0,0,-,2,4</sub> |  | 3.6<br><sub>1,1,-,4,1</sub> |  | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.5 | 0.5 | 0.5 | 8.4 |
| Rocco Zikarsky | 43% | 8.3<br><sub>-,-,3,-,-</sub> | 2.7<br><sub>-,-,0,-,-</sub> |  | 2.7<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.8 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.4<br><sub>39,26,30,37,37</sub> | 27.1<br><sub>29,15,39,27,38</sub> | 25.5 · 26.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>7,3,7,3,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.6<br><sub>10,5,7,7,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>3,1,8,5,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.7 | 2.4 | 37.2 |
| Nikola Jokic | 99% | 35.9<br><sub>37,29,30,36,30</sub> | 25.5<br><sub>18,13,14,22,24</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 10.6<br><sub>4,8,6,14,7</sub> | 10.5<br><sub>o 53% · u 47%</sub> | 9.4<br><sub>7,12,10,14,12</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,1,2,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.5 | 0.9 | 3.4 | 45.5 |
| Christian Braun | 99% | 29.9<br><sub>33,19,18,30,20</sub> | 10.8<br><sub>9,4,9,13,9</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>5,4,2,3,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.0<br><sub>4,1,2,0,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.4 | 1.0 | 17.1 |
| Cameron Johnson | 99% | 29.3<br><sub>29,20,20,32,28</sub> | 12.7<br><sub>14,12,11,15,6</sub> | 12.5 · 11.5<br><sub>o 51% · u 49%</sub> | 3.6<br><sub>5,3,5,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,1,4,2,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.7<br><sub>2,2,1,1,1</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 1.1 | 0.4 | 1.0 | 18.5 |
| Derrick Jones Jr. | 99% | 28.9<br><sub>21,18,23,33,29</sub> | 10.1<br><sub>12,9,12,10,7</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,11,4,8,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>1,0,1,0,0</sub> |  | 1.0<br><sub>2,1,1,1,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 1.0 | 1.0 | 15.9 |
| Kris Dunn | 99% | 23.9<br><sub>16,20,20,26,26</sub> | 5.5<br><sub>5,4,11,0,4</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>1,3,2,1,8</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>2,7,5,3,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.6<br><sub>1,1,3,0,0</sub> |  | 1.9 | 0.3 | 0.9 | 12.1 |
| Julian Strawther | 96% | 22.1<br><sub>9,17,21,25,25</sub> | 11.7<br><sub>0,13,15,19,18</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>2,3,6,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,1,2,2,3</sub> |  | 1.5<br><sub>0,1,3,2,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.2 | 1.2 | 16.5 |
| Marvin Bagley III | 99% | 15.9<br><sub>11,19,14,12,15</sub> | 7.2<br><sub>6,13,2,6,6</sub> |  | 4.3<br><sub>2,6,3,3,5</sub> |  | 0.7<br><sub>0,1,1,1,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.6 | 12.2 |
| Bryce Hopkins | 64% | 14.4<br><sub>-,-,-,9,14</sub> | 4.4<br><sub>-,-,-,4,4</sub> |  | 3.2<br><sub>-,-,-,5,7</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 8.1 |
| Ryan Nembhard | 67% | 10.9<br><sub>-,9,5,-,4</sub> | 3.7<br><sub>-,2,1,-,7</sub> |  | 1.2<br><sub>-,0,1,-,0</sub> |  | 1.9<br><sub>-,4,0,-,1</sub> |  | 0.2<br><sub>-,0,0,-,1</sub> |  | 0.4 | 0.1 | 0.7 | 6.9 |
| Tyus Jones | 58% | 8.4<br><sub>-,5,3,-,3</sub> | 2.1<br><sub>-,0,1,-,0</sub> |  | 0.9<br><sub>-,2,0,-,0</sub> |  | 1.2<br><sub>-,1,0,-,0</sub> |  | 0.1<br><sub>-,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.2 |
| Cam Whitmore | 63% | 7.9<br><sub>-,-,-,-,3</sub> | 4.0<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.7 |
| Alpha Diallo | 58% | 7.8<br><sub>-,9,5,-,3</sub> | 2.6<br><sub>-,3,3,-,0</sub> |  | 1.1<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,1,1,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.2 |
| DaRon Holmes II | 58% | 6.7<br><sub>-,-,4,-,3</sub> | 2.6<br><sub>-,-,2,-,0</sub> |  | 1.2<br><sub>-,-,2,-,1</sub> |  | 0.4<br><sub>-,-,0,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.1 | 0.2 | 0.3 | 4.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-28/`._
