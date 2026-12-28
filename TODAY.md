# NBA model · Sun 27 Dec 2026 (US date)

Updated **Mon 28 Dec, 12:23 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-27/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LAL to win | MEM @ LAL | draftkings | 2.04 | 1.82 | 1.87 | 53.6% | 54.8% | 54.8% | +11.9% | +9.3% | 2.0% |
| Cameron Boozer PTS under 12.5 | MEM @ LAL | pointsbetau | 1.95 | 1.85 | 1.53 | 65.3% | 50.9% | 54.1% | +5.7% | +27.5% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yanic Konan Niederhauser REB over 9.5 (10+) | PHI @ LAC | draftkings | 10.70 | 8.82 | 4.93 | 20.3% | 8.7% | 11.3% | +21.3% | +116.8% | 0.5% |
| Yanic Konan Niederhauser REB over 11.5 (12+) | PHI @ LAC | draftkings | 23.00 | 19.23 | 10.98 | 9.1% | 4.1% | 5.2% | +19.7% | +109.5% | 0.2% |
| Jonathan Kuminga AST over 5.5 (6+) | MIN @ GSW | draftkings | 16.40 | 14.75 | 9.53 | 10.5% | 5.7% | 6.8% | +11.2% | +72.0% | 0.2% |
| LAC to win | PHI @ LAC | draftkings | 4.59 | 4.19 | 3.56 | 28.1% | 23.9% | 23.9% | +9.6% | +29.1% | 0.7% |
| Jonathan Kuminga AST over 3.5 (4+) | MIN @ GSW | draftkings | 4.13 | 3.85 | 2.67 | 37.5% | 22.6% | 26.0% | +7.3% | +54.8% | 0.6% |
| Max Strus PRA over 29.5 (30+) | PHI @ LAC | draftkings | 9.30 | 8.70 | 6.08 | 16.5% | 10.1% | 11.5% | +6.9% | +53.1% | 0.2% |
| Brook Lopez AST over 3.5 (4+) | PHI @ LAC | draftkings | 8.00 | 7.54 | 5.36 | 18.7% | 11.7% | 13.3% | +6.1% | +49.3% | 0.2% |
| Rudy Gobert PRA over 34.5 (35+) | MIN @ GSW | draftkings | 8.80 | 8.38 | 6.09 | 16.4% | 10.6% | 11.9% | +5.0% | +44.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid PR over 29.5 (30+) | PHI @ LAC | draftkings | 3.29 | Joel Embiid | void | 44.9% | +5.6% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes PRA under 28.5 | MEM @ LAL | draftkings | 1.93 | 1.80 | 1.26 | 79.2% | 48.5% | 55.5% | +6.8% | +52.5% | 1.8% |
| Quentin Grimes PTS under 20.5 | MEM @ LAL | draftkings | 1.92 | 1.80 | 1.26 | 79.1% | 48.7% | 55.6% | +6.6% | +51.7% | 1.8% |
| Quentin Grimes PR under 24.5 | MEM @ LAL | draftkings | 1.88 | 1.77 | 1.26 | 79.7% | 49.8% | 56.5% | +6.1% | +49.6% | 1.8% |
| Yanic Konan Niederhauser REB over 5.5 (6+) | PHI @ LAC | draftkings | 2.33 | 2.21 | 1.58 | 63.2% | 40.1% | 45.3% | +5.6% | +47.2% | 1.1% |
| Quentin Grimes PA under 25.5 | MEM @ LAL | draftkings | 1.79 | 1.70 | 1.22 | 81.8% | 52.1% | 58.8% | +5.5% | +46.8% | 1.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ GSW | Mon 28 Dec 12:30 | 112.7–115.7 | MIN 42% | 2.39 / 1.72 | GSW -3.5 | 228.5 | GSW -1.5 covers 55%; o229.5 47% |
| PHI @ LAC | Mon 28 Dec 13:00 | 112.4–104.6 | PHI 71% | 1.41 / 3.41 | LAC +7.5 | 216.5 | LAC +10.5 covers 58%; o220.5 42% |
| MEM @ LAL | Mon 28 Dec 13:00 | 112.6–113.4 | MEM 47% | 2.11 / 1.90 | LAL -1.5 | 225.5 | LAL +1.5 covers 56%; o220.5 61% |

### MIN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| LaMelo Ball PTS over 19.5 (20+) | MIN @ GSW | tab | 1.85 | 1.79 | 1.68 | 59.7% | 54.7% | 55.8% | +3.1% | +10.2% | 0.9% |
| Ayo Dosunmu PTS over 18.5 (19+) | MIN @ GSW | sportsbet | 2.00 | 1.98 | 1.91 | 52.3% | 50.1% | 50.6% | +1.2% | +4.6% | 0.3% |
| Rudy Gobert PTS over 10.5 (11+) | MIN @ GSW | draftkings | 1.92 | 1.91 | 1.74 | 57.6% | 50.8% | 52.3% | +0.4% | +10.5% | 0.1% |
| Jaden McDaniels PTS over 18.5 (19+) | MIN @ GSW | pointsbetau | 2.05 | 2.04 | 2.06 | 48.6% | 49.0% | 48.9% | +0.2% | -0.3% | 0.1% |
| Rudy Gobert AST over 2.5 (3+) | MIN @ GSW | draftkings | 2.34 | 2.34 | 1.92 | 52.2% | 40.0% | 42.8% | +0.1% | +22.2% | 0.0% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 100% | 36.8<br><sub>39,39,32,36,36</sub> | 19.2<br><sub>15,24,13,9,22</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.9 | 2.4 | 30.1 |
| Ayo Dosunmu | 100% | 36.4<br><sub>42,39,24,36,35</sub> | 20.1<br><sub>28,16,7,14,18</sub> | 18.5 · 18.5<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.6<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.4 | 0.4 | 2.3 | 29.1 |
| Jonathan Kuminga | 100% | 34.7<br><sub>34,37,29,37,-</sub> | 17.0<br><sub>18,20,7,23,-</sub> | 15.5 · –<br><sub>o 54% · u 46%</sub> | 6.1<br><sub>5,7,6,8,-</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>2,1,3,2,-</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>3,3,0,2,-</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.6 | 2.4 | 26.2 |
| LaMelo Ball | 100% | 34.5<br><sub>39,32,35,31,35</sub> | 22.7<br><sub>22,28,39,11,21</sub> | 21.5 · 21.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 7.9<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>5,2,6,1,3</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 1.5 | 0.2 | 3.6 | 35.7 |
| Rudy Gobert | 100% | 34.3<br><sub>18,40,36,40,33</sub> | 12.1<br><sub>5,13,13,23,10</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 12.1<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 27.0 |
| Trey Lyles | 99% | 25.7<br><sub>26,17,22,20,27</sub> | 9.4<br><sub>21,2,7,8,9</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>7,4,5,3,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.7<br><sub>2,4,1,0,3</sub> |  | 1.4<br><sub>4,0,1,2,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.4 | 0.9 | 16.9 |
| Zyon Pullin | 96% | 21.7<br><sub>18,3,19,5,24</sub> | 8.1<br><sub>2,0,7,0,9</sub> |  | 2.4<br><sub>2,0,1,2,1</sub> |  | 3.2<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 13.7 |
| Johni Broome | 80% | 9.0<br><sub>5,3,2,-,10</sub> | 2.5<br><sub>2,0,0,-,2</sub> |  | 2.7<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.7 |
| Cody Williams | 30% | 7.9<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.1 |
| Isaiah Evans | 25% | 6.8<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.9 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 33.2<br><sub>37,34,33,37,34</sub> | 16.0<br><sub>14,15,29,24,16</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 3.9<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.3 | 1.6 | 24.8 |
| Yaxel Lendeborg | 100% | 32.1<br><sub>29,34,33,34,36</sub> | 16.5<br><sub>6,26,13,9,15</sub> | 16.5 · 17.5<br><sub>o 49% · u 51%</sub> | 6.7<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.4<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.8 | 2.6 | 27.7 |
| Stephen Curry | 100% | 30.0<br><sub>34,31,-,31,30</sub> | 27.2<br><sub>19,31,-,32,23</sub> | 26.5 · 25.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.2<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.3<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.4 | 2.5 | 35.3 |
| Gui Santos | 100% | 25.0<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.5 | 16.8 |
| Draymond Green | 100% | 24.9<br><sub>-,-,-,31,20</sub> | 5.8<br><sub>-,-,-,4,3</sub> | 5.5 · 5.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.1 |
| Brandon Williams | 98% | 17.1<br><sub>18,19,16,16,20</sub> | 11.1<br><sub>12,11,4,17,9</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.4 | 15.5 |
| Al Horford | 99% | 16.4<br><sub>22,18,-,13,24</sub> | 5.1<br><sub>9,2,-,0,12</sub> |  | 3.5<br><sub>6,3,-,1,7</sub> |  | 1.7<br><sub>4,1,-,0,2</sub> |  | 0.7<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.4 |
| Will Richard | 88% | 15.4<br><sub>13,16,25,11,14</sub> | 4.5<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.4<br><sub>4,1,1,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Charles Bassey | 99% | 14.8<br><sub>24,29,30,16,5</sub> | 6.8<br><sub>8,13,13,12,2</sub> |  | 5.4<br><sub>4,13,13,5,2</sub> |  | 0.9<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.9 | 13.1 |
| Gary Payton II | 98% | 14.8<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.9 | 0.2 | 0.7 | 9.9 |
| Georges Niang | 99% | 12.8<br><sub>14,17,15,16,12</sub> | 5.0<br><sub>2,2,11,5,7</sub> |  | 1.7<br><sub>1,1,2,4,0</sub> |  | 0.9<br><sub>3,3,3,2,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 7.6 |
| LJ Cryer | 47% | 8.6<br><sub>-,-,15,-,-</sub> | 4.3<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.9 |
| Graham Ike | 58% | 6.9<br><sub>-,-,18,-,-</sub> | 2.7<br><sub>-,-,4,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |
| Malevy Leons | 38% | 6.1<br><sub>-,-,14,-,-</sub> | 1.8<br><sub>-,-,2,-,-</sub> |  | 1.1<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.4 |

</details>


### PHI @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Brandon Ingram (LAC), Isaiah Jackson (LAC), Baba Miller (LAC), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus PTS over 10.5 (11+) | PHI @ LAC | draftkings | 2.01 | 1.93 | 1.64 | 61.0% | 49.0% | 51.7% | +3.9% | +22.5% | 1.0% |
| Kobe Sanders PTS over 9.5 (10+) | PHI @ LAC | pointsbetau | 1.90 | 1.86 | 1.55 | 64.3% | 50.7% | 53.8% | +2.2% | +22.3% | 0.6% |
| Brook Lopez PTS over 11.5 (12+) | PHI @ LAC | sportsbet | 1.92 | 1.90 | 1.62 | 61.8% | 50.1% | 52.8% | +1.1% | +18.5% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–104.6 | PHI 71% | 1.41 / 3.41 | LAC +7.5 | 216.5 | LAC +10.5 covers 58%; o220.5 42% |
| Expected (weighted by chance each plays) | 113.5–105.2 | PHI 72% | 1.39 / 3.56 | LAC +8.5 | 218.5 | LAC +10.5 covers 56%; o220.5 46% |
| if Joel Embiid plays | 114.3–105.7 | PHI 73% | 1.38 / 3.67 | LAC +8.5 | 219.5 | LAC +10.5 covers 55%; o220.5 49% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid (PHI) | Questionable | 55% | 30.1 | 21.3 | 8.0 | 4.5 | 0.8 | 0.8 | 1.0 | 2.9 | 33.8 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.3<br><sub>31,33,36,31,37</sub> | 26.5<br><sub>15,31,18,17,29</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.5 | 36.2 |
| VJ Edgecombe | 99% | 35.1<br><sub>34,40,37,29,31</sub> | 16.0<br><sub>5,16,9,7,21</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 5.5<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.6 | 0.4 | 1.9 | 27.0 |
| Jaylen Brown | 99% | 31.9<br><sub>-,25,32,31,26</sub> | 22.7<br><sub>-,6,25,20,12</sub> | 21.5 · 22.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.9 | 32.6 |
| Dean Wade | 91% | 25.9<br><sub>-,23,21,23,22</sub> | 4.6<br><sub>-,3,6,6,5</sub> | 5.5 · 5.5<br><sub>o 43% · u 57%</sub> | 4.6<br><sub>-,5,1,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>-,4,1,2,3</sub> |  | 0.6<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 28% · u 72%</sub> | 0.8 | 0.3 | 0.5 | 11.1 |
| Kentavious Caldwell-Pope | 99% | 22.6<br><sub>25,16,22,20,17</sub> | 6.0<br><sub>6,0,3,5,6</sub> | – · 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>2,1,3,4,3</sub> |  | 1.6<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> |  | 0.9 | 0.2 | 0.7 | 9.9 |
| Dominick Barlow | 91% | 21.7<br><sub>14,18,14,13,23</sub> | 7.8<br><sub>6,2,4,4,10</sub> |  | 4.8<br><sub>2,4,2,1,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 0.8 | 13.6 |
| Anfernee Simons | 99% | 21.3<br><sub>20,12,14,26,18</sub> | 10.1<br><sub>8,2,5,12,9</sub> |  | 1.7<br><sub>1,1,0,2,1</sub> |  | 1.6<br><sub>1,0,0,2,4</sub> |  | 1.7<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.5 |
| Adem Bona | 99% | 18.6<br><sub>14,4,25,19,17</sub> | 5.2<br><sub>2,0,4,8,4</sub> |  | 5.0<br><sub>3,0,3,5,2</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 11.1 |
| Jabari Walker | 98% | 14.4<br><sub>9,-,6,20,5</sub> | 5.4<br><sub>3,-,1,9,0</sub> |  | 3.9<br><sub>1,-,1,1,3</sub> |  | 0.8<br><sub>0,-,0,0,1</sub> |  | 0.4<br><sub>1,-,0,2,0</sub> |  | 0.5 | 0.1 | 0.6 | 10.1 |
| Justin Edwards | 66% | 11.9<br><sub>12,-,-,7,4</sub> | 4.9<br><sub>6,-,-,5,0</sub> |  | 1.6<br><sub>0,-,-,2,1</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Tacko Fall | 71% | 8.9<br><sub>2,-,-,8,4</sub> | 3.1<br><sub>0,-,-,2,6</sub> |  | 2.6<br><sub>0,-,-,0,3</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.7 | 0.6 | 6.0 |
| Labaron Philon Jr. | 67% | 8.9<br><sub>14,-,-,7,4</sub> | 3.8<br><sub>7,-,-,0,0</sub> |  | 1.0<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>2,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Rayan Rupert | 58% | 8.4<br><sub>-,-,-,5,-</sub> | 3.0<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.5 |
| Caleb Love | 63% | 7.1<br><sub>9,-,-,-,-</sub> | 2.7<br><sub>3,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keaton Wagler | 99% | 30.2<br><sub>24,28,31,-,17</sub> | 16.6<br><sub>20,9,7,-,7</sub> | 15.5 · 14.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.8 | 0.2 | 2.4 | 25.1 |
| Max Strus | 99% | 30.0<br><sub>26,36,20,37,20</sub> | 12.8<br><sub>8,25,5,18,5</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,2,1,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.1 | 1.9 | 22.1 |
| Aaron Gordon | 99% | 29.9<br><sub>-,-,23,32,22</sub> | 15.7<br><sub>-,-,13,19,10</sub> | 14.5 · 13.5<br><sub>o 54% · u 46%</sub> | 5.7<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,-,1,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 1.7 | 25.0 |
| Kobe Sanders | 96% | 29.0<br><sub>26,29,19,26,18</sub> | 12.2<br><sub>6,9,4,16,4</sub> | 9.5 · 9.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,0,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>0,2,2,0,2</sub> |  | 1.9<br><sub>0,1,0,4,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 1.8 | 18.1 |
| Jalen Pickett | 63% | 28.5<br><sub>12,-,23,17,25</sub> | 11.2<br><sub>8,-,5,6,7</sub> |  | 3.3<br><sub>1,-,0,0,3</sub> |  | 5.7<br><sub>3,-,5,5,7</sub> |  | 1.6<br><sub>2,-,1,0,2</sub> |  | 0.8 | 0.2 | 1.7 | 20.1 |
| Gradey Dick | 80% | 26.5<br><sub>18,17,19,13,20</sub> | 11.7<br><sub>5,5,2,5,7</sub> |  | 5.4<br><sub>0,6,11,3,6</sub> |  | 2.1<br><sub>0,2,3,3,2</sub> |  | 1.2<br><sub>1,1,0,1,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.2 |
| Brook Lopez | 99% | 26.0<br><sub>18,28,20,22,22</sub> | 14.4<br><sub>9,21,12,18,14</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 1.0 | 1.3 | 21.8 |
| Yanic Konan Niederhauser | 91% | 23.9<br><sub>20,-,20,15,14</sub> | 9.7<br><sub>9,-,10,8,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 17.7 |
| Cam Christie | 67% | 19.4<br><sub>15,-,9,6,9</sub> | 7.6<br><sub>7,-,11,0,2</sub> |  | 2.7<br><sub>1,-,3,0,1</sub> |  | 1.7<br><sub>2,-,1,1,1</sub> |  | 0.8<br><sub>1,-,3,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 12.0 |
| Zeke Nnaji | 52% | 17.4<br><sub>-,-,-,-,7</sub> | 6.2<br><sub>-,-,-,-,2</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 10.7 |
| Nick Martinelli | 58% | 16.8<br><sub>11,-,9,-,7</sub> | 6.6<br><sub>4,-,6,-,6</sub> |  | 4.4<br><sub>5,-,1,-,2</sub> |  | 1.4<br><sub>3,-,0,-,0</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 12.4 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus (LAC) | 99% | 30.2<br><sub>26,36,20,37,20</sub> | 12.8<br><sub>8,25,5,18,5</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,2,1,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,7,1,4,0</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 0.7 | 0.1 | 1.9 | 22.2 |
| Keaton Wagler (LAC) | 99% | 30.1<br><sub>24,28,31,-,17</sub> | 16.7<br><sub>20,9,7,-,7</sub> | 15.5 · 14.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.2 | 2.4 | 25.1 |
| Aaron Gordon (LAC) | 99% | 29.8<br><sub>-,-,23,32,22</sub> | 15.7<br><sub>-,-,13,19,10</sub> | 14.5 · 13.5<br><sub>o 54% · u 46%</sub> | 5.7<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>-,-,1,5,3</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.4 | 1.7 | 25.0 |
| Kobe Sanders (LAC) | 96% | 28.9<br><sub>26,29,19,26,18</sub> | 12.2<br><sub>6,9,4,16,4</sub> | 9.5 · 9.5<br><sub>o 54% · u 46%</sub> | 3.3<br><sub>2,0,1,4,2</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>0,2,2,0,2</sub> |  | 1.9<br><sub>0,1,0,4,1</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.2 | 1.8 | 18.1 |
| Jalen Pickett (LAC) | 63% | 28.5<br><sub>12,-,23,17,25</sub> | 11.1<br><sub>8,-,5,6,7</sub> |  | 3.3<br><sub>1,-,0,0,3</sub> |  | 5.7<br><sub>3,-,5,5,7</sub> |  | 1.6<br><sub>2,-,1,0,2</sub> |  | 0.8 | 0.2 | 1.7 | 20.1 |
| Gradey Dick (LAC) | 80% | 26.6<br><sub>18,17,19,13,20</sub> | 11.8<br><sub>5,5,2,5,7</sub> |  | 5.4<br><sub>0,6,11,3,6</sub> |  | 2.1<br><sub>0,2,3,3,2</sub> |  | 1.2<br><sub>1,1,0,1,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.4 |
| Brook Lopez (LAC) | 99% | 26.0<br><sub>18,28,20,22,22</sub> | 14.4<br><sub>9,21,12,18,14</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 5.3<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,1,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.6 | 1.0 | 1.3 | 21.9 |
| Yanic Konan Niederhauser (LAC) | 91% | 23.8<br><sub>20,-,20,15,14</sub> | 9.7<br><sub>9,-,10,8,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 6.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.1<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 17.6 |
| Cam Christie (LAC) | 67% | 19.5<br><sub>15,-,9,6,9</sub> | 7.7<br><sub>7,-,11,0,2</sub> |  | 2.8<br><sub>1,-,3,0,1</sub> |  | 1.7<br><sub>2,-,1,1,1</sub> |  | 0.8<br><sub>1,-,3,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 12.2 |
| Zeke Nnaji (LAC) | 52% | 17.5<br><sub>-,-,-,-,7</sub> | 6.3<br><sub>-,-,-,-,2</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 10.9 |
| Nick Martinelli (LAC) | 58% | 16.9<br><sub>11,-,9,-,7</sub> | 6.6<br><sub>4,-,6,-,6</sub> |  | 4.5<br><sub>5,-,1,-,2</sub> |  | 1.4<br><sub>3,-,0,-,0</sub> |  | 0.6<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 12.4 |
| Tyrese Maxey (PHI) | 98% | 34.9<br><sub>31,33,36,31,37</sub> | 23.2<br><sub>15,31,18,17,29</sub> | 25.5 · 25.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.3 | 0.5 | 2.1 | 31.9 |
| VJ Edgecombe (PHI) | 99% | 33.0<br><sub>34,40,37,29,31</sub> | 13.2<br><sub>5,16,9,7,21</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.7<br><sub>4,4,5,3,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.5 | 0.4 | 1.5 | 23.0 |
| Jaylen Brown (PHI) | 99% | 30.4<br><sub>-,25,32,31,26</sub> | 19.9<br><sub>-,6,25,20,12</sub> | 21.5 · 22.5<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.5 | 28.6 |
| Joel Embiid (PHI) | 100% | 30.1<br><sub>29,31,-,-,-</sub> | 21.3<br><sub>26,30,-,-,-</sub> | 17.5 · 17.5 | 8.0<br><sub>9,3,-,-,-</sub> | 6.5 | 4.5<br><sub>4,1,-,-,-</sub> | 3.5 | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.8 | 1.0 | 2.9 | 33.8 |
| Dean Wade (PHI) | 91% | 22.0<br><sub>-,23,21,23,22</sub> | 3.8<br><sub>-,3,6,6,5</sub> | 5.5 · 5.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>-,5,1,5,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 28% · u 72%</sub> | 0.7 | 0.3 | 0.5 | 9.1 |
| Kentavious Caldwell-Pope (PHI) | 99% | 19.9<br><sub>25,16,22,20,17</sub> | 5.0<br><sub>6,0,3,5,6</sub> | – · 5.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>2,1,3,4,3</sub> |  | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> |  | 0.8 | 0.2 | 0.6 | 8.4 |
| Dominick Barlow (PHI) | 91% | 19.5<br><sub>14,18,14,13,23</sub> | 6.9<br><sub>6,2,4,4,10</sub> |  | 4.2<br><sub>2,4,2,1,4</sub> |  | 0.8<br><sub>0,0,0,0,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.7 | 0.7 | 11.9 |
| Anfernee Simons (PHI) | 99% | 19.0<br><sub>20,12,14,26,18</sub> | 8.2<br><sub>8,2,5,12,9</sub> |  | 1.6<br><sub>1,1,0,2,1</sub> |  | 1.4<br><sub>1,0,0,2,4</sub> |  | 1.4<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.6 | 11.2 |
| Adem Bona (PHI) | 99% | 14.2<br><sub>14,4,25,19,17</sub> | 3.8<br><sub>2,0,4,8,4</sub> |  | 3.7<br><sub>3,0,3,5,2</sub> |  | 0.6<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.7 | 0.7 | 8.2 |
| Jabari Walker (PHI) | 98% | 11.3<br><sub>9,-,6,20,5</sub> | 4.0<br><sub>3,-,1,9,0</sub> |  | 3.0<br><sub>1,-,1,1,3</sub> |  | 0.6<br><sub>0,-,0,0,1</sub> |  | 0.3<br><sub>1,-,0,2,0</sub> |  | 0.3 | 0.1 | 0.4 | 7.6 |
| Justin Edwards (PHI) | 66% | 8.0<br><sub>12,-,-,7,4</sub> | 3.2<br><sub>6,-,-,5,0</sub> |  | 1.1<br><sub>0,-,-,2,1</sub> |  | 0.5<br><sub>1,-,-,1,0</sub> |  | 0.3<br><sub>2,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.8 |
| Labaron Philon Jr. (PHI) | 67% | 6.8<br><sub>14,-,-,7,4</sub> | 2.9<br><sub>7,-,-,0,0</sub> |  | 0.8<br><sub>0,-,-,0,0</sub> |  | 0.9<br><sub>2,-,-,2,1</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |
| Rayan Rupert (PHI) | 58% | 6.8<br><sub>-,-,-,5,-</sub> | 2.5<br><sub>-,-,-,2,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.6<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.1 | 0.4 | 4.5 |
| Tacko Fall (PHI) | 71% | 6.4<br><sub>2,-,-,8,4</sub> | 2.3<br><sub>0,-,-,2,6</sub> |  | 1.8<br><sub>0,-,-,0,3</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.5 | 0.4 | 4.4 |
| Caleb Love (PHI) | 63% | 5.8<br><sub>9,-,-,-,-</sub> | 2.4<br><sub>3,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.5 |

</details>


### MEM @ LAL
Out: Luka Doncic (LAL), GG Jackson (MEM), Ty Jerome (MEM), Kris Murray (MEM)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cameron Boozer PTS under 12.5 | MEM @ LAL | pointsbetau | 1.95 | 1.85 | 1.53 | 65.3% | 50.9% | 54.1% | +5.7% | +27.5% | 1.5% |
| Jake LaRavia PTS under 7.5 | MEM @ LAL | pointsbetau | 2.05 | 2.01 | 2.13 | 47.0% | 50.5% | 49.7% | +1.9% | -3.6% | 0.5% |
| Ziaire Williams PTS under 7.5 | MEM @ LAL | tab | 1.95 | 1.95 | 2.11 | 47.4% | 52.4% | 51.3% | +0.1% | -7.5% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.6–113.4 | MEM 47% | 2.11 / 1.90 | LAL -1.5 | 225.5 | LAL +1.5 covers 56%; o220.5 61% |
| Expected (weighted by chance each plays) | 112.6–113.7 | MEM 46% | 2.15 / 1.87 | LAL -1.5 | 226.5 | LAL +1.5 covers 57%; o220.5 62% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Lawson Lovering (MEM) | Day-To-Day | 70% | 6.8 | 1.9 | 1.6 | 0.3 | 0.0 | 0.2 | 0.2 | 0.4 | 3.9 | small |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 31.2<br><sub>27,36,34,32,31</sub> | 15.4<br><sub>25,11,14,21,20</sub> | 16.5 · 15.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.7<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.3 | 26.6 |
| Cedric Coward | 99% | 31.0<br><sub>24,36,31,25,28</sub> | 19.1<br><sub>11,31,18,24,15</sub> | 19.5 · 18.5<br><sub>o 49% · u 51%</sub> | 7.1<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.5 | 2.6 | 29.7 |
| Jaylen Wells | 99% | 23.8<br><sub>24,23,11,27,25</sub> | 9.3<br><sub>0,6,7,14,4</sub> | 8.5 · 8.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.7 | 13.5 |
| Cameron Boozer | 99% | 22.8<br><sub>-,-,20,21,20</sub> | 11.3<br><sub>-,-,11,9,11</sub> | 12.5 · 12.5<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 3.1<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.0<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 2.2 | 20.4 |
| Jerami Grant | 99% | 22.2<br><sub>21,20,26,20,19</sub> | 10.9<br><sub>12,9,9,19,7</sub> |  | 2.3<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.4<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.1 | 14.6 |
| Zach Edey | 98% | 19.4<br><sub>19,25,15,22,17</sub> | 7.9<br><sub>9,6,11,9,9</sub> | 8.5 · 8.5<br><sub>o 46% · u 54%</sub> | 6.5<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 49% · u 51%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.2 | 15.3 |
| Scotty Pippen Jr. | 98% | 19.2<br><sub>18,15,17,22,23</sub> | 9.1<br><sub>12,5,0,20,18</sub> |  | 2.5<br><sub>1,2,3,3,3</sub> |  | 2.9<br><sub>2,0,2,4,1</sub> |  | 1.0<br><sub>1,1,0,2,2</sub> |  | 1.2 | 0.3 | 1.7 | 14.5 |
| Javon Small | 99% | 18.3<br><sub>21,12,14,16,19</sub> | 8.0<br><sub>10,4,10,0,5</sub> |  | 2.6<br><sub>3,2,4,2,2</sub> |  | 3.8<br><sub>5,1,1,3,4</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.3 | 14.5 |
| Taylor Hendricks | 98% | 17.8<br><sub>22,11,12,15,19</sub> | 7.8<br><sub>13,2,3,10,23</sub> |  | 3.3<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.4 | 0.8 | 11.9 |
| Isaiah Stewart | 99% | 16.3<br><sub>21,22,21,12,12</sub> | 7.7<br><sub>3,14,12,9,4</sub> | 8.5 · 9.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.8 | 0.9 | 11.8 |
| Olivier-Maxence Prosper | 72% | 12.0<br><sub>5,-,12,5,4</sub> | 5.4<br><sub>6,-,0,0,2</sub> |  | 2.0<br><sub>0,-,1,0,0</sub> |  | 0.6<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.1 | 0.5 | 8.0 |
| Jahmai Mashack | 91% | 11.9<br><sub>16,11,-,-,-</sub> | 2.6<br><sub>3,0,-,-,-</sub> |  | 1.5<br><sub>2,1,-,-,-</sub> |  | 1.4<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.3 | 0.7 | 5.5 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 37.0<br><sub>38,36,37,27,34</sub> | 27.9<br><sub>35,27,16,18,25</sub> | 27.5 · 27.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>7,4,2,3,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>8,8,6,4,6</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>6,4,0,1,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.5 | 3.5 | 38.7 |
| Walker Kessler | 99% | 32.2<br><sub>30,35,34,25,28</sub> | 13.1<br><sub>12,12,17,5,7</sub> | 12.5 · 11.5<br><sub>o 49% · u 51%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.9 |
| Quentin Grimes | 99% | 31.3<br><sub>31,37,20,22,32</sub> | 15.4<br><sub>9,25,3,4,18</sub> | 20.5 · 17.5<br><sub>o 44% · u 56%</sub> | 3.4<br><sub>2,3,3,4,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>3,7,0,2,5</sub> | 4.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>3,2,0,0,3</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 0.8 | 0.4 | 2.0 | 22.4 |
| Jake LaRavia | 99% | 28.2<br><sub>34,37,33,18,28</sub> | 8.3<br><sub>11,13,9,4,5</sub> | 8.5 · 7.5<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,2,5,3,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,1,1,0,1</sub> |  | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.2 | 14.8 |
| Matisse Thybulle | 99% | 24.3<br><sub>6,-,23,16,27</sub> | 7.4<br><sub>0,-,3,0,13</sub> | 7.5 · 6.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,-,1,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 2.2 | 0.8 | 1.0 | 11.4 |
| Ziaire Williams | 99% | 21.1<br><sub>20,32,23,18,19</sub> | 8.6<br><sub>3,14,5,16,4</sub> | 8.5 · 7.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,6,3,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.3 | 0.9 | 12.3 |
| Collin Sexton | 99% | 19.7<br><sub>17,23,12,13,20</sub> | 13.2<br><sub>8,14,10,10,14</sub> | 15.5 · 12.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>3,2,1,0,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 2.7<br><sub>2,4,1,1,5</sub> |  | 1.3<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.2 | 1.7 | 17.9 |
| Sandro Mamukelashvili | 99% | 17.0<br><sub>9,19,11,16,13</sub> | 7.5<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.2 |
| Jarred Vanderbilt | 80% | 12.3<br><sub>-,11,11,11,14</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Adou Thiero | 88% | 10.9<br><sub>19,-,-,16,9</sub> | 3.4<br><sub>11,-,-,3,0</sub> |  | 2.2<br><sub>1,-,-,6,1</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 6.2 |
| Carson Cooper | 35% | 9.6<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.6 | 7.5 |
| Jaden Hardy | 52% | 8.8<br><sub>-,-,-,6,6</sub> | 5.1<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.8 |
| Arthur Kaluma | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 35% | 7.7<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 2.9<br><sub>-,-,-,3,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Bronny James | 52% | 7.6<br><sub>-,-,-,9,6</sub> | 2.5<br><sub>-,-,-,0,7</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |
| Chris Manon | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-27/`._
