# NBA model · Sun 27 Dec 2026 (US date)

Updated **Mon 28 Dec, 11:13 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-27/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

_No bets clear the edge threshold right now._

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| T.J. McConnell AST over 11.5 (12+) | IND @ DEN | draftkings | 30.00 | 19.05 | 7.95 | 12.6% | 3.1% | 5.2% | +57.6% | +277.4% | 0.5% |
| T.J. McConnell PA over 29.5 (30+) | IND @ DEN | draftkings | 21.00 | 15.31 | 7.32 | 13.7% | 4.5% | 6.5% | +37.1% | +186.7% | 0.5% |
| T.J. McConnell REB over 5.5 (6+) | IND @ DEN | draftkings | 15.80 | 13.02 | 7.29 | 13.7% | 5.9% | 7.7% | +21.3% | +116.7% | 0.4% |
| T.J. McConnell PTS over 19.5 (20+) | IND @ DEN | draftkings | 12.60 | 10.75 | 6.36 | 15.7% | 7.4% | 9.3% | +17.1% | +98.2% | 0.4% |
| Kelly Oubre Jr. AST over 3.5 (4+) | IND @ DEN | draftkings | 15.60 | 13.44 | 8.06 | 12.4% | 6.0% | 7.4% | +16.1% | +93.5% | 0.3% |
| IND to win | IND @ DEN | draftkings | 4.95 | 4.51 | 4.06 | 24.6% | 22.1% | 22.1% | +9.7% | +21.8% | 0.6% |
| T.J. McConnell PTS over 24.5 (25+) | IND @ DEN | draftkings | 29.00 | 26.53 | 17.72 | 5.6% | 3.2% | 3.8% | +9.3% | +63.6% | 0.1% |
| Stephen Curry PRA over 54.5 (55+) | MIN @ GSW | draftkings | 17.00 | 15.60 | 10.50 | 9.5% | 5.5% | 6.4% | +8.9% | +61.9% | 0.1% |
| Andrew Nembhard AST over 13.5 (14+) | IND @ DEN | draftkings | 13.40 | 12.33 | 8.33 | 12.0% | 7.0% | 8.1% | +8.7% | +60.8% | 0.2% |
| Stephen Curry PRA over 59.5 (60+) | MIN @ GSW | draftkings | 27.00 | 25.19 | 17.55 | 5.7% | 3.5% | 4.0% | +7.1% | +53.8% | 0.1% |
| Jaden McDaniels AST over 7.5 (8+) | MIN @ GSW | draftkings | 15.00 | 14.25 | 10.26 | 9.7% | 6.2% | 7.0% | +5.4% | +46.2% | 0.1% |
| Rudy Gobert PRA over 34.5 (35+) | MIN @ GSW | draftkings | 8.00 | 7.60 | 5.50 | 18.2% | 11.7% | 13.2% | +5.2% | +45.4% | 0.2% |
| Stephen Curry PRA over 49.5 (50+) | MIN @ GSW | draftkings | 9.00 | 8.56 | 6.20 | 16.1% | 10.4% | 11.7% | +5.1% | +45.1% | 0.2% |
| Brook Lopez PTS over 24.5 (25+) | PHI @ LAC | draftkings | 19.80 | 18.83 | 13.67 | 7.3% | 4.7% | 5.3% | +5.1% | +44.8% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| LAL to win | MEM @ LAL | draftkings | 2.00 | Luka Doncic | 42.0% | 60.8% | +9.7% |
| Baba Miller AST over 3.5 (4+) | PHI @ LAC | draftkings | 3.60 | Baba Miller | void | 44.4% | +8.6% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| T.J. McConnell PA over 19.5 (20+) | IND @ DEN | draftkings | 3.85 | 3.33 | 2.01 | 49.7% | 24.3% | 30.0% | +15.6% | +91.4% | 1.4% |
| T.J. McConnell AST over 5.5 (6+) | IND @ DEN | draftkings | 2.53 | 2.29 | 1.49 | 67.0% | 36.9% | 43.7% | +10.6% | +69.5% | 1.7% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| IND @ DEN | Mon 28 Dec 12:00 | 111.7–121.6 | IND 25% | 4.06 / 1.33 | DEN -9.5 | 233.5 | DEN -11.5 covers 46%; o231.5 53% |
| MIN @ GSW | Mon 28 Dec 12:30 | 111.5–116.2 | MIN 37% | 2.70 / 1.59 | GSW -4.5 | 227.5 | GSW -1.5 covers 60%; o229.5 46% |
| PHI @ LAC | Mon 28 Dec 13:00 | 112.4–104.6 | PHI 71% | 1.41 / 3.41 | LAC +7.5 | 216.5 | LAC +9.5 covers 55%; o219.5 44% |
| MEM @ LAL | Mon 28 Dec 13:00 | 113.1–110.3 | MEM 58% | 1.72 / 2.38 | LAL +3.5 | 223.5 | LAL +1.5 covers 45%; o220.5 56% |

### IND @ DEN
Out: Trevon Brazile (DEN), DeMar DeRozan (DEN), Rui Hachimura (DEN), Spencer Jones (DEN), Johnny Furphy (IND), Tyrese Haliburton (IND), Quenton Jackson (IND), Aaron Nesmith (IND), Ben Sheppard (IND), Pascal Siakam (IND)

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 33.7<br><sub>37,33,37,27,31</sub> | 17.2<br><sub>10,21,12,4,10</sub> | 15.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>5,5,2,5,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 9.1<br><sub>9,10,9,9,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 1.9<br><sub>2,3,2,0,1</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 1.0 | 0.2 | 2.9 | 29.6 |
| Kelly Oubre Jr. | 98% | 32.3<br><sub>24,26,29,26,30</sub> | 17.4<br><sub>9,12,11,6,18</sub> | 16.5 · –<br><sub>o 51% · u 49%</sub> | 4.9<br><sub>3,1,3,7,8</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>0,2,0,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 2.0<br><sub>0,1,1,1,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 1.1 | 0.6 | 1.6 | 24.1 |
| Ivica Zubac | 98% | 30.3<br><sub>28,29,25,27,34</sub> | 15.4<br><sub>16,16,8,13,14</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 11.2<br><sub>10,13,9,8,14</sub> | 10.5<br><sub>o 51% · u 49%</sub> | 2.5<br><sub>2,1,0,1,2</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.6 | 1.8 | 29.1 |
| Obi Toppin | 98% | 25.1<br><sub>21,17,20,23,17</sub> | 15.4<br><sub>9,16,12,25,6</sub> | 16.5 · –<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>1,7,5,5,2</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>2,2,3,0,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 2.3<br><sub>3,4,2,5,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.7 | 0.2 | 1.3 | 22.5 |
| Blake Wesley | 80% | 23.6<br><sub>-,16,19,27,14</sub> | 7.3<br><sub>-,7,3,2,5</sub> |  | 2.9<br><sub>-,1,3,5,0</sub> |  | 4.0<br><sub>-,1,6,6,0</sub> |  | 0.6<br><sub>-,1,1,0,1</sub> |  | 1.0 | 0.3 | 1.5 | 14.2 |
| T.J. McConnell | 86% | 22.9<br><sub>16,16,-,21,17</sub> | 13.1<br><sub>6,13,-,6,10</sub> | 9.5 · –<br><sub>o 54% · u 46%</sub> | 3.2<br><sub>1,2,-,4,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 7.3<br><sub>3,6,-,8,4</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 0.3<br><sub>0,0,-,0,0</sub> |  | 1.2 | 0.2 | 1.9 | 23.6 |
| Jalen Slawson | 98% | 20.8<br><sub>27,13,16,8,7</sub> | 7.2<br><sub>8,0,6,0,3</sub> |  | 4.5<br><sub>9,2,2,1,3</sub> |  | 2.5<br><sub>4,1,2,0,0</sub> |  | 0.8<br><sub>1,0,2,0,1</sub> |  | 1.0 | 0.7 | 1.0 | 14.2 |
| Braden Smith | 72% | 20.1<br><sub>6,-,-,-,-</sub> | 6.2<br><sub>0,-,-,-,-</sub> |  | 2.5<br><sub>1,-,-,-,-</sub> |  | 4.5<br><sub>1,-,-,-,-</sub> |  | 0.6<br><sub>0,-,-,-,-</sub> |  | 0.9 | 0.3 | 1.4 | 13.2 |
| Larry Nance Jr. | 88% | 18.2<br><sub>-,16,5,11,12</sub> | 7.0<br><sub>-,7,7,4,5</sub> |  | 3.6<br><sub>-,3,1,0,3</sub> |  | 1.2<br><sub>-,2,0,0,0</sub> |  | 0.9<br><sub>-,1,1,0,1</sub> |  | 0.8 | 0.3 | 0.7 | 11.9 |
| Jarace Walker | 52% | 18.2<br><sub>1,-,-,4,-</sub> | 8.7<br><sub>0,-,-,3,-</sub> |  | 4.2<br><sub>0,-,-,1,-</sub> |  | 2.0<br><sub>0,-,-,0,-</sub> |  | 1.0<br><sub>0,-,-,1,-</sub> |  | 0.6 | 0.3 | 1.0 | 15.0 |
| Kobe Brown | 52% | 17.5<br><sub>1,-,-,-,-</sub> | 6.7<br><sub>2,-,-,-,-</sub> |  | 3.4<br><sub>1,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.7<br><sub>0,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.9 | 11.7 |
| Jay Huff | 64% | 15.9<br><sub>10,-,10,5,-</sub> | 7.5<br><sub>0,-,0,2,-</sub> |  | 3.0<br><sub>1,-,2,1,-</sub> |  | 1.1<br><sub>1,-,0,0,-</sub> |  | 1.0<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.8 | 0.7 | 11.6 |

</details>

<details><summary>DEN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jamal Murray | 99% | 36.3<br><sub>39,39,26,30,37</sub> | 27.2<br><sub>33,29,15,39,27</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.4<br><sub>5,7,3,7,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 6.1<br><sub>10,10,5,7,7</sub> | 6.5<br><sub>o 43% · u 57%</sub> | 3.2<br><sub>4,3,1,8,5</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.1 | 0.7 | 2.3 | 37.7 |
| Nikola Jokic | 99% | 36.0<br><sub>39,37,29,30,36</sub> | 25.6<br><sub>29,18,13,14,22</sub> | 24.5 · –<br><sub>o 51% · u 49%</sub> | 11.2<br><sub>11,4,8,6,14</sub> | 11.5<br><sub>o 46% · u 54%</sub> | 9.6<br><sub>9,7,12,10,14</sub> | 9.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>2,1,1,2,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 1.5 | 0.8 | 3.4 | 46.3 |
| Christian Braun | 99% | 31.6<br><sub>33,33,19,18,30</sub> | 12.1<br><sub>6,9,4,9,13</sub> | 12.5 · –<br><sub>o 45% · u 55%</sub> | 4.4<br><sub>3,5,4,2,3</sub> | 4.5<br><sub>o 45% · u 55%</sub> | 2.4<br><sub>3,4,1,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2<br><sub>0,2,0,1,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.4 | 0.9 | 18.9 |
| Cameron Johnson | 99% | 29.4<br><sub>27,29,20,20,32</sub> | 13.6<br><sub>8,14,12,11,15</sub> | 13.5 · –<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>3,5,3,5,5</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,0,1,4,2</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,2,2,1,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.0 | 0.3 | 0.9 | 19.9 |
| Derrick Jones Jr. | 99% | 28.5<br><sub>-,21,18,23,33</sub> | 10.9<br><sub>-,12,9,12,10</sub> | 11.5 · –<br><sub>o 46% · u 54%</sub> | 5.1<br><sub>-,3,11,4,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.1<br><sub>-,1,0,1,0</sub> |  | 1.1<br><sub>-,2,1,1,1</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.1 | 1.0 | 0.9 | 17.1 |
| Kris Dunn | 99% | 21.7<br><sub>-,16,20,20,26</sub> | 5.1<br><sub>-,5,4,11,0</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>-,1,3,2,1</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 3.1<br><sub>-,2,7,5,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 0.5<br><sub>-,1,1,3,0</sub> |  | 1.7 | 0.3 | 0.9 | 11.2 |
| Julian Strawther | 96% | 20.3<br><sub>22,9,17,21,25</sub> | 11.1<br><sub>10,0,13,15,19</sub> | 11.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>1,2,3,6,3</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>2,1,1,2,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,0,1,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.6 | 0.2 | 1.0 | 15.6 |
| Marvin Bagley III | 99% | 14.6<br><sub>20,11,19,14,12</sub> | 6.8<br><sub>6,6,13,2,6</sub> |  | 4.0<br><sub>5,2,6,3,3</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.5 | 0.5 | 11.5 |
| Bryce Hopkins | 58% | 12.1<br><sub>-,-,-,-,9</sub> | 4.0<br><sub>-,-,-,-,4</sub> |  | 2.2<br><sub>-,-,-,-,5</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.2<br><sub>-,-,-,-,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.7 |
| Ryan Nembhard | 64% | 9.1<br><sub>9,-,9,5,-</sub> | 3.1<br><sub>0,-,2,1,-</sub> |  | 1.0<br><sub>2,-,0,1,-</sub> |  | 1.7<br><sub>2,-,4,0,-</sub> |  | 0.1<br><sub>0,-,0,0,-</sub> |  | 0.4 | 0.1 | 0.6 | 5.8 |
| Cam Whitmore | 58% | 8.8<br><sub>-,-,-,-,-</sub> | 4.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 6.6 |
| Tyus Jones | 52% | 7.9<br><sub>-,-,5,3,-</sub> | 2.1<br><sub>-,-,0,1,-</sub> |  | 0.8<br><sub>-,-,2,0,-</sub> |  | 1.3<br><sub>-,-,1,0,-</sub> |  | 0.1<br><sub>-,-,0,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 4.1 |
| Alpha Diallo | 52% | 7.5<br><sub>-,-,9,5,-</sub> | 2.6<br><sub>-,-,3,3,-</sub> |  | 1.2<br><sub>-,-,2,1,-</sub> |  | 0.5<br><sub>-,-,0,1,-</sub> |  | 0.2<br><sub>-,-,1,1,-</sub> |  | 0.2 | 0.2 | 0.3 | 4.4 |
| DaRon Holmes II | 52% | 6.5<br><sub>-,-,-,4,-</sub> | 2.8<br><sub>-,-,-,2,-</sub> |  | 1.3<br><sub>-,-,-,2,-</sub> |  | 0.4<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.2 | 0.1 | 0.3 | 4.5 |

</details>


### MIN @ GSW
Out: Jimmy Butler III (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW), Joan Beringer (MIN), Jaylen Clark (MIN), Donte DiVincenzo (MIN), Anthony Edwards (MIN), Bones Hyland (MIN), Terrence Shannon Jr. (MIN)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.5–116.2 | MIN 37% | 2.70 / 1.59 | GSW -4.5 | 227.5 | GSW -1.5 covers 60%; o229.5 46% |
| Expected (weighted by chance each plays) | 112.2–116.1 | MIN 39% | 2.54 / 1.65 | GSW -3.5 | 228.5 | GSW -1.5 covers 58%; o229.5 47% |
| if Jonathan Kuminga plays | 112.7–115.7 | MIN 42% | 2.39 / 1.72 | GSW -3.5 | 228.5 | GSW -1.5 covers 55%; o229.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jonathan Kuminga (MIN) | Questionable | 55% | 34.8 | 17.4 | 6.1 | 3.0 | 1.6 | 1.0 | 0.6 | 2.5 | 26.5 | full tables below |

<details><summary>MIN players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jaden McDaniels | 96% | 37.7<br><sub>39,39,32,36,36</sub> | 22.6<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.8<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.6<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.7<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.9 | 2.9 | 34.0 |
| Ayo Dosunmu | 99% | 37.4<br><sub>42,39,24,36,35</sub> | 22.7<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 5.2<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.3<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 2.9 | 32.3 |
| LaMelo Ball | 99% | 35.6<br><sub>39,32,35,31,35</sub> | 24.9<br><sub>22,28,39,11,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.2<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 8.8<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 4.0<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.2 | 3.9 | 38.9 |
| Rudy Gobert | 96% | 34.9<br><sub>18,40,36,40,33</sub> | 12.9<br><sub>5,13,13,23,10</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 12.1<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.7 | 28.0 |
| Trey Lyles | 99% | 31.5<br><sub>26,17,22,20,27</sub> | 12.7<br><sub>21,2,7,8,9</sub> |  | 7.1<br><sub>7,4,5,3,6</sub> |  | 2.3<br><sub>2,4,1,0,3</sub> |  | 1.8<br><sub>4,0,1,2,1</sub> |  | 0.9 | 0.5 | 1.3 | 22.1 |
| Zyon Pullin | 96% | 26.5<br><sub>18,3,19,5,24</sub> | 10.3<br><sub>2,0,7,0,9</sub> |  | 2.9<br><sub>2,0,1,2,1</sub> |  | 3.9<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.9 | 0.2 | 1.3 | 17.1 |
| Johni Broome | 80% | 13.3<br><sub>5,3,2,-,10</sub> | 3.6<br><sub>2,0,0,-,2</sub> |  | 3.9<br><sub>3,1,1,-,4</sub> |  | 0.7<br><sub>0,0,0,-,2</sub> |  | 0.2<br><sub>0,0,0,-,0</sub> |  | 0.5 | 0.6 | 0.7 | 8.2 |
| Cody Williams | 30% | 12.1<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.3 | 0.5 | 3.1 |
| Isaiah Evans | 25% | 11.6<br><sub>-,-,-,-,-</sub> | 10.3<br><sub>-,-,-,-,-</sub> |  | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.4 | 13.2 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.8<br><sub>37,34,33,37,34</sub> | 17.1<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.7 | 26.3 |
| Yaxel Lendeborg | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.3<br><sub>6,26,13,9,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.8 | 2.7 | 30.1 |
| Stephen Curry | 82% | 31.1<br><sub>34,31,-,31,30</sub> | 28.7<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.6 | 37.0 |
| Gui Santos | 99% | 25.0<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.4 | 16.8 |
| Draymond Green | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.9<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.1 |
| Brandon Williams | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.4<br><sub>12,11,4,17,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.3 | 15.9 |
| Al Horford | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.6<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.8<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.7<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.6 |
| Charles Bassey | 99% | 15.6<br><sub>24,29,30,16,5</sub> | 7.2<br><sub>8,13,13,12,2</sub> |  | 5.6<br><sub>4,13,13,5,2</sub> |  | 0.9<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 13.8 |
| Gary Payton II | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang | 99% | 13.6<br><sub>14,17,15,16,12</sub> | 5.4<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.2 |
| LJ Cryer | 47% | 8.9<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 6.1 |
| Graham Ike | 58% | 7.5<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 0.9<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.5 |
| Malevy Leons | 38% | 6.6<br><sub>-,-,14,-,-</sub> | 2.1<br><sub>-,-,2,-,-</sub> |  | 1.2<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |

</details>

<details><summary>if Jonathan Kuminga plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>37,34,33,37,34</sub> | 17.0<br><sub>14,15,29,24,16</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>6,5,4,5,5</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.1<br><sub>4,3,11,1,3</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,3,7,5,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.1 | 0.3 | 1.7 | 26.2 |
| Yaxel Lendeborg (GSW) | 99% | 34.0<br><sub>29,34,33,34,36</sub> | 18.1<br><sub>6,26,13,9,15</sub> | 16.5 · –<br><sub>o 52% · u 48%</sub> | 7.2<br><sub>2,6,4,10,7</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 4.7<br><sub>6,4,6,8,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>0,2,1,1,1</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.9 | 0.8 | 2.6 | 29.9 |
| Stephen Curry (GSW) | 82% | 31.2<br><sub>34,31,-,31,30</sub> | 28.6<br><sub>19,31,-,32,23</sub> | 26.5 · –<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>7,2,-,10,3</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 4.3<br><sub>7,6,-,3,2</sub> | 3.5<br><sub>o 59% · u 41%</sub> | 4.4<br><sub>2,6,-,5,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.0 | 0.4 | 2.6 | 36.9 |
| Gui Santos (GSW) | 99% | 24.9<br><sub>27,24,27,23,30</sub> | 10.2<br><sub>12,2,18,2,17</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>4,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.5<br><sub>2,3,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.0<br><sub>0,0,4,0,1</sub> |  | 0.9 | 0.4 | 1.4 | 16.8 |
| Draymond Green (GSW) | 66% | 24.8<br><sub>-,-,-,31,20</sub> | 5.8<br><sub>-,-,-,4,3</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 4.3<br><sub>-,-,-,5,2</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,8,2</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.9 | 0.6 | 2.2 | 15.0 |
| Brandon Williams (GSW) | 98% | 17.5<br><sub>18,19,16,16,20</sub> | 11.4<br><sub>12,11,4,17,9</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>0,3,1,1,4</sub> |  | 2.3<br><sub>2,2,3,2,3</sub> |  | 0.7<br><sub>0,0,0,2,0</sub> |  | 0.7 | 0.3 | 1.3 | 15.8 |
| Al Horford (GSW) | 99% | 17.0<br><sub>22,18,-,13,24</sub> | 5.3<br><sub>9,2,-,0,12</sub> |  | 3.7<br><sub>6,3,-,1,7</sub> |  | 1.8<br><sub>4,1,-,0,2</sub> |  | 0.7<br><sub>3,0,-,0,2</sub> |  | 0.4 | 0.8 | 0.5 | 10.7 |
| Will Richard (GSW) | 88% | 16.0<br><sub>13,16,25,11,14</sub> | 4.7<br><sub>12,3,15,0,0</sub> |  | 2.0<br><sub>1,6,2,0,2</sub> |  | 0.9<br><sub>1,0,1,0,2</sub> |  | 0.5<br><sub>4,1,1,0,0</sub> |  | 0.7 | 0.2 | 0.6 | 7.6 |
| Charles Bassey (GSW) | 99% | 15.7<br><sub>24,29,30,16,5</sub> | 7.3<br><sub>8,13,13,12,2</sub> |  | 5.7<br><sub>4,13,13,5,2</sub> |  | 1.0<br><sub>4,3,2,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.4 | 0.9 | 0.9 | 14.0 |
| Gary Payton II (GSW) | 98% | 14.9<br><sub>24,19,13,13,14</sub> | 5.8<br><sub>18,11,4,4,4</sub> |  | 2.9<br><sub>3,7,3,5,5</sub> |  | 1.2<br><sub>3,5,1,1,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.8 | 0.2 | 0.7 | 10.0 |
| Georges Niang (GSW) | 99% | 13.5<br><sub>14,17,15,16,12</sub> | 5.3<br><sub>2,2,11,5,7</sub> |  | 1.8<br><sub>1,1,2,4,0</sub> |  | 1.0<br><sub>3,3,3,2,2</sub> |  | 0.7<br><sub>0,0,1,1,1</sub> |  | 0.3 | 0.1 | 0.7 | 8.1 |
| LJ Cryer (GSW) | 47% | 8.8<br><sub>-,-,15,-,-</sub> | 4.5<br><sub>-,-,5,-,-</sub> |  | 0.8<br><sub>-,-,2,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6<br><sub>-,-,1,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 6.1 |
| Graham Ike (GSW) | 58% | 7.4<br><sub>-,-,18,-,-</sub> | 2.9<br><sub>-,-,4,-,-</sub> |  | 1.6<br><sub>-,-,2,-,-</sub> |  | 1.0<br><sub>-,-,4,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 5.4 |
| Malevy Leons (GSW) | 38% | 6.7<br><sub>-,-,14,-,-</sub> | 2.0<br><sub>-,-,2,-,-</sub> |  | 1.3<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.3 | 3.8 |
| Jaden McDaniels (MIN) | 96% | 37.0<br><sub>39,39,32,36,36</sub> | 19.4<br><sub>15,24,13,9,22</sub> | 18.5 · –<br><sub>o 51% · u 49%</sub> | 6.7<br><sub>5,8,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 4.2<br><sub>4,4,0,2,3</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.6<br><sub>1,2,1,0,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.5 | 0.9 | 2.5 | 30.4 |
| Ayo Dosunmu (MIN) | 99% | 36.5<br><sub>42,39,24,36,35</sub> | 20.4<br><sub>28,16,7,14,18</sub> | 18.5 · –<br><sub>o 52% · u 48%</sub> | 4.4<br><sub>10,4,2,2,7</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 4.6<br><sub>3,4,1,6,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.2<br><sub>1,2,1,0,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 2.3 | 29.4 |
| Jonathan Kuminga (MIN) | 100% | 34.8<br><sub>34,37,29,37,-</sub> | 17.4<br><sub>18,20,7,23,-</sub> | 15.5 · – | 6.1<br><sub>5,7,6,8,-</sub> | 5.5 | 3.0<br><sub>2,1,3,2,-</sub> | 2.5 | 1.6<br><sub>3,3,0,2,-</sub> | 1.5 | 1.0 | 0.6 | 2.5 | 26.5 |
| LaMelo Ball (MIN) | 99% | 34.7<br><sub>39,32,35,31,35</sub> | 23.0<br><sub>22,28,39,11,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>5,3,4,5,6</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 7.8<br><sub>17,8,7,8,4</sub> | 7.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>5,2,6,1,3</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.5 | 0.2 | 3.5 | 35.9 |
| Rudy Gobert (MIN) | 96% | 34.3<br><sub>18,40,36,40,33</sub> | 12.1<br><sub>5,13,13,23,10</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 12.1<br><sub>5,10,14,18,13</sub> | 11.5<br><sub>o 48% · u 52%</sub> | 2.8<br><sub>3,1,6,3,5</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.9 | 1.2 | 1.5 | 27.0 |
| Trey Lyles (MIN) | 99% | 26.2<br><sub>26,17,22,20,27</sub> | 9.7<br><sub>21,2,7,8,9</sub> |  | 5.9<br><sub>7,4,5,3,6</sub> |  | 1.7<br><sub>2,4,1,0,3</sub> |  | 1.4<br><sub>4,0,1,2,1</sub> |  | 0.7 | 0.4 | 0.8 | 17.3 |
| Zyon Pullin (MIN) | 96% | 22.2<br><sub>18,3,19,5,24</sub> | 8.3<br><sub>2,0,7,0,9</sub> |  | 2.5<br><sub>2,0,1,2,1</sub> |  | 3.2<br><sub>2,1,4,3,1</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.8 | 0.2 | 1.1 | 14.1 |
| Johni Broome (MIN) | 80% | 9.2<br><sub>5,3,2,-,10</sub> | 2.6<br><sub>2,0,0,-,2</sub> |  | 2.8<br><sub>3,1,1,-,4</sub> |  | 0.5<br><sub>0,0,0,-,2</sub> |  | 0.1<br><sub>0,0,0,-,0</sub> |  | 0.3 | 0.4 | 0.5 | 5.8 |
| Cody Williams (MIN) | 30% | 8.0<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 2.2 |
| Isaiah Evans (MIN) | 25% | 6.7<br><sub>-,-,-,-,-</sub> | 6.2<br><sub>-,-,-,-,-</sub> |  | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.3 | 7.9 |

</details>


### PHI @ LAC
Out: Bradley Beal (LAC), Darius Garland (LAC), Brandon Ingram (LAC), Isaiah Jackson (LAC), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brook Lopez REB over 4.5 (5+) | PHI @ LAC | draftkings | 2.19 | 2.18 | 1.77 | 56.5% | 42.8% | 45.9% | +0.4% | +23.6% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 112.4–104.6 | PHI 71% | 1.41 / 3.41 | LAC +7.5 | 216.5 | LAC +9.5 covers 55%; o219.5 44% |
| Expected (weighted by chance each plays) | 112.9–104.9 | PHI 71% | 1.41 / 3.44 | LAC +8.5 | 217.5 | LAC +9.5 covers 54%; o219.5 46% |
| if Joel Embiid plays | 114.3–105.7 | PHI 73% | 1.38 / 3.67 | LAC +8.5 | 219.5 | LAC +9.5 covers 52%; o219.5 51% |
| if Baba Miller plays | 112.3–104.7 | PHI 70% | 1.42 / 3.36 | LAC +7.5 | 216.5 | LAC +9.5 covers 55%; o219.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Joel Embiid (PHI) | Doubtful | 20% | 30.1 | 21.3 | 8.0 | 4.5 | 0.8 | 0.8 | 1.0 | 2.9 | 33.8 | full tables below |
| Baba Miller (LAC) | Questionable | 55% | 28.9 | 12.9 | 5.6 | 3.5 | 0.8 | 0.9 | 0.7 | 2.0 | 22.0 | full tables below |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.3<br><sub>31,33,36,31,37</sub> | 26.5<br><sub>15,31,18,17,29</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.1<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 2.5 | 36.2 |
| VJ Edgecombe | 99% | 35.1<br><sub>34,40,37,29,31</sub> | 16.0<br><sub>5,16,9,7,21</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.6<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>4,4,5,3,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.6 | 0.4 | 1.9 | 27.0 |
| Jaylen Brown | 99% | 31.9<br><sub>-,25,32,31,26</sub> | 22.7<br><sub>-,6,25,20,12</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.9 | 32.6 |
| Dean Wade | 91% | 25.9<br><sub>-,23,21,23,22</sub> | 4.6<br><sub>-,3,6,6,5</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>-,5,1,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>-,4,1,2,3</sub> |  | 0.6<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.3 | 0.5 | 11.1 |
| Kentavious Caldwell-Pope | 99% | 22.6<br><sub>25,16,22,20,17</sub> | 6.0<br><sub>6,0,3,5,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.2 | 0.7 | 9.9 |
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
| Keaton Wagler | 99% | 30.2<br><sub>24,28,31,-,17</sub> | 16.6<br><sub>20,9,7,-,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.2 | 2.4 | 25.1 |
| Max Strus | 99% | 30.0<br><sub>26,36,20,37,20</sub> | 12.8<br><sub>8,25,5,18,5</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>2,2,1,4,2</sub> |  | 2.3<br><sub>2,7,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 1.9 | 22.1 |
| Aaron Gordon | 99% | 29.9<br><sub>-,-,23,32,22</sub> | 15.7<br><sub>-,-,13,19,10</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.8 | 0.4 | 1.7 | 25.0 |
| Kobe Sanders | 96% | 29.0<br><sub>26,29,19,26,18</sub> | 12.2<br><sub>6,9,4,16,4</sub> |  | 3.3<br><sub>2,0,1,4,2</sub> |  | 2.6<br><sub>0,2,2,0,2</sub> |  | 1.9<br><sub>0,1,0,4,1</sub> |  | 1.0 | 0.2 | 1.8 | 18.1 |
| Jalen Pickett | 63% | 28.5<br><sub>12,-,23,17,25</sub> | 11.2<br><sub>8,-,5,6,7</sub> |  | 3.3<br><sub>1,-,0,0,3</sub> |  | 5.7<br><sub>3,-,5,5,7</sub> |  | 1.6<br><sub>2,-,1,0,2</sub> |  | 0.8 | 0.2 | 1.7 | 20.1 |
| Gradey Dick | 80% | 26.5<br><sub>18,17,19,13,20</sub> | 11.7<br><sub>5,5,2,5,7</sub> |  | 5.4<br><sub>0,6,11,3,6</sub> |  | 2.1<br><sub>0,2,3,3,2</sub> |  | 1.2<br><sub>1,1,0,1,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.2 |
| Brook Lopez | 99% | 26.0<br><sub>18,28,20,22,22</sub> | 14.4<br><sub>9,21,12,18,14</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>2,1,1,3,0</sub> |  | 1.9<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 1.0 | 1.3 | 21.8 |
| Yanic Konan Niederhauser | 91% | 23.9<br><sub>20,-,20,15,14</sub> | 9.7<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 17.7 |
| Cam Christie | 67% | 19.4<br><sub>15,-,9,6,9</sub> | 7.6<br><sub>7,-,11,0,2</sub> |  | 2.7<br><sub>1,-,3,0,1</sub> |  | 1.7<br><sub>2,-,1,1,1</sub> |  | 0.8<br><sub>1,-,3,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 12.0 |
| Zeke Nnaji | 52% | 17.4<br><sub>-,-,-,-,7</sub> | 6.2<br><sub>-,-,-,-,2</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 10.7 |
| Nick Martinelli | 58% | 16.8<br><sub>11,-,9,-,7</sub> | 6.6<br><sub>4,-,6,-,6</sub> |  | 4.4<br><sub>5,-,1,-,2</sub> |  | 1.4<br><sub>3,-,0,-,0</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 12.4 |

</details>

<details><summary>if Baba Miller plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus (LAC) | 99% | 29.4<br><sub>26,36,20,37,20</sub> | 11.8<br><sub>8,25,5,18,5</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>2,2,1,4,2</sub> |  | 2.2<br><sub>2,7,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 1.7 | 20.7 |
| Aaron Gordon (LAC) | 99% | 29.1<br><sub>-,-,23,32,22</sub> | 14.5<br><sub>-,-,13,19,10</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.3<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.2<br><sub>-,-,0,2,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.8 | 0.4 | 1.6 | 23.3 |
| Baba Miller (LAC) | 100% | 28.9<br><sub>31,26,23,27,30</sub> | 12.9<br><sub>7,15,7,11,10</sub> | 11.5 · – | 5.6<br><sub>5,9,5,6,10</sub> | 5.5 | 3.5<br><sub>3,3,4,3,0</sub> | 2.5 | 0.8<br><sub>1,0,0,1,1</sub> |  | 0.9 | 0.7 | 2.0 | 22.0 |
| Keaton Wagler (LAC) | 99% | 27.8<br><sub>24,28,31,-,17</sub> | 14.5<br><sub>20,9,7,-,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.5<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.6<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.8 | 0.1 | 2.2 | 22.3 |
| Kobe Sanders (LAC) | 96% | 27.6<br><sub>26,29,19,26,18</sub> | 11.1<br><sub>6,9,4,16,4</sub> |  | 3.3<br><sub>2,0,1,4,2</sub> |  | 2.4<br><sub>0,2,2,0,2</sub> |  | 1.7<br><sub>0,1,0,4,1</sub> |  | 0.9 | 0.2 | 1.6 | 16.9 |
| Brook Lopez (LAC) | 99% | 25.9<br><sub>18,28,20,22,22</sub> | 13.7<br><sub>9,21,12,18,14</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,1,1,3,0</sub> |  | 1.8<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 0.9 | 1.2 | 20.8 |
| Jalen Pickett (LAC) | 63% | 25.3<br><sub>12,-,23,17,25</sub> | 9.4<br><sub>8,-,5,6,7</sub> |  | 2.9<br><sub>1,-,0,0,3</sub> |  | 5.2<br><sub>3,-,5,5,7</sub> |  | 1.4<br><sub>2,-,1,0,2</sub> |  | 0.7 | 0.2 | 1.5 | 17.5 |
| Gradey Dick (LAC) | 80% | 22.7<br><sub>18,17,19,13,20</sub> | 9.7<br><sub>5,5,2,5,7</sub> |  | 4.7<br><sub>0,6,11,3,6</sub> |  | 1.8<br><sub>0,2,3,3,2</sub> |  | 1.0<br><sub>1,1,0,1,0</sub> |  | 0.7 | 0.2 | 1.1 | 16.1 |
| Yanic Konan Niederhauser (LAC) | 91% | 20.4<br><sub>20,-,20,15,14</sub> | 7.7<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 5.8<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.0<br><sub>0,-,0,0,2</sub> |  | 0.2<br><sub>0,-,1,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 14.5 |
| Cam Christie (LAC) | 67% | 16.0<br><sub>15,-,9,6,9</sub> | 6.2<br><sub>7,-,11,0,2</sub> |  | 2.3<br><sub>1,-,3,0,1</sub> |  | 1.4<br><sub>2,-,1,1,1</sub> |  | 0.6<br><sub>1,-,3,0,0</sub> |  | 0.6 | 0.1 | 0.8 | 9.8 |
| Nick Martinelli (LAC) | 58% | 14.9<br><sub>11,-,9,-,7</sub> | 5.9<br><sub>4,-,6,-,6</sub> |  | 4.1<br><sub>5,-,1,-,2</sub> |  | 1.2<br><sub>3,-,0,-,0</sub> |  | 0.5<br><sub>0,-,0,-,0</sub> |  | 0.5 | 0.3 | 0.8 | 11.2 |
| Zeke Nnaji (LAC) | 52% | 14.8<br><sub>-,-,-,-,7</sub> | 5.5<br><sub>-,-,-,-,2</sub> |  | 3.0<br><sub>-,-,-,-,3</sub> |  | 0.9<br><sub>-,-,-,-,0</sub> |  | 0.4<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.6 | 0.6 | 9.4 |
| Tyrese Maxey (PHI) | 98% | 36.4<br><sub>31,33,36,31,37</sub> | 26.5<br><sub>15,31,18,17,29</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 6.0<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 2.5 | 36.2 |
| VJ Edgecombe (PHI) | 99% | 35.1<br><sub>34,40,37,29,31</sub> | 15.9<br><sub>5,16,9,7,21</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 5.5<br><sub>4,4,5,3,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.4 | 1.9 | 27.0 |
| Jaylen Brown (PHI) | 99% | 31.7<br><sub>-,25,32,31,26</sub> | 22.7<br><sub>-,6,25,20,12</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 4.3<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.9 | 32.5 |
| Dean Wade (PHI) | 91% | 25.8<br><sub>-,23,21,23,22</sub> | 4.5<br><sub>-,3,6,6,5</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 4.6<br><sub>-,5,1,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.9<br><sub>-,4,1,2,3</sub> |  | 0.6<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.8 | 0.3 | 0.5 | 11.0 |
| Kentavious Caldwell-Pope (PHI) | 99% | 22.6<br><sub>25,16,22,20,17</sub> | 6.0<br><sub>6,0,3,5,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>1,2,1,1,0</sub> |  | 0.8<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.9 | 0.2 | 0.7 | 10.1 |
| Dominick Barlow (PHI) | 91% | 21.7<br><sub>14,18,14,13,23</sub> | 7.7<br><sub>6,2,4,4,10</sub> |  | 4.8<br><sub>2,4,2,1,4</sub> |  | 1.0<br><sub>0,0,0,0,0</sub> |  | 0.2<br><sub>1,0,0,0,0</sub> |  | 0.8 | 0.8 | 0.8 | 13.5 |
| Anfernee Simons (PHI) | 99% | 21.2<br><sub>20,12,14,26,18</sub> | 10.1<br><sub>8,2,5,12,9</sub> |  | 1.7<br><sub>1,1,0,2,1</sub> |  | 1.7<br><sub>1,0,0,2,4</sub> |  | 1.6<br><sub>2,0,1,2,3</sub> |  | 0.5 | 0.1 | 0.8 | 13.5 |
| Adem Bona (PHI) | 99% | 18.5<br><sub>14,4,25,19,17</sub> | 5.1<br><sub>2,0,4,8,4</sub> |  | 5.0<br><sub>3,0,3,5,2</sub> |  | 0.9<br><sub>1,0,0,0,1</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 0.9 | 0.9 | 11.0 |
| Jabari Walker (PHI) | 98% | 14.5<br><sub>9,-,6,20,5</sub> | 5.4<br><sub>3,-,1,9,0</sub> |  | 3.9<br><sub>1,-,1,1,3</sub> |  | 0.9<br><sub>0,-,0,0,1</sub> |  | 0.4<br><sub>1,-,0,2,0</sub> |  | 0.4 | 0.1 | 0.6 | 10.1 |
| Justin Edwards (PHI) | 66% | 11.9<br><sub>12,-,-,7,4</sub> | 4.9<br><sub>6,-,-,5,0</sub> |  | 1.6<br><sub>0,-,-,2,1</sub> |  | 0.8<br><sub>1,-,-,1,0</sub> |  | 0.5<br><sub>2,-,-,1,0</sub> |  | 0.5 | 0.1 | 0.5 | 7.2 |
| Tacko Fall (PHI) | 71% | 8.8<br><sub>2,-,-,8,4</sub> | 3.0<br><sub>0,-,-,2,6</sub> |  | 2.5<br><sub>0,-,-,0,3</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.7 | 0.5 | 5.9 |
| Labaron Philon Jr. (PHI) | 67% | 8.8<br><sub>14,-,-,7,4</sub> | 3.8<br><sub>7,-,-,0,0</sub> |  | 1.0<br><sub>0,-,-,0,0</sub> |  | 1.2<br><sub>2,-,-,2,1</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.6 | 6.0 |
| Rayan Rupert (PHI) | 58% | 8.5<br><sub>-,-,-,5,-</sub> | 3.0<br><sub>-,-,-,2,-</sub> |  | 1.8<br><sub>-,-,-,1,-</sub> |  | 0.7<br><sub>-,-,-,1,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.5 | 5.5 |
| Caleb Love (PHI) | 63% | 7.1<br><sub>9,-,-,-,-</sub> | 2.8<br><sub>3,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>1,-,-,-,-</sub> |  | 0.2<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 4.1 |

</details>

<details><summary>if Joel Embiid plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Max Strus (LAC) | 99% | 30.2<br><sub>26,36,20,37,20</sub> | 12.8<br><sub>8,25,5,18,5</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.5<br><sub>2,5,4,12,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.9<br><sub>2,2,1,4,2</sub> |  | 2.4<br><sub>2,7,1,4,0</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 1.9 | 22.2 |
| Keaton Wagler (LAC) | 99% | 30.1<br><sub>24,28,31,-,17</sub> | 16.7<br><sub>20,9,7,-,7</sub> | 15.5 · –<br><sub>o 47% · u 53%</sub> | 4.7<br><sub>4,3,5,-,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>1,2,2,-,1</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,1,0,-,0</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.9 | 0.2 | 2.4 | 25.1 |
| Aaron Gordon (LAC) | 99% | 29.8<br><sub>-,-,23,32,22</sub> | 15.7<br><sub>-,-,13,19,10</sub> | 13.5 · –<br><sub>o 52% · u 48%</sub> | 5.7<br><sub>-,-,7,4,6</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>-,-,1,5,3</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 1.3<br><sub>-,-,0,2,0</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.8 | 0.4 | 1.7 | 25.0 |
| Kobe Sanders (LAC) | 96% | 28.9<br><sub>26,29,19,26,18</sub> | 12.2<br><sub>6,9,4,16,4</sub> |  | 3.3<br><sub>2,0,1,4,2</sub> |  | 2.6<br><sub>0,2,2,0,2</sub> |  | 1.9<br><sub>0,1,0,4,1</sub> |  | 1.0 | 0.2 | 1.8 | 18.1 |
| Jalen Pickett (LAC) | 63% | 28.5<br><sub>12,-,23,17,25</sub> | 11.1<br><sub>8,-,5,6,7</sub> |  | 3.3<br><sub>1,-,0,0,3</sub> |  | 5.7<br><sub>3,-,5,5,7</sub> |  | 1.6<br><sub>2,-,1,0,2</sub> |  | 0.8 | 0.2 | 1.7 | 20.1 |
| Gradey Dick (LAC) | 80% | 26.6<br><sub>18,17,19,13,20</sub> | 11.8<br><sub>5,5,2,5,7</sub> |  | 5.4<br><sub>0,6,11,3,6</sub> |  | 2.1<br><sub>0,2,3,3,2</sub> |  | 1.2<br><sub>1,1,0,1,0</sub> |  | 0.9 | 0.2 | 1.4 | 19.4 |
| Brook Lopez (LAC) | 99% | 26.0<br><sub>18,28,20,22,22</sub> | 14.4<br><sub>9,21,12,18,14</sub> | 11.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,8,0,7,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 2.2<br><sub>2,1,1,3,0</sub> |  | 1.9<br><sub>3,3,4,5,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.6 | 1.0 | 1.3 | 21.9 |
| Yanic Konan Niederhauser (LAC) | 91% | 23.8<br><sub>20,-,20,15,14</sub> | 9.7<br><sub>9,-,10,8,7</sub> | 6.5 · –<br><sub>o 53% · u 47%</sub> | 6.9<br><sub>7,-,6,5,5</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 1.1<br><sub>0,-,0,0,2</sub> |  | 0.3<br><sub>0,-,1,0,0</sub> |  | 0.6 | 1.0 | 1.5 | 17.6 |
| Cam Christie (LAC) | 67% | 19.5<br><sub>15,-,9,6,9</sub> | 7.7<br><sub>7,-,11,0,2</sub> |  | 2.8<br><sub>1,-,3,0,1</sub> |  | 1.7<br><sub>2,-,1,1,1</sub> |  | 0.8<br><sub>1,-,3,0,0</sub> |  | 0.7 | 0.2 | 1.0 | 12.2 |
| Zeke Nnaji (LAC) | 52% | 17.5<br><sub>-,-,-,-,7</sub> | 6.3<br><sub>-,-,-,-,2</sub> |  | 3.6<br><sub>-,-,-,-,3</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.5<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.6 | 0.8 | 10.9 |
| Nick Martinelli (LAC) | 58% | 16.9<br><sub>11,-,9,-,7</sub> | 6.6<br><sub>4,-,6,-,6</sub> |  | 4.5<br><sub>5,-,1,-,2</sub> |  | 1.4<br><sub>3,-,0,-,0</sub> |  | 0.6<br><sub>0,-,0,-,0</sub> |  | 0.7 | 0.3 | 0.9 | 12.4 |
| Tyrese Maxey (PHI) | 98% | 34.9<br><sub>31,33,36,31,37</sub> | 23.2<br><sub>15,31,18,17,29</sub> | 26.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>3,2,1,6,4</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>2,4,3,2,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>1,5,1,0,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 1.3 | 0.5 | 2.1 | 31.9 |
| VJ Edgecombe (PHI) | 99% | 33.0<br><sub>34,40,37,29,31</sub> | 13.2<br><sub>5,16,9,7,21</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 5.1<br><sub>3,5,7,1,6</sub> | 5.5<br><sub>o 51% · u 49%</sub> | 4.7<br><sub>4,4,5,3,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 1.5<br><sub>1,3,0,1,1</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.5 | 0.4 | 1.5 | 23.0 |
| Jaylen Brown (PHI) | 99% | 30.4<br><sub>-,25,32,31,26</sub> | 19.9<br><sub>-,6,25,20,12</sub> | 22.5 · –<br><sub>o 50% · u 50%</sub> | 5.0<br><sub>-,3,3,5,3</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 3.6<br><sub>-,2,2,6,3</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 1.6<br><sub>-,0,1,2,0</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.0 | 0.4 | 2.5 | 28.6 |
| Joel Embiid (PHI) | 100% | 30.1<br><sub>29,31,-,-,-</sub> | 21.3<br><sub>26,30,-,-,-</sub> |  | 8.0<br><sub>9,3,-,-,-</sub> |  | 4.5<br><sub>4,1,-,-,-</sub> |  | 0.8<br><sub>0,1,-,-,-</sub> |  | 0.8 | 1.0 | 2.9 | 33.8 |
| Dean Wade (PHI) | 91% | 22.0<br><sub>-,23,21,23,22</sub> | 3.8<br><sub>-,3,6,6,5</sub> | 5.5 · –<br><sub>o 44% · u 56%</sub> | 3.7<br><sub>-,5,1,5,4</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 1.5<br><sub>-,4,1,2,3</sub> |  | 0.5<br><sub>-,1,2,2,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.3 | 0.5 | 9.1 |
| Kentavious Caldwell-Pope (PHI) | 99% | 19.9<br><sub>25,16,22,20,17</sub> | 5.0<br><sub>6,0,3,5,6</sub> | 5.5 · –<br><sub>o 50% · u 50%</sub> | 2.1<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 1.3<br><sub>1,2,1,1,0</sub> |  | 0.7<br><sub>0,0,1,1,2</sub> | 1.5<br><sub>o 33% · u 67%</sub> | 0.8 | 0.2 | 0.6 | 8.4 |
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
Out: GG Jackson (MEM), Ty Jerome (MEM)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 113.1–110.3 | MEM 58% | 1.72 / 2.38 | LAL +3.5 | 223.5 | LAL +1.5 covers 45%; o220.5 56% |
| Expected (weighted by chance each plays) | 112.6–112.8 | MEM 50% | 2.02 / 1.98 | LAL +0.5 | 225.5 | LAL +1.5 covers 54%; o220.5 60% |
| if Kris Murray plays | 113.1–110.1 | MEM 59% | 1.71 / 2.41 | LAL +3.5 | 223.5 | LAL +1.5 covers 44%; o220.5 56% |
| if Luka Doncic plays | 111.2–115.0 | MEM 39% | 2.55 / 1.64 | LAL -4.5 | 226.5 | LAL +1.5 covers 64%; o220.5 62% |
| if Austin Reaves plays | 111.6–113.6 | MEM 44% | 2.27 / 1.79 | LAL -2.5 | 225.5 | LAL +1.5 covers 59%; o220.5 60% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kris Murray (MEM) | Questionable | 55% | 23.7 | 5.6 | 3.5 | 1.8 | 0.6 | 1.0 | 0.4 | 0.9 | 10.9 | full tables below |
| Luka Doncic (LAL) | Doubtful | 20% | 37.1 | 37.2 | 6.6 | 8.1 | 4.5 | 1.7 | 0.6 | 4.7 | 51.8 | full tables below |
| Scotty Pippen Jr. (MEM) | Questionable | 55% | 19.3 | 9.1 | 2.5 | 3.0 | 0.9 | 1.2 | 0.3 | 1.6 | 14.5 | small |
| Austin Reaves (LAL) | Questionable | 55% | 37.0 | 27.9 | 4.5 | 6.2 | 2.6 | 1.1 | 0.5 | 3.5 | 38.7 | full tables below |

<details><summary>MEM players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Cam Spencer | 99% | 31.9<br><sub>27,36,34,32,31</sub> | 16.4<br><sub>25,11,14,21,20</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.3 | 27.8 |
| Cedric Coward | 99% | 31.5<br><sub>24,36,31,25,28</sub> | 19.9<br><sub>11,31,18,24,15</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.5<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 2.8 | 31.0 |
| Jaylen Wells | 99% | 24.8<br><sub>24,23,11,27,25</sub> | 9.9<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.8 | 14.3 |
| Cameron Boozer | 99% | 23.8<br><sub>-,-,20,21,20</sub> | 11.9<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.5 | 2.4 | 21.6 |
| Jerami Grant | 99% | 23.5<br><sub>21,20,26,20,19</sub> | 11.6<br><sub>12,9,9,19,7</sub> |  | 2.4<br><sub>1,2,4,4,4</sub> |  | 1.6<br><sub>2,0,2,1,2</sub> |  | 1.5<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.2 | 15.6 |
| Zach Edey | 98% | 20.8<br><sub>19,25,15,22,17</sub> | 8.6<br><sub>9,6,11,9,9</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.6 |
| Javon Small | 99% | 19.9<br><sub>21,12,14,16,19</sub> | 8.8<br><sub>10,4,10,0,5</sub> |  | 2.9<br><sub>3,2,4,2,2</sub> |  | 4.2<br><sub>5,1,1,3,4</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 15.9 |
| Taylor Hendricks | 98% | 19.3<br><sub>22,11,12,15,19</sub> | 8.5<br><sub>13,2,3,10,23</sub> |  | 3.6<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.9<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.5 | 0.9 | 12.9 |
| Isaiah Stewart | 99% | 18.3<br><sub>21,22,21,12,12</sub> | 8.8<br><sub>3,14,12,9,4</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.6 |
| Jahmai Mashack | 91% | 13.5<br><sub>16,11,-,-,-</sub> | 3.2<br><sub>3,0,-,-,-</sub> |  | 1.7<br><sub>2,1,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Olivier-Maxence Prosper | 72% | 13.4<br><sub>5,-,12,5,4</sub> | 5.9<br><sub>6,-,0,0,2</sub> |  | 2.2<br><sub>0,-,1,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.6<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.8 |
| Lawson Lovering | 56% | 7.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 4.2 |

</details>

<details><summary>LAL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes | 99% | 34.7<br><sub>31,37,20,22,32</sub> | 19.6<br><sub>9,25,3,4,18</sub> |  | 3.8<br><sub>2,3,3,4,2</sub> |  | 4.6<br><sub>3,7,0,2,5</sub> |  | 2.3<br><sub>3,2,0,0,3</sub> |  | 0.9 | 0.4 | 2.9 | 28.0 |
| Walker Kessler | 99% | 32.5<br><sub>30,35,34,25,28</sub> | 14.4<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 12.0<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.5 | 2.1 | 29.0 |
| Jake LaRavia | 99% | 29.8<br><sub>34,37,33,18,28</sub> | 9.3<br><sub>11,13,9,4,5</sub> |  | 4.9<br><sub>2,2,5,3,5</sub> |  | 2.5<br><sub>3,1,1,0,1</sub> |  | 1.0<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.6 | 16.8 |
| Matisse Thybulle | 99% | 27.9<br><sub>6,-,23,16,27</sub> | 9.5<br><sub>0,-,3,0,13</sub> |  | 3.2<br><sub>0,-,1,4,2</sub> |  | 1.7<br><sub>0,-,3,0,0</sub> |  | 1.5<br><sub>0,-,1,0,3</sub> |  | 2.5 | 0.8 | 1.5 | 14.4 |
| Ziaire Williams | 99% | 24.8<br><sub>20,32,23,18,19</sub> | 11.3<br><sub>3,14,5,16,4</sub> |  | 3.1<br><sub>1,6,3,1,2</sub> |  | 1.6<br><sub>0,3,1,0,0</sub> |  | 1.5<br><sub>1,3,1,2,0</sub> |  | 1.1 | 0.3 | 1.2 | 16.0 |
| Collin Sexton | 99% | 23.8<br><sub>17,23,12,13,20</sub> | 16.7<br><sub>8,14,10,10,14</sub> |  | 2.6<br><sub>3,2,1,0,4</sub> |  | 3.7<br><sub>2,4,1,1,5</sub> |  | 1.7<br><sub>1,0,2,2,2</sub> |  | 0.9 | 0.2 | 2.0 | 22.9 |
| Sandro Mamukelashvili | 99% | 19.7<br><sub>9,19,11,16,13</sub> | 9.4<br><sub>0,6,5,7,7</sub> |  | 4.1<br><sub>2,6,2,6,1</sub> |  | 1.6<br><sub>1,2,0,0,0</sub> |  | 1.1<br><sub>0,0,1,2,1</sub> |  | 0.7 | 0.5 | 1.0 | 15.2 |
| Cameron Carr | 12% | 16.0<br><sub>-,8,-,12,5</sub> | 8.1<br><sub>-,3,-,11,2</sub> |  | 2.1<br><sub>-,2,-,2,1</sub> |  | 1.1<br><sub>-,0,-,1,1</sub> |  | 1.1<br><sub>-,1,-,3,0</sub> |  | 0.5 | 0.1 | 1.0 | 11.3 |
| Adou Thiero | 88% | 14.7<br><sub>19,-,-,16,9</sub> | 4.9<br><sub>11,-,-,3,0</sub> |  | 3.0<br><sub>1,-,-,6,1</sub> |  | 1.0<br><sub>1,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.8 | 1.0 | 8.9 |
| Jarred Vanderbilt | 80% | 14.7<br><sub>-,11,11,11,14</sub> | 3.4<br><sub>-,0,2,0,2</sub> |  | 4.7<br><sub>-,5,4,6,6</sub> |  | 1.2<br><sub>-,1,1,2,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 0.9 | 0.2 | 0.8 | 9.3 |
| Jaden Hardy | 52% | 14.1<br><sub>-,-,-,6,6</sub> | 8.4<br><sub>-,-,-,6,0</sub> |  | 1.4<br><sub>-,-,-,0,0</sub> |  | 1.5<br><sub>-,-,-,2,1</sub> |  | 1.3<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 1.2 | 11.3 |
| Bronny James | 52% | 12.6<br><sub>-,-,-,9,6</sub> | 4.3<br><sub>-,-,-,0,7</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.4<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 6.1 |
| Carson Cooper | 35% | 12.4<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.8<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.8 | 9.7 |
| Kevon Looney | 35% | 9.4<br><sub>-,-,-,7,-</sub> | 2.2<br><sub>-,-,-,2,-</sub> |  | 3.6<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 6.6 |
| Chris Manon | 52% | 8.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.2 |
| Arthur Kaluma | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| AK Okereke | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |

</details>

<details><summary>if Luka Doncic plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Luka Doncic (LAL) | 100% | 37.1<br><sub>37,-,36,24,-</sub> | 37.2<br><sub>42,-,39,24,-</sub> |  | 6.6<br><sub>7,-,6,2,-</sub> |  | 8.1<br><sub>11,-,7,8,-</sub> |  | 4.5<br><sub>6,-,5,4,-</sub> |  | 1.7 | 0.6 | 4.7 | 51.8 |
| Walker Kessler (LAL) | 99% | 32.5<br><sub>30,35,34,25,28</sub> | 12.2<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.0<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.5 | 1.6 | 25.8 |
| Quentin Grimes (LAL) | 99% | 31.1<br><sub>31,37,20,22,32</sub> | 14.0<br><sub>9,25,3,4,18</sub> |  | 3.3<br><sub>2,3,3,4,2</sub> |  | 3.2<br><sub>3,7,0,2,5</sub> |  | 2.0<br><sub>3,2,0,0,3</sub> |  | 0.8 | 0.4 | 1.8 | 20.5 |
| Jake LaRavia (LAL) | 99% | 28.4<br><sub>34,37,33,18,28</sub> | 7.8<br><sub>11,13,9,4,5</sub> |  | 4.5<br><sub>2,2,5,3,5</sub> |  | 1.9<br><sub>3,1,1,0,1</sub> |  | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.1 | 14.2 |
| Matisse Thybulle (LAL) | 99% | 24.4<br><sub>6,-,23,16,27</sub> | 6.8<br><sub>0,-,3,0,13</sub> |  | 2.7<br><sub>0,-,1,4,2</sub> |  | 1.2<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> |  | 2.2 | 0.7 | 0.9 | 10.7 |
| Ziaire Williams (LAL) | 99% | 21.0<br><sub>20,32,23,18,19</sub> | 7.9<br><sub>3,14,5,16,4</sub> |  | 2.5<br><sub>1,6,3,1,2</sub> |  | 1.1<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>1,3,1,2,0</sub> |  | 0.9 | 0.3 | 0.8 | 11.5 |
| Collin Sexton (LAL) | 99% | 19.3<br><sub>17,23,12,13,20</sub> | 11.9<br><sub>8,14,10,10,14</sub> |  | 2.0<br><sub>3,2,1,0,4</sub> |  | 2.4<br><sub>2,4,1,1,5</sub> |  | 1.2<br><sub>1,0,2,2,2</sub> |  | 0.7 | 0.2 | 1.6 | 16.3 |
| Sandro Mamukelashvili (LAL) | 99% | 16.7<br><sub>9,19,11,16,13</sub> | 6.7<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.1<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.5 | 0.4 | 0.7 | 11.4 |
| Jarred Vanderbilt (LAL) | 80% | 12.2<br><sub>-,11,11,11,14</sub> | 2.4<br><sub>-,0,2,0,2</sub> |  | 3.7<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.0 |
| Adou Thiero (LAL) | 88% | 9.9<br><sub>19,-,-,16,9</sub> | 2.9<br><sub>11,-,-,3,0</sub> |  | 2.0<br><sub>1,-,-,6,1</sub> |  | 0.6<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.5 | 0.6 | 5.5 |
| Carson Cooper (LAL) | 35% | 9.0<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.6<br><sub>-,-,-,-,-</sub> |  | 1.2<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.5 | 6.6 |
| Cameron Carr (LAL) | 12% | 8.6<br><sub>-,8,-,12,5</sub> | 4.0<br><sub>-,3,-,11,2</sub> |  | 1.1<br><sub>-,2,-,2,1</sub> |  | 0.6<br><sub>-,0,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.3 | 0.1 | 0.5 | 5.7 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 6.0 |
| Jaden Hardy (LAL) | 52% | 8.3<br><sub>-,-,-,6,6</sub> | 4.6<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.8<br><sub>-,-,-,2,1</sub> |  | 0.6<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.6 | 6.2 |
| Kevon Looney (LAL) | 35% | 7.8<br><sub>-,-,-,7,-</sub> | 1.8<br><sub>-,-,-,2,-</sub> |  | 2.9<br><sub>-,-,-,3,-</sub> |  | 0.5<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.2 |
| Bronny James (LAL) | 52% | 7.4<br><sub>-,-,-,9,6</sub> | 2.3<br><sub>-,-,-,0,7</sub> |  | 0.7<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.2 | 0.1 | 0.4 | 3.4 |
| Chris Manon (LAL) | 52% | 6.1<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.5 |
| Cam Spencer (MEM) | 99% | 31.9<br><sub>27,36,34,32,31</sub> | 16.2<br><sub>25,11,14,21,20</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.2 | 2.3 | 27.6 |
| Cedric Coward (MEM) | 99% | 31.5<br><sub>24,36,31,25,28</sub> | 19.8<br><sub>11,31,18,24,15</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.5 | 2.7 | 30.8 |
| Jaylen Wells (MEM) | 99% | 24.8<br><sub>24,23,11,27,25</sub> | 9.8<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.8 | 14.3 |
| Cameron Boozer (MEM) | 99% | 23.9<br><sub>-,-,20,21,20</sub> | 11.8<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.5 | 2.4 | 21.5 |
| Jerami Grant (MEM) | 99% | 23.6<br><sub>21,20,26,20,19</sub> | 11.5<br><sub>12,9,9,19,7</sub> |  | 2.4<br><sub>1,2,4,4,4</sub> |  | 1.6<br><sub>2,0,2,1,2</sub> |  | 1.6<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.2 | 15.6 |
| Zach Edey (MEM) | 98% | 20.8<br><sub>19,25,15,22,17</sub> | 8.5<br><sub>9,6,11,9,9</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 1.0<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.3 | 16.6 |
| Javon Small (MEM) | 99% | 19.9<br><sub>21,12,14,16,19</sub> | 8.7<br><sub>10,4,10,0,5</sub> |  | 2.8<br><sub>3,2,4,2,2</sub> |  | 4.2<br><sub>5,1,1,3,4</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 15.7 |
| Taylor Hendricks (MEM) | 98% | 19.4<br><sub>22,11,12,15,19</sub> | 8.4<br><sub>13,2,3,10,23</sub> |  | 3.6<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.9<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.5 | 0.9 | 12.8 |
| Isaiah Stewart (MEM) | 99% | 18.4<br><sub>21,22,21,12,12</sub> | 8.8<br><sub>3,14,12,9,4</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.3<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.7 |
| Jahmai Mashack (MEM) | 91% | 13.6<br><sub>16,11,-,-,-</sub> | 3.2<br><sub>3,0,-,-,-</sub> |  | 1.7<br><sub>2,1,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Olivier-Maxence Prosper (MEM) | 72% | 13.4<br><sub>5,-,12,5,4</sub> | 5.8<br><sub>6,-,0,0,2</sub> |  | 2.3<br><sub>0,-,1,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.8 |
| Lawson Lovering (MEM) | 56% | 7.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 4.2 |

</details>

<details><summary>if Austin Reaves plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Austin Reaves (LAL) | 100% | 37.0<br><sub>38,36,37,27,34</sub> | 27.9<br><sub>35,27,16,18,25</sub> | 26.5 · – | 4.5<br><sub>7,4,2,3,7</sub> | 4.5 | 6.2<br><sub>8,8,6,4,6</sub> | 6.5 | 2.6<br><sub>6,4,0,1,1</sub> | 2.5 | 1.1 | 0.5 | 3.5 | 38.7 |
| Walker Kessler (LAL) | 99% | 32.3<br><sub>30,35,34,25,28</sub> | 13.1<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 11.6<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.2<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.8 | 2.5 | 1.8 | 26.8 |
| Quentin Grimes (LAL) | 99% | 31.3<br><sub>31,37,20,22,32</sub> | 15.3<br><sub>9,25,3,4,18</sub> |  | 3.4<br><sub>2,3,3,4,2</sub> |  | 3.6<br><sub>3,7,0,2,5</sub> |  | 2.0<br><sub>3,2,0,0,3</sub> |  | 0.8 | 0.4 | 2.0 | 22.3 |
| Jake LaRavia (LAL) | 99% | 28.0<br><sub>34,37,33,18,28</sub> | 8.2<br><sub>11,13,9,4,5</sub> |  | 4.5<br><sub>2,2,5,3,5</sub> |  | 2.0<br><sub>3,1,1,0,1</sub> |  | 0.9<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.2 | 14.7 |
| Matisse Thybulle (LAL) | 99% | 24.2<br><sub>6,-,23,16,27</sub> | 7.3<br><sub>0,-,3,0,13</sub> |  | 2.7<br><sub>0,-,1,4,2</sub> |  | 1.4<br><sub>0,-,3,0,0</sub> |  | 1.1<br><sub>0,-,1,0,3</sub> |  | 2.2 | 0.8 | 1.0 | 11.4 |
| Ziaire Williams (LAL) | 99% | 21.1<br><sub>20,32,23,18,19</sub> | 8.5<br><sub>3,14,5,16,4</sub> |  | 2.5<br><sub>1,6,3,1,2</sub> |  | 1.2<br><sub>0,3,1,0,0</sub> |  | 1.1<br><sub>1,3,1,2,0</sub> |  | 0.9 | 0.3 | 0.9 | 12.2 |
| Collin Sexton (LAL) | 99% | 19.6<br><sub>17,23,12,13,20</sub> | 13.2<br><sub>8,14,10,10,14</sub> |  | 2.0<br><sub>3,2,1,0,4</sub> |  | 2.7<br><sub>2,4,1,1,5</sub> |  | 1.3<br><sub>1,0,2,2,2</sub> |  | 0.7 | 0.2 | 1.7 | 17.8 |
| Sandro Mamukelashvili (LAL) | 99% | 17.0<br><sub>9,19,11,16,13</sub> | 7.5<br><sub>0,6,5,7,7</sub> |  | 3.5<br><sub>2,6,2,6,1</sub> |  | 1.2<br><sub>1,2,0,0,0</sub> |  | 0.8<br><sub>0,0,1,2,1</sub> |  | 0.6 | 0.4 | 0.7 | 12.2 |
| Jarred Vanderbilt (LAL) | 80% | 12.4<br><sub>-,11,11,11,14</sub> | 2.6<br><sub>-,0,2,0,2</sub> |  | 3.8<br><sub>-,5,4,6,6</sub> |  | 0.9<br><sub>-,1,1,2,0</sub> |  | 0.0<br><sub>-,0,0,0,0</sub> |  | 0.8 | 0.2 | 0.6 | 7.3 |
| Adou Thiero (LAL) | 88% | 10.9<br><sub>19,-,-,16,9</sub> | 3.3<br><sub>11,-,-,3,0</sub> |  | 2.2<br><sub>1,-,-,6,1</sub> |  | 0.7<br><sub>1,-,-,1,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.6 | 0.6 | 6.2 |
| Carson Cooper (LAL) | 35% | 9.5<br><sub>-,-,-,-,-</sub> | 3.1<br><sub>-,-,-,-,-</sub> |  | 2.8<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.6 | 7.3 |
| Cameron Carr (LAL) | 12% | 9.1<br><sub>-,8,-,12,5</sub> | 4.5<br><sub>-,3,-,11,2</sub> |  | 1.2<br><sub>-,2,-,2,1</sub> |  | 0.6<br><sub>-,0,-,1,1</sub> |  | 0.5<br><sub>-,1,-,3,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.2 |
| AK Okereke (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Jaden Hardy (LAL) | 52% | 8.6<br><sub>-,-,-,6,6</sub> | 5.0<br><sub>-,-,-,6,0</sub> |  | 0.8<br><sub>-,-,-,0,0</sub> |  | 0.9<br><sub>-,-,-,2,1</sub> |  | 0.7<br><sub>-,-,-,2,0</sub> |  | 0.2 | 0.1 | 0.7 | 6.7 |
| Arthur Kaluma (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.6<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.2 | 0.4 | 5.9 |
| Kevon Looney (LAL) | 35% | 7.7<br><sub>-,-,-,7,-</sub> | 1.9<br><sub>-,-,-,2,-</sub> |  | 2.9<br><sub>-,-,-,3,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.3 | 5.3 |
| Bronny James (LAL) | 52% | 7.6<br><sub>-,-,-,9,6</sub> | 2.4<br><sub>-,-,-,0,7</sub> |  | 0.8<br><sub>-,-,-,0,1</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.1<br><sub>-,-,-,0,1</sub> |  | 0.3 | 0.2 | 0.4 | 3.6 |
| Chris Manon (LAL) | 52% | 6.0<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.2 | 3.4 |
| Cam Spencer (MEM) | 99% | 32.0<br><sub>27,36,34,32,31</sub> | 16.4<br><sub>25,11,14,21,20</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.5<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.3 | 27.8 |
| Cedric Coward (MEM) | 99% | 31.6<br><sub>24,36,31,25,28</sub> | 19.9<br><sub>11,31,18,24,15</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.2<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.9<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.5 | 2.7 | 31.0 |
| Jaylen Wells (MEM) | 99% | 24.9<br><sub>24,23,11,27,25</sub> | 9.8<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 3.2<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.3<br><sub>0,0,0,2,2</sub> |  | 1.4<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.8 | 14.3 |
| Cameron Boozer (MEM) | 99% | 23.9<br><sub>-,-,20,21,20</sub> | 11.8<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.5<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.1<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.7 | 0.5 | 2.4 | 21.5 |
| Jerami Grant (MEM) | 99% | 23.6<br><sub>21,20,26,20,19</sub> | 11.5<br><sub>12,9,9,19,7</sub> |  | 2.4<br><sub>1,2,4,4,4</sub> |  | 1.6<br><sub>2,0,2,1,2</sub> |  | 1.6<br><sub>0,1,3,5,0</sub> |  | 0.6 | 0.5 | 1.2 | 15.6 |
| Zach Edey (MEM) | 98% | 20.7<br><sub>19,25,15,22,17</sub> | 8.5<br><sub>9,6,11,9,9</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 7.1<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.2 | 16.5 |
| Javon Small (MEM) | 99% | 19.7<br><sub>21,12,14,16,19</sub> | 8.7<br><sub>10,4,10,0,5</sub> |  | 2.8<br><sub>3,2,4,2,2</sub> |  | 4.2<br><sub>5,1,1,3,4</sub> |  | 1.1<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 15.7 |
| Taylor Hendricks (MEM) | 98% | 19.3<br><sub>22,11,12,15,19</sub> | 8.4<br><sub>13,2,3,10,23</sub> |  | 3.6<br><sub>3,1,2,4,4</sub> |  | 0.8<br><sub>1,0,1,0,1</sub> |  | 0.9<br><sub>2,0,0,2,0</sub> |  | 0.7 | 0.5 | 0.8 | 12.8 |
| Isaiah Stewart (MEM) | 99% | 18.5<br><sub>21,22,21,12,12</sub> | 8.7<br><sub>3,14,12,9,4</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.2<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.6<br><sub>0,0,0,0,0</sub> |  | 0.6<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.9 | 1.0 | 13.6 |
| Jahmai Mashack (MEM) | 91% | 13.5<br><sub>16,11,-,-,-</sub> | 3.2<br><sub>3,0,-,-,-</sub> |  | 1.7<br><sub>2,1,-,-,-</sub> |  | 1.5<br><sub>1,2,-,-,-</sub> |  | 0.2<br><sub>1,0,-,-,-</sub> |  | 0.7 | 0.3 | 0.7 | 6.4 |
| Olivier-Maxence Prosper (MEM) | 72% | 13.4<br><sub>5,-,12,5,4</sub> | 5.8<br><sub>6,-,0,0,2</sub> |  | 2.3<br><sub>0,-,1,0,0</sub> |  | 0.7<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>1,-,0,0,0</sub> |  | 0.5 | 0.1 | 0.6 | 8.8 |
| Lawson Lovering (MEM) | 56% | 7.6<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.5 | 4.2 |

</details>

<details><summary>if Kris Murray plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Quentin Grimes (LAL) | 99% | 34.7<br><sub>31,37,20,22,32</sub> | 19.6<br><sub>9,25,3,4,18</sub> |  | 3.9<br><sub>2,3,3,4,2</sub> |  | 4.6<br><sub>3,7,0,2,5</sub> |  | 2.3<br><sub>3,2,0,0,3</sub> |  | 0.9 | 0.4 | 2.9 | 28.1 |
| Walker Kessler (LAL) | 99% | 32.5<br><sub>30,35,34,25,28</sub> | 14.4<br><sub>12,12,17,5,7</sub> | 12.5 · –<br><sub>o 48% · u 52%</sub> | 12.0<br><sub>8,13,20,4,15</sub> | 11.5<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>3,0,3,0,1</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.9 | 2.5 | 2.1 | 29.0 |
| Jake LaRavia (LAL) | 99% | 29.7<br><sub>34,37,33,18,28</sub> | 9.4<br><sub>11,13,9,4,5</sub> |  | 4.8<br><sub>2,2,5,3,5</sub> |  | 2.5<br><sub>3,1,1,0,1</sub> |  | 1.0<br><sub>2,2,1,1,1</sub> |  | 1.3 | 0.6 | 1.6 | 16.7 |
| Matisse Thybulle (LAL) | 99% | 27.9<br><sub>6,-,23,16,27</sub> | 9.5<br><sub>0,-,3,0,13</sub> |  | 3.2<br><sub>0,-,1,4,2</sub> |  | 1.7<br><sub>0,-,3,0,0</sub> |  | 1.5<br><sub>0,-,1,0,3</sub> |  | 2.5 | 0.8 | 1.5 | 14.4 |
| Ziaire Williams (LAL) | 99% | 24.7<br><sub>20,32,23,18,19</sub> | 11.2<br><sub>3,14,5,16,4</sub> |  | 3.1<br><sub>1,6,3,1,2</sub> |  | 1.5<br><sub>0,3,1,0,0</sub> |  | 1.5<br><sub>1,3,1,2,0</sub> |  | 1.1 | 0.3 | 1.2 | 15.9 |
| Collin Sexton (LAL) | 99% | 23.7<br><sub>17,23,12,13,20</sub> | 16.6<br><sub>8,14,10,10,14</sub> |  | 2.6<br><sub>3,2,1,0,4</sub> |  | 3.6<br><sub>2,4,1,1,5</sub> |  | 1.7<br><sub>1,0,2,2,2</sub> |  | 0.9 | 0.2 | 2.0 | 22.8 |
| Sandro Mamukelashvili (LAL) | 99% | 19.8<br><sub>9,19,11,16,13</sub> | 9.4<br><sub>0,6,5,7,7</sub> |  | 4.1<br><sub>2,6,2,6,1</sub> |  | 1.7<br><sub>1,2,0,0,0</sub> |  | 1.1<br><sub>0,0,1,2,1</sub> |  | 0.7 | 0.5 | 1.1 | 15.2 |
| Cameron Carr (LAL) | 12% | 15.9<br><sub>-,8,-,12,5</sub> | 8.1<br><sub>-,3,-,11,2</sub> |  | 2.1<br><sub>-,2,-,2,1</sub> |  | 1.1<br><sub>-,0,-,1,1</sub> |  | 1.1<br><sub>-,1,-,3,0</sub> |  | 0.4 | 0.1 | 1.0 | 11.3 |
| Adou Thiero (LAL) | 88% | 14.8<br><sub>19,-,-,16,9</sub> | 4.9<br><sub>11,-,-,3,0</sub> |  | 3.1<br><sub>1,-,-,6,1</sub> |  | 1.0<br><sub>1,-,-,1,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.6 | 0.8 | 1.0 | 9.0 |
| Jarred Vanderbilt (LAL) | 80% | 14.7<br><sub>-,11,11,11,14</sub> | 3.4<br><sub>-,0,2,0,2</sub> |  | 4.8<br><sub>-,5,4,6,6</sub> |  | 1.2<br><sub>-,1,1,2,0</sub> |  | 0.1<br><sub>-,0,0,0,0</sub> |  | 1.0 | 0.2 | 0.8 | 9.4 |
| Jaden Hardy (LAL) | 52% | 13.9<br><sub>-,-,-,6,6</sub> | 8.4<br><sub>-,-,-,6,0</sub> |  | 1.3<br><sub>-,-,-,0,0</sub> |  | 1.5<br><sub>-,-,-,2,1</sub> |  | 1.2<br><sub>-,-,-,2,0</sub> |  | 0.4 | 0.1 | 1.2 | 11.2 |
| Bronny James (LAL) | 52% | 12.5<br><sub>-,-,-,9,6</sub> | 4.2<br><sub>-,-,-,0,7</sub> |  | 1.2<br><sub>-,-,-,0,1</sub> |  | 0.6<br><sub>-,-,-,0,0</sub> |  | 0.3<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.2 | 0.7 | 6.0 |
| Carson Cooper (LAL) | 35% | 12.3<br><sub>-,-,-,-,-</sub> | 4.0<br><sub>-,-,-,-,-</sub> |  | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.8<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.3 | 0.8 | 9.4 |
| Kevon Looney (LAL) | 35% | 9.4<br><sub>-,-,-,7,-</sub> | 2.2<br><sub>-,-,-,2,-</sub> |  | 3.6<br><sub>-,-,-,3,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.4 | 0.3 | 0.4 | 6.6 |
| Chris Manon (LAL) | 52% | 8.9<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.2 | 0.3 | 5.1 |
| Arthur Kaluma (LAL) | 23% | 8.7<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.1 |
| AK Okereke (LAL) | 23% | 8.6<br><sub>-,-,-,-,-</sub> | 3.7<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Cam Spencer (MEM) | 99% | 30.8<br><sub>27,36,34,32,31</sub> | 16.2<br><sub>25,11,14,21,20</sub> | 16.5 · –<br><sub>o 46% · u 54%</sub> | 3.4<br><sub>5,6,3,2,4</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 7.9<br><sub>3,7,7,11,11</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>2,1,3,4,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.2 | 2.4 | 27.5 |
| Cedric Coward (MEM) | 99% | 30.6<br><sub>24,36,31,25,28</sub> | 19.7<br><sub>11,31,18,24,15</sub> | 19.5 · –<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>5,6,9,3,6</sub> | 7.5<br><sub>o 45% · u 55%</sub> | 3.6<br><sub>0,3,6,2,6</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,7,4,5,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.0 | 0.4 | 2.7 | 30.3 |
| Kris Murray (MEM) | 100% | 23.7<br><sub>23,31,28,22,24</sub> | 5.6<br><sub>0,8,7,6,4</sub> | 4.5 · – | 3.5<br><sub>2,6,7,1,3</sub> | 3.5 | 1.8<br><sub>0,1,6,2,3</sub> |  | 0.6<br><sub>0,2,1,2,0</sub> |  | 1.0 | 0.4 | 0.9 | 10.9 |
| Jaylen Wells (MEM) | 99% | 23.1<br><sub>24,23,11,27,25</sub> | 9.3<br><sub>0,6,7,14,4</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>4,5,2,2,5</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.2<br><sub>0,0,0,2,2</sub> |  | 1.3<br><sub>0,1,1,1,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.7 | 0.1 | 0.7 | 13.5 |
| Cameron Boozer (MEM) | 99% | 22.1<br><sub>-,-,20,21,20</sub> | 11.2<br><sub>-,-,11,9,11</sub> | 12.5 · –<br><sub>o 44% · u 56%</sub> | 5.8<br><sub>-,-,6,5,6</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>-,-,2,6,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.0<br><sub>-,-,0,0,1</sub> | 1.5<br><sub>o 32% · u 68%</sub> | 0.6 | 0.4 | 2.4 | 20.3 |
| Jerami Grant (MEM) | 99% | 21.4<br><sub>21,20,26,20,19</sub> | 11.1<br><sub>12,9,9,19,7</sub> |  | 2.3<br><sub>1,2,4,4,4</sub> |  | 1.4<br><sub>2,0,2,1,2</sub> |  | 1.4<br><sub>0,1,3,5,0</sub> |  | 0.5 | 0.5 | 1.1 | 14.8 |
| Zach Edey (MEM) | 98% | 19.1<br><sub>19,25,15,22,17</sub> | 8.0<br><sub>9,6,11,9,9</sub> | 9.5 · –<br><sub>o 44% · u 56%</sub> | 6.4<br><sub>6,8,8,5,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 0.9<br><sub>0,3,1,2,0</sub> |  | 0.0<br><sub>1,0,0,0,0</sub> |  | 0.5 | 0.9 | 1.3 | 15.3 |
| Javon Small (MEM) | 99% | 18.1<br><sub>21,12,14,16,19</sub> | 8.3<br><sub>10,4,10,0,5</sub> |  | 2.6<br><sub>3,2,4,2,2</sub> |  | 4.0<br><sub>5,1,1,3,4</sub> |  | 1.0<br><sub>2,0,2,0,1</sub> |  | 0.7 | 0.1 | 1.4 | 14.9 |
| Taylor Hendricks (MEM) | 98% | 16.9<br><sub>22,11,12,15,19</sub> | 7.8<br><sub>13,2,3,10,23</sub> |  | 3.1<br><sub>3,1,2,4,4</sub> |  | 0.7<br><sub>1,0,1,0,1</sub> |  | 0.8<br><sub>2,0,0,2,0</sub> |  | 0.6 | 0.4 | 0.8 | 11.7 |
| Isaiah Stewart (MEM) | 99% | 16.0<br><sub>21,22,21,12,12</sub> | 7.9<br><sub>3,14,12,9,4</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 3.6<br><sub>4,5,5,5,1</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 0.5<br><sub>0,0,0,0,0</sub> |  | 0.5<br><sub>0,0,0,1,0</sub> |  | 0.3 | 0.8 | 0.9 | 12.1 |
| Jahmai Mashack (MEM) | 91% | 11.2<br><sub>16,11,-,-,-</sub> | 2.6<br><sub>3,0,-,-,-</sub> |  | 1.4<br><sub>2,1,-,-,-</sub> |  | 1.3<br><sub>1,2,-,-,-</sub> |  | 0.1<br><sub>1,0,-,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 5.3 |
| Olivier-Maxence Prosper (MEM) | 72% | 9.7<br><sub>5,-,12,5,4</sub> | 4.7<br><sub>6,-,0,0,2</sub> |  | 1.7<br><sub>0,-,1,0,0</sub> |  | 0.5<br><sub>0,-,1,0,0</sub> |  | 0.4<br><sub>1,-,0,0,0</sub> |  | 0.4 | 0.1 | 0.4 | 6.8 |
| Lawson Lovering (MEM) | 56% | 6.3<br><sub>-,-,-,-,-</sub> | 1.9<br><sub>-,-,-,-,-</sub> |  | 1.4<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 3.6 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-27/`._
