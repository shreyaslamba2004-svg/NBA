# NBA model · Sun 20 Dec 2026 (US date)

Updated **Mon 21 Dec, 01:53 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland PTS over 18.5 (19+) | IND @ LAC | pointsbetau | 2.00 | 1.90 | 1.71 | 58.5% | 50.8% | 52.6% | +5.2% | +17.0% | 1.3% |
| Ivica Zubac PTS under 14.5 | IND @ LAC | tab | 1.95 | 1.86 | 1.59 | 63.0% | 51.0% | 53.9% | +5.2% | +23.0% | 1.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam AST over 7.5 (8+) | IND @ LAC | draftkings | 22.00 | 19.53 | 12.62 | 7.9% | 4.2% | 5.1% | +12.6% | +74.4% | 0.1% |
| Pascal Siakam AST over 5.5 (6+) | IND @ LAC | draftkings | 6.92 | 6.22 | 4.09 | 24.5% | 13.5% | 16.1% | +11.4% | +69.3% | 0.5% |
| Darius Garland AST over 11.5 (12+) | IND @ LAC | draftkings | 17.00 | 15.29 | 10.11 | 9.9% | 5.5% | 6.5% | +11.1% | +68.2% | 0.2% |
| Darius Garland AST over 9.5 (10+) | IND @ LAC | draftkings | 6.67 | 6.24 | 4.44 | 22.5% | 14.0% | 16.0% | +6.9% | +50.2% | 0.3% |
| Brook Lopez BLK over 2.5 (3+) | IND @ LAC | draftkings | 9.60 | 9.09 | 6.62 | 15.1% | 9.7% | 11.0% | +5.6% | +44.9% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam AST over 4.5 (5+) | IND @ LAC | draftkings | 3.78 | 3.55 | 2.54 | 39.4% | 24.7% | 28.2% | +6.5% | +48.8% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ LAC | Mon 21 Dec 14:00 | 112.0–110.4 | IND 54% | 1.84 / 2.19 | LAC +1.5 | 222.5 | LAC +5.5 covers 60%; o225.5 43% |

### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland PTS over 18.5 (19+) | IND @ LAC | pointsbetau | 2.00 | 1.90 | 1.71 | 58.5% | 50.8% | 52.6% | +5.2% | +17.0% | 1.3% |
| Ivica Zubac PTS under 14.5 | IND @ LAC | tab | 1.95 | 1.86 | 1.59 | 63.0% | 51.0% | 53.9% | +5.2% | +23.0% | 1.4% |
| Kelly Oubre Jr. PTS under 13.5 | IND @ LAC | sportsbet | 1.96 | 1.90 | 1.65 | 60.4% | 50.2% | 52.6% | +3.2% | +18.6% | 0.8% |
| Kobe Sanders PTS under 9.5 | IND @ LAC | tab | 1.95 | 1.90 | 1.80 | 55.6% | 51.8% | 52.7% | +2.8% | +8.5% | 0.7% |
| Andrew Nembhard PTS under 13.5 | IND @ LAC | draftkings | 1.96 | 1.92 | 1.80 | 55.5% | 50.9% | 52.0% | +2.0% | +8.9% | 0.5% |
| Keaton Wagler PTS under 12.5 | IND @ LAC | tab | 2.00 | 1.97 | 1.99 | 50.1% | 51.1% | 50.9% | +1.8% | +0.3% | 0.4% |
| Ivica Zubac PA under 16.5 | IND @ LAC | draftkings | 1.99 | 1.99 | 1.64 | 61.1% | 47.0% | 50.3% | +0.1% | +21.5% | 0.0% |
| Obi Toppin PTS under 11.5 | IND @ LAC | tab | 1.85 | 1.85 | 1.53 | 65.3% | 50.7% | 54.1% | +0.0% | +20.6% | 0.0% |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 100% | 32.7<br><sub>27,28,38,29,37</sub> | 13.5<br><sub>5,4,11,8,10</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 2.9<br><sub>2,3,3,2,5</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 8.2<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.1 | 0.1 | 2.6 | 24.6 |
| Pascal Siakam | 100% | 31.5<br><sub>25,28,30,23,36</sub> | 22.1<br><sub>22,20,19,14,18</sub> | 22.5 · 22.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.4 | 1.9 | 31.7 |
| Aaron Nesmith | 100% | 30.4<br><sub>30,33,34,23,33</sub> | 14.0<br><sub>17,10,32,13,22</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 3.9<br><sub>2,6,6,1,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.7 | 20.4 |
| Ivica Zubac | 100% | 27.5<br><sub>24,32,36,24,28</sub> | 13.2<br><sub>16,14,28,7,16</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 10.9<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 26.5 |
| Kelly Oubre Jr. | 98% | 27.4<br><sub>32,33,31,30,24</sub> | 12.7<br><sub>16,14,8,33,9</sub> | 12.5 · 13.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>1,0,2,1,0</sub> |  | 1.5<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.5 | 1.2 | 18.1 |
| Jalen Slawson | 100% | 22.0<br><sub>4,9,14,21,27</sub> | 6.9<br><sub>3,3,5,5,8</sub> |  | 5.2<br><sub>1,0,2,7,9</sub> |  | 2.7<br><sub>0,2,0,4,4</sub> |  | 0.6<br><sub>0,1,1,1,1</sub> |  | 1.2 | 0.9 | 1.0 | 14.8 |
| Obi Toppin | 98% | 19.8<br><sub>24,20,18,24,21</sub> | 10.2<br><sub>13,9,9,15,9</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,0,3,2,2</sub> |  | 1.3<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.2 | 1.1 | 16.0 |
| T.J. McConnell | 91% | 16.5<br><sub>17,15,18,16,16</sub> | 8.2<br><sub>5,4,8,8,6</sub> | 7.5 · 7.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,1,3,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 4.7<br><sub>6,4,2,7,3</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.1 | 0.2 | 1.4 | 15.1 |
| Jay Huff | 88% | 11.3<br><sub>3,16,2,10,10</sub> | 5.1<br><sub>0,13,0,5,0</sub> |  | 2.2<br><sub>2,5,0,3,1</sub> |  | 0.8<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.6 | 0.6 | 8.1 |
| Johnny Furphy | 93% | 9.9 | 2.6 |  | 2.4 |  | 0.9 |  | 0.2 |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Jarace Walker | 64% | 9.3<br><sub>8,-,-,10,1</sub> | 3.7<br><sub>1,-,-,6,0</sub> |  | 2.2<br><sub>3,-,-,2,0</sub> |  | 1.1<br><sub>0,-,-,2,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 7.1 |
| Kobe Brown | 72% | 8.7<br><sub>-,-,-,-,1</sub> | 3.0<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.4 |
| Larry Nance Jr. | 67% | 8.3<br><sub>19,-,10,10,-</sub> | 2.8<br><sub>7,-,0,2,-</sub> |  | 1.8<br><sub>4,-,0,1,-</sub> |  | 0.6<br><sub>1,-,2,1,-</sub> |  | 0.2<br><sub>1,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.3 |
| Blake Wesley | 52% | 6.4<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 4.2 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 100% | 34.0<br><sub>32,34,38,23,27</sub> | 21.4<br><sub>16,22,28,10,16</sub> | 18.5 · 18.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 3.5 | 31.4 |
| Brandon Ingram | 100% | 33.4<br><sub>37,35,41,26,9</sub> | 19.9<br><sub>35,18,22,12,5</sub> | 19.5 · 19.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,8,6,1,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.8 | 2.8 | 29.9 |
| Baba Miller | 100% | 28.8<br><sub>-,14,-,16,31</sub> | 11.7<br><sub>-,16,-,4,7</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 4.7<br><sub>-,2,-,2,5</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 2.9<br><sub>-,0,-,1,3</sub> |  | 0.7<br><sub>-,0,-,0,1</sub> |  | 1.0 | 0.8 | 1.5 | 19.3 |
| Kobe Sanders | 100% | 28.6<br><sub>7,14,14,24,26</sub> | 9.5<br><sub>2,6,6,9,6</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.5<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.3 | 1.2 | 15.3 |
| Max Strus | 99% | 28.6<br><sub>24,21,24,20,26</sub> | 8.8<br><sub>10,5,3,3,8</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 4.9<br><sub>4,4,9,3,2</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.7 | 0.2 | 1.2 | 16.5 |
| Brook Lopez | 100% | 28.2<br><sub>26,23,27,22,18</sub> | 12.0<br><sub>1,7,0,7,9</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.6<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.3 | 1.1 | 19.5 |
| Keaton Wagler | 99% | 26.5<br><sub>17,16,17,26,24</sub> | 13.3<br><sub>9,10,7,14,20</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.2 | 1.8 | 20.3 |
| Isaiah Jackson | 99% | 19.3<br><sub>22,11,25,17,3</sub> | 8.1<br><sub>10,7,6,4,2</sub> |  | 5.9<br><sub>4,3,6,7,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 1.0 | 15.6 |
| Gradey Dick | 58% | 17.4<br><sub>-,-,-,9,18</sub> | 7.0<br><sub>-,-,-,9,5</sub> |  | 2.7<br><sub>-,-,-,2,0</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.6<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 0.8 | 10.6 |
| Cam Christie | 58% | 14.1<br><sub>-,-,-,-,15</sub> | 4.6<br><sub>-,-,-,-,7</sub> |  | 2.0<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 7.8 |
| Jalen Pickett | 38% | 13.4<br><sub>-,-,-,-,12</sub> | 4.7<br><sub>-,-,-,-,8</sub> |  | 1.7<br><sub>-,-,-,-,1</sub> |  | 2.1<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.3 | 0.1 | 0.7 | 8.5 |
| Nick Martinelli | 63% | 12.6<br><sub>-,-,-,3,11</sub> | 4.7<br><sub>-,-,-,0,4</sub> |  | 3.7<br><sub>-,-,-,1,5</sub> |  | 1.4<br><sub>-,-,-,0,3</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 9.8 |
| Zeke Nnaji | 52% | 12.3<br><sub>4,3,-,-,-</sub> | 3.8<br><sub>3,2,-,-,-</sub> |  | 2.8<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.7 | 0.5 | 7.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
