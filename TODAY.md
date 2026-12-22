# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 01:03 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 19.5 (20+) | DEN @ LAC | draftkings | 29.00 | 22.03 | 11.02 | 9.1% | 3.2% | 4.5% | +31.8% | +163.1% | 0.3% |
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 10.30 | 8.42 | 4.66 | 21.5% | 9.1% | 11.9% | +22.3% | +121.2% | 0.6% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 23.00 | 19.57 | 11.47 | 8.7% | 4.1% | 5.1% | +17.6% | +100.5% | 0.2% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 16.60 | 14.31 | 8.59 | 11.7% | 5.6% | 7.0% | +16.0% | +93.3% | 0.3% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 10.60 | 9.19 | 5.57 | 18.0% | 8.8% | 10.9% | +15.4% | +90.4% | 0.4% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 17.20 | 15.13 | 9.41 | 10.6% | 5.4% | 6.6% | +13.7% | +82.8% | 0.2% |
| Brandon Ingram AST over 7.5 (8+) | DEN @ LAC | draftkings | 14.40 | 12.87 | 8.23 | 12.2% | 6.5% | 7.8% | +11.9% | +75.0% | 0.2% |
| Andrew Nembhard AST over 13.5 (14+) | IND @ LAL | draftkings | 15.20 | 13.61 | 8.71 | 11.5% | 6.2% | 7.3% | +11.8% | +74.6% | 0.2% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 6.41 | 5.77 | 3.74 | 26.7% | 14.6% | 17.3% | +11.0% | +71.2% | 0.5% |
| Luka Doncic PRA over 69.5 (70+) | IND @ LAL | draftkings | 14.80 | 13.55 | 9.05 | 11.1% | 6.3% | 7.4% | +9.3% | +63.5% | 0.2% |
| Andrew Nembhard AST over 11.5 (12+) | IND @ LAL | draftkings | 6.83 | 6.29 | 4.26 | 23.5% | 13.7% | 15.9% | +8.6% | +60.4% | 0.4% |
| LAC to win | DEN @ LAC | unibet | 5.10 | 4.72 | 3.67 | 27.2% | 21.2% | 21.2% | +8.1% | +38.8% | 0.5% |
| Baba Miller STL over 1.5 (2+) | DEN @ LAC | draftkings | 6.80 | 6.40 | 4.53 | 22.1% | 13.7% | 15.6% | +6.3% | +50.1% | 0.3% |
| Brandon Ingram AST over 5.5 (6+) | DEN @ LAC | draftkings | 4.64 | 4.38 | 3.11 | 32.1% | 20.1% | 22.9% | +6.0% | +49.0% | 0.4% |
| Luka Doncic PTS over 54.5 (55+) | IND @ LAL | draftkings | 17.20 | 16.31 | 11.76 | 8.5% | 5.4% | 6.1% | +5.4% | +46.2% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.86 | 2.57 | 1.67 | 60.0% | 32.7% | 38.9% | +11.1% | +71.7% | 1.5% |
| Baba Miller PA over 9.5 (10+) | DEN @ LAC | draftkings | 1.86 | 1.76 | 1.26 | 79.4% | 50.2% | 56.8% | +5.8% | +47.9% | 1.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ LAL | Tue 22 Dec 14:00 | 108.1–120.1 | IND 20% | 5.10 / 1.24 | LAL -11.5 | 228.5 | LAL -9.5 covers 57%; o232.5 40% |
| DEN @ LAC | Tue 22 Dec 14:30 | 118.7–110.1 | DEN 73% | 1.37 / 3.67 | LAC +8.5 | 228.5 | LAC +10.5 covers 56%; o229.5 48% |

### IND @ LAL
Out: Adou Thiero (LAL), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes PR over 14.5 (15+) | IND @ LAL | draftkings | 2.16 | 2.13 | 1.91 | 52.2% | 45.3% | 46.9% | +1.3% | +12.9% | 0.3% |
| Quentin Grimes PA over 13.5 (14+) | IND @ LAL | draftkings | 1.94 | 1.94 | 1.76 | 56.8% | 50.0% | 51.5% | +0.1% | +10.3% | 0.0% |
| Andrew Nembhard RA over 10.5 (11+) | IND @ LAL | draftkings | 2.01 | 2.01 | 1.64 | 60.9% | 46.6% | 49.8% | +0.1% | +22.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.1–120.1 | IND 20% | 5.10 / 1.24 | LAL -11.5 | 228.5 | LAL -9.5 covers 57%; o232.5 40% |
| Expected (weighted by chance each plays) | 108.2–119.8 | IND 20% | 4.97 / 1.25 | LAL -11.5 | 227.5 | LAL -9.5 covers 57%; o232.5 40% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| T.J. McConnell (IND) | Questionable | 55% | 17.6 | 8.7 | 2.3 | 5.6 | 0.2 | 1.2 | 0.2 | 1.5 | 16.6 | small |
| Johnny Furphy (IND) | Questionable | 55% | 12.2 | 3.3 | 2.7 | 1.0 | 0.3 | 0.5 | 0.1 | 0.6 | 7.1 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.7<br><sub>28,38,29,37,33</sub> | 14.8<br><sub>4,11,8,10,21</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,3,2,5,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>4,10,6,9,10</sub> | 7.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>0,3,0,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.1 | 2.8 | 26.8 |
| Pascal Siakam | 98% | 32.6<br><sub>28,30,23,36,36</sub> | 21.7<br><sub>20,19,14,18,24</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>6,5,2,1,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.3 | 2.4 | 30.8 |
| Aaron Nesmith | 96% | 32.0<br><sub>33,34,23,33,31</sub> | 14.8<br><sub>10,32,13,22,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,6,1,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,6,3,3,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.3 | 1.8 | 21.6 |
| Kelly Oubre Jr. | 98% | 29.4<br><sub>33,31,30,24,26</sub> | 14.0<br><sub>14,8,33,9,12</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>7,4,2,3,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,2,8,0,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.1 | 0.5 | 1.4 | 19.6 |
| Ivica Zubac | 98% | 28.4<br><sub>32,36,24,28,29</sub> | 13.2<br><sub>14,28,7,16,16</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 10.7<br><sub>13,16,8,10,13</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.9 | 25.8 |
| Obi Toppin | 98% | 21.4<br><sub>20,18,24,21,17</sub> | 11.3<br><sub>9,9,15,9,16</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>5,4,4,1,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>0,3,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,1,3,3,4</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.3 | 17.4 |
| Jalen Slawson | 98% | 16.9<br><sub>9,14,21,27,13</sub> | 4.8<br><sub>3,5,5,8,0</sub> |  | 3.7<br><sub>0,2,7,9,2</sub> |  | 1.7<br><sub>2,0,4,4,1</sub> |  | 0.4<br><sub>1,1,1,1,0</sub> |  | 1.0 | 0.6 | 0.9 | 10.2 |
| Blake Wesley | 63% | 15.7<br><sub>-,-,-,-,16</sub> | 5.5<br><sub>-,-,-,-,7</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 1.1 | 9.7 |
| Larry Nance Jr. | 72% | 14.2<br><sub>-,10,10,-,16</sub> | 4.8<br><sub>-,0,2,-,7</sub> |  | 2.9<br><sub>-,0,1,-,3</sub> |  | 0.9<br><sub>-,2,1,-,2</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.7 | 0.2 | 0.7 | 8.6 |
| Kobe Brown | 63% | 13.9<br><sub>-,-,-,1,-</sub> | 4.9<br><sub>-,-,-,2,-</sub> |  | 2.4<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.2 | 0.8 | 8.6 |
| Jarace Walker | 52% | 13.7<br><sub>-,-,10,1,-</sub> | 5.6<br><sub>-,-,6,0,-</sub> |  | 3.1<br><sub>-,-,2,0,-</sub> |  | 1.4<br><sub>-,-,2,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.2 |
| Jay Huff | 67% | 13.0<br><sub>16,2,10,10,-</sub> | 5.7<br><sub>13,0,5,0,-</sub> |  | 2.5<br><sub>5,0,3,1,-</sub> |  | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.4 | 0.6 | 0.7 | 8.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.2<br><sub>-,-,35,37,-</sub> | 35.3<br><sub>-,-,42,42,-</sub> | 34.5 · –<br><sub>o 49% · u 51%</sub> | 7.2<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.4<br><sub>-,-,4,11,-</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.9 | 0.5 | 4.1 | 50.8 |
| Austin Reaves | 99% | 35.5<br><sub>35,36,39,38,36</sub> | 23.6<br><sub>34,31,35,35,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 2.8 | 33.8 |
| Walker Kessler | 99% | 31.1<br><sub>35,34,34,30,35</sub> | 10.9<br><sub>12,10,7,12,12</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 11.7<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.5 | 1.4 | 24.6 |
| Quentin Grimes | 99% | 29.5<br><sub>39,40,32,31,37</sub> | 12.2<br><sub>24,19,14,9,25</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.4 | 1.4 | 18.6 |
| Jake LaRavia | 99% | 26.2<br><sub>24,29,28,34,37</sub> | 7.5<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.0<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.5 | 0.9 | 13.8 |
| Ziaire Williams | 99% | 19.8<br><sub>21,17,13,20,32</sub> | 7.2<br><sub>5,4,3,3,14</sub> |  | 2.6<br><sub>2,3,3,1,6</sub> |  | 1.1<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.6 | 10.8 |
| Collin Sexton | 99% | 16.3<br><sub>20,18,11,17,23</sub> | 9.6<br><sub>16,9,6,8,14</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0<br><sub>1,3,0,1,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.2 | 1.3 | 13.5 |
| Sandro Mamukelashvili | 99% | 16.2<br><sub>17,22,17,9,19</sub> | 6.6<br><sub>10,9,4,0,6</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 3.5<br><sub>1,3,0,2,6</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.4 | 0.5 | 11.3 |
| Matisse Thybulle | 99% | 16.1<br><sub>26,27,25,6,-</sub> | 4.5<br><sub>10,9,0,0,-</sub> | 5.5 · –<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>5,2,4,0,-</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.8<br><sub>3,0,2,0,-</sub> |  | 0.6<br><sub>1,1,0,0,-</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.6 | 0.5 | 0.5 | 7.3 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Jarred Vanderbilt | 63% | 7.9<br><sub>-,4,-,-,11</sub> | 1.8<br><sub>-,2,-,-,0</sub> |  | 2.4<br><sub>-,3,-,-,5</sub> |  | 0.6<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| Carson Cooper | 35% | 6.9<br><sub>13,-,-,-,-</sub> | 2.1<br><sub>4,-,-,-,-</sub> |  | 2.1<br><sub>4,-,-,-,-</sub> |  | 0.9<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Kevon Looney | 8% | 6.6<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.4 |
| Cameron Carr | 48% | 6.5<br><sub>-,-,-,-,8</sub> | 3.0<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |
| Jaden Hardy | 16% | 6.0<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.3 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |
| Bronny James | 36% | 5.0<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram PA over 20.5 (21+) | DEN @ LAC | draftkings | 1.94 | 1.93 | 1.59 | 62.9% | 48.5% | 51.8% | +0.6% | +22.2% | 0.2% |
| Brook Lopez PR over 16.5 (17+) | DEN @ LAC | draftkings | 1.97 | 1.96 | 1.69 | 59.3% | 48.5% | 50.9% | +0.4% | +16.9% | 0.1% |
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.41 | 2.41 | 1.95 | 51.2% | 38.8% | 41.6% | +0.2% | +23.3% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.9<br><sub>17,31,20,33,29</sub> | 24.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 2.4 | 32.7 |
| Nikola Jokic | 99% | 33.5<br><sub>32,30,34,39,37</sub> | 23.8<br><sub>18,19,30,29,18</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.7<br><sub>-,-,-,-,9</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 0.9 | 17.9 |
| Cameron Johnson | 99% | 26.1<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.9 | 17.7 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.6 | 0.8 | 12.4 |
| DeMar DeRozan | 98% | 17.7<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> |  | 1.9<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.4<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
| Marvin Bagley III | 99% | 13.0<br><sub>12,15,14,20,11</sub> | 6.5<br><sub>5,8,10,6,6</sub> |  | 3.6<br><sub>3,2,1,5,2</sub> |  | 0.7<br><sub>0,0,2,0,0</sub> |  | 0.3<br><sub>1,0,2,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 10.7 |
| Julian Strawther | 91% | 12.8<br><sub>23,16,16,22,9</sub> | 6.5<br><sub>17,17,10,10,0</sub> |  | 1.8<br><sub>5,5,1,1,2</sub> |  | 1.1<br><sub>2,1,4,2,1</sub> |  | 0.8<br><sub>3,2,0,2,0</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Spencer Jones | 72% | 9.3<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Ryan Nembhard | 67% | 7.9<br><sub>11,16,15,9,-</sub> | 2.7<br><sub>0,5,5,0,-</sub> |  | 0.8<br><sub>2,0,2,2,-</sub> |  | 1.6<br><sub>2,3,3,2,-</sub> |  | 0.2<br><sub>0,1,1,0,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Tyus Jones | 48% | 6.2<br><sub>4,3,-,-,-</sub> | 1.8<br><sub>0,0,-,-,-</sub> |  | 0.6<br><sub>0,0,-,-,-</sub> |  | 1.1<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.4 |
| Alpha Diallo | 47% | 6.1<br><sub>4,3,-,-,-</sub> | 2.2<br><sub>2,0,-,-,-</sub> |  | 1.1<br><sub>1,1,-,-,-</sub> |  | 0.5<br><sub>0,0,-,-,-</sub> |  | 0.1<br><sub>0,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus | 99% | 31.9<br><sub>21,24,20,26,36</sub> | 12.3<br><sub>5,3,3,8,25</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.1 | 1.5 | 21.1 |
| Brandon Ingram | 98% | 31.3<br><sub>35,41,26,9,30</sub> | 19.6<br><sub>18,22,12,5,22</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>4,6,4,4,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>8,6,1,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.7 | 2.7 | 29.2 |
| Aaron Gordon | 99% | 28.8<br><sub>18,26,27,-,-</sub> | 13.0<br><sub>2,5,8,-,-</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.3<br><sub>3,4,8,-,-</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>5,3,2,-,-</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.4<br><sub>0,1,0,-,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.5 | 1.4 | 21.4 |
| Kobe Sanders | 93% | 28.8<br><sub>14,14,24,26,29</sub> | 11.2<br><sub>6,6,9,6,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,3,3,2,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>0,1,2,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.3 | 17.1 |
| Keaton Wagler | 99% | 28.5<br><sub>16,17,26,24,28</sub> | 14.2<br><sub>10,7,14,20,9</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>8,2,3,4,3</sub> | 5.5<br><sub>o 38% · u 62%</sub> | 3.7<br><sub>1,3,2,1,2</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.1 | 1.8 | 21.9 |
| Brook Lopez | 99% | 27.4<br><sub>23,27,22,18,28</sub> | 13.7<br><sub>7,0,7,9,21</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 0.9 | 1.1 | 21.2 |
| Baba Miller | 72% | 26.1<br><sub>14,-,16,31,26</sub> | 11.6<br><sub>16,-,4,7,15</sub> |  | 4.4<br><sub>2,-,2,5,9</sub> |  | 3.1<br><sub>0,-,1,3,3</sub> |  | 0.7<br><sub>0,-,0,1,0</sub> |  | 0.9 | 0.6 | 1.3 | 19.1 |
| Yanic Konan Niederhauser | 88% | 20.7<br><sub>-,-,-,20,-</sub> | 7.0<br><sub>-,-,-,9,-</sub> |  | 5.2<br><sub>-,-,-,7,-</sub> |  | 0.8<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 1.1 | 1.4 | 13.0 |
| Gradey Dick | 63% | 19.4<br><sub>-,-,9,18,17</sub> | 8.4<br><sub>-,-,9,5,5</sub> |  | 3.0<br><sub>-,-,2,0,6</sub> |  | 1.2<br><sub>-,-,0,0,2</sub> |  | 0.8<br><sub>-,-,1,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 12.6 |
| Cam Christie | 52% | 14.9<br><sub>-,-,-,15,-</sub> | 5.4<br><sub>-,-,-,7,-</sub> |  | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.2<br><sub>-,-,-,2,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.6 | 0.1 | 0.8 | 8.7 |
| Jalen Pickett | 38% | 14.1<br><sub>-,-,-,12,-</sub> | 5.3<br><sub>-,-,-,8,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 2.5<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.1 | 0.8 | 9.6 |
| Zeke Nnaji | 52% | 14.0<br><sub>-,-,-,-,-</sub> | 5.0<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.6 | 0.6 | 8.7 |
| Nick Martinelli | 52% | 12.3<br><sub>-,-,3,11,-</sub> | 4.9<br><sub>-,-,0,4,-</sub> |  | 3.3<br><sub>-,-,1,5,-</sub> |  | 1.3<br><sub>-,-,0,3,-</sub> |  | 0.4<br><sub>-,-,0,0,-</sub> |  | 0.4 | 0.2 | 0.7 | 9.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-21/`._
