# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 02:03 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 13.20 | 9.68 | 4.66 | 21.5% | 7.1% | 10.3% | +36.4% | +183.5% | 0.8% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 26.00 | 21.05 | 11.47 | 8.7% | 3.6% | 4.8% | +23.5% | +126.6% | 0.2% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 18.00 | 15.04 | 8.59 | 11.7% | 5.2% | 6.7% | +19.7% | +109.6% | 0.3% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 18.40 | 15.80 | 9.41 | 10.6% | 5.1% | 6.3% | +16.5% | +95.6% | 0.2% |
| Brandon Ingram PRA over 39.5 (40+) | DEN @ LAC | draftkings | 12.80 | 11.15 | 6.82 | 14.7% | 7.3% | 9.0% | +14.8% | +87.8% | 0.3% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 7.00 | 6.11 | 3.74 | 26.7% | 13.4% | 16.4% | +14.6% | +86.9% | 0.6% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 10.10 | 8.91 | 5.57 | 18.0% | 9.2% | 11.2% | +13.3% | +81.4% | 0.4% |
| Brandon Ingram AST over 7.5 (8+) | DEN @ LAC | draftkings | 14.60 | 12.99 | 8.23 | 12.2% | 6.4% | 7.7% | +12.4% | +77.5% | 0.2% |
| Brandon Ingram PRA over 44.5 (45+) | DEN @ LAC | draftkings | 24.00 | 21.51 | 13.79 | 7.2% | 3.9% | 4.7% | +11.7% | +74.1% | 0.1% |
| Brandon Ingram PRA over 34.5 (35+) | DEN @ LAC | draftkings | 6.12 | 5.59 | 3.73 | 26.8% | 15.3% | 17.9% | +9.4% | +64.0% | 0.5% |
| Luka Doncic STL over 3.5 (4+) | IND @ LAL | draftkings | 12.20 | 11.17 | 7.49 | 13.4% | 7.7% | 8.9% | +9.2% | +62.9% | 0.2% |
| Brandon Ingram PR over 34.5 (35+) | DEN @ LAC | draftkings | 11.80 | 10.82 | 7.27 | 13.8% | 7.9% | 9.2% | +9.0% | +62.3% | 0.2% |
| Baba Miller STL over 1.5 (2+) | DEN @ LAC | draftkings | 7.20 | 6.65 | 4.53 | 22.1% | 13.0% | 15.0% | +8.3% | +59.0% | 0.3% |
| LAC to win | DEN @ LAC | unibet | 5.10 | 4.72 | 3.67 | 27.2% | 21.2% | 21.2% | +8.1% | +38.8% | 0.5% |
| Brandon Ingram AST over 5.5 (6+) | DEN @ LAC | draftkings | 4.76 | 4.45 | 3.11 | 32.1% | 19.6% | 22.4% | +6.9% | +52.8% | 0.5% |
| Luka Doncic STL over 2.5 (3+) | IND @ LAL | draftkings | 5.08 | 4.80 | 3.43 | 29.2% | 18.4% | 20.8% | +5.9% | +48.3% | 0.4% |
| Brook Lopez AST over 3.5 (4+) | DEN @ LAC | draftkings | 7.80 | 7.41 | 5.37 | 18.6% | 12.0% | 13.5% | +5.2% | +45.4% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 3.21 | 2.77 | 1.67 | 60.0% | 29.1% | 36.1% | +15.9% | +92.7% | 1.8% |
| Baba Miller PRA over 14.5 (15+) | DEN @ LAC | draftkings | 2.13 | 1.99 | 1.39 | 71.8% | 43.9% | 50.2% | +6.9% | +52.9% | 1.5% |
| Baba Miller PA over 9.5 (10+) | DEN @ LAC | draftkings | 1.92 | 1.80 | 1.26 | 79.4% | 48.7% | 55.7% | +6.7% | +52.2% | 1.8% |
| Baba Miller PR over 14.5 (15+) | DEN @ LAC | draftkings | 2.68 | 2.54 | 1.83 | 54.7% | 34.9% | 39.4% | +5.5% | +46.5% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ LAL | Tue 22 Dec 14:00 | 107.7–120.0 | IND 19% | 5.32 / 1.23 | LAL -12.5 | 227.5 | LAL -10.5 covers 55%; o231.5 41% |
| DEN @ LAC | Tue 22 Dec 14:30 | 118.7–110.1 | DEN 73% | 1.37 / 3.67 | LAC +8.5 | 228.5 | LAC +10.5 covers 56%; o228.5 50% |

### IND @ LAL
Out: Adou Thiero (LAL), Tyrese Haliburton (IND), Quenton Jackson (IND), T.J. McConnell (IND), Ben Sheppard (IND), Braden Smith (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 10.5 | IND @ LAL | pointsbetau | 2.10 | 2.03 | 1.86 | 53.8% | 47.9% | 49.2% | +3.3% | +13.0% | 0.8% |
| Ivica Zubac PTS under 13.5 | IND @ LAL | tab | 1.95 | 1.91 | 1.72 | 58.3% | 50.6% | 52.4% | +2.2% | +13.8% | 0.6% |
| Luka Doncic STL over 1.5 (2+) | IND @ LAL | draftkings | 2.32 | 2.30 | 1.84 | 54.2% | 40.3% | 43.4% | +0.8% | +25.8% | 0.1% |
| Obi Toppin PTS under 10.5 | IND @ LAL | pointsbetau | 2.00 | 1.99 | 1.88 | 53.2% | 49.4% | 50.2% | +0.5% | +6.4% | 0.1% |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 100% | 33.9<br><sub>28,38,29,37,33</sub> | 14.6<br><sub>4,11,8,10,21</sub> | 14.5 · 13.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>3,3,2,5,5</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 9.4<br><sub>4,10,6,9,10</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>0,3,0,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.1 | 3.0 | 26.9 |
| Pascal Siakam | 100% | 32.7<br><sub>28,30,23,36,36</sub> | 20.9<br><sub>20,19,14,18,24</sub> | 21.5 · 21.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>6,5,2,1,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.3 | 2.3 | 30.2 |
| Aaron Nesmith | 100% | 32.0<br><sub>33,34,23,33,31</sub> | 14.7<br><sub>10,32,13,22,16</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>6,6,1,2,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>2,6,3,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.3 | 1.9 | 21.4 |
| Kelly Oubre Jr. | 98% | 29.1<br><sub>33,31,30,24,26</sub> | 13.7<br><sub>14,8,33,9,12</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,4,2,3,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6<br><sub>2,2,8,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.4 | 19.1 |
| Ivica Zubac | 100% | 28.9<br><sub>32,36,24,28,29</sub> | 13.1<br><sub>14,28,7,16,16</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 10.8<br><sub>13,16,8,10,13</sub> | 10.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 2.0 | 25.9 |
| Jalen Slawson | 100% | 22.6<br><sub>9,14,21,27,13</sub> | 6.3<br><sub>3,5,5,8,0</sub> |  | 4.9<br><sub>0,2,7,9,2</sub> |  | 2.3<br><sub>2,0,4,4,1</sub> |  | 0.6<br><sub>1,1,1,1,0</sub> |  | 1.3 | 0.8 | 1.2 | 13.6 |
| Obi Toppin | 98% | 20.5<br><sub>20,18,24,21,17</sub> | 10.8<br><sub>9,9,15,9,16</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,4,4,1,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>0,3,2,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.5<br><sub>1,1,3,3,4</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.2 | 1.2 | 16.6 |
| Blake Wesley | 63% | 15.1<br><sub>-,-,-,-,16</sub> | 5.3<br><sub>-,-,-,-,7</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 2.3<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 1.1 | 9.3 |
| Larry Nance Jr. | 72% | 13.3<br><sub>-,10,10,-,16</sub> | 4.3<br><sub>-,0,2,-,7</sub> |  | 2.7<br><sub>-,0,1,-,3</sub> |  | 0.9<br><sub>-,2,1,-,2</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 7.9 |
| Jay Huff | 67% | 12.3<br><sub>16,2,10,10,-</sub> | 5.2<br><sub>13,0,5,0,-</sub> |  | 2.3<br><sub>5,0,3,1,-</sub> |  | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.6<br><sub>3,0,0,0,-</sub> |  | 0.3 | 0.6 | 0.6 | 8.3 |
| Jarace Walker | 52% | 12.3<br><sub>-,-,10,1,-</sub> | 4.8<br><sub>-,-,6,0,-</sub> |  | 2.8<br><sub>-,-,2,0,-</sub> |  | 1.4<br><sub>-,-,2,0,-</sub> |  | 0.5<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.9 |
| Johnny Furphy | 96% | 11.9<br><sub>-,-,-,-,7</sub> | 3.2<br><sub>-,-,-,-,0</sub> |  | 2.7<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 7.0 |
| Kobe Brown | 63% | 11.6<br><sub>-,-,-,1,-</sub> | 4.0<br><sub>-,-,-,2,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.1 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 100% | 36.2<br><sub>-,-,35,37,-</sub> | 34.9<br><sub>-,-,42,42,-</sub> | 34.5 · 33.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 8.4<br><sub>-,-,4,11,-</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9 | 0.5 | 4.1 | 50.5 |
| Austin Reaves | 100% | 35.6<br><sub>35,36,39,38,36</sub> | 23.6<br><sub>34,31,35,35,27</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.4 | 2.8 | 33.8 |
| Walker Kessler | 100% | 30.8<br><sub>35,34,34,30,35</sub> | 10.7<br><sub>12,10,7,12,12</sub> | 11.5 · 10.5<br><sub>o 46% · u 54%</sub> | 11.6<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.4 | 1.4 | 24.2 |
| Quentin Grimes | 99% | 29.5<br><sub>39,40,32,31,37</sub> | 12.1<br><sub>24,19,14,9,25</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 3.3<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.4 | 1.4 | 18.6 |
| Jake LaRavia | 100% | 26.7<br><sub>24,29,28,34,37</sub> | 7.6<br><sub>2,15,6,11,13</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.6 | 0.9 | 14.1 |
| Ziaire Williams | 99% | 19.6<br><sub>21,17,13,20,32</sub> | 7.0<br><sub>5,4,3,3,14</sub> |  | 2.5<br><sub>2,3,3,1,6</sub> |  | 1.1<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.6 | 10.6 |
| Matisse Thybulle | 100% | 19.0<br><sub>26,27,25,6,-</sub> | 5.2<br><sub>10,9,0,0,-</sub> | 5.5 · 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>5,2,4,0,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>3,0,2,0,-</sub> |  | 0.7<br><sub>1,1,0,0,-</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.9 | 0.6 | 0.6 | 8.5 |
| Collin Sexton | 99% | 16.3<br><sub>20,18,11,17,23</sub> | 9.6<br><sub>16,9,6,8,14</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>1,3,0,1,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.2 | 1.3 | 13.4 |
| Sandro Mamukelashvili | 99% | 16.2<br><sub>17,22,17,9,19</sub> | 6.6<br><sub>10,9,4,0,6</sub> | 6.5 · 6.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>1,3,0,2,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.6 | 0.4 | 0.5 | 11.3 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Jarred Vanderbilt | 63% | 7.8<br><sub>-,4,-,-,11</sub> | 1.8<br><sub>-,2,-,-,0</sub> |  | 2.4<br><sub>-,3,-,-,5</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| Carson Cooper | 35% | 6.9<br><sub>13,-,-,-,-</sub> | 2.1<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>4,-,-,-,-</sub> |  | 0.9<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.2 |
| Kevon Looney | 8% | 6.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Cameron Carr | 48% | 6.5<br><sub>-,-,-,-,8</sub> | 2.9<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |
| Jaden Hardy | 16% | 6.0<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.3 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.1 |
| Bronny James | 36% | 5.0<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus PTS over 10.5 (11+) | DEN @ LAC | sportsbet | 2.05 | 1.99 | 1.73 | 57.8% | 48.0% | 50.2% | +2.9% | +18.4% | 0.7% |
| Aaron Gordon PTS under 12.5 | DEN @ LAC | draftkings | 2.00 | 1.95 | 1.91 | 52.4% | 51.0% | 51.3% | +2.6% | +4.8% | 0.7% |
| Kobe Sanders PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.07 | 2.03 | 1.73 | 57.9% | 46.9% | 49.4% | +2.2% | +19.7% | 0.5% |
| Brook Lopez PTS over 11.5 (12+) | DEN @ LAC | draftkings | 1.96 | 1.93 | 1.69 | 59.1% | 49.5% | 51.7% | +1.4% | +15.8% | 0.4% |
| Rui Hachimura PTS under 13.5 | DEN @ LAC | tab | 1.80 | 1.78 | 1.49 | 67.3% | 53.0% | 56.3% | +1.3% | +21.1% | 0.4% |
| Keaton Wagler PTS under 15.5 | DEN @ LAC | sportsbet | 1.93 | 1.91 | 1.59 | 62.9% | 49.3% | 52.4% | +0.9% | +21.2% | 0.2% |
| Brandon Ingram PA over 20.5 (21+) | DEN @ LAC | draftkings | 1.94 | 1.93 | 1.59 | 62.9% | 48.6% | 51.8% | +0.8% | +22.2% | 0.2% |
| Brandon Ingram PTS over 16.5 (17+) | DEN @ LAC | draftkings | 1.91 | 1.90 | 1.65 | 60.7% | 50.4% | 52.7% | +0.7% | +15.9% | 0.2% |
| Kobe Sanders PTS over 8.5 (9+) | DEN @ LAC | neds | 1.82 | 1.82 | 1.52 | 65.9% | 51.9% | 55.1% | +0.2% | +19.9% | 0.1% |
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.41 | 2.41 | 1.95 | 51.2% | 38.8% | 41.6% | +0.2% | +23.3% | 0.0% |
| Rui Hachimura PTS under 12.5 | DEN @ LAC | betright | 1.94 | 1.94 | 1.64 | 60.9% | 48.7% | 51.5% | +0.1% | +18.3% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.9<br><sub>17,31,20,33,29</sub> | 24.5 · 24.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.6 | 2.4 | 32.7 |
| Nikola Jokic | 99% | 33.5<br><sub>32,30,34,39,37</sub> | 23.8<br><sub>18,19,30,29,18</sub> | 24.5 · 24.5<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · 11.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.7<br><sub>-,-,-,-,9</sub> | 12.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 0.9 | 17.9 |
| Cameron Johnson | 99% | 26.1<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · 12.5<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 17.7 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.6 | 0.8 | 12.4 |
| DeMar DeRozan | 98% | 17.7<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.4<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
| Marvin Bagley III | 99% | 13.0<br><sub>12,15,14,20,11</sub> | 6.5<br><sub>5,8,10,6,6</sub> |  | 3.6<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 10.7 |
| Julian Strawther | 91% | 12.8<br><sub>23,16,16,22,9</sub> | 6.5<br><sub>17,17,10,10,0</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.1<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Spencer Jones | 72% | 9.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Ryan Nembhard | 67% | 7.9<br><sub>11,16,15,9,-</sub> | 2.7<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.6<br><sub>2,3,3,2,-</sub> |  | 0.2<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Alpha Diallo | 47% | 6.1<br><sub>4,3,-,-,-</sub> | 2.2<br><sub>2,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 99% | 31.9<br><sub>21,24,20,26,36</sub> | 12.3<br><sub>5,3,3,8,25</sub> | 10.5 · 10.5<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.1 | 1.5 | 21.1 |
| Brandon Ingram | 98% | 31.3<br><sub>35,41,26,9,30</sub> | 19.6<br><sub>18,22,12,5,22</sub> | 16.5 · 16.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>4,6,4,4,3</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>8,6,1,3,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.5<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.7 | 2.7 | 29.2 |
| Aaron Gordon | 99% | 28.8<br><sub>18,26,27,-,-</sub> | 13.0<br><sub>2,5,8,-,-</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>3,4,8,-,-</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 3.0<br><sub>5,3,2,-,-</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,0,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.5 | 1.4 | 21.4 |
| Kobe Sanders | 93% | 28.8<br><sub>14,14,24,26,29</sub> | 11.2<br><sub>6,6,9,6,9</sub> | 8.5 · 9.5<br><sub>o 55% · u 45%</sub> | 3.2<br><sub>1,3,3,2,0</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>0,1,2,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.3 | 17.1 |
| Keaton Wagler | 99% | 28.5<br><sub>16,17,26,24,28</sub> | 14.2<br><sub>10,7,14,20,9</sub> | 15.5 · 15.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>8,2,3,4,3</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.7<br><sub>1,3,2,1,2</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 1.8 | 21.9 |
| Brook Lopez | 99% | 27.4<br><sub>23,27,22,18,28</sub> | 13.7<br><sub>7,0,7,9,21</sub> | 11.5 · 11.5<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.6 | 0.9 | 1.1 | 21.2 |
| Baba Miller | 72% | 26.1<br><sub>14,-,16,31,26</sub> | 11.6<br><sub>16,-,4,7,15</sub> |  | 4.4<br><sub>2,-,2,5,9</sub> |  | 3.1<br><sub>0,-,1,3,3</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.6 | 1.3 | 19.1 |
| Yanic Konan Niederhauser | 88% | 20.7<br><sub>-,-,-,20,-</sub> | 7.0<br><sub>-,-,-,9,-</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 5.2<br><sub>-,-,-,7,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 1.1 | 1.4 | 13.0 |
| Gradey Dick | 63% | 19.4<br><sub>-,-,9,18,17</sub> | 8.4<br><sub>-,-,9,5,5</sub> |  | 3.0<br><sub>-,-,2,0,6</sub> |  | 1.2<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Cam Christie | 52% | 14.9<br><sub>-,-,-,15,-</sub> | 5.4<br><sub>-,-,-,7,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.6 | 0.1 | 0.8 | 8.7 |
| Jalen Pickett | 38% | 14.1<br><sub>-,-,-,12,-</sub> | 5.3<br><sub>-,-,-,8,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.6 |
| Zeke Nnaji | 52% | 14.0<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.6 | 0.6 | 8.7 |
| Nick Martinelli | 52% | 12.3<br><sub>-,-,3,11,-</sub> | 4.9<br><sub>-,-,0,4,-</sub> |  | 3.3<br><sub>-,-,1,5,-</sub> |  | 1.3<br><sub>-,-,0,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
