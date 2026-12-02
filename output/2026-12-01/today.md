# NBA model · Tue 01 Dec 2026 (US date)

Updated **Wed 02 Dec, 02:05 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-01/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIN to win | MIN @ POR | draftkings | 2.45 | 2.25 | 2.10 | 47.5% | 44.4% | 44.4% | +8.9% | +16.4% | 1.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday PR over 29.5 (30+) | MIN @ POR | draftkings | 11.40 | 9.51 | 5.31 | 18.8% | 8.2% | 10.5% | +19.9% | +114.6% | 0.5% |
| Ja Morant PTS over 34.5 (35+) | MIN @ POR | draftkings | 26.00 | 22.03 | 12.58 | 8.0% | 3.6% | 4.5% | +18.1% | +106.7% | 0.2% |
| Scoot Henderson AST over 5.5 (6+) | MIN @ POR | draftkings | 14.80 | 12.79 | 7.58 | 13.2% | 6.3% | 7.8% | +15.7% | +95.4% | 0.3% |
| Jrue Holiday PR over 34.5 (35+) | MIN @ POR | draftkings | 23.00 | 20.04 | 12.05 | 8.3% | 4.1% | 5.0% | +14.7% | +90.9% | 0.2% |
| Ja Morant PTS over 29.5 (30+) | MIN @ POR | draftkings | 11.60 | 10.14 | 6.12 | 16.4% | 8.1% | 9.9% | +14.4% | +89.7% | 0.3% |
| Jrue Holiday AST over 7.5 (8+) | MIN @ POR | draftkings | 9.20 | 8.13 | 5.00 | 20.0% | 10.2% | 12.3% | +13.2% | +83.9% | 0.4% |
| Draymond Green AST over 9.5 (10+) | UTA @ GSW | draftkings | 18.60 | 16.67 | 10.51 | 9.5% | 5.0% | 6.0% | +11.7% | +77.0% | 0.2% |
| Jrue Holiday AST over 9.5 (10+) | MIN @ POR | draftkings | 25.00 | 22.68 | 14.66 | 6.8% | 3.7% | 4.4% | +10.3% | +70.6% | 0.1% |
| Charles Bassey BLK over 2.5 (3+) | UTA @ GSW | draftkings | 9.10 | 8.46 | 5.75 | 17.4% | 10.3% | 11.8% | +7.6% | +58.2% | 0.2% |
| Ja Morant REB over 5.5 (6+) | MIN @ POR | draftkings | 8.20 | 7.63 | 5.21 | 19.2% | 11.4% | 13.1% | +7.4% | +57.4% | 0.3% |
| Keyonte George AST over 11.5 (12+) | UTA @ GSW | draftkings | 20.80 | 19.38 | 13.25 | 7.5% | 4.5% | 5.2% | +7.3% | +57.0% | 0.1% |
| Deni Avdija PTS over 39.5 (40+) | MIN @ POR | draftkings | 20.40 | 19.05 | 13.07 | 7.6% | 4.6% | 5.2% | +7.1% | +56.1% | 0.1% |
| Keyonte George AST over 9.5 (10+) | UTA @ GSW | draftkings | 8.30 | 7.75 | 5.32 | 18.8% | 11.3% | 12.9% | +7.1% | +56.0% | 0.2% |
| Donovan Clingan BLK over 4.5 (5+) | MIN @ POR | draftkings | 10.90 | 10.18 | 7.01 | 14.3% | 8.6% | 9.8% | +7.0% | +55.6% | 0.2% |
| Ja Morant PTS over 24.5 (25+) | MIN @ POR | draftkings | 4.89 | 4.59 | 3.19 | 31.4% | 19.1% | 21.8% | +6.5% | +53.4% | 0.4% |
| Deni Avdija PA over 44.5 (45+) | MIN @ POR | draftkings | 16.00 | 15.04 | 10.45 | 9.6% | 5.8% | 6.7% | +6.5% | +53.1% | 0.1% |
| Donovan Clingan AST over 5.5 (6+) | MIN @ POR | draftkings | 19.40 | 18.32 | 12.86 | 7.8% | 4.8% | 5.5% | +6.0% | +50.9% | 0.1% |
| Draymond Green AST over 7.5 (8+) | UTA @ GSW | draftkings | 6.48 | 6.13 | 4.33 | 23.1% | 14.4% | 16.3% | +5.7% | +49.8% | 0.3% |
| Donovan Clingan AST over 3.5 (4+) | MIN @ POR | draftkings | 4.70 | 4.46 | 3.17 | 31.6% | 19.9% | 22.4% | +5.4% | +48.4% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson AST over 3.5 (4+) | MIN @ POR | draftkings | 3.90 | 3.60 | 2.42 | 41.4% | 24.0% | 27.8% | +8.2% | +61.3% | 0.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| MIN @ POR | Wed 02 Dec 15:00 | 113.0–114.0 | MIN 48% | 2.10 / 1.91 | POR -1.5 | 226.5 | POR -4.5 covers 40%; o219.5 65% |
| UTA @ GSW | Wed 02 Dec 14:00 | 109.6–117.5 | UTA 29% | 3.46 / 1.41 | GSW -8.5 | 226.5 | GSW -4.5 covers 60%; o216.5 71% |

### MIN @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Chris Youngblood (POR), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Donovan Clingan AST over 2.5 (3+) | MIN @ POR | draftkings | 2.47 | 2.44 | 1.92 | 52.0% | 38.0% | 41.0% | +1.4% | +28.3% | 0.2% |
| Sidy Cissoko PRA over 14.5 (15+) | MIN @ POR | draftkings | 1.96 | 1.96 | 1.62 | 61.6% | 48.1% | 51.0% | +0.1% | +20.7% | 0.0% |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 36.3<br><sub>34,30,35,37,38</sub> | 21.3<br><sub>19,23,16,27,34</sub> | 18.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>2,3,3,4,6</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>2,5,4,8,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,4,4,4,4</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 2.8 | 30.3 |
| Jaden McDaniels | 99% | 35.2<br><sub>36,34,37,29,29</sub> | 18.6<br><sub>25,34,32,13,6</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 5.8<br><sub>5,10,10,8,3</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>4,6,5,2,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.5<br><sub>1,4,4,1,0</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.5 | 1.0 | 2.2 | 27.9 |
| Jonathan Kuminga | 91% | 33.6<br><sub>37,26,32,40,32</sub> | 16.0<br><sub>16,15,7,19,14</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>4,5,5,6,5</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>2,4,1,1,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>2,1,0,1,2</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.1 | 0.7 | 2.1 | 24.3 |
| Rudy Gobert | 99% | 31.7<br><sub>32,27,32,35,26</sub> | 10.9<br><sub>7,7,9,13,15</sub> | 9.5 · –<br><sub>o 50% · u 50%</sub> | 10.5<br><sub>11,6,7,5,11</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>2,3,0,6,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.3 | 1.5 | 23.6 |
| Terrence Shannon Jr. | 99% | 29.5<br><sub>26,24,20,30,30</sub> | 15.1<br><sub>15,17,8,14,12</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>5,1,2,6,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.3<br><sub>2,5,3,4,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>3,2,0,0,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.1 | 1.8 | 22.1 |
| Bones Hyland | 99% | 23.6<br><sub>16,16,17,28,24</sub> | 13.5<br><sub>7,14,9,16,15</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>0,2,1,4,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>4,6,2,4,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>1,4,1,4,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.0 | 0.4 | 1.8 | 19.8 |
| Trey Lyles | 99% | 21.9<br><sub>12,24,23,23,21</sub> | 7.1<br><sub>3,9,9,5,9</sub> | 6.5 · –<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>3,3,10,3,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,2,1,2,2</sub> |  | 0.9<br><sub>1,0,3,1,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.3 | 0.7 | 13.1 |
| Joan Beringer | 98% | 18.0<br><sub>16,19,16,13,22</sub> | 5.5<br><sub>0,0,4,2,4</sub> |  | 5.7<br><sub>4,4,5,4,6</sub> |  | 0.6<br><sub>0,0,1,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.6 | 0.7 | 11.8 |
| Zyon Pullin | 63% | 14.9<br><sub>-,2,-,5,19</sub> | 5.4<br><sub>-,4,-,0,7</sub> |  | 2.2<br><sub>-,2,-,0,4</sub> |  | 1.9<br><sub>-,1,-,0,3</sub> |  | 0.2<br><sub>-,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.5 |
| Cody Williams | 38% | 7.4<br><sub>-,2,-,-,-</sub> | 0.1<br><sub>-,0,-,-,-</sub> |  | 1.0<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Rocco Zikarsky | 35% | 7.3<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.6 | 0.4 | 5.1 |
| Isaiah Evans | 38% | 6.4<br><sub>-,2,-,-,-</sub> | 2.8<br><sub>-,2,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.3 |
| Johni Broome | 36% | 5.9<br><sub>-,2,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,1,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.0 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jrue Holiday | 99% | 34.4<br><sub>31,28,32,34,34</sub> | 17.8<br><sub>13,18,11,12,20</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 4.8<br><sub>9,2,6,4,3</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 5.4<br><sub>7,5,7,6,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>1,4,3,2,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.3 | 2.6 | 28.1 |
| Toumani Camara | 99% | 33.8<br><sub>35,29,31,31,33</sub> | 11.7<br><sub>6,5,8,20,6</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 4.9<br><sub>5,5,4,8,5</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>0,3,2,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>1,1,1,4,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.1 | 0.6 | 1.4 | 18.3 |
| Deni Avdija | 88% | 33.7<br><sub>36,30,36,37,15</sub> | 24.4<br><sub>20,31,33,26,7</sub> | 22.5 · –<br><sub>o 51% · u 49%</sub> | 6.9<br><sub>9,3,12,7,7</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 5.7<br><sub>5,7,7,7,0</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,5,5,0,0</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.6 | 3.7 | 37.0 |
| Sidy Cissoko | 99% | 33.2<br><sub>23,24,30,30,36</sub> | 10.2<br><sub>11,5,16,4,18</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>2,4,4,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.1<br><sub>1,0,2,2,0</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>3,1,4,0,2</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.7 | 1.3 | 16.7 |
| Donovan Clingan | 99% | 32.7<br><sub>31,29,21,31,36</sub> | 13.7<br><sub>22,15,5,10,11</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 12.9<br><sub>13,18,8,12,13</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>4,5,2,2,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>3,1,0,1,2</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 2.6 | 1.6 | 29.4 |
| Scoot Henderson | 99% | 32.4<br><sub>23,26,23,31,34</sub> | 17.0<br><sub>3,17,10,18,20</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>1,3,5,6,5</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 3.3<br><sub>1,3,1,7,4</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,1,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.3 | 2.5 | 24.0 |
| Ja Morant | 52% | 30.0<br><sub>-,-,-,-,28</sub> | 21.1<br><sub>-,-,-,-,24</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 3.7<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 6.7<br><sub>-,-,-,-,10</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 1.5<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.3 | 3.7 | 31.5 |
| Micah Potter | 63% | 15.0<br><sub>-,3,-,13,17</sub> | 6.2<br><sub>-,0,-,11,6</sub> |  | 4.0<br><sub>-,0,-,4,5</sub> |  | 0.8<br><sub>-,0,-,0,2</sub> |  | 0.7<br><sub>-,0,-,2,2</sub> |  | 0.3 | 0.3 | 0.7 | 11.1 |
| Jayson Kent | 67% | 14.0<br><sub>3,14,6,15,-</sub> | 4.6<br><sub>0,9,0,3,-</sub> |  | 1.9<br><sub>1,2,3,2,-</sub> |  | 0.6<br><sub>0,1,0,0,-</sub> |  | 0.6<br><sub>0,3,0,1,-</sub> |  | 0.5 | 0.1 | 0.5 | 7.1 |
| Branden Carlson | 84% | 11.2<br><sub>9,6,-,1,8</sub> | 3.1<br><sub>2,0,-,0,0</sub> |  | 2.5<br><sub>1,3,-,0,2</sub> |  | 0.5<br><sub>0,0,-,0,1</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.2 | 0.5 | 0.6 | 6.2 |
| John Tonje | 52% | 7.7<br><sub>-,3,-,1,-</sub> | 2.9<br><sub>-,2,-,0,-</sub> |  | 1.6<br><sub>-,0,-,0,-</sub> |  | 0.8<br><sub>-,1,-,0,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |

</details>


### UTA @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Jaren Jackson Jr. (UTA), Lauri Markkanen (UTA), Svi Mykhailiuk (UTA)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Yaxel Lendeborg PTS under 21.5 | UTA @ GSW | pointsbetau | 1.90 | 1.85 | 1.58 | 63.3% | 51.3% | 53.9% | +2.5% | +20.3% | 0.7% |
| Darryn Peterson PTS under 17.5 | UTA @ GSW | tab | 1.95 | 1.92 | 1.75 | 57.2% | 50.7% | 52.1% | +1.8% | +11.7% | 0.5% |
| Charles Bassey PTS under 11.5 | UTA @ GSW | betright | 1.95 | 1.94 | 1.68 | 59.4% | 49.3% | 51.5% | +0.5% | +16.0% | 0.1% |
| Brandon Williams PTS under 9.5 | UTA @ GSW | tab | 2.00 | 1.99 | 1.96 | 51.0% | 50.0% | 50.2% | +0.4% | +1.9% | 0.1% |
| Jaxson Hayes PTS over 6.5 (7+) | UTA @ GSW | sportsbet | 1.93 | 1.92 | 1.72 | 58.2% | 50.3% | 52.0% | +0.2% | +12.1% | 0.1% |
| Jusuf Nurkic PTS over 8.5 (9+) | UTA @ GSW | sportsbet | 1.91 | 1.91 | 1.65 | 60.6% | 50.1% | 52.4% | +0.0% | +15.6% | 0.0% |

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 100% | 36.0<br><sub>36,26,33,38,39</sub> | 22.5<br><sub>14,15,14,25,32</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>3,5,4,4,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>6,7,2,4,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 2.7<br><sub>0,2,2,5,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.2 | 3.5 | 33.6 |
| Darryn Peterson | 100% | 32.6<br><sub>32,25,29,34,33</sub> | 17.1<br><sub>20,6,13,20,19</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 4.7<br><sub>10,3,6,5,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>8,5,5,3,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.7<br><sub>0,0,0,1,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.2 | 0.5 | 2.5 | 26.3 |
| Ace Bailey | 100% | 32.5<br><sub>24,33,33,24,34</sub> | 15.2<br><sub>7,16,18,8,18</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,5,5,3,6</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>0,3,1,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.8 | 2.1 | 23.0 |
| Josh Green | 100% | 25.4<br><sub>29,23,19,24,29</sub> | 6.1<br><sub>8,0,8,0,6</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>4,1,2,3,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>0,0,1,1,2</sub> |  | 0.9<br><sub>2,0,2,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.9 | 0.2 | 0.9 | 10.1 |
| Jusuf Nurkic | 100% | 24.1<br><sub>-,-,-,18,21</sub> | 10.6<br><sub>-,-,-,5,10</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 9.6<br><sub>-,-,-,6,13</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>-,-,-,11,13</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>-,-,-,1,2</sub> |  | 1.1 | 0.6 | 2.1 | 25.4 |
| Brice Sensabaugh | 99% | 21.7<br><sub>26,17,17,20,26</sub> | 12.8<br><sub>18,10,6,12,12</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>3,3,4,4,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>1,2,1,3,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>5,2,0,2,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.7 | 0.2 | 1.7 | 18.3 |
| Jaxson Hayes | 91% | 20.7<br><sub>28,12,-,22,20</sub> | 8.0<br><sub>18,8,-,12,1</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 5.4<br><sub>14,3,-,5,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.2<br><sub>0,1,-,1,2</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.7 | 0.8 | 1.1 | 14.6 |
| Mo Bamba | 96% | 17.8<br><sub>20,23,29,-,4</sub> | 5.9<br><sub>2,6,6,-,2</sub> |  | 6.1<br><sub>2,10,7,-,2</sub> |  | 0.9<br><sub>0,1,2,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 1.1 | 0.8 | 12.9 |
| Josh Okogie | 98% | 16.6<br><sub>17,14,9,12,20</sub> | 4.5<br><sub>3,1,0,1,8</sub> |  | 2.5<br><sub>2,4,0,0,2</sub> |  | 0.9<br><sub>2,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 0.7 | 7.9 |
| Isaiah Collier | 52% | 15.0<br><sub>-,13,18,-,-</sub> | 6.5<br><sub>-,10,4,-,-</sub> |  | 2.1<br><sub>-,2,2,-,-</sub> |  | 4.0<br><sub>-,7,1,-,-</sub> |  | 0.3<br><sub>-,1,0,-,-</sub> |  | 0.7 | 0.2 | 1.4 | 12.6 |
| Kyle Filipowski | 72% | 14.8<br><sub>-,9,24,21,14</sub> | 7.6<br><sub>-,2,21,6,4</sub> |  | 4.7<br><sub>-,4,12,6,7</sub> |  | 2.0<br><sub>-,3,4,5,2</sub> |  | 0.5<br><sub>-,0,1,0,0</sub> |  | 0.6 | 0.3 | 1.2 | 14.2 |
| Cam Thomas | 3% | 14.3 | 8.8 |  | 1.4 |  | 1.8 |  | 0.7 |  | 0.5 | 0.1 | 1.2 | 12.0 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 100% | 32.3<br><sub>32,38,32,35,34</sub> | 17.9<br><sub>15,18,13,16,24</sub> | 17.5 · 16.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,7,2,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>2,2,6,4,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>0,4,3,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.3 | 1.6 | 26.8 |
| Yaxel Lendeborg | 100% | 31.8<br><sub>33,34,31,30,38</sub> | 19.7<br><sub>11,12,15,18,26</sub> | 21.5 · 21.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>8,8,8,7,8</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>7,3,2,2,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>1,1,0,1,3</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.8 | 2.7 | 30.8 |
| De'Anthony Melton | 100% | 26.2<br><sub>25,27,27,27,30</sub> | 12.8<br><sub>9,2,24,17,3</sub> | 11.5 · 11.5<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>1,3,4,7,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>5,7,7,3,9</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,0,8,5,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.6 | 0.5 | 1.8 | 20.7 |
| Draymond Green | 100% | 25.6<br><sub>-,27,26,27,26</sub> | 6.3<br><sub>-,9,6,3,6</sub> | 5.5 · 5.5<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,6,4,5,5</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>-,3,11,2,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 0.8<br><sub>-,3,2,0,2</sub> | 0.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 2.0 | 16.9 |
| Charles Bassey | 100% | 21.0<br><sub>25,26,22,23,23</sub> | 11.0<br><sub>16,13,10,12,17</sub> | 12.5 · 11.5<br><sub>o 49% · u 51%</sub> | 8.2<br><sub>13,9,7,5,12</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>1,3,1,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 1.4 | 20.4 |
| Gui Santos | 98% | 17.1<br><sub>23,23,24,8,17</sub> | 8.0<br><sub>8,13,22,5,4</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>3,5,3,2,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,3,1,0,2</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>0,3,2,1,0</sub> | 0.5<br><sub>o 51% · u 49%</sub> | 0.7 | 0.3 | 1.0 | 13.3 |
| Georges Niang | 98% | 17.0<br><sub>15,8,19,14,20</sub> | 8.1<br><sub>5,0,11,0,9</sub> |  | 2.6<br><sub>2,1,3,0,4</sub> |  | 1.2<br><sub>0,0,2,0,2</sub> |  | 1.2<br><sub>1,0,3,0,3</sub> |  | 0.4 | 0.1 | 0.7 | 11.9 |
| Al Horford | 99% | 16.6<br><sub>17,18,13,20,16</sub> | 5.7<br><sub>3,7,2,6,2</sub> |  | 3.9<br><sub>2,3,2,9,7</sub> |  | 1.9<br><sub>2,2,2,4,1</sub> |  | 0.8<br><sub>0,1,0,2,0</sub> |  | 0.5 | 0.9 | 0.5 | 11.5 |
| Will Richard | 99% | 16.4<br><sub>27,17,17,22,9</sub> | 5.7<br><sub>15,3,3,2,3</sub> |  | 2.0<br><sub>5,2,2,2,2</sub> |  | 1.1<br><sub>0,2,1,2,1</sub> |  | 0.6<br><sub>1,1,1,0,1</sub> |  | 0.8 | 0.1 | 0.6 | 8.8 |
| Brandon Williams | 91% | 15.8<br><sub>-,-,13,13,14</sub> | 10.4<br><sub>-,-,14,6,9</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>-,-,2,2,3</sub> |  | 2.8<br><sub>-,-,3,2,5</sub> |  | 0.5<br><sub>-,-,0,1,1</sub> | 0.5<br><sub>o 45% · u 55%</sub> | 0.7 | 0.3 | 1.3 | 15.3 |
| Gary Payton II | 93% | 14.6<br><sub>24,13,17,17,12</sub> | 6.7<br><sub>2,8,9,7,2</sub> |  | 2.7<br><sub>1,1,3,3,1</sub> |  | 1.2<br><sub>1,0,1,2,1</sub> |  | 0.4<br><sub>0,0,1,1,0</sub> |  | 0.9 | 0.2 | 0.6 | 10.6 |
| LJ Cryer | 63% | 8.1<br><sub>12,11,-,2,-</sub> | 4.2<br><sub>9,3,-,2,-</sub> |  | 0.7<br><sub>0,0,-,0,-</sub> |  | 0.9<br><sub>1,2,-,0,-</sub> |  | 0.6<br><sub>1,1,-,0,-</sub> |  | 0.2 | 0.0 | 0.3 | 5.8 |
| Graham Ike | 72% | 7.0<br><sub>4,-,-,-,-</sub> | 3.2<br><sub>5,-,-,-,-</sub> |  | 1.7<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.1<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 5.7 |
| Malevy Leons | 52% | 5.9<br><sub>4,-,-,2,-</sub> | 1.9<br><sub>0,-,-,0,-</sub> |  | 1.2<br><sub>2,-,-,0,-</sub> |  | 0.4<br><sub>1,-,-,0,-</sub> |  | 0.0<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.2 | 3.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-01/`._
