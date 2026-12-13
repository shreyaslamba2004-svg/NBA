# NBA model · Sun 13 Dec 2026 (US date)

Updated **Mon 14 Dec, 08:44 AM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-13/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| LAC @ SAS | player minutes | Carter Bryant projected 30 min; most in his last 10 games is 26 | minutes 30 vs 14 this season; teammates out: Fox, Johnson (~53 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| IND to win | DET @ IND | draftkings | 1.97 | 1.84 | 2.25 | 44.5% | 54.3% | 54.3% | +7.0% | -12.3% | 1.8% |
| Kevin Durant PA over 29.5 (30+) | HOU @ CHI | draftkings | 3.75 | 3.55 | 2.54 | 39.4% | 24.9% | 28.1% | +5.6% | +47.5% | 0.5% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Durant PA over 39.5 (40+) | HOU @ CHI | draftkings | 18.80 | 15.13 | 8.15 | 12.3% | 5.0% | 6.6% | +24.2% | +130.6% | 0.3% |
| Kevin Durant PTS over 34.5 (35+) | HOU @ CHI | draftkings | 18.20 | 15.13 | 8.54 | 11.7% | 5.1% | 6.6% | +20.2% | +113.0% | 0.3% |
| Kevin Durant PRA over 44.5 (45+) | HOU @ CHI | draftkings | 14.40 | 12.15 | 7.02 | 14.2% | 6.5% | 8.2% | +18.4% | +105.0% | 0.3% |
| Andrew Nembhard AST over 11.5 (12+) | DET @ IND | draftkings | 15.40 | 13.11 | 7.67 | 13.0% | 6.1% | 7.6% | +17.5% | +100.7% | 0.3% |
| Kevin Durant PRA over 49.5 (50+) | HOU @ CHI | draftkings | 26.00 | 22.47 | 13.50 | 7.4% | 3.6% | 4.5% | +15.7% | +92.6% | 0.2% |
| Kevin Durant PA over 34.5 (35+) | HOU @ CHI | draftkings | 8.10 | 7.08 | 4.33 | 23.1% | 11.5% | 14.1% | +14.4% | +87.1% | 0.5% |
| Kevin Huerter PA over 24.5 (25+) | DET @ IND | draftkings | 14.40 | 12.74 | 7.96 | 12.6% | 6.5% | 7.8% | +13.1% | +81.0% | 0.2% |
| Kevin Huerter PRA over 29.5 (30+) | DET @ IND | draftkings | 14.00 | 12.48 | 7.91 | 12.7% | 6.7% | 8.0% | +12.2% | +77.1% | 0.2% |
| Kevin Huerter PTS over 19.5 (20+) | DET @ IND | draftkings | 12.80 | 11.51 | 7.42 | 13.5% | 7.3% | 8.7% | +11.2% | +72.6% | 0.2% |
| Andrew Nembhard AST over 9.5 (10+) | DET @ IND | draftkings | 6.20 | 5.58 | 3.60 | 27.8% | 15.1% | 17.9% | +11.1% | +72.2% | 0.5% |
| Kevin Durant PRA over 39.5 (40+) | HOU @ CHI | draftkings | 6.81 | 6.14 | 3.97 | 25.2% | 13.7% | 16.3% | +11.0% | +71.6% | 0.5% |
| Kevin Durant PTS over 29.5 (30+) | HOU @ CHI | draftkings | 7.60 | 6.85 | 4.43 | 22.6% | 12.3% | 14.6% | +10.9% | +71.4% | 0.4% |
| Kevin Durant AST over 7.5 (8+) | HOU @ CHI | draftkings | 13.60 | 12.36 | 8.14 | 12.3% | 6.9% | 8.1% | +10.0% | +67.2% | 0.2% |
| Kevin Huerter PRA over 24.5 (25+) | DET @ IND | draftkings | 5.66 | 5.21 | 3.50 | 28.6% | 16.5% | 19.2% | +8.8% | +61.8% | 0.5% |
| Kevin Huerter PA over 19.5 (20+) | DET @ IND | draftkings | 5.24 | 4.83 | 3.26 | 30.7% | 17.8% | 20.7% | +8.6% | +60.9% | 0.5% |
| Amen Thompson STL over 2.5 (3+) | HOU @ CHI | draftkings | 7.20 | 6.68 | 4.57 | 21.9% | 13.0% | 15.0% | +7.8% | +57.5% | 0.3% |
| Pascal Siakam PA over 39.5 (40+) | DET @ IND | draftkings | 16.80 | 15.60 | 10.68 | 9.4% | 5.6% | 6.4% | +7.8% | +57.2% | 0.1% |
| Reed Sheppard STL over 2.5 (3+) | HOU @ CHI | draftkings | 9.90 | 9.19 | 6.30 | 15.9% | 9.4% | 10.9% | +7.7% | +57.2% | 0.2% |
| Pascal Siakam PTS over 39.5 (40+) | DET @ IND | draftkings | 31.00 | 28.90 | 20.06 | 5.0% | 3.0% | 3.5% | +7.1% | +54.5% | 0.1% |
| Pascal Siakam PTS over 34.5 (35+) | DET @ IND | draftkings | 15.20 | 14.22 | 9.94 | 10.1% | 6.2% | 7.0% | +6.8% | +53.0% | 0.1% |
| Amen Thompson STL over 3.5 (4+) | HOU @ CHI | draftkings | 17.40 | 16.53 | 11.88 | 8.4% | 5.4% | 6.0% | +5.3% | +46.5% | 0.1% |
| Kevin Huerter PTS over 14.5 (15+) | DET @ IND | draftkings | 4.16 | 3.96 | 2.86 | 34.9% | 22.5% | 25.3% | +5.1% | +45.3% | 0.4% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard AST over 8.5 (9+) | DET @ IND | draftkings | 3.99 | 3.76 | 2.65 | 37.7% | 23.4% | 26.6% | +6.2% | +50.5% | 0.5% |

## Wait for news

These look good but hinge on a questionable player. The model's chance is shown both ways; the EV column weights them by how likely he is to play. Re-check once his status is confirmed (the sheet updates itself).

| Bet | Game | Book | Odds | Wait for news on | Model if he sits | Model if he plays | EV now (blended odds he plays) |
|---|--:|--:|--:|--:|--:|--:|--:|
| Luke Kornet PTS under 7.5 | LAC @ SAS | draftkings | 1.91 | Victor Wembanyama | 57.5% | 79.1% | +5.2% |

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kevin Huerter PTS over 9.5 (10+) | DET @ IND | pointsbetau | 1.87 | 1.77 | 1.45 | 68.8% | 52.7% | 56.3% | +5.3% | +28.7% | 1.5% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DET @ IND | Mon 14 Dec 09:00 | 111.8–109.9 | DET 56% | 1.80 / 2.25 | IND +2.5 | 221.5 | IND +1.5 covers 48%; o216.5 61% |
| HOU @ CHI | Mon 14 Dec 10:00 | 121.1–112.5 | HOU 73% | 1.37 / 3.67 | CHI +8.5 | 233.5 | CHI +10.5 covers 55%; o227.5 62% |
| LAC @ SAS | Mon 14 Dec 11:00 | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| NOP @ SAC | Mon 14 Dec 13:00 | 115.3–111.9 | NOP 59% | 1.69 / 2.45 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o229.5 44% |

### DET @ IND
Out: Johnny Furphy (IND), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND), Cade Cunningham (DET), Jalen Duren (DET), Javonte Green (DET), Taurean Prince (DET), Paul Reed (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| John Collins PTS under 13.5 | DET @ IND | tab | 1.95 | 1.93 | 1.94 | 51.6% | 51.9% | 51.8% | +1.2% | +0.7% | 0.3% |
| Kevin Huerter PTS over 10.5 (11+) | DET @ IND | sportsbet | 2.02 | 2.00 | 1.62 | 61.7% | 46.7% | 50.1% | +1.1% | +24.5% | 0.3% |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 100% | 33.3<br><sub>34,33,35,37,28</sub> | 16.8<br><sub>9,4,24,22,20</sub> | 15.5 · 15.5<br><sub>o 50% · u 50%</sub> | 3.8<br><sub>4,4,3,2,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 5.3<br><sub>4,2,4,3,6</sub> | 4.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,2,4,4</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.2 | 0.2 | 2.3 | 25.9 |
| Ausar Thompson | 100% | 31.5<br><sub>36,29,33,35,29</sub> | 12.7<br><sub>11,10,11,18,12</sub> | 11.5 · 11.5<br><sub>o 54% · u 46%</sub> | 8.4<br><sub>7,3,4,13,11</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>7,6,6,10,7</sub> | 5.5<br><sub>o 54% · u 46%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.9 | 1.2 | 2.0 | 27.1 |
| Isaiah Joe | 100% | 31.2<br><sub>33,31,36,32,31</sub> | 17.4<br><sub>23,18,15,21,12</sub> | 17.5 · 17.5<br><sub>o 48% · u 52%</sub> | 3.4<br><sub>2,8,0,1,5</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.0<br><sub>4,10,1,0,8</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 3.3<br><sub>4,4,4,5,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.4 | 0.3 | 1.2 | 23.8 |
| Kevin Huerter | 99% | 30.9<br><sub>27,-,26,31,31</sub> | 12.9<br><sub>12,-,6,9,9</sub> | 9.5 · 10.5<br><sub>o 56% · u 44%</sub> | 4.1<br><sub>2,-,8,4,7</sub> | 3.5<br><sub>o 54% · u 46%</sub> | 3.9<br><sub>3,-,5,3,3</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.7<br><sub>2,-,0,1,1</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 1.1 | 0.6 | 1.7 | 20.9 |
| Duncan Robinson | 100% | 30.3<br><sub>-,21,27,30,30</sub> | 15.4<br><sub>-,6,12,10,15</sub> | 14.5 · 14.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>-,2,1,1,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.4<br><sub>-,2,1,3,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.8<br><sub>-,2,1,1,3</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.0 | 0.3 | 1.2 | 20.8 |
| John Collins | 100% | 27.3<br><sub>24,30,23,28,24</sub> | 14.1<br><sub>5,33,8,14,18</sub> | 13.5 · 13.5<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>3,4,3,3,4</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 1.1<br><sub>1,1,1,0,1</sub> |  | 1.5<br><sub>0,6,0,2,4</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.8 | 1.5 | 21.0 |
| Ronald Holland II | 99% | 18.7<br><sub>20,22,13,14,19</sub> | 7.5<br><sub>16,3,6,6,8</sub> |  | 4.0<br><sub>3,2,3,3,1</sub> |  | 1.5<br><sub>0,6,2,1,2</sub> |  | 0.6<br><sub>2,0,0,0,0</sub> |  | 0.9 | 0.5 | 1.0 | 13.1 |
| Tolu Smith | 63% | 15.4<br><sub>7,18,-,4,24</sub> | 6.2<br><sub>0,10,-,1,11</sub> | 7.5 · 7.5<br><sub>o 46% · u 54%</sub> | 5.7<br><sub>3,8,-,1,10</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 0.8<br><sub>0,1,-,0,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.4 | 0.9 | 0.8 | 12.7 |
| Ebuka Okorie | 58% | 14.3<br><sub>-,-,-,-,20</sub> | 6.0<br><sub>-,-,-,-,5</sub> |  | 1.6<br><sub>-,-,-,-,1</sub> |  | 1.6<br><sub>-,-,-,-,2</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.6 | 0.2 | 1.1 | 9.2 |
| Elijah Harkless | 64% | 13.9<br><sub>12,16,14,13,-</sub> | 4.8<br><sub>0,3,6,0,-</sub> |  | 1.8<br><sub>2,3,1,1,-</sub> |  | 2.9<br><sub>5,6,2,2,-</sub> |  | 0.4<br><sub>0,1,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 9.5 |
| Chaz Lanier | 67% | 12.3<br><sub>-,20,-,2,4</sub> | 4.4<br><sub>-,11,-,0,0</sub> |  | 1.1<br><sub>-,0,-,0,1</sub> |  | 0.6<br><sub>-,1,-,0,0</sub> |  | 0.6<br><sub>-,3,-,0,0</sub> |  | 0.3 | 0.1 | 0.1 | 6.1 |
| Isaac Jones | 25% | 6.0<br><sub>-,-,-,-,-</sub> | 6.3<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.3 | 8.3 |

</details>

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 100% | 32.4<br><sub>38,27,35,27,28</sub> | 13.7<br><sub>9,5,10,5,4</sub> | 13.5 · 12.5<br><sub>o 52% · u 48%</sub> | 2.8<br><sub>1,2,2,2,3</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 7.8<br><sub>9,5,12,6,4</sub> | 6.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,1,2,1,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.2 | 2.8 | 24.3 |
| Pascal Siakam | 100% | 32.1<br><sub>30,33,33,25,28</sub> | 22.0<br><sub>14,38,24,22,20</sub> | 20.5 · 20.5<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>5,2,8,1,6</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>4,4,2,4,3</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 1.8<br><sub>1,3,3,3,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.0 | 0.4 | 2.1 | 31.7 |
| Aaron Nesmith | 100% | 31.2<br><sub>35,34,32,30,33</sub> | 13.3<br><sub>19,6,16,17,10</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 4.1<br><sub>6,5,4,2,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 2.5<br><sub>4,1,3,4,4</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>3,1,2,2,2</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.8 | 0.5 | 1.8 | 20.0 |
| Kelly Oubre Jr. | 97% | 28.9<br><sub>37,31,24,32,33</sub> | 13.3<br><sub>19,17,14,16,14</sub> | 12.5 · 12.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,4,3,5,7</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>0,2,2,1,0</sub> |  | 1.4<br><sub>2,3,1,4,2</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.6 | 1.4 | 18.9 |
| Ivica Zubac | 100% | 27.6<br><sub>34,30,19,24,32</sub> | 11.7<br><sub>14,5,12,16,14</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 10.4<br><sub>16,11,4,12,13</sub> | 10.5<br><sub>o 52% · u 48%</sub> | 1.9<br><sub>4,1,2,4,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.8 | 1.8 | 23.9 |
| Braden Smith | 100% | 19.7<br><sub>-,-,26,4,-</sub> | 5.6<br><sub>-,-,8,0,-</sub> |  | 2.0<br><sub>-,-,4,0,-</sub> |  | 4.2<br><sub>-,-,11,0,-</sub> |  | 0.5<br><sub>-,-,2,0,-</sub> |  | 0.9 | 0.3 | 1.3 | 11.8 |
| Obi Toppin | 97% | 19.4<br><sub>22,18,16,24,20</sub> | 10.4<br><sub>15,8,8,13,9</sub> |  | 4.0<br><sub>2,3,2,6,5</sub> |  | 1.5<br><sub>0,0,3,1,0</sub> |  | 1.2<br><sub>3,0,2,2,1</sub> |  | 0.5 | 0.3 | 1.0 | 15.8 |
| T.J. McConnell | 88% | 16.2<br><sub>12,18,-,17,15</sub> | 7.7<br><sub>8,14,-,5,4</sub> | 8.5 · 8.5<br><sub>o 47% · u 53%</sub> | 2.1<br><sub>1,3,-,1,1</sub> |  | 4.8<br><sub>2,6,-,6,4</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 0.2<br><sub>0,0,-,1,0</sub> |  | 1.0 | 0.2 | 1.4 | 14.7 |
| Jay Huff | 71% | 14.3<br><sub>-,-,20,3,16</sub> | 6.6<br><sub>-,-,12,0,13</sub> |  | 2.8<br><sub>-,-,4,2,5</sub> |  | 0.8<br><sub>-,-,0,1,1</sub> |  | 0.8<br><sub>-,-,1,0,3</sub> |  | 0.3 | 0.8 | 0.7 | 10.1 |
| Jalen Slawson | 97% | 11.7<br><sub>13,-,12,4,9</sub> | 3.8<br><sub>2,-,4,3,3</sub> |  | 2.6<br><sub>2,-,2,1,0</sub> |  | 1.2<br><sub>1,-,2,0,2</sub> |  | 0.3<br><sub>0,-,0,0,1</sub> |  | 0.7 | 0.6 | 0.6 | 7.5 |
| Jarace Walker | 58% | 11.4<br><sub>10,-,-,8,-</sub> | 4.5<br><sub>3,-,-,1,-</sub> |  | 2.7<br><sub>0,-,-,3,-</sub> |  | 1.1<br><sub>1,-,-,0,-</sub> |  | 0.5<br><sub>1,-,-,0,-</sub> |  | 0.3 | 0.2 | 0.7 | 8.4 |
| Kobe Brown | 67% | 9.5<br><sub>-,-,-,-,-</sub> | 3.2<br><sub>-,-,-,-,-</sub> |  | 1.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.6 | 5.7 |
| Larry Nance Jr. | 76% | 8.7<br><sub>10,15,8,19,-</sub> | 3.0<br><sub>4,11,6,7,-</sub> |  | 2.0<br><sub>5,6,3,4,-</sub> |  | 0.5<br><sub>0,0,0,1,-</sub> |  | 0.3<br><sub>0,1,1,1,-</sub> |  | 0.4 | 0.1 | 0.4 | 5.5 |

</details>


### HOU @ CHI
Out: Tobe Awaka (CHI), Leonard Miller (CHI), Norman Powell (CHI), Jaylin Sellers (CHI), Caleb Wilson (CHI)

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Alperen Sengun | 98% | 34.5<br><sub>31,36,39,37,33</sub> | 23.1<br><sub>21,27,19,35,21</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 9.9<br><sub>7,3,10,12,10</sub> | 9.5<br><sub>o 47% · u 53%</sub> | 7.1<br><sub>4,8,8,8,11</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 0.8<br><sub>0,1,0,1,0</sub> | 0.5<br><sub>o 50% · u 50%</sub> | 1.3 | 0.9 | 2.9 | 40.1 |
| Kevin Durant | 99% | 34.5<br><sub>25,32,39,30,34</sub> | 23.2<br><sub>16,15,23,15,33</sub> | 20.5 · –<br><sub>o 50% · u 50%</sub> | 5.3<br><sub>2,4,6,1,3</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 4.7<br><sub>4,0,9,3,8</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.0<br><sub>1,2,3,0,5</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 0.8 | 0.8 | 2.6 | 33.2 |
| Amen Thompson | 96% | 33.3<br><sub>26,39,36,31,27</sub> | 16.9<br><sub>20,22,18,11,12</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 7.1<br><sub>5,6,2,7,8</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 3.8<br><sub>5,2,1,4,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 0.3<br><sub>0,2,1,0,0</sub> |  | 1.6 | 0.7 | 1.8 | 27.8 |
| Jabari Smith Jr. | 99% | 32.5<br><sub>27,36,24,36,30</sub> | 15.6<br><sub>17,18,14,20,17</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 6.4<br><sub>6,11,4,6,5</sub> | 5.5<br><sub>o 57% · u 43%</sub> | 1.7<br><sub>0,2,0,3,1</sub> |  | 2.0<br><sub>4,2,2,1,5</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.7 | 0.7 | 1.1 | 23.7 |
| Fred VanVleet | 86% | 30.3<br><sub>23,32,-,24,29</sub> | 12.4<br><sub>13,9,-,9,8</sub> | 11.5 · –<br><sub>o 52% · u 48%</sub> | 3.0<br><sub>3,1,-,2,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 5.2<br><sub>3,10,-,8,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 2.1<br><sub>3,2,-,1,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4 | 0.4 | 1.2 | 20.6 |
| Tari Eason | 99% | 21.4<br><sub>23,14,26,19,23</sub> | 8.9<br><sub>15,2,13,8,11</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 5.4<br><sub>4,4,11,6,6</sub> | 5.5<br><sub>o 46% · u 54%</sub> | 1.4<br><sub>4,2,3,0,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 0.9<br><sub>3,0,0,1,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.1 | 0.7 | 1.1 | 15.8 |
| Marcus Smart | 91% | 20.6<br><sub>21,25,28,25,19</sub> | 6.5<br><sub>6,2,11,2,3</sub> | 6.5 · –<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>3,1,2,4,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.5<br><sub>6,5,4,2,3</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 0.8<br><sub>2,0,0,0,0</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.4 | 1.4 | 11.3 |
| Reed Sheppard | 98% | 18.9<br><sub>19,16,21,24,18</sub> | 8.9<br><sub>9,13,12,18,14</sub> | 8.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>3,1,1,2,2</sub> |  | 2.3<br><sub>6,0,1,3,1</sub> |  | 1.5<br><sub>2,3,2,4,4</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.3 | 0.4 | 0.9 | 13.0 |
| Steven Adams | 67% | 13.9<br><sub>-,-,16,9,15</sub> | 3.7<br><sub>-,-,1,3,6</sub> |  | 5.4<br><sub>-,-,3,2,6</sub> |  | 0.8<br><sub>-,-,1,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.5 | 0.7 | 9.8 |
| Bogdan Bogdanovic | 67% | 11.0<br><sub>13,-,12,-,10</sub> | 4.1<br><sub>2,-,8,-,2</sub> |  | 1.3<br><sub>3,-,1,-,2</sub> |  | 1.1<br><sub>2,-,0,-,2</sub> |  | 0.5<br><sub>0,-,2,-,0</sub> |  | 0.4 | 0.1 | 0.5 | 6.5 |
| Quadir Copeland | 2% | 8.8 | 3.7 |  | 1.6 |  | 0.8 |  | 0.2 |  | 0.3 | 0.2 | 0.4 | 6.0 |
| Clint Capela | 52% | 7.8<br><sub>8,12,-,-,1</sub> | 2.2<br><sub>2,2,-,-,0</sub> |  | 3.1<br><sub>3,4,-,-,0</sub> |  | 0.6<br><sub>2,1,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.3 | 0.5 | 0.3 | 5.9 |
| Oscar Tshiebwe | 64% | 7.4<br><sub>7,-,-,-,-</sub> | 3.0<br><sub>0,-,-,-,-</sub> |  | 3.4<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.0<br><sub>0,-,-,-,-</sub> |  | 0.3 | 0.2 | 0.3 | 6.8 |
| Isaiah Crawford | 58% | 6.0<br><sub>5,-,-,2,1</sub> | 2.2<br><sub>2,-,-,0,0</sub> |  | 1.4<br><sub>2,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.1<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.2 | 0.2 | 3.9 |
| Jae'Sean Tate | 58% | 5.7<br><sub>4,-,-,2,1</sub> | 1.9<br><sub>2,-,-,0,0</sub> |  | 1.3<br><sub>0,-,-,0,0</sub> |  | 0.4<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.2 | 0.1 | 0.2 | 3.7 |
| Bruce Thornton | 63% | 5.7<br><sub>6,-,-,2,1</sub> | 2.6<br><sub>6,-,-,0,0</sub> |  | 0.2<br><sub>0,-,-,0,0</sub> |  | 0.3<br><sub>0,-,-,0,0</sub> |  | 0.2<br><sub>2,-,-,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 3.2 |
| Julian Phillips | 3% | 5.4 | 1.9 |  | 0.6 |  | 0.3 |  | 0.1 |  | 0.3 | 0.1 | 0.2 | 2.7 |

</details>

<details><summary>CHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Josh Giddey | 99% | 30.3<br><sub>-,31,26,-,32</sub> | 14.6<br><sub>-,6,12,-,18</sub> | 12.5 · –<br><sub>o 53% · u 47%</sub> | 6.7<br><sub>-,4,7,-,8</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 8.8<br><sub>-,12,5,-,4</sub> | 8.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>-,0,2,-,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.5 | 2.8 | 30.1 |
| Matas Buzelis | 99% | 29.8<br><sub>35,32,30,21,26</sub> | 17.6<br><sub>22,26,16,8,10</sub> | 16.5 · –<br><sub>o 50% · u 50%</sub> | 5.2<br><sub>7,5,4,4,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.1<br><sub>0,3,3,3,5</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 2.1<br><sub>2,3,1,2,2</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 0.8 | 1.1 | 1.9 | 24.9 |
| Isaac Okoro | 99% | 27.0<br><sub>24,27,18,19,34</sub> | 8.9<br><sub>4,2,5,1,9</sub> | 8.5 · –<br><sub>o 50% · u 50%</sub> | 2.9<br><sub>2,5,0,4,3</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,2,3,2,2</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 1.0<br><sub>0,0,1,0,1</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.4 | 0.9 | 13.6 |
| Jalen Smith | 99% | 26.5<br><sub>30,31,26,18,24</sub> | 14.2<br><sub>9,26,13,2,14</sub> | 11.5 · –<br><sub>o 54% · u 46%</sub> | 7.4<br><sub>12,1,10,5,9</sub> | 6.5<br><sub>o 54% · u 46%</sub> | 2.0<br><sub>3,4,4,1,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.9<br><sub>2,6,2,0,3</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 0.7 | 0.9 | 1.4 | 23.6 |
| Buddy Hield | 96% | 23.4<br><sub>32,17,30,16,22</sub> | 11.8<br><sub>19,6,17,11,10</sub> | 11.5 · –<br><sub>o 51% · u 49%</sub> | 3.2<br><sub>6,1,8,1,5</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 2.0<br><sub>8,0,1,0,1</sub> | 1.5<br><sub>o 59% · u 41%</sub> | 2.1<br><sub>5,2,5,3,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.9 | 0.2 | 1.1 | 17.0 |
| Tre Jones | 99% | 22.1<br><sub>36,20,19,24,20</sub> | 13.6<br><sub>19,16,13,10,17</sub> | 12.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,3,4,5,3</sub> | 2.5<br><sub>o 45% · u 55%</sub> | 4.6<br><sub>8,7,1,6,1</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>0,0,0,0,1</sub> |  | 1.0 | 0.2 | 1.4 | 20.8 |
| Nic Claxton | 98% | 20.9<br><sub>18,17,17,18,24</sub> | 8.0<br><sub>7,4,4,11,5</sub> | 6.5 · –<br><sub>o 52% · u 48%</sub> | 4.8<br><sub>2,3,5,3,6</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 1.7<br><sub>1,3,0,0,2</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 0.9 | 1.1 | 14.5 |
| Patrick Williams | 96% | 18.0<br><sub>24,17,14,18,18</sub> | 6.4<br><sub>5,8,6,5,0</sub> |  | 2.5<br><sub>4,6,1,1,1</sub> |  | 1.3<br><sub>1,0,0,2,3</sub> |  | 0.8<br><sub>1,2,2,1,0</sub> |  | 0.7 | 0.4 | 0.9 | 10.2 |
| Noa Essengue | 98% | 14.7<br><sub>13,17,25,19,13</sub> | 6.4<br><sub>6,11,9,6,9</sub> |  | 3.0<br><sub>3,5,4,3,2</sub> |  | 0.7<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>0,2,1,2,1</sub> |  | 0.6 | 0.2 | 0.8 | 10.1 |
| Jordan Hawkins | 88% | 14.3<br><sub>16,31,21,12,-</sub> | 6.4<br><sub>10,18,0,3,-</sub> |  | 1.6<br><sub>3,4,1,1,-</sub> |  | 1.1<br><sub>0,3,2,3,-</sub> |  | 0.8<br><sub>1,5,0,0,-</sub> |  | 0.4 | 0.2 | 0.6 | 9.1 |
| Zach Collins | 52% | 11.2<br><sub>-,-,3,12,-</sub> | 4.6<br><sub>-,-,5,7,-</sub> |  | 2.8<br><sub>-,-,1,1,-</sub> |  | 1.1<br><sub>-,-,1,0,-</sub> |  | 0.3<br><sub>-,-,1,1,-</sub> |  | 0.3 | 0.3 | 0.6 | 8.5 |
| Dailyn Swain | 63% | 8.5<br><sub>12,-,3,24,-</sub> | 3.4<br><sub>7,-,0,12,-</sub> |  | 1.1<br><sub>1,-,0,2,-</sub> |  | 1.0<br><sub>1,-,1,3,-</sub> |  | 0.2<br><sub>1,-,0,2,-</sub> |  | 0.3 | 0.1 | 0.5 | 5.5 |
| Orlando Robinson | 25% | 7.6<br><sub>-,-,-,-,-</sub> | 2.8<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.4 | 5.8 |

</details>


### LAC @ SAS
Out: De'Aaron Fox (SAS), Keldon Johnson (SAS), Bradley Beal (LAC), Yanic Konan Niederhauser (LAC)

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| Expected (weighted by chance each plays) | 106.2–114.0 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 220.5 | SAS -6.5 covers 54%; o220.5 49% |
| if Victor Wembanyama plays | 105.0–113.7 | LAC 27% | 3.74 / 1.36 | SAS -8.5 | 218.5 | SAS -6.5 covers 56%; o220.5 46% |
| if Tobias Harris plays | 106.8–111.2 | LAC 37% | 2.67 / 1.60 | SAS -4.5 | 217.5 | SAS -6.5 covers 44%; o220.5 44% |
| if Dylan Harper plays | 105.9–113.3 | LAC 30% | 3.37 / 1.42 | SAS -7.5 | 219.5 | SAS -6.5 covers 53%; o220.5 47% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Victor Wembanyama (SAS) | Questionable | 55% | 35.7 | 36.4 | 13.2 | 4.3 | 2.7 | 1.3 | 3.4 | 3.3 | 53.8 | full tables below |
| Tobias Harris (SAS) | Questionable | 55% | 24.5 | 14.3 | 5.2 | 2.0 | 1.1 | 0.9 | 0.5 | 1.2 | 21.4 | full tables below |
| Dylan Harper (SAS) | Questionable | 55% | 31.9 | 22.1 | 5.6 | 5.3 | 1.3 | 1.1 | 0.3 | 2.6 | 33.0 | full tables below |

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 20.0<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.9 |
| Darius Garland | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 0.9 | 0.6 | 0.9 | 14.8 |
| Brook Lopez | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.3<br><sub>14,6,26,1,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.4<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.8 | 0.9 | 17.5 |
| Max Strus | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.9<br><sub>12,3,3,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.2<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 5.0<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler | 99% | 18.0<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.8<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.5 | 0.2 | 1.3 | 13.6 |
| Kobe Sanders | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.9 |
| Isaiah Jackson | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 10.9 |
| Baba Miller | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick | 48% | 9.5<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Jalen Pickett | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |

</details>

<details><summary>SAS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Stephon Castle | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 25.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.7<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.2 | 0.4 | 3.9 | 40.3 |
| Devin Vassell | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 18.9<br><sub>17,17,7,16,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.6 | 1.5 | 27.5 |
| Julian Champagnie | 99% | 32.3<br><sub>35,28,21,32,30</sub> | 16.2<br><sub>27,0,6,6,5</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.9<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.7<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 1.2 | 24.7 |
| Carter Bryant | 98% | 30.3<br><sub>23,26,14,17,22</sub> | 11.3<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.2<br><sub>1,2,0,1,0</sub> |  | 1.8<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.4 | 19.2 |
| Harrison Barnes | 88% | 24.6<br><sub>12,13,-,11,14</sub> | 10.2<br><sub>4,4,-,0,0</sub> |  | 3.1<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.3<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 15.1 |
| Jordan McLaughlin | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 8.3<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.3 | 0.2 | 1.2 | 14.7 |
| Luke Kornet | 99% | 20.8<br><sub>23,13,12,-,-</sub> | 7.3<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 2.0<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 15.5 |
| Tarris Reed Jr. | 63% | 20.5<br><sub>9,-,-,11,9</sub> | 6.1<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.1<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.8 | 1.5 | 15.6 |
| Ja'Kobi Gillespie | 52% | 18.1<br><sub>3,-,-,-,-</sub> | 6.2<br><sub>0,-,-,-,-</sub> |  | 2.2<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 0.9<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 9.9 |
| David Jones Garcia | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.8<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 14.5 |
| Maliq Brown | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.5 | 0.7 | 4.0 |

</details>

<details><summary>if Victor Wembanyama plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.8<br><sub>30,34,-,37,35</sub> | 19.8<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.7 |
| Darius Garland (LAC) | 99% | 31.1<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 6.2<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 2.9 | 26.8 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.8<br><sub>19,17,-,7,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.6<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.4<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.3<br><sub>28,15,29,26,23</sub> | 11.1<br><sub>14,6,26,1,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.8 | 0.9 | 17.3 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.8<br><sub>12,3,3,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.2 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.0<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.6 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.6<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.2<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.3<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.7<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Victor Wembanyama (SAS) | 100% | 35.7<br><sub>-,35,36,35,39</sub> | 36.4<br><sub>-,34,40,35,30</sub> |  | 13.2<br><sub>-,11,6,14,14</sub> |  | 4.3<br><sub>-,5,2,1,1</sub> |  | 2.7<br><sub>-,3,3,4,2</sub> |  | 1.3 | 3.4 | 3.3 | 53.8 |
| Stephon Castle (SAS) | 99% | 35.2<br><sub>36,-,34,32,36</sub> | 22.3<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.9<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.5<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.7 | 36.7 |
| Devin Vassell (SAS) | 99% | 34.8<br><sub>36,32,32,35,32</sub> | 16.5<br><sub>17,17,7,16,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.6 | 1.2 | 25.1 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 12.8<br><sub>27,0,6,6,5</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 5.6<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.3<br><sub>4,2,2,2,3</sub> |  | 2.5<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 1.0 | 20.7 |
| Carter Bryant (SAS) | 98% | 24.8<br><sub>23,26,14,17,22</sub> | 7.4<br><sub>12,5,0,0,7</sub> |  | 4.5<br><sub>5,7,0,2,3</sub> |  | 1.6<br><sub>1,2,0,1,0</sub> |  | 1.2<br><sub>3,1,0,0,1</sub> |  | 0.5 | 0.7 | 1.0 | 13.6 |
| Harrison Barnes (SAS) | 88% | 19.4<br><sub>12,13,-,11,14</sub> | 6.5<br><sub>4,4,-,0,0</sub> |  | 2.4<br><sub>3,0,-,2,2</sub> |  | 1.4<br><sub>1,1,-,3,0</sub> |  | 0.9<br><sub>1,0,-,0,0</sub> |  | 0.4 | 0.1 | 0.5 | 10.3 |
| Luke Kornet (SAS) | 99% | 18.9<br><sub>23,13,12,-,-</sub> | 5.2<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 5.5<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 12.3 |
| Jordan McLaughlin (SAS) | 76% | 17.9<br><sub>8,12,-,11,6</sub> | 5.3<br><sub>0,4,-,8,0</sub> |  | 2.3<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 1.0 | 0.2 | 0.8 | 9.9 |
| Tarris Reed Jr. (SAS) | 63% | 13.3<br><sub>9,-,-,11,9</sub> | 3.4<br><sub>0,-,-,0,0</sub> |  | 5.2<br><sub>3,-,-,6,2</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 0.8 | 9.2 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.9<br><sub>3,-,-,-,-</sub> | 3.6<br><sub>0,-,-,-,-</sub> |  | 1.5<br><sub>0,-,-,-,-</sub> |  | 1.1<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |
| Maliq Brown (SAS) | 52% | 9.2<br><sub>-,-,-,-,-</sub> | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.4<br><sub>-,-,-,-,-</sub> |  | 1.6<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.3 | 0.4 | 2.4 |
| David Jones Garcia (SAS) | 52% | 8.9<br><sub>-,-,-,1,-</sub> | 3.5<br><sub>-,-,-,0,-</sub> |  | 1.7<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.2<br><sub>-,-,-,0,-</sub> |  | 0.5 | 0.1 | 0.6 | 6.3 |

</details>

<details><summary>if Dylan Harper plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 19.9<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 29.8 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.1<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 2.9 | 26.8 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.6<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.3<br><sub>28,15,29,26,23</sub> | 11.2<br><sub>14,6,26,1,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.8 | 0.9 | 17.4 |
| Max Strus (LAC) | 99% | 22.4<br><sub>25,30,28,24,21</sub> | 6.8<br><sub>12,3,3,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.8 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.1<br><sub>2,7,2,6,3</sub> |  | 2.6<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.6 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.3<br><sub>17,17,14,22,11</sub> | 5.9<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.8<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.6 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.6<br><sub>-,12,18,-,14</sub> | 5.3<br><sub>-,0,4,-,16</sub> |  | 1.8<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.5 | 0.2 | 0.6 | 8.3 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.4 |
| Jalen Pickett (LAC) | 26% | 6.2<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Stephon Castle (SAS) | 99% | 34.6<br><sub>36,-,34,32,36</sub> | 23.6<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.1<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.0<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 37.7 |
| Devin Vassell (SAS) | 99% | 33.8<br><sub>36,32,32,35,32</sub> | 18.0<br><sub>17,17,7,16,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.0<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>5,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4 | 0.6 | 1.4 | 26.5 |
| Julian Champagnie (SAS) | 99% | 32.7<br><sub>35,28,21,32,30</sub> | 14.5<br><sub>27,0,6,6,5</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 1.1 | 22.9 |
| Dylan Harper (SAS) | 100% | 31.9<br><sub>-,30,36,8,32</sub> | 22.1<br><sub>-,31,31,5,11</sub> |  | 5.6<br><sub>-,4,3,1,4</sub> |  | 5.3<br><sub>-,4,4,0,7</sub> |  | 1.3<br><sub>-,0,2,0,0</sub> |  | 1.1 | 0.3 | 2.6 | 33.0 |
| Carter Bryant (SAS) | 98% | 27.9<br><sub>23,26,14,17,22</sub> | 9.4<br><sub>12,5,0,0,7</sub> |  | 5.3<br><sub>5,7,0,2,3</sub> |  | 1.9<br><sub>1,2,0,1,0</sub> |  | 1.6<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.8 | 1.2 | 16.6 |
| Harrison Barnes (SAS) | 88% | 21.3<br><sub>12,13,-,11,14</sub> | 8.0<br><sub>4,4,-,0,0</sub> |  | 2.8<br><sub>3,0,-,2,2</sub> |  | 1.6<br><sub>1,1,-,3,0</sub> |  | 1.1<br><sub>1,0,-,0,0</sub> |  | 0.6 | 0.1 | 0.7 | 12.3 |
| Luke Kornet (SAS) | 99% | 19.0<br><sub>23,13,12,-,-</sub> | 6.0<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 5.7<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.7<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 13.3 |
| Jordan McLaughlin (SAS) | 76% | 17.0<br><sub>8,12,-,11,6</sub> | 5.6<br><sub>0,4,-,8,0</sub> |  | 2.4<br><sub>1,0,-,1,1</sub> |  | 2.3<br><sub>0,1,-,0,0</sub> |  | 0.6<br><sub>0,0,-,2,0</sub> |  | 0.9 | 0.2 | 0.8 | 10.3 |
| Tarris Reed Jr. (SAS) | 63% | 14.4<br><sub>9,-,-,11,9</sub> | 4.2<br><sub>0,-,-,0,0</sub> |  | 5.9<br><sub>3,-,-,6,2</sub> |  | 0.7<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.3 | 0.5 | 1.0 | 10.8 |
| Maliq Brown (SAS) | 52% | 12.0<br><sub>-,-,-,-,-</sub> | 0.6<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 2.0<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.4 | 0.5 | 3.1 |
| David Jones Garcia (SAS) | 52% | 11.7<br><sub>-,-,-,1,-</sub> | 5.3<br><sub>-,-,-,0,-</sub> |  | 2.3<br><sub>-,-,-,2,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.3<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.1 |
| Ja'Kobi Gillespie (SAS) | 52% | 11.4<br><sub>3,-,-,-,-</sub> | 3.8<br><sub>0,-,-,-,-</sub> |  | 1.4<br><sub>0,-,-,-,-</sub> |  | 1.0<br><sub>0,-,-,-,-</sub> |  | 0.5<br><sub>0,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.4 | 6.2 |

</details>

<details><summary>if Tobias Harris plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Ingram (LAC) | 98% | 33.7<br><sub>30,34,-,37,35</sub> | 20.1<br><sub>8,18,-,35,18</sub> | 20.5 · –<br><sub>o 48% · u 52%</sub> | 5.5<br><sub>7,6,-,4,4</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>4,9,-,4,8</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.5<br><sub>0,4,-,2,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 0.9 | 0.6 | 2.7 | 30.0 |
| Darius Garland (LAC) | 99% | 31.2<br><sub>34,33,20,32,34</sub> | 18.2<br><sub>10,28,8,16,22</sub> | 18.5 · –<br><sub>o 46% · u 54%</sub> | 2.4<br><sub>1,2,3,2,1</sub> | 2.5<br><sub>o 46% · u 54%</sub> | 6.3<br><sub>8,7,8,7,7</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>1,5,1,1,3</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.9 | 0.2 | 2.9 | 26.9 |
| Rui Hachimura (LAC) | 99% | 29.0<br><sub>33,32,-,24,30</sub> | 12.9<br><sub>19,17,-,7,16</sub> | 12.5 · –<br><sub>o 47% · u 53%</sub> | 5.0<br><sub>7,2,-,2,11</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 1.5<br><sub>2,1,-,0,0</sub> |  | 1.6<br><sub>3,3,-,1,3</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.0 | 19.4 |
| Derrick Jones Jr. (LAC) | 99% | 26.5<br><sub>26,28,33,30,25</sub> | 9.5<br><sub>16,11,27,9,6</sub> | 8.5 · –<br><sub>o 48% · u 52%</sub> | 4.1<br><sub>7,3,7,5,6</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.2<br><sub>2,0,0,1,3</sub> |  | 1.0<br><sub>1,0,4,0,0</sub> | 0.5<br><sub>o 65% · u 35%</sub> | 1.0 | 0.6 | 0.9 | 14.8 |
| Brook Lopez (LAC) | 99% | 23.4<br><sub>28,15,29,26,23</sub> | 11.3<br><sub>14,6,26,1,7</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.6<br><sub>6,4,11,7,2</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.6<br><sub>3,2,2,1,1</sub> |  | 1.3<br><sub>1,2,4,0,0</sub> | 1.5<br><sub>o 43% · u 57%</sub> | 0.6 | 0.8 | 0.9 | 17.5 |
| Max Strus (LAC) | 99% | 22.5<br><sub>25,30,28,24,21</sub> | 7.0<br><sub>12,3,3,10,5</sub> | 7.5 · –<br><sub>o 46% · u 54%</sub> | 3.7<br><sub>3,5,5,4,4</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>4,4,3,5,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.1<br><sub>4,1,1,1,1</sub> | 1.5<br><sub>o 48% · u 52%</sub> | 0.6 | 0.1 | 0.9 | 12.9 |
| Kris Dunn (LAC) | 99% | 19.7<br><sub>21,24,28,21,15</sub> | 4.9<br><sub>9,2,5,5,0</sub> |  | 3.1<br><sub>2,7,2,6,3</sub> |  | 2.7<br><sub>3,1,4,2,4</sub> |  | 0.4<br><sub>1,0,0,1,0</sub> |  | 1.2 | 0.2 | 0.8 | 10.7 |
| Keaton Wagler (LAC) | 99% | 18.1<br><sub>19,15,29,17,16</sub> | 8.9<br><sub>4,9,29,9,10</sub> | 8.5 · –<br><sub>o 47% · u 53%</sub> | 2.9<br><sub>2,2,3,1,8</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>4,1,4,1,1</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9<br><sub>0,1,4,0,1</sub> | 0.5<br><sub>o 61% · u 39%</sub> | 0.5 | 0.1 | 1.4 | 13.6 |
| Kobe Sanders (LAC) | 88% | 14.5<br><sub>6,-,30,7,14</sub> | 5.0<br><sub>0,-,7,2,6</sub> |  | 1.7<br><sub>2,-,5,1,1</sub> |  | 1.1<br><sub>0,-,2,0,0</sub> |  | 0.6<br><sub>0,-,1,0,2</sub> |  | 0.6 | 0.1 | 0.6 | 7.8 |
| Isaiah Jackson (LAC) | 99% | 13.4<br><sub>17,17,14,22,11</sub> | 6.0<br><sub>11,10,11,10,7</sub> | 7.5 · –<br><sub>o 43% · u 57%</sub> | 3.9<br><sub>4,6,5,4,3</sub> | 5.5<br><sub>o 40% · u 60%</sub> | 1.0<br><sub>2,0,2,1,0</sub> |  | 0.1<br><sub>1,0,0,0,0</sub> |  | 0.6 | 0.7 | 0.7 | 10.8 |
| Baba Miller (LAC) | 66% | 11.7<br><sub>-,12,18,-,14</sub> | 5.4<br><sub>-,0,4,-,16</sub> |  | 1.9<br><sub>-,2,6,-,2</sub> |  | 1.1<br><sub>-,1,2,-,0</sub> |  | 0.2<br><sub>-,0,1,-,0</sub> |  | 0.4 | 0.3 | 0.7 | 8.4 |
| Gradey Dick (LAC) | 48% | 9.4<br><sub>-,-,11,-,-</sub> | 3.4<br><sub>-,-,2,-,-</sub> |  | 1.5<br><sub>-,-,2,-,-</sub> |  | 0.5<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 5.3 |
| Jalen Pickett (LAC) | 26% | 6.1<br><sub>-,-,-,-,-</sub> | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 3.8 |
| Blake Wesley (LAC) | 52% | 5.8<br><sub>-,-,-,-,-</sub> | 2.1<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.1 | 0.4 | 3.7 |
| Stephon Castle (SAS) | 99% | 34.2<br><sub>36,-,34,32,36</sub> | 24.1<br><sub>27,-,14,20,15</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 6.2<br><sub>11,-,9,4,5</sub> | 6.5<br><sub>o 44% · u 56%</sub> | 8.5<br><sub>8,-,4,4,5</sub> | 7.5<br><sub>o 56% · u 44%</sub> | 2.6<br><sub>5,-,3,2,3</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.1 | 0.4 | 3.9 | 38.8 |
| Devin Vassell (SAS) | 99% | 33.0<br><sub>36,32,32,35,32</sub> | 17.8<br><sub>17,17,7,16,13</sub> | 15.5 · –<br><sub>o 48% · u 52%</sub> | 4.5<br><sub>4,3,2,3,6</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 4.1<br><sub>9,3,2,5,3</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>5,2,1,3,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.3 | 0.6 | 1.5 | 26.4 |
| Julian Champagnie (SAS) | 99% | 32.4<br><sub>35,28,21,32,30</sub> | 15.1<br><sub>27,0,6,6,5</sub> | 11.5 · –<br><sub>o 53% · u 47%</sub> | 6.0<br><sub>5,5,2,7,5</sub> | 5.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>4,2,2,2,3</sub> |  | 2.6<br><sub>7,0,2,2,1</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.6 | 1.3 | 23.6 |
| Carter Bryant (SAS) | 98% | 30.2<br><sub>23,26,14,17,22</sub> | 10.5<br><sub>12,5,0,0,7</sub> |  | 5.7<br><sub>5,7,0,2,3</sub> |  | 2.2<br><sub>1,2,0,1,0</sub> |  | 1.7<br><sub>3,1,0,0,1</sub> |  | 0.6 | 0.9 | 1.4 | 18.4 |
| Harrison Barnes (SAS) | 88% | 24.7<br><sub>12,13,-,11,14</sub> | 9.6<br><sub>4,4,-,0,0</sub> |  | 3.2<br><sub>3,0,-,2,2</sub> |  | 1.9<br><sub>1,1,-,3,0</sub> |  | 1.3<br><sub>1,0,-,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 14.6 |
| Tobias Harris (SAS) | 100% | 24.5 | 14.3 | 8.5 · – | 5.2 | 3.5 | 2.0 |  | 1.1 | 0.5 | 0.9 | 0.5 | 1.2 | 21.4 |
| Jordan McLaughlin (SAS) | 76% | 22.6<br><sub>8,12,-,11,6</sub> | 7.7<br><sub>0,4,-,8,0</sub> |  | 3.1<br><sub>1,0,-,1,1</sub> |  | 3.2<br><sub>0,1,-,0,0</sub> |  | 0.9<br><sub>0,0,-,2,0</sub> |  | 1.3 | 0.2 | 1.2 | 14.0 |
| Luke Kornet (SAS) | 99% | 20.7<br><sub>23,13,12,-,-</sub> | 6.8<br><sub>5,4,4,-,-</sub> | 7.5 · –<br><sub>o 44% · u 56%</sub> | 6.2<br><sub>3,3,2,-,-</sub> | 6.5<br><sub>o 46% · u 54%</sub> | 1.9<br><sub>2,0,0,-,-</sub> | 1.5<br><sub>o 53% · u 47%</sub> | 0.0<br><sub>0,0,0,-,-</sub> |  | 0.5 | 0.8 | 0.7 | 14.9 |
| Tarris Reed Jr. (SAS) | 63% | 20.4<br><sub>9,-,-,11,9</sub> | 5.7<br><sub>0,-,-,0,0</sub> |  | 8.3<br><sub>3,-,-,6,2</sub> |  | 1.2<br><sub>0,-,-,0,0</sub> |  | 0.0<br><sub>0,-,-,0,0</sub> |  | 0.5 | 0.8 | 1.5 | 15.1 |
| Ja'Kobi Gillespie (SAS) | 52% | 18.2<br><sub>3,-,-,-,-</sub> | 5.7<br><sub>0,-,-,-,-</sub> |  | 2.3<br><sub>0,-,-,-,-</sub> |  | 1.6<br><sub>0,-,-,-,-</sub> |  | 0.8<br><sub>0,-,-,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 9.6 |
| David Jones Garcia (SAS) | 52% | 17.8<br><sub>-,-,-,1,-</sub> | 8.3<br><sub>-,-,-,0,-</sub> |  | 3.3<br><sub>-,-,-,2,-</sub> |  | 2.3<br><sub>-,-,-,0,-</sub> |  | 0.6<br><sub>-,-,-,0,-</sub> |  | 0.9 | 0.2 | 1.1 | 13.9 |
| Maliq Brown (SAS) | 52% | 16.5<br><sub>-,-,-,-,-</sub> | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.7<br><sub>-,-,-,-,-</sub> |  | 2.4<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.6 | 0.7 | 3.9 |

</details>


### NOP @ SAC
Out: Jonathan Mogbo (SAC), Keegan Murray (SAC), Ben Simmons (SAC), Jaron Pierre Jr. (NOP)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Michael Porter Jr. 3PM under 2.5 | NOP @ SAC | draftkings | 2.34 | 2.32 | 1.84 | 54.2% | 39.9% | 43.1% | +0.9% | +26.9% | 0.2% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 115.3–111.9 | NOP 59% | 1.69 / 2.45 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o229.5 44% |
| Expected (weighted by chance each plays) | 115.4–112.0 | NOP 59% | 1.69 / 2.44 | SAC +3.5 | 227.5 | SAC +4.5 covers 53%; o229.5 45% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Bennedict Mathurin (NOP) | Questionable | 55% | 9.9 | 4.7 | 1.7 | 0.8 | 0.3 | 0.3 | 0.1 | 0.6 | 7.1 | small |

<details><summary>NOP players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Zion Williamson | 91% | 32.6<br><sub>-,38,35,32,39</sub> | 23.0<br><sub>-,34,18,29,31</sub> | 23.5 · –<br><sub>o 48% · u 52%</sub> | 6.0<br><sub>-,12,5,9,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 3.7<br><sub>-,5,5,3,6</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 0.5<br><sub>-,2,0,2,1</sub> |  | 1.3 | 0.8 | 2.2 | 32.8 |
| Saddiq Bey | 99% | 29.6<br><sub>31,29,32,27,32</sub> | 14.8<br><sub>6,12,20,7,11</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 4.5<br><sub>7,3,4,3,5</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 2.6<br><sub>5,0,3,4,2</sub> |  | 2.1<br><sub>0,2,3,2,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9 | 0.2 | 1.0 | 21.9 |
| Michael Porter Jr. | 96% | 29.4<br><sub>37,38,41,32,42</sub> | 17.4<br><sub>23,24,35,21,21</sub> | 18.5 · –<br><sub>o 48% · u 52%</sub> | 5.6<br><sub>7,8,6,6,13</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 2.1<br><sub>3,5,2,1,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 2.6<br><sub>4,6,6,5,3</sub> | 2.5<br><sub>o 57% · u 43%</sub> | 1.1 | 0.3 | 1.8 | 25.1 |
| Jeremiah Fears | 99% | 29.1<br><sub>37,37,34,25,24</sub> | 16.4<br><sub>11,21,20,14,4</sub> | 14.5 · –<br><sub>o 51% · u 49%</sub> | 4.1<br><sub>2,3,7,4,2</sub> | 3.5<br><sub>o 57% · u 43%</sub> | 5.2<br><sub>5,6,10,3,2</sub> | 4.5<br><sub>o 57% · u 43%</sub> | 1.3<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.5 | 2.4 | 25.7 |
| Jalen Green | 99% | 27.1<br><sub>-,-,-,28,31</sub> | 14.6<br><sub>-,-,-,19,12</sub> | 14.5 · –<br><sub>o 48% · u 52%</sub> | 3.5<br><sub>-,-,-,2,4</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 3.0<br><sub>-,-,-,1,4</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.8<br><sub>-,-,-,3,2</sub> | 1.5<br><sub>o 51% · u 49%</sub> | 1.1 | 0.3 | 1.9 | 21.1 |
| Herbert Jones | 99% | 23.9<br><sub>32,-,-,15,29</sub> | 6.5<br><sub>2,-,-,3,3</sub> | 5.5 · –<br><sub>o 53% · u 47%</sub> | 2.9<br><sub>5,-,-,3,3</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 2.0<br><sub>2,-,-,1,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.9<br><sub>0,-,-,1,1</sub> | 0.5<br><sub>o 63% · u 37%</sub> | 1.3 | 0.4 | 1.2 | 11.3 |
| Derik Queen | 99% | 20.5<br><sub>31,19,20,15,24</sub> | 10.8<br><sub>22,7,12,7,14</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 6.2<br><sub>12,4,10,4,5</sub> | 5.5<br><sub>o 55% · u 45%</sub> | 2.3<br><sub>1,3,1,2,1</sub> |  | 0.4<br><sub>2,1,0,0,0</sub> |  | 0.9 | 1.0 | 1.9 | 19.3 |
| Yves Missi | 98% | 16.7<br><sub>12,-,17,13,20</sub> | 4.6<br><sub>2,-,2,2,7</sub> | 5.5 · –<br><sub>o 45% · u 55%</sub> | 5.7<br><sub>5,-,9,5,5</sub> | 5.5<br><sub>o 52% · u 48%</sub> | 0.9<br><sub>0,-,1,0,0</sub> |  | 0.0<br><sub>0,-,0,0,0</sub> |  | 0.3 | 1.1 | 0.7 | 11.2 |
| Trendon Watford | 91% | 14.8<br><sub>24,22,18,18,14</sub> | 5.0<br><sub>10,7,2,3,4</sub> |  | 2.9<br><sub>3,6,4,5,0</sub> |  | 1.4<br><sub>1,2,1,2,0</sub> |  | 0.2<br><sub>0,1,0,0,0</sub> |  | 0.5 | 0.4 | 0.9 | 9.2 |
| Bryce McGowens | 66% | 11.0<br><sub>11,34,31,15,-</sub> | 4.3<br><sub>3,18,22,10,-</sub> |  | 1.3<br><sub>3,2,6,1,-</sub> |  | 0.7<br><sub>1,2,3,0,-</sub> |  | 0.4<br><sub>0,4,3,2,-</sub> |  | 0.5 | 0.2 | 0.3 | 6.3 |
| Karlo Matkovic | 62% | 8.9<br><sub>4,10,-,-,-</sub> | 2.9<br><sub>0,1,-,-,-</sub> |  | 2.0<br><sub>0,3,-,-,-</sub> |  | 0.4<br><sub>0,0,-,-,-</sub> |  | 0.2<br><sub>0,0,-,-,-</sub> |  | 0.3 | 0.4 | 0.4 | 5.3 |
| DeAndre Jordan | 35% | 8.5<br><sub>-,26,-,-,-</sub> | 2.4<br><sub>-,3,-,-,-</sub> |  | 3.5<br><sub>-,11,-,-,-</sub> |  | 0.4<br><sub>-,1,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.4 | 0.4 | 6.3 |
| Terance Mann | 52% | 8.0<br><sub>-,-,-,5,-</sub> | 2.1<br><sub>-,-,-,2,-</sub> |  | 1.1<br><sub>-,-,-,0,-</sub> |  | 0.7<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.3 | 3.8 |

</details>

<details><summary>SAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Acuff Jr. | 99% | 37.2<br><sub>38,40,34,37,41</sub> | 26.2<br><sub>31,32,23,22,29</sub> | 25.5 · –<br><sub>o 50% · u 50%</sub> | 3.6<br><sub>6,2,3,3,8</sub> | 3.5<br><sub>o 46% · u 54%</sub> | 7.4<br><sub>5,7,4,5,7</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>2,2,4,2,4</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.3 | 3.6 | 37.3 |
| De'Andre Hunter | 96% | 34.5<br><sub>30,36,35,37,37</sub> | 16.0<br><sub>4,7,9,26,25</sub> | 15.5 · –<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>3,1,2,10,4</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.4<br><sub>1,3,2,4,1</sub> |  | 2.0<br><sub>0,0,1,3,3</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 1.8 | 23.4 |
| Domantas Sabonis | 99% | 31.0<br><sub>31,16,33,30,29</sub> | 15.1<br><sub>14,6,21,8,5</sub> | 14.5 · –<br><sub>o 49% · u 51%</sub> | 13.1<br><sub>19,7,11,13,13</sub> | 12.5<br><sub>o 47% · u 53%</sub> | 5.2<br><sub>3,2,6,4,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.3 | 2.5 | 33.4 |
| Zach LaVine | 88% | 29.5<br><sub>-,-,-,-,-</sub> | 17.7<br><sub>-,-,-,-,-</sub> | 14.5 · –<br><sub>o 53% · u 47%</sub> | 3.1<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 2.6<br><sub>-,-,-,-,-</sub> | 1.5<br><sub>o 63% · u 37%</sub> | 0.8 | 0.3 | 2.0 | 23.4 |
| Precious Achiuwa | 99% | 22.0<br><sub>20,35,7,30,20</sub> | 9.4<br><sub>18,14,2,9,9</sub> | 11.5 · –<br><sub>o 43% · u 57%</sub> | 6.2<br><sub>4,8,2,5,7</sub> | 6.5<br><sub>o 52% · u 48%</sub> | 1.4<br><sub>1,4,0,2,1</sub> |  | 0.3<br><sub>1,0,0,0,0</sub> |  | 0.9 | 0.8 | 1.0 | 17.0 |
| Maxime Raynaud | 98% | 18.4<br><sub>-,-,11,15,19</sub> | 9.5<br><sub>-,-,6,4,11</sub> |  | 5.3<br><sub>-,-,2,2,3</sub> |  | 1.4<br><sub>-,-,2,5,2</sub> |  | 0.3<br><sub>-,-,0,0,0</sub> |  | 0.4 | 0.4 | 1.0 | 16.1 |
| Leaky Black | 97% | 16.6<br><sub>19,9,22,16,15</sub> | 4.0<br><sub>0,2,9,4,2</sub> |  | 2.8<br><sub>5,2,4,1,2</sub> |  | 1.2<br><sub>1,1,2,0,0</sub> |  | 0.5<br><sub>0,0,1,0,0</sub> |  | 1.1 | 0.5 | 0.4 | 8.0 |
| Malik Monk | 63% | 15.7<br><sub>27,-,-,-,12</sub> | 8.3<br><sub>15,-,-,-,4</sub> |  | 1.4<br><sub>3,-,-,-,1</sub> |  | 2.8<br><sub>1,-,-,-,1</sub> |  | 1.0<br><sub>3,-,-,-,0</sub> |  | 0.5 | 0.3 | 1.2 | 12.5 |
| Gabe Vincent | 88% | 14.2<br><sub>13,14,14,15,17</sub> | 5.5<br><sub>3,12,6,9,0</sub> |  | 1.1<br><sub>1,1,0,0,0</sub> |  | 1.4<br><sub>0,0,1,5,3</sub> |  | 0.8<br><sub>1,3,2,1,0</sub> |  | 0.5 | 0.1 | 0.7 | 8.0 |
| Emanuel Sharp | 99% | 13.9<br><sub>28,12,29,9,11</sub> | 4.9<br><sub>9,6,17,0,9</sub> |  | 1.1<br><sub>2,0,4,1,1</sub> |  | 0.8<br><sub>2,0,1,0,0</sub> |  | 0.7<br><sub>2,2,3,0,1</sub> |  | 0.7 | 0.2 | 0.6 | 6.8 |
| Dylan Cardwell | 76% | 11.2<br><sub>16,30,6,3,-</sub> | 3.0<br><sub>2,10,0,0,-</sub> |  | 4.2<br><sub>4,10,1,1,-</sub> |  | 0.7<br><sub>0,0,0,0,-</sub> |  | 0.0<br><sub>0,0,0,0,-</sub> |  | 0.4 | 0.9 | 0.5 | 7.9 |
| Daeqwon Plowden | 58% | 9.7<br><sub>-,14,19,13,-</sub> | 3.6<br><sub>-,2,2,3,-</sub> |  | 1.1<br><sub>-,1,3,1,-</sub> |  | 0.5<br><sub>-,1,1,0,-</sub> |  | 0.5<br><sub>-,0,0,1,-</sub> |  | 0.3 | 0.1 | 0.3 | 5.1 |
| Alex Karaban | 47% | 6.7<br><sub>-,-,-,-,-</sub> | 1.1<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.0<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 2.5 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-13/`._
