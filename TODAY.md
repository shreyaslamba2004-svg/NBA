# NBA model · Sat 19 Dec 2026 (US date)

Updated **Sun 20 Dec, 12:53 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-19/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAL to win | LAL @ DEN | unibet | 3.45 | 3.28 | 2.53 | 39.5% | 30.5% | 30.5% | +5.1% | +36.2% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Sandro Mamukelashvili AST over 3.5 (4+) | LAL @ DEN | draftkings | 16.40 | 14.37 | 9.06 | 11.0% | 5.7% | 7.0% | +14.1% | +81.1% | 0.2% |
| Jake LaRavia AST over 5.5 (6+) | LAL @ DEN | draftkings | 17.60 | 16.58 | 11.94 | 8.4% | 5.3% | 6.0% | +6.2% | +47.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ziaire Williams PTS over 8.5 (9+) | LAL @ DEN | pointsbetau | 2.00 | 1.89 | 1.44 | 69.2% | 47.8% | 52.9% | +5.8% | +38.4% | 1.4% |
| Nikola Jokic PTS under 25.5 | LAL @ DEN | tab | 1.95 | 1.85 | 1.49 | 67.3% | 50.0% | 54.1% | +5.7% | +31.4% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAL @ DEN | Sun 20 Dec 13:00 | 115.5–119.4 | LAL 39% | 2.53 / 1.65 | DEN -4.5 | 234.5 | DEN -6.5 covers 43%; o232.5 55% |

### LAL @ DEN
Out: Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN), Luka Doncic (LAL), Adou Thiero (LAL), Matisse Thybulle (LAL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Christian Braun PTS under 11.5 | LAL @ DEN | betright | 1.96 | 1.93 | 1.71 | 58.4% | 49.7% | 51.8% | +1.5% | +14.6% | 0.4% |
| Rui Hachimura PTS under 11.5 | LAL @ DEN | pointsbetau | 2.00 | 1.97 | 1.78 | 56.1% | 49.0% | 50.7% | +1.3% | +12.2% | 0.3% |
| Jake LaRavia AST over 2.5 (3+) | LAL @ DEN | draftkings | 2.31 | 2.30 | 1.89 | 52.9% | 40.6% | 43.5% | +0.4% | +22.1% | 0.1% |
| Austin Reaves PTS under 28.5 | LAL @ DEN | tab | 1.90 | 1.90 | 1.72 | 58.2% | 51.0% | 52.7% | +0.2% | +10.7% | 0.1% |
| Ziaire Williams PTS over 9.5 (10+) | LAL @ DEN | draftkings | 1.88 | 1.88 | 1.63 | 61.4% | 50.6% | 53.2% | +0.2% | +15.8% | 0.1% |
| Jake LaRavia PA over 10.5 (11+) | LAL @ DEN | draftkings | 1.98 | 1.98 | 1.63 | 61.2% | 47.3% | 50.6% | +0.2% | +21.3% | 0.1% |
| Walker Kessler AST over 2.5 (3+) | LAL @ DEN | draftkings | 2.41 | 2.41 | 2.00 | 50.1% | 38.9% | 41.5% | +0.0% | +20.7% | 0.0% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 100% | 36.9<br><sub>39,35,36,39,38</sub> | 27.6<br><sub>26,34,31,35,35</sub> | 28.5 · 28.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>5,3,3,10,7</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,7,10,4,8</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>2,0,1,5,6</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 3.4 | 38.8 |
| Quentin Grimes | 100% | 35.3<br><sub>21,39,40,32,31</sub> | 17.5<br><sub>14,24,19,14,9</sub> | 17.5 · 16.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>1,2,8,4,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>2,3,5,1,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,2,5,3,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.3 | 2.1 | 25.6 |
| Walker Kessler | 100% | 32.8<br><sub>33,35,34,34,30</sub> | 13.5<br><sub>6,12,10,7,12</sub> | 13.5 · 12.5<br><sub>o 51% · u 49%</sub> | 11.7<br><sub>11,12,10,12,8</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>6,4,2,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.9 | 1.8 | 28.0 |
| Jake LaRavia | 100% | 31.1<br><sub>21,24,29,28,34</sub> | 9.7<br><sub>11,2,15,6,11</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>2,4,8,4,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,3,3,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0<br><sub>2,0,2,0,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.4 | 0.6 | 1.3 | 17.5 |
| Ziaire Williams | 100% | 27.4<br><sub>26,21,17,13,20</sub> | 11.8<br><sub>17,5,4,3,3</sub> | 9.5 · 9.5<br><sub>o 53% · u 47%</sub> | 3.4<br><sub>3,2,3,3,1</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>2,0,3,0,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>5,1,0,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.3 | 1.0 | 16.9 |
| Collin Sexton | 99% | 23.1<br><sub>11,20,18,11,17</sub> | 14.2<br><sub>7,16,9,6,8</sub> | 13.5 · 14.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>1,3,1,1,3</sub> |  | 3.3<br><sub>0,2,4,1,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,1,3,0,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 1.7 | 19.9 |
| Sandro Mamukelashvili | 99% | 21.2<br><sub>14,17,22,17,9</sub> | 10.1<br><sub>6,10,9,4,0</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>6,1,3,0,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,0,1,3,1</sub> |  | 1.3<br><sub>1,2,0,0,0</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.5 | 0.8 | 15.9 |
| Jarred Vanderbilt | 58% | 13.4<br><sub>9,-,4,-,-</sub> | 3.1<br><sub>0,-,2,-,-</sub> |  | 3.9<br><sub>0,-,3,-,-</sub> |  | 1.0<br><sub>1,-,0,-,-</sub> |  | 0.1<br><sub>0,-,0,-,-</sub> |  | 0.6 | 0.3 | 0.6 | 8.1 |
| Cameron Carr | 35% | 13.2<br><sub>-,-,-,-,-</sub> | 5.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.5 | 7.6 |
| Carson Cooper | 38% | 12.5<br><sub>-,13,-,-,-</sub> | 4.0<br><sub>-,4,-,-,-</sub> |  | 3.7<br><sub>-,4,-,-,-</sub> |  | 1.8<br><sub>-,4,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.6 | 9.5 |
| Jaden Hardy | 16% | 11.0<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 8.4 |
| Kevon Looney | 8% | 9.9<br><sub>-,-,-,-,-</sub> | 2.0<br><sub>-,-,-,-,-</sub> |  | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.3 | 6.4 |
| Chris Manon | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 4.6 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.1 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 100% | 33.0<br><sub>31,37,32,33,39</sub> | 21.5<br><sub>15,17,31,20,33</sub> | 24.5 · 24.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,2,5,2,5</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.6<br><sub>6,7,4,2,10</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>1,1,5,2,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.6 | 2.4 | 30.8 |
| Nikola Jokic | 100% | 32.7<br><sub>35,32,30,34,39</sub> | 22.5<br><sub>30,18,19,30,29</sub> | 25.5 · 25.5<br><sub>o 46% · u 54%</sub> | 9.8<br><sub>13,4,5,5,11</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 8.8<br><sub>10,7,10,6,9</sub> | 9.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.7 | 3.5 | 41.1 |
| Christian Braun | 100% | 28.2<br><sub>34,30,29,32,33</sub> | 11.1<br><sub>7,10,19,9,6</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>2,4,2,7,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.4<br><sub>2,4,2,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1<br><sub>1,1,3,1,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.3 | 1.1 | 17.2 |
| Cameron Johnson | 100% | 26.3<br><sub>18,21,23,26,27</sub> | 11.6<br><sub>3,13,13,9,8</sub> | 11.5 · 11.5<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>3,1,5,3,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>2,0,8,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.8<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.3 | 1.1 | 16.9 |
| Rui Hachimura | 100% | 24.8<br><sub>24,30,33,19,-</sub> | 11.5<br><sub>7,16,14,6,-</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>2,11,8,6,-</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>0,0,1,0,-</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>1,3,2,2,-</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.3 | 0.9 | 17.1 |
| Derrick Jones Jr. | 99% | 22.1<br><sub>30,25,32,20,-</sub> | 8.5<br><sub>9,6,16,8,-</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 3.4<br><sub>5,6,3,3,-</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>1,3,0,0,-</sub> |  | 0.9<br><sub>0,0,4,0,-</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.6 | 0.8 | 12.8 |
| DeMar DeRozan | 98% | 19.4<br><sub>30,23,21,22,21</sub> | 9.7<br><sub>19,15,9,17,12</sub> | 9.5 · 9.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>5,2,1,4,4</sub> |  | 2.4<br><sub>2,3,4,1,4</sub> |  | 0.2<br><sub>0,0,0,1,0</sub> |  | 0.6 | 0.2 | 1.1 | 14.0 |
| Julian Strawther | 91% | 15.5<br><sub>14,23,16,16,22</sub> | 7.8<br><sub>7,17,17,10,10</sub> |  | 2.0<br><sub>6,5,5,1,1</sub> |  | 1.4<br><sub>2,2,1,4,2</sub> |  | 1.0<br><sub>2,3,2,0,2</sub> |  | 0.5 | 0.1 | 0.8 | 11.1 |
| Kris Dunn | 99% | 15.3<br><sub>21,15,14,16,-</sub> | 4.1<br><sub>5,0,4,0,-</sub> |  | 2.2<br><sub>6,3,0,2,-</sub> |  | 2.3<br><sub>2,4,1,3,-</sub> |  | 0.3<br><sub>1,0,0,0,-</sub> |  | 1.0 | 0.2 | 0.9 | 8.6 |
| Marvin Bagley III | 99% | 14.6<br><sub>13,12,15,14,20</sub> | 7.3<br><sub>9,5,8,10,6</sub> |  | 4.0<br><sub>4,3,2,1,5</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.4<br><sub>1,1,0,2,0</sub> |  | 0.5 | 0.4 | 0.7 | 12.0 |
| Ryan Nembhard | 88% | 9.9<br><sub>17,11,16,15,9</sub> | 3.4<br><sub>11,0,5,5,0</sub> |  | 0.9<br><sub>1,2,0,2,2</sub> |  | 1.9<br><sub>3,2,3,3,2</sub> |  | 0.2<br><sub>1,0,1,1,0</sub> |  | 0.4 | 0.1 | 0.8 | 6.2 |
| Spencer Jones | 96% | 8.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 3.8 |
| Alpha Diallo | 52% | 6.0<br><sub>-,4,3,-,-</sub> | 2.2<br><sub>-,2,0,-,-</sub> |  | 0.9<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |
| Tyus Jones | 52% | 6.0<br><sub>-,4,3,-,-</sub> | 1.6<br><sub>-,0,0,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 1.1<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-19/`._
