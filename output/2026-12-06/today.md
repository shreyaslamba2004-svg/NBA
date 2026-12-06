# NBA model · Sun 06 Dec 2026 (US date)

Updated **Mon 07 Dec, 10:44 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-06/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joan Beringer PTS over 14.5 (15+) | LAC @ MIN | draftkings | 16.60 | 11.64 | 5.21 | 19.2% | 5.6% | 8.6% | +42.6% | +218.7% | 0.7% |
| Shai Gilgeous-Alexander PTS over 49.5 (50+) | LAL @ OKC | draftkings | 26.00 | 22.37 | 13.11 | 7.6% | 3.6% | 4.5% | +16.3% | +98.2% | 0.2% |
| Trey Lyles REB over 9.5 (10+) | LAC @ MIN | draftkings | 9.70 | 8.66 | 5.43 | 18.4% | 9.6% | 11.6% | +12.0% | +78.7% | 0.4% |
| Jamal Murray PTS over 39.5 (40+) | SAC @ DEN | draftkings | 16.80 | 15.17 | 9.71 | 10.3% | 5.6% | 6.6% | +10.8% | +73.0% | 0.2% |
| Ajay Mitchell AST over 7.5 (8+) | LAL @ OKC | draftkings | 12.60 | 11.45 | 7.44 | 13.4% | 7.4% | 8.7% | +10.0% | +69.4% | 0.2% |
| Rudy Gobert REB over 17.5 (18+) | LAC @ MIN | draftkings | 16.60 | 15.13 | 9.86 | 10.1% | 5.6% | 6.6% | +9.8% | +68.3% | 0.2% |
| Jamal Murray PA over 49.5 (50+) | SAC @ DEN | draftkings | 24.00 | 21.93 | 14.37 | 7.0% | 3.9% | 4.6% | +9.5% | +67.0% | 0.1% |
| Jamal Murray PTS over 44.5 (45+) | SAC @ DEN | draftkings | 31.00 | 28.33 | 18.66 | 5.4% | 3.0% | 3.5% | +9.3% | +66.1% | 0.1% |
| Shai Gilgeous-Alexander PR over 54.5 (55+) | LAL @ OKC | draftkings | 22.00 | 20.20 | 13.40 | 7.5% | 4.2% | 5.0% | +8.9% | +64.2% | 0.1% |
| Trey Lyles REB over 11.5 (12+) | LAC @ MIN | draftkings | 22.00 | 20.24 | 13.47 | 7.4% | 4.2% | 4.9% | +8.7% | +63.3% | 0.1% |
| Jamal Murray PA over 44.5 (45+) | SAC @ DEN | draftkings | 12.60 | 11.60 | 7.72 | 13.0% | 7.4% | 8.6% | +8.6% | +63.1% | 0.2% |
| SAC to win | SAC @ DEN | betfair_ex_au | 7.65 | 7.08 | 6.66 | 15.0% | 14.1% | 14.1% | +8.1% | +14.8% | 0.3% |
| Rudy Gobert REB over 15.5 (16+) | LAC @ MIN | draftkings | 8.10 | 7.51 | 5.08 | 19.7% | 11.5% | 13.3% | +7.8% | +59.4% | 0.3% |
| Jamal Murray PRA over 54.5 (55+) | SAC @ DEN | draftkings | 22.00 | 20.58 | 14.19 | 7.0% | 4.2% | 4.9% | +6.9% | +55.1% | 0.1% |
| Shai Gilgeous-Alexander PR over 49.5 (50+) | LAL @ OKC | draftkings | 12.00 | 11.22 | 7.74 | 12.9% | 7.8% | 8.9% | +6.9% | +55.0% | 0.2% |
| Rudy Gobert PRA over 34.5 (35+) | LAC @ MIN | draftkings | 11.20 | 10.49 | 7.26 | 13.8% | 8.3% | 9.5% | +6.7% | +54.2% | 0.2% |
| Terrence Shannon Jr. PTS over 29.5 (30+) | LAC @ MIN | draftkings | 12.60 | 11.82 | 8.20 | 12.2% | 7.4% | 8.5% | +6.6% | +53.7% | 0.1% |
| Domantas Sabonis PTS over 24.5 (25+) | SAC @ DEN | draftkings | 12.40 | 11.63 | 8.07 | 12.4% | 7.5% | 8.6% | +6.6% | +53.7% | 0.1% |
| Terrence Shannon Jr. PRA over 39.5 (40+) | LAC @ MIN | draftkings | 13.40 | 12.63 | 8.83 | 11.3% | 7.0% | 7.9% | +6.2% | +51.8% | 0.1% |
| Jamal Murray PRA over 49.5 (50+) | SAC @ DEN | draftkings | 11.80 | 11.14 | 7.82 | 12.8% | 7.9% | 9.0% | +6.0% | +50.9% | 0.1% |
| Domantas Sabonis PA over 29.5 (30+) | SAC @ DEN | draftkings | 9.40 | 8.90 | 6.28 | 15.9% | 9.9% | 11.2% | +5.7% | +49.6% | 0.2% |
| Jamal Murray PTS over 34.5 (35+) | SAC @ DEN | draftkings | 7.60 | 7.24 | 5.18 | 19.3% | 12.3% | 13.8% | +5.0% | +46.6% | 0.2% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joan Beringer REB over 7.5 (8+) | LAC @ MIN | draftkings | 3.90 | 2.91 | 1.40 | 71.6% | 24.0% | 34.4% | +34.0% | +179.4% | 2.0% |
| Joan Beringer PR over 11.5 (12+) | LAC @ MIN | draftkings | 1.99 | 1.77 | 1.09 | 91.4% | 47.0% | 56.6% | +12.7% | +81.9% | 2.0% |
| Joan Beringer REB over 5.5 (6+) | LAC @ MIN | draftkings | 2.03 | 1.81 | 1.13 | 88.1% | 46.0% | 55.2% | +12.1% | +78.9% | 2.0% |
| Joan Beringer PTS over 5.5 (6+) | LAC @ MIN | tab | 1.87 | 1.70 | 1.19 | 84.4% | 51.5% | 58.7% | +9.8% | +57.7% | 2.0% |
| Alex Caruso PTS over 8.5 (9+) | LAL @ OKC | sportsbet | 2.00 | 1.87 | 1.53 | 65.4% | 50.2% | 53.5% | +7.1% | +30.9% | 1.8% |
| Brandon Ingram PTS under 19.5 | LAC @ MIN | betright | 1.92 | 1.82 | 1.49 | 67.0% | 51.7% | 55.1% | +5.6% | +28.5% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAC @ MIN | Mon 07 Dec 11:00 | 109.5–114.8 | LAC 35% | 2.84 / 1.54 | MIN -5.5 | 224.5 | MIN -6.5 covers 47%; o217.5 64% |
| LAL @ OKC | Mon 07 Dec 11:00 | 111.6–112.6 | LAL 47% | 2.11 / 1.90 | OKC -1.5 | 224.5 | OKC -1.5 covers 50%; o223.5 51% |
| SAC @ DEN | Mon 07 Dec 13:00 | 107.0–121.7 | SAC 15% | 6.66 / 1.18 | DEN -14.5 | 228.5 | DEN -14.5 covers 51%; o230.5 46% |

### LAC @ MIN
Out: LaMelo Ball (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Jaden McDaniels (MIN), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram PTS under 18.5 | LAC @ MIN | pointsbetau | 2.00 | 1.92 | 1.60 | 62.4% | 49.1% | 52.0% | +4.0% | +24.9% | 1.0% |
| Terrence Shannon Jr. PTS over 17.5 (18+) | LAC @ MIN | pointsbetau | 1.95 | 1.92 | 1.76 | 57.0% | 50.8% | 52.1% | +1.8% | +11.2% | 0.5% |
| Darius Garland PTS under 18.5 | LAC @ MIN | betright | 1.91 | 1.90 | 1.71 | 58.4% | 50.9% | 52.6% | +0.3% | +11.5% | 0.1% |
| Derrick Jones Jr. PTS over 8.5 (9+) | LAC @ MIN | pointsbetau | 1.95 | 1.95 | 1.79 | 55.8% | 50.1% | 51.3% | +0.3% | +9.0% | 0.1% |
| Ayo Dosunmu PTS over 20.5 (21+) | LAC @ MIN | tab | 1.95 | 1.95 | 2.01 | 49.8% | 51.7% | 51.3% | +0.2% | -2.8% | 0.1% |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 100% | 30.4<br><sub>26,32,30,34,-</sub> | 17.1<br><sub>18,15,8,18,-</sub> | 19.5 · 19.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>5,5,7,6,-</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>4,3,4,9,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.3<br><sub>2,0,0,4,-</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.7 | 2.6 | 25.8 |
| Darius Garland | 100% | 30.2<br><sub>29,32,34,33,20</sub> | 17.9<br><sub>12,19,10,28,8</sub> | 18.5 · 18.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>3,3,1,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>4,9,8,7,8</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,3,1,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.3 | 2.9 | 26.6 |
| Rui Hachimura | 100% | 30.0<br><sub>37,38,33,32,-</sub> | 13.4<br><sub>14,14,19,17,-</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>12,7,7,2,-</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>5,4,2,1,-</sub> |  | 1.7<br><sub>1,4,3,3,-</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 0.8 | 0.4 | 1.3 | 19.9 |
| Derrick Jones Jr. | 100% | 26.9<br><sub>23,29,26,28,33</sub> | 9.9<br><sub>4,12,16,11,27</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>2,3,7,3,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.1<br><sub>1,0,2,0,0</sub> |  | 1.1<br><sub>0,1,1,0,4</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.0 | 0.9 | 1.1 | 15.1 |
| Brook Lopez | 100% | 25.3<br><sub>18,28,28,15,29</sub> | 12.5<br><sub>6,17,14,6,26</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,6,6,4,11</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,1,3,2,2</sub> |  | 1.4<br><sub>1,2,1,2,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7 | 1.2 | 1.1 | 19.4 |
| Max Strus | 99% | 24.1<br><sub>21,23,25,30,28</sub> | 7.2<br><sub>0,9,12,3,3</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>6,6,3,5,5</sub> |  | 2.4<br><sub>0,3,4,4,3</sub> |  | 1.1<br><sub>0,3,4,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 0.2 | 1.1 | 13.6 |
| Kris Dunn | 99% | 23.0<br><sub>22,22,21,24,28</sub> | 5.9<br><sub>12,2,9,2,5</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>6,7,2,7,2</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 3.0<br><sub>4,4,3,1,4</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 0.5<br><sub>0,0,1,0,0</sub> | 0.5<br><sub>o 46% · u 54%</sub> | 1.5 | 0.3 | 1.1 | 12.4 |
| Keaton Wagler | 99% | 19.8<br><sub>21,14,19,15,29</sub> | 9.8<br><sub>12,5,4,9,29</sub> | 8.5 · 8.5<br><sub>o 51% · u 49%</sub> | 2.8<br><sub>2,4,2,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.1<br><sub>0,0,4,1,4</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.0<br><sub>0,0,0,1,4</sub> |  | 0.6 | 0.2 | 1.6 | 14.8 |
| Kobe Sanders | 84% | 15.2<br><sub>5,3,6,-,30</sub> | 5.0<br><sub>0,0,0,-,7</sub> |  | 1.9<br><sub>0,0,2,-,5</sub> |  | 1.3<br><sub>0,0,0,-,2</sub> |  | 0.6<br><sub>0,0,0,-,1</sub> |  | 0.6 | 0.2 | 0.8 | 8.1 |
| Isaiah Jackson | 99% | 14.3<br><sub>7,10,17,17,14</sub> | 6.4<br><sub>4,9,11,10,11</sub> |  | 4.2<br><sub>1,5,4,6,5</sub> |  | 1.1<br><sub>0,1,2,0,2</sub> |  | 0.1<br><sub>0,0,1,0,0</sub> |  | 0.7 | 0.9 | 0.9 | 11.7 |
| Gradey Dick | 58% | 11.9<br><sub>5,-,-,-,11</sub> | 4.4<br><sub>2,-,-,-,2</sub> |  | 1.9<br><sub>2,-,-,-,2</sub> |  | 0.6<br><sub>0,-,-,-,1</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.5 | 0.1 | 0.6 | 6.9 |
| Baba Miller | 71% | 11.0<br><sub>5,-,-,12,18</sub> | 4.8<br><sub>9,-,-,0,4</sub> |  | 1.8<br><sub>1,-,-,2,6</sub> |  | 1.2<br><sub>1,-,-,1,2</sub> |  | 0.2<br><sub>0,-,-,0,1</sub> |  | 0.4 | 0.3 | 0.7 | 7.8 |
| Jalen Pickett | 36% | 6.3<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.0 |
| Blake Wesley | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 3.9 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ayo Dosunmu | 100% | 36.1<br><sub>35,37,38,37,29</sub> | 21.5<br><sub>16,27,34,6,10</sub> | 20.5 · 21.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>3,4,6,4,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 5.1<br><sub>4,8,6,0,2</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,4,4,0,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.4 | 0.4 | 2.6 | 31.2 |
| Jonathan Kuminga | 100% | 35.7<br><sub>32,40,32,35,34</sub> | 18.0<br><sub>7,19,14,20,16</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 6.8<br><sub>5,6,5,7,9</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 3.3<br><sub>1,1,3,4,4</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 1.5<br><sub>0,1,2,2,2</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 1.1 | 0.6 | 2.6 | 28.2 |
| Terrence Shannon Jr. | 100% | 33.6<br><sub>20,30,30,29,30</sub> | 19.9<br><sub>8,14,12,17,21</sub> | 17.5 · 17.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>2,6,4,1,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.2<br><sub>3,4,4,2,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.1 | 2.1 | 28.0 |
| Rudy Gobert | 100% | 32.5<br><sub>32,35,26,29,-</sub> | 11.5<br><sub>9,13,15,13,-</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 12.0<br><sub>7,5,11,12,-</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>0,6,2,3,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.9 | 1.3 | 1.6 | 26.0 |
| Trey Lyles | 100% | 30.0<br><sub>23,23,21,24,20</sub> | 9.8<br><sub>9,5,9,11,5</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 6.9<br><sub>10,3,6,9,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>1,2,2,3,0</sub> |  | 1.4<br><sub>3,1,1,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.4 | 0.9 | 18.8 |
| Joan Beringer | 99% | 29.9<br><sub>16,13,22,18,40</sub> | 10.4<br><sub>4,2,4,8,21</sub> | 5.5 · 5.5<br><sub>o 59% · u 41%</sub> | 10.0<br><sub>5,4,6,7,12</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.2<br><sub>1,0,2,0,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.0 | 2.3 | 1.2 | 21.6 |
| Bones Hyland | 99% | 27.2<br><sub>17,28,24,22,25</sub> | 18.4<br><sub>9,16,15,16,32</sub> | 17.5 · 17.5<br><sub>o 51% · u 49%</sub> | 2.9<br><sub>1,4,4,5,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 5.4<br><sub>2,4,4,8,3</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 3.1<br><sub>1,4,3,3,8</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.4 | 2.1 | 26.7 |
| Zyon Pullin | 71% | 17.2<br><sub>-,5,19,13,16</sub> | 6.5<br><sub>-,0,7,5,8</sub> |  | 2.2<br><sub>-,0,4,1,2</sub> |  | 2.5<br><sub>-,0,3,2,3</sub> |  | 0.3<br><sub>-,0,0,1,0</sub> |  | 0.6 | 0.1 | 1.0 | 11.2 |
| Cody Williams | 58% | 11.7<br><sub>-,-,-,4,9</sub> | 0.2<br><sub>-,-,-,0,0</sub> |  | 1.6<br><sub>-,-,-,0,2</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.5 | 2.2 |
| Isaiah Evans | 26% | 7.9<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Rocco Zikarsky | 35% | 7.8<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.7 | 0.5 | 5.5 |
| Johni Broome | 25% | 7.1<br><sub>-,-,-,-,-</sub> | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 4.4 |

</details>


### LAL @ OKC
Out: Josh Dix (OKC), Chet Holmgren (OKC), Nikola Topic (OKC), Cason Wallace (OKC), Jalen Williams (OKC), Jaylin Williams (OKC)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ajay Mitchell PTS under 17.5 | LAL @ OKC | tab | 1.90 | 1.88 | 1.73 | 57.9% | 51.9% | 53.2% | +1.1% | +10.0% | 0.3% |
| Sandro Mamukelashvili PTS under 7.5 | LAL @ OKC | neds | 1.87 | 1.86 | 1.69 | 59.1% | 52.4% | 53.9% | +0.7% | +10.4% | 0.2% |
| Luka Doncic PTS under 31.5 | LAL @ OKC | sportsbet | 1.96 | 1.96 | 1.70 | 58.9% | 48.9% | 51.1% | +0.2% | +15.5% | 0.1% |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic | 100% | 36.8<br><sub>33,39,36,37,38</sub> | 30.4<br><sub>28,31,38,26,45</sub> | 31.5 · 31.5<br><sub>o 47% · u 53%</sub> | 6.9<br><sub>4,6,7,1,12</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 7.7<br><sub>8,8,6,9,11</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.7<br><sub>3,1,6,2,7</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7 | 0.5 | 4.7 | 44.9 |
| Austin Reaves | 100% | 35.5<br><sub>-,36,37,40,38</sub> | 19.7<br><sub>-,21,27,18,19</sub> | 21.5 · 20.5<br><sub>o 46% · u 54%</sub> | 4.0<br><sub>-,8,8,0,4</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>-,1,6,4,4</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>-,5,3,3,2</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.4 | 3.2 | 28.2 |
| Walker Kessler | 100% | 30.3<br><sub>36,35,35,32,32</sub> | 10.9<br><sub>10,10,11,10,11</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 10.5<br><sub>12,13,16,12,10</sub> | 11.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>0,4,2,1,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.6 | 1.6 | 23.0 |
| Quentin Grimes | 99% | 26.1<br><sub>30,26,24,22,32</sub> | 9.9<br><sub>9,9,7,6,14</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,0,1,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.3<br><sub>8,1,0,4,4</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.3 | 1.5 | 15.1 |
| Jake LaRavia | 100% | 24.3<br><sub>37,34,26,25,19</sub> | 6.7<br><sub>15,10,5,5,2</sub> | 6.5 · 6.5<br><sub>o 48% · u 52%</sub> | 4.4<br><sub>10,3,6,7,4</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.6<br><sub>1,0,2,2,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7<br><sub>1,2,1,1,0</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 1.0 | 0.5 | 1.1 | 12.7 |
| Matisse Thybulle | 100% | 19.5<br><sub>27,21,23,22,11</sub> | 5.7<br><sub>14,0,3,14,2</sub> | 5.5 · 5.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,2,4,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.9<br><sub>2,0,1,2,0</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.6 | 0.6 | 0.8 | 8.6 |
| Ziaire Williams | 99% | 18.4<br><sub>19,16,20,17,25</sub> | 6.6<br><sub>9,0,5,7,20</sub> |  | 2.4<br><sub>4,2,4,5,4</sub> |  | 1.0<br><sub>0,3,0,0,1</sub> |  | 0.9<br><sub>2,0,1,1,5</sub> |  | 0.8 | 0.2 | 0.8 | 9.9 |
| Sandro Mamukelashvili | 99% | 17.9<br><sub>13,13,16,28,17</sub> | 7.2<br><sub>2,3,1,17,7</sub> | 7.5 · 7.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>4,4,2,6,2</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>2,0,2,2,1</sub> |  | 0.9<br><sub>0,1,0,5,1</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.6 | 0.4 | 0.8 | 12.3 |
| Collin Sexton | 99% | 14.0<br><sub>23,15,15,10,12</sub> | 7.4<br><sub>12,12,6,2,9</sub> |  | 1.5<br><sub>2,4,2,2,3</sub> |  | 1.5<br><sub>4,0,1,0,2</sub> |  | 0.7<br><sub>2,1,0,0,0</sub> |  | 0.5 | 0.1 | 1.2 | 10.4 |
| Jarred Vanderbilt | 96% | 8.7<br><sub>12,6,9,8,9</sub> | 2.0<br><sub>1,0,0,0,0</sub> |  | 2.5<br><sub>2,1,1,3,3</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 5.1 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| Kevon Looney | 23% | 7.1<br><sub>-,-,-,-,-</sub> | 1.4<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Carson Cooper | 38% | 6.4<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.2 | 0.4 | 4.1 |
| Jaden Hardy | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 4.7 |
| Adou Thiero | 52% | 6.0<br><sub>-,-,-,-,6</sub> | 2.0<br><sub>-,-,-,-,0</sub> |  | 1.4<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.2 | 0.2 | 0.4 | 3.9 |
| Chris Manon | 52% | 5.4<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 2.9 |
| Bronny James | 47% | 5.3<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.4 | 2.7 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 100% | 36.7<br><sub>38,37,35,36,36</sub> | 31.3<br><sub>38,32,31,31,33</sub> | 30.5 · 30.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>5,3,1,6,7</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 7.0<br><sub>7,5,8,6,8</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 2.2<br><sub>4,1,4,2,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.4 | 0.8 | 3.0 | 42.4 |
| Ajay Mitchell | 100% | 32.0<br><sub>35,31,33,35,31</sub> | 17.0<br><sub>12,25,24,16,13</sub> | 16.5 · 17.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,3,4,6,2</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.8<br><sub>3,3,6,7,4</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 1.4<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.4 | 0.3 | 2.1 | 25.6 |
| Jared McCain | 100% | 30.3<br><sub>36,28,31,25,27</sub> | 14.9<br><sub>13,9,9,20,12</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>5,1,4,3,0</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>0,1,1,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,1,1,2,2</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.8 | 0.2 | 1.6 | 19.9 |
| Isaiah Hartenstein | 100% | 29.0<br><sub>30,31,32,33,26</sub> | 8.9<br><sub>18,8,2,6,2</sub> | 7.5 · 7.5<br><sub>o 52% · u 48%</sub> | 11.3<br><sub>9,16,12,13,11</sub> | 10.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>3,6,4,1,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.7 | 1.7 | 24.0 |
| Alex Caruso | 100% | 27.0<br><sub>-,26,24,25,27</sub> | 11.3<br><sub>-,11,13,16,19</sub> | 8.5 · 8.5<br><sub>o 54% · u 46%</sub> | 3.7<br><sub>-,2,3,3,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,2,4,0,4</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>-,3,3,3,2</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 1.6 | 0.6 | 1.3 | 18.1 |
| Aday Mara | 52% | 22.9<br><sub>-,-,-,-,21</sub> | 9.9<br><sub>-,-,-,-,12</sub> | 9.5 · 8.5<br><sub>o 48% · u 52%</sub> | 7.4<br><sub>-,-,-,-,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.9<br><sub>-,-,-,-,2</sub> |  | 0.0<br><sub>-,-,-,-,0</sub> |  | 0.4 | 1.4 | 1.5 | 19.2 |
| Kenrich Williams | 99% | 22.9<br><sub>26,25,22,21,23</sub> | 9.2<br><sub>20,13,8,9,10</sub> | – · 8.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>9,5,4,6,1</sub> |  | 1.7<br><sub>2,1,1,0,1</sub> |  | 1.3<br><sub>4,3,2,1,3</sub> |  | 0.8 | 0.2 | 0.8 | 15.1 |
| Bennett Stirtz | 99% | 21.3<br><sub>19,24,17,27,20</sub> | 8.2<br><sub>5,6,6,9,6</sub> | – · 7.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>9,1,1,2,2</sub> |  | 1.7<br><sub>3,2,0,3,1</sub> |  | 1.3<br><sub>1,1,2,3,0</sub> |  | 0.8 | 0.2 | 0.7 | 11.8 |
| Micah Peavy | 97% | 17.8<br><sub>24,25,24,15,17</sub> | 4.1<br><sub>7,2,6,0,0</sub> |  | 3.6<br><sub>3,7,9,1,5</sub> |  | 0.8<br><sub>2,0,1,1,1</sub> |  | 0.4<br><sub>1,0,2,0,0</sub> |  | 0.6 | 0.2 | 0.6 | 8.6 |
| Nique Clifford | 88% | 13.8<br><sub>6,12,16,17,11</sub> | 4.5<br><sub>0,0,9,2,2</sub> |  | 2.2<br><sub>0,2,2,6,5</sub> |  | 1.0<br><sub>0,0,1,0,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 7.7 |
| Brooks Barnhizer | 63% | 7.7<br><sub>9,-,-,6,1</sub> | 2.3<br><sub>7,-,-,0,2</sub> |  | 1.7<br><sub>4,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |

</details>


### SAC @ DEN
Out: Bryce Hopkins (DEN), Spencer Jones (DEN), Cam Whitmore (DEN), Alex Karaban (SAC), Zach LaVine (SAC), Jonathan Mogbo (SAC), Ben Simmons (SAC)

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.6<br><sub>33,37,38,40,34</sub> | 23.6<br><sub>12,22,31,32,23</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>1,4,6,2,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>4,9,5,7,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>0,3,2,2,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.0 | 0.3 | 3.3 | 34.6 |
| De'Andre Hunter | 93% | 33.8<br><sub>38,39,30,36,35</sub> | 14.7<br><sub>15,15,4,7,9</sub> | 14.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>7,7,3,1,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>8,3,1,3,2</sub> |  | 1.9<br><sub>1,3,0,0,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.9 | 0.2 | 1.6 | 21.6 |
| Keegan Murray | 98% | 32.3<br><sub>39,42,18,34,30</sub> | 12.5<br><sub>14,18,2,14,6</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 5.0<br><sub>2,4,2,7,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,2,0,1,3</sub> |  | 1.4<br><sub>2,2,0,1,0</sub> |  | 0.8 | 0.9 | 1.1 | 19.2 |
| Domantas Sabonis | 99% | 30.9<br><sub>30,37,31,16,33</sub> | 16.2<br><sub>20,27,14,6,21</sub> | 13.5 · –<br><sub>o 54% · u 46%</sub> | 11.9<br><sub>12,10,19,7,11</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>8,6,3,2,6</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,1,0,0,0</sub> |  | 0.7 | 0.2 | 2.5 | 33.5 |
| Emanuel Sharp | 99% | 21.1<br><sub>13,25,28,12,29</sub> | 6.8<br><sub>0,9,9,6,17</sub> |  | 1.8<br><sub>1,2,2,0,4</sub> |  | 1.2<br><sub>2,3,2,0,1</sub> |  | 1.0<br><sub>0,3,2,2,3</sub> |  | 0.8 | 0.2 | 0.8 | 9.8 |
| Precious Achiuwa | 99% | 18.9<br><sub>10,17,20,35,7</sub> | 8.8<br><sub>9,11,18,14,2</sub> |  | 5.0<br><sub>3,4,4,8,2</sub> |  | 1.1<br><sub>0,2,1,4,0</sub> |  | 0.3<br><sub>0,1,1,0,0</sub> |  | 0.7 | 0.5 | 0.8 | 14.9 |
| Maxime Raynaud | 96% | 17.5<br><sub>-,-,-,-,11</sub> | 8.5<br><sub>-,-,-,-,6</sub> |  | 5.0<br><sub>-,-,-,-,2</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.4 | 1.0 | 14.7 |
| Leaky Black | 96% | 17.4<br><sub>13,20,19,9,22</sub> | 4.2<br><sub>3,3,0,2,9</sub> |  | 2.8<br><sub>3,4,5,2,4</sub> |  | 1.2<br><sub>3,2,1,1,2</sub> |  | 0.5<br><sub>1,1,0,0,1</sub> |  | 0.9 | 0.4 | 0.4 | 8.2 |
| Malik Monk | 64% | 16.3<br><sub>16,13,27,-,-</sub> | 8.3<br><sub>15,5,15,-,-</sub> |  | 1.6<br><sub>3,0,3,-,-</sub> |  | 3.0<br><sub>4,4,1,-,-</sub> |  | 1.0<br><sub>4,0,3,-,-</sub> |  | 0.5 | 0.3 | 1.3 | 12.8 |
| Daeqwon Plowden | 63% | 14.5<br><sub>1,-,-,14,19</sub> | 5.4<br><sub>1,-,-,2,2</sub> |  | 1.6<br><sub>0,-,-,1,3</sub> |  | 0.7<br><sub>0,-,-,1,1</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 7.7 |
| Dylan Cardwell | 98% | 14.2<br><sub>11,9,16,30,6</sub> | 3.8<br><sub>0,0,2,10,0</sub> |  | 5.0<br><sub>7,3,4,10,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.8 | 0.7 | 9.8 |
| Gabe Vincent | 86% | 13.6<br><sub>3,-,13,14,14</sub> | 5.4<br><sub>0,-,3,12,6</sub> |  | 1.2<br><sub>0,-,1,1,0</sub> |  | 1.1<br><sub>0,-,0,0,1</sub> |  | 0.7<br><sub>0,-,1,3,2</sub> |  | 0.5 | 0.1 | 0.5 | 7.7 |
| Mason Plumlee | 23% | 6.7<br><sub>-,-,-,-,-</sub> | 1.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 4.7 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Nikola Jokic | 99% | 35.6<br><sub>33,36,39,36,39</sub> | 25.9<br><sub>18,17,24,28,18</sub> | 23.5 · –<br><sub>o 52% · u 48%</sub> | 12.2<br><sub>11,9,8,18,13</sub> | 11.5<br><sub>o 52% · u 48%</sub> | 9.8<br><sub>5,15,4,5,11</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>1,2,1,2,1</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.6 | 0.8 | 3.3 | 47.8 |
| Jamal Murray | 99% | 35.5<br><sub>36,35,34,-,36</sub> | 26.1<br><sub>20,36,18,-,39</sub> | 24.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>2,5,3,-,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.9<br><sub>3,1,4,-,3</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>2,3,0,-,7</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.1 | 0.7 | 2.3 | 36.4 |
| Christian Braun | 99% | 31.3<br><sub>29,32,31,-,34</sub> | 12.9<br><sub>15,20,11,-,7</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>2,8,5,-,5</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>4,3,4,-,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,2,1,-,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.4 | 0.9 | 20.2 |
| Cameron Johnson | 99% | 30.4<br><sub>34,28,27,36,31</sub> | 14.1<br><sub>17,14,10,18,11</sub> | 13.5 · –<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,2,3,3,3</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.7<br><sub>3,3,3,1,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 2.2<br><sub>4,2,2,1,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.1 | 0.3 | 1.1 | 20.5 |
| Aaron Gordon | 99% | 28.2<br><sub>24,28,31,-,21</sub> | 12.2<br><sub>1,8,13,-,3</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>3,6,5,-,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>3,4,0,-,2</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 1.0<br><sub>0,0,1,-,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.4 | 1.1 | 19.7 |
| DeMar DeRozan | 97% | 17.9<br><sub>17,22,21,-,10</sub> | 9.2<br><sub>9,10,6,-,6</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>5,2,2,-,0</sub> |  | 2.2<br><sub>1,0,2,-,0</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.2 | 0.9 | 13.2 |
| Julian Strawther | 76% | 17.8<br><sub>-,15,17,28,17</sub> | 8.8<br><sub>-,5,12,16,4</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>-,3,1,1,4</sub> |  | 1.4<br><sub>-,2,2,4,1</sub> |  | 1.2<br><sub>-,1,1,4,0</sub> |  | 0.6 | 0.2 | 0.7 | 12.4 |
| Trevon Brazile | 99% | 16.4<br><sub>12,4,8,28,16</sub> | 4.6<br><sub>0,0,2,7,5</sub> |  | 4.3<br><sub>3,0,4,11,2</sub> |  | 0.7<br><sub>0,0,0,0,0</sub> |  | 0.4<br><sub>0,0,0,1,1</sub> |  | 0.5 | 0.5 | 0.5 | 9.5 |
| Marvin Bagley III | 99% | 13.8<br><sub>12,12,9,27,8</sub> | 6.8<br><sub>9,6,7,5,2</sub> |  | 4.2<br><sub>3,5,3,7,2</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.2<br><sub>1,0,1,0,0</sub> |  | 0.4 | 0.4 | 0.6 | 11.7 |
| Ryan Nembhard | 67% | 13.0<br><sub>-,10,11,35,15</sub> | 4.6<br><sub>-,2,2,9,4</sub> |  | 1.4<br><sub>-,0,1,3,1</sub> |  | 2.5<br><sub>-,3,2,8,2</sub> |  | 0.3<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.8 | 8.5 |
| Alpha Diallo | 52% | 8.5<br><sub>3,-,-,9,9</sub> | 3.1<br><sub>2,-,-,2,2</sub> |  | 1.2<br><sub>1,-,-,0,2</sub> |  | 0.7<br><sub>1,-,-,0,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.4 | 4.9 |
| Tyus Jones | 58% | 8.3<br><sub>12,-,-,11,-</sub> | 2.0<br><sub>2,-,-,2,-</sub> |  | 0.8<br><sub>2,-,-,0,-</sub> |  | 1.6<br><sub>1,-,-,3,-</sub> |  | 0.1<br><sub>0,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.4 |
| Zeke Nnaji | 52% | 7.7<br><sub>3,-,-,3,4</sub> | 2.5<br><sub>1,-,-,0,2</sub> |  | 1.7<br><sub>1,-,-,0,1</sub> |  | 0.4<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.3 | 0.3 | 4.7 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-06/`._
