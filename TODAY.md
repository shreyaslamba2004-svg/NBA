# NBA model · Thu 17 Dec 2026 (US date)

Updated **Fri 18 Dec, 01:07 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-17/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic AST over 15.5 (16+) | ATL @ DEN | draftkings | 23.00 | 20.00 | 12.43 | 8.0% | 4.1% | 5.0% | +15.1% | +85.0% | 0.2% |
| Nikola Jokic AST over 13.5 (14+) | ATL @ DEN | draftkings | 10.10 | 9.14 | 6.10 | 16.4% | 9.2% | 10.9% | +10.5% | +65.5% | 0.3% |
| Onyeka Okongwu PTS over 29.5 (30+) | ATL @ DEN | draftkings | 22.00 | 20.41 | 14.22 | 7.0% | 4.2% | 4.9% | +7.9% | +54.7% | 0.1% |
| Jamal Murray PTS over 39.5 (40+) | ATL @ DEN | draftkings | 19.20 | 17.95 | 12.75 | 7.8% | 4.9% | 5.6% | +6.9% | +50.6% | 0.1% |
| Onyeka Okongwu PTS over 24.5 (25+) | ATL @ DEN | draftkings | 9.00 | 8.42 | 5.98 | 16.7% | 10.4% | 11.9% | +6.9% | +50.5% | 0.2% |
| Jamal Murray PA over 44.5 (45+) | ATL @ DEN | draftkings | 15.00 | 14.10 | 10.14 | 9.9% | 6.2% | 7.1% | +6.3% | +47.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| ATL @ DEN | Fri 18 Dec 13:00 | 115.9–119.3 | ATL 41% | 2.45 / 1.69 | DEN -3.5 | 235.5 | DEN -3.5 covers 51%; o234.5 51% |

### ATL @ DEN
Out: Kris Dunn (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Derrick Jones Jr. (DEN), Cam Whitmore (DEN), Mouhamed Gueye (ATL), Jalen Johnson (ATL), CJ McCollum (ATL), Asa Newell (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Corey Kispert PTS over 9.5 (10+) | ATL @ DEN | pointsbetau | 1.95 | 1.89 | 1.61 | 62.2% | 50.0% | 52.9% | +3.3% | +21.5% | 0.9% |
| Luguentz Dort PTS under 10.5 | ATL @ DEN | draftkings | 2.01 | 1.96 | 1.70 | 58.7% | 48.7% | 51.0% | +2.6% | +18.0% | 0.6% |
| DeMar DeRozan PTS under 11.5 | ATL @ DEN | draftkings | 1.97 | 1.95 | 1.83 | 54.5% | 50.4% | 51.4% | +1.2% | +7.4% | 0.3% |
| Luguentz Dort PTS under 11.5 | ATL @ DEN | betright | 1.80 | 1.78 | 1.52 | 65.8% | 53.1% | 56.1% | +1.0% | +18.4% | 0.3% |
| Onyeka Okongwu PTS over 14.5 (15+) | ATL @ DEN | betright | 1.86 | 1.86 | 1.59 | 62.7% | 51.2% | 53.9% | +0.4% | +16.8% | 0.1% |
| Nikola Jokic PTS under 26.5 | ATL @ DEN | unibet | 1.87 | 1.86 | 1.70 | 58.8% | 52.0% | 53.6% | +0.3% | +10.0% | 0.1% |
| Luguentz Dort 3PM under 1.5 | ATL @ DEN | draftkings | 2.24 | 2.23 | 1.83 | 54.5% | 41.7% | 44.8% | +0.2% | +22.2% | 0.1% |
| Dyson Daniels RA under 15.5 | ATL @ DEN | draftkings | 1.94 | 1.94 | 1.61 | 62.1% | 48.2% | 51.5% | +0.0% | +20.7% | 0.0% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Dyson Daniels | 99% | 34.1<br><sub>36,38,36,27,30</sub> | 11.3<br><sub>16,17,11,2,7</sub> | 11.5 · 10.5<br><sub>o 51% · u 49%</sub> | 8.1<br><sub>7,10,10,4,15</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>6,3,4,3,11</sub> | 7.5<br><sub>o 41% · u 59%</sub> | 0.5<br><sub>0,1,0,0,0</sub> | 0.5<br><sub>o 38% · u 62%</sub> | 2.3 | 0.5 | 1.6 | 25.8 |
| Nickeil Alexander-Walker | 99% | 33.9<br><sub>32,31,36,34,31</sub> | 22.3<br><sub>9,21,20,24,15</sub> | 22.5 · 21.5<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>2,3,6,3,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>3,2,4,2,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.0<br><sub>0,3,1,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 2.0 | 29.2 |
| Onyeka Okongwu | 99% | 33.1<br><sub>31,28,37,25,28</sub> | 17.6<br><sub>11,10,19,22,18</sub> | 14.5 · 14.5<br><sub>o 54% · u 46%</sub> | 8.0<br><sub>3,4,14,5,5</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>1,2,8,3,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>1,0,5,2,4</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.9 | 1.5 | 28.9 |
| Kingston Flemings | 91% | 30.7<br><sub>25,31,25,39,34</sub> | 10.7<br><sub>11,4,5,16,18</sub> | 12.5 · 12.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>5,6,0,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>4,9,3,17,6</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.3 | 2.2 | 20.9 |
| Aaron Wiggins | 99% | 30.2<br><sub>26,31,34,35,28</sub> | 16.6<br><sub>16,18,16,12,18</sub> | 16.5 · 16.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>4,7,0,7,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 2.6<br><sub>1,3,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>3,2,4,2,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 1.5 | 22.9 |
| Luguentz Dort | 99% | 26.4<br><sub>24,4,-,-,29</sub> | 10.1<br><sub>7,3,-,-,5</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>0,0,-,-,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>1,0,-,-,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>1,1,-,-,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 0.9 | 14.7 |
| Corey Kispert | 93% | 21.9<br><sub>15,19,24,20,19</sub> | 12.2<br><sub>16,7,11,10,7</sub> | 10.5 · 9.5<br><sub>o 53% · u 47%</sub> | 3.6<br><sub>2,6,8,8,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>0,1,0,1,1</sub> |  | 1.8<br><sub>4,1,1,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.4 | 0.2 | 0.9 | 17.4 |
| Zuby Ejiofor | 96% | 21.1<br><sub>17,20,11,27,19</sub> | 7.8<br><sub>7,2,1,13,7</sub> | 7.5 · 6.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>5,4,1,8,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>4,3,0,0,0</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6 | 0.3 | 0.8 | 14.1 |
| Jock Landale | 58% | 15.3<br><sub>-,4,-,23,11</sub> | 7.5<br><sub>-,2,-,19,7</sub> |  | 4.0<br><sub>-,0,-,8,3</sub> |  | 1.4<br><sub>-,0,-,2,0</sub> |  | 0.7<br><sub>-,0,-,5,1</sub> |  | 0.4 | 0.4 | 0.7 | 12.9 |
| Jalen Wilson | 43% | 10.2<br><sub>-,-,-,-,3</sub> | 4.3<br><sub>-,-,-,-,0</sub> |  | 1.8<br><sub>-,-,-,-,0</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.0 | 0.5 | 6.8 |
| RayJ Dennis | 48% | 9.0<br><sub>-,-,-,-,4</sub> | 3.8<br><sub>-,-,-,-,4</sub> |  | 1.4<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.6 | 6.8 |
| Dorian Finney-Smith | 47% | 8.4<br><sub>-,-,-,-,4</sub> | 2.3<br><sub>-,-,-,-,0</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 37.1<br><sub>39,35,32,30,34</sub> | 25.5<br><sub>18,30,18,19,30</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 11.9<br><sub>13,13,4,5,5</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 9.9<br><sub>11,10,7,10,6</sub> | 8.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,2,2,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.8 | 4.0 | 47.3 |
| Jamal Murray | 99% | 37.0<br><sub>36,31,37,32,33</sub> | 24.8<br><sub>39,15,17,31,20</sub> | 23.5 · 23.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>3,3,2,5,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>3,6,7,4,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>7,1,1,5,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2 | 0.7 | 2.5 | 34.6 |
| Christian Braun | 99% | 33.9<br><sub>34,34,30,29,32</sub> | 13.2<br><sub>7,7,10,19,9</sub> | 13.5 · 12.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>5,2,4,2,7</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>2,2,4,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.3 | 0.5 | 1.2 | 20.3 |
| Cameron Johnson | 99% | 30.7<br><sub>31,18,21,23,26</sub> | 13.7<br><sub>11,3,13,13,9</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>3,3,1,5,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>3,2,0,8,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>3,1,3,2,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.4 | 1.2 | 20.1 |
| DeMar DeRozan | 98% | 23.0<br><sub>10,30,23,21,22</sub> | 11.7<br><sub>6,19,15,9,17</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>0,5,2,1,4</sub> |  | 2.5<br><sub>0,2,3,4,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.7 | 0.3 | 1.2 | 16.4 |
| Trevon Brazile | 99% | 21.0<br><sub>16,17,20,22,21</sub> | 6.3<br><sub>5,5,15,9,2</sub> | 7.5 · 7.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>2,2,1,4,5</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.6<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.7 | 0.8 | 11.6 |
| Julian Strawther | 91% | 17.6<br><sub>17,14,23,16,16</sub> | 8.6<br><sub>4,7,17,17,10</sub> |  | 2.5<br><sub>4,6,5,5,1</sub> |  | 1.4<br><sub>1,2,2,1,4</sub> |  | 1.1<br><sub>0,2,3,2,0</sub> |  | 0.5 | 0.1 | 0.8 | 12.4 |
| Marvin Bagley III | 99% | 16.1<br><sub>8,13,12,15,14</sub> | 7.6<br><sub>2,9,5,8,10</sub> |  | 4.6<br><sub>2,4,3,2,1</sub> |  | 0.8<br><sub>1,0,0,0,2</sub> |  | 0.5<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.6 | 0.8 | 13.1 |
| Ryan Nembhard | 88% | 14.5<br><sub>15,17,11,16,15</sub> | 4.7<br><sub>4,11,0,5,5</sub> |  | 1.4<br><sub>1,1,2,0,2</sub> |  | 2.5<br><sub>2,3,2,3,3</sub> |  | 0.3<br><sub>0,1,0,1,1</sub> |  | 0.6 | 0.1 | 1.2 | 8.6 |
| Bryce Hopkins | 58% | 12.1<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 6.1 |
| Tyus Jones | 52% | 9.3<br><sub>-,-,4,3,-</sub> | 2.1<br><sub>-,-,0,0,-</sub> |  | 0.8<br><sub>-,-,0,0,-</sub> |  | 1.5<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.5 |
| Alpha Diallo | 52% | 8.4<br><sub>9,-,4,3,-</sub> | 2.8<br><sub>2,-,2,0,-</sub> |  | 1.3<br><sub>2,-,1,1,-</sub> |  | 0.5<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>0,-,0,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 4.5 |
| DaRon Holmes II | 63% | 7.2<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 4.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-17/`._
