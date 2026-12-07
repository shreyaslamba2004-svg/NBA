# NBA model · Mon 07 Dec 2026 (US date)

Updated **Tue 08 Dec, 02:38 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-07/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 11.5 (12+) | MIA @ IND | draftkings | 15.20 | 11.39 | 5.59 | 17.9% | 6.2% | 8.8% | +33.5% | +172.1% | 0.6% |
| Andrew Nembhard AST over 13.5 (14+) | MIA @ IND | draftkings | 30.00 | 23.47 | 12.14 | 8.2% | 3.1% | 4.3% | +27.9% | +147.0% | 0.2% |
| Egor Demin AST over 5.5 (6+) | BKN @ CHI | draftkings | 11.20 | 10.17 | 6.67 | 15.0% | 8.3% | 9.8% | +10.1% | +68.0% | 0.2% |
| Josh Giddey AST over 15.5 (16+) | BKN @ CHI | draftkings | 19.60 | 18.28 | 12.63 | 7.9% | 4.8% | 5.5% | +7.3% | +55.2% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 7.5 (8+) | MIA @ IND | draftkings | 2.74 | 2.53 | 1.72 | 58.1% | 34.1% | 39.5% | +8.2% | +59.1% | 1.2% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIA @ IND | Tue 08 Dec 11:00 | 119.9–120.1 | MIA 49% | 2.02 / 1.98 | IND +0.5 | 239.5 | IND -1.5 covers 47%; o235.5 59% |
| CHA @ TOR | Tue 08 Dec 11:30 | 107.1–111.4 | CHA 38% | 2.62 / 1.62 | TOR -4.5 | 218.5 | TOR -6.5 covers 44%; o208.5 70% |
| BKN @ CHI | Tue 08 Dec 12:00 | 111.3–119.5 | BKN 28% | 3.54 / 1.39 | CHI -8.5 | 230.5 | CHI -3.5 covers 63%; o228.5 55% |
| GSW @ NOP | Tue 08 Dec 12:00 | 115.0–113.4 | GSW 55% | 1.83 / 2.20 | NOP +1.5 | 228.5 | NOP +3.5 covers 55%; o232.5 41% |

### MIA @ IND
Out: Johnny Furphy (IND), Quenton Jackson (IND), Ben Sheppard (IND), Keshad Johnson (MIA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 119.9–120.1 | MIA 49% | 2.02 / 1.98 | IND +0.5 | 239.5 | IND -1.5 covers 47%; o235.5 59% |
| Expected (weighted by chance each plays) | 120.7–119.8 | MIA 52% | 1.91 / 2.10 | IND +1.5 | 240.5 | IND -1.5 covers 44%; o235.5 61% |
| if Giannis Antetokounmpo plays | 121.1–119.4 | MIA 55% | 1.82 / 2.22 | IND +2.5 | 240.5 | IND -1.5 covers 42%; o235.5 60% |
| if Pelle Larsson plays | 120.2–120.2 | MIA 50% | 2.01 / 1.99 | IND +0.5 | 240.5 | IND -1.5 covers 47%; o235.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Giannis Antetokounmpo (MIA) | Questionable | 55% | 34.6 | 31.3 | 13.3 | 5.5 | 0.6 | 1.1 | 1.0 | 3.2 | 50.2 | full tables below |
| Pelle Larsson (MIA) | Questionable | 55% | 28.2 | 12.5 | 3.5 | 3.4 | 1.1 | 0.9 | 0.2 | 1.8 | 19.4 | full tables below |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Davion Mitchell | 99% | 37.9<br><sub>40,36,37,37,37</sub> | 19.1<br><sub>20,12,14,16,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 9.1<br><sub>10,9,9,9,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>3,1,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.4 | 3.0 | 31.5 |
| Bam Adebayo | 99% | 36.2<br><sub>35,37,38,36,35</sub> | 24.9<br><sub>17,25,19,8,23</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>11,7,9,10,13</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 4.7<br><sub>3,0,3,5,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.5 | 0.7 | 1.9 | 40.4 |
| Klay Thompson | 96% | 31.6<br><sub>31,21,30,28,29</sub> | 19.4<br><sub>7,6,17,27,18</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>0,2,3,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,7,1,1,1</sub> |  | 3.7<br><sub>1,2,3,7,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.6 | 1.4 | 25.0 |
| Ryan Conwell | 98% | 29.5<br><sub>18,25,18,23,27</sub> | 12.2<br><sub>7,8,6,4,13</sub> |  | 3.5<br><sub>1,2,2,5,2</sub> |  | 2.4<br><sub>1,1,3,2,3</sub> |  | 1.9<br><sub>1,2,2,0,3</sub> |  | 1.1 | 0.3 | 1.2 | 18.1 |
| Andrew Wiggins | 99% | 29.5<br><sub>24,24,22,23,18</sub> | 14.0<br><sub>8,7,9,5,8</sub> |  | 4.1<br><sub>2,4,2,4,1</sub> |  | 2.3<br><sub>2,2,2,1,0</sub> |  | 1.7<br><sub>0,1,1,1,1</sub> |  | 0.9 | 0.8 | 1.4 | 20.4 |
| Bobby Portis | 99% | 23.9<br><sub>15,15,18,17,14</sub> | 11.7<br><sub>5,9,8,2,8</sub> |  | 7.0<br><sub>5,2,9,5,8</sub> |  | 1.5<br><sub>1,0,0,1,1</sub> |  | 1.6<br><sub>1,1,2,0,2</sub> |  | 0.8 | 0.3 | 0.9 | 20.2 |
| Nikola Jovic | 58% | 19.7<br><sub>-,-,-,5,13</sub> | 8.4<br><sub>-,-,-,1,0</sub> |  | 3.9<br><sub>-,-,-,2,1</sub> |  | 2.3<br><sub>-,-,-,0,3</sub> |  | 1.1<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 14.6 |
| Myron Gardner | 88% | 19.3<br><sub>5,11,10,10,15</sub> | 7.0<br><sub>0,5,3,2,10</sub> |  | 4.6<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>0,0,0,0,0</sub> |  | 0.9<br><sub>0,1,1,0,2</sub> |  | 0.7 | 0.4 | 0.8 | 13.2 |
| Tim Hardaway Jr. | 48% | 17.9<br><sub>-,9,4,-,-</sub> | 7.8<br><sub>-,3,0,-,-</sub> |  | 2.1<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,1,0,-,-</sub> |  | 1.1<br><sub>-,1,0,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 10.9 |
| Simone Fontecchio | 48% | 17.2<br><sub>6,-,-,-,-</sub> | 8.3<br><sub>0,-,-,-,-</sub> |  | 3.2<br><sub>1,-,-,-,-</sub> |  | 1.3<br><sub>1,-,-,-,-</sub> |  | 1.2<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.7 | 12.8 |
| Dru Smith | 23% | 13.8<br><sub>-,-,-,-,-</sub> | 4.9<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.3 | 0.7 | 8.9 |
| Nick Richards | 26% | 8.5<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.5 |
| Vladislav Goldin | 48% | 8.0<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.8 | 0.5 | 5.9 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam | 98% | 33.8<br><sub>35,25,30,33,33</sub> | 24.6<br><sub>20,11,14,38,24</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>8,2,5,2,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,2,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 2.0 | 35.1 |
| Andrew Nembhard | 96% | 33.4<br><sub>38,26,38,27,35</sub> | 15.8<br><sub>15,14,9,5,10</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,4,1,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>6,3,9,5,12</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.2 | 2.4 | 27.1 |
| Aaron Nesmith | 88% | 30.3<br><sub>-,24,35,34,32</sub> | 13.4<br><sub>-,6,19,6,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,4,6,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,0,4,1,3</sub> |  | 1.9<br><sub>-,0,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.4 | 1.4 | 19.6 |
| Kelly Oubre Jr. | 96% | 26.1<br><sub>28,17,37,31,24</sub> | 12.8<br><sub>20,8,19,17,14</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>4,3,4,4,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>2,0,0,2,2</sub> |  | 1.3<br><sub>4,0,2,3,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 1.0 | 18.2 |
| Ivica Zubac | 96% | 25.6<br><sub>26,24,34,30,19</sub> | 11.2<br><sub>14,5,14,5,12</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.0<br><sub>15,16,16,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,4,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.1 |
| Tyrese Haliburton | 98% | 24.2<br><sub>-,-,-,16,-</sub> | 14.1<br><sub>-,-,-,12,-</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.9<br><sub>-,-,-,6,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.5 | 24.3 |
| Obi Toppin | 96% | 17.1<br><sub>24,15,22,18,16</sub> | 10.0<br><sub>17,2,15,8,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,2,3,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>4,1,0,0,3</sub> |  | 1.1<br><sub>2,0,3,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 0.9 | 15.2 |
| Braden Smith | 71% | 16.1<br><sub>24,21,-,-,26</sub> | 4.9<br><sub>6,2,-,-,8</sub> |  | 1.8<br><sub>2,1,-,-,4</sub> |  | 3.5<br><sub>6,1,-,-,11</sub> |  | 0.4<br><sub>1,0,-,-,2</sub> |  | 0.8 | 0.2 | 0.9 | 10.2 |
| Jay Huff | 63% | 13.3<br><sub>-,22,-,-,20</sub> | 6.3<br><sub>-,18,-,-,12</sub> |  | 2.5<br><sub>-,1,-,-,4</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.8 | 0.6 | 9.6 |
| T.J. McConnell | 86% | 12.5<br><sub>-,-,12,18,-</sub> | 6.8<br><sub>-,-,8,14,-</sub> |  | 1.8<br><sub>-,-,1,3,-</sub> |  | 4.0<br><sub>-,-,2,6,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 12.5 |
| Jalen Slawson | 96% | 12.2<br><sub>20,21,13,-,12</sub> | 3.9<br><sub>16,4,2,-,4</sub> |  | 2.9<br><sub>10,6,2,-,2</sub> |  | 1.3<br><sub>2,4,1,-,2</sub> |  | 0.2<br><sub>3,0,0,-,0</sub> |  | 0.6 | 0.6 | 0.6 | 8.1 |
| Jarace Walker | 63% | 10.0<br><sub>14,15,10,-,-</sub> | 4.2<br><sub>4,6,3,-,-</sub> |  | 2.4<br><sub>8,5,0,-,-</sub> |  | 1.1<br><sub>3,3,1,-,-</sub> |  | 0.4<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 7.8 |
| Larry Nance Jr. | 98% | 8.7<br><sub>4,8,10,15,8</sub> | 3.2<br><sub>0,2,4,11,6</sub> |  | 2.1<br><sub>0,2,5,6,3</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.2 | 0.3 | 5.9 |
| Kobe Brown | 67% | 8.0<br><sub>7,-,-,-,-</sub> | 2.9<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |

</details>

<details><summary>if Pelle Larsson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam (IND) | 98% | 33.8<br><sub>35,25,30,33,33</sub> | 24.6<br><sub>20,11,14,38,24</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>8,2,5,2,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,2,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 2.0 | 35.1 |
| Andrew Nembhard (IND) | 96% | 33.4<br><sub>38,26,38,27,35</sub> | 15.9<br><sub>15,14,9,5,10</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>2,4,1,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>6,3,9,5,12</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.2 | 2.3 | 27.2 |
| Aaron Nesmith (IND) | 88% | 30.4<br><sub>-,24,35,34,32</sub> | 13.4<br><sub>-,6,19,6,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,4,6,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,0,4,1,3</sub> |  | 1.9<br><sub>-,0,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.4 | 1.4 | 19.7 |
| Kelly Oubre Jr. (IND) | 96% | 26.1<br><sub>28,17,37,31,24</sub> | 12.8<br><sub>20,8,19,17,14</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,4,4,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>2,0,0,2,2</sub> |  | 1.3<br><sub>4,0,2,3,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 1.0 | 18.2 |
| Ivica Zubac (IND) | 96% | 25.7<br><sub>26,24,34,30,19</sub> | 11.2<br><sub>14,5,14,5,12</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.0<br><sub>15,16,16,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,4,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.1 |
| Tyrese Haliburton (IND) | 98% | 24.2<br><sub>-,-,-,16,-</sub> | 14.1<br><sub>-,-,-,12,-</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.9<br><sub>-,-,-,6,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.5 | 24.3 |
| Obi Toppin (IND) | 96% | 17.2<br><sub>24,15,22,18,16</sub> | 9.9<br><sub>17,2,15,8,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,2,3,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>4,1,0,0,3</sub> |  | 1.1<br><sub>2,0,3,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 0.9 | 15.1 |
| Braden Smith (IND) | 71% | 16.0<br><sub>24,21,-,-,26</sub> | 4.9<br><sub>6,2,-,-,8</sub> |  | 1.8<br><sub>2,1,-,-,4</sub> |  | 3.5<br><sub>6,1,-,-,11</sub> |  | 0.4<br><sub>1,0,-,-,2</sub> |  | 0.8 | 0.2 | 0.9 | 10.2 |
| Jay Huff (IND) | 63% | 13.3<br><sub>-,22,-,-,20</sub> | 6.2<br><sub>-,18,-,-,12</sub> |  | 2.5<br><sub>-,1,-,-,4</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.8 | 0.6 | 9.5 |
| T.J. McConnell (IND) | 86% | 12.5<br><sub>-,-,12,18,-</sub> | 6.7<br><sub>-,-,8,14,-</sub> |  | 1.8<br><sub>-,-,1,3,-</sub> |  | 3.9<br><sub>-,-,2,6,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.7 | 0.2 | 0.9 | 12.4 |
| Jalen Slawson (IND) | 96% | 12.2<br><sub>20,21,13,-,12</sub> | 3.9<br><sub>16,4,2,-,4</sub> |  | 2.9<br><sub>10,6,2,-,2</sub> |  | 1.3<br><sub>2,4,1,-,2</sub> |  | 0.2<br><sub>3,0,0,-,0</sub> |  | 0.6 | 0.6 | 0.6 | 8.1 |
| Jarace Walker (IND) | 63% | 10.0<br><sub>14,15,10,-,-</sub> | 4.2<br><sub>4,6,3,-,-</sub> |  | 2.5<br><sub>8,5,0,-,-</sub> |  | 1.1<br><sub>3,3,1,-,-</sub> |  | 0.4<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 7.8 |
| Larry Nance Jr. (IND) | 98% | 8.8<br><sub>4,8,10,15,8</sub> | 3.3<br><sub>0,2,4,11,6</sub> |  | 2.1<br><sub>0,2,5,6,3</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.4 | 6.0 |
| Kobe Brown (IND) | 67% | 8.0<br><sub>7,-,-,-,-</sub> | 2.9<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Davion Mitchell (MIA) | 99% | 37.4<br><sub>40,36,37,37,37</sub> | 18.3<br><sub>20,12,14,16,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.8<br><sub>10,9,9,9,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,1,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.4 | 2.6 | 30.4 |
| Bam Adebayo (MIA) | 99% | 36.2<br><sub>35,37,38,36,35</sub> | 23.9<br><sub>17,25,19,8,23</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.7<br><sub>11,7,9,10,13</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>3,0,3,5,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.6 | 0.7 | 1.9 | 39.0 |
| Klay Thompson (MIA) | 96% | 29.3<br><sub>31,21,30,28,29</sub> | 17.4<br><sub>7,6,17,27,18</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,2,3,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,7,1,1,1</sub> |  | 3.4<br><sub>1,2,3,7,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.6 | 1.2 | 22.3 |
| Pelle Larsson (MIA) | 100% | 28.2<br><sub>28,30,30,29,17</sub> | 12.5<br><sub>8,11,12,13,0</sub> | 9.5 · – | 3.5<br><sub>4,1,4,1,1</sub> | 2.5 | 3.4<br><sub>1,3,5,3,2</sub> | 2.5 | 1.1<br><sub>1,1,2,1,0</sub> | 1.5 | 0.9 | 0.2 | 1.8 | 19.4 |
| Andrew Wiggins (MIA) | 99% | 27.4<br><sub>24,24,22,23,18</sub> | 12.7<br><sub>8,7,9,5,8</sub> |  | 3.8<br><sub>2,4,2,4,1</sub> |  | 1.9<br><sub>2,2,2,1,0</sub> |  | 1.5<br><sub>0,1,1,1,1</sub> |  | 0.9 | 0.8 | 1.2 | 18.5 |
| Ryan Conwell (MIA) | 98% | 25.3<br><sub>18,25,18,23,27</sub> | 10.2<br><sub>7,8,6,4,13</sub> |  | 3.0<br><sub>1,2,2,5,2</sub> |  | 1.9<br><sub>1,1,3,2,3</sub> |  | 1.6<br><sub>1,2,2,0,3</sub> |  | 0.9 | 0.3 | 1.0 | 15.1 |
| Bobby Portis (MIA) | 99% | 20.4<br><sub>15,15,18,17,14</sub> | 9.8<br><sub>5,9,8,2,8</sub> |  | 6.1<br><sub>5,2,9,5,8</sub> |  | 1.2<br><sub>1,0,0,1,1</sub> |  | 1.3<br><sub>1,1,2,0,2</sub> |  | 0.6 | 0.2 | 0.7 | 17.2 |
| Nikola Jovic (MIA) | 58% | 16.2<br><sub>-,-,-,5,13</sub> | 6.7<br><sub>-,-,-,1,0</sub> |  | 3.2<br><sub>-,-,-,2,1</sub> |  | 1.9<br><sub>-,-,-,0,3</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 11.8 |
| Myron Gardner (MIA) | 88% | 16.0<br><sub>5,11,10,10,15</sub> | 5.8<br><sub>0,5,3,2,10</sub> |  | 3.7<br><sub>2,1,1,2,0</sub> |  | 1.3<br><sub>0,0,0,0,0</sub> |  | 0.7<br><sub>0,1,1,0,2</sub> |  | 0.5 | 0.3 | 0.7 | 10.8 |
| Simone Fontecchio (MIA) | 48% | 14.3<br><sub>6,-,-,-,-</sub> | 7.0<br><sub>0,-,-,-,-</sub> |  | 2.6<br><sub>1,-,-,-,-</sub> |  | 1.1<br><sub>1,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 10.7 |
| Tim Hardaway Jr. (MIA) | 48% | 13.6<br><sub>-,9,4,-,-</sub> | 5.9<br><sub>-,3,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.7<br><sub>-,1,0,-,-</sub> |  | 0.8<br><sub>-,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 8.2 |
| Dru Smith (MIA) | 23% | 10.8<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.2 | 0.6 | 6.9 |
| Nick Richards (MIA) | 26% | 7.2<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.7 |
| Vladislav Goldin (MIA) | 48% | 7.0<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.5 | 5.2 |

</details>

<details><summary>if Giannis Antetokounmpo plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Pascal Siakam (IND) | 98% | 33.7<br><sub>35,25,30,33,33</sub> | 24.4<br><sub>20,11,14,38,24</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>8,2,5,2,8</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>5,2,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.9<br><sub>2,0,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 2.0 | 34.8 |
| Andrew Nembhard (IND) | 96% | 33.5<br><sub>38,26,38,27,35</sub> | 15.8<br><sub>15,14,9,5,10</sub> | 14.5 · –<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,4,1,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>6,3,9,5,12</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.0 | 0.2 | 2.4 | 27.1 |
| Aaron Nesmith (IND) | 88% | 30.3<br><sub>-,24,35,34,32</sub> | 13.4<br><sub>-,6,19,6,16</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>-,4,6,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,0,4,1,3</sub> |  | 1.9<br><sub>-,0,3,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 0.4 | 1.4 | 19.6 |
| Kelly Oubre Jr. (IND) | 96% | 26.2<br><sub>28,17,37,31,24</sub> | 12.8<br><sub>20,8,19,17,14</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>4,3,4,4,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.3<br><sub>2,0,0,2,2</sub> |  | 1.3<br><sub>4,0,2,3,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 1.0 | 18.2 |
| Ivica Zubac (IND) | 96% | 25.6<br><sub>26,24,34,30,19</sub> | 11.2<br><sub>14,5,14,5,12</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 10.1<br><sub>15,16,16,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,2,4,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.4 | 23.1 |
| Tyrese Haliburton (IND) | 98% | 24.1<br><sub>-,-,-,16,-</sub> | 14.0<br><sub>-,-,-,12,-</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 6.9<br><sub>-,-,-,6,-</sub> | 7.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.5 | 1.5 | 24.1 |
| Obi Toppin (IND) | 96% | 17.2<br><sub>24,15,22,18,16</sub> | 9.9<br><sub>17,2,15,8,8</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>6,3,2,3,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>4,1,0,0,3</sub> |  | 1.1<br><sub>2,0,3,0,2</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.4 | 0.2 | 0.9 | 15.1 |
| Braden Smith (IND) | 71% | 16.1<br><sub>24,21,-,-,26</sub> | 4.9<br><sub>6,2,-,-,8</sub> |  | 1.8<br><sub>2,1,-,-,4</sub> |  | 3.5<br><sub>6,1,-,-,11</sub> |  | 0.4<br><sub>1,0,-,-,2</sub> |  | 0.8 | 0.2 | 0.9 | 10.2 |
| Jay Huff (IND) | 63% | 13.3<br><sub>-,22,-,-,20</sub> | 6.3<br><sub>-,18,-,-,12</sub> |  | 2.6<br><sub>-,1,-,-,4</sub> |  | 0.8<br><sub>-,0,-,-,0</sub> |  | 0.7<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.8 | 0.6 | 9.6 |
| T.J. McConnell (IND) | 86% | 12.5<br><sub>-,-,12,18,-</sub> | 6.7<br><sub>-,-,8,14,-</sub> |  | 1.8<br><sub>-,-,1,3,-</sub> |  | 3.9<br><sub>-,-,2,6,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.8 | 0.2 | 0.9 | 12.4 |
| Jalen Slawson (IND) | 96% | 12.2<br><sub>20,21,13,-,12</sub> | 3.9<br><sub>16,4,2,-,4</sub> |  | 3.0<br><sub>10,6,2,-,2</sub> |  | 1.3<br><sub>2,4,1,-,2</sub> |  | 0.3<br><sub>3,0,0,-,0</sub> |  | 0.6 | 0.6 | 0.6 | 8.2 |
| Jarace Walker (IND) | 63% | 10.0<br><sub>14,15,10,-,-</sub> | 4.2<br><sub>4,6,3,-,-</sub> |  | 2.5<br><sub>8,5,0,-,-</sub> |  | 1.1<br><sub>3,3,1,-,-</sub> |  | 0.4<br><sub>0,0,1,-,-</sub> |  | 0.4 | 0.2 | 0.6 | 7.8 |
| Larry Nance Jr. (IND) | 98% | 8.7<br><sub>4,8,10,15,8</sub> | 3.2<br><sub>0,2,4,11,6</sub> |  | 2.1<br><sub>0,2,5,6,3</sub> |  | 0.6<br><sub>0,2,0,0,0</sub> |  | 0.3<br><sub>0,0,0,1,1</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kobe Brown (IND) | 67% | 8.0<br><sub>7,-,-,-,-</sub> | 2.9<br><sub>4,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Davion Mitchell (MIA) | 99% | 37.8<br><sub>40,36,37,37,37</sub> | 16.1<br><sub>20,12,14,16,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>4,1,1,2,2</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 8.5<br><sub>10,9,9,9,12</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>3,1,1,3,2</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.3 | 0.4 | 2.4 | 27.8 |
| Bam Adebayo (MIA) | 99% | 36.2<br><sub>35,37,38,36,35</sub> | 20.8<br><sub>17,25,19,8,23</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 10.4<br><sub>11,7,9,10,13</sub> | 9.5<br><sub>o 53% · u 47%</sub> | 4.0<br><sub>3,0,3,5,9</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>1,1,2,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.6 | 0.7 | 1.7 | 35.3 |
| Giannis Antetokounmpo (MIA) | 100% | 34.6<br><sub>36,32,32,32,34</sub> | 31.3<br><sub>32,22,36,27,29</sub> | 28.5 · – | 13.3<br><sub>14,23,9,9,13</sub> | 12.5 | 5.5<br><sub>4,3,4,5,3</sub> | 5.5 | 0.6<br><sub>0,0,0,2,1</sub> | 0.5 | 1.1 | 1.0 | 3.2 | 50.2 |
| Klay Thompson (MIA) | 96% | 29.5<br><sub>31,21,30,28,29</sub> | 15.5<br><sub>7,6,17,27,18</sub> | 15.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>0,2,3,3,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>1,7,1,1,1</sub> |  | 3.2<br><sub>1,2,3,7,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 0.6 | 0.6 | 1.1 | 20.3 |
| Andrew Wiggins (MIA) | 99% | 25.8<br><sub>24,24,22,23,18</sub> | 10.2<br><sub>8,7,9,5,8</sub> |  | 3.4<br><sub>2,4,2,4,1</sub> |  | 1.7<br><sub>2,2,2,1,0</sub> |  | 1.3<br><sub>0,1,1,1,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.3 |
| Ryan Conwell (MIA) | 98% | 25.4<br><sub>18,25,18,23,27</sub> | 9.0<br><sub>7,8,6,4,13</sub> |  | 2.9<br><sub>1,2,2,5,2</sub> |  | 1.8<br><sub>1,1,3,2,3</sub> |  | 1.4<br><sub>1,2,2,0,3</sub> |  | 0.9 | 0.2 | 0.9 | 13.7 |
| Bobby Portis (MIA) | 99% | 18.1<br><sub>15,15,18,17,14</sub> | 8.1<br><sub>5,9,8,2,8</sub> |  | 5.2<br><sub>5,2,9,5,8</sub> |  | 1.0<br><sub>1,0,0,1,1</sub> |  | 1.1<br><sub>1,1,2,0,2</sub> |  | 0.6 | 0.2 | 0.6 | 14.3 |
| Tim Hardaway Jr. (MIA) | 48% | 13.3<br><sub>-,9,4,-,-</sub> | 5.2<br><sub>-,3,0,-,-</sub> |  | 1.5<br><sub>-,0,0,-,-</sub> |  | 0.6<br><sub>-,1,0,-,-</sub> |  | 0.7<br><sub>-,1,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.3 |
| Nikola Jovic (MIA) | 58% | 13.0<br><sub>-,-,-,5,13</sub> | 4.4<br><sub>-,-,-,1,0</sub> |  | 2.5<br><sub>-,-,-,2,1</sub> |  | 1.4<br><sub>-,-,-,0,3</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.6 | 8.3 |
| Myron Gardner (MIA) | 88% | 12.7<br><sub>5,11,10,10,15</sub> | 4.1<br><sub>0,5,3,2,10</sub> |  | 2.9<br><sub>2,1,1,2,0</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.3 | 0.5 | 7.9 |
| Simone Fontecchio (MIA) | 48% | 11.5<br><sub>6,-,-,-,-</sub> | 5.0<br><sub>0,-,-,-,-</sub> |  | 2.1<br><sub>1,-,-,-,-</sub> |  | 0.8<br><sub>1,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 7.9 |
| Dru Smith (MIA) | 23% | 10.3<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 0.6 | 6.0 |
| Vladislav Goldin (MIA) | 48% | 6.8<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.5 | 0.4 | 4.8 |
| Nick Richards (MIA) | 26% | 6.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.5 | 5.0 |

</details>


### CHA @ TOR
Out: Trayce Jackson-Davis (TOR), Kawhi Leonard (TOR), PJ Hall (CHA), Kon Knueppel (CHA), Liam McNeeley (CHA), Hannes Steinbach (CHA)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 107.1–111.4 | CHA 38% | 2.62 / 1.62 | TOR -4.5 | 218.5 | TOR -6.5 covers 44%; o208.5 70% |
| Expected (weighted by chance each plays) | 107.4–112.3 | CHA 37% | 2.74 / 1.58 | TOR -5.5 | 219.5 | TOR -6.5 covers 46%; o208.5 73% |
| if Coby White plays | 108.2–112.0 | CHA 40% | 2.53 / 1.65 | TOR -4.5 | 220.5 | TOR -6.5 covers 43%; o208.5 73% |
| if RJ Barrett plays | 106.8–112.3 | CHA 35% | 2.87 / 1.53 | TOR -5.5 | 219.5 | TOR -6.5 covers 48%; o208.5 71% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Coby White (CHA) | Questionable | 55% | 25.1 | 17.7 | 3.0 | 3.5 | 2.3 | 0.7 | 0.2 | 2.6 | 24.1 | full tables below |
| RJ Barrett (TOR) | Questionable | 55% | 29.4 | 18.8 | 5.0 | 3.6 | 1.6 | 0.8 | 0.3 | 1.9 | 27.4 | full tables below |

<details><summary>CHA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller | 99% | 32.9<br><sub>35,34,33,32,35</sub> | 22.2<br><sub>20,35,4,24,12</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>3,3,1,3,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>5,1,3,6,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.9<br><sub>4,4,0,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 3.2 | 29.8 |
| Naz Reid | 99% | 32.9<br><sub>38,35,38,29,32</sub> | 19.3<br><sub>24,18,27,16,9</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>6,8,4,10,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.8 | 2.7 | 29.2 |
| Moussa Diabate | 88% | 31.2<br><sub>35,38,-,30,31</sub> | 9.9<br><sub>10,14,-,7,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>10,14,-,7,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>3,2,-,6,3</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 1.0 | 0.9 | 1.8 | 22.6 |
| Grayson Allen | 98% | 28.0<br><sub>-,-,26,26,27</sub> | 15.7<br><sub>-,-,16,11,10</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,1,3,9</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,-,2,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>-,-,2,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 2.2 | 22.0 |
| Sion James | 99% | 22.2<br><sub>28,26,23,17,13</sub> | 5.6<br><sub>5,5,2,1,6</sub> |  | 3.4<br><sub>4,5,2,2,6</sub> |  | 2.1<br><sub>4,2,4,0,1</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.1 | 1.0 | 11.1 |
| Grant Williams | 91% | 21.6<br><sub>-,15,22,23,23</sub> | 8.4<br><sub>-,0,7,9,13</sub> |  | 3.7<br><sub>-,1,4,4,4</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 1.2<br><sub>-,0,2,1,3</sub> |  | 0.6 | 0.4 | 1.1 | 13.3 |
| Dennis Schroder | 63% | 20.1<br><sub>-,-,-,-,-</sub> | 7.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 2.4 | 13.0 |
| Christian Anderson | 96% | 19.9<br><sub>25,28,17,23,22</sub> | 8.2<br><sub>25,15,5,7,4</sub> |  | 2.0<br><sub>2,1,2,3,5</sub> |  | 3.1<br><sub>3,4,8,6,3</sub> |  | 1.1<br><sub>6,3,1,1,0</sub> |  | 0.6 | 0.2 | 1.9 | 13.3 |
| Ryan Kalkbrenner | 99% | 17.4<br><sub>9,-,26,18,16</sub> | 5.1<br><sub>0,-,8,6,4</sub> | 3.5 · –<br><sub>o 56% · u 44%</sub> | 4.7<br><sub>2,-,6,5,4</sub> |  | 0.9<br><sub>0,-,1,3,2</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 1.0 | 0.8 | 10.7 |
| Royce O'Neale | 64% | 15.6<br><sub>13,23,7,-,-</sub> | 4.6<br><sub>0,0,0,-,-</sub> |  | 2.5<br><sub>1,6,2,-,-</sub> |  | 0.9<br><sub>1,2,0,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 8.1 |
| Tidjane Salaun | 88% | 12.1<br><sub>17,8,-,11,11</sub> | 4.3<br><sub>0,4,-,2,6</sub> |  | 2.8<br><sub>5,1,-,6,1</sub> |  | 0.5<br><sub>1,0,-,0,1</sub> |  | 0.4<br><sub>0,1,-,0,1</sub> |  | 0.3 | 0.2 | 0.6 | 7.6 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 76% | 35.2<br><sub>38,36,38,38,-</sub> | 26.5<br><sub>31,34,41,39,-</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>5,1,10,4,-</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>8,5,4,9,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>2,2,2,2,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.6 | 1.3 | 2.9 | 39.4 |
| Immanuel Quickley | 96% | 33.1<br><sub>32,38,33,33,-</sub> | 19.1<br><sub>13,24,18,15,-</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,10,1,3,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>6,14,14,9,-</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.1 | 1.7 | 30.1 |
| Ja'Kobe Walter | 99% | 29.9<br><sub>36,24,36,34,20</sub> | 12.0<br><sub>15,3,15,12,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>6,3,4,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,3,2,1,0</sub> |  | 2.0<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.2 | 0.9 | 17.3 |
| Jakob Poeltl | 98% | 27.9<br><sub>28,35,27,28,30</sub> | 11.8<br><sub>15,17,6,11,16</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>10,9,7,8,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,2,3,2,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.5 | 21.6 |
| Allen Graves | 99% | 27.8<br><sub>31,33,23,29,37</sub> | 9.8<br><sub>7,9,7,12,25</sub> |  | 4.9<br><sub>2,9,3,7,8</sub> |  | 1.4<br><sub>0,1,1,0,3</sub> |  | 1.3<br><sub>2,3,1,2,3</sub> |  | 1.1 | 0.4 | 0.9 | 16.1 |
| Jamal Shead | 99% | 25.3<br><sub>26,18,20,19,37</sub> | 10.1<br><sub>11,4,4,10,23</sub> |  | 1.9<br><sub>2,2,3,0,1</sub> |  | 6.3<br><sub>6,7,6,3,9</sub> |  | 1.2<br><sub>3,0,0,2,2</sub> |  | 1.1 | 0.2 | 1.7 | 18.3 |
| Collin Murray-Boyles | 88% | 24.9<br><sub>24,25,27,25,-</sub> | 10.9<br><sub>6,19,18,6,-</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>10,7,5,5,-</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>1,1,0,1,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 1.4 | 1.1 | 1.6 | 17.9 |
| Jamison Battle | 99% | 23.0<br><sub>13,23,21,24,31</sub> | 9.8<br><sub>13,9,2,6,10</sub> |  | 3.1<br><sub>2,3,4,4,7</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 1.6<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 13.7 |
| Alijah Martin | 83% | 14.3<br><sub>8,7,5,-,32</sub> | 5.1<br><sub>0,5,0,-,12</sub> |  | 1.9<br><sub>2,0,0,-,3</sub> |  | 1.0<br><sub>0,0,0,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 7.9 |
| Malachi Smith | 64% | 12.5<br><sub>-,-,-,-,16</sub> | 4.3<br><sub>-,-,-,-,10</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.6 |
| Kyle Anderson | 48% | 9.0<br><sub>-,-,-,-,10</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.7 |
| Nate Bittle | 80% | 8.1<br><sub>-,-,-,-,9</sub> | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.5 | 0.8 | 0.7 |
| Jaden Bradley | 48% | 7.9<br><sub>-,-,-,-,13</sub> | 2.9<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.2 |
| Kevin McCullar Jr. | 16% | 6.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>if RJ Barrett plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller (CHA) | 99% | 32.9<br><sub>35,34,33,32,35</sub> | 22.1<br><sub>20,35,4,24,12</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>3,3,1,3,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 3.2<br><sub>5,1,3,6,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.0<br><sub>4,4,0,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 3.2 | 29.6 |
| Naz Reid (CHA) | 99% | 32.9<br><sub>38,35,38,29,32</sub> | 19.4<br><sub>24,18,27,16,9</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>6,8,4,10,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.5<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>3,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.8 | 2.7 | 29.2 |
| Moussa Diabate (CHA) | 88% | 31.2<br><sub>35,38,-,30,31</sub> | 10.0<br><sub>10,14,-,7,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 10.2<br><sub>10,14,-,7,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>3,2,-,6,3</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 1.0 | 0.9 | 1.8 | 22.6 |
| Grayson Allen (CHA) | 98% | 28.0<br><sub>-,-,26,26,27</sub> | 15.7<br><sub>-,-,16,11,10</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,1,3,9</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>-,-,2,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>-,-,2,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9 | 0.3 | 2.2 | 22.0 |
| Sion James (CHA) | 99% | 22.2<br><sub>28,26,23,17,13</sub> | 5.7<br><sub>5,5,2,1,6</sub> |  | 3.4<br><sub>4,5,2,2,6</sub> |  | 2.1<br><sub>4,2,4,0,1</sub> |  | 0.7<br><sub>1,1,0,0,0</sub> |  | 0.7 | 0.1 | 1.0 | 11.1 |
| Grant Williams (CHA) | 91% | 21.6<br><sub>-,15,22,23,23</sub> | 8.4<br><sub>-,0,7,9,13</sub> |  | 3.6<br><sub>-,1,4,4,4</sub> |  | 1.3<br><sub>-,0,1,0,1</sub> |  | 1.2<br><sub>-,0,2,1,3</sub> |  | 0.6 | 0.5 | 1.1 | 13.4 |
| Dennis Schroder (CHA) | 63% | 20.2<br><sub>-,-,-,-,-</sub> | 7.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 3.2<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 2.5 | 13.0 |
| Christian Anderson (CHA) | 96% | 19.9<br><sub>25,28,17,23,22</sub> | 8.2<br><sub>25,15,5,7,4</sub> |  | 2.0<br><sub>2,1,2,3,5</sub> |  | 3.1<br><sub>3,4,8,6,3</sub> |  | 1.2<br><sub>6,3,1,1,0</sub> |  | 0.6 | 0.2 | 1.9 | 13.3 |
| Ryan Kalkbrenner (CHA) | 99% | 17.3<br><sub>9,-,26,18,16</sub> | 5.1<br><sub>0,-,8,6,4</sub> | 3.5 · –<br><sub>o 56% · u 44%</sub> | 4.7<br><sub>2,-,6,5,4</sub> |  | 0.9<br><sub>0,-,1,3,2</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.4 | 1.0 | 0.8 | 10.7 |
| Royce O'Neale (CHA) | 64% | 15.5<br><sub>13,23,7,-,-</sub> | 4.6<br><sub>0,0,0,-,-</sub> |  | 2.5<br><sub>1,6,2,-,-</sub> |  | 0.9<br><sub>1,2,0,-,-</sub> |  | 0.7<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.2 | 0.6 | 8.0 |
| Tidjane Salaun (CHA) | 88% | 12.0<br><sub>17,8,-,11,11</sub> | 4.3<br><sub>0,4,-,2,6</sub> |  | 2.8<br><sub>5,1,-,6,1</sub> |  | 0.5<br><sub>1,0,-,0,1</sub> |  | 0.4<br><sub>0,1,-,0,1</sub> |  | 0.3 | 0.2 | 0.6 | 7.6 |
| Scottie Barnes (TOR) | 76% | 32.6<br><sub>38,36,38,38,-</sub> | 23.2<br><sub>31,34,41,39,-</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>5,1,10,4,-</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 5.9<br><sub>8,5,4,9,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>2,2,2,2,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.5 | 1.2 | 2.5 | 34.9 |
| RJ Barrett (TOR) | 100% | 29.4<br><sub>-,-,-,-,-</sub> | 18.8<br><sub>-,-,-,-,-</sub> | 15.5 · – | 5.0<br><sub>-,-,-,-,-</sub> | 4.5 | 3.6<br><sub>-,-,-,-,-</sub> | 2.5 | 1.6<br><sub>-,-,-,-,-</sub> | 1.5 | 0.8 | 0.3 | 1.9 | 27.4 |
| Immanuel Quickley (TOR) | 96% | 29.4<br><sub>32,38,33,33,-</sub> | 16.1<br><sub>13,24,18,15,-</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,10,1,3,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.5<br><sub>6,14,14,9,-</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.1 | 1.4 | 25.9 |
| Ja'Kobe Walter (TOR) | 99% | 26.1<br><sub>36,24,36,34,20</sub> | 10.4<br><sub>15,3,15,12,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>6,3,4,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,3,2,1,0</sub> |  | 1.8<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.2 | 0.8 | 15.1 |
| Jakob Poeltl (TOR) | 98% | 24.7<br><sub>28,35,27,28,30</sub> | 10.6<br><sub>15,17,6,11,16</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 6.6<br><sub>10,9,7,8,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,2,3,2,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.9 | 1.3 | 19.3 |
| Allen Graves (TOR) | 99% | 21.9<br><sub>31,33,23,29,37</sub> | 7.9<br><sub>7,9,7,12,25</sub> |  | 4.0<br><sub>2,9,3,7,8</sub> |  | 1.0<br><sub>0,1,1,0,3</sub> |  | 1.0<br><sub>2,3,1,2,3</sub> |  | 0.9 | 0.3 | 0.7 | 12.8 |
| Collin Murray-Boyles (TOR) | 88% | 21.9<br><sub>24,25,27,25,-</sub> | 9.5<br><sub>6,19,18,6,-</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>10,7,5,5,-</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,1,0,1,-</sub> |  | 0.3<br><sub>0,1,0,0,-</sub> |  | 1.2 | 0.9 | 1.3 | 15.5 |
| Jamal Shead (TOR) | 99% | 21.7<br><sub>26,18,20,19,37</sub> | 8.3<br><sub>11,4,4,10,23</sub> |  | 1.6<br><sub>2,2,3,0,1</sub> |  | 5.5<br><sub>6,7,6,3,9</sub> |  | 1.0<br><sub>3,0,0,2,2</sub> |  | 0.9 | 0.2 | 1.4 | 15.4 |
| Jamison Battle (TOR) | 99% | 16.6<br><sub>13,23,21,24,31</sub> | 6.9<br><sub>13,9,2,6,10</sub> |  | 2.3<br><sub>2,3,4,4,7</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.0<br><sub>3,1,0,1,2</sub> |  | 0.3 | 0.1 | 0.4 | 9.7 |
| Alijah Martin (TOR) | 83% | 9.9<br><sub>8,7,5,-,32</sub> | 3.7<br><sub>0,5,0,-,12</sub> |  | 1.3<br><sub>2,0,0,-,3</sub> |  | 0.7<br><sub>0,0,0,-,3</sub> |  | 0.3<br><sub>0,1,0,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |
| Malachi Smith (TOR) | 64% | 8.7<br><sub>-,-,-,-,16</sub> | 3.0<br><sub>-,-,-,-,10</sub> |  | 1.3<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.4 |
| Nate Bittle (TOR) | 80% | 7.0<br><sub>-,-,-,-,9</sub> | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.6 | 0.6 |
| Kyle Anderson (TOR) | 48% | 6.9<br><sub>-,-,-,-,10</sub> | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,3</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.2 | 0.3 | 4.5 |
| Jaden Bradley (TOR) | 48% | 6.6<br><sub>-,-,-,-,13</sub> | 2.7<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.9<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.6 |
| Kevin McCullar Jr. (TOR) | 16% | 5.1<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.1 |

</details>

<details><summary>if Coby White plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Miller (CHA) | 99% | 31.1<br><sub>35,34,33,32,35</sub> | 19.2<br><sub>20,35,4,24,12</sub> | 20.5 · –<br><sub>o 47% · u 53%</sub> | 4.2<br><sub>3,3,1,3,3</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.9<br><sub>5,1,3,6,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>4,4,0,2,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 2.7 | 26.3 |
| Naz Reid (CHA) | 99% | 30.7<br><sub>38,35,38,29,32</sub> | 16.6<br><sub>24,18,27,16,9</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 7.0<br><sub>6,8,4,10,3</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>3,2,2,4,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>3,2,1,2,1</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.9 | 0.7 | 2.3 | 25.8 |
| Moussa Diabate (CHA) | 88% | 28.9<br><sub>35,38,-,30,31</sub> | 9.0<br><sub>10,14,-,7,10</sub> | 8.5 · –<br><sub>o 52% · u 48%</sub> | 9.3<br><sub>10,14,-,7,9</sub> | 9.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>3,2,-,6,3</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.9 | 0.9 | 1.6 | 20.5 |
| Coby White (CHA) | 100% | 25.1<br><sub>28,25,31,31,30</sub> | 17.7<br><sub>21,11,37,32,25</sub> | 18.5 · – | 3.0<br><sub>3,5,3,2,3</sub> | 2.5 | 3.5<br><sub>2,6,4,2,4</sub> | 3.5 | 2.3<br><sub>5,0,5,7,4</sub> | 2.5 | 0.7 | 0.2 | 2.6 | 24.1 |
| Grayson Allen (CHA) | 98% | 25.0<br><sub>-,-,26,26,27</sub> | 12.7<br><sub>-,-,16,11,10</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>-,-,1,3,9</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>-,-,2,3,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>-,-,2,3,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.3 | 1.9 | 18.2 |
| Grant Williams (CHA) | 91% | 19.2<br><sub>-,15,22,23,23</sub> | 7.3<br><sub>-,0,7,9,13</sub> |  | 3.2<br><sub>-,1,4,4,4</sub> |  | 1.1<br><sub>-,0,1,0,1</sub> |  | 1.0<br><sub>-,0,2,1,3</sub> |  | 0.5 | 0.4 | 0.9 | 11.7 |
| Sion James (CHA) | 99% | 18.9<br><sub>28,26,23,17,13</sub> | 4.7<br><sub>5,5,2,1,6</sub> |  | 2.9<br><sub>4,5,2,2,6</sub> |  | 1.8<br><sub>4,2,4,0,1</sub> |  | 0.5<br><sub>1,1,0,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.4 |
| Dennis Schroder (CHA) | 63% | 17.2<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.9 | 11.2 |
| Christian Anderson (CHA) | 96% | 15.8<br><sub>25,28,17,23,22</sub> | 6.4<br><sub>25,15,5,7,4</sub> |  | 1.6<br><sub>2,1,2,3,5</sub> |  | 2.4<br><sub>3,4,8,6,3</sub> |  | 0.9<br><sub>6,3,1,1,0</sub> |  | 0.5 | 0.2 | 1.4 | 10.4 |
| Ryan Kalkbrenner (CHA) | 99% | 15.1<br><sub>9,-,26,18,16</sub> | 4.3<br><sub>0,-,8,6,4</sub> | 3.5 · –<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>2,-,6,5,4</sub> |  | 0.8<br><sub>0,-,1,3,2</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.9 | 0.7 | 9.1 |
| Royce O'Neale (CHA) | 64% | 13.5<br><sub>13,23,7,-,-</sub> | 3.9<br><sub>0,0,0,-,-</sub> |  | 2.2<br><sub>1,6,2,-,-</sub> |  | 0.7<br><sub>1,2,0,-,-</sub> |  | 0.5<br><sub>0,0,0,-,-</sub> |  | 0.4 | 0.2 | 0.5 | 6.8 |
| Tidjane Salaun (CHA) | 88% | 10.1<br><sub>17,8,-,11,11</sub> | 3.5<br><sub>0,4,-,2,6</sub> |  | 2.3<br><sub>5,1,-,6,1</sub> |  | 0.4<br><sub>1,0,-,0,1</sub> |  | 0.3<br><sub>0,1,-,0,1</sub> |  | 0.3 | 0.2 | 0.5 | 6.2 |
| Scottie Barnes (TOR) | 76% | 35.2<br><sub>38,36,38,38,-</sub> | 26.5<br><sub>31,34,41,39,-</sub> | 24.5 · –<br><sub>o 50% · u 50%</sub> | 6.4<br><sub>5,1,10,4,-</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 6.5<br><sub>8,5,4,9,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>2,2,2,2,-</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.6 | 1.3 | 2.9 | 39.5 |
| Immanuel Quickley (TOR) | 96% | 33.1<br><sub>32,38,33,33,-</sub> | 19.1<br><sub>13,24,18,15,-</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,10,1,3,-</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.3<br><sub>6,14,14,9,-</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,4,3,3,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.1 | 1.7 | 30.2 |
| Ja'Kobe Walter (TOR) | 99% | 29.8<br><sub>36,24,36,34,20</sub> | 12.1<br><sub>15,3,15,12,8</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>6,3,4,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,3,2,1,0</sub> |  | 2.0<br><sub>2,0,3,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.3 | 0.2 | 0.9 | 17.4 |
| Jakob Poeltl (TOR) | 98% | 27.9<br><sub>28,35,27,28,30</sub> | 11.7<br><sub>15,17,6,11,16</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>10,9,7,8,10</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,2,3,2,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 1.0 | 1.5 | 21.6 |
| Allen Graves (TOR) | 99% | 27.8<br><sub>31,33,23,29,37</sub> | 9.8<br><sub>7,9,7,12,25</sub> |  | 4.9<br><sub>2,9,3,7,8</sub> |  | 1.3<br><sub>0,1,1,0,3</sub> |  | 1.3<br><sub>2,3,1,2,3</sub> |  | 1.1 | 0.4 | 0.9 | 16.0 |
| Jamal Shead (TOR) | 99% | 25.4<br><sub>26,18,20,19,37</sub> | 10.2<br><sub>11,4,4,10,23</sub> |  | 1.9<br><sub>2,2,3,0,1</sub> |  | 6.3<br><sub>6,7,6,3,9</sub> |  | 1.2<br><sub>3,0,0,2,2</sub> |  | 1.1 | 0.2 | 1.7 | 18.3 |
| Collin Murray-Boyles (TOR) | 88% | 25.0<br><sub>24,25,27,25,-</sub> | 10.9<br><sub>6,19,18,6,-</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>10,7,5,5,-</sub> | 5.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,1,0,1,-</sub> |  | 0.4<br><sub>0,1,0,0,-</sub> |  | 1.4 | 1.1 | 1.6 | 17.9 |
| Jamison Battle (TOR) | 99% | 23.0<br><sub>13,23,21,24,31</sub> | 9.8<br><sub>13,9,2,6,10</sub> |  | 3.1<br><sub>2,3,4,4,7</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 1.6<br><sub>3,1,0,1,2</sub> |  | 0.5 | 0.1 | 0.6 | 13.7 |
| Alijah Martin (TOR) | 83% | 14.4<br><sub>8,7,5,-,32</sub> | 5.1<br><sub>0,5,0,-,12</sub> |  | 1.9<br><sub>2,0,0,-,3</sub> |  | 0.9<br><sub>0,0,0,-,3</sub> |  | 0.5<br><sub>0,1,0,-,0</sub> |  | 0.6 | 0.2 | 0.8 | 7.9 |
| Malachi Smith (TOR) | 64% | 12.5<br><sub>-,-,-,-,16</sub> | 4.3<br><sub>-,-,-,-,10</sub> |  | 1.8<br><sub>-,-,-,-,3</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.7 |
| Kyle Anderson (TOR) | 48% | 9.0<br><sub>-,-,-,-,10</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.5<br><sub>-,-,-,-,3</sub> |  | 1.6<br><sub>-,-,-,-,3</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.3 | 0.5 | 5.8 |
| Nate Bittle (TOR) | 80% | 8.2<br><sub>-,-,-,-,9</sub> | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.5 | 0.8 | 0.7 |
| Jaden Bradley (TOR) | 48% | 7.9<br><sub>-,-,-,-,13</sub> | 2.8<br><sub>-,-,-,-,3</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,1</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.6 | 5.1 |
| Kevin McCullar Jr. (TOR) | 16% | 6.9<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.0 |

</details>


### BKN @ CHI
Out: Tobe Awaka (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN), Moritz Wagner (BKN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.3–119.5 | BKN 28% | 3.54 / 1.39 | CHI -8.5 | 230.5 | CHI -3.5 covers 63%; o228.5 55% |
| Expected (weighted by chance each plays) | 111.3–119.6 | BKN 28% | 3.58 / 1.39 | CHI -8.5 | 230.5 | CHI -3.5 covers 64%; o228.5 55% |
| if Norman Powell plays | 111.0–120.4 | BKN 25% | 3.94 / 1.34 | CHI -9.5 | 231.5 | CHI -3.5 covers 67%; o228.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Norman Powell (CHI) | Doubtful | 20% | 24.6 | 17.3 | 2.7 | 2.2 | 2.1 | 1.0 | 0.2 | 1.7 | 22.1 | full tables below |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. | 96% | 36.0<br><sub>34,31,37,38,41</sub> | 23.0<br><sub>12,17,23,24,35</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>11,2,7,8,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>4,0,3,5,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>2,3,4,6,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.4 | 2.5 | 32.8 |
| Julius Randle | 99% | 35.4<br><sub>39,31,35,35,37</sub> | 23.2<br><sub>28,21,28,20,18</sub> | 23.5 · –<br><sub>o 46% · u 53%</sub> | 6.4<br><sub>9,5,6,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>3,5,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,0,3,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.2 | 3.5 | 34.7 |
| Mikel Brown Jr. | 98% | 28.9<br><sub>23,25,26,31,29</sub> | 14.6<br><sub>6,21,9,9,24</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,2,0,2,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>2,2,5,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,4,1,1,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.2 | 2.1 | 21.8 |
| Day'Ron Sharpe | 99% | 27.6<br><sub>31,20,29,28,28</sub> | 11.9<br><sub>11,7,19,15,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 9.5<br><sub>14,4,12,6,3</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,2,5,0,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>1,0,1,0,0</sub> |  | 1.6 | 1.1 | 2.0 | 25.7 |
| Noah Clowney | 99% | 25.6<br><sub>27,21,24,21,27</sub> | 10.7<br><sub>17,6,8,15,12</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,3,4,2,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,3,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.8 | 0.6 | 1.2 | 16.5 |
| Danny Wolf | 96% | 25.0<br><sub>19,22,24,25,27</sub> | 10.0<br><sub>5,5,3,3,11</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>0,2,2,6,11</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 1.3<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.7 | 1.5 | 18.0 |
| Egor Demin | 92% | 23.9<br><sub>25,17,22,20,18</sub> | 10.8<br><sub>15,7,16,9,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.3<br><sub>4,1,3,3,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>0,1,4,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.4 | 1.8 | 17.0 |
| Keon Ellis | 97% | 23.1<br><sub>23,17,24,21,24</sub> | 5.8<br><sub>7,0,6,4,8</sub> |  | 2.4<br><sub>2,1,4,1,4</sub> |  | 1.8<br><sub>3,1,4,1,2</sub> |  | 0.8<br><sub>1,0,1,1,2</sub> |  | 1.2 | 0.6 | 0.7 | 9.9 |
| Grant Nelson | 96% | 12.9<br><sub>13,21,20,21,9</sub> | 3.0<br><sub>1,0,6,2,0</sub> |  | 2.9<br><sub>6,5,2,4,3</sub> |  | 1.3<br><sub>0,4,1,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 7.2 |
| Terance Mann | 52% | 12.7<br><sub>2,7,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 5.7 |
| Josh Minott | 47% | 10.0<br><sub>-,9,-,-,-</sub> | 4.8<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.6 | 0.4 | 0.5 | 7.1 |
| Tyler Bilodeau | 38% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matas Buzelis | 99% | 30.7<br><sub>27,34,35,32,30</sub> | 19.7<br><sub>15,24,22,26,16</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>6,5,7,5,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>0,0,0,3,3</sub> |  | 2.4<br><sub>4,0,2,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.8 | 1.2 | 2.1 | 27.4 |
| Josh Giddey | 99% | 29.6<br><sub>22,34,-,31,26</sub> | 13.8<br><sub>4,12,-,6,12</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 7.4<br><sub>2,11,-,4,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 9.9<br><sub>11,7,-,12,5</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.4<br><sub>0,0,-,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.6 | 3.1 | 31.0 |
| Jalen Smith | 99% | 27.5<br><sub>25,-,30,31,26</sub> | 15.7<br><sub>11,-,9,26,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 8.1<br><sub>6,-,12,1,10</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>4,-,3,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>1,-,2,6,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 1.0 | 1.4 | 26.1 |
| Buddy Hield | 93% | 24.4<br><sub>27,27,32,17,30</sub> | 13.2<br><sub>17,9,19,6,17</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,4,6,1,8</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>0,4,8,0,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,3,5,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.3 | 1.4 | 19.2 |
| Isaac Okoro | 99% | 24.0<br><sub>27,31,24,27,18</sub> | 8.3<br><sub>12,10,4,2,5</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>4,3,2,5,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>3,0,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9<br><sub>3,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 0.9 | 12.6 |
| Tre Jones | 99% | 22.1<br><sub>27,20,36,20,19</sub> | 13.3<br><sub>16,10,19,16,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>4,4,2,3,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>9,8,8,7,1</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.5<br><sub>1,0,0,0,0</sub> |  | 1.0 | 0.2 | 1.5 | 21.2 |
| Nic Claxton | 98% | 19.0<br><sub>23,29,18,17,17</sub> | 7.9<br><sub>6,10,7,4,4</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>6,2,2,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>0,0,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.0 | 14.4 |
| Jordan Hawkins | 88% | 18.3<br><sub>18,21,16,31,21</sub> | 8.8<br><sub>19,10,10,18,0</sub> |  | 2.2<br><sub>1,3,3,4,1</sub> |  | 1.4<br><sub>2,2,0,3,2</sub> |  | 1.3<br><sub>4,3,1,5,0</sub> |  | 0.5 | 0.3 | 0.9 | 12.4 |
| Patrick Williams | 96% | 17.4<br><sub>19,15,24,17,14</sub> | 6.6<br><sub>7,11,5,8,6</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.6<br><sub>5,1,4,6,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3<br><sub>2,0,1,0,0</sub> |  | 0.8<br><sub>1,3,1,2,2</sub> |  | 0.7 | 0.3 | 0.9 | 10.5 |
| Noa Essengue | 98% | 14.9<br><sub>4,11,13,17,25</sub> | 6.8<br><sub>6,5,6,11,9</sub> |  | 3.4<br><sub>2,0,3,5,4</sub> |  | 0.8<br><sub>0,2,1,1,0</sub> |  | 0.7<br><sub>1,1,0,2,1</sub> |  | 0.7 | 0.3 | 0.8 | 10.9 |
| Leonard Miller | 52% | 9.9<br><sub>-,-,-,-,9</sub> | 4.9<br><sub>-,-,-,-,4</sub> |  | 2.5<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.3 | 0.5 | 8.1 |
| Zach Collins | 58% | 9.5<br><sub>-,19,-,-,3</sub> | 4.2<br><sub>-,6,-,-,5</sub> |  | 2.5<br><sub>-,3,-,-,1</sub> |  | 1.1<br><sub>-,2,-,-,1</sub> |  | 0.3<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.3 | 0.6 | 7.8 |
| Orlando Robinson | 25% | 7.2<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |
| Dailyn Swain | 52% | 6.8<br><sub>-,-,12,-,3</sub> | 3.1<br><sub>-,-,7,-,0</sub> |  | 1.0<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,1,-,1</sub> |  | 0.2<br><sub>-,-,1,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |

</details>

<details><summary>if Norman Powell plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (BKN) | 96% | 36.0<br><sub>34,31,37,38,41</sub> | 23.1<br><sub>12,17,23,24,35</sub> | 20.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>11,2,7,8,6</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 2.9<br><sub>4,0,3,5,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>2,3,4,6,6</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.2 | 0.4 | 2.5 | 32.9 |
| Julius Randle (BKN) | 99% | 35.3<br><sub>39,31,35,35,37</sub> | 23.1<br><sub>28,21,28,20,18</sub> | 23.5 · –<br><sub>o 46% · u 53%</sub> | 6.4<br><sub>9,5,6,6,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 5.1<br><sub>3,5,3,4,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>2,0,3,4,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.2 | 3.6 | 34.6 |
| Mikel Brown Jr. (BKN) | 98% | 28.9<br><sub>23,25,26,31,29</sub> | 14.6<br><sub>6,21,9,9,24</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 2.8<br><sub>2,2,0,2,6</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,2,5,6,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,4,1,1,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.2 | 2.1 | 21.8 |
| Day'Ron Sharpe (BKN) | 99% | 27.6<br><sub>31,20,29,28,28</sub> | 11.9<br><sub>11,7,19,15,8</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 9.4<br><sub>14,4,12,6,3</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>5,2,5,0,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>1,0,1,0,0</sub> |  | 1.6 | 1.1 | 2.0 | 25.7 |
| Noah Clowney (BKN) | 99% | 25.7<br><sub>27,21,24,21,27</sub> | 10.7<br><sub>17,6,8,15,12</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.3<br><sub>5,3,4,2,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.5<br><sub>1,3,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>3,1,2,4,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.7 | 1.2 | 16.5 |
| Danny Wolf (BKN) | 96% | 25.1<br><sub>19,22,24,25,27</sub> | 10.0<br><sub>5,5,3,3,11</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>0,2,2,6,11</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 1.3<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.6 | 0.7 | 1.5 | 18.0 |
| Egor Demin (BKN) | 92% | 24.0<br><sub>25,17,22,20,18</sub> | 10.8<br><sub>15,7,16,9,3</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>3,1,2,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>4,1,3,3,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,1,4,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.4 | 1.8 | 17.1 |
| Keon Ellis (BKN) | 97% | 23.0<br><sub>23,17,24,21,24</sub> | 5.7<br><sub>7,0,6,4,8</sub> |  | 2.4<br><sub>2,1,4,1,4</sub> |  | 1.7<br><sub>3,1,4,1,2</sub> |  | 0.8<br><sub>1,0,1,1,2</sub> |  | 1.2 | 0.6 | 0.7 | 9.9 |
| Grant Nelson (BKN) | 96% | 12.9<br><sub>13,21,20,21,9</sub> | 3.0<br><sub>1,0,6,2,0</sub> |  | 2.9<br><sub>6,5,2,4,3</sub> |  | 1.3<br><sub>0,4,1,2,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 7.2 |
| Terance Mann (BKN) | 52% | 12.7<br><sub>2,7,-,-,-</sub> | 2.9<br><sub>0,2,-,-,-</sub> |  | 1.6<br><sub>0,0,-,-,-</sub> |  | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 5.7 |
| Josh Minott (BKN) | 47% | 10.1<br><sub>-,9,-,-,-</sub> | 4.8<br><sub>-,3,-,-,-</sub> |  | 1.8<br><sub>-,1,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.5<br><sub>-,1,-,-,-</sub> |  | 0.6 | 0.4 | 0.5 | 7.1 |
| Tyler Bilodeau (BKN) | 38% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Matas Buzelis (CHI) | 99% | 27.7<br><sub>27,34,35,32,30</sub> | 17.7<br><sub>15,24,22,26,16</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>6,5,7,5,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>0,0,0,3,3</sub> |  | 2.2<br><sub>4,0,2,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.7 | 1.1 | 1.8 | 24.8 |
| Josh Giddey (CHI) | 99% | 26.4<br><sub>22,34,-,31,26</sub> | 11.3<br><sub>4,12,-,6,12</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 6.6<br><sub>2,11,-,4,7</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 9.0<br><sub>11,7,-,12,5</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 1.2<br><sub>0,0,-,0,2</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.9 | 0.6 | 2.9 | 26.9 |
| Norman Powell (CHI) | 100% | 24.6<br><sub>-,-,-,-,-</sub> | 17.3<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.0 | 0.2 | 1.7 | 22.1 |
| Jalen Smith (CHI) | 99% | 24.6<br><sub>25,-,30,31,26</sub> | 13.8<br><sub>11,-,9,26,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>6,-,12,1,10</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>4,-,3,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.9<br><sub>1,-,2,6,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.7 | 0.9 | 1.2 | 23.3 |
| Isaac Okoro (CHI) | 99% | 21.8<br><sub>27,31,24,27,18</sub> | 7.5<br><sub>12,10,4,2,5</sub> | 9.5 · –<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,3,2,5,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>3,0,1,2,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>3,1,0,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.4 | 0.7 | 11.6 |
| Buddy Hield (CHI) | 93% | 20.3<br><sub>27,27,32,17,30</sub> | 10.9<br><sub>17,9,19,6,17</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>5,4,6,1,8</sub> | 4.5<br><sub>o 39% · u 61%</sub> | 2.0<br><sub>0,4,8,0,1</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>4,3,5,2,5</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 1.1 | 16.0 |
| Tre Jones (CHI) | 99% | 19.5<br><sub>27,20,36,20,19</sub> | 11.6<br><sub>16,10,19,16,13</sub> | 13.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,4,2,3,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>9,8,8,7,1</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.4<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.2 | 1.3 | 18.7 |
| Nic Claxton (CHI) | 98% | 17.7<br><sub>23,29,18,17,17</sub> | 7.4<br><sub>6,10,7,4,4</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>6,2,2,3,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>0,0,1,3,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 0.9 | 13.5 |
| Patrick Williams (CHI) | 96% | 15.4<br><sub>19,15,24,17,14</sub> | 5.9<br><sub>7,11,5,8,6</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>5,1,4,6,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>1,3,1,2,2</sub> |  | 0.6 | 0.3 | 0.8 | 9.4 |
| Jordan Hawkins (CHI) | 88% | 14.4<br><sub>18,21,16,31,21</sub> | 6.9<br><sub>19,10,10,18,0</sub> |  | 1.8<br><sub>1,3,3,4,1</sub> |  | 1.1<br><sub>2,2,0,3,2</sub> |  | 1.0<br><sub>4,3,1,5,0</sub> |  | 0.4 | 0.2 | 0.6 | 9.8 |
| Noa Essengue (CHI) | 98% | 11.3<br><sub>4,11,13,17,25</sub> | 5.2<br><sub>6,5,6,11,9</sub> |  | 2.6<br><sub>2,0,3,5,4</sub> |  | 0.6<br><sub>0,2,1,1,0</sub> |  | 0.5<br><sub>1,1,0,2,1</sub> |  | 0.6 | 0.2 | 0.6 | 8.4 |
| Leonard Miller (CHI) | 52% | 8.6<br><sub>-,-,-,-,9</sub> | 4.3<br><sub>-,-,-,-,4</sub> |  | 2.2<br><sub>-,-,-,-,4</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.2 | 0.4 | 7.2 |
| Zach Collins (CHI) | 58% | 8.3<br><sub>-,19,-,-,3</sub> | 3.7<br><sub>-,6,-,-,5</sub> |  | 2.2<br><sub>-,3,-,-,1</sub> |  | 1.0<br><sub>-,2,-,-,1</sub> |  | 0.2<br><sub>-,2,-,-,1</sub> |  | 0.3 | 0.3 | 0.5 | 6.9 |
| Orlando Robinson (CHI) | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.5 |
| Dailyn Swain (CHI) | 52% | 5.7<br><sub>-,-,12,-,3</sub> | 2.6<br><sub>-,-,7,-,0</sub> |  | 0.8<br><sub>-,-,1,-,0</sub> |  | 0.8<br><sub>-,-,1,-,1</sub> |  | 0.1<br><sub>-,-,1,-,0</sub> |  | 0.2 | 0.1 | 0.4 | 4.2 |

</details>


### GSW @ NOP
Out: Jaron Pierre Jr. (NOP), Jimmy Butler III (GSW), Moses Moody (GSW), Gary Payton II (GSW), Kristaps Porzingis (GSW)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.0–113.4 | GSW 55% | 1.83 / 2.20 | NOP +1.5 | 228.5 | NOP +3.5 covers 55%; o232.5 41% |
| Expected (weighted by chance each plays) | 115.5–113.4 | GSW 56% | 1.77 / 2.29 | NOP +2.5 | 228.5 | NOP +3.5 covers 53%; o232.5 42% |
| if Stephen Curry plays | 116.2–113.2 | GSW 58% | 1.72 / 2.40 | NOP +3.5 | 229.5 | NOP +3.5 covers 51%; o232.5 43% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennedict Mathurin (NOP) | Questionable | 55% | 8.9 | 4.1 | 1.5 | 0.7 | 0.2 | 0.3 | 0.1 | 0.6 | 6.3 | small |
| Stephen Curry (GSW) | Questionable | 55% | 23.8 | 20.4 | 2.9 | 3.5 | 3.3 | 0.8 | 0.4 | 2.1 | 26.8 | full tables below |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 34.5<br><sub>38,32,35,34,36</sub> | 19.1<br><sub>18,13,16,24,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 5.0<br><sub>7,2,4,2,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 4.1<br><sub>2,6,4,2,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>4,3,3,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.4 | 1.9 | 28.1 |
| Yaxel Lendeborg | 99% | 33.7<br><sub>34,31,30,38,34</sub> | 21.1<br><sub>12,15,18,26,22</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>8,8,7,8,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>3,2,2,6,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,0,1,3,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.9 | 3.2 | 32.7 |
| Draymond Green | 98% | 26.3<br><sub>27,26,27,26,24</sub> | 6.4<br><sub>9,6,3,6,7</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 5.0<br><sub>6,4,5,5,0</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.5<br><sub>3,11,2,2,1</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.8<br><sub>3,2,0,2,1</sub> |  | 1.0 | 0.8 | 2.2 | 16.9 |
| De'Anthony Melton | 99% | 26.2<br><sub>27,27,27,30,24</sub> | 12.9<br><sub>2,24,17,3,13</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 3.8<br><sub>3,4,7,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>7,7,3,9,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>0,8,5,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.6 | 0.6 | 2.0 | 20.4 |
| Gui Santos | 98% | 19.4<br><sub>23,24,8,17,25</sub> | 8.6<br><sub>13,22,5,4,9</sub> |  | 3.9<br><sub>5,3,2,0,5</sub> |  | 2.1<br><sub>3,1,0,2,3</sub> |  | 0.8<br><sub>3,2,1,0,1</sub> |  | 0.8 | 0.4 | 1.2 | 14.6 |
| Charles Bassey | 98% | 19.1<br><sub>26,22,23,23,22</sub> | 10.2<br><sub>13,10,12,17,7</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 7.6<br><sub>9,7,5,12,6</sub> | 8.5<br><sub>o 41% · u 59%</sub> | 0.9<br><sub>3,1,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.3 | 18.7 |
| Brandon Williams | 91% | 17.8<br><sub>-,13,13,14,18</sub> | 11.9<br><sub>-,14,6,9,15</sub> |  | 2.3<br><sub>-,2,2,3,4</sub> |  | 3.0<br><sub>-,3,2,5,2</sub> |  | 0.7<br><sub>-,0,1,1,1</sub> |  | 0.7 | 0.4 | 1.6 | 17.2 |
| Al Horford | 99% | 17.0<br><sub>18,13,20,16,16</sub> | 6.0<br><sub>7,2,6,2,5</sub> |  | 4.0<br><sub>3,2,9,7,5</sub> |  | 1.8<br><sub>2,2,4,1,3</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 0.4 | 1.0 | 0.6 | 11.8 |
| Will Richard | 99% | 16.6<br><sub>17,17,22,9,12</sub> | 5.5<br><sub>3,3,2,3,0</sub> |  | 2.0<br><sub>2,2,2,2,4</sub> |  | 1.1<br><sub>2,1,2,1,2</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.1 | 0.7 | 8.7 |
| Georges Niang | 99% | 16.2<br><sub>8,19,14,20,14</sub> | 7.2<br><sub>0,11,0,9,5</sub> |  | 2.3<br><sub>1,3,0,4,0</sub> |  | 1.0<br><sub>0,2,0,2,0</sub> |  | 1.1<br><sub>0,3,0,3,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.6 |
| LJ Cryer | 52% | 10.9<br><sub>11,-,2,-,-</sub> | 5.5<br><sub>3,-,2,-,-</sub> |  | 0.8<br><sub>0,-,0,-,-</sub> |  | 1.2<br><sub>2,-,0,-,-</sub> |  | 0.8<br><sub>1,-,0,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 7.5 |
| Graham Ike | 72% | 8.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.5 | 7.1 |
| Malevy Leons | 52% | 6.6<br><sub>-,-,2,-,-</sub> | 1.9<br><sub>-,-,0,-,-</sub> |  | 1.3<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 3.7 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 30.9<br><sub>35,34,35,-,35</sub> | 16.4<br><sub>9,25,30,-,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>9,2,5,-,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,0,3,-,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,4,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.4 | 1.6 | 24.2 |
| Zion Williamson | 88% | 30.4<br><sub>40,31,-,38,35</sub> | 20.3<br><sub>25,25,-,34,18</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,7,-,12,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>0,5,-,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.3<br><sub>0,0,-,2,0</sub> |  | 1.2 | 0.7 | 2.4 | 29.4 |
| Jeremiah Fears | 99% | 29.9<br><sub>40,28,37,37,34</sub> | 15.0<br><sub>7,11,11,21,20</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.3<br><sub>7,1,2,3,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.4<br><sub>11,4,5,6,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 2.8 | 24.8 |
| Saddiq Bey | 99% | 27.9<br><sub>40,25,31,29,32</sub> | 13.9<br><sub>21,8,6,12,20</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,6,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>3,3,5,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.9 | 20.6 |
| Jalen Green | 99% | 22.9<br><sub>19,24,30,-,-</sub> | 11.4<br><sub>5,15,13,-,-</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,4,5,-,-</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>0,2,5,-,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,2,0,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 1.8 | 17.1 |
| Herbert Jones | 99% | 21.9<br><sub>21,34,32,-,-</sub> | 6.6<br><sub>7,7,2,-,-</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,6,5,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>4,3,2,-,-</sub> |  | 0.8<br><sub>1,1,0,-,-</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.3 | 1.2 | 11.2 |
| Derik Queen | 99% | 18.7<br><sub>21,16,31,19,20</sub> | 10.3<br><sub>11,11,22,7,12</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>9,8,12,4,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,2,1,3,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.8 | 2.0 | 18.5 |
| Jordan Poole | 96% | 18.4<br><sub>27,23,24,19,19</sub> | 9.6<br><sub>28,16,23,10,6</sub> |  | 1.7<br><sub>0,5,1,2,0</sub> |  | 2.4<br><sub>3,2,0,3,2</sub> |  | 1.4<br><sub>6,3,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 13.7 |
| Yves Missi | 98% | 15.7<br><sub>22,31,12,-,17</sub> | 4.9<br><sub>4,2,2,-,2</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>8,12,5,-,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,4,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.9 | 0.7 | 11.3 |
| Trendon Watford | 91% | 12.5<br><sub>-,18,24,22,18</sub> | 4.7<br><sub>-,0,10,7,2</sub> |  | 2.6<br><sub>-,6,3,6,4</sub> |  | 1.2<br><sub>-,3,1,2,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.3 | 0.9 | 8.5 |
| Bryce McGowens | 80% | 11.4<br><sub>6,-,11,34,31</sub> | 4.8<br><sub>2,-,3,18,22</sub> |  | 1.4<br><sub>1,-,3,2,6</sub> |  | 0.8<br><sub>1,-,1,2,3</sub> |  | 0.4<br><sub>0,-,0,4,3</sub> |  | 0.4 | 0.1 | 0.4 | 7.0 |
| DeAndre Jordan | 38% | 7.8<br><sub>-,-,-,26,-</sub> | 2.1<br><sub>-,-,-,3,-</sub> |  | 3.1<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.8 |
| Karlo Matkovic | 62% | 7.7<br><sub>13,-,4,10,-</sub> | 2.9<br><sub>5,-,0,1,-</sub> |  | 1.8<br><sub>4,-,0,3,-</sub> |  | 0.4<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>1,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.2 |

</details>

<details><summary>if Stephen Curry plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 98% | 32.5<br><sub>38,32,35,34,36</sub> | 16.7<br><sub>18,13,16,24,21</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>7,2,4,2,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>2,6,4,2,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>4,3,3,5,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.4 | 1.6 | 25.1 |
| Yaxel Lendeborg (GSW) | 99% | 32.2<br><sub>34,31,30,38,34</sub> | 18.9<br><sub>12,15,18,26,22</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>8,8,7,8,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,2,2,6,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,0,1,3,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.9 | 2.9 | 29.8 |
| Draymond Green (GSW) | 98% | 24.4<br><sub>27,26,27,26,24</sub> | 5.4<br><sub>9,6,3,6,7</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>6,4,5,5,0</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>3,11,2,2,1</sub> | 6.5<br><sub>o 40% · u 60%</sub> | 0.7<br><sub>3,2,0,2,1</sub> |  | 0.9 | 0.7 | 1.9 | 15.1 |
| Stephen Curry (GSW) | 100% | 23.8<br><sub>-,-,-,-,-</sub> | 20.4<br><sub>-,-,-,-,-</sub> | 21.5 · – | 2.9<br><sub>-,-,-,-,-</sub> | 2.5 | 3.5<br><sub>-,-,-,-,-</sub> | 4.5 | 3.3<br><sub>-,-,-,-,-</sub> | 3.5 | 0.8 | 0.4 | 2.1 | 26.8 |
| De'Anthony Melton (GSW) | 99% | 23.0<br><sub>27,27,27,30,24</sub> | 10.8<br><sub>2,24,17,3,13</sub> | 8.5 · –<br><sub>o 55% · u 45%</sub> | 3.3<br><sub>3,4,7,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>7,7,3,9,3</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.7<br><sub>0,8,5,1,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.4 | 0.6 | 1.6 | 17.0 |
| Gui Santos (GSW) | 98% | 17.1<br><sub>23,24,8,17,25</sub> | 7.1<br><sub>13,22,5,4,9</sub> |  | 3.4<br><sub>5,3,2,0,5</sub> |  | 1.7<br><sub>3,1,0,2,3</sub> |  | 0.7<br><sub>3,2,1,0,1</sub> |  | 0.7 | 0.3 | 1.1 | 12.3 |
| Charles Bassey (GSW) | 98% | 15.2<br><sub>26,22,23,23,22</sub> | 8.0<br><sub>13,10,12,17,7</sub> | 10.5 · –<br><sub>o 46% · u 54%</sub> | 6.0<br><sub>9,7,5,12,6</sub> | 8.5<br><sub>o 41% · u 59%</sub> | 0.7<br><sub>3,1,2,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 1.0 | 14.7 |
| Brandon Williams (GSW) | 91% | 15.0<br><sub>-,13,13,14,18</sub> | 9.5<br><sub>-,14,6,9,15</sub> |  | 2.0<br><sub>-,2,2,3,4</sub> |  | 2.3<br><sub>-,3,2,5,2</sub> |  | 0.5<br><sub>-,0,1,1,1</sub> |  | 0.6 | 0.3 | 1.3 | 13.8 |
| Al Horford (GSW) | 99% | 14.3<br><sub>18,13,20,16,16</sub> | 4.9<br><sub>7,2,6,2,5</sub> |  | 3.4<br><sub>3,2,9,7,5</sub> |  | 1.4<br><sub>2,2,4,1,3</sub> |  | 0.7<br><sub>1,0,2,0,1</sub> |  | 0.4 | 0.8 | 0.4 | 9.7 |
| Georges Niang (GSW) | 99% | 13.9<br><sub>8,19,14,20,14</sub> | 6.2<br><sub>0,11,0,9,5</sub> |  | 2.0<br><sub>1,3,0,4,0</sub> |  | 0.9<br><sub>0,2,0,2,0</sub> |  | 0.9<br><sub>0,3,0,3,1</sub> |  | 0.3 | 0.1 | 0.6 | 9.1 |
| Will Richard (GSW) | 99% | 13.6<br><sub>17,17,22,9,12</sub> | 4.5<br><sub>3,3,2,3,0</sub> |  | 1.7<br><sub>2,2,2,2,4</sub> |  | 0.8<br><sub>2,1,2,1,2</sub> |  | 0.5<br><sub>1,1,0,1,0</sub> |  | 0.8 | 0.1 | 0.5 | 7.0 |
| LJ Cryer (GSW) | 52% | 7.1<br><sub>11,-,2,-,-</sub> | 3.5<br><sub>3,-,2,-,-</sub> |  | 0.5<br><sub>0,-,0,-,-</sub> |  | 0.8<br><sub>2,-,0,-,-</sub> |  | 0.5<br><sub>1,-,0,-,-</sub> |  | 0.2 | 0.0 | 0.3 | 4.8 |
| Graham Ike (GSW) | 72% | 6.5<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 5.3 |
| Malevy Leons (GSW) | 52% | 5.5<br><sub>-,-,2,-,-</sub> | 1.8<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.2 |
| Trey Murphy III (NOP) | 98% | 30.9<br><sub>35,34,35,-,35</sub> | 16.3<br><sub>9,25,30,-,21</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 4.8<br><sub>9,2,5,-,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,0,3,-,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,4,-,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.4 | 1.6 | 24.1 |
| Zion Williamson (NOP) | 88% | 30.3<br><sub>40,31,-,38,35</sub> | 20.2<br><sub>25,25,-,34,18</sub> | 21.5 · –<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>4,7,-,12,5</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>0,5,-,5,5</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.2<br><sub>0,0,-,2,0</sub> |  | 1.2 | 0.7 | 2.4 | 29.2 |
| Jeremiah Fears (NOP) | 99% | 30.0<br><sub>40,28,37,37,34</sub> | 15.1<br><sub>7,11,11,21,20</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>7,1,2,3,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>11,4,5,6,10</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,1,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 2.8 | 24.9 |
| Saddiq Bey (NOP) | 99% | 27.9<br><sub>40,25,31,29,32</sub> | 13.9<br><sub>21,8,6,12,20</sub> | 12.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>4,6,7,3,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>3,3,5,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 0.9 | 20.6 |
| Jalen Green (NOP) | 99% | 22.9<br><sub>19,24,30,-,-</sub> | 11.4<br><sub>5,15,13,-,-</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,4,5,-,-</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.6<br><sub>0,2,5,-,-</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>1,2,0,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.2 | 1.8 | 17.2 |
| Herbert Jones (NOP) | 99% | 22.0<br><sub>21,34,32,-,-</sub> | 6.5<br><sub>7,7,2,-,-</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 2.7<br><sub>3,6,5,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>4,3,2,-,-</sub> |  | 0.8<br><sub>1,1,0,-,-</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.3 | 1.2 | 11.2 |
| Derik Queen (NOP) | 99% | 18.7<br><sub>21,16,31,19,20</sub> | 10.3<br><sub>11,11,22,7,12</sub> | 9.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>9,8,12,4,10</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>2,2,1,3,1</sub> |  | 0.4<br><sub>0,0,2,1,0</sub> |  | 0.8 | 0.8 | 2.0 | 18.6 |
| Jordan Poole (NOP) | 96% | 18.3<br><sub>27,23,24,19,19</sub> | 9.6<br><sub>28,16,23,10,6</sub> |  | 1.7<br><sub>0,5,1,2,0</sub> |  | 2.4<br><sub>3,2,0,3,2</sub> |  | 1.4<br><sub>6,3,3,2,1</sub> |  | 0.7 | 0.2 | 1.4 | 13.6 |
| Yves Missi (NOP) | 98% | 15.8<br><sub>22,31,12,-,17</sub> | 4.9<br><sub>4,2,2,-,2</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>8,12,5,-,9</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>0,4,0,-,1</sub> |  | 0.0<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.9 | 0.7 | 11.4 |
| Trendon Watford (NOP) | 91% | 12.5<br><sub>-,18,24,22,18</sub> | 4.7<br><sub>-,0,10,7,2</sub> |  | 2.6<br><sub>-,6,3,6,4</sub> |  | 1.2<br><sub>-,3,1,2,1</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.3 | 0.9 | 8.4 |
| Bryce McGowens (NOP) | 80% | 11.3<br><sub>6,-,11,34,31</sub> | 4.8<br><sub>2,-,3,18,22</sub> |  | 1.4<br><sub>1,-,3,2,6</sub> |  | 0.8<br><sub>1,-,1,2,3</sub> |  | 0.4<br><sub>0,-,0,4,3</sub> |  | 0.4 | 0.1 | 0.4 | 6.9 |
| DeAndre Jordan (NOP) | 38% | 7.9<br><sub>-,-,-,26,-</sub> | 2.1<br><sub>-,-,-,3,-</sub> |  | 3.1<br><sub>-,-,-,11,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.8 |
| Karlo Matkovic (NOP) | 62% | 7.8<br><sub>13,-,4,10,-</sub> | 3.0<br><sub>5,-,0,1,-</sub> |  | 1.9<br><sub>4,-,0,3,-</sub> |  | 0.4<br><sub>1,-,0,0,-</sub> |  | 0.2<br><sub>1,-,0,0,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.2 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-07/`._
