# NBA model · Thu 31 Dec 2026 (US date)

Updated **Fri 01 Jan, 07:57 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-31/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander PRA over 64.5 (65+) | MIA @ OKC | draftkings | 26.00 | 18.38 | 9.27 | 10.8% | 3.6% | 5.4% | +41.4% | +180.6% | 0.4% |
| Keegan Murray REB over 7.5 (8+) | BKN @ SAC | draftkings | 15.60 | 13.23 | 8.26 | 12.1% | 6.0% | 7.6% | +17.9% | +89.0% | 0.3% |
| Keegan Murray REB over 5.5 (6+) | BKN @ SAC | draftkings | 5.33 | 4.69 | 3.10 | 32.2% | 17.5% | 21.3% | +13.5% | +71.8% | 0.8% |
| Kris Dunn STL over 4.5 (5+) | DEN @ MIN | draftkings | 14.40 | 12.82 | 8.61 | 11.6% | 6.5% | 7.8% | +12.4% | +67.3% | 0.2% |
| Zach LaVine AST over 5.5 (6+) | BKN @ SAC | draftkings | 18.40 | 16.72 | 11.65 | 8.6% | 5.1% | 6.0% | +10.0% | +57.9% | 0.1% |
| Kris Dunn STL over 3.5 (4+) | DEN @ MIN | draftkings | 6.90 | 6.28 | 4.38 | 22.9% | 13.5% | 15.9% | +9.9% | +57.7% | 0.4% |
| Marvin Bagley III REB over 7.5 (8+) | DEN @ MIN | draftkings | 7.30 | 6.75 | 4.84 | 20.6% | 12.8% | 14.8% | +8.1% | +50.7% | 0.3% |
| Bennett Stirtz PRA over 24.5 (25+) | MIA @ OKC | draftkings | 13.60 | 12.66 | 9.18 | 10.9% | 6.9% | 7.9% | +7.4% | +48.1% | 0.1% |
| Marvin Bagley III REB over 9.5 (10+) | DEN @ MIN | draftkings | 17.00 | 15.82 | 11.49 | 8.7% | 5.5% | 6.3% | +7.4% | +48.0% | 0.1% |
| Jaden McDaniels AST over 5.5 (6+) | DEN @ MIN | draftkings | 6.01 | 5.60 | 4.07 | 24.6% | 15.6% | 17.9% | +7.4% | +47.8% | 0.4% |
| Shai Gilgeous-Alexander AST over 11.5 (12+) | MIA @ OKC | draftkings | 21.00 | 19.65 | 14.38 | 7.0% | 4.5% | 5.1% | +6.9% | +46.0% | 0.1% |
| Jaden McDaniels AST over 7.5 (8+) | DEN @ MIN | draftkings | 19.40 | 18.15 | 13.31 | 7.5% | 4.8% | 5.5% | +6.9% | +45.8% | 0.1% |
| Shai Gilgeous-Alexander AST over 9.5 (10+) | MIA @ OKC | draftkings | 8.20 | 7.69 | 5.65 | 17.7% | 11.4% | 13.0% | +6.7% | +45.1% | 0.2% |
| Zach LaVine AST over 3.5 (4+) | BKN @ SAC | draftkings | 4.44 | 4.17 | 3.08 | 32.5% | 21.1% | 24.0% | +6.5% | +44.2% | 0.5% |
| Darius Acuff Jr. AST over 11.5 (12+) | BKN @ SAC | draftkings | 10.90 | 10.26 | 7.58 | 13.2% | 8.6% | 9.8% | +6.3% | +43.7% | 0.2% |
| Ayo Dosunmu AST over 7.5 (8+) | DEN @ MIN | draftkings | 11.80 | 11.10 | 8.21 | 12.2% | 7.9% | 9.0% | +6.3% | +43.7% | 0.1% |
| Domantas Sabonis AST over 7.5 (8+) | BKN @ SAC | draftkings | 13.20 | 12.47 | 9.31 | 10.7% | 7.1% | 8.0% | +5.8% | +41.7% | 0.1% |
| Bennett Stirtz PA over 19.5 (20+) | MIA @ OKC | draftkings | 9.40 | 8.90 | 6.66 | 15.0% | 9.9% | 11.2% | +5.7% | +41.2% | 0.2% |
| Kris Dunn STL over 5.5 (6+) | DEN @ MIN | draftkings | 26.00 | 24.63 | 18.50 | 5.4% | 3.6% | 4.1% | +5.5% | +40.5% | 0.1% |
| Jared McCain PTS over 29.5 (30+) | MIA @ OKC | draftkings | 12.20 | 11.57 | 8.71 | 11.5% | 7.7% | 8.6% | +5.4% | +40.1% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| NYK to win | NYK @ PHX | draftkings | 2.03 | Jalen Brunson | 39.5% | 53.8% | +12.6% |
| Jalen Brunson PRA over 39.5 (40+) | NYK @ PHX | draftkings | 3.12 | Jalen Brunson | void | 46.6% | +6.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DEN @ MIN | Fri 01 Jan 08:00 | 114.6–112.4 | DEN 56% | 1.77 / 2.29 | MIN +2.5 | 226.5 | MIN +2.5 covers 50%; o229.5 44% |
| BKN @ SAC | Fri 01 Jan 10:00 | 113.6–109.0 | BKN 63% | 1.60 / 2.68 | SAC +4.5 | 222.5 | SAC +4.5 covers 50%; o224.5 45% |
| LAL @ NOP | Fri 01 Jan 12:00 | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o225.5 54% |
| MIA @ OKC | Fri 01 Jan 12:00 | 113.8–117.6 | MIA 39% | 2.59 / 1.63 | OKC -4.5 | 231.5 | OKC -2.5 covers 55%; o226.5 60% |
| NYK @ PHX | Fri 01 Jan 13:00 | 106.7–110.6 | NYK 40% | 2.53 / 1.65 | PHX -4.5 | 217.5 | PHX -1.5 covers 57%; o212.5 60% |

### DEN @ MIN
Out: Joan Beringer (MIN), Jaylen Clark (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Jonathan Kuminga (MIN), Terrence Shannon Jr. (MIN), Trevon Brazile (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Derrick Jones Jr. (DEN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Marvin Bagley III PTS over 6.5 (7+) | DEN @ MIN | unibet | 1.97 | 1.91 | 1.72 | 58.2% | 50.4% | 52.4% | +3.3% | +14.8% | 0.9% |
| Nikola Jokic PTS under 26.5 | DEN @ MIN | sportsbet | 1.96 | 1.91 | 1.68 | 59.6% | 49.7% | 52.3% | +2.5% | +16.9% | 0.7% |
| Julian Strawther PTS under 12.5 | DEN @ MIN | betright | 1.94 | 1.91 | 1.73 | 57.7% | 50.5% | 52.4% | +1.8% | +12.2% | 0.5% |
| Rudy Gobert PTS under 12.5 | DEN @ MIN | tab | 1.95 | 1.92 | 1.89 | 53.0% | 51.6% | 52.0% | +1.4% | +3.5% | 0.4% |
| Jaden McDaniels AST over 3.5 (4+) | DEN @ MIN | draftkings | 2.11 | 2.10 | 1.75 | 57.2% | 44.4% | 47.7% | +0.6% | +20.8% | 0.1% |
| Donte DiVincenzo 3PM under 2.5 | DEN @ MIN | draftkings | 1.87 | 1.86 | 1.54 | 64.8% | 50.0% | 53.8% | +0.5% | +21.2% | 0.2% |
| LaMelo Ball PTS under 21.5 | DEN @ MIN | tab | 1.95 | 1.94 | 1.87 | 53.5% | 50.7% | 51.4% | +0.4% | +4.5% | 0.1% |
| Jaden McDaniels PTS under 19.5 | DEN @ MIN | betright | 1.98 | 1.97 | 2.00 | 50.1% | 50.8% | 50.6% | +0.3% | -0.8% | 0.1% |
| Marvin Bagley III PR over 10.5 (11+) | DEN @ MIN | draftkings | 1.86 | 1.86 | 1.55 | 64.5% | 50.2% | 53.8% | +0.3% | +20.1% | 0.1% |
| Jaden McDaniels RA over 9.5 (10+) | DEN @ MIN | draftkings | 2.05 | 2.05 | 1.72 | 58.0% | 45.7% | 48.9% | +0.1% | +18.9% | 0.0% |

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 100% | 37.8<br><sub>26,30,37,37,37</sub> | 27.0<br><sub>15,39,27,38,19</sub> | 26.5 · 26.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>3,7,3,4,4</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>5,7,7,3,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>1,8,5,4,1</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2 | 0.9 | 2.5 | 37.3 |
| Nikola Jokic | 100% | 36.9<br><sub>29,30,36,30,36</sub> | 25.4<br><sub>13,14,22,24,32</sub> | 26.5 · 26.5<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>8,6,14,7,7</sub> | 10.5<br><sub>o 47% · u 53%</sub> | 8.5<br><sub>12,10,14,12,2</sub> | 8.5<br><sub>o 50% · u 50%</sub> | 1.7<br><sub>1,2,0,1,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.6 | 1.0 | 3.6 | 44.3 |
| Christian Braun | 100% | 33.3<br><sub>19,18,30,20,35</sub> | 12.0<br><sub>4,9,13,9,16</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>4,2,3,4,4</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,2,0,2,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>0,1,1,1,4</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 1.1 | 18.8 |
| Cameron Johnson | 100% | 31.7<br><sub>20,20,32,28,25</sub> | 12.6<br><sub>12,11,15,6,0</sub> | 12.5 · 12.5<br><sub>o 48% · u 52%</sub> | 3.8<br><sub>3,5,5,3,1</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 2.2<br><sub>1,4,2,2,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.8<br><sub>2,1,1,1,0</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.1 | 0.4 | 1.0 | 18.6 |
| Kris Dunn | 100% | 30.4<br><sub>20,20,26,26,30</sub> | 7.0<br><sub>4,11,0,4,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>3,2,1,8,4</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 3.8<br><sub>7,5,3,4,3</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 0.8<br><sub>1,3,0,0,1</sub> | 0.5<br><sub>o 59% · u 41%</sub> | 2.4 | 0.4 | 1.3 | 15.2 |
| Julian Strawther | 96% | 25.0<br><sub>17,21,25,25,26</sub> | 12.2<br><sub>13,15,19,18,9</sub> | 12.5 · 12.5<br><sub>o 47% · u 53%</sub> | 3.2<br><sub>3,6,3,3,1</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>1,2,2,3,3</sub> |  | 1.6<br><sub>1,3,2,1,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.2 | 1.2 | 17.3 |
| Marvin Bagley III | 99% | 19.2<br><sub>19,14,12,15,18</sub> | 8.1<br><sub>13,2,6,6,8</sub> | 6.5 · 6.5<br><sub>o 52% · u 48%</sub> | 5.2<br><sub>6,3,3,5,6</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 0.9<br><sub>1,1,1,0,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.8 | 14.3 |
| Bryce Hopkins | 67% | 16.5<br><sub>-,-,9,14,15</sub> | 4.8<br><sub>-,-,4,4,2</sub> |  | 3.8<br><sub>-,-,5,7,6</sub> |  | 0.5<br><sub>-,-,0,0,0</sub> |  | 0.2<br><sub>-,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.7 | 9.1 |
| Ryan Nembhard | 76% | 12.4<br><sub>9,5,-,4,3</sub> | 4.2<br><sub>2,1,-,7,0</sub> |  | 1.4<br><sub>0,1,-,0,0</sub> |  | 2.1<br><sub>4,0,-,1,2</sub> |  | 0.3<br><sub>0,0,-,1,0</sub> |  | 0.5 | 0.1 | 0.8 | 7.6 |
| Tyus Jones | 64% | 9.7<br><sub>5,3,-,3,3</sub> | 2.4<br><sub>0,1,-,0,0</sub> |  | 1.0<br><sub>2,0,-,0,0</sub> |  | 1.4<br><sub>1,0,-,0,0</sub> |  | 0.2<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 4.8 |
| Cam Whitmore | 67% | 9.7<br><sub>-,-,-,3,3</sub> | 4.3<br><sub>-,-,-,2,0</sub> |  | 1.7<br><sub>-,-,-,1,0</sub> |  | 0.5<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 6.4 |
| Alpha Diallo | 64% | 9.4<br><sub>9,5,-,3,3</sub> | 3.1<br><sub>3,3,-,0,3</sub> |  | 1.4<br><sub>2,1,-,0,0</sub> |  | 0.5<br><sub>0,1,-,0,0</sub> |  | 0.2<br><sub>1,1,-,0,1</sub> |  | 0.3 | 0.3 | 0.4 | 5.0 |
| DaRon Holmes II | 64% | 8.8<br><sub>-,4,-,3,3</sub> | 2.8<br><sub>-,2,-,0,2</sub> |  | 1.6<br><sub>-,2,-,1,1</sub> |  | 0.4<br><sub>-,0,-,0,0</sub> |  | 0.3<br><sub>-,0,-,0,0</sub> |  | 0.2 | 0.2 | 0.4 | 4.9 |

</details>

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 100% | 36.6<br><sub>32,36,36,33,34</sub> | 20.6<br><sub>13,9,22,22,25</sub> | 19.5 · 18.5<br><sub>o 52% · u 48%</sub> | 6.4<br><sub>4,6,5,5,4</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>0,2,3,4,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>1,0,2,2,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.2 | 0.8 | 2.4 | 31.1 |
| Ayo Dosunmu | 100% | 36.3<br><sub>24,36,35,34,33</sub> | 19.5<br><sub>7,14,18,8,16</sub> | 18.5 · 18.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>2,2,7,2,9</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 4.7<br><sub>1,6,4,6,4</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 2.2<br><sub>1,0,3,1,2</sub> | 1.5<br><sub>o 62% · u 38%</sub> | 1.2 | 0.6 | 2.5 | 28.9 |
| Rudy Gobert | 100% | 34.9<br><sub>36,40,33,36,36</sub> | 12.8<br><sub>13,23,10,17,17</sub> | 12.5 · 11.5<br><sub>o 48% · u 52%</sub> | 12.9<br><sub>14,18,13,14,20</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>6,3,5,0,6</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.8 | 1.1 | 1.6 | 28.5 |
| LaMelo Ball | 100% | 33.9<br><sub>35,31,35,32,27</sub> | 21.8<br><sub>39,11,21,15,14</sub> | 20.5 · 21.5<br><sub>o 49% · u 51%</sub> | 5.0<br><sub>4,5,6,5,3</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 7.6<br><sub>7,8,4,6,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>6,1,3,2,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 1.3 | 0.2 | 3.6 | 34.4 |
| Trey Lyles | 99% | 27.1<br><sub>22,20,27,23,24</sub> | 9.9<br><sub>7,8,9,5,8</sub> | 9.5 · 9.5<br><sub>o 49% · u 51%</sub> | 6.3<br><sub>5,3,6,11,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,0,3,2,4</sub> |  | 1.5<br><sub>1,2,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.4 | 0.9 | 18.0 |
| Donte DiVincenzo | 97% | 25.1<br><sub>-,-,24,-,21</sub> | 11.4<br><sub>-,-,13,-,8</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.1<br><sub>-,-,0,-,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.1<br><sub>-,-,3,-,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>-,-,4,-,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.3 | 1.4 | 17.7 |
| Cody Williams | 100% | 23.0<br><sub>-,-,-,16,24</sub> | 6.3<br><sub>-,-,-,11,7</sub> | 6.5 · 6.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,-,3,5</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,3,0</sub> | 0.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.5 | 1.1 | 10.3 |
| Zyon Pullin | 96% | 19.2<br><sub>19,5,24,18,17</sub> | 7.1<br><sub>7,0,9,4,5</sub> |  | 2.4<br><sub>1,2,1,2,2</sub> |  | 3.1<br><sub>4,3,1,4,4</sub> |  | 0.3<br><sub>0,0,1,0,1</sub> |  | 0.7 | 0.1 | 1.1 | 12.6 |
| Isaiah Evans | 52% | 12.4<br><sub>-,-,-,18,12</sub> | 4.2<br><sub>-,-,-,7,3</sub> |  | 1.9<br><sub>-,-,-,5,1</sub> |  | 1.0<br><sub>-,-,-,2,2</sub> |  | 0.5<br><sub>-,-,-,1,1</sub> |  | 0.3 | 0.3 | 0.5 | 7.0 |
| Johni Broome | 88% | 12.2<br><sub>2,-,10,12,12</sub> | 4.0<br><sub>0,-,2,4,10</sub> |  | 3.4<br><sub>1,-,4,1,3</sub> |  | 0.6<br><sub>0,-,2,0,1</sub> |  | 0.2<br><sub>0,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 8.0 |
| Rocco Zikarsky | 43% | 6.8<br><sub>-,3,-,-,-</sub> | 2.1<br><sub>-,0,-,-,-</sub> |  | 2.2<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.6 | 0.3 | 4.7 |

</details>


### BKN @ SAC
Out: Leaky Black (SAC), De'Andre Hunter (SAC), Ben Simmons (SAC), Gabe Vincent (SAC), Chaney Johnson (BKN), Drake Powell (BKN), Ben Saraf (BKN), Nolan Traore (BKN)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zach LaVine AST over 2.5 (3+) | BKN @ SAC | draftkings | 2.34 | 2.30 | 1.87 | 53.5% | 40.0% | 43.5% | +1.8% | +25.3% | 0.3% |
| Mikel Brown Jr. 3PM under 2.5 | BKN @ SAC | draftkings | 2.09 | 2.09 | 1.74 | 57.4% | 44.7% | 48.0% | +0.2% | +20.0% | 0.1% |

<details><summary>BKN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Julius Randle | 99% | 33.5<br><sub>22,39,39,30,35</sub> | 22.3<br><sub>10,19,33,23,26</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>5,14,9,7,6</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 4.4<br><sub>1,5,3,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,0,3,3,3</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.2 | 3.1 | 33.4 |
| Trey Murphy III | 99% | 31.9<br><sub>-,35,35,26,29</sub> | 16.4<br><sub>-,13,27,9,10</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>-,7,5,3,6</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>-,1,3,0,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 2.6<br><sub>-,3,4,0,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.5 | 1.5 | 23.4 |
| Mikel Brown Jr. | 99% | 28.6<br><sub>-,36,31,28,28</sub> | 15.5<br><sub>-,12,23,10,13</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>-,1,6,2,1</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>-,5,4,5,1</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>-,2,5,1,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 2.2 | 22.2 |
| Day'Ron Sharpe | 99% | 26.5<br><sub>-,24,29,28,29</sub> | 10.0<br><sub>-,7,6,11,5</sub> | 9.5 · –<br><sub>o 48% · u 52%</sub> | 8.6<br><sub>-,7,8,8,9</sub> | 8.5<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>-,2,5,6,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 0.3<br><sub>-,0,0,1,1</sub> |  | 1.2 | 1.1 | 1.4 | 22.3 |
| Danny Wolf | 99% | 24.2<br><sub>25,22,29,24,27</sub> | 8.9<br><sub>8,7,0,8,14</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>10,4,4,7,2</sub> | 5.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>3,0,2,4,3</sub> |  | 1.3<br><sub>2,1,0,2,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.5 | 1.2 | 16.4 |
| Egor Demin | 99% | 18.0<br><sub>30,21,17,19,13</sub> | 8.8<br><sub>19,11,9,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>2,2,0,2,2</sub> |  | 2.3<br><sub>2,0,2,4,2</sub> |  | 1.4<br><sub>3,3,1,3,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.7 | 0.3 | 1.3 | 13.1 |
| Noah Clowney | 99% | 15.2<br><sub>24,4,9,22,8</sub> | 5.8<br><sub>7,0,0,10,2</sub> |  | 2.5<br><sub>4,3,0,6,2</sub> |  | 0.9<br><sub>4,0,0,0,2</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.4 | 0.4 | 0.6 | 9.2 |
| Tyler Bilodeau | 72% | 15.2<br><sub>32,17,23,16,15</sub> | 5.2<br><sub>19,6,9,8,6</sub> |  | 2.9<br><sub>6,3,5,2,4</sub> |  | 0.8<br><sub>4,0,1,0,0</sub> |  | 0.7<br><sub>4,2,2,2,2</sub> |  | 0.5 | 0.3 | 0.6 | 8.9 |
| Jordan Poole | 98% | 14.5<br><sub>18,9,4,5,19</sub> | 8.1<br><sub>17,5,2,0,17</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 1.4<br><sub>3,1,0,0,1</sub> |  | 1.7<br><sub>2,2,0,0,3</sub> |  | 1.1<br><sub>2,1,0,0,2</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 0.5 | 0.2 | 1.0 | 11.2 |
| Grant Nelson | 98% | 12.1<br><sub>24,13,15,12,9</sub> | 2.9<br><sub>4,3,1,2,4</sub> |  | 2.4<br><sub>2,2,6,1,1</sub> |  | 2.0<br><sub>7,2,2,3,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.6 | 0.5 | 7.3 |
| Moritz Wagner | 99% | 11.6<br><sub>17,11,4,8,11</sub> | 6.1<br><sub>9,4,0,3,6</sub> |  | 2.7<br><sub>5,2,1,1,4</sub> |  | 1.1<br><sub>3,2,2,0,1</sub> |  | 0.5<br><sub>2,0,0,1,1</sub> |  | 0.4 | 0.2 | 0.7 | 10.0 |
| Keon Ellis | 72% | 11.5<br><sub>22,-,-,14,3</sub> | 3.3<br><sub>13,-,-,6,0</sub> |  | 1.2<br><sub>2,-,-,3,0</sub> |  | 0.8<br><sub>0,-,-,1,0</sub> |  | 0.3<br><sub>1,-,-,1,0</sub> |  | 0.6 | 0.3 | 0.3 | 5.3 |
| Joshua Jefferson | 88% | 9.7<br><sub>26,8,5,5,15</sub> | 3.1<br><sub>6,3,3,0,9</sub> |  | 2.0<br><sub>9,1,1,2,1</sub> |  | 0.7<br><sub>1,1,0,1,2</sub> |  | 0.3<br><sub>1,1,1,0,3</sub> |  | 0.3 | 0.1 | 0.4 | 5.8 |
| Josh Minott | 38% | 7.0<br><sub>-,-,-,5,-</sub> | 3.8<br><sub>-,-,-,7,-</sub> |  | 1.2<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.4<br><sub>-,-,-,2,-</sub> |  | 0.4 | 0.2 | 0.4 | 5.4 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 36.9<br><sub>33,29,42,36,30</sub> | 24.4<br><sub>25,17,28,37,14</sub> | 23.5 · –<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>3,1,3,0,6</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 7.8<br><sub>13,6,11,5,5</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>2,2,6,4,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 3.2 | 35.6 |
| Zach LaVine | 97% | 32.5<br><sub>34,18,33,36,20</sub> | 18.2<br><sub>19,7,25,19,7</sub> | 17.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>4,1,2,5,5</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 2.9<br><sub>3,2,3,4,0</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>3,1,3,1,1</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.3 | 1.9 | 24.5 |
| Domantas Sabonis | 99% | 31.4<br><sub>36,22,36,29,20</sub> | 15.1<br><sub>20,9,14,25,5</sub> | 14.5 · –<br><sub>o 47% · u 53%</sub> | 11.9<br><sub>15,9,7,12,11</sub> | 11.5<br><sub>o 53% · u 47%</sub> | 4.5<br><sub>3,2,2,7,2</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,2,0</sub> |  | 0.8 | 0.3 | 2.7 | 31.5 |
| Precious Achiuwa | 99% | 29.9<br><sub>34,24,42,33,21</sub> | 11.9<br><sub>8,7,18,8,5</sub> | 11.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>5,2,7,5,5</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,3,1,1,0</sub> |  | 0.3<br><sub>0,1,0,0,0</sub> |  | 1.2 | 0.9 | 1.5 | 20.4 |
| Keegan Murray | 99% | 29.6<br><sub>-,-,-,-,-</sub> | 11.1<br><sub>-,-,-,-,-</sub> | 8.5 · –<br><sub>o 56% · u 44%</sub> | 4.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 1.5<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.9 | 0.8 | 1.0 | 17.3 |
| Maxime Raynaud | 98% | 20.7<br><sub>12,21,12,18,22</sub> | 9.4<br><sub>4,9,4,6,12</sub> |  | 5.5<br><sub>4,7,1,5,4</sub> |  | 1.6<br><sub>1,4,2,3,3</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 1.2 | 16.6 |
| Malik Monk | 91% | 19.6<br><sub>10,19,18,13,28</sub> | 9.7<br><sub>6,12,9,7,14</sub> |  | 1.9<br><sub>0,1,0,2,6</sub> |  | 3.5<br><sub>0,4,3,1,8</sub> |  | 1.3<br><sub>2,1,1,1,2</sub> |  | 0.7 | 0.3 | 1.4 | 15.1 |
| Emanuel Sharp | 99% | 17.9<br><sub>13,26,14,13,22</sub> | 4.9<br><sub>2,3,5,0,0</sub> |  | 1.6<br><sub>2,2,1,0,0</sub> |  | 0.9<br><sub>2,1,0,0,0</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 1.0 | 0.3 | 0.6 | 7.4 |
| Dylan Cardwell | 72% | 12.8<br><sub>5,15,-,1,15</sub> | 3.8<br><sub>0,10,-,0,8</sub> |  | 4.6<br><sub>4,9,-,0,9</sub> |  | 0.7<br><sub>0,0,-,0,1</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.8 | 0.6 | 9.1 |
| Alex Karaban | 52% | 12.8<br><sub>-,-,-,-,16</sub> | 3.5<br><sub>-,-,-,-,8</sub> |  | 2.0<br><sub>-,-,-,-,4</sub> |  | 0.7<br><sub>-,-,-,-,1</sub> |  | 0.3<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.2 | 0.5 | 6.2 |
| Daeqwon Plowden | 86% | 12.4<br><sub>2,10,13,14,8</sub> | 4.2<br><sub>0,1,3,3,8</sub> |  | 1.5<br><sub>0,2,2,5,4</sub> |  | 0.7<br><sub>0,1,1,1,1</sub> |  | 0.5<br><sub>0,0,1,1,1</sub> |  | 0.4 | 0.1 | 0.4 | 6.4 |
| Jonathan Mogbo | 52% | 12.0<br><sub>-,-,-,-,-</sub> | 3.3<br><sub>-,-,-,-,-</sub> |  | 1.9<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.3 | 0.5 | 5.8 |
| Sean Pedulla | 16% | 8.6<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.8 |

</details>


### LAL @ NOP
Out: Zion Williamson (NOP)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 121.9–105.9 | LAL 87% | 1.15 / 7.79 | NOP +15.5 | 227.5 | NOP +10.5 covers 35%; o225.5 54% |
| Expected (weighted by chance each plays) | 120.6–107.8 | LAL 81% | 1.23 / 5.37 | NOP +12.5 | 228.5 | NOP +10.5 covers 43%; o225.5 55% |
| if Michael Porter Jr. plays | 119.8–107.5 | LAL 81% | 1.24 / 5.20 | NOP +12.5 | 227.5 | NOP +10.5 covers 45%; o225.5 53% |
| if Herbert Jones plays | 121.4–106.3 | LAL 86% | 1.17 / 7.03 | NOP +15.5 | 227.5 | NOP +10.5 covers 37%; o225.5 54% |
| if Saddiq Bey plays | 120.1–107.5 | LAL 81% | 1.23 / 5.40 | NOP +12.5 | 227.5 | NOP +10.5 covers 44%; o225.5 54% |
| if Walker Kessler plays | 121.8–106.4 | LAL 86% | 1.16 / 7.29 | NOP +15.5 | 228.5 | NOP +10.5 covers 36%; o225.5 55% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. (NOP) | Questionable | 55% | 33.6 | 19.7 | 6.4 | 2.3 | 2.7 | 0.9 | 0.3 | 2.1 | 28.4 | full tables below |
| Herbert Jones (NOP) | Questionable | 55% | 24.7 | 7.2 | 2.7 | 1.9 | 0.9 | 1.5 | 0.4 | 1.3 | 11.8 | full tables below |
| Saddiq Bey (NOP) | Questionable | 55% | 29.3 | 16.0 | 4.6 | 2.2 | 2.1 | 1.1 | 0.2 | 1.1 | 22.8 | full tables below |
| Walker Kessler (LAL) | Questionable | 55% | 30.1 | 10.8 | 11.8 | 1.9 | 0.0 | 0.7 | 3.0 | 1.4 | 24.5 | full tables below |

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.2<br><sub>16,18,25,40,19</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.8<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.0 | 35.4 |
| Luka Doncic | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.5<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.7<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8 | 0.6 | 4.4 | 51.0 |
| Quentin Grimes | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.5<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia | 99% | 25.4<br><sub>33,18,28,24,18</sub> | 6.9<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.1 |
| Matisse Thybulle | 99% | 23.8<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.9<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili | 99% | 17.6<br><sub>11,16,13,16,20</sub> | 6.7<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton | 99% | 15.7<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.6 |
| Carson Cooper | 52% | 13.7<br><sub>-,-,-,14,15</sub> | 3.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero | 91% | 9.4<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.1 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Kevon Looney | 25% | 8.0<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.4<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.7 |
| Cameron Carr | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.7<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon | 33% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.3 |

</details>

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jeremiah Fears | 99% | 34.4<br><sub>36,39,32,29,30</sub> | 19.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 46% · u 53%</sub> | 4.4<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.4<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.5 | 0.5 | 3.4 | 29.8 |
| Jalen Green | 99% | 31.7<br><sub>34,35,19,27,28</sub> | 19.4<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.3 | 2.8 | 26.8 |
| Bryce McGowens | 91% | 29.1<br><sub>14,23,18,7,27</sub> | 11.3<br><sub>2,9,0,0,2</sub> |  | 3.3<br><sub>3,1,2,0,3</sub> |  | 1.9<br><sub>1,1,0,0,1</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 1.3 | 0.3 | 1.3 | 16.5 |
| Derik Queen | 99% | 27.9<br><sub>16,25,15,20,21</sub> | 14.9<br><sub>2,7,8,6,15</sub> |  | 8.7<br><sub>4,6,5,9,10</sub> |  | 3.3<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 2.8 | 26.9 |
| Bennedict Mathurin | 88% | 27.0<br><sub>-,-,-,10,25</sub> | 13.9<br><sub>-,-,-,6,20</sub> |  | 4.2<br><sub>-,-,-,1,3</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.8 | 20.1 |
| Trendon Watford | 98% | 26.6<br><sub>20,22,7,16,20</sub> | 8.8<br><sub>12,5,0,3,2</sub> |  | 5.1<br><sub>3,6,0,2,5</sub> |  | 2.2<br><sub>0,3,0,1,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.8 | 0.5 | 1.6 | 16.1 |
| Yves Missi | 99% | 22.6<br><sub>23,19,17,6,7</sub> | 7.4<br><sub>7,2,6,2,2</sub> |  | 7.4<br><sub>6,6,6,2,3</sub> |  | 1.3<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 16.1 |
| DeAndre Jordan | 64% | 21.8<br><sub>-,1,17,15,19</sub> | 5.5<br><sub>-,0,2,0,7</sub> |  | 8.1<br><sub>-,0,7,6,5</sub> |  | 1.2<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.0 | 14.7 |
| Karlo Matkovic | 67% | 20.0<br><sub>-,-,-,3,7</sub> | 6.8<br><sub>-,-,-,2,2</sub> |  | 4.3<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 12.1 |
| Jaron Pierre Jr. | 54% | 18.8<br><sub>-,-,-,-,-</sub> | 8.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.2 |
| Terance Mann | 58% | 15.8<br><sub>-,-,-,8,7</sub> | 3.6<br><sub>-,-,-,6,2</sub> |  | 1.8<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |

</details>

<details><summary>if Michael Porter Jr. plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.0<br><sub>16,18,25,40,19</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.0 | 35.1 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.2<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8 | 0.6 | 4.4 | 50.6 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.4<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.3<br><sub>33,18,28,24,18</sub> | 6.8<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.0 |
| Matisse Thybulle (LAL) | 99% | 23.9<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 0.9<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.7<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>12,13,20,20,8</sub> | 8.9<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.6<br><sub>-,-,-,14,15</sub> | 3.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.5<br><sub>-,16,9,12,2</sub> | 2.5<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.0 |
| Kevon Looney (LAL) | 25% | 8.3<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.8 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.7<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon (LAL) | 33% | 5.8<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |
| Jeremiah Fears (NOP) | 99% | 33.7<br><sub>36,39,32,29,30</sub> | 17.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 46% · u 53%</sub> | 4.3<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.5<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.1 | 27.2 |
| Michael Porter Jr. (NOP) | 100% | 33.6<br><sub>31,28,32,25,-</sub> | 19.7<br><sub>11,11,19,10,-</sub> | 17.5 · – | 6.4<br><sub>10,9,9,0,-</sub> | 5.5 | 2.3<br><sub>4,1,3,2,-</sub> |  | 2.7<br><sub>2,1,1,2,-</sub> | 2.5 | 0.9 | 0.3 | 2.1 | 28.4 |
| Jalen Green (NOP) | 99% | 30.9<br><sub>34,35,19,27,28</sub> | 16.9<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.3<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 2.5 | 23.8 |
| Derik Queen (NOP) | 99% | 25.5<br><sub>16,25,15,20,21</sub> | 12.2<br><sub>2,7,8,6,15</sub> |  | 7.9<br><sub>4,6,5,9,10</sub> |  | 3.1<br><sub>3,3,2,5,6</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.1 | 2.5 | 23.2 |
| Bryce McGowens (NOP) | 91% | 25.1<br><sub>14,23,18,7,27</sub> | 9.0<br><sub>2,9,0,0,2</sub> |  | 2.7<br><sub>3,1,2,0,3</sub> |  | 1.6<br><sub>1,1,0,0,1</sub> |  | 0.9<br><sub>0,0,0,0,0</sub> |  | 1.1 | 0.3 | 1.0 | 13.3 |
| Bennedict Mathurin (NOP) | 88% | 22.7<br><sub>-,-,-,10,25</sub> | 10.7<br><sub>-,-,-,6,20</sub> |  | 3.3<br><sub>-,-,-,1,3</sub> |  | 1.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,1,2</sub> |  | 0.6 | 0.2 | 1.4 | 15.7 |
| Trendon Watford (NOP) | 98% | 21.5<br><sub>20,22,7,16,20</sub> | 6.8<br><sub>12,5,0,3,2</sub> |  | 3.9<br><sub>3,6,0,2,5</sub> |  | 1.7<br><sub>0,3,0,1,1</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.4 | 1.2 | 12.4 |
| Yves Missi (NOP) | 99% | 19.1<br><sub>23,19,17,6,7</sub> | 5.9<br><sub>7,2,6,2,2</sub> |  | 6.2<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.9 | 13.2 |
| DeAndre Jordan (NOP) | 64% | 17.6<br><sub>-,1,17,15,19</sub> | 4.5<br><sub>-,0,2,0,7</sub> |  | 6.6<br><sub>-,0,7,6,5</sub> |  | 0.9<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.9 | 12.0 |
| Jaron Pierre Jr. (NOP) | 54% | 15.4<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.5 |
| Karlo Matkovic (NOP) | 67% | 15.0<br><sub>-,-,-,3,7</sub> | 5.1<br><sub>-,-,-,2,2</sub> |  | 3.2<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.5<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.5 | 0.7 | 9.0 |
| Terance Mann (NOP) | 58% | 13.4<br><sub>-,-,-,8,7</sub> | 2.9<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.2<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.6 |

</details>

<details><summary>if Saddiq Bey plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.1<br><sub>16,18,25,40,19</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.0 | 35.3 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.2<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.8<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8 | 0.6 | 4.4 | 50.7 |
| Quentin Grimes (LAL) | 99% | 31.2<br><sub>20,22,32,36,30</sub> | 13.4<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.4<br><sub>33,18,28,24,18</sub> | 6.9<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.4<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.0 |
| Matisse Thybulle (LAL) | 99% | 23.8<br><sub>23,16,27,29,24</sub> | 5.5<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.6<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.7<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 11.9 |
| Collin Sexton (LAL) | 99% | 15.7<br><sub>12,13,20,20,8</sub> | 8.9<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.6<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.0 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.5<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 25% | 8.2<br><sub>-,7,-,-,-</sub> | 1.8<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.8 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.5<br><sub>-,0,1,-,0</sub> |  | 0.3<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.7 |
| Chris Manon (LAL) | 33% | 5.6<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.1 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>36,39,32,29,30</sub> | 18.0<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 46% · u 53%</sub> | 4.2<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.6<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.0 | 27.8 |
| Jalen Green (NOP) | 99% | 30.9<br><sub>34,35,19,27,28</sub> | 17.8<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 2.4 | 24.7 |
| Saddiq Bey (NOP) | 100% | 29.3<br><sub>26,31,25,23,-</sub> | 16.0<br><sub>13,16,17,16,-</sub> | 14.5 · – | 4.6<br><sub>4,6,8,3,-</sub> | 3.5 | 2.2<br><sub>1,2,2,2,-</sub> | 2.5 | 2.1<br><sub>3,2,2,2,-</sub> | 2.5 | 1.1 | 0.2 | 1.1 | 22.8 |
| Bryce McGowens (NOP) | 91% | 26.0<br><sub>14,23,18,7,27</sub> | 9.5<br><sub>2,9,0,0,2</sub> |  | 2.9<br><sub>3,1,2,0,3</sub> |  | 1.7<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.0 | 14.0 |
| Derik Queen (NOP) | 99% | 25.5<br><sub>16,25,15,20,21</sub> | 12.3<br><sub>2,7,8,6,15</sub> |  | 7.8<br><sub>4,6,5,9,10</sub> |  | 3.0<br><sub>3,3,2,5,6</sub> |  | 0.4<br><sub>0,1,0,0,0</sub> |  | 1.2 | 1.1 | 2.5 | 23.2 |
| Bennedict Mathurin (NOP) | 88% | 23.6<br><sub>-,-,-,10,25</sub> | 11.2<br><sub>-,-,-,6,20</sub> |  | 3.5<br><sub>-,-,-,1,3</sub> |  | 1.8<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,1,2</sub> |  | 0.6 | 0.2 | 1.5 | 16.6 |
| Trendon Watford (NOP) | 98% | 22.5<br><sub>20,22,7,16,20</sub> | 7.2<br><sub>12,5,0,3,2</sub> |  | 4.1<br><sub>3,6,0,2,5</sub> |  | 1.9<br><sub>0,3,0,1,1</sub> |  | 0.4<br><sub>2,0,0,1,0</sub> |  | 0.6 | 0.5 | 1.2 | 13.1 |
| Yves Missi (NOP) | 99% | 19.6<br><sub>23,19,17,6,7</sub> | 6.2<br><sub>7,2,6,2,2</sub> |  | 6.3<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.7 |
| DeAndre Jordan (NOP) | 64% | 17.7<br><sub>-,1,17,15,19</sub> | 4.7<br><sub>-,0,2,0,7</sub> |  | 6.5<br><sub>-,0,7,6,5</sub> |  | 1.0<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 12.1 |
| Karlo Matkovic (NOP) | 67% | 15.7<br><sub>-,-,-,3,7</sub> | 5.4<br><sub>-,-,-,2,2</sub> |  | 3.4<br><sub>-,-,-,1,1</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 9.5 |
| Jaron Pierre Jr. (NOP) | 54% | 15.3<br><sub>-,-,-,-,-</sub> | 6.1<br><sub>-,-,-,-,-</sub> |  | 2.3<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 9.5 |
| Terance Mann (NOP) | 58% | 13.6<br><sub>-,-,-,8,7</sub> | 3.0<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.1<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.7 |

</details>

<details><summary>if Herbert Jones plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 99% | 36.5<br><sub>37,27,34,36,35</sub> | 25.1<br><sub>16,18,25,40,19</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.5 | 3.0 | 35.3 |
| Luka Doncic (LAL) | 99% | 36.2<br><sub>36,24,-,-,35</sub> | 36.4<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.6<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 7.9<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.8 | 0.6 | 4.4 | 50.8 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>20,22,32,36,30</sub> | 13.5<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.6<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.1<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.4 | 1.6 | 20.2 |
| Jake LaRavia (LAL) | 99% | 25.5<br><sub>33,18,28,24,18</sub> | 7.0<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>1,0,1,3,1</sub> |  | 0.8<br><sub>1,1,1,1,2</sub> |  | 1.2 | 0.6 | 0.9 | 13.1 |
| Matisse Thybulle (LAL) | 99% | 23.9<br><sub>23,16,27,29,24</sub> | 5.6<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.7<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.9<br><sub>1,0,3,1,0</sub> |  | 2.3 | 0.8 | 0.8 | 9.4 |
| Ziaire Williams (LAL) | 99% | 19.5<br><sub>23,18,19,18,16</sub> | 6.8<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>3,1,2,4,1</sub> |  | 1.0<br><sub>1,0,0,2,0</sub> |  | 0.9<br><sub>1,2,0,2,0</sub> |  | 0.8 | 0.3 | 0.7 | 10.5 |
| Sandro Mamukelashvili (LAL) | 99% | 17.6<br><sub>11,16,13,16,20</sub> | 6.7<br><sub>5,7,7,6,8</sub> |  | 4.1<br><sub>2,6,1,4,5</sub> |  | 1.2<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.6 | 0.5 | 0.6 | 12.0 |
| Collin Sexton (LAL) | 99% | 15.8<br><sub>12,13,20,20,8</sub> | 9.0<br><sub>10,10,14,11,6</sub> |  | 1.7<br><sub>1,0,4,1,0</sub> |  | 1.9<br><sub>1,1,5,1,3</sub> |  | 0.9<br><sub>2,2,2,1,0</sub> |  | 0.7 | 0.2 | 1.2 | 12.5 |
| Carson Cooper (LAL) | 52% | 13.8<br><sub>-,-,-,14,15</sub> | 3.2<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,5,1</sub> |  | 1.1<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 8.1 |
| Jarred Vanderbilt (LAL) | 52% | 11.1<br><sub>11,11,14,-,-</sub> | 2.2<br><sub>2,0,2,-,-</sub> |  | 3.6<br><sub>4,6,6,-,-</sub> |  | 0.8<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.7 | 0.2 | 0.5 | 6.6 |
| Adou Thiero (LAL) | 91% | 9.6<br><sub>-,16,9,12,2</sub> | 2.6<br><sub>-,3,0,3,0</sub> |  | 2.1<br><sub>-,6,1,3,0</sub> |  | 0.5<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.4 | 0.5 | 0.5 | 5.2 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.5<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 25% | 8.2<br><sub>-,7,-,-,-</sub> | 1.9<br><sub>-,2,-,-,-</sub> |  | 3.5<br><sub>-,3,-,-,-</sub> |  | 0.5<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.3 | 0.3 | 0.2 | 5.9 |
| Cameron Carr (LAL) | 58% | 7.7<br><sub>-,12,5,-,-</sub> | 3.5<br><sub>-,11,2,-,-</sub> |  | 1.1<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,1,1,-,-</sub> |  | 0.4<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.1 |
| Jaden Hardy (LAL) | 52% | 6.5<br><sub>-,6,6,-,2</sub> | 3.6<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.6<br><sub>-,2,1,-,0</sub> |  | 0.4<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 5.0 |
| Bronny James (LAL) | 52% | 6.0<br><sub>-,9,6,-,2</sub> | 1.9<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 33% | 5.7<br><sub>-,-,-,-,-</sub> | 1.7<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.2 |
| Jeremiah Fears (NOP) | 99% | 33.4<br><sub>36,39,32,29,30</sub> | 18.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 46% · u 53%</sub> | 4.3<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.7<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.2<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.4 | 3.1 | 28.4 |
| Jalen Green (NOP) | 99% | 30.6<br><sub>34,35,19,27,28</sub> | 18.4<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.4<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.9<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.3 | 2.5 | 25.3 |
| Bryce McGowens (NOP) | 91% | 26.7<br><sub>14,23,18,7,27</sub> | 10.0<br><sub>2,9,0,0,2</sub> |  | 3.0<br><sub>3,1,2,0,3</sub> |  | 1.7<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 1.2 | 0.3 | 1.1 | 14.6 |
| Derik Queen (NOP) | 99% | 26.6<br><sub>16,25,15,20,21</sub> | 14.0<br><sub>2,7,8,6,15</sub> |  | 8.3<br><sub>4,6,5,9,10</sub> |  | 3.2<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.3 | 1.1 | 2.7 | 25.5 |
| Bennedict Mathurin (NOP) | 88% | 24.9<br><sub>-,-,-,10,25</sub> | 12.4<br><sub>-,-,-,6,20</sub> |  | 3.8<br><sub>-,-,-,1,3</sub> |  | 1.9<br><sub>-,-,-,1,1</sub> |  | 1.0<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.6 | 18.1 |
| Herbert Jones (NOP) | 100% | 24.7<br><sub>12,17,19,21,17</sub> | 7.2<br><sub>3,5,3,4,1</sub> |  | 2.7<br><sub>1,2,0,5,1</sub> |  | 1.9<br><sub>2,0,0,0,2</sub> |  | 0.9<br><sub>1,1,0,0,0</sub> |  | 1.5 | 0.4 | 1.3 | 11.8 |
| Trendon Watford (NOP) | 98% | 23.4<br><sub>20,22,7,16,20</sub> | 7.5<br><sub>12,5,0,3,2</sub> |  | 4.4<br><sub>3,6,0,2,5</sub> |  | 1.9<br><sub>0,3,0,1,1</sub> |  | 0.5<br><sub>2,0,0,1,0</sub> |  | 0.7 | 0.5 | 1.4 | 13.8 |
| Yves Missi (NOP) | 99% | 19.6<br><sub>23,19,17,6,7</sub> | 6.2<br><sub>7,2,6,2,2</sub> |  | 6.4<br><sub>6,6,6,2,3</sub> |  | 1.1<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 1.0 | 0.9 | 13.7 |
| DeAndre Jordan (NOP) | 64% | 18.4<br><sub>-,1,17,15,19</sub> | 4.8<br><sub>-,0,2,0,7</sub> |  | 6.8<br><sub>-,0,7,6,5</sub> |  | 1.0<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.5 | 0.5 | 0.8 | 12.6 |
| Karlo Matkovic (NOP) | 67% | 17.2<br><sub>-,-,-,3,7</sub> | 6.0<br><sub>-,-,-,2,2</sub> |  | 3.7<br><sub>-,-,-,1,1</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.7 | 10.5 |
| Jaron Pierre Jr. (NOP) | 54% | 16.0<br><sub>-,-,-,-,-</sub> | 6.8<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.9 | 10.4 |
| Terance Mann (NOP) | 58% | 13.5<br><sub>-,-,-,8,7</sub> | 3.1<br><sub>-,-,-,6,2</sub> |  | 1.5<br><sub>-,-,-,1,0</sub> |  | 1.2<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 5.8 |

</details>

<details><summary>if Walker Kessler plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 99% | 34.4<br><sub>36,24,-,-,35</sub> | 34.5<br><sub>39,24,-,-,40</sub> | 33.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>6,2,-,-,3</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 8.0<br><sub>7,8,-,-,10</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.3<br><sub>5,4,-,-,6</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.7 | 0.5 | 4.2 | 48.7 |
| Austin Reaves (LAL) | 99% | 34.3<br><sub>37,27,34,36,35</sub> | 23.7<br><sub>16,18,25,40,19</sub> | 24.5 · –<br><sub>o 47% · u 53%</sub> | 4.1<br><sub>2,3,7,3,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.7<br><sub>6,4,6,9,7</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.5<br><sub>0,1,1,4,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0 | 0.4 | 3.0 | 33.5 |
| Walker Kessler (LAL) | 100% | 30.1<br><sub>34,25,28,34,33</sub> | 10.8<br><sub>17,5,7,5,13</sub> | 10.5 · – | 11.8<br><sub>20,4,15,11,14</sub> | 10.5 | 1.9<br><sub>3,0,1,3,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 3.0 | 1.4 | 24.5 |
| Quentin Grimes (LAL) | 99% | 27.9<br><sub>20,22,32,36,30</sub> | 12.0<br><sub>3,4,18,23,21</sub> | 10.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>3,4,2,3,6</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.9<br><sub>0,2,5,5,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>0,0,3,3,7</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.3 | 1.7 | 18.0 |
| Jake LaRavia (LAL) | 99% | 23.2<br><sub>33,18,28,24,18</sub> | 6.7<br><sub>9,4,5,8,15</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,3,5,4,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,0,1,3,1</sub> |  | 0.7<br><sub>1,1,1,1,2</sub> |  | 1.1 | 0.6 | 0.9 | 12.3 |
| Matisse Thybulle (LAL) | 99% | 20.8<br><sub>23,16,27,29,24</sub> | 5.2<br><sub>3,0,13,4,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>1,4,2,1,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.1<br><sub>3,0,0,2,2</sub> |  | 0.8<br><sub>1,0,3,1,0</sub> |  | 2.0 | 0.7 | 0.7 | 8.5 |
| Ziaire Williams (LAL) | 99% | 17.0<br><sub>23,18,19,18,16</sub> | 6.5<br><sub>5,16,4,10,2</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.4<br><sub>3,1,2,4,1</sub> |  | 0.8<br><sub>1,0,0,2,0</sub> |  | 0.8<br><sub>1,2,0,2,0</sub> |  | 0.7 | 0.2 | 0.6 | 9.7 |
| Sandro Mamukelashvili (LAL) | 99% | 15.9<br><sub>11,16,13,16,20</sub> | 6.6<br><sub>5,7,7,6,8</sub> |  | 3.6<br><sub>2,6,1,4,5</sub> |  | 1.1<br><sub>0,0,0,3,2</sub> |  | 0.7<br><sub>1,2,1,0,0</sub> |  | 0.5 | 0.4 | 0.6 | 11.3 |
| Collin Sexton (LAL) | 99% | 13.7<br><sub>12,13,20,20,8</sub> | 8.2<br><sub>10,10,14,11,6</sub> |  | 1.5<br><sub>1,0,4,1,0</sub> |  | 1.8<br><sub>1,1,5,1,3</sub> |  | 0.8<br><sub>2,2,2,1,0</sub> |  | 0.6 | 0.1 | 1.1 | 11.5 |
| Carson Cooper (LAL) | 52% | 11.3<br><sub>-,-,-,14,15</sub> | 2.8<br><sub>-,-,-,0,4</sub> |  | 3.3<br><sub>-,-,-,5,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.0<br><sub>-,-,-,0,0</sub> |  | 0.3 | 0.4 | 0.6 | 7.1 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Jarred Vanderbilt (LAL) | 52% | 7.7<br><sub>11,11,14,-,-</sub> | 1.6<br><sub>2,0,2,-,-</sub> |  | 2.6<br><sub>4,6,6,-,-</sub> |  | 0.6<br><sub>1,2,0,-,-</sub> |  | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.1 | 0.3 | 4.8 |
| Adou Thiero (LAL) | 91% | 7.3<br><sub>-,16,9,12,2</sub> | 2.3<br><sub>-,3,0,3,0</sub> |  | 1.7<br><sub>-,6,1,3,0</sub> |  | 0.4<br><sub>-,1,0,0,0</sub> |  | 0.1<br><sub>-,0,0,1,0</sub> |  | 0.3 | 0.4 | 0.4 | 4.3 |
| Kevon Looney (LAL) | 25% | 6.7<br><sub>-,7,-,-,-</sub> | 1.7<br><sub>-,2,-,-,-</sub> |  | 2.9<br><sub>-,3,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.2 | 5.0 |
| Cameron Carr (LAL) | 58% | 6.0<br><sub>-,12,5,-,-</sub> | 3.1<br><sub>-,11,2,-,-</sub> |  | 0.8<br><sub>-,2,1,-,-</sub> |  | 0.4<br><sub>-,1,1,-,-</sub> |  | 0.3<br><sub>-,3,0,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 4.3 |
| Jaden Hardy (LAL) | 52% | 6.0<br><sub>-,6,6,-,2</sub> | 3.9<br><sub>-,6,0,-,3</sub> |  | 0.7<br><sub>-,0,0,-,1</sub> |  | 0.7<br><sub>-,2,1,-,0</sub> |  | 0.5<br><sub>-,2,0,-,1</sub> |  | 0.2 | 0.1 | 0.5 | 5.2 |
| Bronny James (LAL) | 52% | 5.4<br><sub>-,9,6,-,2</sub> | 2.0<br><sub>-,0,7,-,0</sub> |  | 0.4<br><sub>-,0,1,-,0</sub> |  | 0.2<br><sub>-,0,0,-,0</sub> |  | 0.1<br><sub>-,0,1,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 2.6 |
| Chris Manon (LAL) | 33% | 5.3<br><sub>-,-,-,-,-</sub> | 1.6<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.1 |
| Jeremiah Fears (NOP) | 99% | 34.3<br><sub>36,39,32,29,30</sub> | 19.4<br><sub>16,24,15,14,8</sub> | 17.5 · –<br><sub>o 46% · u 53%</sub> | 4.4<br><sub>3,5,5,4,3</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 5.9<br><sub>5,6,4,6,3</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 1.3<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 35% · u 65%</sub> | 1.4 | 0.5 | 3.4 | 29.8 |
| Jalen Green (NOP) | 99% | 31.8<br><sub>34,35,19,27,28</sub> | 19.5<br><sub>16,19,11,14,19</sub> | 17.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>4,0,1,1,2</sub> | 3.5<br><sub>o 43% · u 57%</sub> | 3.7<br><sub>5,1,0,1,1</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.2 | 0.3 | 2.8 | 26.9 |
| Bryce McGowens (NOP) | 91% | 29.2<br><sub>14,23,18,7,27</sub> | 11.5<br><sub>2,9,0,0,2</sub> |  | 3.3<br><sub>3,1,2,0,3</sub> |  | 1.9<br><sub>1,1,0,0,1</sub> |  | 1.2<br><sub>0,0,0,0,0</sub> |  | 1.4 | 0.3 | 1.3 | 16.6 |
| Derik Queen (NOP) | 99% | 27.8<br><sub>16,25,15,20,21</sub> | 14.9<br><sub>2,7,8,6,15</sub> |  | 8.7<br><sub>4,6,5,9,10</sub> |  | 3.3<br><sub>3,3,2,5,6</sub> |  | 0.5<br><sub>0,1,0,0,0</sub> |  | 1.4 | 1.2 | 2.8 | 26.9 |
| Bennedict Mathurin (NOP) | 88% | 26.9<br><sub>-,-,-,10,25</sub> | 13.9<br><sub>-,-,-,6,20</sub> |  | 4.1<br><sub>-,-,-,1,3</sub> |  | 2.0<br><sub>-,-,-,1,1</sub> |  | 1.1<br><sub>-,-,-,1,2</sub> |  | 0.7 | 0.2 | 1.8 | 20.0 |
| Trendon Watford (NOP) | 98% | 26.7<br><sub>20,22,7,16,20</sub> | 8.9<br><sub>12,5,0,3,2</sub> |  | 5.1<br><sub>3,6,0,2,5</sub> |  | 2.2<br><sub>0,3,0,1,1</sub> |  | 0.6<br><sub>2,0,0,1,0</sub> |  | 0.8 | 0.5 | 1.6 | 16.2 |
| Yves Missi (NOP) | 99% | 22.6<br><sub>23,19,17,6,7</sub> | 7.4<br><sub>7,2,6,2,2</sub> |  | 7.4<br><sub>6,6,6,2,3</sub> |  | 1.3<br><sub>0,4,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.1 | 16.1 |
| DeAndre Jordan (NOP) | 64% | 21.7<br><sub>-,1,17,15,19</sub> | 5.5<br><sub>-,0,2,0,7</sub> |  | 8.0<br><sub>-,0,7,6,5</sub> |  | 1.2<br><sub>-,0,0,0,3</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.6 | 0.6 | 1.1 | 14.7 |
| Karlo Matkovic (NOP) | 67% | 19.9<br><sub>-,-,-,3,7</sub> | 6.8<br><sub>-,-,-,2,2</sub> |  | 4.3<br><sub>-,-,-,1,1</sub> |  | 0.9<br><sub>-,-,-,0,1</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.6 | 0.7 | 0.8 | 12.0 |
| Jaron Pierre Jr. (NOP) | 54% | 18.8<br><sub>-,-,-,-,-</sub> | 8.2<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.3 |
| Terance Mann (NOP) | 58% | 15.8<br><sub>-,-,-,8,7</sub> | 3.6<br><sub>-,-,-,6,2</sub> |  | 1.9<br><sub>-,-,-,1,0</sub> |  | 1.3<br><sub>-,-,-,1,0</sub> |  | 0.3<br><sub>-,-,-,2,0</sub> |  | 0.5 | 0.2 | 0.7 | 6.8 |

</details>


### MIA @ OKC
Out: Chet Holmgren (OKC), Ajay Mitchell (OKC), Cason Wallace (OKC), Jalen Williams (OKC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.8–117.6 | MIA 39% | 2.59 / 1.63 | OKC -4.5 | 231.5 | OKC -2.5 covers 55%; o226.5 60% |
| Expected (weighted by chance each plays) | 113.6–117.7 | MIA 38% | 2.63 / 1.61 | OKC -4.5 | 231.5 | OKC -2.5 covers 56%; o226.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tim Hardaway Jr. (MIA) | Questionable | 55% | 13.1 | 6.1 | 1.4 | 0.7 | 0.9 | 0.3 | 0.1 | 0.4 | 8.1 | small |

<details><summary>MIA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bam Adebayo | 99% | 35.5<br><sub>36,28,22,36,36</sub> | 19.2<br><sub>24,4,10,26,17</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 9.4<br><sub>8,6,7,10,6</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>0,7,2,6,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>0,0,0,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.2 | 0.6 | 2.1 | 32.2 |
| Davion Mitchell | 91% | 35.0<br><sub>33,32,20,37,37</sub> | 13.3<br><sub>14,12,4,11,11</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 2.8<br><sub>3,2,3,2,4</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 8.1<br><sub>9,9,2,6,9</sub> | 7.5<br><sub>o 52% · u 48%</sub> | 1.7<br><sub>1,1,1,1,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 2.3 | 24.2 |
| Giannis Antetokounmpo | 97% | 34.2<br><sub>29,25,28,35,34</sub> | 25.8<br><sub>24,28,21,27,12</sub> | 25.5 · –<br><sub>o 48% · u 52%</sub> | 12.3<br><sub>9,9,7,10,9</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.3<br><sub>4,3,1,5,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.8<br><sub>1,2,2,3,0</sub> | 0.5<br><sub>o 52% · u 48%</sub> | 1.0 | 1.1 | 3.3 | 43.5 |
| Klay Thompson | 99% | 25.2<br><sub>30,23,19,22,26</sub> | 12.7<br><sub>18,14,2,16,13</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>1,3,2,1,1</sub> |  | 1.7<br><sub>2,1,2,0,1</sub> |  | 2.5<br><sub>4,3,0,3,4</sub> | 3.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.6 | 1.0 | 16.4 |
| Pelle Larsson | 98% | 24.9<br><sub>33,24,18,25,18</sub> | 10.1<br><sub>20,11,4,13,10</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>10,0,1,4,3</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.4<br><sub>2,4,0,2,1</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 0.9<br><sub>2,2,0,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 0.7 | 0.2 | 1.5 | 15.4 |
| Andrew Wiggins | 88% | 17.4<br><sub>18,14,27,24,6</sub> | 7.0<br><sub>5,7,9,8,0</sub> | 5.5 · –<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>1,1,3,2,0</sub> |  | 1.1<br><sub>3,1,0,0,1</sub> |  | 0.9<br><sub>1,1,1,2,0</sub> |  | 0.5 | 0.4 | 0.8 | 10.4 |
| Nikola Jovic | 96% | 16.7<br><sub>22,17,18,12,22</sub> | 6.3<br><sub>10,4,5,2,6</sub> |  | 2.8<br><sub>2,2,0,2,4</sub> |  | 2.1<br><sub>4,0,2,3,4</sub> |  | 0.8<br><sub>2,1,1,0,1</sub> |  | 0.4 | 0.3 | 0.9 | 11.2 |
| Ryan Conwell | 99% | 15.3<br><sub>15,13,18,26,4</sub> | 5.9<br><sub>3,8,3,9,0</sub> |  | 1.2<br><sub>1,1,2,1,0</sub> |  | 1.1<br><sub>4,0,4,2,0</sub> |  | 0.9<br><sub>1,2,1,2,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.2 |
| Myron Gardner | 67% | 14.1<br><sub>5,16,8,-,26</sub> | 5.0<br><sub>2,5,6,-,17</sub> |  | 3.2<br><sub>2,2,1,-,7</sub> |  | 0.9<br><sub>0,1,0,-,1</sub> |  | 0.7<br><sub>0,1,2,-,5</sub> |  | 0.5 | 0.3 | 0.7 | 9.2 |
| Bobby Portis | 99% | 12.8<br><sub>19,16,20,12,4</sub> | 5.9<br><sub>8,2,8,11,0</sub> |  | 3.4<br><sub>4,4,2,4,0</sub> |  | 0.7<br><sub>1,1,2,1,1</sub> |  | 0.8<br><sub>2,0,2,3,0</sub> |  | 0.3 | 0.2 | 0.5 | 10.1 |
| Dru Smith | 76% | 11.8<br><sub>-,7,24,10,9</sub> | 3.3<br><sub>-,0,7,0,5</sub> |  | 1.5<br><sub>-,0,4,2,1</sub> |  | 1.8<br><sub>-,2,4,6,0</sub> |  | 0.2<br><sub>-,0,1,0,1</sub> |  | 0.8 | 0.2 | 0.7 | 6.7 |
| Simone Fontecchio | 48% | 7.5<br><sub>-,7,4,-,-</sub> | 3.5<br><sub>-,0,0,-,-</sub> |  | 1.3<br><sub>-,2,1,-,-</sub> |  | 0.5<br><sub>-,0,0,-,-</sub> |  | 0.4<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 5.3 |
| Keshad Johnson | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.5 |
| Nick Richards | 48% | 5.9<br><sub>-,7,4,-,-</sub> | 2.8<br><sub>-,2,0,-,-</sub> |  | 2.0<br><sub>-,2,1,-,-</sub> |  | 0.2<br><sub>-,0,0,-,-</sub> |  | 0.1<br><sub>-,0,0,-,-</sub> |  | 0.1 | 0.2 | 0.5 | 5.1 |

</details>

<details><summary>OKC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Shai Gilgeous-Alexander | 99% | 35.2<br><sub>36,35,38,-,35</sub> | 34.9<br><sub>31,20,38,-,40</sub> | 31.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>2,4,4,-,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 6.8<br><sub>4,4,7,-,9</sub> | 5.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>1,3,2,-,3</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 1.4 | 1.0 | 2.6 | 45.9 |
| Jared McCain | 99% | 31.4<br><sub>31,34,34,31,32</sub> | 19.4<br><sub>15,22,31,29,16</sub> | 17.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 2.2<br><sub>2,3,1,5,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 3.0<br><sub>2,4,5,5,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.2 | 1.5 | 24.8 |
| Isaiah Hartenstein | 72% | 29.2<br><sub>34,32,32,-,32</sub> | 10.1<br><sub>19,13,8,-,16</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 11.3<br><sub>12,11,9,-,8</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 3.8<br><sub>2,6,2,-,4</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.4<br><sub>2,1,2,-,2</sub> | 0.5<br><sub>o 35% · u 65%</sub> | 1.0 | 0.8 | 1.7 | 25.2 |
| Aday Mara | 91% | 27.3<br><sub>30,31,25,29,30</sub> | 13.1<br><sub>16,25,13,13,13</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 8.9<br><sub>7,7,10,6,11</sub> | 8.5<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>6,7,0,2,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.1<br><sub>0,0,0,1,0</sub> |  | 0.6 | 1.8 | 1.6 | 24.5 |
| Kenrich Williams | 99% | 25.5<br><sub>26,32,28,24,23</sub> | 9.9<br><sub>14,10,2,10,5</sub> | 8.5 · –<br><sub>o 51% · u 49%</sub> | 4.4<br><sub>2,8,6,3,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 2.1<br><sub>0,5,3,2,0</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4<br><sub>2,2,0,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 0.7 | 16.4 |
| Bennett Stirtz | 99% | 24.5<br><sub>25,24,18,36,24</sub> | 10.9<br><sub>5,10,2,19,13</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>2,5,1,5,4</sub> |  | 2.4<br><sub>3,3,2,8,1</sub> |  | 1.8<br><sub>1,2,0,3,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.2 | 0.7 | 16.0 |
| Alex Caruso | 58% | 24.3<br><sub>-,-,30,-,29</sub> | 10.7<br><sub>-,-,7,-,11</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 3.5<br><sub>-,-,2,-,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.3<br><sub>-,-,5,-,6</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>-,-,0,-,1</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.5 | 1.2 | 17.5 |
| Micah Peavy | 76% | 15.2<br><sub>-,4,16,31,-</sub> | 3.8<br><sub>-,0,7,8,-</sub> |  | 3.1<br><sub>-,1,2,7,-</sub> |  | 0.7<br><sub>-,0,1,2,-</sub> |  | 0.3<br><sub>-,0,2,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 7.6 |
| Nikola Topic | 96% | 15.1<br><sub>17,13,12,22,17</sub> | 6.0<br><sub>5,2,6,20,2</sub> |  | 1.9<br><sub>2,4,2,3,1</sub> |  | 2.6<br><sub>3,2,4,1,2</sub> |  | 0.5<br><sub>1,0,0,5,0</sub> |  | 0.6 | 0.1 | 1.3 | 10.4 |
| Nique Clifford | 96% | 14.5<br><sub>20,23,7,18,13</sub> | 4.5<br><sub>12,6,0,2,0</sub> |  | 2.3<br><sub>1,2,1,4,1</sub> |  | 0.9<br><sub>2,1,1,0,1</sub> |  | 0.3<br><sub>2,0,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 7.7 |
| Jaylin Williams | 52% | 13.8<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 9.1 |
| Josh Dix | 72% | 11.8<br><sub>16,11,-,26,4</sub> | 2.7<br><sub>0,0,-,8,0</sub> |  | 1.5<br><sub>5,0,-,6,0</sub> |  | 0.8<br><sub>2,1,-,1,0</sub> |  | 0.2<br><sub>0,0,-,2,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.0 |
| Brooks Barnhizer | 66% | 7.2<br><sub>4,-,-,23,1</sub> | 2.4<br><sub>0,-,-,10,0</sub> |  | 1.7<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>0,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,1,0</sub> |  | 0.3 | 0.1 | 0.3 | 4.6 |

</details>


### NYK @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), OG Anunoby (NYK), Mohamed Diawara (NYK), Miles McBride (NYK), Landry Shamet (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Ryan Dunn REB under 4.5 | NYK @ PHX | draftkings | 2.15 | 2.12 | 1.73 | 57.9% | 43.5% | 47.2% | +1.4% | +24.4% | 0.3% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.7–110.6 | NYK 40% | 2.53 / 1.65 | PHX -4.5 | 217.5 | PHX -1.5 covers 57%; o212.5 60% |
| Expected (weighted by chance each plays) | 108.2–109.1 | NYK 48% | 2.09 / 1.92 | PHX -1.5 | 217.5 | PHX -1.5 covers 49%; o212.5 60% |
| if Jalen Brunson plays | 109.3–108.1 | NYK 54% | 1.86 / 2.16 | PHX +1.5 | 217.5 | PHX -1.5 covers 43%; o212.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 15.0 | 4.6 | 0.5 | 1.0 | 0.6 | 0.5 | 0.3 | 0.6 | 6.0 | small |
| Jalen Brunson (NYK) | Questionable | 55% | 37.8 | 30.0 | 3.3 | 6.6 | 2.5 | 0.9 | 0.2 | 3.1 | 39.9 | full tables below |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Mikal Bridges | 99% | 35.8<br><sub>36,40,38,36,33</sub> | 18.5<br><sub>14,27,0,27,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.9<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>5,4,5,2,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.3<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.5 | 2.0 | 26.6 |
| Karl-Anthony Towns | 99% | 34.8<br><sub>36,38,35,35,37</sub> | 25.2<br><sub>22,22,15,24,20</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 13.7<br><sub>19,15,11,13,13</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 5.5<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.3 | 44.3 |
| Josh Hart | 99% | 34.2<br><sub>35,41,33,35,35</sub> | 13.4<br><sub>9,11,17,3,15</sub> |  | 7.3<br><sub>8,7,10,11,7</sub> |  | 6.2<br><sub>4,9,3,6,6</sub> |  | 1.6<br><sub>2,1,3,1,3</sub> |  | 1.3 | 0.2 | 2.5 | 26.9 |
| Jose Alvarado | 91% | 27.4<br><sub>29,16,24,16,13</sub> | 11.8<br><sub>10,6,9,7,2</sub> |  | 3.1<br><sub>3,1,3,2,2</sub> |  | 4.1<br><sub>5,0,1,4,5</sub> |  | 1.8<br><sub>2,2,1,1,0</sub> |  | 1.1 | 0.2 | 1.7 | 19.0 |
| Jordan Clarkson | 88% | 25.4<br><sub>-,-,15,14,10</sub> | 13.2<br><sub>-,-,4,3,5</sub> |  | 3.3<br><sub>-,-,2,2,2</sub> |  | 2.0<br><sub>-,-,0,2,0</sub> |  | 1.2<br><sub>-,-,0,1,1</sub> |  | 0.7 | 0.1 | 1.7 | 18.4 |
| Tyler Kolek | 67% | 23.6<br><sub>20,10,2,1,-</sub> | 9.9<br><sub>13,0,0,0,-</sub> |  | 2.9<br><sub>1,2,1,0,-</sub> |  | 5.3<br><sub>2,2,1,0,-</sub> |  | 1.2<br><sub>3,0,0,0,-</sub> |  | 0.8 | 0.1 | 1.6 | 18.1 |
| Pacome Dadiet | 88% | 23.6<br><sub>14,17,10,6,3</sub> | 9.5<br><sub>12,2,4,2,0</sub> |  | 2.8<br><sub>0,1,1,1,0</sub> |  | 1.6<br><sub>1,1,0,0,0</sub> |  | 1.2<br><sub>3,0,0,0,0</sub> |  | 0.6 | 0.2 | 0.9 | 13.9 |
| Dalton Knecht | 52% | 21.6<br><sub>17,-,-,1,-</sub> | 9.1<br><sub>3,-,-,0,-</sub> |  | 3.1<br><sub>3,-,-,0,-</sub> |  | 1.2<br><sub>0,-,-,0,-</sub> |  | 1.4<br><sub>1,-,-,0,-</sub> |  | 0.5 | 0.3 | 0.9 | 13.4 |
| James Wiseman | 91% | 20.4<br><sub>12,8,10,13,8</sub> | 8.0<br><sub>2,5,2,2,6</sub> |  | 6.5<br><sub>2,2,2,5,2</sub> |  | 1.1<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.3 | 15.6 |
| Andre Drummond | 38% | 18.6<br><sub>-,2,-,-,-</sub> | 6.5<br><sub>-,0,-,-,-</sub> |  | 7.8<br><sub>-,0,-,-,-</sub> |  | 1.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.6 | 0.6 | 1.2 | 15.6 |
| Jaden Akins | 38% | 14.5<br><sub>6,-,-,-,-</sub> | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 1.9 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 35.5<br><sub>37,28,38,39,38</sub> | 26.7<br><sub>40,26,31,32,36</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 5.2<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 35.1 |
| Miles Bridges | 99% | 32.8<br><sub>38,27,38,35,40</sub> | 17.2<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.5 | 1.4 | 26.1 |
| Dejounte Murray | 99% | 25.7<br><sub>31,17,22,30,21</sub> | 12.5<br><sub>18,3,9,23,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,2,0,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,3,1,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.2 | 2.3 | 20.0 |
| Collin Gillespie | 99% | 25.3<br><sub>-,-,27,17,27</sub> | 11.3<br><sub>-,-,14,11,19</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,3,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.7<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 1.3 | 18.1 |
| Jordan Goodwin | 99% | 23.0<br><sub>24,24,26,23,27</sub> | 8.3<br><sub>9,6,16,1,3</sub> |  | 4.5<br><sub>6,3,3,5,7</sub> |  | 2.2<br><sub>2,2,2,3,1</sub> |  | 1.3<br><sub>2,2,3,0,1</sub> |  | 1.1 | 0.2 | 0.7 | 14.9 |
| Ryan Dunn | 99% | 20.7<br><sub>18,21,23,29,20</sub> | 5.7<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.8 | 0.4 | 0.6 | 11.3 |
| Khaman Maluach | 99% | 20.6<br><sub>23,17,18,29,19</sub> | 6.9<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>7,4,6,9,8</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.0 | 14.1 |
| Oso Ighodaro | 99% | 20.1<br><sub>23,27,29,18,13</sub> | 5.2<br><sub>4,4,4,4,4</sub> |  | 4.2<br><sub>9,4,1,3,6</sub> |  | 1.9<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.9 | 11.4 |
| Luke Kennard | 99% | 17.1<br><sub>18,13,15,15,21</sub> | 6.2<br><sub>12,0,2,2,9</sub> |  | 1.8<br><sub>2,1,2,1,1</sub> |  | 1.4<br><sub>2,1,0,2,1</sub> |  | 0.9<br><sub>2,0,0,0,3</sub> |  | 0.4 | 0.1 | 0.6 | 9.3 |
| Jamaree Bouyea | 63% | 8.7<br><sub>15,31,-,2,-</sub> | 3.2<br><sub>6,11,-,0,-</sub> |  | 1.1<br><sub>1,4,-,0,-</sub> |  | 1.2<br><sub>4,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.5 |
| Rasheer Fleming | 91% | 7.9<br><sub>13,22,4,5,6</sub> | 2.6<br><sub>1,7,0,0,0</sub> |  | 1.5<br><sub>5,5,1,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Drew Timme | 88% | 7.9<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Pat Spencer | 47% | 6.4<br><sub>-,9,-,-,-</sub> | 2.4<br><sub>-,7,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 1.0<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.3 |
| Duop Reath | 48% | 5.6<br><sub>-,4,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.2 | 0.3 | 3.6 |

</details>

<details><summary>if Jalen Brunson plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson (NYK) | 100% | 37.8<br><sub>-,38,38,36,39</sub> | 30.0<br><sub>-,29,32,27,23</sub> | 25.5 · – | 3.3<br><sub>-,2,7,3,4</sub> | 2.5 | 6.6<br><sub>-,7,5,7,6</sub> | 5.5 | 2.5<br><sub>-,2,1,1,1</sub> | 2.5 | 0.9 | 0.2 | 3.1 | 39.9 |
| Mikal Bridges (NYK) | 99% | 36.6<br><sub>36,40,38,36,33</sub> | 16.4<br><sub>14,27,0,27,14</sub> | 15.5 · –<br><sub>o 51% · u 49%</sub> | 3.7<br><sub>6,1,6,0,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>5,4,5,2,0</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>2,7,0,3,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.2 | 0.6 | 1.6 | 23.6 |
| Josh Hart (NYK) | 99% | 35.4<br><sub>35,41,33,35,35</sub> | 11.4<br><sub>9,11,17,3,15</sub> |  | 7.5<br><sub>8,7,10,11,7</sub> |  | 5.2<br><sub>4,9,3,6,6</sub> |  | 1.6<br><sub>2,1,3,1,3</sub> |  | 1.3 | 0.3 | 1.8 | 24.0 |
| Karl-Anthony Towns (NYK) | 99% | 35.4<br><sub>36,38,35,35,37</sub> | 22.3<br><sub>22,22,15,24,20</sub> | 20.5 · –<br><sub>o 51% · u 49%</sub> | 13.1<br><sub>19,15,11,13,13</sub> | 13.5<br><sub>o 47% · u 53%</sub> | 4.6<br><sub>6,3,2,4,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>2,0,1,2,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.9 | 0.7 | 3.0 | 40.0 |
| Jose Alvarado (NYK) | 91% | 21.1<br><sub>29,16,24,16,13</sub> | 7.9<br><sub>10,6,9,7,2</sub> |  | 2.3<br><sub>3,1,3,2,2</sub> |  | 2.8<br><sub>5,0,1,4,5</sub> |  | 1.2<br><sub>2,2,1,1,0</sub> |  | 0.9 | 0.2 | 1.0 | 13.0 |
| Jordan Clarkson (NYK) | 88% | 17.5<br><sub>-,-,15,14,10</sub> | 8.0<br><sub>-,-,4,3,5</sub> |  | 2.3<br><sub>-,-,2,2,2</sub> |  | 1.2<br><sub>-,-,0,2,0</sub> |  | 0.7<br><sub>-,-,0,1,1</sub> |  | 0.5 | 0.1 | 0.9 | 11.4 |
| Pacome Dadiet (NYK) | 88% | 15.9<br><sub>14,17,10,6,3</sub> | 5.5<br><sub>12,2,4,2,0</sub> |  | 2.0<br><sub>0,1,1,1,0</sub> |  | 1.0<br><sub>1,1,0,0,0</sub> |  | 0.7<br><sub>3,0,0,0,0</sub> |  | 0.4 | 0.2 | 0.5 | 8.5 |
| Tyler Kolek (NYK) | 67% | 15.9<br><sub>20,10,2,1,-</sub> | 5.5<br><sub>13,0,0,0,-</sub> |  | 2.0<br><sub>1,2,1,0,-</sub> |  | 3.4<br><sub>2,2,1,0,-</sub> |  | 0.7<br><sub>3,0,0,0,-</sub> |  | 0.5 | 0.1 | 0.8 | 10.9 |
| Dalton Knecht (NYK) | 52% | 14.4<br><sub>17,-,-,1,-</sub> | 5.1<br><sub>3,-,-,0,-</sub> |  | 2.1<br><sub>3,-,-,0,-</sub> |  | 0.7<br><sub>0,-,-,0,-</sub> |  | 0.7<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.5 | 8.0 |
| James Wiseman (NYK) | 91% | 14.4<br><sub>12,8,10,13,8</sub> | 4.8<br><sub>2,5,2,2,6</sub> |  | 4.5<br><sub>2,2,2,5,2</sub> |  | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.6 | 0.8 | 9.9 |
| Andre Drummond (NYK) | 38% | 13.6<br><sub>-,2,-,-,-</sub> | 4.0<br><sub>-,0,-,-,-</sub> |  | 5.8<br><sub>-,0,-,-,-</sub> |  | 0.8<br><sub>-,0,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.5 | 0.6 | 0.7 | 10.5 |
| Jaden Akins (NYK) | 38% | 9.1<br><sub>6,-,-,-,-</sub> | 0.4<br><sub>0,-,-,-,-</sub> |  | 0.3<br><sub>0,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.2 | 0.4 | 1.2 |
| Devin Booker (PHX) | 99% | 35.5<br><sub>37,28,38,39,38</sub> | 26.5<br><sub>40,26,31,32,36</sub> | 27.5 · –<br><sub>o 49% · u 51%</sub> | 3.3<br><sub>4,2,5,1,1</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 5.2<br><sub>7,1,4,4,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>3,2,4,5,5</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 0.8 | 0.2 | 3.0 | 35.0 |
| Miles Bridges (PHX) | 99% | 32.8<br><sub>38,27,38,35,40</sub> | 17.1<br><sub>23,8,16,21,33</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 6.2<br><sub>4,4,5,8,6</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.7<br><sub>1,0,4,2,6</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>3,0,2,1,6</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.7 | 0.5 | 1.3 | 26.0 |
| Dejounte Murray (PHX) | 99% | 25.7<br><sub>31,17,22,30,21</sub> | 12.4<br><sub>18,3,9,23,9</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 3.5<br><sub>5,2,0,2,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 4.0<br><sub>5,3,1,6,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 1.1<br><sub>0,1,1,3,1</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 1.0 | 0.2 | 2.3 | 19.9 |
| Collin Gillespie (PHX) | 99% | 25.4<br><sub>-,-,27,17,27</sub> | 11.2<br><sub>-,-,14,11,19</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 3.2<br><sub>-,-,3,0,2</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 3.6<br><sub>-,-,5,2,4</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 2.0<br><sub>-,-,4,2,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.2 | 1.3 | 18.0 |
| Jordan Goodwin (PHX) | 99% | 23.0<br><sub>24,24,26,23,27</sub> | 8.2<br><sub>9,6,16,1,3</sub> |  | 4.4<br><sub>6,3,3,5,7</sub> |  | 2.2<br><sub>2,2,2,3,1</sub> |  | 1.3<br><sub>2,2,3,0,1</sub> |  | 1.1 | 0.2 | 0.8 | 14.8 |
| Ryan Dunn (PHX) | 99% | 20.7<br><sub>18,21,23,29,20</sub> | 5.6<br><sub>4,6,7,14,3</sub> | 5.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>1,5,5,7,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>0,0,2,3,2</sub> |  | 0.6<br><sub>0,0,1,1,1</sub> |  | 0.8 | 0.4 | 0.6 | 11.2 |
| Khaman Maluach (PHX) | 99% | 20.7<br><sub>23,17,18,29,19</sub> | 6.8<br><sub>2,4,10,2,2</sub> | 7.5 · –<br><sub>o 45% · u 55%</sub> | 6.4<br><sub>7,4,6,9,8</sub> | 7.5<br><sub>o 42% · u 58%</sub> | 0.7<br><sub>1,0,0,2,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.0 | 1.0 | 14.0 |
| Oso Ighodaro (PHX) | 99% | 20.1<br><sub>23,27,29,18,13</sub> | 5.2<br><sub>4,4,4,4,4</sub> |  | 4.2<br><sub>9,4,1,3,6</sub> |  | 1.9<br><sub>3,3,2,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.9 | 11.3 |
| Luke Kennard (PHX) | 99% | 17.0<br><sub>18,13,15,15,21</sub> | 6.1<br><sub>12,0,2,2,9</sub> |  | 1.8<br><sub>2,1,2,1,1</sub> |  | 1.3<br><sub>2,1,0,2,1</sub> |  | 0.8<br><sub>2,0,0,0,3</sub> |  | 0.4 | 0.1 | 0.6 | 9.2 |
| Jamaree Bouyea (PHX) | 63% | 8.5<br><sub>15,31,-,2,-</sub> | 3.1<br><sub>6,11,-,0,-</sub> |  | 1.1<br><sub>1,4,-,0,-</sub> |  | 1.2<br><sub>4,2,-,0,-</sub> |  | 0.1<br><sub>0,1,-,0,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Rasheer Fleming (PHX) | 91% | 8.0<br><sub>13,22,4,5,6</sub> | 2.6<br><sub>1,7,0,0,0</sub> |  | 1.5<br><sub>5,5,1,1,2</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.2 | 0.2 | 0.3 | 4.3 |
| Drew Timme (PHX) | 88% | 7.9<br><sub>-,-,-,-,9</sub> | 3.0<br><sub>-,-,-,-,5</sub> |  | 1.3<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,1</sub> |  | 0.2<br><sub>-,-,-,-,1</sub> |  | 0.2 | 0.1 | 0.4 | 4.9 |
| Pat Spencer (PHX) | 47% | 6.4<br><sub>-,9,-,-,-</sub> | 2.4<br><sub>-,7,-,-,-</sub> |  | 0.8<br><sub>-,1,-,-,-</sub> |  | 1.1<br><sub>-,1,-,-,-</sub> |  | 0.1<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.3 |
| Duop Reath (PHX) | 48% | 5.6<br><sub>-,4,-,-,-</sub> | 2.2<br><sub>-,0,-,-,-</sub> |  | 1.1<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-31/`._
