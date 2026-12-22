# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 12:09 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS over 14.5 (15+) | MEM @ NOP | draftkings | 2.97 | 2.19 | 2.64 | 37.9% | 48.0% | 45.7% | +35.7% | +12.6% | 2.0% |
| Carter Bryant PTS over 8.5 (9+) | MIL @ SAS | pointsbetau | 2.05 | 1.93 | 1.59 | 63.1% | 48.7% | 51.9% | +6.5% | +29.3% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PA over 19.5 (20+) | DEN @ LAC | draftkings | 14.20 | 10.16 | 4.76 | 21.0% | 6.6% | 9.8% | +39.7% | +198.2% | 0.8% |
| Baba Miller PTS over 19.5 (20+) | DEN @ LAC | draftkings | 27.00 | 21.14 | 11.02 | 9.1% | 3.5% | 4.7% | +27.7% | +144.9% | 0.3% |
| Harrison Barnes REB over 5.5 (6+) | MIL @ SAS | draftkings | 17.00 | 14.25 | 8.17 | 12.2% | 5.5% | 7.0% | +19.3% | +108.0% | 0.3% |
| Harrison Barnes PRA over 19.5 (20+) | MIL @ SAS | draftkings | 10.00 | 8.65 | 5.23 | 19.1% | 9.3% | 11.6% | +15.6% | +91.4% | 0.4% |
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 8.80 | 7.65 | 4.66 | 21.5% | 10.6% | 13.1% | +15.0% | +89.0% | 0.5% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 20.60 | 18.25 | 11.47 | 8.7% | 4.5% | 5.5% | +12.9% | +79.5% | 0.2% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 15.40 | 13.64 | 8.59 | 11.7% | 6.1% | 7.3% | +12.9% | +79.3% | 0.2% |
| Harrison Barnes PA over 14.5 (15+) | MIL @ SAS | draftkings | 6.64 | 6.05 | 4.01 | 24.9% | 14.1% | 16.5% | +9.8% | +65.5% | 0.4% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 9.20 | 8.39 | 5.57 | 18.0% | 10.2% | 11.9% | +9.7% | +65.2% | 0.3% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 6.05 | 5.56 | 3.74 | 26.7% | 15.4% | 18.0% | +8.8% | +61.6% | 0.4% |
| Stephon Castle AST over 13.5 (14+) | MIL @ SAS | draftkings | 17.00 | 15.65 | 10.59 | 9.4% | 5.5% | 6.4% | +8.6% | +60.6% | 0.1% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 14.80 | 13.72 | 9.41 | 10.6% | 6.3% | 7.3% | +7.9% | +57.3% | 0.1% |
| Luka Doncic PTS over 59.5 (60+) | IND @ LAL | draftkings | 28.00 | 26.11 | 18.13 | 5.5% | 3.3% | 3.8% | +7.2% | +54.4% | 0.1% |
| Luka Doncic PTS over 54.5 (55+) | IND @ LAL | draftkings | 16.80 | 15.67 | 10.92 | 9.2% | 5.6% | 6.4% | +7.1% | +53.9% | 0.1% |
| MIL to win | MIL @ SAS | betfair_ex_au | 5.46 | 5.12 | 4.03 | 24.8% | 19.6% | 19.6% | +6.8% | +35.5% | 0.4% |
| LAC to win | DEN @ LAC | unibet | 5.10 | 4.78 | 3.67 | 27.2% | 20.9% | 20.9% | +6.8% | +38.8% | 0.4% |
| Zach Edey REB over 11.5 (12+) | MEM @ NOP | draftkings | 10.20 | 9.55 | 6.69 | 14.9% | 9.2% | 10.5% | +6.8% | +52.4% | 0.2% |
| Dejounte Murray 3PM over 2.5 (3+) | PHX @ MIN | draftkings | 8.40 | 7.92 | 5.63 | 17.8% | 11.1% | 12.6% | +6.1% | +49.2% | 0.2% |
| Zion Williamson PA over 39.5 (40+) | MEM @ NOP | draftkings | 17.60 | 16.67 | 11.99 | 8.3% | 5.3% | 6.0% | +5.5% | +46.9% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Harrison Barnes PRA over 14.5 (15+) | MIL @ SAS | draftkings | 3.91 | 3.47 | 2.19 | 45.8% | 23.9% | 28.8% | +12.8% | +78.9% | 1.1% |
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.78 | 2.53 | 1.67 | 60.0% | 33.6% | 39.6% | +10.1% | +66.9% | 1.4% |
| Baba Miller PRA over 19.5 (20+) | DEN @ LAC | draftkings | 3.74 | 3.42 | 2.28 | 43.9% | 25.0% | 29.3% | +9.4% | +64.1% | 0.9% |
| Harrison Barnes PTS over 6.5 (7+) | MIL @ SAS | pointsbetau | 2.05 | 1.87 | 1.40 | 71.3% | 48.1% | 53.3% | +9.3% | +46.2% | 2.0% |
| Luke Kornet PRA under 16.5 | MIL @ SAS | draftkings | 1.97 | 1.84 | 1.28 | 77.8% | 47.4% | 54.3% | +7.0% | +53.4% | 1.8% |
| Harrison Barnes PR over 9.5 (10+) | MIL @ SAS | draftkings | 2.19 | 2.06 | 1.45 | 69.1% | 42.7% | 48.6% | +6.6% | +51.4% | 1.4% |
| Luke Kornet PR under 14.5 | MIL @ SAS | draftkings | 1.93 | 1.82 | 1.30 | 77.1% | 48.3% | 54.8% | +6.0% | +49.1% | 1.6% |
| Harrison Barnes PA over 9.5 (10+) | MIL @ SAS | draftkings | 2.51 | 2.37 | 1.69 | 59.2% | 37.2% | 42.2% | +5.9% | +48.6% | 1.0% |
| Baba Miller PA over 9.5 (10+) | DEN @ LAC | draftkings | 1.83 | 1.74 | 1.26 | 79.4% | 51.0% | 57.4% | +5.2% | +45.6% | 1.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHX @ MIN | Tue 22 Dec 12:00 | 109.6–117.0 | PHX 30% | 3.31 / 1.43 | MIN -7.5 | 226.5 | MIN -8.5 covers 47%; o219.5 65% |
| MEM @ NOP | Tue 22 Dec 12:00 | 118.2–114.1 | MEM 62% | 1.62 / 2.61 | NOP +4.5 | 232.5 | NOP +3.5 covers 47%; o230.5 54% |
| MIL @ SAS | Tue 22 Dec 12:00 | 105.0–114.5 | MIL 25% | 4.03 / 1.33 | SAS -9.5 | 219.5 | SAS -12.5 covers 42%; o223.5 41% |
| IND @ LAL | Tue 22 Dec 14:00 | 108.2–120.0 | IND 20% | 5.02 / 1.25 | LAL -11.5 | 227.5 | LAL -9.5 covers 57%; o232.5 40% |
| DEN @ LAC | Tue 22 Dec 14:30 | 118.7–110.1 | DEN 73% | 1.37 / 3.67 | LAC +8.5 | 228.5 | LAC +11.5 covers 58%; o229.5 48% |

### PHX @ MIN
Out: Joan Beringer (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Dillon Brooks (PHX), Collin Gillespie (PHX), Drew Timme (PHX), Mark Williams (PHX)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Terrence Shannon Jr. PTS over 11.5 (12+) | PHX @ MIN | pointsbetau | 2.00 | 1.95 | 1.68 | 59.6% | 48.9% | 51.3% | +2.7% | +19.1% | 0.7% |
| Jordan Goodwin PTS over 7.5 (8+) | PHX @ MIN | unibet | 1.95 | 1.93 | 1.77 | 56.6% | 50.5% | 51.9% | +1.3% | +10.5% | 0.3% |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.5<br><sub>36,33,36,36,39</sub> | 29.4<br><sub>22,33,40,34,35</sub> | 28.5 · 28.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.3 | 3.1 | 38.7 |
| Miles Bridges | 99% | 32.7<br><sub>29,33,25,34,38</sub> | 16.4<br><sub>26,19,12,26,19</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.5 | 1.6 | 25.7 |
| Dejounte Murray | 99% | 30.2<br><sub>20,18,25,27,32</sub> | 15.2<br><sub>8,11,7,9,15</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 2.7 | 24.6 |
| Oso Ighodaro | 99% | 26.0<br><sub>14,21,25,16,25</sub> | 6.9<br><sub>2,4,4,2,6</sub> |  | 5.7<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.5 | 15.4 |
| Jordan Goodwin | 99% | 25.3<br><sub>22,17,30,24,20</sub> | 8.9<br><sub>10,0,6,6,12</sub> | 8.5 · 7.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>2,3,8,3,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,3,7,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>2,0,2,0,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.3 | 1.0 | 16.5 |
| Khaman Maluach | 99% | 24.5<br><sub>19,24,21,31,22</sub> | 9.1<br><sub>0,12,15,14,4</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>5,10,7,12,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 13% · u 87%</sub> | 0.5 | 1.2 | 1.5 | 17.6 |
| Ryan Dunn | 99% | 22.1<br><sub>19,24,16,24,20</sub> | 5.6<br><sub>0,4,2,5,2</sub> | 5.5 · –<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>2,3,4,7,6</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>2,0,2,1,2</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.9 | 0.5 | 0.7 | 11.7 |
| Luke Kennard | 99% | 20.0<br><sub>-,-,-,-,14</sub> | 7.2<br><sub>-,-,-,-,2</sub> |  | 2.3<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 11.1 |
| Jamaree Bouyea | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.7<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.6<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.4 | 1.0 | 11.5 |
| Rasheer Fleming | 86% | 14.7<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 8.0 |
| Pat Spencer | 52% | 8.6<br><sub>3,-,2,-,-</sub> | 3.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.3<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.4 |
| Duop Reath | 52% | 8.0<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.1 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.4<br><sub>35,36,36,42,39</sub> | 19.9<br><sub>21,23,18,28,16</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.2<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.3 | 0.4 | 2.2 | 28.6 |
| Jaden McDaniels | 91% | 35.8<br><sub>39,30,39,39,39</sub> | 17.6<br><sub>7,11,21,15,24</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.9 | 2.2 | 27.9 |
| Jonathan Kuminga | 98% | 34.1<br><sub>28,35,29,34,37</sub> | 16.0<br><sub>9,25,7,18,20</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.6 | 2.1 | 24.4 |
| LaMelo Ball | 99% | 32.2<br><sub>-,-,30,39,32</sub> | 21.9<br><sub>-,-,29,22,28</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.1<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 3.6<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.2 | 3.0 | 34.0 |
| Rudy Gobert | 91% | 32.1<br><sub>36,35,36,18,40</sub> | 11.3<br><sub>11,12,9,5,13</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 10.9<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.3 | 24.5 |
| Terrence Shannon Jr. | 99% | 24.7<br><sub>24,-,-,-,-</sub> | 13.9<br><sub>13,-,-,-,-</sub> | 11.5 · 10.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>0,-,-,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>3,-,-,-,-</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 1.5 | 19.4 |
| Trey Lyles | 99% | 21.1<br><sub>23,29,18,26,17</sub> | 7.1<br><sub>10,2,11,21,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>7,6,4,7,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.6 | 0.4 | 0.7 | 13.1 |
| Jaylen Clark | 86% | 13.7<br><sub>-,-,-,17,11</sub> | 4.6<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 0.4 | 7.3 |
| Zyon Pullin | 91% | 11.8<br><sub>17,25,15,18,3</sub> | 4.6<br><sub>12,25,4,2,0</sub> |  | 1.5<br><sub>3,1,1,2,0</sub> |  | 1.5<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 7.6 |
| Cody Williams | 47% | 6.1<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 1.5 |
| Rocco Zikarsky | 26% | 6.0<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.4 |
| Johni Broome | 67% | 5.9<br><sub>12,13,4,5,3</sub> | 2.0<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |

</details>


### MEM @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), GG Jackson (MEM), Ty Jerome (MEM), Jahmai Mashack (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS over 14.5 (15+) | MEM @ NOP | draftkings | 2.97 | 2.19 | 2.64 | 37.9% | 48.0% | 45.7% | +35.7% | +12.6% | 2.0% |
| Cam Spencer PTS under 16.5 | MEM @ NOP | betright | 1.96 | 1.93 | 1.60 | 62.6% | 48.7% | 51.8% | +1.7% | +22.9% | 0.4% |
| Isaiah Stewart PTS under 9.5 | MEM @ NOP | draftkings | 1.99 | 1.98 | 1.78 | 56.2% | 48.9% | 50.5% | +0.6% | +11.9% | 0.1% |
| Cameron Boozer PTS under 14.5 | MEM @ NOP | tab | 1.90 | 1.90 | 1.61 | 62.1% | 50.0% | 52.7% | +0.2% | +18.0% | 0.1% |
| Saddiq Bey PTS under 11.5 | MEM @ NOP | unibet | 1.91 | 1.91 | 1.84 | 54.2% | 51.9% | 52.4% | +0.1% | +3.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.2–114.1 | MEM 62% | 1.62 / 2.61 | NOP +4.5 | 232.5 | NOP +3.5 covers 47%; o230.5 54% |
| Expected (weighted by chance each plays) | 118.6–114.4 | MEM 62% | 1.62 / 2.62 | NOP +4.5 | 232.5 | NOP +3.5 covers 47%; o230.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.0 | 1.9 | 1.4 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 99% | 29.6<br><sub>30,36,33,24,36</sub> | 19.0<br><sub>25,44,27,11,31</sub> | 19.5 · 18.5<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>11,6,10,5,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>7,6,4,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>6,4,2,1,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 2.4 | 30.1 |
| Cam Spencer | 99% | 29.2<br><sub>29,35,32,27,36</sub> | 15.2<br><sub>25,12,20,25,11</sub> | 16.5 · 15.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,1,4,5,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>8,6,11,3,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>5,3,3,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 2.0 | 25.5 |
| Cameron Boozer | 98% | 24.5<br><sub>-,-,-,-,-</sub> | 13.4<br><sub>-,-,-,-,-</sub> | 11.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.7 | 2.6 | 24.4 |
| Kris Murray | 98% | 23.6<br><sub>28,26,31,23,31</sub> | 5.5<br><sub>8,4,7,0,8</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>9,5,6,2,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.6<br><sub>3,4,2,0,1</sub> |  | 0.5<br><sub>1,0,1,0,2</sub> |  | 1.0 | 0.5 | 0.8 | 11.3 |
| Jaylen Wells | 99% | 23.5<br><sub>20,23,24,24,23</sub> | 9.4<br><sub>8,6,11,0,6</sub> | 9.5 · 8.5<br><sub>o 47% · u 53%</sub> | 3.3<br><sub>4,0,5,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>3,2,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 0.7 | 14.1 |
| Zach Edey | 98% | 21.2<br><sub>23,26,26,19,25</sub> | 9.3<br><sub>19,10,6,9,6</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 7.8<br><sub>8,6,6,6,8</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.1<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.5 | 1.4 | 1.2 | 18.2 |
| Jerami Grant | 99% | 20.6<br><sub>17,25,21,21,20</sub> | 10.6<br><sub>7,18,11,12,9</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>1,3,0,1,2</sub> |  | 1.4<br><sub>2,2,3,2,0</sub> |  | 1.3<br><sub>1,4,1,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.5 | 1.0 | 14.1 |
| Isaiah Stewart | 99% | 18.6<br><sub>19,20,20,21,22</sub> | 9.6<br><sub>10,15,11,3,14</sub> | 9.5 · 9.5<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>4,8,5,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.6<br><sub>1,2,2,0,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.3 | 1.2 | 1.1 | 14.9 |
| Scotty Pippen Jr. | 98% | 16.5<br><sub>14,10,12,18,15</sub> | 8.2<br><sub>6,6,3,12,5</sub> |  | 2.2<br><sub>3,0,4,1,2</sub> |  | 2.8<br><sub>3,1,2,2,0</sub> |  | 0.8<br><sub>0,2,1,1,1</sub> |  | 0.9 | 0.3 | 1.5 | 13.2 |
| Javon Small | 99% | 16.0<br><sub>19,14,17,21,12</sub> | 8.3<br><sub>17,13,11,10,4</sub> |  | 2.4<br><sub>5,1,1,3,2</sub> |  | 3.7<br><sub>9,7,6,5,1</sub> |  | 1.0<br><sub>3,1,3,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 14.4 |
| Taylor Hendricks | 98% | 15.0<br><sub>21,14,12,22,11</sub> | 6.7<br><sub>6,6,2,13,2</sub> |  | 3.1<br><sub>2,2,2,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.6 | 0.4 | 0.7 | 10.5 |
| Olivier-Maxence Prosper | 52% | 8.2<br><sub>4,-,-,5,-</sub> | 4.2<br><sub>3,-,-,6,-</sub> |  | 1.6<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.3 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 96% | 33.8<br><sub>35,34,36,36,40</sub> | 22.2<br><sub>23,24,28,20,17</sub> | 20.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 0.4<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.3 | 31.5 |
| Michael Porter Jr. | 98% | 32.7<br><sub>34,33,31,31,30</sub> | 18.2<br><sub>28,13,15,24,12</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.4<br><sub>7,2,5,6,11</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.5 | 1.7 | 26.7 |
| Jeremiah Fears | 99% | 30.7<br><sub>23,30,29,34,37</sub> | 15.4<br><sub>12,14,12,8,12</sub> | 14.5 · 13.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.6 | 2.4 | 24.2 |
| Jalen Green | 99% | 28.8<br><sub>26,30,29,34,32</sub> | 15.8<br><sub>4,21,18,23,15</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 1.9 | 22.7 |
| Saddiq Bey | 99% | 24.1<br><sub>16,23,24,23,17</sub> | 11.7<br><sub>7,5,15,16,8</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,3,5,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 17.1 |
| Derik Queen | 99% | 21.5<br><sub>28,24,18,16,24</sub> | 10.8<br><sub>14,14,6,4,8</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>10,7,5,5,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 2.0 | 19.6 |
| Herbert Jones | 99% | 19.8<br><sub>24,18,29,22,9</sub> | 5.2<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.3 | 0.8 | 8.7 |
| Yves Missi | 99% | 18.6<br><sub>19,17,20,19,19</sub> | 5.5<br><sub>8,6,4,9,9</sub> | 4.5 · 5.5<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 12.8 |
| Bryce McGowens | 88% | 16.9<br><sub>23,17,7,-,23</sub> | 6.2<br><sub>13,2,0,-,13</sub> |  | 2.0<br><sub>2,1,1,-,3</sub> |  | 1.2<br><sub>3,0,2,-,3</sub> |  | 0.5<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.3 | 0.6 | 9.4 |
| Trendon Watford | 96% | 12.8<br><sub>11,16,15,13,-</sub> | 4.2<br><sub>5,4,6,4,-</sub> |  | 2.6<br><sub>3,4,3,1,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 0.2<br><sub>1,0,2,1,-</sub> |  | 0.4 | 0.4 | 0.8 | 8.0 |
| DeAndre Jordan | 38% | 9.7<br><sub>-,-,-,7,-</sub> | 2.5<br><sub>-,-,-,1,-</sub> |  | 3.6<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.7 |
| Terance Mann | 52% | 9.2<br><sub>-,-,-,6,10</sub> | 2.5<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.4 |

</details>


### MIL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Devin Vassell (SAS), Victor Wembanyama (SAS), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Caris LeVert (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Carter Bryant PTS over 8.5 (9+) | MIL @ SAS | pointsbetau | 2.05 | 1.93 | 1.59 | 63.1% | 48.7% | 51.9% | +6.5% | +29.3% | 1.5% |
| Ousmane Dieng PTS over 7.5 (8+) | MIL @ SAS | draftkings | 1.97 | 1.89 | 1.60 | 62.4% | 50.0% | 52.8% | +4.1% | +23.1% | 1.1% |
| Kel'el Ware PTS under 15.5 | MIL @ SAS | draftkings | 1.98 | 1.93 | 1.80 | 55.6% | 50.7% | 51.8% | +2.6% | +10.1% | 0.7% |
| Nate Ament PTS over 9.5 (10+) | MIL @ SAS | draftkings | 2.17 | 2.13 | 2.75 | 36.4% | 50.0% | 46.9% | +1.8% | -21.1% | 0.4% |
| Nate Ament PTS under 9.5 | MIL @ SAS | pointsbetau | 1.90 | 1.89 | 1.57 | 63.6% | 50.0% | 53.0% | +0.8% | +21.0% | 0.2% |
| Dylan Harper PTS under 23.5 | MIL @ SAS | pointsbetau | 1.95 | 1.95 | 1.75 | 57.1% | 49.6% | 51.3% | +0.2% | +11.5% | 0.0% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 31.7<br><sub>25,25,27,38,33</sub> | 15.9<br><sub>14,21,18,16,4</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>1,6,3,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>4,4,6,4,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.2 | 1.8 | 26.9 |
| Kel'el Ware | 99% | 31.0<br><sub>27,32,28,36,32</sub> | 15.4<br><sub>13,12,7,27,20</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 9.8<br><sub>9,8,9,8,6</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>0,3,3,1,2</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.0 | 1.7 | 27.2 |
| Ryan Rollins | 99% | 29.9<br><sub>20,32,23,33,29</sub> | 16.8<br><sub>5,24,16,19,24</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,3,3,5,7</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>2,4,4,7,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,1,1,3,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.3 | 0.3 | 2.8 | 26.7 |
| Pete Nance | 98% | 25.3<br><sub>29,26,30,16,20</sub> | 7.5<br><sub>12,3,7,2,4</sub> |  | 3.7<br><sub>3,1,5,2,1</sub> |  | 1.8<br><sub>3,2,0,1,1</sub> |  | 1.1<br><sub>4,1,2,0,0</sub> |  | 0.5 | 0.4 | 0.8 | 13.1 |
| Ousmane Dieng | 91% | 25.2<br><sub>17,16,27,18,24</sub> | 9.6<br><sub>2,4,12,2,9</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>1,2,5,1,7</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>5,4,4,2,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,0,2,0,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.3 | 1.6 | 17.9 |
| Gary Trent Jr. | 63% | 25.2<br><sub>-,-,12,25,28</sub> | 11.4<br><sub>-,-,12,16,26</sub> |  | 2.1<br><sub>-,-,0,1,1</sub> |  | 1.3<br><sub>-,-,2,2,0</sub> |  | 2.0<br><sub>-,-,3,3,6</sub> |  | 0.8 | 0.1 | 0.9 | 14.9 |
| Nate Ament | 99% | 24.4<br><sub>23,32,-,-,-</sub> | 8.5<br><sub>4,19,-,-,-</sub> | 8.5 · 9.5<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>4,4,-,-,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,3,-,-,-</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.6 | 0.3 | 1.3 | 13.8 |
| AJ Green | 96% | 22.2<br><sub>15,22,16,21,19</sub> | 7.9<br><sub>6,10,8,6,1</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>1,2,5,1,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,1,1,3,1</sub> |  | 1.5<br><sub>2,2,2,2,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.4 | 0.1 | 0.8 | 12.1 |
| Kasparas Jakucionis | 86% | 19.9<br><sub>-,-,-,19,14</sub> | 8.9<br><sub>-,-,-,8,1</sub> |  | 2.9<br><sub>-,-,-,3,4</sub> |  | 3.1<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.9 |
| Jericho Sims | 52% | 16.2<br><sub>12,3,21,-,-</sub> | 3.8<br><sub>2,0,4,-,-</sub> |  | 4.3<br><sub>6,0,7,-,-</sub> |  | 1.2<br><sub>1,0,3,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.3 |
| Cormac Ryan | 64% | 16.2<br><sub>5,-,7,-,14</sub> | 7.2<br><sub>6,-,7,-,5</sub> |  | 2.1<br><sub>2,-,0,-,2</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>2,-,2,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.6 |
| Kam Jones | 43% | 15.2<br><sub>-,-,-,-,-</sub> | 4.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 3.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 8.8 |
| Bogoljub Markovic | 30% | 9.7<br><sub>-,-,-,-,-</sub> | 3.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.4 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.1<br><sub>40,36,28,36,32</sub> | 24.0<br><sub>17,23,21,15,16</sub> | 22.5 · 22.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>6,6,2,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 8.7<br><sub>6,14,8,10,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,3,0,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 3.3 | 38.4 |
| Julian Champagnie | 99% | 32.5<br><sub>30,32,31,31,33</sub> | 14.2<br><sub>2,6,6,14,24</sub> | 14.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>4,4,7,5,9</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.9<br><sub>0,1,2,4,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 1.1 | 22.6 |
| Dylan Harper | 99% | 32.3<br><sub>-,-,32,32,34</sub> | 23.0<br><sub>-,-,17,25,13</sub> | 24.5 · 23.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>-,-,4,3,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>-,-,7,4,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,1,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.1 | 34.2 |
| Carter Bryant | 99% | 31.2<br><sub>31,26,28,20,30</sub> | 10.7<br><sub>6,5,10,3,5</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>6,3,2,0,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.2<br><sub>2,3,0,2,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.9<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.9 | 0.7 | 1.3 | 18.4 |
| Tobias Harris | 98% | 26.0<br><sub>15,22,-,23,-</sub> | 15.8<br><sub>6,11,-,10,-</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>4,6,-,12,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,2,-,1,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>1,1,-,0,-</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.5 | 1.4 | 24.2 |
| Harrison Barnes | 76% | 24.6<br><sub>19,13,14,-,20</sub> | 9.7<br><sub>4,4,0,-,3</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,0,-,1</sub> |  | 1.7<br><sub>1,1,0,-,1</sub> |  | 1.5<br><sub>0,1,0,-,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 0.6 | 14.5 |
| Jordan McLaughlin | 91% | 19.3<br><sub>15,15,17,12,8</sub> | 6.1<br><sub>1,5,4,0,0</sub> |  | 3.0<br><sub>2,1,6,2,3</sub> |  | 2.5<br><sub>3,4,2,0,1</sub> |  | 0.7<br><sub>0,1,0,0,0</sub> |  | 1.3 | 0.2 | 0.7 | 11.7 |
| Luke Kornet | 99% | 18.7<br><sub>11,-,-,12,13</sub> | 5.6<br><sub>0,-,-,4,0</sub> | 7.5 · 7.5<br><sub>o 43% · u 57%</sub> | 5.3<br><sub>0,-,-,4,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,-,-,0,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.7 | 0.5 | 12.4 |
| Ja'Kobi Gillespie | 84% | 15.8<br><sub>24,11,11,3,4</sub> | 5.6<br><sub>17,0,3,0,0</sub> |  | 1.6<br><sub>1,1,0,0,0</sub> |  | 1.2<br><sub>2,2,0,0,0</sub> |  | 1.0<br><sub>5,0,1,0,0</sub> |  | 0.8 | 0.2 | 0.4 | 8.5 |
| Tarris Reed Jr. | 88% | 15.5<br><sub>3,18,20,2,1</sub> | 4.8<br><sub>0,8,6,0,0</sub> |  | 6.0<br><sub>1,4,8,0,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 11.3 |
| David Jones Garcia | 58% | 11.0<br><sub>-,-,2,-,1</sub> | 4.3<br><sub>-,-,0,-,0</sub> |  | 2.1<br><sub>-,-,1,-,0</sub> |  | 1.5<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.9 |

</details>


### IND @ LAL
Out: Adou Thiero (LAL), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Braden Smith (IND)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.2–120.0 | IND 20% | 5.02 / 1.25 | LAL -11.5 | 227.5 | LAL -9.5 covers 57%; o232.5 40% |
| Expected (weighted by chance each plays) | 108.6–119.5 | IND 21% | 4.73 / 1.27 | LAL -10.5 | 227.5 | LAL -9.5 covers 55%; o232.5 41% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Matisse Thybulle (LAL) | Questionable | 55% | 16.1 | 4.5 | 2.0 | 0.8 | 0.6 | 1.6 | 0.5 | 0.5 | 7.3 | small |
| Johnny Furphy (IND) | Questionable | 55% | 12.2 | 3.3 | 2.8 | 1.0 | 0.2 | 0.5 | 0.1 | 0.6 | 7.1 | small |
| T.J. McConnell (IND) | Questionable | 55% | 17.5 | 8.7 | 2.3 | 5.6 | 0.2 | 1.1 | 0.2 | 1.5 | 16.6 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.8<br><sub>28,38,29,37,33</sub> | 14.8<br><sub>4,11,8,10,21</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>3,3,2,5,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 9.1<br><sub>4,10,6,9,10</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.8<br><sub>0,3,0,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.1 | 2.9 | 26.8 |
| Pascal Siakam | 98% | 32.6<br><sub>28,30,23,36,36</sub> | 21.6<br><sub>20,19,14,18,24</sub> | 21.5 · –<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>6,5,2,1,5</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>4,2,1,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.3 | 2.4 | 30.8 |
| Aaron Nesmith | 96% | 31.8<br><sub>33,34,23,33,31</sub> | 14.8<br><sub>10,32,13,22,16</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>6,6,1,2,4</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,3,2,1,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.9<br><sub>2,6,3,3,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.3 | 1.8 | 21.6 |
| Kelly Oubre Jr. | 98% | 29.4<br><sub>33,31,30,24,26</sub> | 14.0<br><sub>14,8,33,9,12</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,4,2,3,1</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,1,0,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>2,2,8,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.1 | 0.5 | 1.4 | 19.5 |
| Ivica Zubac | 98% | 28.5<br><sub>32,36,24,28,29</sub> | 13.2<br><sub>14,28,7,16,16</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 10.7<br><sub>13,16,8,10,13</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,3,2,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.5 | 1.9 | 25.9 |
| Obi Toppin | 98% | 21.4<br><sub>20,18,24,21,17</sub> | 11.3<br><sub>9,9,15,9,16</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>5,4,4,1,7</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>0,3,2,2,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6<br><sub>1,1,3,3,4</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.2 | 1.2 | 17.3 |
| Jalen Slawson | 98% | 16.9<br><sub>9,14,21,27,13</sub> | 4.8<br><sub>3,5,5,8,0</sub> |  | 3.7<br><sub>0,2,7,9,2</sub> |  | 1.7<br><sub>2,0,4,4,1</sub> |  | 0.4<br><sub>1,1,1,1,0</sub> |  | 0.9 | 0.6 | 0.9 | 10.2 |
| Blake Wesley | 63% | 15.8<br><sub>-,-,-,-,16</sub> | 5.5<br><sub>-,-,-,-,7</sub> |  | 1.8<br><sub>-,-,-,-,1</sub> |  | 2.4<br><sub>-,-,-,-,1</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.7 | 0.2 | 1.2 | 9.8 |
| Larry Nance Jr. | 72% | 14.2<br><sub>-,10,10,-,16</sub> | 4.7<br><sub>-,0,2,-,7</sub> |  | 2.9<br><sub>-,0,1,-,3</sub> |  | 0.9<br><sub>-,2,1,-,2</sub> |  | 0.5<br><sub>-,0,0,-,1</sub> |  | 0.7 | 0.2 | 0.7 | 8.5 |
| Kobe Brown | 63% | 13.7<br><sub>-,-,-,1,-</sub> | 4.8<br><sub>-,-,-,2,-</sub> |  | 2.4<br><sub>-,-,-,1,-</sub> |  | 1.3<br><sub>-,-,-,0,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.8 | 8.5 |
| Jarace Walker | 52% | 13.7<br><sub>-,-,10,1,-</sub> | 5.6<br><sub>-,-,6,0,-</sub> |  | 3.0<br><sub>-,-,2,0,-</sub> |  | 1.5<br><sub>-,-,2,0,-</sub> |  | 0.6<br><sub>-,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.9 | 10.0 |
| Jay Huff | 67% | 13.1<br><sub>16,2,10,10,-</sub> | 5.6<br><sub>13,0,5,0,-</sub> |  | 2.5<br><sub>5,0,3,1,-</sub> |  | 0.8<br><sub>1,0,0,1,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.4 | 0.6 | 0.6 | 8.9 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 99% | 37.4<br><sub>-,-,35,37,-</sub> | 36.5<br><sub>-,-,42,42,-</sub> | 34.5 · –<br><sub>o 48% · u 52%</sub> | 7.2<br><sub>-,-,4,7,-</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 8.2<br><sub>-,-,4,11,-</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>-,-,8,6,-</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.9 | 0.5 | 4.2 | 51.9 |
| Austin Reaves | 99% | 37.3<br><sub>35,36,39,38,36</sub> | 24.9<br><sub>34,31,35,35,27</sub> | 23.5 · –<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>3,3,10,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>7,10,4,8,8</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 2.6<br><sub>0,1,5,6,4</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 2.8 | 35.1 |
| Walker Kessler | 99% | 32.9<br><sub>35,34,34,30,35</sub> | 11.2<br><sub>12,10,7,12,12</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 12.3<br><sub>12,10,12,8,13</sub> | 10.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>4,2,4,3,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.6 | 1.4 | 25.5 |
| Quentin Grimes | 99% | 32.5<br><sub>39,40,32,31,37</sub> | 12.9<br><sub>24,19,14,9,25</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,8,4,2,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.2<br><sub>3,5,1,3,7</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>2,5,3,3,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.9 | 0.4 | 1.5 | 19.7 |
| Jake LaRavia | 99% | 28.6<br><sub>24,29,28,34,37</sub> | 7.9<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 1.4 | 0.6 | 0.9 | 14.7 |
| Ziaire Williams | 99% | 21.6<br><sub>21,17,13,20,32</sub> | 7.2<br><sub>5,4,3,3,14</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,3,3,1,6</sub> |  | 1.2<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.7 | 11.2 |
| Collin Sexton | 99% | 17.7<br><sub>20,18,11,17,23</sub> | 9.8<br><sub>16,9,6,8,14</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0<br><sub>1,3,0,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.2 | 1.4 | 13.8 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>17,22,17,9,19</sub> | 6.3<br><sub>10,9,4,0,6</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,3,0,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.6 | 0.4 | 0.5 | 11.1 |
| Jarred Vanderbilt | 63% | 9.9<br><sub>-,4,-,-,11</sub> | 2.0<br><sub>-,2,-,-,0</sub> |  | 3.1<br><sub>-,3,-,-,5</sub> |  | 0.7<br><sub>-,0,-,-,1</sub> |  | 0.0<br><sub>-,0,-,-,0</sub> |  | 0.6 | 0.2 | 0.4 | 5.8 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Cameron Carr | 48% | 8.4<br><sub>-,-,-,-,8</sub> | 3.6<br><sub>-,-,-,-,3</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,1</sub> |  | 0.4 | 0.1 | 0.4 | 5.2 |
| Carson Cooper | 35% | 8.2<br><sub>13,-,-,-,-</sub> | 2.4<br><sub>4,-,-,-,-</sub> |  | 2.4<br><sub>4,-,-,-,-</sub> |  | 1.0<br><sub>4,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 5.8 |
| Kevon Looney | 8% | 7.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 4.7 |
| Jaden Hardy | 16% | 6.2<br><sub>-,-,-,-,-</sub> | 3.0<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.0 | 0.3 | 4.1 |
| Chris Manon | 52% | 5.5<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.0 |
| Bronny James | 36% | 5.2<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 2.2 |

</details>


### DEN @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Isaiah Jackson (LAC), Trevon Brazile (DEN), Bryce Hopkins (DEN), Cam Whitmore (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rui Hachimura 3PM under 1.5 | DEN @ LAC | draftkings | 2.46 | 2.44 | 1.95 | 51.2% | 38.0% | 41.0% | +0.8% | +25.9% | 0.1% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 33.6<br><sub>37,32,33,39,39</sub> | 22.9<br><sub>17,31,20,33,29</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.0<br><sub>2,5,2,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>7,4,2,10,10</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>1,5,2,4,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.6 | 2.4 | 32.7 |
| Nikola Jokic | 99% | 33.5<br><sub>32,30,34,39,37</sub> | 23.8<br><sub>18,19,30,29,18</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>4,5,5,11,4</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 9.2<br><sub>7,10,6,9,7</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.7 | 3.5 | 43.4 |
| Christian Braun | 99% | 28.5<br><sub>30,29,32,33,33</sub> | 10.6<br><sub>10,19,9,6,9</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 3.9<br><sub>4,2,7,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>4,2,1,3,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>1,3,1,0,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.0 | 0.3 | 1.0 | 16.9 |
| Rui Hachimura | 99% | 27.5<br><sub>-,-,-,-,33</sub> | 11.7<br><sub>-,-,-,-,9</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>-,-,-,-,6</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>-,-,-,-,0</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.3 | 0.9 | 17.9 |
| Cameron Johnson | 99% | 26.1<br><sub>21,23,26,27,29</sub> | 12.1<br><sub>13,13,9,8,14</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.4<br><sub>1,5,3,3,5</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>0,8,2,1,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,2,1,2,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.9 | 17.7 |
| Derrick Jones Jr. | 99% | 21.4<br><sub>-,-,-,-,21</sub> | 8.0<br><sub>-,-,-,-,12</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 3.4<br><sub>-,-,-,-,3</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 1.0<br><sub>-,-,-,-,1</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> | 0.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.6 | 0.8 | 12.4 |
| DeMar DeRozan | 98% | 17.7<br><sub>23,21,22,21,13</sub> | 9.0<br><sub>15,9,17,12,4</sub> |  | 1.9<br><sub>2,1,4,4,4</sub> |  | 2.1<br><sub>3,4,1,4,1</sub> |  | 0.2<br><sub>0,0,1,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.1 |
| Kris Dunn | 99% | 16.4<br><sub>-,-,-,-,16</sub> | 4.4<br><sub>-,-,-,-,5</sub> | 3.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>-,-,-,-,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>-,-,-,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.4<br><sub>-,-,-,-,1</sub> |  | 1.1 | 0.2 | 0.9 | 9.0 |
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
| Max Strus | 99% | 31.9<br><sub>21,24,20,26,36</sub> | 12.3<br><sub>5,3,3,8,25</sub> | 10.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>4,9,3,2,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.6<br><sub>1,1,0,2,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>1,1,1,2,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.1 | 1.5 | 21.1 |
| Brandon Ingram | 98% | 31.3<br><sub>35,41,26,9,30</sub> | 19.6<br><sub>18,22,12,5,22</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 4.9<br><sub>4,6,4,4,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>8,6,1,3,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>2,1,1,0,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.7 | 2.7 | 29.2 |
| Aaron Gordon | 99% | 28.8<br><sub>18,26,27,-,-</sub> | 13.0<br><sub>2,5,8,-,-</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>3,4,8,-,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>5,3,2,-,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>0,1,0,-,-</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.5 | 1.4 | 21.4 |
| Kobe Sanders | 93% | 28.8<br><sub>14,14,24,26,29</sub> | 11.2<br><sub>6,6,9,6,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>1,3,3,2,0</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>0,1,2,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 1.3 | 17.1 |
| Keaton Wagler | 99% | 28.5<br><sub>16,17,26,24,28</sub> | 14.2<br><sub>10,7,14,20,9</sub> | 15.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>8,2,3,4,3</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>1,3,2,1,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.6<br><sub>1,1,1,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.1 | 1.8 | 21.9 |
| Brook Lopez | 99% | 27.4<br><sub>23,27,22,18,28</sub> | 13.7<br><sub>7,0,7,9,21</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>2,2,3,2,8</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,2,0,2,1</sub> |  | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.9 | 1.1 | 21.2 |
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
