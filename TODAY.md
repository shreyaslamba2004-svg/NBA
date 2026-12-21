# NBA model · Sun 20 Dec 2026 (US date)

Updated **Mon 21 Dec, 02:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland PTS over 18.5 (19+) | IND @ LAC | pointsbetau | 2.00 | 1.87 | 1.62 | 61.6% | 50.8% | 53.3% | +6.7% | +23.3% | 1.7% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam AST over 7.5 (8+) | IND @ LAC | draftkings | 22.00 | 19.46 | 12.43 | 8.0% | 4.2% | 5.1% | +13.2% | +76.9% | 0.2% |
| Darius Garland AST over 11.5 (12+) | IND @ LAC | draftkings | 17.00 | 15.15 | 9.84 | 10.2% | 5.5% | 6.6% | +12.2% | +72.8% | 0.2% |
| Pascal Siakam AST over 5.5 (6+) | IND @ LAC | draftkings | 6.76 | 6.11 | 4.06 | 24.6% | 13.8% | 16.4% | +10.7% | +66.4% | 0.5% |
| Keaton Wagler REB over 7.5 (8+) | IND @ LAC | draftkings | 18.00 | 16.56 | 11.41 | 8.8% | 5.2% | 6.0% | +8.6% | +57.8% | 0.1% |
| Darius Garland AST over 9.5 (10+) | IND @ LAC | draftkings | 6.73 | 6.22 | 4.32 | 23.2% | 13.9% | 16.1% | +8.2% | +55.8% | 0.4% |
| Max Strus REB over 7.5 (8+) | IND @ LAC | draftkings | 9.30 | 8.63 | 6.04 | 16.6% | 10.1% | 11.6% | +7.7% | +54.0% | 0.2% |
| Keaton Wagler REB over 5.5 (6+) | IND @ LAC | draftkings | 5.68 | 5.30 | 3.75 | 26.6% | 16.4% | 18.9% | +7.1% | +51.3% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam AST over 4.5 (5+) | IND @ LAC | draftkings | 3.75 | 3.54 | 2.56 | 39.1% | 24.9% | 28.3% | +6.0% | +46.5% | 0.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ LAC | Mon 21 Dec 14:00 | 112.0–110.4 | IND 54% | 1.84 / 2.19 | LAC +1.5 | 222.5 | LAC +5.5 covers 60%; o226.5 41% |

### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland PTS over 18.5 (19+) | IND @ LAC | pointsbetau | 2.00 | 1.87 | 1.62 | 61.6% | 50.8% | 53.3% | +6.7% | +23.3% | 1.7% |
| Ivica Zubac PTS under 14.5 | IND @ LAC | tab | 1.95 | 1.86 | 1.62 | 61.6% | 51.2% | 53.7% | +4.8% | +20.3% | 1.2% |
| Kelly Oubre Jr. PTS under 13.5 | IND @ LAC | sportsbet | 1.96 | 1.93 | 1.74 | 57.5% | 50.2% | 51.9% | +1.8% | +12.8% | 0.5% |
| Keaton Wagler PTS over 12.5 (13+) | IND @ LAC | pointsbetau | 2.00 | 1.97 | 1.76 | 56.7% | 49.1% | 50.9% | +1.7% | +13.4% | 0.4% |
| Andrew Nembhard PTS under 13.5 | IND @ LAC | draftkings | 1.96 | 1.93 | 1.82 | 55.0% | 50.9% | 51.9% | +1.7% | +7.8% | 0.4% |
| Pascal Siakam AST over 3.5 (4+) | IND @ LAC | draftkings | 2.22 | 2.20 | 1.77 | 56.5% | 42.1% | 45.5% | +1.0% | +25.5% | 0.2% |
| Keaton Wagler REB over 3.5 (4+) | IND @ LAC | draftkings | 2.13 | 2.11 | 1.71 | 58.5% | 44.0% | 47.4% | +1.0% | +24.6% | 0.2% |
| Brook Lopez PTS over 10.5 (11+) | IND @ LAC | pointsbetau | 2.00 | 2.00 | 1.77 | 56.5% | 48.1% | 50.1% | +0.2% | +13.0% | 0.1% |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.0<br><sub>27,28,38,29,37</sub> | 13.5<br><sub>5,4,11,8,10</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,3,3,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.2<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.1 | 2.7 | 24.6 |
| Pascal Siakam | 98% | 31.7<br><sub>25,28,30,23,36</sub> | 22.5<br><sub>22,20,19,14,18</sub> | 22.5 · 22.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.4 | 1.9 | 32.1 |
| Aaron Nesmith | 96% | 30.8<br><sub>30,33,34,23,33</sub> | 14.5<br><sub>17,10,32,13,22</sub> | 14.5 · 13.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,6,6,1,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.5<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.4 | 1.7 | 21.0 |
| Kelly Oubre Jr. | 98% | 27.9<br><sub>32,33,31,30,24</sub> | 13.2<br><sub>16,14,8,33,9</sub> | 12.5 · 13.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.5<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.3 | 18.7 |
| Ivica Zubac | 98% | 27.6<br><sub>24,32,36,24,28</sub> | 13.5<br><sub>16,14,28,7,16</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 11.0<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 26.7 |
| Obi Toppin | 98% | 20.0<br><sub>24,20,18,24,21</sub> | 10.5<br><sub>13,9,9,15,9</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>1,0,3,2,2</sub> |  | 1.3<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.2 | 1.1 | 16.4 |
| Jalen Slawson | 98% | 17.0<br><sub>4,9,14,21,27</sub> | 5.3<br><sub>3,3,5,5,8</sub> |  | 4.0<br><sub>1,0,2,7,9</sub> |  | 2.1<br><sub>0,2,0,4,4</sub> |  | 0.4<br><sub>0,1,1,1,1</sub> |  | 0.9 | 0.7 | 0.8 | 11.4 |
| T.J. McConnell | 91% | 16.6<br><sub>17,15,18,16,16</sub> | 8.1<br><sub>5,4,8,8,6</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 4.7<br><sub>6,4,2,7,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.2 | 1.5 | 15.1 |
| Jay Huff | 88% | 11.5<br><sub>3,16,2,10,10</sub> | 5.1<br><sub>0,13,0,5,0</sub> |  | 2.3<br><sub>2,5,0,3,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.6 | 0.6 | 8.2 |
| Johnny Furphy | 93% | 9.9 | 2.6 |  | 2.4 |  | 0.9 |  | 0.2 |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Jarace Walker | 64% | 9.5<br><sub>8,-,-,10,1</sub> | 3.9<br><sub>1,-,-,6,0</sub> |  | 2.3<br><sub>3,-,-,2,0</sub> |  | 1.1<br><sub>0,-,-,2,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.5 | 7.3 |
| Kobe Brown | 72% | 8.9<br><sub>-,-,-,-,1</sub> | 3.1<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Larry Nance Jr. | 67% | 8.4<br><sub>19,-,10,10,-</sub> | 2.9<br><sub>7,-,0,2,-</sub> |  | 1.8<br><sub>4,-,0,1,-</sub> |  | 0.6<br><sub>1,-,2,1,-</sub> |  | 0.2<br><sub>1,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Blake Wesley | 52% | 6.5<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 4.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.1<br><sub>32,34,38,23,27</sub> | 22.0<br><sub>16,22,28,10,16</sub> | 18.5 · 18.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.3 | 3.6 | 32.1 |
| Brandon Ingram | 98% | 32.5<br><sub>37,35,41,26,9</sub> | 20.2<br><sub>35,18,22,12,5</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,8,6,1,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 2.7 | 30.1 |
| Max Strus | 99% | 29.3<br><sub>24,21,24,20,26</sub> | 9.4<br><sub>10,5,3,3,8</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>4,4,9,3,2</sub> | 3.5<br><sub>o 61% · u 39%</sub> | 2.9<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.2 | 1.2 | 17.4 |
| Keaton Wagler | 99% | 28.2<br><sub>17,16,17,26,24</sub> | 14.5<br><sub>9,10,7,14,20</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 2.0 | 21.9 |
| Brook Lopez | 99% | 27.8<br><sub>26,23,27,22,18</sub> | 12.2<br><sub>1,7,0,7,9</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.6<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.3 | 1.1 | 19.6 |
| Kobe Sanders | 91% | 25.7<br><sub>7,14,14,24,26</sub> | 8.9<br><sub>2,6,6,9,6</sub> | 9.5 · 9.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.1<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.3 | 1.1 | 14.1 |
| Baba Miller | 67% | 23.8<br><sub>-,14,-,16,31</sub> | 9.8<br><sub>-,16,-,4,7</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>-,2,-,2,5</sub> | 5.5<br><sub>o 38% · u 62%</sub> | 2.4<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.7 | 1.2 | 16.1 |
| Isaiah Jackson | 99% | 19.8<br><sub>22,11,25,17,3</sub> | 8.3<br><sub>10,7,6,4,2</sub> |  | 6.1<br><sub>4,3,6,7,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.0 | 16.0 |
| Gradey Dick | 58% | 19.4<br><sub>-,-,-,9,18</sub> | 8.0<br><sub>-,-,-,9,5</sub> |  | 3.0<br><sub>-,-,-,2,0</sub> |  | 1.0<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 0.8 | 12.0 |
| Cam Christie | 58% | 15.1<br><sub>-,-,-,-,15</sub> | 5.0<br><sub>-,-,-,-,7</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.4 |
| Jalen Pickett | 38% | 14.3<br><sub>-,-,-,-,12</sub> | 5.2<br><sub>-,-,-,-,8</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 2.2<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.2 |
| Zeke Nnaji | 52% | 13.4<br><sub>4,3,-,-,-</sub> | 4.3<br><sub>3,2,-,-,-</sub> |  | 3.0<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 8.0 |
| Nick Martinelli | 63% | 13.3<br><sub>-,-,-,3,11</sub> | 5.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,1,5</sub> |  | 1.5<br><sub>-,-,-,0,3</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 10.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
