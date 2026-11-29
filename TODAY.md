# NBA model · Sun 29 Nov 2026 (US date)

Updated **Mon 30 Nov, 10:07 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-11-29/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jordan Poole PTS over 11.5 (12+) | NOP @ POR | draftkings | 2.28 | 2.04 | 1.66 | 60.4% | 46.5% | 49.0% | +11.8% | +37.7% | 2.0% |
| Donovan Clingan PTS over 11.5 (12+) | NOP @ POR | draftkings | 1.98 | 1.86 | 1.54 | 64.8% | 51.5% | 53.9% | +6.8% | +28.4% | 1.7% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PA over 29.5 (30+) | NOP @ POR | draftkings | 21.00 | 16.21 | 7.16 | 14.0% | 4.5% | 6.2% | +29.6% | +193.2% | 0.4% |
| Scoot Henderson AST over 5.5 (6+) | NOP @ POR | draftkings | 14.40 | 11.74 | 5.64 | 17.7% | 6.5% | 8.5% | +22.8% | +155.3% | 0.4% |
| Deni Avdija PTS over 44.5 (45+) | NOP @ POR | draftkings | 30.00 | 25.19 | 12.75 | 7.8% | 3.1% | 4.0% | +19.1% | +135.4% | 0.2% |
| Ja Morant AST over 11.5 (12+) | NOP @ POR | draftkings | 26.00 | 22.22 | 11.63 | 8.6% | 3.6% | 4.5% | +17.0% | +123.6% | 0.2% |
| Ja Morant AST over 9.5 (10+) | NOP @ POR | draftkings | 11.20 | 9.68 | 5.18 | 19.3% | 8.3% | 10.3% | +15.7% | +116.3% | 0.4% |
| Deni Avdija PTS over 39.5 (40+) | NOP @ POR | draftkings | 15.00 | 13.04 | 7.04 | 14.2% | 6.2% | 7.7% | +15.1% | +113.0% | 0.3% |
| NOP to win | NOP @ POR | draftkings | 5.27 | 4.63 | 4.36 | 22.9% | 21.6% | 21.6% | +13.8% | +20.8% | 0.8% |
| Jrue Holiday PRA over 39.5 (40+) | NOP @ POR | draftkings | 16.00 | 14.14 | 7.91 | 12.7% | 5.8% | 7.1% | +13.2% | +102.3% | 0.2% |
| Jrue Holiday PA over 34.5 (35+) | NOP @ POR | draftkings | 17.40 | 15.43 | 8.68 | 11.5% | 5.4% | 6.5% | +12.8% | +100.4% | 0.2% |
| Jordan Poole PTS over 19.5 (20+) | NOP @ POR | draftkings | 10.20 | 9.16 | 5.29 | 18.9% | 9.2% | 10.9% | +11.4% | +92.8% | 0.3% |
| Donovan Clingan REB over 19.5 (20+) | NOP @ POR | draftkings | 14.80 | 13.30 | 7.72 | 13.0% | 6.3% | 7.5% | +11.2% | +91.7% | 0.2% |
| Donovan Clingan PTS over 24.5 (25+) | NOP @ POR | draftkings | 24.00 | 21.65 | 12.65 | 7.9% | 3.9% | 4.6% | +10.9% | +89.6% | 0.1% |
| Donovan Clingan PTS over 19.5 (20+) | NOP @ POR | draftkings | 9.00 | 8.14 | 4.80 | 20.8% | 10.4% | 12.3% | +10.5% | +87.5% | 0.3% |
| Jrue Holiday PRA over 34.5 (35+) | NOP @ POR | draftkings | 7.50 | 6.79 | 4.01 | 25.0% | 12.5% | 14.7% | +10.4% | +87.2% | 0.4% |
| Jordan Poole PTS over 24.5 (25+) | NOP @ POR | draftkings | 25.00 | 22.62 | 13.37 | 7.5% | 3.7% | 4.4% | +10.4% | +87.0% | 0.1% |
| Jrue Holiday PA over 29.5 (30+) | NOP @ POR | draftkings | 7.70 | 6.98 | 4.13 | 24.2% | 12.1% | 14.3% | +10.3% | +86.6% | 0.4% |
| Jrue Holiday AST over 9.5 (10+) | NOP @ POR | draftkings | 12.40 | 11.25 | 6.65 | 15.0% | 7.5% | 8.9% | +10.3% | +86.4% | 0.2% |
| Donovan Clingan REB over 17.5 (18+) | NOP @ POR | draftkings | 8.40 | 7.62 | 4.51 | 22.1% | 11.1% | 13.1% | +10.2% | +86.1% | 0.4% |
| Ja Morant PA over 39.5 (40+) | NOP @ POR | draftkings | 26.00 | 23.81 | 14.46 | 6.9% | 3.6% | 4.2% | +9.1% | +79.8% | 0.1% |
| Scottie Barnes AST over 11.5 (12+) | DEN @ TOR | draftkings | 23.00 | 21.23 | 13.05 | 7.7% | 4.1% | 4.7% | +8.4% | +76.2% | 0.1% |
| Deni Avdija AST over 9.5 (10+) | NOP @ POR | draftkings | 9.20 | 8.50 | 5.24 | 19.1% | 10.2% | 11.8% | +8.3% | +75.5% | 0.2% |
| Nikola Jokic AST over 13.5 (14+) | DEN @ TOR | draftkings | 11.80 | 10.93 | 6.79 | 14.7% | 7.9% | 9.2% | +8.0% | +73.7% | 0.2% |
| Nikola Jokic AST over 15.5 (16+) | DEN @ TOR | draftkings | 26.00 | 24.15 | 15.11 | 6.6% | 3.6% | 4.1% | +7.7% | +72.1% | 0.1% |
| Scottie Barnes AST over 9.5 (10+) | DEN @ TOR | draftkings | 9.10 | 8.46 | 5.30 | 18.9% | 10.3% | 11.8% | +7.6% | +71.5% | 0.2% |
| Paul Reed PRA over 29.5 (30+) | ORL @ DET | draftkings | 8.00 | 7.46 | 4.70 | 21.2% | 11.7% | 13.4% | +7.3% | +70.0% | 0.3% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scoot Henderson PA over 19.5 (20+) | NOP @ POR | draftkings | 3.77 | 3.37 | 1.93 | 51.8% | 24.8% | 29.7% | +11.9% | +95.2% | 1.1% |
| Scoot Henderson AST over 3.5 (4+) | NOP @ POR | draftkings | 3.85 | 3.52 | 2.12 | 47.3% | 24.3% | 28.4% | +9.5% | +82.0% | 0.8% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| ORL @ DET | Mon 30 Nov 10:00 | 106.4–110.7 | ORL 38% | 2.60 / 1.62 | DET -4.5 | 216.5 | DET -3.5 covers 52%; o206.5 71% |
| ATL @ NYK | Mon 30 Nov 10:00 | 107.9–114.6 | ATL 32% | 3.16 / 1.46 | NYK -6.5 | 222.5 | NYK -5.5 covers 54%; o217.5 60% |
| DEN @ TOR | Mon 30 Nov 10:00 | 115.4–112.9 | DEN 57% | 1.75 / 2.33 | TOR +2.5 | 228.5 | TOR +2.5 covers 49%; o224.5 58% |
| NOP @ POR | Mon 30 Nov 10:00 | 108.4–118.7 | NOP 23% | 4.36 / 1.30 | POR -10.5 | 227.5 | POR -12.5 covers 44%; o228.5 47% |
| LAC @ GSW | Mon 30 Nov 12:30 | 108.9–111.6 | LAC 42% | 2.37 / 1.73 | GSW -2.5 | 220.5 | GSW -3.5 covers 48%; o215.5 60% |
| MIN @ SAC | Mon 30 Nov 13:00 | 118.5–110.1 | MIN 72% | 1.39 / 3.58 | SAC +8.5 | 228.5 | SAC +9.5 covers 53%; o220.5 66% |

### ORL @ DET
Out: Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET), Duncan Robinson (DET), Paolo Banchero (ORL), Colin Castleton (ORL), Jonathan Isaac (ORL), Noah Penda (ORL), Kevin Porter Jr. (ORL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tristan da Silva PTS under 10.5 | ORL @ DET | betright | 2.00 | 1.94 | 1.88 | 53.3% | 51.0% | 51.5% | +2.9% | +6.6% | 0.7% |
| Jalen Suggs PTS under 10.5 | ORL @ DET | draftkings | 1.99 | 1.96 | 1.69 | 59.1% | 49.2% | 51.0% | +1.4% | +17.5% | 0.4% |
| Desmond Bane PTS under 17.5 | ORL @ DET | draftkings | 1.95 | 1.93 | 1.67 | 59.8% | 50.1% | 51.9% | +1.2% | +16.8% | 0.3% |
| Paul Reed PTS over 10.5 (11+) | ORL @ DET | pointsbetau | 1.95 | 1.93 | 1.57 | 63.7% | 49.2% | 51.8% | +1.1% | +24.3% | 0.3% |
| Daniss Jenkins PTS under 16.5 | ORL @ DET | pointsbetau | 2.00 | 1.98 | 1.82 | 54.8% | 49.6% | 50.5% | +1.1% | +9.6% | 0.3% |
| Wendell Carter Jr. PTS under 10.5 | ORL @ DET | draftkings | 1.97 | 1.96 | 1.93 | 51.8% | 50.8% | 51.0% | +0.4% | +2.2% | 0.1% |
| Anthony Black PTS under 12.5 | ORL @ DET | pointsbetau | 2.05 | 2.05 | 2.19 | 45.6% | 49.5% | 48.8% | +0.1% | -6.5% | 0.0% |

<details><summary>ORL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Franz Wagner | 99% | 34.3<br><sub>36,36,32,38,30</sub> | 23.1<br><sub>27,35,16,20,23</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 6.1<br><sub>8,5,8,9,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.8<br><sub>11,7,6,6,6</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>1,2,0,0,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 2.8 | 35.0 |
| Desmond Bane | 99% | 32.8<br><sub>38,31,33,34,29</sub> | 16.7<br><sub>15,21,17,21,7</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>3,2,1,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 3.1<br><sub>3,3,5,5,5</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 2.6<br><sub>5,7,3,4,1</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.2 | 0.4 | 1.9 | 23.4 |
| Anthony Black | 98% | 31.6<br><sub>37,37,35,28,-</sub> | 14.0<br><sub>15,13,14,5,-</sub> | 12.5 · 13.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>2,7,5,4,-</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>6,6,2,2,-</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.5<br><sub>2,2,2,0,-</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.6 | 0.7 | 2.5 | 21.9 |
| Wendell Carter Jr. | 99% | 30.0<br><sub>32,35,26,38,27</sub> | 11.0<br><sub>15,8,9,9,17</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 7.4<br><sub>8,8,6,13,7</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>3,2,3,2,4</sub> |  | 0.8<br><sub>2,0,1,1,2</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.8 | 1.6 | 20.1 |
| Jalen Suggs | 98% | 27.9<br><sub>31,30,22,33,28</sub> | 10.1<br><sub>18,8,9,4,11</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>8,6,4,3,8</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>4,2,2,5,11</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.5<br><sub>5,2,0,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.4 | 0.5 | 2.6 | 17.9 |
| Tristan da Silva | 91% | 26.4<br><sub>27,24,27,33,27</sub> | 10.8<br><sub>12,6,18,16,22</sub> | 10.5 · 11.5<br><sub>o 49% · u 51%</sub> | 3.6<br><sub>2,1,3,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,2,0,1,2</sub> |  | 1.7<br><sub>2,2,4,4,6</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.3 | 1.1 | 15.8 |
| Goga Bitadze | 96% | 16.5<br><sub>20,15,15,13,33</sub> | 5.2<br><sub>8,4,1,2,4</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>3,4,4,8,11</sub> | 7.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>1,1,1,1,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.2 | 0.9 | 11.3 |
| Jevon Carter | 93% | 16.0<br><sub>16,10,14,19,26</sub> | 5.6<br><sub>6,3,3,9,17</sub> | 3.5 · –<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,0,2,0,5</sub> |  | 1.4<br><sub>3,0,2,0,3</sub> |  | 0.9<br><sub>2,1,1,3,5</sub> |  | 0.7 | 0.2 | 0.6 | 8.5 |
| Nikola Vucevic | 67% | 15.8<br><sub>-,23,17,-,26</sub> | 6.6<br><sub>-,15,5,-,15</sub> |  | 4.3<br><sub>-,8,3,-,9</sub> |  | 1.5<br><sub>-,1,3,-,2</sub> |  | 0.7<br><sub>-,3,1,-,1</sub> |  | 0.4 | 0.4 | 0.8 | 12.4 |
| Jase Richardson | 67% | 10.1<br><sub>-,-,6,1,4</sub> | 3.4<br><sub>-,-,2,0,0</sub> |  | 1.0<br><sub>-,-,1,0,0</sub> |  | 0.9<br><sub>-,-,1,0,0</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 5.4 |
| Jamal Cain | 86% | 9.4<br><sub>4,-,9,1,6</sub> | 3.2<br><sub>0,-,2,0,0</sub> |  | 1.7<br><sub>1,-,1,0,1</sub> |  | 0.4<br><sub>0,-,0,0,0</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Alex Morales | 64% | 7.8<br><sub>-,-,5,1,4</sub> | 2.0<br><sub>-,-,0,0,0</sub> |  | 1.2<br><sub>-,-,1,0,0</sub> |  | 0.6<br><sub>-,-,2,0,0</sub> |  | 0.1<br><sub>-,-,0,0,0</sub> |  | 0.2 | 0.1 | 0.4 | 3.8 |

</details>

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 33.9<br><sub>36,39,38,35,28</sub> | 16.5<br><sub>17,14,11,15,13</sub> | 16.5 · 17.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>4,4,5,4,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>9,1,3,10,3</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>3,2,1,1,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.4 | 26.7 |
| Ausar Thompson | 99% | 30.7<br><sub>34,33,38,31,26</sub> | 11.5<br><sub>10,13,18,6,12</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 7.9<br><sub>7,6,11,10,6</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 5.8<br><sub>4,3,5,7,4</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.2 | 25.1 |
| Kevin Huerter | 98% | 30.6<br><sub>36,36,30,32,24</sub> | 13.2<br><sub>11,20,2,13,6</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>1,3,3,6,2</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>7,3,1,5,5</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,4,0,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.7 | 1.8 | 20.8 |
| John Collins | 99% | 26.9<br><sub>30,20,22,26,25</sub> | 12.2<br><sub>20,3,18,12,12</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>7,6,6,4,8</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>2,1,0,0,1</sub> |  | 1.2<br><sub>4,0,4,2,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.9 | 1.6 | 19.0 |
| Paul Reed | 98% | 26.3<br><sub>20,28,26,22,23</sub> | 13.3<br><sub>17,8,16,9,14</sub> | 10.5 · 10.5<br><sub>o 52% · u 48%</sub> | 7.6<br><sub>7,7,5,6,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>1,3,2,1,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.3<br><sub>0,0,0,0,2</sub> |  | 1.4 | 1.2 | 1.8 | 23.3 |
| Isaiah Joe | 97% | 25.5<br><sub>16,18,26,30,27</sub> | 14.8<br><sub>11,9,19,21,22</sub> | 15.5 · 15.5<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>2,1,2,4,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.9<br><sub>2,0,3,0,3</sub> |  | 2.7<br><sub>3,1,3,5,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.2 | 1.1 | 19.4 |
| Javonte Green | 98% | 25.5<br><sub>35,23,18,27,28</sub> | 9.2<br><sub>18,12,6,6,10</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>7,1,3,2,11</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,1,0</sub> |  | 1.4<br><sub>3,3,2,2,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.4 | 0.8 | 14.1 |
| Ronald Holland II | 98% | 20.5<br><sub>-,-,10,17,20</sub> | 8.3<br><sub>-,-,2,13,7</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>-,-,4,3,7</sub> |  | 1.6<br><sub>-,-,0,1,1</sub> |  | 0.9<br><sub>-,-,0,2,1</sub> |  | 0.9 | 0.6 | 1.2 | 14.3 |
| Elijah Harkless | 63% | 18.6<br><sub>14,-,-,14,27</sub> | 7.6<br><sub>6,-,-,7,14</sub> |  | 2.3<br><sub>2,-,-,1,4</sub> |  | 3.9<br><sub>4,-,-,2,8</sub> |  | 0.7<br><sub>0,-,-,2,2</sub> |  | 0.6 | 0.2 | 1.0 | 13.7 |
| Chaz Lanier | 71% | 13.4<br><sub>16,6,-,7,13</sub> | 4.8<br><sub>9,0,-,2,3</sub> |  | 1.2<br><sub>1,0,-,2,1</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.7<br><sub>3,0,-,0,1</sub> |  | 0.3 | 0.1 | 0.2 | 6.7 |
| Tolu Smith | 38% | 8.0<br><sub>3,-,-,-,-</sub> | 3.2<br><sub>3,-,-,-,-</sub> |  | 2.5<br><sub>0,-,-,-,-</sub> |  | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 6.2 |
| Isaac Jones | 38% | 5.9<br><sub>-,-,-,-,-</sub> | 6.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 8.7 |

</details>


### ATL @ NYK
Out: Andre Drummond (NYK), Josh Hart (NYK), Mouhamed Gueye (ATL), Jock Landale (ATL), CJ McCollum (ATL), Asa Newell (ATL), Jalen Wilson (ATL)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luguentz Dort PTS over 8.5 (9+) | ATL @ NYK | pointsbetau | 1.95 | 1.94 | 1.77 | 56.5% | 50.5% | 51.6% | +0.7% | +10.4% | 0.2% |
| OG Anunoby PTS over 13.5 (14+) | ATL @ NYK | neds | 1.85 | 1.84 | 1.55 | 64.5% | 52.0% | 54.3% | +0.2% | +19.1% | 0.1% |
| Jalen Brunson PTS under 25.5 | ATL @ NYK | betright | 1.98 | 1.98 | 2.01 | 49.8% | 50.7% | 50.5% | +0.1% | -1.3% | 0.0% |
| OG Anunoby PTS over 14.5 (15+) | ATL @ NYK | pointsbetau | 2.00 | 2.00 | 1.70 | 58.9% | 48.1% | 50.0% | +0.1% | +17.7% | 0.0% |

<details><summary>ATL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Johnson | 99% | 36.1<br><sub>35,34,36,30,36</sub> | 20.9<br><sub>14,16,26,12,24</sub> | 19.5 · 19.5<br><sub>o 51% · u 49%</sub> | 9.1<br><sub>11,12,6,11,12</sub> | 9.5<br><sub>o 45% · u 55%</sub> | 6.0<br><sub>5,11,6,0,3</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>0,1,3,0,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 0.6 | 3.1 | 36.0 |
| Dyson Daniels | 99% | 35.0<br><sub>27,37,35,39,37</sub> | 11.0<br><sub>9,10,11,5,5</sub> | 9.5 · 9.5<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>10,10,8,14,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 5.6<br><sub>5,4,10,8,5</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>0,0,1,0,1</sub> |  | 2.3 | 0.5 | 1.7 | 24.1 |
| Nickeil Alexander-Walker | 99% | 33.9<br><sub>33,32,32,28,32</sub> | 19.9<br><sub>20,19,17,27,20</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>5,4,4,2,4</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 3.1<br><sub>4,7,3,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>2,3,2,6,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 2.0 | 26.3 |
| Onyeka Okongwu | 99% | 33.7<br><sub>36,36,34,29,33</sub> | 14.5<br><sub>16,28,16,6,4</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 7.8<br><sub>11,9,7,9,9</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,2,1,2,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.8<br><sub>3,5,2,1,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 1.0 | 1.5 | 24.8 |
| Luguentz Dort | 99% | 27.2<br><sub>18,31,23,31,29</sub> | 9.9<br><sub>3,16,2,16,14</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>4,3,1,7,2</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 1.3<br><sub>0,0,0,1,1</sub> |  | 1.5<br><sub>0,3,0,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.3 | 0.9 | 14.5 |
| Aaron Wiggins | 98% | 25.3<br><sub>24,26,34,19,21</sub> | 11.6<br><sub>7,14,19,9,11</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,3,2,6,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.8<br><sub>3,1,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>1,4,4,1,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.8 | 0.3 | 1.2 | 16.5 |
| Kingston Flemings | 64% | 23.8<br><sub>-,-,-,27,25</sub> | 7.9<br><sub>-,-,-,10,2</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>-,-,-,5,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>-,-,-,6,2</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.6<br><sub>-,-,-,1,0</sub> |  | 0.7 | 0.3 | 2.0 | 14.2 |
| Corey Kispert | 80% | 14.2<br><sub>16,17,16,19,12</sub> | 6.7<br><sub>14,8,7,18,4</sub> |  | 1.7<br><sub>3,1,3,4,0</sub> |  | 0.9<br><sub>1,2,0,3,1</sub> |  | 0.9<br><sub>3,2,1,4,0</sub> |  | 0.2 | 0.1 | 0.5 | 9.3 |
| Zuby Ejiofor | 88% | 13.9<br><sub>12,12,14,19,15</sub> | 4.6<br><sub>4,3,5,4,3</sub> |  | 2.6<br><sub>3,3,2,4,1</sub> |  | 1.0<br><sub>0,0,2,1,2</sub> |  | 0.4<br><sub>1,1,0,0,1</sub> |  | 0.3 | 0.3 | 0.6 | 8.2 |
| RayJ Dennis | 52% | 11.2<br><sub>10,10,13,-,-</sub> | 4.7<br><sub>6,3,8,-,-</sub> |  | 1.7<br><sub>1,3,4,-,-</sub> |  | 1.8<br><sub>3,5,2,-,-</sub> |  | 0.5<br><sub>1,1,0,-,-</sub> |  | 0.4 | 0.1 | 0.7 | 8.1 |
| Dorian Finney-Smith | 38% | 6.9<br><sub>-,5,3,-,-</sub> | 1.7<br><sub>-,0,0,-,-</sub> |  | 1.0<br><sub>-,2,0,-,-</sub> |  | 0.4<br><sub>-,0,1,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 3.1 |

</details>

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 36.9<br><sub>35,36,32,36,40</sub> | 26.9<br><sub>21,30,22,19,27</sub> | 25.5 · 25.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>2,7,3,3,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.1<br><sub>7,5,7,5,8</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>4,6,1,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.2 | 3.0 | 37.5 |
| Karl-Anthony Towns | 99% | 34.3<br><sub>33,-,29,33,34</sub> | 21.2<br><sub>22,-,30,12,19</sub> | 20.5 · 20.5<br><sub>o 50% · u 50%</sub> | 14.5<br><sub>12,-,13,10,10</sub> | 12.5<br><sub>o 56% · u 44%</sub> | 4.8<br><sub>4,-,5,7,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,-,4,1,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.1 | 1.0 | 2.9 | 40.4 |
| OG Anunoby | 99% | 33.9<br><sub>36,-,-,-,-</sub> | 16.8<br><sub>15,-,-,-,-</sub> | 14.5 · 14.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,-,-,-,-</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.8<br><sub>2,-,-,-,-</sub> |  | 2.1<br><sub>1,-,-,-,-</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5 | 1.0 | 1.8 | 24.2 |
| Mikal Bridges | 99% | 32.3<br><sub>31,28,31,37,34</sub> | 11.7<br><sub>8,12,8,19,16</sub> | 10.5 · 10.5<br><sub>o 48% · u 52%</sub> | 3.9<br><sub>3,2,3,8,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>3,3,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>2,2,2,1,2</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.5 | 1.4 | 18.5 |
| Landry Shamet | 99% | 32.2<br><sub>30,36,32,30,38</sub> | 11.8<br><sub>10,20,17,11,13</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,1,2,2,7</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 1.9<br><sub>2,3,3,0,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>2,6,3,3,1</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8 | 0.2 | 1.0 | 16.0 |
| Jose Alvarado | 88% | 16.5<br><sub>13,15,22,19,15</sub> | 6.5<br><sub>2,8,11,21,7</sub> |  | 2.0<br><sub>2,2,1,1,2</sub> |  | 2.6<br><sub>1,2,3,3,2</sub> |  | 0.9<br><sub>0,2,3,5,1</sub> |  | 0.8 | 0.2 | 1.0 | 11.1 |
| Miles McBride | 76% | 15.9<br><sub>8,14,-,-,-</sub> | 5.9<br><sub>3,3,-,-,-</sub> | 5.5 · 6.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,-,-,-</sub> |  | 1.2<br><sub>0,1,-,-,-</sub> |  | 0.9<br><sub>0,1,-,-,-</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.6 | 0.2 | 0.4 | 8.3 |
| Pacome Dadiet | 67% | 14.0<br><sub>-,11,17,14,21</sub> | 5.4<br><sub>-,5,5,7,4</sub> |  | 2.3<br><sub>-,0,2,1,3</sub> |  | 0.9<br><sub>-,2,0,2,1</sub> |  | 0.6<br><sub>-,1,1,1,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.6 |
| Tyler Kolek | 97% | 13.9<br><sub>12,13,11,7,8</sub> | 4.6<br><sub>6,7,8,0,2</sub> |  | 2.0<br><sub>3,3,3,1,0</sub> |  | 3.3<br><sub>5,0,0,2,0</sub> |  | 0.5<br><sub>1,0,1,0,0</sub> |  | 0.5 | 0.1 | 0.8 | 9.9 |
| James Wiseman | 58% | 12.4<br><sub>-,25,-,6,14</sub> | 4.8<br><sub>-,5,-,6,11</sub> |  | 4.2<br><sub>-,6,-,7,1</sub> |  | 0.7<br><sub>-,2,-,0,0</sub> |  | 0.0<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.6 | 0.9 | 9.6 |
| Jordan Clarkson | 67% | 11.2<br><sub>-,-,-,-,-</sub> | 5.1<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.7 | 7.5 |
| Mohamed Diawara | 63% | 8.7<br><sub>-,-,8,4,3</sub> | 2.9<br><sub>-,-,0,3,0</sub> |  | 1.6<br><sub>-,-,2,1,1</sub> |  | 0.9<br><sub>-,-,0,1,1</sub> |  | 0.3<br><sub>-,-,0,1,0</sub> |  | 0.2 | 0.1 | 0.4 | 5.3 |
| Jaden Akins | 30% | 6.9<br><sub>-,-,-,-,-</sub> | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.3 | 0.8 |
| Dalton Knecht | 52% | 6.5<br><sub>-,3,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.2 | 4.0 |
| Tyler Nickel | 67% | 6.3<br><sub>-,-,-,9,1</sub> | 2.2<br><sub>-,-,-,5,0</sub> |  | 0.2<br><sub>-,-,-,0,0</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.2<br><sub>-,-,-,1,0</sub> |  | 0.2 | 0.1 | 0.3 | 3.0 |

</details>


### DEN @ TOR
Out: RJ Barrett (TOR), Kawhi Leonard (TOR), Bryce Hopkins (DEN), Cam Whitmore (DEN)

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 37.7<br><sub>38,36,45,36,35</sub> | 24.9<br><sub>21,14,45,20,36</sub> | 23.5 · 23.5<br><sub>o 49% · u 51%</sub> | 4.6<br><sub>7,2,5,2,5</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.4<br><sub>2,7,7,3,1</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 2.8<br><sub>2,1,6,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.0 | 0.7 | 2.6 | 34.9 |
| Nikola Jokic | 99% | 37.7<br><sub>39,38,42,33,36</sub> | 25.8<br><sub>24,26,37,18,17</sub> | 24.5 · 24.5<br><sub>o 51% · u 49%</sub> | 11.9<br><sub>8,7,18,11,9</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>9,11,11,5,15</sub> | 8.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>3,2,1,1,2</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 1.4 | 0.8 | 3.7 | 47.3 |
| Christian Braun | 99% | 33.0<br><sub>35,31,38,29,32</sub> | 12.8<br><sub>15,19,21,15,20</sub> | 11.5 · 12.5<br><sub>o 52% · u 48%</sub> | 4.6<br><sub>5,5,8,2,8</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,3,3,4,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>1,3,3,3,2</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 1.2 | 19.7 |
| Cameron Johnson | 98% | 30.9<br><sub>26,29,36,34,28</sub> | 13.4<br><sub>8,19,16,17,14</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>5,3,2,5,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>1,6,5,3,3</sub> |  | 1.9<br><sub>0,2,4,4,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.3 | 1.3 | 19.4 |
| Aaron Gordon | 99% | 29.6<br><sub>31,31,33,24,28</sub> | 12.0<br><sub>13,18,18,1,8</sub> | 11.5 · 11.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>8,3,8,3,6</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,2,5,3,4</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.1<br><sub>0,1,1,0,0</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 1.3 | 19.5 |
| DeMar DeRozan | 96% | 20.7<br><sub>25,22,18,17,22</sub> | 10.3<br><sub>18,15,4,9,10</sub> | 9.5 · 9.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>2,2,0,5,2</sub> |  | 2.1<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.2 | 1.2 | 14.4 |
| Spencer Jones | 93% | 15.9<br><sub>17,18,20,22,17</sub> | 3.5<br><sub>2,3,0,7,2</sub> | 3.5 · 3.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.6<br><sub>0,1,0,1,0</sub> |  | 0.3<br><sub>0,1,0,1,0</sub> |  | 0.3 | 0.4 | 0.6 | 6.2 |
| Julian Strawther | 52% | 13.1<br><sub>-,-,-,-,15</sub> | 5.9<br><sub>-,-,-,-,5</sub> |  | 1.7<br><sub>-,-,-,-,3</sub> |  | 0.8<br><sub>-,-,-,-,2</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.3 |
| Marvin Bagley III | 99% | 12.0<br><sub>9,10,11,12,12</sub> | 5.8<br><sub>4,10,2,9,6</sub> |  | 3.5<br><sub>3,6,2,3,5</sub> |  | 0.5<br><sub>0,0,0,0,1</sub> |  | 0.2<br><sub>0,2,0,1,0</sub> |  | 0.3 | 0.4 | 0.7 | 9.9 |
| Trevon Brazile | 98% | 11.4<br><sub>11,11,15,12,4</sub> | 3.3<br><sub>0,4,8,0,0</sub> |  | 2.7<br><sub>6,4,0,3,0</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>0,0,2,0,0</sub> |  | 0.3 | 0.3 | 0.5 | 6.3 |
| Tyus Jones | 76% | 7.6<br><sub>9,14,8,12,-</sub> | 1.8<br><sub>0,5,0,2,-</sub> |  | 0.7<br><sub>0,3,0,2,-</sub> |  | 1.1<br><sub>0,4,1,1,-</sub> |  | 0.1<br><sub>0,1,0,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Ryan Nembhard | 52% | 7.1<br><sub>-,-,-,-,10</sub> | 2.7<br><sub>-,-,-,-,2</sub> |  | 1.7<br><sub>-,-,-,-,0</sub> |  | 0.9<br><sub>-,-,-,-,3</sub> |  | 0.1<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.3 |
| Zeke Nnaji | 36% | 6.3<br><sub>-,-,-,3,-</sub> | 2.0<br><sub>-,-,-,1,-</sub> |  | 1.4<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.3 | 0.3 | 3.6 |
| Alpha Diallo | 38% | 5.8<br><sub>-,-,-,3,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 0.9<br><sub>-,-,-,1,-</sub> |  | 0.5<br><sub>-,-,-,1,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.3 |

</details>

<details><summary>TOR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Scottie Barnes | 98% | 36.4<br><sub>34,-,37,38,36</sub> | 25.2<br><sub>20,-,29,31,34</sub> | 24.5 · 24.5<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>4,-,5,5,1</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>2,-,5,8,5</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>1,-,0,2,2</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.4 | 1.2 | 3.0 | 39.0 |
| Immanuel Quickley | 93% | 33.8<br><sub>34,34,33,32,38</sub> | 19.2<br><sub>14,24,18,13,24</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>1,3,3,3,10</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 7.0<br><sub>7,5,10,6,14</sub> | 6.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>2,4,3,2,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.1 | 1.5 | 30.3 |
| Ja'Kobe Walter | 99% | 31.9<br><sub>33,38,33,36,24</sub> | 12.8<br><sub>25,18,8,15,3</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>1,7,3,6,3</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 2.3<br><sub>2,6,3,2,3</sub> |  | 2.1<br><sub>7,3,2,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 0.9 | 18.9 |
| Jakob Poeltl | 96% | 28.7<br><sub>18,29,32,28,35</sub> | 12.1<br><sub>3,8,10,15,17</sub> | 11.5 · 11.5<br><sub>o 47% · u 53%</sub> | 8.4<br><sub>6,9,9,10,9</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 2.6<br><sub>1,5,3,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.9 | 1.4 | 23.0 |
| Allen Graves | 99% | 27.3<br><sub>13,31,33,31,33</sub> | 9.1<br><sub>3,9,20,7,9</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>2,4,10,2,9</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.3<br><sub>1,0,1,0,1</sub> |  | 1.3<br><sub>1,1,2,2,3</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.5 | 0.9 | 15.2 |
| Collin Murray-Boyles | 88% | 25.2<br><sub>33,5,-,24,25</sub> | 11.7<br><sub>8,1,-,6,19</sub> | 10.5 · 9.5<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>1,2,-,10,7</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,1,-,1,1</sub> |  | 0.5<br><sub>0,0,-,0,1</sub> |  | 1.0 | 1.0 | 1.5 | 19.5 |
| Jamal Shead | 99% | 22.4<br><sub>20,24,15,26,18</sub> | 8.0<br><sub>7,15,0,11,4</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>0,1,1,2,2</sub> |  | 5.7<br><sub>6,6,4,6,7</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 0.9<br><sub>1,1,0,3,0</sub> |  | 0.8 | 0.2 | 1.4 | 15.4 |
| Jamison Battle | 99% | 21.2<br><sub>7,33,20,13,23</sub> | 10.1<br><sub>0,19,10,13,9</sub> |  | 2.7<br><sub>1,5,5,2,3</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 1.7<br><sub>0,5,2,3,1</sub> |  | 0.4 | 0.1 | 0.5 | 13.6 |
| Alijah Martin | 97% | 11.1<br><sub>8,17,16,8,7</sub> | 4.0<br><sub>0,2,0,0,5</sub> |  | 1.6<br><sub>2,2,2,2,0</sub> |  | 0.7<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.4 | 0.2 | 0.6 | 6.3 |
| Trayce Jackson-Davis | 58% | 8.8<br><sub>-,17,16,5,-</sub> | 3.2<br><sub>-,3,8,0,-</sub> |  | 2.8<br><sub>-,7,2,2,-</sub> |  | 0.6<br><sub>-,1,1,0,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.5 | 0.5 | 0.3 | 6.6 |
| Kyle Anderson | 47% | 8.4<br><sub>-,4,-,-,-</sub> | 2.5<br><sub>-,0,-,-,-</sub> |  | 1.4<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.3 | 0.4 | 5.5 |
| Malachi Smith | 67% | 7.7<br><sub>-,8,5,-,-</sub> | 2.7<br><sub>-,0,2,-,-</sub> |  | 1.1<br><sub>-,1,0,-,-</sub> |  | 1.1<br><sub>-,3,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.9 |
| Jaden Bradley | 38% | 6.7<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.0<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.4 |

</details>


### NOP @ POR
Out: Vit Krejci (POR), Damian Lillard (POR), Shaedon Sharpe (POR), Robert Williams III (POR), Chris Youngblood (POR), Bennedict Mathurin (NOP), Dejounte Murray (NOP), Jaron Pierre Jr. (NOP), Zion Williamson (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jordan Poole PTS over 11.5 (12+) | NOP @ POR | draftkings | 2.28 | 2.04 | 1.66 | 60.4% | 46.5% | 49.0% | +11.8% | +37.7% | 2.0% |
| Donovan Clingan PTS over 11.5 (12+) | NOP @ POR | draftkings | 1.98 | 1.86 | 1.54 | 64.8% | 51.5% | 53.9% | +6.8% | +28.4% | 1.7% |
| Jrue Holiday PTS over 15.5 (16+) | NOP @ POR | betright | 2.00 | 1.99 | 1.73 | 57.7% | 48.6% | 50.2% | +0.4% | +15.4% | 0.1% |
| Jrue Holiday PTS over 14.5 (15+) | NOP @ POR | draftkings | 1.88 | 1.88 | 1.58 | 63.2% | 51.0% | 53.2% | +0.3% | +19.2% | 0.1% |
| Toumani Camara PTS over 12.5 (13+) | NOP @ POR | pointsbetau | 2.00 | 2.00 | 1.83 | 54.6% | 49.0% | 50.0% | +0.1% | +9.2% | 0.0% |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Trey Murphy III | 98% | 34.3<br><sub>-,29,-,35,34</sub> | 17.6<br><sub>-,17,-,9,25</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>-,4,-,9,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>-,1,-,2,0</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 2.4<br><sub>-,3,-,1,3</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.5 | 0.5 | 1.7 | 26.1 |
| Saddiq Bey | 99% | 33.4<br><sub>42,37,32,40,25</sub> | 16.7<br><sub>10,21,2,21,8</sub> | 16.5 · 16.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>8,6,5,4,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>6,3,2,3,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>2,4,0,2,0</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.2 | 1.2 | 24.8 |
| Jeremiah Fears | 99% | 33.1<br><sub>31,38,34,40,28</sub> | 18.7<br><sub>16,22,29,7,11</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>5,7,5,7,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>4,5,4,11,4</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,3,2,0,0</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.5 | 3.2 | 29.0 |
| Herbert Jones | 99% | 28.7<br><sub>32,33,25,21,34</sub> | 8.9<br><sub>9,14,2,7,7</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.2<br><sub>1,2,4,3,6</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.3<br><sub>3,3,2,4,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>3,4,0,1,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 1.5 | 0.5 | 1.6 | 14.4 |
| Yves Missi | 98% | 26.7<br><sub>17,23,35,22,31</sub> | 7.9<br><sub>4,4,9,4,2</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 8.3<br><sub>5,7,13,8,12</sub> | 8.5<br><sub>o 45% · u 55%</sub> | 1.8<br><sub>2,0,1,0,4</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.5 | 1.3 | 17.9 |
| Jordan Poole | 91% | 25.6<br><sub>30,13,31,27,23</sub> | 14.0<br><sub>22,6,25,28,16</sub> | 10.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>1,0,3,0,5</sub> |  | 3.3<br><sub>5,1,2,3,2</sub> |  | 2.1<br><sub>3,2,3,6,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.8 | 0.3 | 1.9 | 19.5 |
| Derik Queen | 99% | 23.6<br><sub>19,18,35,21,16</sub> | 12.4<br><sub>9,11,15,11,11</sub> |  | 6.9<br><sub>5,7,15,9,8</sub> |  | 2.6<br><sub>0,3,0,2,2</sub> |  | 0.5<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.8 | 2.3 | 21.9 |
| Trendon Watford | 86% | 18.4<br><sub>-,-,-,-,18</sub> | 6.9<br><sub>-,-,-,-,0</sub> |  | 3.6<br><sub>-,-,-,-,6</sub> |  | 1.9<br><sub>-,-,-,-,3</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.4 | 1.2 | 12.4 |
| Karlo Matkovic | 76% | 16.5<br><sub>10,8,15,13,-</sub> | 6.2<br><sub>0,0,3,5,-</sub> |  | 3.6<br><sub>2,2,3,4,-</sub> |  | 0.9<br><sub>0,0,0,1,-</sub> |  | 0.6<br><sub>0,0,1,1,-</sub> |  | 0.6 | 0.6 | 0.8 | 10.7 |
| Bryce McGowens | 63% | 12.1<br><sub>-,-,-,6,-</sub> | 4.2<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,1,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.3 |
| DeAndre Jordan | 35% | 12.0<br><sub>10,-,-,-,-</sub> | 3.8<br><sub>8,-,-,-,-</sub> |  | 4.3<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.5 | 0.7 | 8.8 |
| AJ Johnson | 48% | 8.3<br><sub>-,-,8,-,-</sub> | 3.0<br><sub>-,-,0,-,-</sub> |  | 1.0<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.6 |

</details>

<details><summary>POR players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Deni Avdija | 86% | 35.5<br><sub>-,36,30,36,37</sub> | 28.1<br><sub>-,20,31,33,26</sub> | 24.5 · 25.5<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>-,9,3,12,7</sub> | 6.5<br><sub>o 55% · u 45%</sub> | 7.0<br><sub>-,5,7,7,7</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 2.2<br><sub>-,2,5,5,0</sub> | 2.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.7 | 3.6 | 42.5 |
| Jrue Holiday | 99% | 33.7<br><sub>31,31,28,32,34</sub> | 17.8<br><sub>22,13,18,11,12</sub> | 14.5 · 14.5<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>2,9,2,6,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.5<br><sub>7,7,5,7,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>2,1,4,3,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.3 | 2.4 | 29.1 |
| Toumani Camara | 99% | 33.4<br><sub>37,35,29,31,31</sub> | 13.9<br><sub>18,6,5,8,20</sub> | 12.5 · 12.5<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>6,5,5,4,8</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,0,3,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 2.3<br><sub>4,1,1,1,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.2 | 0.7 | 1.3 | 21.3 |
| Sidy Cissoko | 99% | 31.0<br><sub>31,23,24,30,30</sub> | 9.7<br><sub>13,11,5,16,4</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>5,2,4,4,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>3,1,0,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.5<br><sub>1,3,1,4,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.5 | 1.2 | 16.2 |
| Donovan Clingan | 99% | 30.9<br><sub>26,31,29,21,31</sub> | 14.7<br><sub>7,22,15,5,10</sub> | 11.5 · 11.5<br><sub>o 54% · u 46%</sub> | 13.9<br><sub>13,13,18,8,12</sub> | 11.5<br><sub>o 54% · u 46%</sub> | 2.7<br><sub>2,4,5,2,2</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>0,3,1,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.7 | 2.8 | 1.4 | 31.3 |
| Scoot Henderson | 99% | 30.5<br><sub>35,23,26,23,31</sub> | 17.2<br><sub>27,3,17,10,18</sub> | 12.5 · 12.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>7,1,3,5,6</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,1,3,1,7</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>5,0,3,1,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.9 | 0.3 | 2.3 | 23.9 |
| Ja Morant | 48% | 25.7<br><sub>-,-,-,-,-</sub> | 17.4<br><sub>-,-,-,-,-</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 2.9<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 6.8<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.3 | 2.8 | 27.1 |
| Jayson Kent | 91% | 16.8<br><sub>17,3,14,6,15</sub> | 6.0<br><sub>2,0,9,0,3</sub> |  | 2.2<br><sub>1,1,2,3,2</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.9<br><sub>0,0,3,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 9.0 |
| Micah Potter | 58% | 12.9<br><sub>-,-,3,-,13</sub> | 6.1<br><sub>-,-,0,-,11</sub> |  | 3.8<br><sub>-,-,0,-,4</sub> |  | 0.7<br><sub>-,-,0,-,0</sub> |  | 0.7<br><sub>-,-,0,-,2</sub> |  | 0.3 | 0.3 | 0.6 | 10.7 |
| Branden Carlson | 76% | 11.8<br><sub>10,9,6,-,1</sub> | 3.4<br><sub>0,2,0,-,0</sub> |  | 2.9<br><sub>1,1,3,-,0</sub> |  | 0.5<br><sub>0,0,0,-,0</sub> |  | 0.3<br><sub>0,0,0,-,0</sub> |  | 0.4 | 0.6 | 0.5 | 6.8 |
| John Tonje | 63% | 8.1<br><sub>6,-,3,-,1</sub> | 3.0<br><sub>0,-,2,-,0</sub> |  | 1.8<br><sub>3,-,0,-,0</sub> |  | 0.8<br><sub>0,-,1,-,0</sub> |  | 0.3<br><sub>0,-,0,-,0</sub> |  | 0.4 | 0.1 | 0.4 | 5.6 |

</details>


### LAC @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.9–111.6 | LAC 42% | 2.37 / 1.73 | GSW -2.5 | 220.5 | GSW -3.5 covers 48%; o215.5 60% |
| Expected (weighted by chance each plays) | 108.8–112.1 | LAC 41% | 2.46 / 1.69 | GSW -3.5 | 220.5 | GSW -3.5 covers 50%; o215.5 61% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gui Santos (GSW) | Questionable | 55% | 16.2 | 7.6 | 3.3 | 1.7 | 0.7 | 0.6 | 0.2 | 1.1 | 12.6 | small |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 32.7<br><sub>35,32,34,29,32</sub> | 19.9<br><sub>23,16,26,12,19</sub> | 18.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>0,1,1,3,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 7.0<br><sub>5,2,8,4,9</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.5<br><sub>3,2,4,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.2 | 3.6 | 29.5 |
| Rui Hachimura | 99% | 31.0<br><sub>32,29,29,37,38</sub> | 14.4<br><sub>17,19,19,14,14</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>7,8,3,12,7</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,1,3,5,4</sub> |  | 2.0<br><sub>2,4,2,1,4</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.4 | 1.4 | 21.4 |
| Brandon Ingram | 98% | 29.8<br><sub>-,-,27,26,32</sub> | 17.9<br><sub>-,-,16,18,15</sub> | 19.5 · –<br><sub>o 45% · u 55%</sub> | 5.1<br><sub>-,-,7,5,5</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>-,-,4,4,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.5 | 2.4 | 26.4 |
| Derrick Jones Jr. | 99% | 26.2<br><sub>27,26,23,23,29</sub> | 9.1<br><sub>8,4,7,4,12</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 3.7<br><sub>2,7,4,2,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>1,1,3,1,0</sub> |  | 1.1<br><sub>0,1,1,0,1</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.7 | 1.0 | 14.2 |
| Brook Lopez | 99% | 24.6<br><sub>27,25,21,18,28</sub> | 12.2<br><sub>23,21,3,6,17</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.8<br><sub>3,6,4,3,6</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,0,1,1,1</sub> |  | 1.4<br><sub>5,1,1,1,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.6 | 1.0 | 1.1 | 18.7 |
| Max Strus | 98% | 23.1<br><sub>32,29,26,21,23</sub> | 8.4<br><sub>18,5,8,0,9</sub> | 7.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>5,6,0,6,6</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,3,2,0,3</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>5,1,1,0,3</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.1 | 1.1 | 14.6 |
| Kris Dunn | 99% | 22.5<br><sub>20,19,23,22,22</sub> | 6.1<br><sub>6,3,9,12,2</sub> |  | 3.3<br><sub>2,4,5,6,7</sub> |  | 3.6<br><sub>2,5,4,4,4</sub> |  | 0.6<br><sub>1,1,0,0,0</sub> |  | 1.5 | 0.3 | 1.2 | 13.0 |
| Keaton Wagler | 99% | 17.8<br><sub>17,19,17,21,14</sub> | 8.0<br><sub>7,7,2,12,5</sub> | 8.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>5,7,1,2,4</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>2,3,2,0,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.9<br><sub>1,1,0,0,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.6 | 0.1 | 1.5 | 12.7 |
| Isaiah Jackson | 98% | 13.2<br><sub>9,4,18,7,10</sub> | 5.8<br><sub>6,0,6,4,9</sub> |  | 3.9<br><sub>4,0,6,1,5</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 10.8 |
| Kobe Sanders | 98% | 11.6<br><sub>14,19,12,5,3</sub> | 4.3<br><sub>0,9,6,0,0</sub> |  | 1.3<br><sub>1,3,0,0,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 0.5<br><sub>0,3,2,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.8 |
| Gradey Dick | 64% | 9.5<br><sub>13,16,-,5,-</sub> | 3.9<br><sub>2,6,-,2,-</sub> |  | 1.5<br><sub>2,5,-,2,-</sub> |  | 0.5<br><sub>1,2,-,0,-</sub> |  | 0.3<br><sub>0,0,-,0,-</sub> |  | 0.4 | 0.1 | 0.5 | 6.0 |
| Baba Miller | 71% | 7.6<br><sub>1,3,1,5,-</sub> | 3.6<br><sub>0,1,0,9,-</sub> |  | 1.2<br><sub>0,0,0,1,-</sub> |  | 0.9<br><sub>0,1,0,1,-</sub> |  | 0.2<br><sub>0,0,0,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.8 |
| Jalen Pickett | 52% | 6.1<br><sub>1,-,-,-,-</sub> | 2.2<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Blake Wesley | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.9 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 98% | 34.1<br><sub>29,32,38,32,35</sub> | 17.9<br><sub>10,15,18,13,16</sub> | 16.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>3,3,7,2,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 4.3<br><sub>4,2,2,6,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.4<br><sub>0,0,4,3,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.2 | 0.3 | 1.9 | 27.5 |
| Yaxel Lendeborg | 99% | 32.8<br><sub>30,33,34,31,30</sub> | 19.4<br><sub>13,11,12,15,18</sub> | 19.5 · –<br><sub>o 49% · u 51%</sub> | 7.5<br><sub>5,8,8,8,7</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 3.8<br><sub>4,7,3,2,2</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.6<br><sub>0,1,1,0,1</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 0.8 | 2.9 | 30.7 |
| Draymond Green | 98% | 27.1<br><sub>23,-,27,26,27</sub> | 6.5<br><sub>3,-,9,6,3</sub> | 5.5 · –<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>1,-,6,4,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>2,-,3,11,2</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,-,3,2,0</sub> | 0.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.7 | 2.3 | 17.5 |
| De'Anthony Melton | 99% | 26.1<br><sub>19,25,27,27,27</sub> | 12.7<br><sub>0,9,2,24,17</sub> | 12.5 · –<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>2,1,3,4,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>2,5,7,7,3</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.1<br><sub>0,1,0,8,5</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6 | 0.4 | 2.1 | 20.3 |
| Will Richard | 99% | 21.0<br><sub>27,27,17,17,22</sub> | 6.8<br><sub>20,15,3,3,2</sub> | 6.5 · –<br><sub>o 48% · u 52%</sub> | 2.4<br><sub>0,5,2,2,2</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4<br><sub>3,0,2,1,2</sub> |  | 0.8<br><sub>1,1,1,1,0</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.1 | 0.2 | 0.8 | 10.6 |
| Charles Bassey | 98% | 20.5<br><sub>22,25,26,22,23</sub> | 10.3<br><sub>10,16,13,10,12</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 7.7<br><sub>8,13,9,7,5</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 1.1<br><sub>0,1,3,1,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.4 | 19.1 |
| Al Horford | 99% | 18.1<br><sub>-,17,18,13,20</sub> | 6.1<br><sub>-,3,7,2,6</sub> |  | 4.0<br><sub>-,2,3,2,9</sub> |  | 2.1<br><sub>-,2,2,2,4</sub> |  | 0.8<br><sub>-,0,1,0,2</sub> |  | 0.5 | 0.8 | 0.6 | 12.1 |
| Brandon Williams | 91% | 16.8<br><sub>-,-,-,13,13</sub> | 10.7<br><sub>-,-,-,14,6</sub> |  | 2.1<br><sub>-,-,-,2,2</sub> |  | 2.8<br><sub>-,-,-,3,2</sub> |  | 0.6<br><sub>-,-,-,0,1</sub> |  | 0.7 | 0.3 | 1.5 | 15.7 |
| Georges Niang | 98% | 16.8<br><sub>14,15,8,19,14</sub> | 7.1<br><sub>11,5,0,11,0</sub> |  | 2.5<br><sub>1,2,1,3,0</sub> |  | 1.1<br><sub>1,0,0,2,0</sub> |  | 1.1<br><sub>2,1,0,3,0</sub> |  | 0.3 | 0.1 | 0.8 | 10.6 |
| Gary Payton II | 91% | 16.5<br><sub>16,24,13,17,17</sub> | 7.0<br><sub>8,2,8,9,7</sub> |  | 3.0<br><sub>8,1,1,3,3</sub> |  | 1.3<br><sub>2,1,0,1,2</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 1.0 | 0.2 | 0.8 | 11.3 |
| LJ Cryer | 76% | 11.6<br><sub>19,12,11,-,2</sub> | 5.7<br><sub>9,9,3,-,2</sub> |  | 1.1<br><sub>0,0,0,-,0</sub> |  | 1.3<br><sub>2,1,2,-,0</sub> |  | 0.9<br><sub>3,1,1,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 8.1 |
| Graham Ike | 72% | 9.7<br><sub>15,4,-,-,-</sub> | 4.3<br><sub>2,5,-,-,-</sub> |  | 2.3<br><sub>2,0,-,-,-</sub> |  | 1.0<br><sub>2,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.6 | 7.6 |
| Malevy Leons | 63% | 7.8<br><sub>7,4,-,-,2</sub> | 2.2<br><sub>2,0,-,-,0</sub> |  | 1.5<br><sub>1,2,-,-,0</sub> |  | 0.5<br><sub>0,1,-,-,0</sub> |  | 0.1<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.2 | 0.4 | 4.2 |

</details>


### MIN @ SAC
Out: Zach LaVine (SAC), Jonathan Mogbo (SAC), Maxime Raynaud (SAC), Ben Simmons (SAC), LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 118.5–110.1 | MIN 72% | 1.39 / 3.58 | SAC +8.5 | 228.5 | SAC +9.5 covers 53%; o220.5 66% |
| Expected (weighted by chance each plays) | 119.1–109.7 | MIN 74% | 1.34 / 3.92 | SAC +9.5 | 228.5 | SAC +9.5 covers 50%; o220.5 67% |
| if Rudy Gobert plays | 119.6–109.2 | MIN 77% | 1.30 / 4.30 | SAC +10.5 | 228.5 | SAC +9.5 covers 47%; o220.5 67% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Rudy Gobert (MIN) | Questionable | 55% | 32.6 | 10.8 | 11.3 | 2.2 | 0.0 | 1.0 | 1.1 | 1.5 | 24.4 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 99% | 35.3<br><sub>32,34,30,35,37</sub> | 22.8<br><sub>6,19,23,16,27</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>4,2,5,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.7 | 32.5 |
| Jaden McDaniels | 99% | 35.2<br><sub>39,36,34,37,29</sub> | 21.4<br><sub>17,25,34,32,13</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 6.5<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 4.0<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.8 | 2.0 | 31.9 |
| Jonathan Kuminga | 91% | 34.7<br><sub>35,37,26,32,40</sub> | 18.2<br><sub>23,16,15,7,19</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 6.3<br><sub>3,4,5,5,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.2<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 2.2 | 27.7 |
| Terrence Shannon Jr. | 98% | 30.1<br><sub>21,26,24,20,30</sub> | 18.4<br><sub>10,15,17,8,14</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>4,5,1,2,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.8<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.7<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.8 | 0.1 | 1.7 | 26.0 |
| Bones Hyland | 99% | 28.2<br><sub>15,16,16,17,28</sub> | 17.4<br><sub>6,7,14,9,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.2 | 0.4 | 1.5 | 25.6 |
| Trey Lyles | 99% | 26.8<br><sub>16,12,24,23,23</sub> | 9.0<br><sub>8,3,9,9,5</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 6.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>1,1,2,1,2</sub> |  | 1.3<br><sub>2,1,0,3,1</sub> |  | 0.9 | 0.3 | 0.8 | 16.8 |
| Joan Beringer | 98% | 21.2<br><sub>13,16,19,16,13</sub> | 7.2<br><sub>5,0,0,4,2</sub> |  | 7.3<br><sub>3,4,4,5,4</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 1.7 | 0.8 | 15.1 |
| Zyon Pullin | 52% | 13.3<br><sub>-,-,2,-,5</sub> | 4.8<br><sub>-,-,4,-,0</sub> |  | 1.8<br><sub>-,-,2,-,0</sub> |  | 1.7<br><sub>-,-,1,-,0</sub> |  | 0.2<br><sub>-,-,0,-,0</sub> |  | 0.6 | 0.1 | 0.6 | 8.2 |
| Cody Williams | 48% | 11.3<br><sub>-,-,2,-,-</sub> | 0.2<br><sub>-,-,0,-,-</sub> |  | 1.5<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 2.1 |
| Isaiah Evans | 38% | 10.1<br><sub>-,-,2,-,-</sub> | 5.1<br><sub>-,-,2,-,-</sub> |  | 1.9<br><sub>-,-,0,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.1 | 0.4 | 7.6 |
| Johni Broome | 38% | 8.9<br><sub>-,-,2,-,-</sub> | 3.1<br><sub>-,-,0,-,-</sub> |  | 2.2<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.5 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.6<br><sub>35,36,40,33,37</sub> | 25.1<br><sub>36,18,21,12,22</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.7<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 4.0 | 36.5 |
| De'Andre Hunter | 91% | 36.6<br><sub>35,37,41,38,39</sub> | 16.1<br><sub>7,30,20,15,15</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 1.8 | 23.8 |
| Keegan Murray | 98% | 36.3<br><sub>31,40,40,39,42</sub> | 14.2<br><sub>12,13,15,14,18</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 1.1 | 1.3 | 21.6 |
| Domantas Sabonis | 99% | 34.0<br><sub>24,38,32,30,37</sub> | 16.7<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 12.6<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 34.9 |
| Precious Achiuwa | 98% | 21.1<br><sub>8,-,22,10,17</sub> | 9.2<br><sub>0,-,5,9,11</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.8 |
| Emanuel Sharp | 99% | 20.2<br><sub>14,10,16,13,25</sub> | 6.9<br><sub>6,3,3,0,9</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 0.7 | 9.8 |
| Leaky Black | 91% | 17.9<br><sub>17,19,4,13,20</sub> | 4.3<br><sub>3,0,2,3,3</sub> |  | 2.7<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.5 | 0.5 | 8.3 |
| Malik Monk | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.0<br><sub>8,2,3,15,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,0,3,0</sub> |  | 3.3<br><sub>2,3,1,4,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.5 | 0.3 | 1.4 | 15.1 |
| Dylan Cardwell | 98% | 14.0<br><sub>12,10,6,11,9</sub> | 4.1<br><sub>6,0,0,0,0</sub> |  | 5.0<br><sub>4,4,1,7,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 10.2 |
| Daeqwon Plowden | 58% | 10.9<br><sub>4,-,-,1,-</sub> | 4.0<br><sub>3,-,-,1,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Alex Karaban | 63% | 9.4<br><sub>4,-,-,1,2</sub> | 1.8<br><sub>0,-,-,0,0</sub> |  | 1.4<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.6 |
| Gabe Vincent | 64% | 9.2<br><sub>-,-,-,3,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Mason Plumlee | 36% | 7.3<br><sub>4,-,-,-,-</sub> | 2.0<br><sub>0,-,-,-,-</sub> |  | 2.4<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.5 | 5.1 |

</details>

<details><summary>if Rudy Gobert plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu (MIN) | 99% | 35.4<br><sub>32,34,30,35,37</sub> | 22.7<br><sub>6,19,23,16,27</sub> | 20.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>4,2,3,3,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>4,2,5,4,8</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 2.4<br><sub>2,1,4,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.3 | 2.5 | 32.3 |
| Jaden McDaniels (MIN) | 99% | 35.0<br><sub>39,36,34,37,29</sub> | 20.9<br><sub>17,25,34,32,13</sub> | 19.5 · –<br><sub>o 52% · u 48%</sub> | 6.2<br><sub>3,5,10,10,8</sub> | 5.5<br><sub>o 56% · u 44%</sub> | 3.9<br><sub>1,4,6,5,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>4,1,4,4,1</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.4 | 0.8 | 1.9 | 30.9 |
| Jonathan Kuminga (MIN) | 91% | 34.0<br><sub>35,37,26,32,40</sub> | 17.3<br><sub>23,16,15,7,19</sub> | 15.5 · –<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>3,4,5,5,6</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 3.1<br><sub>3,2,4,1,1</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.4<br><sub>2,2,1,0,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.6 | 2.0 | 26.4 |
| Rudy Gobert (MIN) | 100% | 32.6<br><sub>35,32,27,32,35</sub> | 10.8<br><sub>9,7,7,9,13</sub> | 9.5 · – | 11.3<br><sub>7,11,6,7,5</sub> | 10.5 | 2.2<br><sub>0,2,3,0,6</sub> | 2.5 | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.5 | 24.4 |
| Terrence Shannon Jr. (MIN) | 98% | 28.6<br><sub>21,26,24,20,30</sub> | 17.2<br><sub>10,15,17,8,14</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 3.6<br><sub>4,5,1,2,6</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 3.7<br><sub>3,2,5,3,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 1.6<br><sub>0,3,2,0,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.7 | 0.1 | 1.6 | 24.5 |
| Bones Hyland (MIN) | 99% | 25.6<br><sub>15,16,16,17,28</sub> | 15.7<br><sub>6,7,14,9,16</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,0,2,1,4</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>1,4,6,2,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.6<br><sub>1,1,4,1,4</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.3 | 1.6 | 23.2 |
| Trey Lyles (MIN) | 99% | 23.2<br><sub>16,12,24,23,23</sub> | 7.9<br><sub>8,3,9,9,5</sub> | 7.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>6,3,3,10,3</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,1,2,1,2</sub> |  | 1.1<br><sub>2,1,0,3,1</sub> |  | 0.7 | 0.3 | 0.8 | 14.4 |
| Joan Beringer (MIN) | 98% | 17.5<br><sub>13,16,19,16,13</sub> | 5.9<br><sub>5,0,0,4,2</sub> |  | 6.0<br><sub>3,4,4,5,4</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.4 | 0.7 | 12.3 |
| Zyon Pullin (MIN) | 52% | 9.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>-,-,4,-,0</sub> |  | 1.3<br><sub>-,-,2,-,0</sub> |  | 1.3<br><sub>-,-,1,-,0</sub> |  | 0.1<br><sub>-,-,0,-,0</sub> |  | 0.4 | 0.0 | 0.5 | 6.1 |
| Cody Williams (MIN) | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 0.1<br><sub>-,-,0,-,-</sub> |  | 1.1<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.0<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 1.5 |
| Isaiah Evans (MIN) | 38% | 7.3<br><sub>-,-,2,-,-</sub> | 3.7<br><sub>-,-,2,-,-</sub> |  | 1.4<br><sub>-,-,0,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.3<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.5 |
| Johni Broome (MIN) | 38% | 6.8<br><sub>-,-,2,-,-</sub> | 2.5<br><sub>-,-,0,-,-</sub> |  | 1.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.4 | 0.2 | 0.3 | 4.9 |
| Darius Acuff Jr. (SAC) | 99% | 37.6<br><sub>35,36,40,33,37</sub> | 25.0<br><sub>36,18,21,12,22</sub> | 25.5 · –<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>4,1,6,1,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 7.6<br><sub>6,12,8,4,9</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>6,2,2,0,3</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.3 | 4.0 | 36.4 |
| De'Andre Hunter (SAC) | 91% | 36.6<br><sub>35,37,41,38,39</sub> | 15.9<br><sub>7,30,20,15,15</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>1,6,6,7,7</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.5<br><sub>4,2,2,8,3</sub> |  | 1.9<br><sub>1,5,2,1,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.3 | 1.8 | 23.6 |
| Keegan Murray (SAC) | 98% | 36.3<br><sub>31,40,40,39,42</sub> | 14.1<br><sub>12,13,15,14,18</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>7,7,12,2,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 1.8<br><sub>3,4,0,1,2</sub> |  | 1.5<br><sub>0,2,0,2,2</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 1.0 | 1.1 | 1.3 | 21.5 |
| Domantas Sabonis (SAC) | 99% | 34.0<br><sub>24,38,32,30,37</sub> | 16.8<br><sub>8,19,15,20,27</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 12.6<br><sub>13,16,17,12,10</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.6<br><sub>8,1,4,8,6</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 0.4<br><sub>0,1,0,0,1</sub> |  | 0.8 | 0.3 | 3.0 | 35.0 |
| Precious Achiuwa (SAC) | 98% | 21.2<br><sub>8,-,22,10,17</sub> | 9.1<br><sub>0,-,5,9,11</sub> | 6.5 · –<br><sub>o 54% · u 46%</sub> | 5.6<br><sub>0,-,7,3,4</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>0,-,1,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.8 | 0.8 | 1.1 | 15.8 |
| Emanuel Sharp (SAC) | 99% | 20.2<br><sub>14,10,16,13,25</sub> | 6.9<br><sub>6,3,3,0,9</sub> | 6.5 · –<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>2,0,0,1,2</sub> |  | 1.2<br><sub>1,1,0,2,3</sub> |  | 1.1<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.8 | 0.2 | 0.7 | 9.8 |
| Malik Monk (SAC) | 99% | 17.8<br><sub>20,12,10,16,13</sub> | 10.0<br><sub>8,2,3,15,5</sub> | 7.5 · –<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,0,3,0</sub> |  | 3.3<br><sub>2,3,1,4,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>2,0,0,4,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.5 | 0.3 | 1.4 | 15.1 |
| Leaky Black (SAC) | 91% | 17.7<br><sub>17,19,4,13,20</sub> | 4.3<br><sub>3,0,2,3,3</sub> |  | 2.7<br><sub>0,3,0,3,4</sub> |  | 1.2<br><sub>2,1,0,3,2</sub> |  | 0.5<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.5 | 0.5 | 8.3 |
| Dylan Cardwell (SAC) | 98% | 13.9<br><sub>12,10,6,11,9</sub> | 4.0<br><sub>6,0,0,0,0</sub> |  | 5.0<br><sub>4,4,1,7,3</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 0.7 | 10.2 |
| Daeqwon Plowden (SAC) | 58% | 10.9<br><sub>4,-,-,1,-</sub> | 4.1<br><sub>3,-,-,1,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>0,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Alex Karaban (SAC) | 63% | 9.4<br><sub>4,-,-,1,2</sub> | 1.7<br><sub>0,-,-,0,0</sub> |  | 1.4<br><sub>1,-,-,0,1</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 3.5 |
| Gabe Vincent (SAC) | 64% | 9.3<br><sub>-,-,-,3,-</sub> | 2.9<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |
| Mason Plumlee (SAC) | 36% | 7.4<br><sub>4,-,-,-,-</sub> | 2.1<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>2,-,-,-,-</sub> |  | 0.7<br><sub>1,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 5.3 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-11-29/`._
