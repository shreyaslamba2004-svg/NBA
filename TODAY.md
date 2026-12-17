# NBA model · Wed 16 Dec 2026 (US date)

Updated **Thu 17 Dec, 12:53 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-16/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIN to win | LAL @ MIN | draftkings | 1.93 | 1.74 | 2.01 | 49.7% | 57.4% | 57.4% | +11.0% | -3.9% | 2.0% |
| Ayo Dosunmu AST over 5.5 (6+) | LAL @ MIN | draftkings | 3.97 | 3.71 | 2.62 | 38.1% | 23.5% | 27.0% | +7.1% | +51.4% | 0.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu AST over 7.5 (8+) | LAL @ MIN | draftkings | 12.40 | 10.75 | 6.66 | 15.0% | 7.5% | 9.3% | +15.3% | +86.2% | 0.3% |
| Ayo Dosunmu PTS over 29.5 (30+) | LAL @ MIN | draftkings | 13.20 | 11.71 | 7.54 | 13.3% | 7.1% | 8.5% | +12.7% | +75.0% | 0.3% |
| Luka Doncic PTS over 54.5 (55+) | LAL @ MIN | draftkings | 29.00 | 26.46 | 17.91 | 5.6% | 3.2% | 3.8% | +9.6% | +61.9% | 0.1% |
| Ayo Dosunmu PTS over 34.5 (35+) | LAL @ MIN | draftkings | 28.00 | 25.58 | 17.40 | 5.8% | 3.3% | 3.9% | +9.4% | +60.9% | 0.1% |
| Ayo Dosunmu PTS over 24.5 (25+) | LAL @ MIN | draftkings | 5.29 | 4.99 | 3.60 | 27.8% | 17.7% | 20.1% | +6.1% | +47.1% | 0.4% |
| Luka Doncic PRA over 69.5 (70+) | LAL @ MIN | draftkings | 22.00 | 20.75 | 14.99 | 6.7% | 4.2% | 4.8% | +6.0% | +46.8% | 0.1% |
| Luka Doncic STL over 3.5 (4+) | LAL @ MIN | draftkings | 12.00 | 11.38 | 8.30 | 12.0% | 7.8% | 8.8% | +5.5% | +44.6% | 0.1% |
| LaMelo Ball PTS over 34.5 (35+) | LAL @ MIN | draftkings | 14.80 | 14.08 | 10.39 | 9.6% | 6.3% | 7.1% | +5.0% | +42.4% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAL @ MIN | Thu 17 Dec 13:30 | 112.4–112.3 | LAL 50% | 1.99 / 2.01 | MIN +0.5 | 224.5 | MIN +1.5 covers 53%; o224.5 50% |

### LAL @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 11.5 | LAL @ MIN | sportsbet | 1.96 | 1.88 | 1.57 | 63.5% | 50.0% | 53.2% | +4.3% | +24.6% | 1.1% |
| Ayo Dosunmu PA over 21.5 (22+) | LAL @ MIN | draftkings | 1.91 | 1.89 | 1.56 | 64.2% | 49.3% | 52.8% | +0.8% | +22.5% | 0.2% |
| Quentin Grimes PTS over 9.5 (10+) | LAL @ MIN | draftkings | 1.97 | 1.96 | 1.74 | 57.4% | 49.1% | 51.1% | +0.6% | +13.2% | 0.2% |
| Luka Doncic STL over 1.5 (2+) | LAL @ MIN | draftkings | 2.33 | 2.32 | 1.91 | 52.4% | 40.1% | 43.0% | +0.2% | +22.2% | 0.0% |
| Ayo Dosunmu PRA over 25.5 (26+) | LAL @ MIN | draftkings | 1.89 | 1.89 | 1.55 | 64.3% | 49.4% | 52.9% | +0.1% | +21.8% | 0.0% |
| Ayo Dosunmu PTS over 17.5 (18+) | LAL @ MIN | draftkings | 1.93 | 1.93 | 1.66 | 60.2% | 49.1% | 51.7% | +0.0% | +16.4% | 0.0% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 36.4<br><sub>37,38,37,-,-</sub> | 32.5<br><sub>26,45,27,-,-</sub> | 31.5 · 32.5<br><sub>o 48% · u 52%</sub> | 7.0<br><sub>1,12,10,-,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 6.9<br><sub>9,11,8,-,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,7,3,-,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8 | 0.6 | 4.4 | 46.4 |
| Austin Reaves | 99% | 35.9<br><sub>40,38,39,35,36</sub> | 22.2<br><sub>18,19,26,34,31</sub> | 22.5 · 23.5<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>0,4,5,3,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,4,6,7,10</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,2,2,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.4 | 3.1 | 31.0 |
| Walker Kessler | 99% | 31.0<br><sub>32,32,33,35,34</sub> | 10.4<br><sub>10,11,6,12,10</sub> | 11.5 · 11.5<br><sub>o 47% · u 53%</sub> | 10.7<br><sub>12,10,11,12,10</sub> | 11.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>1,0,6,4,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.5 | 23.0 |
| Quentin Grimes | 99% | 28.9<br><sub>22,32,21,39,40</sub> | 11.2<br><sub>6,14,14,24,19</sub> | 9.5 · 9.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>1,2,1,2,8</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>4,4,2,3,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>1,2,2,2,5</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 1.6 | 16.8 |
| Jake LaRavia | 99% | 24.0<br><sub>25,19,21,24,29</sub> | 6.2<br><sub>5,2,11,2,15</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,4,2,4,8</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,2,1,3,3</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6<br><sub>1,0,2,0,2</sub> |  | 1.2 | 0.5 | 1.0 | 11.7 |
| Matisse Thybulle | 99% | 21.6<br><sub>22,11,25,26,27</sub> | 5.5<br><sub>14,2,3,10,9</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,1,3,5,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,0,2,3,0</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> | 1.5<br><sub>o 30% · u 70%</sub> | 2.0 | 0.7 | 0.8 | 8.9 |
| Ziaire Williams | 99% | 17.7<br><sub>17,25,26,21,17</sub> | 6.2<br><sub>7,20,17,5,4</sub> | 6.5 · 6.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>5,4,3,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9<br><sub>0,1,2,0,3</sub> |  | 0.8<br><sub>1,5,5,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.9 | 0.2 | 0.7 | 9.2 |
| Sandro Mamukelashvili | 99% | 17.4<br><sub>28,17,14,17,22</sub> | 6.6<br><sub>17,7,6,10,9</sub> |  | 3.5<br><sub>6,2,6,1,3</sub> |  | 1.0<br><sub>2,1,0,0,1</sub> |  | 0.7<br><sub>5,1,1,2,0</sub> |  | 0.6 | 0.5 | 0.7 | 11.1 |
| Collin Sexton | 99% | 15.8<br><sub>10,12,11,20,18</sub> | 8.7<br><sub>2,9,7,16,9</sub> |  | 1.7<br><sub>2,3,1,3,1</sub> |  | 1.6<br><sub>0,2,0,2,4</sub> |  | 0.8<br><sub>0,0,1,1,3</sub> |  | 0.6 | 0.2 | 1.3 | 12.0 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Carson Cooper | 38% | 7.0<br><sub>-,-,-,13,-</sub> | 2.1<br><sub>-,-,-,4,-</sub> |  | 2.0<br><sub>-,-,-,4,-</sub> |  | 0.9<br><sub>-,-,-,4,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.1 |
| Jarred Vanderbilt | 80% | 7.0<br><sub>8,9,9,-,4</sub> | 1.5<br><sub>0,0,0,-,2</sub> |  | 1.9<br><sub>3,3,0,-,3</sub> |  | 0.4<br><sub>0,0,1,-,0</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |
| Adou Thiero | 67% | 6.9<br><sub>-,6,4,9,11</sub> | 1.9<br><sub>-,0,0,2,3</sub> |  | 1.5<br><sub>-,0,1,2,1</sub> |  | 0.5<br><sub>-,0,0,0,1</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 3.9 |
| Kevon Looney | 16% | 6.5<br><sub>-,-,-,-,-</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jaden Hardy | 16% | 6.1<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.0 | 0.4 | 4.6 |
| Chris Manon | 52% | 5.3<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 37.0<br><sub>29,34,35,36,36</sub> | 20.5<br><sub>10,10,21,23,18</sub> | 17.5 · 17.5<br><sub>o 52% · u 48%</sub> | 4.2<br><sub>2,2,5,2,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 5.0<br><sub>2,3,2,8,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.3<br><sub>0,2,1,4,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.3 | 2.4 | 29.6 |
| Jaden McDaniels | 88% | 36.7<br><sub>37,-,39,30,39</sub> | 18.7<br><sub>11,-,7,11,21</sub> | 17.5 · 17.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>12,-,5,4,13</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.0<br><sub>7,-,7,4,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,-,0,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.9 | 2.6 | 29.3 |
| Jonathan Kuminga | 97% | 34.6<br><sub>34,38,28,35,29</sub> | 16.7<br><sub>16,21,9,25,7</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>9,5,4,6,3</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,3,2,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,1,1,5,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.6 | 2.3 | 25.2 |
| Rudy Gobert | 91% | 34.5<br><sub>-,32,36,35,36</sub> | 11.5<br><sub>-,9,11,12,9</sub> | 9.5 · 10.5<br><sub>o 54% · u 46%</sub> | 11.9<br><sub>-,7,13,9,12</sub> | 10.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>-,2,1,6,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.0<br><sub>-,0,0,0,0</sub> |  | 1.0 | 1.2 | 1.5 | 25.7 |
| LaMelo Ball | 99% | 33.8<br><sub>-,-,-,-,30</sub> | 22.4<br><sub>-,-,-,-,29</sub> | 19.5 · 20.5<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>-,-,-,-,4</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>-,-,-,-,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 3.9<br><sub>-,-,-,-,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.3 | 3.9 | 34.8 |
| Trey Lyles | 99% | 26.3<br><sub>20,36,23,29,18</sub> | 9.0<br><sub>5,17,10,2,11</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 5.9<br><sub>3,10,7,6,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>0,0,1,0,0</sub> |  | 1.3<br><sub>1,3,2,0,2</sub> |  | 0.8 | 0.4 | 0.9 | 16.2 |
| Zyon Pullin | 88% | 18.1<br><sub>16,9,17,25,15</sub> | 7.7<br><sub>8,3,12,25,4</sub> |  | 2.0<br><sub>2,1,3,1,1</sub> |  | 2.5<br><sub>3,0,1,4,3</sub> |  | 0.3<br><sub>0,0,0,1,0</sub> |  | 0.7 | 0.1 | 1.1 | 12.1 |
| Jaylen Clark | 72% | 14.0<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.1 | 0.5 | 7.2 |
| Johni Broome | 58% | 9.8<br><sub>-,-,12,13,4</sub> | 3.3<br><sub>-,-,2,5,0</sub> |  | 2.5<br><sub>-,-,5,3,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.2 | 0.6 | 6.1 |
| Cody Williams | 52% | 8.1<br><sub>9,10,-,2,-</sub> | 0.8<br><sub>0,2,-,0,-</sub> |  | 1.1<br><sub>2,0,-,0,-</sub> |  | 0.3<br><sub>0,1,-,0,-</sub> |  | 0.0<br><sub>0,0,-,0,-</sub> |  | 0.3 | 0.2 | 0.4 | 2.1 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.4 | 5.0 |
| Isaiah Evans | 38% | 6.6<br><sub>-,-,-,2,-</sub> | 5.6<br><sub>-,-,-,0,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-16/`._
