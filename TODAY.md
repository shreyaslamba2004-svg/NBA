# NBA model · Mon 21 Dec 2026 (US date)

Updated **Tue 22 Dec, 12:04 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-21/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS over 14.5 (15+) | MEM @ NOP | draftkings | 2.97 | 2.19 | 2.68 | 37.4% | 48.0% | 45.6% | +35.3% | +10.9% | 2.0% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baba Miller PA over 19.5 (20+) | DEN @ LAC | draftkings | 14.20 | 10.16 | 4.76 | 21.0% | 6.6% | 9.8% | +39.7% | +198.2% | 0.8% |
| Baba Miller PTS over 19.5 (20+) | DEN @ LAC | draftkings | 27.00 | 21.14 | 11.02 | 9.1% | 3.5% | 4.7% | +27.7% | +144.9% | 0.3% |
| Harrison Barnes PRA over 19.5 (20+) | MIL @ SAS | draftkings | 10.00 | 8.61 | 5.17 | 19.4% | 9.3% | 11.6% | +16.1% | +93.5% | 0.4% |
| Baba Miller PRA over 24.5 (25+) | DEN @ LAC | draftkings | 8.80 | 7.65 | 4.66 | 21.5% | 10.6% | 13.1% | +15.0% | +89.0% | 0.5% |
| Harrison Barnes REB over 5.5 (6+) | MIL @ SAS | draftkings | 17.00 | 14.79 | 9.02 | 11.1% | 5.5% | 6.8% | +14.9% | +88.4% | 0.2% |
| Zach Edey REB over 11.5 (12+) | MEM @ NOP | draftkings | 10.20 | 8.95 | 5.55 | 18.0% | 9.2% | 11.2% | +13.9% | +83.9% | 0.4% |
| Baba Miller PRA over 29.5 (30+) | DEN @ LAC | draftkings | 20.60 | 18.25 | 11.47 | 8.7% | 4.5% | 5.5% | +12.9% | +79.5% | 0.2% |
| Baba Miller AST over 5.5 (6+) | DEN @ LAC | draftkings | 15.40 | 13.64 | 8.59 | 11.7% | 6.1% | 7.3% | +12.9% | +79.3% | 0.2% |
| Zach Edey REB over 13.5 (14+) | MEM @ NOP | draftkings | 20.40 | 18.18 | 11.55 | 8.7% | 4.6% | 5.5% | +12.2% | +76.6% | 0.2% |
| AJ Green REB over 5.5 (6+) | MIL @ SAS | draftkings | 15.40 | 13.95 | 9.14 | 10.9% | 6.1% | 7.2% | +10.4% | +68.5% | 0.2% |
| Harrison Barnes PA over 14.5 (15+) | MIL @ SAS | draftkings | 6.64 | 6.05 | 4.02 | 24.9% | 14.1% | 16.5% | +9.7% | +65.3% | 0.4% |
| Max Strus AST over 5.5 (6+) | DEN @ LAC | draftkings | 9.20 | 8.39 | 5.57 | 18.0% | 10.2% | 11.9% | +9.7% | +65.2% | 0.3% |
| Baba Miller PR over 19.5 (20+) | DEN @ LAC | draftkings | 6.05 | 5.56 | 3.74 | 26.7% | 15.4% | 18.0% | +8.8% | +61.6% | 0.4% |
| Luka Doncic PTS over 59.5 (60+) | IND @ LAL | draftkings | 29.00 | 26.74 | 18.13 | 5.5% | 3.2% | 3.7% | +8.5% | +60.0% | 0.1% |
| Ryan Dunn REB over 7.5 (8+) | PHX @ MIN | draftkings | 6.75 | 6.23 | 4.24 | 23.6% | 13.9% | 16.1% | +8.3% | +59.3% | 0.4% |
| Dejounte Murray 3PM over 2.5 (3+) | PHX @ MIN | draftkings | 8.40 | 7.76 | 5.28 | 18.9% | 11.1% | 12.9% | +8.3% | +59.1% | 0.3% |
| Zach Edey REB over 9.5 (10+) | MEM @ NOP | draftkings | 4.83 | 4.46 | 3.04 | 32.9% | 19.4% | 22.4% | +8.2% | +58.7% | 0.5% |
| Ryan Dunn REB over 9.5 (10+) | PHX @ MIN | draftkings | 16.80 | 15.55 | 10.66 | 9.4% | 5.6% | 6.4% | +8.0% | +57.6% | 0.1% |
| Baba Miller PR over 24.5 (25+) | DEN @ LAC | draftkings | 14.80 | 13.72 | 9.41 | 10.6% | 6.3% | 7.3% | +7.9% | +57.3% | 0.1% |
| AJ Green REB over 3.5 (4+) | MIL @ SAS | draftkings | 4.24 | 3.94 | 2.72 | 36.8% | 22.0% | 25.4% | +7.6% | +56.2% | 0.6% |
| Stephon Castle AST over 13.5 (14+) | MIL @ SAS | draftkings | 17.00 | 15.80 | 10.91 | 9.2% | 5.5% | 6.3% | +7.5% | +55.8% | 0.1% |
| Luka Doncic PTS over 54.5 (55+) | IND @ LAL | draftkings | 17.00 | 15.82 | 10.92 | 9.2% | 5.5% | 6.3% | +7.5% | +55.7% | 0.1% |
| MIL to win | MIL @ SAS | betfair_ex_au | 5.46 | 5.12 | 4.03 | 24.8% | 19.6% | 19.6% | +6.8% | +35.5% | 0.4% |
| LAC to win | DEN @ LAC | unibet | 5.10 | 4.78 | 3.67 | 27.2% | 20.9% | 20.9% | +6.8% | +38.8% | 0.4% |
| Zach Edey PR over 24.5 (25+) | MEM @ NOP | draftkings | 8.20 | 7.76 | 5.56 | 18.0% | 11.4% | 12.9% | +5.7% | +47.5% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luke Kornet PTS under 7.5 | MIL @ SAS | draftkings | 2.05 | 1.92 | 1.58 | 63.1% | 49.0% | 52.2% | +7.0% | +29.4% | 1.7% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Harrison Barnes PRA over 14.5 (15+) | MIL @ SAS | draftkings | 3.91 | 3.48 | 2.22 | 45.1% | 23.9% | 28.7% | +12.2% | +76.4% | 1.1% |
| Baba Miller PTS over 9.5 (10+) | DEN @ LAC | draftkings | 2.78 | 2.53 | 1.67 | 60.0% | 33.6% | 39.6% | +10.1% | +66.9% | 1.4% |
| Harrison Barnes PTS over 6.5 (7+) | MIL @ SAS | pointsbetau | 2.05 | 1.87 | 1.40 | 71.5% | 48.1% | 53.4% | +9.4% | +46.6% | 2.0% |
| Baba Miller PRA over 19.5 (20+) | DEN @ LAC | draftkings | 3.74 | 3.42 | 2.28 | 43.9% | 25.0% | 29.3% | +9.4% | +64.1% | 0.9% |
| Carter Bryant PTS over 8.5 (9+) | MIL @ SAS | pointsbetau | 2.05 | 1.90 | 1.51 | 66.3% | 48.7% | 52.7% | +8.0% | +35.9% | 1.9% |
| Harrison Barnes PR over 9.5 (10+) | MIL @ SAS | draftkings | 2.19 | 2.06 | 1.46 | 68.6% | 42.7% | 48.5% | +6.3% | +50.3% | 1.3% |
| Harrison Barnes PA over 9.5 (10+) | MIL @ SAS | draftkings | 2.51 | 2.37 | 1.69 | 59.1% | 37.2% | 42.2% | +5.9% | +48.4% | 1.0% |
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
| Terrence Shannon Jr. PTS over 11.5 (12+) | PHX @ MIN | pointsbetau | 2.00 | 1.99 | 1.83 | 54.6% | 48.9% | 50.2% | +0.4% | +9.1% | 0.1% |
| Ryan Dunn PTS over 4.5 (5+) | PHX @ MIN | pointsbetau | 1.80 | 1.79 | 1.49 | 67.3% | 52.4% | 55.8% | +0.4% | +21.1% | 0.1% |
| Khaman Maluach PTS over 8.5 (9+) | PHX @ MIN | betright | 2.00 | 1.99 | 1.84 | 54.3% | 48.9% | 50.2% | +0.3% | +8.6% | 0.1% |
| Jordan Goodwin PTS over 7.5 (8+) | PHX @ MIN | unibet | 1.95 | 1.95 | 1.86 | 53.8% | 50.5% | 51.2% | +0.0% | +5.0% | 0.0% |

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 100% | 36.5<br><sub>36,33,36,36,39</sub> | 29.2<br><sub>22,33,40,34,35</sub> | 28.5 · 28.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>0,1,4,7,9</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,2,4,6,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>1,4,2,6,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.9 | 0.3 | 3.1 | 38.4 |
| Miles Bridges | 100% | 32.6<br><sub>29,33,25,34,38</sub> | 16.1<br><sub>26,19,12,26,19</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 6.5<br><sub>6,8,5,5,6</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.8<br><sub>2,2,3,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,2,3,3,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.5 | 1.6 | 25.5 |
| Dejounte Murray | 100% | 30.6<br><sub>20,18,25,27,32</sub> | 15.4<br><sub>8,11,7,9,15</sub> | 13.5 · 14.5<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>6,2,4,4,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,1,1,3,5</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,1,1,1,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 1.3 | 0.3 | 2.8 | 24.9 |
| Ryan Dunn | 100% | 26.4<br><sub>19,24,16,24,20</sub> | 6.4<br><sub>0,4,2,5,2</sub> | 5.5 · –<br><sub>o 56% · u 44%</sub> | 5.7<br><sub>2,3,4,7,6</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>2,0,2,1,2</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 1.0 | 0.5 | 0.9 | 13.7 |
| Khaman Maluach | 100% | 26.3<br><sub>19,24,21,31,22</sub> | 9.6<br><sub>0,12,15,14,4</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 8.1<br><sub>5,10,7,12,6</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 1.1<br><sub>0,3,0,1,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> | 0.5<br><sub>o 13% · u 87%</sub> | 0.6 | 1.3 | 1.5 | 18.8 |
| Oso Ighodaro | 99% | 25.6<br><sub>14,21,25,16,25</sub> | 6.7<br><sub>2,4,4,2,6</sub> |  | 5.7<br><sub>2,7,4,3,7</sub> |  | 2.8<br><sub>1,2,5,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.5 | 15.1 |
| Jordan Goodwin | 99% | 24.8<br><sub>22,17,30,24,20</sub> | 8.6<br><sub>10,0,6,6,12</sub> | 8.5 · 7.5<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>2,3,8,3,2</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>2,3,7,1,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3<br><sub>2,0,2,0,4</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.3 | 0.3 | 1.0 | 16.0 |
| Luke Kennard | 99% | 19.7<br><sub>-,-,-,-,14</sub> | 7.0<br><sub>-,-,-,-,2</sub> |  | 2.2<br><sub>-,-,-,-,2</sub> |  | 1.6<br><sub>-,-,-,-,0</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.1 | 0.7 | 10.8 |
| Jamaree Bouyea | 86% | 17.9<br><sub>3,3,23,21,16</sub> | 6.7<br><sub>7,0,6,10,5</sub> |  | 2.2<br><sub>0,1,5,1,0</sub> |  | 2.5<br><sub>1,2,4,5,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.8 | 0.4 | 1.0 | 11.4 |
| Rasheer Fleming | 86% | 14.8<br><sub>3,3,2,18,14</sub> | 5.0<br><sub>2,0,0,7,5</sub> |  | 2.5<br><sub>0,0,0,4,4</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.4 | 0.7 | 7.9 |
| Pat Spencer | 52% | 8.5<br><sub>3,-,2,-,-</sub> | 3.0<br><sub>0,-,0,-,-</sub> |  | 1.1<br><sub>0,-,1,-,-</sub> |  | 1.2<br><sub>1,-,0,-,-</sub> |  | 0.2<br><sub>0,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.3 |
| Duop Reath | 52% | 8.0<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 1.7<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 5.2 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 35.4<br><sub>35,36,36,42,39</sub> | 19.4<br><sub>21,23,18,28,16</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.5<br><sub>5,2,4,10,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 4.1<br><sub>2,8,2,3,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 2.1<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 2.1 | 28.1 |
| Jaden McDaniels | 100% | 35.4<br><sub>39,30,39,39,39</sub> | 17.6<br><sub>7,11,21,15,24</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 6.2<br><sub>5,4,13,5,8</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 4.0<br><sub>7,4,7,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,2,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.9 | 2.2 | 27.8 |
| Jonathan Kuminga | 100% | 33.4<br><sub>28,35,29,34,37</sub> | 15.7<br><sub>9,25,7,18,20</sub> | 14.5 · 14.5<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>4,6,3,5,7</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,2,1,2,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>1,5,1,3,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.6 | 2.0 | 23.9 |
| Rudy Gobert | 100% | 31.7<br><sub>36,35,36,18,40</sub> | 11.1<br><sub>11,12,9,5,13</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 10.8<br><sub>13,9,12,5,10</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>1,6,2,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.3 | 1.3 | 24.1 |
| LaMelo Ball | 100% | 31.6<br><sub>-,-,30,39,32</sub> | 21.6<br><sub>-,-,29,22,28</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>-,-,4,5,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.0<br><sub>-,-,7,17,8</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>-,-,7,5,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.2 | 3.1 | 33.5 |
| Terrence Shannon Jr. | 99% | 23.6<br><sub>24,-,-,-,-</sub> | 13.2<br><sub>13,-,-,-,-</sub> | 11.5 · 10.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>0,-,-,-,-</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,-,-,-,-</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.3<br><sub>3,-,-,-,-</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.7 | 0.1 | 1.5 | 18.4 |
| Trey Lyles | 99% | 20.4<br><sub>23,29,18,26,17</sub> | 7.0<br><sub>10,2,11,21,2</sub> | 7.5 · –<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>7,6,4,7,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>1,0,0,2,4</sub> |  | 0.9<br><sub>2,0,2,4,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.6 | 0.3 | 0.7 | 12.7 |
| Jaylen Clark | 86% | 13.4<br><sub>-,-,-,17,11</sub> | 4.5<br><sub>-,-,-,5,5</sub> |  | 1.9<br><sub>-,-,-,0,4</sub> |  | 0.8<br><sub>-,-,-,3,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.1 | 0.4 | 7.2 |
| Zyon Pullin | 91% | 11.1<br><sub>17,25,15,18,3</sub> | 4.5<br><sub>12,25,4,2,0</sub> |  | 1.4<br><sub>3,1,1,2,0</sub> |  | 1.5<br><sub>1,4,3,2,1</sub> |  | 0.1<br><sub>0,1,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 7.3 |
| Cody Williams | 47% | 6.0<br><sub>-,2,-,-,-</sub> | 0.6<br><sub>-,0,-,-,-</sub> |  | 0.7<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 1.6 |
| Rocco Zikarsky | 26% | 5.9<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.5 | 0.4 | 4.2 |
| Johni Broome | 67% | 5.8<br><sub>12,13,4,5,3</sub> | 2.0<br><sub>2,5,0,2,0</sub> |  | 1.6<br><sub>5,3,0,3,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |

</details>


### MEM @ NOP
Out: Bennedict Mathurin (NOP), Karlo Matkovic (NOP), Jaron Pierre Jr. (NOP), GG Jackson (MEM), Ty Jerome (MEM), Jahmai Mashack (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS over 14.5 (15+) | MEM @ NOP | draftkings | 2.97 | 2.19 | 2.68 | 37.4% | 48.0% | 45.6% | +35.3% | +10.9% | 2.0% |
| Zach Edey PTS over 9.5 (10+) | MEM @ NOP | draftkings | 2.18 | 2.15 | 2.13 | 47.0% | 46.4% | 46.6% | +1.5% | +2.4% | 0.3% |
| Cam Spencer PTS under 16.5 | MEM @ NOP | betright | 1.96 | 1.93 | 1.61 | 62.1% | 48.7% | 51.7% | +1.4% | +21.9% | 0.4% |
| Saddiq Bey PTS under 11.5 | MEM @ NOP | unibet | 1.91 | 1.89 | 1.79 | 55.8% | 51.9% | 52.8% | +0.8% | +6.5% | 0.2% |
| Cameron Boozer PTS under 14.5 | MEM @ NOP | pointsbetau | 1.90 | 1.89 | 1.60 | 62.6% | 50.0% | 52.9% | +0.5% | +19.1% | 0.1% |
| Saddiq Bey PTS under 12.5 | MEM @ NOP | pointsbetau | 1.90 | 1.90 | 1.60 | 62.5% | 49.9% | 52.7% | +0.3% | +18.8% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.2–114.1 | MEM 62% | 1.62 / 2.61 | NOP +4.5 | 232.5 | NOP +3.5 covers 47%; o230.5 54% |
| Expected (weighted by chance each plays) | 118.6–114.4 | MEM 62% | 1.62 / 2.62 | NOP +4.5 | 232.5 | NOP +3.5 covers 47%; o230.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 5.9 | 1.9 | 1.4 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.7 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cedric Coward | 100% | 29.6<br><sub>30,36,33,24,36</sub> | 18.8<br><sub>25,44,27,11,31</sub> | 19.5 · 18.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>11,6,10,5,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>7,6,4,0,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>6,4,2,1,7</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.6 | 2.4 | 29.8 |
| Cam Spencer | 100% | 29.4<br><sub>29,35,32,27,36</sub> | 15.2<br><sub>25,12,20,25,11</sub> | 16.5 · 15.5<br><sub>o 47% · u 53%</sub> | 3.4<br><sub>3,1,4,5,6</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>8,6,11,3,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>5,3,3,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.2 | 2.0 | 25.6 |
| Kris Murray | 100% | 24.5<br><sub>28,26,31,23,31</sub> | 5.7<br><sub>8,4,7,0,8</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>9,5,6,2,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>3,4,2,0,1</sub> |  | 0.6<br><sub>1,0,1,0,2</sub> |  | 1.0 | 0.5 | 0.8 | 11.8 |
| Cameron Boozer | 98% | 24.4<br><sub>-,-,-,-,-</sub> | 13.2<br><sub>-,-,-,-,-</sub> | 11.5 · 14.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>-,-,-,-,-</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 0.7 | 0.7 | 2.5 | 24.1 |
| Jaylen Wells | 100% | 23.9<br><sub>20,23,24,24,23</sub> | 9.5<br><sub>8,6,11,0,6</sub> | 9.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>4,0,5,4,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.4<br><sub>3,2,2,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,2,0,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.7 | 0.2 | 0.7 | 14.2 |
| Zach Edey | 100% | 22.6<br><sub>23,26,26,19,25</sub> | 10.0<br><sub>19,10,6,9,6</sub> | 8.5 · 8.5<br><sub>o 50% · u 50%</sub> | 8.2<br><sub>8,6,6,6,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>2,2,0,0,3</sub> |  | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.5 | 1.3 | 19.4 |
| Jerami Grant | 99% | 20.5<br><sub>17,25,21,21,20</sub> | 10.6<br><sub>7,18,11,12,9</sub> | 10.5 · 10.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>1,3,0,1,2</sub> |  | 1.4<br><sub>2,2,3,2,0</sub> |  | 1.3<br><sub>1,4,1,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.5 | 0.5 | 1.0 | 14.1 |
| Isaiah Stewart | 99% | 18.3<br><sub>19,20,20,21,22</sub> | 9.4<br><sub>10,15,11,3,14</sub> | 9.5 · 9.5<br><sub>o 46% · u 54%</sub> | 4.6<br><sub>4,8,5,4,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 0.7<br><sub>0,1,0,0,0</sub> |  | 0.6<br><sub>1,2,2,0,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.3 | 1.2 | 1.1 | 14.7 |
| Scotty Pippen Jr. | 98% | 16.5<br><sub>14,10,12,18,15</sub> | 8.2<br><sub>6,6,3,12,5</sub> |  | 2.2<br><sub>3,0,4,1,2</sub> |  | 2.9<br><sub>3,1,2,2,0</sub> |  | 0.8<br><sub>0,2,1,1,1</sub> |  | 0.9 | 0.3 | 1.5 | 13.3 |
| Javon Small | 99% | 15.9<br><sub>19,14,17,21,12</sub> | 8.2<br><sub>17,13,11,10,4</sub> |  | 2.4<br><sub>5,1,1,3,2</sub> |  | 3.6<br><sub>9,7,6,5,1</sub> |  | 1.0<br><sub>3,1,3,2,0</sub> |  | 0.6 | 0.1 | 1.2 | 14.2 |
| Taylor Hendricks | 98% | 14.9<br><sub>21,14,12,22,11</sub> | 6.6<br><sub>6,6,2,13,2</sub> |  | 3.1<br><sub>2,2,2,3,1</sub> |  | 0.7<br><sub>0,0,0,1,0</sub> |  | 0.7<br><sub>0,1,0,2,0</sub> |  | 0.6 | 0.4 | 0.7 | 10.4 |
| Olivier-Maxence Prosper | 52% | 8.2<br><sub>4,-,-,5,-</sub> | 4.1<br><sub>3,-,-,6,-</sub> |  | 1.6<br><sub>0,-,-,0,-</sub> |  | 0.4<br><sub>0,-,-,0,-</sub> |  | 0.3<br><sub>0,-,-,1,-</sub> |  | 0.3 | 0.1 | 0.4 | 6.1 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 100% | 33.7<br><sub>35,34,36,36,40</sub> | 21.9<br><sub>23,24,28,20,17</sub> | 20.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>3,5,5,6,4</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>3,3,2,3,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 0.4<br><sub>0,2,0,0,1</sub> |  | 1.2 | 1.1 | 2.4 | 31.1 |
| Michael Porter Jr. | 100% | 32.4<br><sub>34,33,31,31,30</sub> | 17.9<br><sub>28,13,15,24,12</sub> | 17.5 · 17.5<br><sub>o 47% · u 53%</sub> | 6.3<br><sub>7,2,5,6,11</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.0<br><sub>1,1,1,3,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>3,3,3,4,0</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.5 | 1.7 | 26.3 |
| Jeremiah Fears | 100% | 30.7<br><sub>23,30,29,34,37</sub> | 15.5<br><sub>12,14,12,8,12</sub> | 14.5 · 13.5<br><sub>o 53% · u 47%</sub> | 4.2<br><sub>5,1,5,7,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>4,5,5,5,2</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 1.2<br><sub>2,2,1,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.6 | 2.4 | 24.4 |
| Jalen Green | 100% | 28.9<br><sub>26,30,29,34,32</sub> | 15.8<br><sub>4,21,18,23,15</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,6,2,5,5</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,4,6,4,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>0,0,3,2,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 1.9 | 22.7 |
| Saddiq Bey | 99% | 23.7<br><sub>16,23,24,23,17</sub> | 11.5<br><sub>7,5,15,16,8</sub> | 11.5 · 11.5<br><sub>o 47% · u 53%</sub> | 3.6<br><sub>3,3,5,3,2</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,1,1,2,0</sub> |  | 1.5<br><sub>1,1,2,2,1</sub> |  | 0.7 | 0.2 | 0.8 | 16.8 |
| Derik Queen | 99% | 21.3<br><sub>28,24,18,16,24</sub> | 10.7<br><sub>14,14,6,4,8</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>10,7,5,5,10</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>5,3,1,2,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.1 | 2.0 | 19.5 |
| Herbert Jones | 99% | 19.7<br><sub>24,18,29,22,9</sub> | 5.1<br><sub>8,0,9,3,0</sub> |  | 2.1<br><sub>3,1,3,0,0</sub> |  | 1.4<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,0,1,1,0</sub> |  | 1.1 | 0.3 | 0.8 | 8.6 |
| Yves Missi | 100% | 19.1<br><sub>19,17,20,19,19</sub> | 5.6<br><sub>8,6,4,9,9</sub> | 4.5 · 5.5<br><sub>o 48% · u 52%</sub> | 6.3<br><sub>10,8,1,4,9</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>2,1,0,3,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 0.8 | 13.1 |
| Bryce McGowens | 88% | 16.6<br><sub>23,17,7,-,23</sub> | 6.1<br><sub>13,2,0,-,13</sub> |  | 1.9<br><sub>2,1,1,-,3</sub> |  | 1.2<br><sub>3,0,2,-,3</sub> |  | 0.5<br><sub>2,0,0,-,1</sub> |  | 0.7 | 0.2 | 0.6 | 9.2 |
| Trendon Watford | 96% | 12.6<br><sub>11,16,15,13,-</sub> | 4.2<br><sub>5,4,6,4,-</sub> |  | 2.5<br><sub>3,4,3,1,-</sub> |  | 1.1<br><sub>1,2,1,0,-</sub> |  | 0.2<br><sub>1,0,2,1,-</sub> |  | 0.4 | 0.3 | 0.7 | 7.8 |
| DeAndre Jordan | 38% | 9.6<br><sub>-,-,-,7,-</sub> | 2.5<br><sub>-,-,-,1,-</sub> |  | 3.6<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.7 |
| Terance Mann | 52% | 9.1<br><sub>-,-,-,6,10</sub> | 2.4<br><sub>-,-,-,0,2</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.3 |

</details>


### MIL @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Devin Vassell (SAS), Victor Wembanyama (SAS), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Kyle Kuzma (MIL), Caris LeVert (MIL), Myles Turner (MIL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kel'el Ware PTS under 15.5 | MIL @ SAS | draftkings | 1.98 | 1.92 | 1.75 | 57.1% | 50.7% | 52.1% | +3.3% | +13.1% | 0.8% |
| Ousmane Dieng PTS over 7.5 (8+) | MIL @ SAS | draftkings | 1.97 | 1.91 | 1.66 | 60.1% | 50.0% | 52.3% | +3.0% | +18.4% | 0.8% |
| Dylan Harper PTS under 23.5 | MIL @ SAS | pointsbetau | 1.95 | 1.94 | 1.71 | 58.6% | 49.6% | 51.6% | +0.8% | +14.3% | 0.2% |

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 100% | 32.4<br><sub>25,25,27,38,33</sub> | 16.1<br><sub>14,21,18,16,4</sub> | 15.5 · 15.5<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>1,6,3,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>4,4,6,4,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,3,1,1,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.2 | 1.9 | 27.3 |
| Kel'el Ware | 100% | 30.9<br><sub>27,32,28,36,32</sub> | 15.2<br><sub>13,12,7,27,20</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 9.7<br><sub>9,8,9,8,6</sub> | 9.5<br><sub>o 52% · u 48%</sub> | 2.0<br><sub>0,3,3,1,2</sub> |  | 1.4<br><sub>1,2,0,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9 | 1.0 | 1.7 | 26.9 |
| Ryan Rollins | 100% | 29.7<br><sub>20,32,23,33,29</sub> | 16.5<br><sub>5,24,16,19,24</sub> | 16.5 · 15.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,3,3,5,7</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>2,4,4,7,5</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>1,1,1,3,4</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.3 | 2.8 | 26.3 |
| Pete Nance | 100% | 27.7<br><sub>29,26,30,16,20</sub> | 8.1<br><sub>12,3,7,2,4</sub> |  | 4.0<br><sub>3,1,5,2,1</sub> |  | 2.0<br><sub>3,2,0,1,1</sub> |  | 1.2<br><sub>4,1,2,0,0</sub> |  | 0.6 | 0.4 | 0.9 | 14.1 |
| AJ Green | 100% | 26.1<br><sub>15,22,16,21,19</sub> | 9.5<br><sub>6,10,8,6,1</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>1,2,5,1,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>2,1,1,3,1</sub> |  | 1.8<br><sub>2,2,2,2,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.1 | 0.9 | 14.4 |
| Gary Trent Jr. | 63% | 25.3<br><sub>-,-,12,25,28</sub> | 11.2<br><sub>-,-,12,16,26</sub> |  | 2.1<br><sub>-,-,0,1,1</sub> |  | 1.3<br><sub>-,-,2,2,0</sub> |  | 1.9<br><sub>-,-,3,3,6</sub> |  | 0.8 | 0.1 | 0.9 | 14.6 |
| Ousmane Dieng | 91% | 24.4<br><sub>17,16,27,18,24</sub> | 9.3<br><sub>2,4,12,2,9</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>1,2,5,1,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.9<br><sub>5,4,4,2,7</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.0<br><sub>0,0,2,0,1</sub> | 0.5<br><sub>o 66% · u 34%</sub> | 0.7 | 0.3 | 1.5 | 17.3 |
| Nate Ament | 99% | 24.1<br><sub>23,32,-,-,-</sub> | 8.3<br><sub>4,19,-,-,-</sub> | 8.5 · 9.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>4,4,-,-,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,0,-,-,-</sub> |  | 0.8<br><sub>0,3,-,-,-</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.6 | 0.3 | 1.3 | 13.5 |
| Kasparas Jakucionis | 86% | 19.7<br><sub>-,-,-,19,14</sub> | 8.6<br><sub>-,-,-,8,1</sub> |  | 2.9<br><sub>-,-,-,3,4</sub> |  | 3.1<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,0</sub> |  | 0.7 | 0.2 | 1.4 | 14.6 |
| Jericho Sims | 52% | 16.3<br><sub>12,3,21,-,-</sub> | 3.7<br><sub>2,0,4,-,-</sub> |  | 4.3<br><sub>6,0,7,-,-</sub> |  | 1.2<br><sub>1,0,3,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.3 | 0.2 | 0.8 | 9.3 |
| Cormac Ryan | 64% | 16.3<br><sub>5,-,7,-,14</sub> | 7.2<br><sub>6,-,7,-,5</sub> |  | 2.1<br><sub>2,-,0,-,2</sub> |  | 1.2<br><sub>1,-,0,-,1</sub> |  | 1.0<br><sub>2,-,2,-,1</sub> |  | 0.6 | 0.2 | 0.9 | 10.6 |
| Kam Jones | 43% | 14.5<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.1 | 1.0 | 8.4 |
| Bogoljub Markovic | 30% | 9.3<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.1 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 100% | 34.1<br><sub>40,36,28,36,32</sub> | 23.6<br><sub>17,23,21,15,16</sub> | 22.5 · 22.5<br><sub>o 49% · u 51%</sub> | 5.8<br><sub>6,6,2,4,4</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 8.7<br><sub>6,14,8,10,9</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>1,3,0,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 3.3 | 38.1 |
| Julian Champagnie | 100% | 32.9<br><sub>30,32,31,31,33</sub> | 14.2<br><sub>2,6,6,14,24</sub> | 14.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.3<br><sub>4,4,7,5,9</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>0,2,2,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.9<br><sub>0,1,2,4,4</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.6 | 1.1 | 22.8 |
| Carter Bryant | 100% | 32.6<br><sub>31,26,28,20,30</sub> | 11.1<br><sub>6,5,10,3,5</sub> | 8.5 · 8.5<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>6,3,2,0,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,3,0,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,1,2,1,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.8 | 1.4 | 19.2 |
| Dylan Harper | 100% | 32.3<br><sub>-,-,32,32,34</sub> | 22.8<br><sub>-,-,17,25,13</sub> | 24.5 · 23.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>-,-,4,3,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 5.7<br><sub>-,-,7,4,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.3<br><sub>-,-,1,1,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.2 | 2.1 | 33.9 |
| Tobias Harris | 98% | 26.0<br><sub>15,22,-,23,-</sub> | 15.0<br><sub>6,11,-,10,-</sub> | 13.5 · 13.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>4,6,-,12,-</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>1,2,-,1,-</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1<br><sub>1,1,-,0,-</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.2 | 0.5 | 1.4 | 23.4 |
| Harrison Barnes | 76% | 24.6<br><sub>19,13,14,-,20</sub> | 9.7<br><sub>4,4,0,-,3</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>2,2,0,-,1</sub> |  | 1.7<br><sub>1,1,0,-,1</sub> |  | 1.5<br><sub>0,1,0,-,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 0.6 | 14.4 |
| Luke Kornet | 100% | 23.5<br><sub>11,-,-,12,13</sub> | 6.8<br><sub>0,-,-,4,0</sub> | 7.5 · 7.5<br><sub>o 46% · u 54%</sub> | 6.7<br><sub>0,-,-,4,3</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.8<br><sub>1,-,-,0,0</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.9 | 0.7 | 15.4 |
| Jordan McLaughlin | 91% | 19.2<br><sub>15,15,17,12,8</sub> | 6.1<br><sub>1,5,4,0,0</sub> |  | 3.0<br><sub>2,1,6,2,3</sub> |  | 2.5<br><sub>3,4,2,0,1</sub> |  | 0.6<br><sub>0,1,0,0,0</sub> |  | 1.3 | 0.2 | 0.7 | 11.6 |
| Ja'Kobi Gillespie | 84% | 15.6<br><sub>24,11,11,3,4</sub> | 5.5<br><sub>17,0,3,0,0</sub> |  | 1.6<br><sub>1,1,0,0,0</sub> |  | 1.2<br><sub>2,2,0,0,0</sub> |  | 0.9<br><sub>5,0,1,0,0</sub> |  | 0.8 | 0.2 | 0.4 | 8.3 |
| Tarris Reed Jr. | 88% | 15.5<br><sub>3,18,20,2,1</sub> | 4.7<br><sub>0,8,6,0,0</sub> |  | 6.0<br><sub>1,4,8,0,1</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.8 | 11.3 |
| David Jones Garcia | 58% | 10.2<br><sub>-,-,2,-,1</sub> | 3.9<br><sub>-,-,0,-,0</sub> |  | 2.0<br><sub>-,-,1,-,0</sub> |  | 1.4<br><sub>-,-,0,-,0</sub> |  | 0.3<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.2 | 0.5 | 7.3 |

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
| Jake LaRavia | 99% | 28.6<br><sub>24,29,28,34,37</sub> | 7.9<br><sub>2,15,6,11,13</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,8,4,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>3,3,4,3,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 1.4 | 0.6 | 0.9 | 14.7 |
| Ziaire Williams | 99% | 21.6<br><sub>21,17,13,20,32</sub> | 7.2<br><sub>5,4,3,3,14</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,3,3,1,6</sub> |  | 1.2<br><sub>0,3,0,0,3</sub> |  | 1.1<br><sub>1,0,1,1,3</sub> |  | 1.0 | 0.3 | 0.7 | 11.2 |
| Collin Sexton | 99% | 17.7<br><sub>20,18,11,17,23</sub> | 9.8<br><sub>16,9,6,8,14</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>3,1,1,3,2</sub> |  | 2.0<br><sub>2,4,1,2,4</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0<br><sub>1,3,0,1,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.2 | 1.4 | 13.8 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>17,22,17,9,19</sub> | 6.3<br><sub>10,9,4,0,6</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>1,3,0,2,6</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,1,3,1,2</sub> |  | 0.7<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 60% · u 40%</sub> | 0.6 | 0.4 | 0.5 | 11.1 |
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
