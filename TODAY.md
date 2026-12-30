# NBA model · Tue 29 Dec 2026 (US date)

Updated **Wed 30 Dec, 02:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 10.5 | HOU @ LAL | betright | 2.00 | 1.89 | 1.62 | 61.7% | 49.7% | 52.8% | +5.6% | +23.3% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 7.5 (8+) | HOU @ LAL | draftkings | 21.00 | 17.36 | 10.47 | 9.6% | 4.5% | 5.8% | +20.9% | +100.6% | 0.3% |
| Kevin Durant PA over 39.5 (40+) | HOU @ LAL | draftkings | 17.20 | 14.27 | 8.63 | 11.6% | 5.4% | 7.0% | +20.5% | +99.3% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ LAL | draftkings | 15.40 | 12.95 | 7.99 | 12.5% | 6.1% | 7.7% | +18.9% | +92.7% | 0.3% |
| Kevin Durant AST over 5.5 (6+) | HOU @ LAL | draftkings | 6.12 | 5.44 | 3.65 | 27.4% | 15.3% | 18.4% | +12.4% | +67.7% | 0.6% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ LAL | draftkings | 7.30 | 6.55 | 4.46 | 22.4% | 12.8% | 15.3% | +11.4% | +63.7% | 0.4% |
| Kevin Durant PA over 34.5 (35+) | HOU @ LAL | draftkings | 7.50 | 6.76 | 4.64 | 21.5% | 12.5% | 14.8% | +10.9% | +61.6% | 0.4% |
| Kevin Durant PR over 44.5 (45+) | HOU @ LAL | draftkings | 25.00 | 22.99 | 16.27 | 6.1% | 3.7% | 4.3% | +8.9% | +53.6% | 0.1% |
| Fred VanVleet AST over 9.5 (10+) | HOU @ LAL | draftkings | 15.40 | 14.33 | 10.40 | 9.6% | 6.1% | 7.0% | +7.4% | +48.1% | 0.1% |
| Alperen Sengun AST over 11.5 (12+) | HOU @ LAL | draftkings | 16.80 | 15.80 | 11.70 | 8.6% | 5.6% | 6.3% | +6.3% | +43.6% | 0.1% |
| Alperen Sengun AST over 9.5 (10+) | HOU @ LAL | draftkings | 6.87 | 6.49 | 4.84 | 20.6% | 13.6% | 15.4% | +5.8% | +41.8% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant AST over 4.5 (5+) | HOU @ LAL | draftkings | 3.36 | 3.16 | 2.34 | 42.8% | 27.8% | 31.6% | +6.4% | +43.8% | 0.7% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Reed Sheppard 3PM under 1.5 | HOU @ LAL | draftkings | 2.31 | 2.17 | 1.61 | 62.1% | 40.5% | 46.0% | +6.3% | +43.5% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| HOU @ LAL | Wed 30 Dec 14:30 | 111.9–111.2 | HOU 52% | 1.92 / 2.09 | LAL +1.5 | 223.5 | LAL +1.5 covers 51%; o225.5 45% |

### HOU @ LAL
Out: Tari Eason (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Walker Kessler PTS under 10.5 | HOU @ LAL | betright | 2.00 | 1.89 | 1.62 | 61.7% | 49.7% | 52.8% | +5.6% | +23.3% | 1.4% |
| Quentin Grimes PTS over 9.5 (10+) | HOU @ LAL | tab | 1.95 | 1.89 | 1.64 | 60.9% | 50.0% | 52.8% | +3.1% | +19.0% | 0.8% |
| Austin Reaves PTS under 24.5 | HOU @ LAL | betright | 1.92 | 1.87 | 1.57 | 63.5% | 50.1% | 53.5% | +2.7% | +21.8% | 0.7% |
| Reed Sheppard PTS under 8.5 | HOU @ LAL | draftkings | 1.88 | 1.86 | 1.66 | 60.1% | 51.6% | 53.8% | +1.0% | +12.9% | 0.3% |
| Luka Doncic PTS under 32.5 | HOU @ LAL | betright | 1.92 | 1.90 | 1.68 | 59.6% | 50.3% | 52.7% | +1.0% | +14.2% | 0.3% |
| Austin Reaves PR under 28.5 | HOU @ LAL | draftkings | 1.92 | 1.91 | 1.58 | 63.1% | 48.7% | 52.4% | +0.5% | +21.1% | 0.1% |
| Austin Reaves PTS under 23.5 | HOU @ LAL | tab | 1.95 | 1.95 | 1.67 | 59.7% | 48.4% | 51.3% | +0.2% | +16.6% | 0.1% |
| Austin Reaves PRA under 33.5 | HOU @ LAL | draftkings | 1.95 | 1.95 | 1.63 | 61.2% | 47.9% | 51.3% | +0.1% | +19.4% | 0.0% |
| Jabari Smith Jr. PTS under 13.5 | HOU @ LAL | pointsbetau | 2.00 | 2.00 | 1.90 | 52.7% | 49.1% | 50.0% | +0.1% | +5.4% | 0.0% |
| Quentin Grimes 3PM over 1.5 (2+) | HOU @ LAL | draftkings | 2.35 | 2.35 | 1.99 | 50.2% | 39.9% | 42.6% | +0.0% | +17.9% | 0.0% |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant | 100% | 37.0<br><sub>30,29,35,30,36</sub> | 23.1<br><sub>21,16,21,26,18</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>1,1,1,6,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>0,0,1,3,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.7 | 3.0 | 32.3 |
| Alperen Sengun | 100% | 36.8<br><sub>26,34,36,32,40</sub> | 23.1<br><sub>15,25,26,27,36</sub> | 21.5 · 21.5<br><sub>o 51% · u 49%</sub> | 9.8<br><sub>6,5,10,11,18</sub> | 9.5<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,7,7,7,4</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>0,1,2,1,1</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.3 | 0.8 | 3.3 | 40.0 |
| Amen Thompson | 100% | 35.2<br><sub>21,32,31,30,32</sub> | 16.5<br><sub>10,16,4,20,11</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 7.2<br><sub>4,5,8,4,10</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.8<br><sub>5,4,1,3,2</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 0.7<br><sub>1,1,1,2,0</sub> | 0.5<br><sub>o 44% · u 56%</sub> | 1.4 | 0.6 | 2.1 | 27.4 |
| Fred VanVleet | 100% | 33.1<br><sub>24,27,34,24,31</sub> | 12.2<br><sub>11,9,22,2,8</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>3,3,3,3,0</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,7,3,2,5</sub> | 4.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>3,1,6,0,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.4 | 1.5 | 20.9 |
| Jabari Smith Jr. | 100% | 32.0<br><sub>24,29,12,-,29</sub> | 13.9<br><sub>14,13,6,-,13</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>10,6,4,-,3</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>2,1,1,-,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,1,0,-,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.7 | 1.2 | 21.8 |
| Marcus Smart | 97% | 22.2<br><sub>19,23,21,29,16</sub> | 7.5<br><sub>7,22,4,16,0</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>1,0,6,5,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.7<br><sub>5,3,2,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0<br><sub>2,4,0,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.4 | 1.5 | 12.6 |
| Reed Sheppard | 99% | 19.3<br><sub>21,21,20,17,16</sub> | 8.1<br><sub>13,12,6,3,4</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>3,1,2,2,1</sub> |  | 2.1<br><sub>4,1,3,3,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>2,1,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.3 | 1.0 | 12.0 |
| Steven Adams | 64% | 13.7<br><sub>9,-,-,13,6</sub> | 3.5<br><sub>2,-,-,2,1</sub> |  | 5.0<br><sub>5,-,-,4,2</sub> |  | 0.7<br><sub>1,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.4 | 0.7 | 9.3 |
| Clint Capela | 52% | 11.8<br><sub>14,14,10,-,-</sub> | 3.2<br><sub>4,2,4,-,-</sub> |  | 4.2<br><sub>6,5,9,-,-</sub> |  | 0.6<br><sub>0,0,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.5 | 8.1 |
| Bogdan Bogdanovic | 76% | 10.9<br><sub>10,-,6,13,5</sub> | 3.7<br><sub>0,-,0,3,0</sub> |  | 1.2<br><sub>0,-,0,3,0</sub> |  | 1.0<br><sub>0,-,0,3,1</sub> |  | 0.5<br><sub>0,-,0,1,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.9 |
| Oscar Tshiebwe | 52% | 7.3<br><sub>-,-,-,-,1</sub> | 2.8<br><sub>-,-,-,-,0</sub> |  | 3.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 6.3 |
| Isaiah Crawford | 67% | 7.2<br><sub>9,3,-,5,1</sub> | 2.0<br><sub>0,0,-,0,0</sub> |  | 1.5<br><sub>1,2,-,2,1</sub> |  | 0.3<br><sub>0,0,-,0,0</sub> |  | 0.1<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jae'Sean Tate | 76% | 6.7<br><sub>6,3,6,5,1</sub> | 2.2<br><sub>0,1,0,4,0</sub> |  | 1.6<br><sub>1,2,5,1,0</sub> |  | 0.4<br><sub>0,1,1,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.3 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 100% | 35.2<br><sub>-,36,24,-,-</sub> | 31.1<br><sub>-,39,24,-,-</sub> | 32.5 · 31.5<br><sub>o 47% · u 53%</sub> | 6.1<br><sub>-,6,2,-,-</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 7.4<br><sub>-,7,8,-,-</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>-,5,4,-,-</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.7 | 0.4 | 4.3 | 44.5 |
| Austin Reaves | 100% | 35.0<br><sub>36,37,27,34,36</sub> | 22.4<br><sub>27,16,18,25,40</sub> | 24.5 · 24.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>4,2,3,7,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 5.3<br><sub>8,6,4,6,9</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.4<br><sub>4,0,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 3.0 | 31.7 |
| Walker Kessler | 100% | 30.0<br><sub>35,34,25,28,34</sub> | 9.7<br><sub>12,17,5,7,5</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 10.3<br><sub>13,20,4,15,11</sub> | 10.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>0,3,0,1,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.1 | 1.4 | 21.7 |
| Quentin Grimes | 99% | 28.5<br><sub>37,20,22,32,36</sub> | 11.7<br><sub>25,3,4,18,23</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>3,3,4,2,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>7,0,2,5,5</sub> |  | 1.7<br><sub>2,0,0,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.7 | 0.3 | 1.5 | 17.2 |
| Jake LaRavia | 100% | 25.2<br><sub>37,33,18,28,24</sub> | 6.7<br><sub>13,9,4,5,8</sub> | 6.5 · 6.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>2,5,3,5,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8<br><sub>2,1,1,1,1</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.5 | 0.9 | 12.3 |
| Matisse Thybulle | 100% | 21.9<br><sub>-,23,16,27,29</sub> | 5.5<br><sub>-,3,0,13,4</sub> | 5.5 · 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>-,1,4,2,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.0<br><sub>-,3,0,0,2</sub> |  | 0.8<br><sub>-,1,0,3,1</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 2.0 | 0.7 | 0.8 | 8.8 |
| Ziaire Williams | 99% | 17.1<br><sub>32,23,18,19,18</sub> | 5.9<br><sub>14,5,16,4,10</sub> |  | 2.2<br><sub>6,3,1,2,4</sub> |  | 0.8<br><sub>3,1,0,0,2</sub> |  | 0.8<br><sub>3,1,2,0,2</sub> |  | 0.7 | 0.2 | 0.6 | 8.9 |
| Collin Sexton | 99% | 15.7<br><sub>23,12,13,20,20</sub> | 8.8<br><sub>14,10,10,14,11</sub> |  | 1.6<br><sub>2,1,0,4,1</sub> |  | 1.8<br><sub>4,1,1,5,1</sub> |  | 0.9<br><sub>0,2,2,2,1</sub> |  | 0.6 | 0.1 | 1.3 | 12.2 |
| Sandro Mamukelashvili | 99% | 14.8<br><sub>19,11,16,13,16</sub> | 5.9<br><sub>6,5,7,7,6</sub> |  | 3.1<br><sub>6,2,6,1,4</sub> |  | 1.0<br><sub>2,0,0,0,3</sub> |  | 0.6<br><sub>0,1,2,1,0</sub> |  | 0.5 | 0.3 | 0.6 | 10.0 |
| Arthur Kaluma | 23% | 8.8<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.8 |
| Carson Cooper | 48% | 8.5<br><sub>-,-,-,-,14</sub> | 2.1<br><sub>-,-,-,-,0</sub> |  | 2.5<br><sub>-,-,-,-,5</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.5 | 5.3 |
| Adou Thiero | 88% | 8.5<br><sub>-,-,16,9,12</sub> | 2.5<br><sub>-,-,3,0,3</sub> |  | 1.7<br><sub>-,-,6,1,3</sub> |  | 0.5<br><sub>-,-,1,0,0</sub> |  | 0.1<br><sub>-,-,0,0,1</sub> |  | 0.4 | 0.4 | 0.5 | 4.6 |
| Jarred Vanderbilt | 64% | 7.8<br><sub>11,11,11,14,-</sub> | 1.7<br><sub>0,2,0,2,-</sub> |  | 2.4<br><sub>5,4,6,6,-</sub> |  | 0.6<br><sub>1,1,2,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.6 |
| Kevon Looney | 30% | 6.5<br><sub>-,-,7,-,-</sub> | 1.3<br><sub>-,-,2,-,-</sub> |  | 2.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.9 |
| Jaden Hardy | 47% | 6.2<br><sub>-,-,6,6,-</sub> | 3.5<br><sub>-,-,6,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.6<br><sub>-,-,2,1,-</sub> |  | 0.4<br><sub>-,-,2,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.7 |
| Bronny James | 48% | 5.5<br><sub>-,-,9,6,-</sub> | 1.8<br><sub>-,-,0,7,-</sub> |  | 0.6<br><sub>-,-,0,1,-</sub> |  | 0.3<br><sub>-,-,0,0,-</sub> |  | 0.1<br><sub>-,-,0,1,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.6 |
| Chris Manon | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-29/`._
