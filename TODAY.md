# NBA model · Sun 20 Dec 2026 (US date)

Updated **Mon 21 Dec, 12:08 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-20/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

All automatic checks passed (team minutes, player minutes vs recent games, team points vs market, player points vs DraftKings).

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| MIL to win | GSW @ MIL | draftkings | 3.59 | 2.42 | 3.57 | 28.0% | 41.3% | 41.3% | +48.4% | +0.5% | 2.0% |
| AJ Green PTS over 7.5 (8+) | GSW @ MIL | pointsbetau | 1.87 | 1.68 | 1.59 | 62.8% | 58.7% | 59.7% | +11.6% | +17.4% | 2.0% |
| Baylor Scheierman PTS over 6.5 (7+) | DET @ BOS | draftkings | 2.01 | 1.90 | 1.62 | 61.9% | 49.8% | 52.6% | +5.8% | +24.3% | 1.4% |
| Sam Hauser PTS over 9.5 (10+) | DET @ BOS | draftkings | 3.94 | 3.75 | 2.76 | 36.2% | 23.7% | 26.7% | +5.1% | +42.8% | 0.4% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyle Kuzma PA over 29.5 (30+) | GSW @ MIL | draftkings | 13.20 | 10.76 | 6.08 | 16.5% | 7.1% | 9.3% | +22.7% | +117.2% | 0.5% |
| Kyle Kuzma PTS over 24.5 (25+) | GSW @ MIL | draftkings | 10.70 | 8.90 | 5.17 | 19.3% | 8.7% | 11.2% | +20.2% | +107.0% | 0.5% |
| Stephen Curry PRA over 54.5 (55+) | GSW @ MIL | draftkings | 19.20 | 16.08 | 9.43 | 10.6% | 4.9% | 6.2% | +19.4% | +103.5% | 0.3% |
| Kyle Kuzma PTS over 29.5 (30+) | GSW @ MIL | draftkings | 24.00 | 20.33 | 12.15 | 8.2% | 3.9% | 4.9% | +18.0% | +97.5% | 0.2% |
| Kyle Kuzma PR over 29.5 (30+) | GSW @ MIL | draftkings | 8.70 | 7.41 | 4.47 | 22.4% | 10.7% | 13.5% | +17.3% | +94.6% | 0.6% |
| Kyle Kuzma PR over 34.5 (35+) | GSW @ MIL | draftkings | 18.40 | 15.70 | 9.49 | 10.5% | 5.1% | 6.4% | +17.2% | +93.9% | 0.2% |
| Kyle Kuzma PA over 34.5 (35+) | GSW @ MIL | draftkings | 27.00 | 23.15 | 14.11 | 7.1% | 3.5% | 4.3% | +16.6% | +91.3% | 0.2% |
| Stephen Curry PRA over 49.5 (50+) | GSW @ MIL | draftkings | 10.60 | 9.27 | 5.82 | 17.2% | 8.8% | 10.8% | +14.4% | +82.0% | 0.4% |
| Stephen Curry PR over 49.5 (50+) | GSW @ MIL | draftkings | 20.00 | 17.51 | 11.01 | 9.1% | 4.7% | 5.7% | +14.3% | +81.7% | 0.2% |
| Baylor Scheierman REB over 7.5 (8+) | DET @ BOS | draftkings | 10.30 | 9.30 | 6.19 | 16.2% | 9.1% | 10.8% | +10.7% | +66.4% | 0.3% |
| Stephen Curry PR over 44.5 (45+) | GSW @ MIL | draftkings | 10.70 | 9.72 | 6.52 | 15.3% | 8.7% | 10.3% | +10.1% | +64.1% | 0.3% |
| Darius Garland AST over 11.5 (12+) | IND @ LAC | draftkings | 16.20 | 14.77 | 9.98 | 10.0% | 5.8% | 6.8% | +9.7% | +62.4% | 0.2% |
| Brandin Podziemski PRA over 39.5 (40+) | GSW @ MIL | draftkings | 13.60 | 12.55 | 8.68 | 11.5% | 6.9% | 8.0% | +8.4% | +56.6% | 0.2% |
| Pascal Siakam AST over 7.5 (8+) | IND @ LAC | draftkings | 20.00 | 18.52 | 12.87 | 7.8% | 4.7% | 5.4% | +8.1% | +55.4% | 0.1% |
| Ousmane Dieng AST over 7.5 (8+) | GSW @ MIL | draftkings | 17.60 | 16.31 | 11.38 | 8.8% | 5.3% | 6.1% | +7.9% | +54.7% | 0.1% |
| Jayson Tatum PRA over 64.5 (65+) | DET @ BOS | draftkings | 26.00 | 24.21 | 17.02 | 5.9% | 3.6% | 4.1% | +7.4% | +52.8% | 0.1% |
| Stephen Curry AST over 7.5 (8+) | GSW @ MIL | draftkings | 7.70 | 7.18 | 5.08 | 19.7% | 12.1% | 13.9% | +7.2% | +51.5% | 0.3% |
| Stephen Curry AST over 9.5 (10+) | GSW @ MIL | draftkings | 21.00 | 19.65 | 14.00 | 7.1% | 4.5% | 5.1% | +6.8% | +50.0% | 0.1% |
| Brayden Burries REB over 11.5 (12+) | GSW @ MIL | draftkings | 18.00 | 16.89 | 12.07 | 8.3% | 5.2% | 5.9% | +6.6% | +49.1% | 0.1% |
| Stephen Curry PRA over 44.5 (45+) | GSW @ MIL | draftkings | 5.48 | 5.14 | 3.68 | 27.2% | 17.1% | 19.4% | +6.6% | +49.0% | 0.4% |
| Brayden Burries REB over 9.5 (10+) | GSW @ MIL | draftkings | 7.40 | 6.96 | 5.00 | 20.0% | 12.6% | 14.4% | +6.3% | +47.9% | 0.2% |
| Darius Garland AST over 9.5 (10+) | IND @ LAC | draftkings | 6.29 | 5.93 | 4.29 | 23.3% | 14.9% | 16.9% | +6.0% | +46.5% | 0.3% |
| Brandin Podziemski PRA over 34.5 (35+) | GSW @ MIL | draftkings | 6.16 | 5.83 | 4.24 | 23.6% | 15.2% | 17.2% | +5.7% | +45.3% | 0.3% |
| Brook Lopez BLK over 2.5 (3+) | IND @ LAC | draftkings | 10.00 | 9.46 | 6.88 | 14.5% | 9.3% | 10.6% | +5.7% | +45.3% | 0.2% |
| Jayson Tatum PA over 54.5 (55+) | DET @ BOS | draftkings | 26.00 | 24.75 | 18.18 | 5.5% | 3.6% | 4.0% | +5.2% | +43.0% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

_Nothing clears the edge threshold right now._

## Check news first

The model and the no-vig market disagree by more than 15 points on these. That's usually late team news the model hasn't seen yet, so confirm before betting.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kyle Kuzma PR over 24.5 (25+) | GSW @ MIL | draftkings | 3.84 | 3.51 | 2.38 | 42.0% | 24.3% | 28.5% | +9.5% | +61.4% | 0.8% |
| Kyle Kuzma PTS over 14.5 (15+) | GSW @ MIL | pointsbetau | 2.05 | 1.93 | 1.52 | 65.7% | 47.6% | 51.9% | +6.4% | +34.6% | 1.5% |
| AJ Green 3PM under 2.5 | GSW @ MIL | draftkings | 2.17 | 2.05 | 1.49 | 67.3% | 43.1% | 48.8% | +5.9% | +46.0% | 1.2% |
| Isaiah Joe PTS under 14.5 | DET @ BOS | sportsbet | 1.96 | 1.86 | 1.53 | 65.4% | 50.2% | 53.8% | +5.5% | +28.3% | 1.4% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| DET @ BOS | Mon 21 Dec 12:00 | 107.5–111.9 | DET 38% | 2.64 / 1.61 | BOS -4.5 | 219.5 | BOS -8.5 covers 39%; o213.5 62% |
| GSW @ MIL | Mon 21 Dec 12:00 | 119.4–111.2 | GSW 72% | 1.39 / 3.57 | MIL +8.5 | 230.5 | MIL +8.5 covers 51%; o234.5 41% |
| IND @ LAC | Mon 21 Dec 14:00 | 111.7–110.8 | IND 52% | 1.90 / 2.11 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o224.5 45% |

### DET @ BOS
Out: Devin Carter (BOS), Neemias Queta (BOS), Cade Cunningham (DET), Jalen Duren (DET), Taurean Prince (DET)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Baylor Scheierman PTS over 6.5 (7+) | DET @ BOS | draftkings | 2.01 | 1.90 | 1.62 | 61.9% | 49.8% | 52.6% | +5.8% | +24.3% | 1.4% |
| Daniss Jenkins PTS under 14.5 | DET @ BOS | betright | 2.00 | 1.95 | 1.68 | 59.6% | 48.6% | 51.2% | +2.4% | +19.2% | 0.6% |
| Daniss Jenkins PTS under 15.5 | DET @ BOS | tab | 1.87 | 1.84 | 1.53 | 65.2% | 51.0% | 54.4% | +1.6% | +21.9% | 0.5% |
| Duncan Robinson PTS under 13.5 | DET @ BOS | betright | 1.88 | 1.86 | 1.58 | 63.3% | 50.9% | 53.8% | +1.1% | +18.8% | 0.3% |
| Ausar Thompson PRA under 24.5 | DET @ BOS | draftkings | 1.93 | 1.92 | 1.59 | 63.1% | 48.5% | 52.0% | +0.1% | +21.4% | 0.0% |
| Mitchell Robinson REB under 7.5 | DET @ BOS | draftkings | 2.06 | 2.06 | 1.70 | 58.9% | 45.4% | 48.6% | +0.0% | +21.3% | 0.0% |

<details><summary>DET players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Daniss Jenkins | 99% | 30.3<br><sub>28,33,35,31,36</sub> | 13.8<br><sub>20,23,21,14,15</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 3.2<br><sub>1,2,2,5,1</sub> | 3.5<br><sub>o 44% · u 56%</sub> | 4.0<br><sub>6,4,3,5,5</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 1.9<br><sub>4,5,5,2,3</sub> | 2.5<br><sub>o 36% · u 64%</sub> | 0.9 | 0.2 | 1.9 | 20.9 |
| Ausar Thompson | 99% | 28.5<br><sub>29,30,32,28,31</sub> | 10.8<br><sub>12,9,12,12,18</sub> | 10.5 · 10.5<br><sub>o 50% · u 50%</sub> | 7.5<br><sub>11,8,9,11,13</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 4.4<br><sub>7,2,6,5,4</sub> | 5.5<br><sub>o 43% · u 57%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 1.4 | 0.9 | 1.9 | 22.6 |
| Duncan Robinson | 99% | 27.3<br><sub>30,32,32,30,29</sub> | 12.3<br><sub>15,18,10,17,11</sub> | 12.5 · 13.5<br><sub>o 46% · u 54%</sub> | 2.3<br><sub>2,3,3,3,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.9<br><sub>2,2,2,4,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 2.1<br><sub>3,3,1,3,3</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 0.7 | 0.2 | 1.0 | 16.4 |
| Isaiah Joe | 98% | 26.8<br><sub>31,32,35,-,31</sub> | 12.9<br><sub>12,5,15,-,13</sub> | 14.5 · 14.5<br><sub>o 46% · u 54%</sub> | 2.6<br><sub>5,3,4,-,0</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 2.3<br><sub>8,4,7,-,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 2.3<br><sub>2,1,3,-,3</sub> | 3.5<br><sub>o 37% · u 63%</sub> | 1.0 | 0.2 | 1.0 | 17.8 |
| Kevin Huerter | 99% | 25.3<br><sub>31,25,19,22,34</sub> | 10.2<br><sub>9,10,8,10,17</sub> | 8.5 · 9.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>7,1,1,3,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>3,2,3,3,6</sub> | 3.5<br><sub>o 38% · u 62%</sub> | 1.3<br><sub>1,2,0,1,3</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 0.8 | 0.4 | 1.3 | 15.7 |
| John Collins | 99% | 24.5<br><sub>24,33,18,30,30</sub> | 12.0<br><sub>18,19,8,15,13</sub> | 11.5 · 11.5<br><sub>o 48% · u 52%</sub> | 5.1<br><sub>4,9,1,5,13</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.9<br><sub>1,2,2,2,3</sub> |  | 1.3<br><sub>4,2,0,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.6 | 1.5 | 18.1 |
| Paul Reed | 88% | 17.7<br><sub>-,-,-,-,-</sub> | 8.5<br><sub>-,-,-,-,-</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>-,-,-,-,-</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.8 | 0.7 | 1.1 | 14.7 |
| Ronald Holland II | 99% | 16.3<br><sub>19,19,16,21,16</sub> | 7.0<br><sub>8,5,9,11,11</sub> | 5.5 · –<br><sub>o 52% · u 48%</sub> | 3.2<br><sub>1,5,3,3,2</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 1.2<br><sub>2,2,0,2,3</sub> |  | 0.5<br><sub>0,0,0,1,1</sub> |  | 0.7 | 0.3 | 0.9 | 11.4 |
| Tolu Smith | 86% | 13.6<br><sub>24,21,25,16,18</sub> | 4.8<br><sub>11,6,4,0,9</sub> |  | 4.4<br><sub>10,8,9,6,5</sub> |  | 0.7<br><sub>0,4,3,1,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.5 | 0.7 | 9.9 |
| Ebuka Okorie | 80% | 11.4<br><sub>20,15,15,19,12</sub> | 5.3<br><sub>5,13,10,4,8</sub> |  | 1.0<br><sub>1,1,0,0,1</sub> |  | 1.0<br><sub>2,1,0,2,2</sub> |  | 0.3<br><sub>0,0,0,0,1</sub> |  | 0.5 | 0.1 | 0.7 | 7.3 |
| Javonte Green | 99% | 9.2<br><sub>-,-,-,-,-</sub> | 3.5<br><sub>-,-,-,-,-</sub> | 5.5 · 4.5 | 1.5<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.4 | 0.1 | 0.3 | 5.2 |
| Chaz Lanier | 72% | 7.7<br><sub>4,-,10,23,3</sub> | 2.6<br><sub>0,-,5,14,3</sub> |  | 0.6<br><sub>1,-,0,1,0</sub> |  | 0.4<br><sub>0,-,0,3,0</sub> |  | 0.3<br><sub>0,-,1,4,1</sub> |  | 0.2 | 0.0 | 0.1 | 3.6 |
| Elijah Harkless | 52% | 7.0<br><sub>-,-,-,2,-</sub> | 2.5<br><sub>-,-,-,0,-</sub> |  | 0.9<br><sub>-,-,-,0,-</sub> |  | 1.5<br><sub>-,-,-,0,-</sub> |  | 0.1<br><sub>-,-,-,0,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.9 |

</details>

<details><summary>BOS players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jayson Tatum | 99% | 37.1<br><sub>41,38,-,40,30</sub> | 27.5<br><sub>14,36,-,36,35</sub> | 27.5 · 26.5<br><sub>o 50% · u 50%</sub> | 8.9<br><sub>18,6,-,7,6</sub> | 7.5<br><sub>o 57% · u 43%</sub> | 6.7<br><sub>7,11,-,6,11</sub> | 6.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>0,5,-,4,7</sub> | 2.5<br><sub>o 55% · u 45%</sub> | 1.2 | 0.6 | 3.4 | 43.1 |
| Derrick White | 97% | 32.7<br><sub>36,36,31,-,27</sub> | 15.1<br><sub>19,22,23,-,11</sub> | 13.5 · 13.5<br><sub>o 49% · u 51%</sub> | 3.7<br><sub>4,0,4,-,6</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 4.6<br><sub>2,4,9,-,5</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.2<br><sub>4,3,3,-,3</sub> | 1.5<br><sub>o 61% · u 39%</sub> | 1.1 | 0.8 | 1.5 | 23.5 |
| Paul George | 76% | 31.3<br><sub>37,-,25,-,22</sub> | 17.9<br><sub>22,-,10,-,23</sub> | 17.5 · 17.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>6,-,3,-,1</sub> | 4.5<br><sub>o 56% · u 44%</sub> | 3.2<br><sub>5,-,6,-,1</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 2.5<br><sub>4,-,2,-,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.6 | 0.4 | 2.3 | 26.0 |
| Payton Pritchard | 84% | 30.5<br><sub>27,-,-,-,31</sub> | 14.7<br><sub>7,-,-,-,16</sub> | 13.5 · 13.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.2<br><sub>2,-,-,-,6</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,-,-,-,2</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 0.7 | 0.1 | 1.4 | 22.0 |
| Sam Hauser | 99% | 24.3<br><sub>13,30,22,34,24</sub> | 8.6<br><sub>2,16,14,13,14</sub> | 5.5 · 5.5<br><sub>o 58% · u 42%</sub> | 3.5<br><sub>3,3,1,4,3</sub> |  | 1.2<br><sub>0,3,4,1,1</sub> |  | 1.6<br><sub>0,4,4,3,3</sub> |  | 0.6 | 0.2 | 0.4 | 13.2 |
| Baylor Scheierman | 76% | 23.5<br><sub>28,30,26,30,-</sub> | 8.4<br><sub>14,12,25,14,-</sub> | 6.5 · 6.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>10,5,14,7,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.8<br><sub>2,3,5,2,-</sub> |  | 1.3<br><sub>4,4,5,2,-</sub> | 1.5<br><sub>o 41% · u 59%</sub> | 0.9 | 0.1 | 1.1 | 15.1 |
| Mitchell Robinson | 99% | 20.9<br><sub>26,28,-,20,18</sub> | 5.6<br><sub>6,7,-,9,4</sub> | 6.5 · 7.5<br><sub>o 47% · u 53%</sub> | 7.0<br><sub>6,7,-,5,7</sub> | 7.5<br><sub>o 51% · u 49%</sub> | 0.7<br><sub>0,0,-,2,0</sub> |  | 0.0<br><sub>0,0,-,0,0</sub> |  | 0.8 | 1.2 | 0.8 | 13.3 |
| Hugo Gonzalez | 91% | 19.0<br><sub>-,17,28,11,29</sub> | 5.5<br><sub>-,3,6,0,15</sub> |  | 3.6<br><sub>-,6,8,2,3</sub> |  | 0.9<br><sub>-,0,2,0,2</sub> |  | 0.6<br><sub>-,0,0,0,2</sub> |  | 0.7 | 0.4 | 0.8 | 9.9 |
| Luka Garza | 67% | 16.1<br><sub>-,17,21,-,18</sub> | 7.0<br><sub>-,2,20,-,10</sub> | 7.5 · 7.5<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>-,3,1,-,5</sub> |  | 1.3<br><sub>-,1,3,-,5</sub> |  | 0.7<br><sub>-,0,3,-,2</sub> |  | 0.4 | 0.5 | 0.7 | 11.5 |
| Jordan Walsh | 91% | 15.4<br><sub>9,13,18,25,17</sub> | 5.1<br><sub>3,5,11,12,8</sub> | – · 4.5<br><sub>o 50% · u 50%</sub> | 2.7<br><sub>0,3,5,4,1</sub> |  | 0.6<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>1,1,3,2,2</sub> |  | 0.6 | 0.3 | 0.4 | 8.4 |
| Mike Conley | 58% | 13.1<br><sub>-,15,10,28,-</sub> | 4.1<br><sub>-,6,0,12,-</sub> |  | 1.4<br><sub>-,1,1,4,-</sub> |  | 2.2<br><sub>-,5,5,8,-</sub> |  | 0.5<br><sub>-,2,0,0,-</sub> |  | 0.7 | 0.2 | 0.6 | 7.8 |
| Ron Harper Jr. | 76% | 11.0<br><sub>-,13,20,17,12</sub> | 3.7<br><sub>-,6,6,5,6</sub> |  | 1.3<br><sub>-,1,2,1,1</sub> |  | 0.6<br><sub>-,0,1,2,0</sub> |  | 0.5<br><sub>-,2,2,1,2</sub> |  | 0.4 | 0.2 | 0.3 | 5.5 |
| Chris Cenac Jr. | 26% | 7.7<br><sub>-,-,-,-,-</sub> | 2.6<br><sub>-,-,-,-,-</sub> |  | 2.2<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 5.1 |
| Amari Williams | 38% | 5.5<br><sub>-,3,-,-,-</sub> | 1.4<br><sub>-,0,-,-,-</sub> |  | 1.5<br><sub>-,0,-,-,-</sub> |  | 0.3<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.1 | 0.3 | 0.4 | 3.2 |

</details>


### GSW @ MIL
Out: Nate Ament (MIL), Tyler Herro (MIL), Jaime Jaquez Jr. (MIL), Kam Jones (MIL), Caris LeVert (MIL), Myles Turner (MIL), Jimmy Butler III (GSW), Draymond Green (GSW), De'Anthony Melton (GSW), Moses Moody (GSW), Kristaps Porzingis (GSW)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| AJ Green PTS over 7.5 (8+) | GSW @ MIL | pointsbetau | 1.87 | 1.68 | 1.59 | 62.8% | 58.7% | 59.7% | +11.6% | +17.4% | 2.0% |
| Brandin Podziemski PTS over 17.5 (18+) | GSW @ MIL | draftkings | 2.31 | 2.20 | 2.05 | 48.8% | 44.3% | 45.4% | +4.8% | +12.7% | 0.9% |
| Charles Bassey PTS under 10.5 | GSW @ MIL | betright | 1.90 | 1.83 | 1.63 | 61.4% | 52.4% | 54.6% | +3.7% | +16.7% | 1.0% |
| Gui Santos PTS over 9.5 (10+) | GSW @ MIL | neds | 1.90 | 1.88 | 1.76 | 56.9% | 52.0% | 53.2% | +1.1% | +8.2% | 0.3% |
| Stephen Curry PTS over 25.5 (26+) | GSW @ MIL | tab | 1.95 | 1.94 | 1.80 | 55.5% | 50.5% | 51.7% | +0.9% | +8.4% | 0.2% |
| Yaxel Lendeborg PTS under 18.5 | GSW @ MIL | pointsbetau | 2.00 | 1.99 | 1.80 | 55.5% | 48.6% | 50.2% | +0.4% | +11.1% | 0.1% |
| Brayden Burries RA over 10.5 (11+) | GSW @ MIL | draftkings | 1.97 | 1.97 | 1.63 | 61.2% | 47.6% | 50.8% | +0.1% | +20.6% | 0.0% |

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 36.1<br><sub>33,37,30,31,37</sub> | 18.2<br><sub>23,24,4,26,14</sub> | 15.5 · 16.5<br><sub>o 51% · u 49%</sub> | 5.7<br><sub>7,6,6,4,6</sub> | 5.5<br><sub>o 45% · u 55%</sub> | 4.8<br><sub>7,6,5,4,4</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 2.7<br><sub>3,4,1,2,2</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.3 | 0.3 | 1.9 | 28.7 |
| Yaxel Lendeborg | 99% | 33.7<br><sub>33,36,33,29,29</sub> | 18.4<br><sub>25,27,12,15,6</sub> | 18.5 · 18.5<br><sub>o 49% · u 51%</sub> | 7.6<br><sub>9,7,8,5,2</sub> | 7.5<br><sub>o 46% · u 54%</sub> | 5.2<br><sub>8,9,3,4,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.7<br><sub>0,3,2,1,0</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.7 | 3.0 | 31.1 |
| Stephen Curry | 84% | 31.9<br><sub>27,30,33,-,34</sub> | 28.5<br><sub>23,24,40,-,19</sub> | 25.5 · 26.5<br><sub>o 52% · u 48%</sub> | 4.0<br><sub>1,4,4,-,7</sub> | 3.5<br><sub>o 51% · u 49%</sub> | 5.4<br><sub>6,2,3,-,7</sub> | 4.5<br><sub>o 51% · u 49%</sub> | 4.8<br><sub>6,3,8,-,2</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 1.0 | 0.4 | 2.6 | 37.9 |
| Gui Santos | 98% | 25.5<br><sub>24,25,22,25,27</sub> | 11.2<br><sub>16,6,6,16,12</sub> | 9.5 · –<br><sub>o 53% · u 47%</sub> | 4.6<br><sub>1,1,2,2,4</sub> | 4.5<br><sub>o 46% · u 54%</sub> | 3.1<br><sub>6,4,3,2,2</sub> | 2.5<br><sub>o 53% · u 47%</sub> | 1.2<br><sub>4,0,0,2,0</sub> | 1.5<br><sub>o 34% · u 66%</sub> | 0.9 | 0.4 | 1.4 | 18.9 |
| Charles Bassey | 99% | 21.2<br><sub>21,24,15,19,24</sub> | 9.8<br><sub>14,12,5,4,8</sub> | 9.5 · 10.5<br><sub>o 45% · u 55%</sub> | 7.7<br><sub>9,7,2,6,4</sub> | 7.5<br><sub>o 50% · u 50%</sub> | 1.4<br><sub>0,3,1,2,4</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.0 | 1.3 | 18.9 |
| Gary Payton II | 98% | 19.5<br><sub>14,10,14,17,24</sub> | 7.4<br><sub>0,0,4,4,18</sub> |  | 3.4<br><sub>3,4,1,4,3</sub> |  | 1.8<br><sub>1,2,3,1,3</sub> |  | 0.6<br><sub>0,0,0,0,2</sub> |  | 1.0 | 0.3 | 0.8 | 12.5 |
| Georges Niang | 99% | 18.5<br><sub>24,18,16,14,14</sub> | 7.1<br><sub>9,6,7,2,2</sub> |  | 2.7<br><sub>3,2,1,3,1</sub> |  | 1.4<br><sub>4,0,2,0,3</sub> |  | 1.1<br><sub>1,2,1,0,0</sub> |  | 0.4 | 0.2 | 0.8 | 11.2 |
| Brandon Williams | 98% | 18.4<br><sub>18,13,15,17,18</sub> | 11.4<br><sub>12,2,22,11,12</sub> | 10.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,0,1,3,0</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 2.9<br><sub>2,0,0,1,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 0.7<br><sub>1,0,3,1,0</sub> | 0.5<br><sub>o 53% · u 47%</sub> | 0.7 | 0.3 | 1.4 | 16.5 |
| Will Richard | 72% | 18.4<br><sub>18,-,-,21,13</sub> | 5.2<br><sub>2,-,-,6,12</sub> |  | 2.4<br><sub>4,-,-,3,1</sub> |  | 1.3<br><sub>0,-,-,0,1</sub> |  | 0.7<br><sub>0,-,-,0,4</sub> |  | 0.9 | 0.2 | 0.6 | 8.9 |
| Al Horford | 99% | 17.6<br><sub>22,21,5,15,22</sub> | 5.4<br><sub>12,5,0,5,9</sub> |  | 4.0<br><sub>4,4,0,0,6</sub> |  | 2.1<br><sub>4,2,0,1,4</sub> |  | 0.8<br><sub>4,1,0,1,3</sub> |  | 0.4 | 0.7 | 0.5 | 11.5 |
| LJ Cryer | 52% | 12.2<br><sub>3,-,-,15,-</sub> | 5.8<br><sub>6,-,-,10,-</sub> |  | 1.1<br><sub>0,-,-,4,-</sub> |  | 1.3<br><sub>0,-,-,0,-</sub> |  | 0.9<br><sub>2,-,-,2,-</sub> |  | 0.4 | 0.0 | 0.5 | 8.2 |
| Graham Ike | 67% | 9.3<br><sub>-,2,-,6,-</sub> | 3.7<br><sub>-,0,-,1,-</sub> |  | 2.1<br><sub>-,0,-,1,-</sub> |  | 1.1<br><sub>-,0,-,2,-</sub> |  | 0.2<br><sub>-,0,-,0,-</sub> |  | 0.3 | 0.4 | 0.5 | 6.9 |
| Malevy Leons | 48% | 8.0<br><sub>3,-,-,7,-</sub> | 2.3<br><sub>0,-,-,6,-</sub> |  | 1.6<br><sub>2,-,-,0,-</sub> |  | 0.6<br><sub>2,-,-,1,-</sub> |  | 0.1<br><sub>0,-,-,1,-</sub> |  | 0.4 | 0.3 | 0.3 | 4.5 |

</details>

<details><summary>MIL players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brayden Burries | 99% | 33.2<br><sub>26,25,25,27,38</sub> | 17.1<br><sub>13,14,21,18,16</sub> | 16.5 · 15.5<br><sub>o 52% · u 48%</sub> | 7.1<br><sub>8,1,6,3,8</sub> | 5.5<br><sub>o 58% · u 42%</sub> | 4.9<br><sub>2,4,4,6,4</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.6<br><sub>1,2,3,1,1</sub> | 1.5<br><sub>o 46% · u 53%</sub> | 1.4 | 0.2 | 2.2 | 29.0 |
| Ryan Rollins | 99% | 32.5<br><sub>17,20,32,23,33</sub> | 17.5<br><sub>4,5,24,16,19</sub> | 16.5 · 16.5<br><sub>o 50% · u 50%</sub> | 4.7<br><sub>1,2,3,3,5</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 6.0<br><sub>2,2,4,4,7</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.5<br><sub>0,1,1,1,3</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.5 | 0.4 | 3.2 | 28.2 |
| Kyle Kuzma | 99% | 32.5<br><sub>26,-,-,-,34</sub> | 18.3<br><sub>10,-,-,-,17</sub> | 14.5 · 14.5<br><sub>o 52% · u 48%</sub> | 5.5<br><sub>2,-,-,-,5</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 3.5<br><sub>2,-,-,-,5</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 2.3<br><sub>1,-,-,-,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.8 | 0.5 | 2.4 | 27.2 |
| Kel'el Ware | 99% | 32.2<br><sub>28,27,32,28,36</sub> | 15.7<br><sub>9,13,12,7,27</sub> | 16.5 · 16.5<br><sub>o 51% · u 49%</sub> | 10.5<br><sub>10,9,8,9,8</sub> | 9.5<br><sub>o 55% · u 45%</sub> | 2.1<br><sub>1,0,3,3,1</sub> | 1.5<br><sub>o 55% · u 45%</sub> | 1.3<br><sub>3,1,2,0,1</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 1.1 | 1.2 | 2.0 | 28.3 |
| Pete Nance | 98% | 26.2<br><sub>22,29,26,30,16</sub> | 7.9<br><sub>10,12,3,7,2</sub> |  | 4.1<br><sub>3,3,1,5,2</sub> |  | 2.0<br><sub>1,3,2,0,1</sub> |  | 1.2<br><sub>2,4,1,2,0</sub> |  | 0.6 | 0.4 | 1.0 | 13.9 |
| AJ Green | 96% | 24.6<br><sub>15,15,22,16,21</sub> | 9.7<br><sub>5,6,10,8,6</sub> | 9.5 · –<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>1,1,2,5,1</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.9<br><sub>1,2,1,1,3</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 2.0<br><sub>1,2,2,2,2</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 0.4 | 0.1 | 1.0 | 14.0 |
| Ousmane Dieng | 91% | 24.2<br><sub>11,17,16,27,18</sub> | 9.5<br><sub>4,2,4,12,2</sub> | 7.5 · 8.5<br><sub>o 52% · u 48%</sub> | 3.8<br><sub>1,1,2,5,1</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>1,5,4,4,2</sub> | 3.5<br><sub>o 47% · u 53%</sub> | 1.2<br><sub>1,0,0,2,0</sub> | 1.5<br><sub>o 36% · u 64%</sub> | 0.7 | 0.4 | 1.6 | 17.4 |
| Gary Trent Jr. | 52% | 23.5<br><sub>-,-,-,12,25</sub> | 10.4<br><sub>-,-,-,12,16</sub> |  | 1.6<br><sub>-,-,-,0,1</sub> |  | 1.3<br><sub>-,-,-,2,2</sub> |  | 1.9<br><sub>-,-,-,3,3</sub> |  | 0.9 | 0.1 | 0.9 | 13.2 |
| Kasparas Jakucionis | 80% | 21.0<br><sub>-,-,-,-,19</sub> | 9.3<br><sub>-,-,-,-,8</sub> |  | 3.0<br><sub>-,-,-,-,3</sub> |  | 3.6<br><sub>-,-,-,-,1</sub> |  | 1.1<br><sub>-,-,-,-,0</sub> |  | 0.7 | 0.2 | 1.6 | 15.8 |
| Jericho Sims | 52% | 16.7<br><sub>-,12,3,21,-</sub> | 3.6<br><sub>-,2,0,4,-</sub> |  | 4.5<br><sub>-,6,0,7,-</sub> |  | 1.4<br><sub>-,1,0,3,-</sub> |  | 0.0<br><sub>-,0,0,0,-</sub> |  | 0.4 | 0.2 | 0.9 | 9.4 |
| Cormac Ryan | 58% | 15.4<br><sub>-,5,-,7,-</sub> | 7.0<br><sub>-,6,-,7,-</sub> |  | 1.8<br><sub>-,2,-,0,-</sub> |  | 1.2<br><sub>-,1,-,0,-</sub> |  | 1.0<br><sub>-,2,-,2,-</sub> |  | 0.6 | 0.2 | 1.1 | 10.1 |

</details>


### IND @ LAC
Out: Bradley Beal (LAC), Aaron Gordon (LAC), Yanic Konan Niederhauser (LAC), Tyrese Haliburton (IND), Quenton Jackson (IND), Ben Sheppard (IND)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Kobe Sanders 3PM under 1.5 | IND @ LAC | draftkings | 2.09 | 2.08 | 1.68 | 59.4% | 44.7% | 48.2% | +0.7% | +24.1% | 0.2% |
| Keaton Wagler PRA over 18.5 (19+) | IND @ LAC | draftkings | 1.87 | 1.87 | 1.55 | 64.4% | 50.2% | 53.5% | +0.1% | +20.4% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 111.7–110.8 | IND 52% | 1.90 / 2.11 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o224.5 45% |
| Expected (weighted by chance each plays) | 112.3–110.9 | IND 53% | 1.87 / 2.15 | LAC +1.5 | 222.5 | LAC +4.5 covers 59%; o224.5 46% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Johnny Furphy (IND) | Questionable | 55% | 9.8 | 2.5 | 2.4 | 0.9 | 0.2 | 0.4 | 0.1 | 0.5 | 5.8 | small |
| Braden Smith (IND) | Questionable | 55% | 12.1 | 3.3 | 1.4 | 2.4 | 0.3 | 0.6 | 0.1 | 0.9 | 7.1 | small |

<details><summary>IND players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Andrew Nembhard | 98% | 34.6<br><sub>27,28,38,29,37</sub> | 14.2<br><sub>5,4,11,8,10</sub> | 13.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>2,3,3,2,5</sub> | 2.5<br><sub>o 59% · u 41%</sub> | 8.5<br><sub>6,4,10,6,9</sub> | 7.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>1,0,3,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.2 | 0.1 | 2.8 | 25.7 |
| Pascal Siakam | 98% | 33.0<br><sub>25,28,30,23,36</sub> | 22.5<br><sub>22,20,19,14,18</sub> | 22.5 · –<br><sub>o 48% · u 52%</sub> | 5.8<br><sub>1,6,5,2,1</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>4,3,3,2,3</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 1.8<br><sub>3,4,2,1,1</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.0 | 0.4 | 2.0 | 32.6 |
| Aaron Nesmith | 96% | 32.4<br><sub>30,33,34,23,33</sub> | 14.7<br><sub>17,10,32,13,22</sub> | 13.5 · –<br><sub>o 51% · u 49%</sub> | 4.2<br><sub>2,6,6,1,2</sub> | 4.5<br><sub>o 42% · u 58%</sub> | 2.6<br><sub>4,4,3,2,1</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 2.1<br><sub>2,2,6,3,3</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.9 | 0.4 | 1.8 | 21.5 |
| Kelly Oubre Jr. | 98% | 29.5<br><sub>32,33,31,30,24</sub> | 13.5<br><sub>16,14,8,33,9</sub> | 13.5 · –<br><sub>o 46% · u 54%</sub> | 4.4<br><sub>5,7,4,2,3</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.4<br><sub>1,0,2,1,0</sub> |  | 1.6<br><sub>4,2,2,8,0</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.1 | 0.5 | 1.3 | 19.4 |
| Ivica Zubac | 98% | 29.2<br><sub>24,32,36,24,28</sub> | 13.7<br><sub>16,14,28,7,16</sub> | 14.5 · –<br><sub>o 45% · u 55%</sub> | 11.7<br><sub>12,13,16,8,10</sub> | 11.5<br><sub>o 49% · u 51%</sub> | 2.4<br><sub>4,1,3,2,2</sub> | 2.5<br><sub>o 44% · u 56%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.3 | 0.6 | 1.8 | 27.8 |
| Obi Toppin | 98% | 21.1<br><sub>24,20,18,24,21</sub> | 10.8<br><sub>13,9,9,15,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 4.2<br><sub>6,5,4,4,1</sub> | 3.5<br><sub>o 55% · u 45%</sub> | 2.0<br><sub>1,0,3,2,2</sub> |  | 1.4<br><sub>2,1,1,3,3</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.6 | 0.2 | 1.1 | 17.0 |
| Jalen Slawson | 98% | 19.0<br><sub>4,9,14,21,27</sub> | 5.8<br><sub>3,3,5,5,8</sub> |  | 4.5<br><sub>1,0,2,7,9</sub> |  | 2.4<br><sub>0,2,0,4,4</sub> |  | 0.5<br><sub>0,1,1,1,1</sub> |  | 1.0 | 0.8 | 0.8 | 12.6 |
| T.J. McConnell | 91% | 17.4<br><sub>17,15,18,16,16</sub> | 8.5<br><sub>5,4,8,8,6</sub> | 7.5 · –<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>1,1,3,3,1</sub> |  | 5.0<br><sub>6,4,2,7,3</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.2<br><sub>1,0,0,0,0</sub> |  | 1.2 | 0.2 | 1.4 | 15.9 |
| Jay Huff | 88% | 12.8<br><sub>3,16,2,10,10</sub> | 5.5<br><sub>0,13,0,5,0</sub> |  | 2.5<br><sub>2,5,0,3,1</sub> |  | 0.9<br><sub>1,1,0,0,1</sub> |  | 0.6<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.7 | 0.6 | 8.9 |
| Jarace Walker | 64% | 12.1<br><sub>8,-,-,10,1</sub> | 4.8<br><sub>1,-,-,6,0</sub> |  | 2.9<br><sub>3,-,-,2,0</sub> |  | 1.4<br><sub>0,-,-,2,0</sub> |  | 0.5<br><sub>0,-,-,0,0</sub> |  | 0.4 | 0.2 | 0.7 | 9.1 |
| Kobe Brown | 72% | 11.4<br><sub>-,-,-,-,1</sub> | 3.8<br><sub>-,-,-,-,2</sub> |  | 2.1<br><sub>-,-,-,-,1</sub> |  | 1.0<br><sub>-,-,-,-,0</sub> |  | 0.3<br><sub>-,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.6 | 6.9 |
| Larry Nance Jr. | 67% | 10.2<br><sub>19,-,10,10,-</sub> | 3.3<br><sub>7,-,0,2,-</sub> |  | 2.2<br><sub>4,-,0,1,-</sub> |  | 0.8<br><sub>1,-,2,1,-</sub> |  | 0.3<br><sub>1,-,0,0,-</sub> |  | 0.5 | 0.2 | 0.5 | 6.3 |
| Blake Wesley | 52% | 7.7<br><sub>-,-,-,-,-</sub> | 2.7<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.5 | 0.1 | 0.6 | 4.7 |

</details>

<details><summary>LAC players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Darius Garland | 99% | 34.1<br><sub>32,34,38,23,27</sub> | 22.1<br><sub>16,22,28,10,16</sub> | 18.5 · –<br><sub>o 54% · u 46%</sub> | 2.8<br><sub>2,1,4,1,2</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 7.3<br><sub>7,7,7,6,7</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,3,1,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.0 | 0.3 | 3.6 | 32.2 |
| Brandon Ingram | 92% | 32.5<br><sub>37,35,41,26,9</sub> | 20.4<br><sub>35,18,22,12,5</sub> | 19.5 · –<br><sub>o 48% · u 52%</sub> | 5.7<br><sub>4,4,6,4,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 4.2<br><sub>4,8,6,1,3</sub> | 4.5<br><sub>o 41% · u 59%</sub> | 1.6<br><sub>2,2,1,1,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 0.8 | 0.8 | 2.7 | 30.3 |
| Max Strus | 99% | 29.4<br><sub>24,21,24,20,26</sub> | 9.5<br><sub>10,5,3,3,8</sub> | 8.5 · –<br><sub>o 53% · u 47%</sub> | 5.1<br><sub>4,4,9,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 2.9<br><sub>5,1,1,0,2</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 1.8<br><sub>1,1,1,1,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 0.8 | 0.2 | 1.2 | 17.5 |
| Keaton Wagler | 99% | 28.2<br><sub>17,16,17,26,24</sub> | 14.7<br><sub>9,10,7,14,20</sub> | 12.5 · –<br><sub>o 51% · u 49%</sub> | 4.3<br><sub>1,8,2,3,4</sub> | 3.5<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,1,3,2,1</sub> | 2.5<br><sub>o 51% · u 49%</sub> | 1.7<br><sub>0,1,1,1,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.8 | 0.2 | 2.0 | 22.1 |
| Brook Lopez | 99% | 27.8<br><sub>26,23,27,22,18</sub> | 12.3<br><sub>1,7,0,7,9</sub> | 10.5 · –<br><sub>o 50% · u 50%</sub> | 5.6<br><sub>7,2,2,3,2</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.9<br><sub>1,1,2,0,2</sub> |  | 1.7<br><sub>0,0,0,1,3</sub> | 1.5<br><sub>o 46% · u 54%</sub> | 0.7 | 1.3 | 1.1 | 19.8 |
| Kobe Sanders | 91% | 25.8<br><sub>7,14,14,24,26</sub> | 9.0<br><sub>2,6,6,9,6</sub> | 9.5 · –<br><sub>o 47% · u 53%</sub> | 3.1<br><sub>1,1,3,3,2</sub> | 3.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>0,0,1,2,0</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 1.4<br><sub>0,2,2,3,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 0.9 | 0.2 | 1.1 | 14.2 |
| Baba Miller | 67% | 23.7<br><sub>-,14,-,16,31</sub> | 9.9<br><sub>-,16,-,4,7</sub> |  | 3.9<br><sub>-,2,-,2,5</sub> |  | 2.4<br><sub>-,0,-,1,3</sub> |  | 0.6<br><sub>-,0,-,0,1</sub> |  | 0.8 | 0.7 | 1.2 | 16.2 |
| Isaiah Jackson | 92% | 19.8<br><sub>22,11,25,17,3</sub> | 8.4<br><sub>10,7,6,4,2</sub> |  | 6.0<br><sub>4,3,6,7,0</sub> |  | 1.6<br><sub>1,0,2,3,0</sub> |  | 0.1<br><sub>0,0,0,0,0</sub> |  | 1.0 | 1.1 | 1.0 | 16.1 |
| Gradey Dick | 58% | 19.4<br><sub>-,-,-,9,18</sub> | 8.2<br><sub>-,-,-,9,5</sub> |  | 3.0<br><sub>-,-,-,2,0</sub> |  | 1.0<br><sub>-,-,-,0,0</sub> |  | 0.7<br><sub>-,-,-,1,1</sub> |  | 0.7 | 0.2 | 0.8 | 12.2 |
| Cam Christie | 58% | 15.0<br><sub>-,-,-,-,15</sub> | 5.1<br><sub>-,-,-,-,7</sub> |  | 2.2<br><sub>-,-,-,-,1</sub> |  | 1.2<br><sub>-,-,-,-,2</sub> |  | 0.5<br><sub>-,-,-,-,1</sub> |  | 0.6 | 0.2 | 0.7 | 8.4 |
| Jalen Pickett | 38% | 14.3<br><sub>-,-,-,-,12</sub> | 5.3<br><sub>-,-,-,-,8</sub> |  | 1.9<br><sub>-,-,-,-,1</sub> |  | 2.2<br><sub>-,-,-,-,3</sub> |  | 0.6<br><sub>-,-,-,-,2</sub> |  | 0.4 | 0.1 | 0.7 | 9.4 |
| Zeke Nnaji | 52% | 13.4<br><sub>4,3,-,-,-</sub> | 4.3<br><sub>3,2,-,-,-</sub> |  | 3.0<br><sub>0,0,-,-,-</sub> |  | 0.7<br><sub>0,0,-,-,-</sub> |  | 0.3<br><sub>0,0,-,-,-</sub> |  | 0.5 | 0.7 | 0.6 | 8.0 |
| Nick Martinelli | 63% | 13.3<br><sub>-,-,-,3,11</sub> | 5.1<br><sub>-,-,-,0,4</sub> |  | 3.8<br><sub>-,-,-,1,5</sub> |  | 1.5<br><sub>-,-,-,0,3</sub> |  | 0.4<br><sub>-,-,-,0,0</sub> |  | 0.4 | 0.3 | 0.7 | 10.4 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-20/`._
