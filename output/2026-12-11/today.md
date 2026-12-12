# NBA model · Fri 11 Dec 2026 (US date)

Updated **Sat 12 Dec, 12:12 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-11/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum PRA over 59.5 (60+) | SAS @ BOS | draftkings | 19.20 | 17.15 | 10.93 | 9.2% | 4.9% | 5.8% | +11.9% | +75.7% | 0.2% |
| Jayson Tatum PRA over 54.5 (55+) | SAS @ BOS | draftkings | 10.00 | 9.27 | 6.34 | 15.8% | 9.3% | 10.8% | +7.9% | +57.7% | 0.2% |
| Julian Champagnie REB over 7.5 (8+) | SAS @ BOS | draftkings | 7.40 | 7.03 | 5.06 | 19.8% | 12.6% | 14.2% | +5.3% | +46.2% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| SAS @ BOS | Sat 12 Dec 12:00 | 110.2–110.6 | SAS 49% | 2.05 / 1.95 | BOS +0.5 | 220.5 | BOS +2.5 covers 57%; o214.5 63% |

### SAS @ BOS
Out: Tobias Harris (SAS), Keldon Johnson (SAS), Luke Kornet (SAS)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Neemias Queta PTS over 8.5 (9+) | SAS @ BOS | pointsbetau | 1.87 | 1.85 | 1.60 | 62.5% | 51.6% | 54.0% | +1.0% | +16.8% | 0.3% |
| Julian Champagnie PTS over 9.5 (10+) | SAS @ BOS | tab | 1.95 | 1.93 | 1.77 | 56.4% | 50.3% | 51.7% | +0.9% | +10.1% | 0.2% |
| De'Aaron Fox PTS under 12.5 | SAS @ BOS | pointsbetau | 2.05 | 2.04 | 2.03 | 49.3% | 49.1% | 49.1% | +0.7% | +1.1% | 0.2% |
| Victor Wembanyama PTS under 30.5 | SAS @ BOS | draftkings | 1.91 | 1.91 | 1.64 | 60.8% | 50.0% | 52.4% | +0.1% | +16.1% | 0.0% |

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama | 99% | 35.5<br><sub>31,-,35,36,35</sub> | 28.8<br><sub>40,-,34,40,35</sub> | 30.5 · 30.5<br><sub>o 48% · u 52%</sub> | 12.7<br><sub>10,-,11,6,14</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>3,-,5,2,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.3<br><sub>1,-,3,3,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 3.0 | 2.8 | 44.8 |
| Stephon Castle | 99% | 34.6<br><sub>31,36,-,34,32</sub> | 17.8<br><sub>17,27,-,14,20</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>4,11,-,9,4</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 6.5<br><sub>9,8,-,4,4</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,5,-,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0 | 0.4 | 2.8 | 30.2 |
| Devin Vassell | 99% | 34.2<br><sub>23,36,32,32,35</sub> | 12.5<br><sub>8,17,17,7,16</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 4.3<br><sub>2,4,3,2,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>3,9,3,2,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>2,5,2,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.2 | 0.6 | 0.9 | 19.6 |
| De'Aaron Fox | 99% | 32.9<br><sub>26,34,33,34,32</sub> | 13.3<br><sub>2,17,19,19,13</sub> | 12.5 · 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>0,4,3,10,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>3,5,5,13,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.1 | 0.3 | 2.3 | 22.9 |
| Julian Champagnie | 99% | 30.7<br><sub>30,35,28,21,32</sub> | 10.9<br><sub>14,27,0,6,6</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>10,5,5,2,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,4,2,2,2</sub> |  | 2.1<br><sub>2,7,0,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.5 | 0.8 | 17.9 |
| Dylan Harper | 99% | 29.2<br><sub>27,-,30,36,8</sub> | 15.1<br><sub>21,-,31,31,5</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,-,4,3,1</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 3.4<br><sub>6,-,4,4,0</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>3,-,0,2,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.3 | 1.7 | 23.2 |
| Carter Bryant | 98% | 16.2<br><sub>25,23,26,14,17</sub> | 5.0<br><sub>9,12,5,0,0</sub> |  | 3.0<br><sub>8,5,7,0,2</sub> |  | 0.8<br><sub>3,1,2,0,1</sub> |  | 0.7<br><sub>3,3,1,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 8.8 |
| Harrison Barnes | 83% | 13.6<br><sub>5,12,13,-,11</sub> | 4.3<br><sub>6,4,4,-,0</sub> |  | 1.8<br><sub>0,3,0,-,2</sub> |  | 0.8<br><sub>1,1,1,-,3</sub> |  | 0.5<br><sub>2,1,0,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 6.9 |
| Jordan McLaughlin | 71% | 11.0<br><sub>5,8,12,-,11</sub> | 3.1<br><sub>0,0,4,-,8</sub> |  | 1.5<br><sub>1,1,0,-,1</sub> |  | 1.2<br><sub>2,0,1,-,0</sub> |  | 0.3<br><sub>0,0,0,-,2</sub> |  | 0.6 | 0.1 | 0.4 | 5.7 |
| Tarris Reed Jr. | 52% | 9.4<br><sub>6,9,-,-,11</sub> | 2.3<br><sub>0,0,-,-,0</sub> |  | 2.9<br><sub>1,3,-,-,6</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.2 | 0.3 | 0.5 | 5.7 |
| Ja'Kobi Gillespie | 58% | 7.1<br><sub>-,3,-,-,-</sub> | 2.3<br><sub>-,0,-,-,-</sub> |  | 0.9<br><sub>-,0,-,-,-</sub> |  | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.8 |
| Maliq Brown | 58% | 6.6<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 1.6 |
| David Jones Garcia | 58% | 6.1<br><sub>-,-,-,-,1</sub> | 2.2<br><sub>-,-,-,-,0</sub> |  | 1.1<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,0</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 36.2<br><sub>31,33,38,37,37</sub> | 27.3<br><sub>23,22,17,27,33</sub> | 25.5 · 25.5<br><sub>o 50% · u 50%</sub> | 8.4<br><sub>7,7,11,6,10</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>7,10,7,6,3</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>1,2,0,4,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.5 | 3.0 | 42.2 |
| Paul George | 88% | 31.7<br><sub>26,-,33,34,34</sub> | 16.9<br><sub>12,-,21,16,9</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,-,1,10,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 3.5<br><sub>4,-,5,3,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,-,3,0,1</sub> | 2.5<br><sub>o 46% · u 53%</sub> | 1.4 | 0.4 | 2.1 | 25.6 |
| Derrick White | 96% | 30.6<br><sub>27,28,28,34,32</sub> | 12.8<br><sub>14,12,18,12,16</sub> | 12.5 · 12.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>5,2,2,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>5,8,4,8,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9<br><sub>2,2,4,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.2 | 21.2 |
| Payton Pritchard | 99% | 29.1<br><sub>27,27,26,33,33</sub> | 13.5<br><sub>9,17,16,23,20</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>2,1,3,1,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 4.2<br><sub>9,2,5,5,5</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>3,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.6 | 0.1 | 1.1 | 21.0 |
| Neemias Queta | 99% | 24.0<br><sub>21,21,24,19,27</sub> | 10.9<br><sub>12,12,12,10,8</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>6,5,5,6,6</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,2,0,2,3</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.2<br><sub>0,0,0,1,1</sub> |  | 0.6 | 1.0 | 1.4 | 20.6 |
| Mitchell Robinson | 99% | 17.3<br><sub>-,20,18,22,21</sub> | 5.1<br><sub>-,5,2,4,7</sub> | 4.5 · 4.5<br><sub>o 51% · u 49%</sub> | 6.4<br><sub>-,8,5,5,15</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>-,0,1,0,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.8 | 0.7 | 12.1 |
| Sam Hauser | 99% | 16.7<br><sub>27,14,19,15,13</sub> | 5.9<br><sub>8,6,9,2,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>5,3,1,2,2</sub> |  | 0.8<br><sub>1,2,1,0,1</sub> |  | 1.0<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.4 | 0.1 | 0.2 | 9.2 |
| Baylor Scheierman | 99% | 16.4<br><sub>18,21,16,16,19</sub> | 5.2<br><sub>10,19,2,4,2</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>2,6,3,5,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>1,3,0,3,2</sub> |  | 0.7<br><sub>2,3,0,0,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.6 | 0.1 | 0.6 | 9.6 |
| Jordan Walsh | 86% | 12.2<br><sub>-,17,18,19,13</sub> | 4.0<br><sub>-,17,2,17,2</sub> |  | 2.4<br><sub>-,3,5,5,0</sub> |  | 0.5<br><sub>-,0,0,0,0</sub> |  | 0.4<br><sub>-,2,0,3,0</sub> |  | 0.4 | 0.2 | 0.3 | 6.8 |
| Hugo Gonzalez | 99% | 11.1<br><sub>17,30,10,7,12</sub> | 3.3<br><sub>0,6,3,0,11</sub> |  | 2.2<br><sub>0,7,1,0,1</sub> |  | 0.5<br><sub>1,4,2,0,0</sub> |  | 0.3<br><sub>0,1,1,0,2</sub> |  | 0.4 | 0.2 | 0.4 | 6.0 |
| Devin Carter | 66% | 7.9<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.9 |
| Luka Garza | 76% | 7.7<br><sub>15,7,6,4,-</sub> | 3.6<br><sub>6,2,0,2,-</sub> |  | 1.6<br><sub>0,1,0,0,-</sub> |  | 0.5<br><sub>0,0,0,0,-</sub> |  | 0.3<br><sub>2,0,0,0,-</sub> |  | 0.2 | 0.2 | 0.3 | 5.8 |
| Mike Conley | 52% | 7.1<br><sub>7,11,5,-,-</sub> | 2.5<br><sub>6,5,3,-,-</sub> |  | 0.8<br><sub>1,0,1,-,-</sub> |  | 1.1<br><sub>0,5,1,-,-</sub> |  | 0.2<br><sub>2,1,1,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Dillon Mitchell | 35% | 6.6<br><sub>-,-,-,-,-</sub> | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Chris Cenac Jr. | 43% | 6.4<br><sub>12,-,-,-,-</sub> | 2.4<br><sub>0,-,-,-,-</sub> |  | 1.8<br><sub>5,-,-,-,-</sub> |  | 0.3<br><sub>2,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.6 |
| Ron Harper Jr. | 58% | 6.3<br><sub>12,11,-,1,-</sub> | 2.4<br><sub>5,2,-,0,-</sub> |  | 0.8<br><sub>1,0,-,0,-</sub> |  | 0.4<br><sub>0,0,-,0,-</sub> |  | 0.2<br><sub>0,0,-,0,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.6 |
| Amari Williams | 23% | 4.9<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.3 | 0.3 | 3.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-11/`._
