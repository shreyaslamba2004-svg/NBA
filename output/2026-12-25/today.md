# NBA model · Fri 25 Dec 2026 (US date)

Updated **Sat 26 Dec, 02:29 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-25/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julian Strawther PTS under 10.5 | DEN @ GSW | tab | 1.95 | 1.85 | 1.55 | 64.7% | 51.0% | 54.1% | +5.6% | +26.4% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

_No long shots clear the edge threshold right now._

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ GSW | Sat 26 Dec 14:30 | 116.4–116.6 | DEN 50% | 2.01 / 1.99 | GSW +0.5 | 232.5 | GSW +3.5 covers 59%; o235.5 44% |

### DEN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Trevon Brazile (DEN), DeMar DeRozan (DEN), Rui Hachimura (DEN), Spencer Jones (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julian Strawther PTS under 10.5 | DEN @ GSW | tab | 1.95 | 1.85 | 1.55 | 64.7% | 51.0% | 54.1% | +5.6% | +26.4% | 1.5% |
| Stephen Curry PTS under 26.5 | DEN @ GSW | pointsbetau | 2.00 | 1.91 | 1.57 | 63.6% | 49.0% | 52.3% | +4.6% | +27.2% | 1.1% |
| Yaxel Lendeborg PTS under 18.5 | DEN @ GSW | sportsbet | 1.96 | 1.92 | 1.58 | 63.2% | 48.7% | 52.0% | +1.9% | +23.9% | 0.5% |
| Nikola Jokic PTS under 24.5 | DEN @ GSW | tab | 1.95 | 1.92 | 1.81 | 55.2% | 51.1% | 52.1% | +1.6% | +7.8% | 0.4% |
| Derrick Jones Jr. PTS under 11.5 | DEN @ GSW | unibet | 1.85 | 1.85 | 1.57 | 63.9% | 51.3% | 54.1% | +0.4% | +18.4% | 0.1% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 100% | 36.4<br><sub>33,39,39,26,30</sub> | 24.9<br><sub>20,33,29,15,39</sub> | 24.5 · 25.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,5,7,3,7</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.2<br><sub>2,10,10,5,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.0<br><sub>2,4,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.7 | 2.5 | 35.5 |
| Nikola Jokic | 100% | 36.2<br><sub>34,39,37,29,30</sub> | 24.4<br><sub>30,29,18,13,14</sub> | 24.5 · 24.5<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>5,11,4,8,6</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.5<br><sub>6,9,7,12,10</sub> | 8.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.5 | 0.7 | 3.5 | 44.4 |
| Christian Braun | 100% | 31.6<br><sub>32,33,33,19,18</sub> | 12.0<br><sub>9,6,9,4,9</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>7,3,5,4,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>1,3,4,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,0,2,0,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.4 | 1.1 | 18.9 |
| Cameron Johnson | 100% | 28.2<br><sub>26,27,29,20,20</sub> | 13.4<br><sub>9,8,14,12,11</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,3,5,3,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,1,0,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>1,2,2,2,1</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.1 | 0.3 | 1.1 | 19.6 |
| Derrick Jones Jr. | 100% | 26.7<br><sub>-,-,21,18,23</sub> | 10.3<br><sub>-,-,12,9,12</sub> | 10.5 · 11.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,-,3,11,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>-,-,1,0,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.2<br><sub>-,-,2,1,1</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.8 | 1.0 | 16.0 |
| Kris Dunn | 99% | 20.2<br><sub>-,-,16,20,20</sub> | 5.6<br><sub>-,-,5,4,11</sub> | 5.5 · 6.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>-,-,1,3,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>-,-,2,7,5</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>-,-,1,1,3</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 1.7 | 0.3 | 0.9 | 11.6 |
| Julian Strawther | 96% | 18.0<br><sub>16,22,9,17,21</sub> | 9.3<br><sub>10,10,0,13,15</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>1,1,2,3,6</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.3<br><sub>0,2,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.1 | 0.9 | 13.3 |
| Marvin Bagley III | 99% | 15.9<br><sub>14,20,11,19,14</sub> | 7.4<br><sub>10,6,6,13,2</sub> |  | 4.2<br><sub>1,5,2,6,3</sub> |  | 0.9<br><sub>2,0,0,1,1</sub> |  | 0.4<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 12.4 |
| Ryan Nembhard | 80% | 11.1<br><sub>15,9,-,9,5</sub> | 3.7<br><sub>5,0,-,2,1</sub> |  | 1.2<br><sub>2,2,-,0,1</sub> |  | 2.2<br><sub>3,2,-,4,0</sub> |  | 0.2<br><sub>1,0,-,0,0</sub> |  | 0.5 | 0.1 | 0.7 | 7.1 |
| Bryce Hopkins | 52% | 10.9<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 5.7 |
| Cam Whitmore | 67% | 10.2<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 7.5 |
| Tyus Jones | 58% | 8.5<br><sub>-,-,-,5,3</sub> | 2.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,2,0</sub> |  | 1.4<br><sub>-,-,-,1,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.3 |
| Alpha Diallo | 58% | 8.2<br><sub>-,-,-,9,5</sub> | 2.8<br><sub>-,-,-,3,3</sub> |  | 1.3<br><sub>-,-,-,2,1</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.2<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 4.7 |
| DaRon Holmes II | 58% | 7.0<br><sub>-,-,-,-,4</sub> | 2.9<br><sub>-,-,-,-,2</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.7 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 33.0<br><sub>31,37,34,33,37</sub> | 17.1<br><sub>26,14,15,29,24</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>4,6,5,4,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>4,4,3,11,1</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.5<br><sub>2,2,3,7,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.2 | 1.6 | 26.5 |
| Yaxel Lendeborg | 100% | 31.4<br><sub>29,29,34,33,34</sub> | 16.9<br><sub>15,6,26,13,9</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>5,2,6,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>4,6,4,6,8</sub> | 3.5<br><sub>o 60% · u 40%</sub> | 1.6<br><sub>1,0,2,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.7 | 2.3 | 28.4 |
| Stephen Curry | 100% | 29.4<br><sub>-,34,31,-,31</sub> | 24.3<br><sub>-,19,31,-,32</sub> | 26.5 · 26.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>-,7,2,-,10</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>-,7,6,-,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.0<br><sub>-,2,6,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 0.9 | 0.3 | 2.2 | 33.0 |
| Draymond Green | 100% | 26.3<br><sub>25,-,-,-,31</sub> | 5.8<br><sub>0,-,-,-,4</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>5,-,-,-,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>0,-,-,-,0</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.6 | 2.2 | 16.3 |
| Gui Santos | 100% | 23.6<br><sub>25,27,24,27,23</sub> | 10.1<br><sub>16,12,2,18,2</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>2,4,5,3,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.6<br><sub>2,2,3,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 0.8 | 0.3 | 1.3 | 16.8 |
| Charles Bassey | 99% | 18.4<br><sub>19,24,29,30,16</sub> | 8.6<br><sub>4,8,13,13,12</sub> | 7.5 · 8.5<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>6,4,13,13,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>2,4,3,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.8 | 1.0 | 16.5 |
| Brandon Williams | 98% | 16.5<br><sub>17,18,19,16,16</sub> | 10.1<br><sub>11,12,11,4,17</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,0,3,1,1</sub> |  | 2.4<br><sub>1,2,2,3,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>1,0,0,0,2</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 0.7 | 0.3 | 1.3 | 14.5 |
| Georges Niang | 99% | 14.6<br><sub>14,14,17,15,16</sub> | 6.0<br><sub>2,2,2,11,5</sub> |  | 2.1<br><sub>3,1,1,2,4</sub> |  | 1.1<br><sub>0,3,3,3,2</sub> |  | 0.9<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 9.3 |
| Al Horford | 99% | 14.4<br><sub>15,22,18,-,13</sub> | 5.0<br><sub>5,9,2,-,0</sub> |  | 3.0<br><sub>0,6,3,-,1</sub> |  | 1.6<br><sub>1,4,1,-,0</sub> |  | 0.7<br><sub>1,3,0,-,0</sub> |  | 0.3 | 0.7 | 0.4 | 9.6 |
| Gary Payton II | 98% | 14.4<br><sub>17,24,19,13,13</sub> | 6.0<br><sub>4,18,11,4,4</sub> |  | 2.8<br><sub>4,3,7,3,5</sub> |  | 1.3<br><sub>1,3,5,1,1</sub> |  | 0.4<br><sub>0,2,1,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.1 |
| Will Richard | 88% | 14.4<br><sub>21,13,16,25,11</sub> | 4.5<br><sub>6,12,3,15,0</sub> |  | 1.9<br><sub>3,1,6,2,0</sub> |  | 0.9<br><sub>0,1,0,1,0</sub> |  | 0.5<br><sub>0,4,1,1,0</sub> |  | 0.6 | 0.1 | 0.5 | 7.2 |
| LJ Cryer | 52% | 8.6<br><sub>15,-,-,15,-</sub> | 4.5<br><sub>10,-,-,5,-</sub> |  | 0.8<br><sub>4,-,-,2,-</sub> |  | 0.9<br><sub>0,-,-,1,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.2 | 0.0 | 0.4 | 6.2 |
| Graham Ike | 58% | 7.3<br><sub>6,-,-,18,-</sub> | 3.0<br><sub>1,-,-,4,-</sub> |  | 1.6<br><sub>1,-,-,2,-</sub> |  | 1.1<br><sub>2,-,-,4,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.7 |
| Malevy Leons | 48% | 6.4<br><sub>7,-,-,14,-</sub> | 2.0<br><sub>6,-,-,2,-</sub> |  | 1.2<br><sub>0,-,-,3,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.1<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-25/`._
