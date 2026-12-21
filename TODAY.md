# NBA model · Sun 20 Dec 2026 (US date)

Updated **Mon 21 Dec, 12:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland AST over 11.5 (12+) | IND @ LAC | draftkings | 18.00 | 15.80 | 9.98 | 10.0% | 5.2% | 6.3% | +14.0% | +80.4% | 0.2% |
| Darius Garland AST over 9.5 (10+) | IND @ LAC | draftkings | 6.93 | 6.33 | 4.29 | 23.3% | 13.5% | 15.8% | +9.5% | +61.4% | 0.4% |
| Pascal Siakam AST over 7.5 (8+) | IND @ LAC | draftkings | 20.60 | 18.87 | 12.87 | 7.8% | 4.5% | 5.3% | +9.2% | +60.1% | 0.1% |
| Brook Lopez BLK over 2.5 (3+) | IND @ LAC | draftkings | 10.70 | 9.90 | 6.88 | 14.5% | 8.7% | 10.1% | +8.1% | +55.5% | 0.2% |
| Keaton Wagler PA over 24.5 (25+) | IND @ LAC | draftkings | 8.20 | 7.78 | 5.70 | 17.5% | 11.4% | 12.8% | +5.4% | +43.9% | 0.2% |
| Keaton Wagler REB over 7.5 (8+) | IND @ LAC | draftkings | 16.00 | 15.20 | 11.15 | 9.0% | 5.8% | 6.6% | +5.3% | +43.5% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ LAC | Mon 21 Dec 14:00 | 111.7–110.8 | IND 52% | 1.90 / 2.11 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o225.5 43% |

### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler RA over 6.5 (7+) | IND @ LAC | draftkings | 2.14 | 2.12 | 1.72 | 58.0% | 43.7% | 47.1% | +0.8% | +24.1% | 0.2% |
| Keaton Wagler PRA over 18.5 (19+) | IND @ LAC | draftkings | 1.88 | 1.88 | 1.55 | 64.4% | 49.9% | 53.3% | +0.5% | +21.4% | 0.1% |
| Keaton Wagler PR over 15.5 (16+) | IND @ LAC | draftkings | 1.85 | 1.85 | 1.55 | 64.6% | 51.0% | 54.2% | +0.1% | +19.3% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–110.8 | IND 52% | 1.90 / 2.11 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o225.5 43% |
| Expected (weighted by chance each plays) | 112.3–110.9 | IND 53% | 1.87 / 2.15 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o225.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Johnny Furphy (IND) | Questionable | 55% | 9.8 | 2.5 | 2.4 | 0.9 | 0.2 | 0.4 | 0.1 | 0.5 | 5.8 | small |
| Braden Smith (IND) | Questionable | 55% | 12.1 | 3.3 | 1.4 | 2.4 | 0.3 | 0.6 | 0.1 | 0.9 | 7.1 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.2<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 8.5<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.8 | 25.7 |
| Pascal Siakam | 98% | 33.0<br><sub>25,28,30,23,36</sub> | 22.5<br><sub>22,20,19,14,18</sub> | 22.5 · –<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.0 | 0.4 | 2.0 | 32.6 |
| Aaron Nesmith | 96% | 32.4<br><sub>30,33,34,23,33</sub> | 14.7<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.8 | 21.5 |
| Kelly Oubre Jr. | 98% | 29.5<br><sub>32,33,31,30,24</sub> | 13.5<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.6<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 1.3 | 19.4 |
| Ivica Zubac | 98% | 29.2<br><sub>24,32,36,24,28</sub> | 13.7<br><sub>16,14,28,7,16</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 11.7<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.8 |
| Obi Toppin | 98% | 21.1<br><sub>24,20,18,24,21</sub> | 10.8<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.2 | 1.1 | 17.0 |
| Jalen Slawson | 98% | 19.0<br><sub>4,9,14,21,27</sub> | 5.8<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.0 | 0.8 | 0.8 | 12.6 |
| T.J. McConnell | 91% | 17.4<br><sub>17,15,18,16,16</sub> | 8.5<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.0<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.4 | 15.9 |
| Jay Huff | 88% | 12.8<br><sub>3,16,2,10,10</sub> | 5.5<br><sub>0,13,0,5,0</sub> |  | 2.5<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 8.9 |
| Jarace Walker | 64% | 12.1<br><sub>8,-,-,10,1</sub> | 4.8<br><sub>1,-,-,6,0</sub> |  | 2.9<br><sub>3,-,-,2,0</sub> |  | 1.4<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Kobe Brown | 72% | 11.4<br><sub>-,-,-,-,1</sub> | 3.8<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.9 |
| Larry Nance Jr. | 67% | 10.2<br><sub>19,-,10,10,-</sub> | 3.3<br><sub>7,-,0,2,-</sub> |  | 2.2<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.3 |
| Blake Wesley | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 4.7 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.1<br><sub>32,34,38,23,27</sub> | 22.1<br><sub>16,22,28,10,16</sub> | 18.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.3 | 3.6 | 32.2 |
| Brandon Ingram | 92% | 32.5<br><sub>37,35,41,26,9</sub> | 20.4<br><sub>35,18,22,12,5</sub> | 19.5 · –<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>4,8,6,1,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.8 | 2.7 | 30.3 |
| Max Strus | 99% | 29.4<br><sub>24,21,24,20,26</sub> | 9.5<br><sub>10,5,3,3,8</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>4,4,9,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 35% · u 65%</sub> | 0.8 | 0.2 | 1.2 | 17.5 |
| Keaton Wagler | 99% | 28.2<br><sub>17,16,17,26,24</sub> | 14.7<br><sub>9,10,7,14,20</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 2.0 | 22.1 |
| Brook Lopez | 99% | 27.8<br><sub>26,23,27,22,18</sub> | 12.3<br><sub>1,7,0,7,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.7<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 1.3 | 1.1 | 19.8 |
| Kobe Sanders | 91% | 25.8<br><sub>7,14,14,24,26</sub> | 9.0<br><sub>2,6,6,9,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.0<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.4<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.2 | 1.1 | 14.2 |
| Baba Miller | 67% | 23.7<br><sub>-,14,-,16,31</sub> | 9.9<br><sub>-,16,-,4,7</sub> |  | 3.9<br><sub>-,2,-,2,5</sub> |  | 2.4<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.7 | 1.2 | 16.2 |
| Isaiah Jackson | 92% | 19.8<br><sub>22,11,25,17,3</sub> | 8.4<br><sub>10,7,6,4,2</sub> |  | 6.0<br><sub>4,3,6,7,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.0 | 16.1 |
| Gradey Dick | 58% | 19.4<br><sub>-,-,-,9,18</sub> | 8.2<br><sub>-,-,-,9,5</sub> |  | 3.0<br><sub>-,-,-,2,0</sub> |  | 1.0<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 0.8 | 12.2 |
| Cam Christie | 58% | 15.0<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,7</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.4 |
| Jalen Pickett | 38% | 14.3<br><sub>-,-,-,-,12</sub> | 5.3<br><sub>-,-,-,-,8</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 2.2<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Zeke Nnaji | 52% | 13.4<br><sub>4,3,-,-,-</sub> | 4.3<br><sub>3,2,-,-,-</sub> |  | 3.0<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 8.0 |
| Nick Martinelli | 63% | 13.3<br><sub>-,-,-,3,11</sub> | 5.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,1,5</sub> |  | 1.5<br><sub>-,-,-,0,3</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 10.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
