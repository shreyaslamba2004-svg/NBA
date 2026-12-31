# NBA model · Wed 30 Dec 2026 (US date)

Updated **Thu 31 Dec, 12:28 PM** Sydney time. Decimal odds. Stakes are quarter-Kelly as % of bankroll, capped at 2%. **EV and stake use the Blend** of model and no-vig market (the model alone hasn't beaten closing lines in backtests); the model-only view is shown alongside. Lines a point or two off DraftKings': [ladders](output/2026-12-30/ladders.md). Is the model getting better or worse? See [HEALTH.md](HEALTH.md). Past days, projected vs actual: [history](history/README.md).

## Sanity checks

1 flag(s). These numbers are unusual: there may be a good reason (injuries, a new role), but check them before betting on the players or games listed.

| Game | Check | Detail | Likely reason |
|---|---|---|---|
| HOU @ GSW | player minutes | Reed Sheppard projected 30 min; most in his last 10 games is 24 | minutes 30 vs 19 this season; teammates out: Durant, VanVleet (~63 min a game) |

## Best bets (EV ≥ 5%, odds ≤ 4)

DraftKings prices refresh every 5 to 30 minutes (5 within 3 hours of tip). Australian books are priced about 40 minutes before each tip. **A DraftKings bet is an early flag:** Aussie lines usually sit close, so check Sportsbet's line and price. **Min odds** is the break-even price on the Blend: any price at or above it is +EV, and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) works out the stake at the price you actually find.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams PRA over 24.5 (25+) | HOU @ GSW | draftkings | 3.43 | 3.24 | 2.41 | 41.4% | 27.3% | 30.9% | +5.9% | +42.0% | 0.6% |
| Brice Sensabaugh PR over 14.5 (15+) | NYK @ UTA | draftkings | 3.06 | 2.91 | 2.20 | 45.5% | 30.5% | 34.4% | +5.2% | +39.3% | 0.6% |

## Long shots (EV ≥ 5%, odds above 4)

Same rules as best bets, kept apart because the model's tails (big nights, rare outcomes) aren't proven yet. Expect long losing runs even if the edge is real.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandon Williams AST over 7.5 (8+) | HOU @ GSW | draftkings | 24.00 | 19.65 | 11.65 | 8.6% | 3.9% | 5.1% | +22.3% | +106.0% | 0.2% |
| Brandon Williams PRA over 34.5 (35+) | HOU @ GSW | draftkings | 16.60 | 13.62 | 8.13 | 12.3% | 5.6% | 7.3% | +21.8% | +104.2% | 0.4% |
| Brandon Williams PA over 34.5 (35+) | HOU @ GSW | draftkings | 26.00 | 22.32 | 14.15 | 7.1% | 3.6% | 4.5% | +16.6% | +83.7% | 0.2% |
| Devin Booker PTS over 49.5 (50+) | PHI @ PHX | draftkings | 27.00 | 23.26 | 14.82 | 6.8% | 3.5% | 4.3% | +16.2% | +82.2% | 0.2% |
| Devin Booker PA over 54.5 (55+) | PHI @ PHX | draftkings | 22.00 | 19.01 | 12.17 | 8.2% | 4.2% | 5.3% | +15.8% | +80.8% | 0.2% |
| Brandon Williams AST over 5.5 (6+) | HOU @ GSW | draftkings | 7.30 | 6.31 | 4.05 | 24.7% | 12.8% | 15.8% | +15.7% | +80.2% | 0.6% |
| Brandon Williams PRA over 29.5 (30+) | HOU @ GSW | draftkings | 7.50 | 6.51 | 4.20 | 23.8% | 12.5% | 15.4% | +15.2% | +78.5% | 0.6% |
| Devin Booker PTS over 44.5 (45+) | PHI @ PHX | draftkings | 14.60 | 12.69 | 8.22 | 12.2% | 6.4% | 7.9% | +15.0% | +77.7% | 0.3% |
| Devin Booker PA over 49.5 (50+) | PHI @ PHX | draftkings | 12.40 | 10.85 | 7.08 | 14.1% | 7.5% | 9.2% | +14.3% | +75.0% | 0.3% |
| Gui Santos AST over 5.5 (6+) | HOU @ GSW | draftkings | 8.60 | 7.59 | 5.04 | 19.9% | 10.9% | 13.2% | +13.2% | +70.7% | 0.4% |
| Brice Sensabaugh PR over 19.5 (20+) | NYK @ UTA | draftkings | 7.40 | 6.76 | 4.74 | 21.1% | 12.6% | 14.8% | +9.5% | +56.1% | 0.4% |
| Brice Sensabaugh PTS over 19.5 (20+) | NYK @ UTA | draftkings | 17.40 | 15.92 | 11.21 | 8.9% | 5.4% | 6.3% | +9.3% | +55.3% | 0.1% |
| Brice Sensabaugh PTS over 14.5 (15+) | NYK @ UTA | draftkings | 6.24 | 5.72 | 4.04 | 24.8% | 15.0% | 17.5% | +9.1% | +54.6% | 0.4% |
| Brice Sensabaugh PRA over 24.5 (25+) | NYK @ UTA | draftkings | 12.00 | 11.09 | 7.93 | 12.6% | 7.8% | 9.0% | +8.3% | +51.3% | 0.2% |
| Gui Santos AST over 7.5 (8+) | HOU @ GSW | draftkings | 27.00 | 25.25 | 18.55 | 5.4% | 3.5% | 4.0% | +6.8% | +45.6% | 0.1% |
| Brice Sensabaugh PA over 19.5 (20+) | NYK @ UTA | draftkings | 10.50 | 9.83 | 7.22 | 13.9% | 8.9% | 10.2% | +6.8% | +45.4% | 0.2% |
| Brice Sensabaugh PRA over 19.5 (20+) | NYK @ UTA | draftkings | 5.06 | 4.74 | 3.48 | 28.7% | 18.5% | 21.1% | +6.8% | +45.4% | 0.4% |
| Brice Sensabaugh PR over 24.5 (25+) | NYK @ UTA | draftkings | 17.40 | 16.37 | 12.10 | 8.3% | 5.4% | 6.1% | +6.3% | +43.8% | 0.1% |
| Cam Thomas AST over 5.5 (6+) | NYK @ UTA | draftkings | 8.60 | 8.09 | 5.99 | 16.7% | 10.9% | 12.4% | +6.3% | +43.5% | 0.2% |
| Miles Bridges AST over 5.5 (6+) | PHI @ PHX | draftkings | 13.20 | 12.52 | 9.39 | 10.7% | 7.1% | 8.0% | +5.5% | +40.6% | 0.1% |
| Devin Booker PA over 44.5 (45+) | PHI @ PHX | draftkings | 6.06 | 5.75 | 4.33 | 23.1% | 15.4% | 17.4% | +5.3% | +39.8% | 0.3% |
| Brice Sensabaugh PA over 14.5 (15+) | NYK @ UTA | draftkings | 4.08 | 3.88 | 2.92 | 34.2% | 22.9% | 25.8% | +5.3% | +39.6% | 0.4% |
| Amen Thompson PTS over 29.5 (30+) | HOU @ GSW | draftkings | 12.40 | 11.78 | 8.88 | 11.3% | 7.5% | 8.5% | +5.3% | +39.6% | 0.1% |

## Not on Sportsbet: check other books (EV ≥ 5%, odds ≤ 4)

Bets that pass the best-bets rules but that Sportsbet doesn't list as far as we know (e.g. odd-number assist milestones like 7+, alt-line unders, turnovers). Ladbrokes, TAB and others sometimes do. Graded in HEALTH.md.

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brice Sensabaugh PTS over 11.5 (12+) | NYK @ UTA | draftkings | 3.42 | 3.23 | 2.40 | 41.6% | 27.3% | 31.0% | +6.0% | +42.4% | 0.6% |

## Projections

**Plays** = chance he gets on court tonight (how often the coach uses him, and injury status). **Min and stats are his averages in games he plays**, so a bench player can show 40% and 12 min. Confirmed-player tables assume every questionable player sits, so a maybe never dilutes anyone else's numbers. Starters and stars who are questionable get full "if he plays" tables for both teams. Once a status is confirmed the next run drops the alternatives.

Game lines below assume every questionable player sits; each game's section shows what changes if they play. In the player tables, the small numbers under Min, PTS, REB, AST and 3PM are the last 5 games, oldest to newest (- = didn't play). Under each DraftKings line, **o / u** is the Blend chance of over / under that line (what the bets and the [bet tracker](https://claude.ai/artifact/RBrHraqai6JDQ9iUtz2SKt) use); other lines are in the ladders.

| Game | Tip (Syd) | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|--:|
| PHI @ PHX | Thu 31 Dec 13:00 | 107.7–112.8 | PHI 36% | 2.80 / 1.56 | PHX -5.5 | 220.5 | PHX -3.5 covers 55%; o221.5 47% |
| NYK @ UTA | Thu 31 Dec 13:00 | 117.5–110.1 | NYK 70% | 1.43 / 3.31 | UTA +7.5 | 227.5 | UTA +5.5 covers 44%; o224.5 56% |
| HOU @ GSW | Thu 31 Dec 14:00 | 108.3–110.9 | HOU 43% | 2.33 / 1.75 | GSW -2.5 | 219.5 | GSW +4.5 covers 69%; o220.5 47% |

### PHI @ PHX
Out: Dillon Brooks (PHX), Mark Williams (PHX), Joel Embiid (PHI), Ariel Hukporti (PHI), LeBron James (PHI)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| VJ Edgecombe PTS under 15.5 | PHI @ PHX | pointsbetau | 2.05 | 1.99 | 1.86 | 53.9% | 49.2% | 50.4% | +3.3% | +10.4% | 0.8% |
| Khaman Maluach PTS under 8.5 | PHI @ PHX | pointsbetau | 1.87 | 1.83 | 1.56 | 64.0% | 51.3% | 54.6% | +2.0% | +19.7% | 0.6% |
| Kentavious Caldwell-Pope PTS under 5.5 | PHI @ PHX | pointsbetau | 1.90 | 1.90 | 1.66 | 60.2% | 50.0% | 52.6% | +0.1% | +14.4% | 0.0% |

<details><summary>PHI players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyrese Maxey | 98% | 36.3<br><sub>36,31,37,39,23</sub> | 27.4<br><sub>18,17,29,39,18</sub> | 26.5 · 26.5<br><sub>o 51% · u 49%</sub> | 3.8<br><sub>1,6,4,5,2</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 6.2<br><sub>3,2,4,8,9</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 2.7<br><sub>1,0,2,7,3</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.2 | 0.6 | 2.6 | 37.4 |
| VJ Edgecombe | 99% | 35.2<br><sub>37,29,31,37,30</sub> | 15.8<br><sub>9,7,21,16,16</sub> | 15.5 · 15.5<br><sub>o 49% · u 51%</sub> | 5.5<br><sub>7,1,6,5,4</sub> | 5.5<br><sub>o 49% · u 51%</sub> | 5.1<br><sub>5,3,4,4,4</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 1.8<br><sub>0,1,1,4,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 1.9 | 26.3 |
| Jaylen Brown | 99% | 31.9<br><sub>32,31,26,31,-</sub> | 22.9<br><sub>25,20,12,12,-</sub> | 23.5 · 22.5<br><sub>o 47% · u 53%</sub> | 5.8<br><sub>3,5,3,8,-</sub> | 5.5<br><sub>o 53% · u 47%</sub> | 4.1<br><sub>2,6,3,1,-</sub> | 3.5<br><sub>o 56% · u 44%</sub> | 1.7<br><sub>1,2,0,0,-</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 1.1 | 0.4 | 3.0 | 32.8 |
| Dominick Barlow | 93% | 25.3<br><sub>14,13,23,26,29</sub> | 8.8<br><sub>4,4,10,6,22</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 4.9<br><sub>2,1,4,4,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 1.1<br><sub>0,0,0,1,2</sub> |  | 0.3<br><sub>0,0,0,0,2</sub> |  | 0.9 | 0.9 | 1.1 | 14.9 |
| Dean Wade | 93% | 24.3<br><sub>21,23,22,21,15</sub> | 4.4<br><sub>6,6,5,5,6</sub> | 4.5 · –<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>1,5,4,3,2</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 1.5<br><sub>1,2,3,0,0</sub> |  | 0.6<br><sub>2,2,1,1,2</sub> | 1.5<br><sub>o 29% · u 71%</sub> | 0.9 | 0.3 | 0.5 | 9.9 |
| Anfernee Simons | 99% | 22.7<br><sub>14,26,18,20,26</sub> | 10.0<br><sub>5,12,9,17,5</sub> | 9.5 · 8.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>0,2,1,4,2</sub> |  | 1.7<br><sub>0,2,4,1,3</sub> |  | 1.8<br><sub>1,2,3,5,1</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 0.5 | 0.1 | 0.8 | 13.7 |
| Kentavious Caldwell-Pope | 99% | 21.3<br><sub>22,20,17,21,9</sub> | 5.2<br><sub>3,5,6,6,0</sub> | 5.5 · –<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>3,4,3,1,0</sub> |  | 1.4<br><sub>1,1,0,1,0</sub> |  | 0.7<br><sub>1,1,2,1,0</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.8 | 0.2 | 0.7 | 8.8 |
| Adem Bona | 99% | 18.2<br><sub>25,19,17,14,18</sub> | 4.7<br><sub>4,8,4,2,5</sub> | 4.5 · 4.5<br><sub>o 49% · u 51%</sub> | 5.2<br><sub>3,5,2,5,13</sub> | 5.5<br><sub>o 48% · u 52%</sub> | 0.7<br><sub>0,0,1,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.0 | 1.0 | 10.6 |
| Jabari Walker | 84% | 14.7<br><sub>6,20,5,-,12</sub> | 5.2<br><sub>1,9,0,-,6</sub> |  | 3.8<br><sub>1,1,3,-,3</sub> |  | 0.7<br><sub>0,0,1,-,0</sub> |  | 0.5<br><sub>0,2,0,-,2</sub> |  | 0.4 | 0.1 | 0.6 | 9.7 |
| Justin Edwards | 63% | 13.2<br><sub>-,7,4,-,11</sub> | 5.2<br><sub>-,5,0,-,9</sub> |  | 1.6<br><sub>-,2,1,-,1</sub> |  | 0.8<br><sub>-,1,0,-,0</sub> |  | 0.6<br><sub>-,1,0,-,1</sub> |  | 0.5 | 0.1 | 0.6 | 7.6 |
| Labaron Philon Jr. | 64% | 10.3<br><sub>-,7,4,-,15</sub> | 4.2<br><sub>-,0,0,-,7</sub> |  | 1.2<br><sub>-,0,0,-,1</sub> |  | 1.3<br><sub>-,2,1,-,3</sub> |  | 0.3<br><sub>-,0,0,-,1</sub> |  | 0.3 | 0.2 | 0.7 | 6.8 |
| Tacko Fall | 63% | 8.5<br><sub>-,8,4,-,-</sub> | 2.7<br><sub>-,2,6,-,-</sub> |  | 2.4<br><sub>-,0,3,-,-</sub> |  | 0.3<br><sub>-,0,0,-,-</sub> |  | 0.0<br><sub>-,0,0,-,-</sub> |  | 0.2 | 0.7 | 0.6 | 5.4 |
| Rayan Rupert | 58% | 8.3<br><sub>-,5,-,-,-</sub> | 2.9<br><sub>-,2,-,-,-</sub> |  | 1.7<br><sub>-,1,-,-,-</sub> |  | 0.6<br><sub>-,1,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4 | 0.1 | 0.5 | 5.3 |
| Caleb Love | 63% | 7.1<br><sub>-,-,-,-,-</sub> | 2.9<br><sub>-,-,-,-,-</sub> |  | 0.9<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.2<br><sub>-,-,-,-,-</sub> |  | 0.2 | 0.1 | 0.5 | 4.2 |

</details>

<details><summary>PHX players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Devin Booker | 99% | 36.2<br><sub>39,37,28,38,39</sub> | 30.6<br><sub>35,40,26,31,32</sub> | 29.5 · 30.5<br><sub>o 50% · u 50%</sub> | 3.9<br><sub>9,4,2,5,1</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 5.6<br><sub>5,7,1,4,4</sub> | 4.5<br><sub>o 58% · u 42%</sub> | 2.6<br><sub>1,3,2,4,5</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 0.8 | 0.3 | 3.1 | 40.1 |
| Miles Bridges | 99% | 33.0<br><sub>38,38,27,38,35</sub> | 16.9<br><sub>19,23,8,16,21</sub> | 17.5 · 16.5<br><sub>o 47% · u 53%</sub> | 6.7<br><sub>6,4,4,5,8</sub> | 6.5<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>1,1,0,4,2</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 1.8<br><sub>2,3,0,2,1</sub> | 1.5<br><sub>o 56% · u 44%</sub> | 0.7 | 0.5 | 1.4 | 26.6 |
| Dejounte Murray | 99% | 27.1<br><sub>32,31,17,22,30</sub> | 14.2<br><sub>15,18,3,9,23</sub> | 13.5 · 13.5<br><sub>o 47% · u 53%</sub> | 4.4<br><sub>3,5,2,0,2</sub> | 3.5<br><sub>o 58% · u 42%</sub> | 4.4<br><sub>5,5,3,1,6</sub> | 4.5<br><sub>o 44% · u 56%</sub> | 1.3<br><sub>1,0,1,1,3</sub> | 1.5<br><sub>o 37% · u 63%</sub> | 1.2 | 0.2 | 2.7 | 22.9 |
| Collin Gillespie | 99% | 24.7<br><sub>-,-,-,27,17</sub> | 11.0<br><sub>-,-,-,14,11</sub> | 10.5 · 10.5<br><sub>o 49% · u 51%</sub> | 3.4<br><sub>-,-,-,3,0</sub> | 3.5<br><sub>o 41% · u 59%</sub> | 3.7<br><sub>-,-,-,5,2</sub> | 3.5<br><sub>o 48% · u 52%</sub> | 2.0<br><sub>-,-,-,4,2</sub> | 2.5<br><sub>o 42% · u 58%</sub> | 0.9 | 0.1 | 1.3 | 18.1 |
| Ryan Dunn | 99% | 22.7<br><sub>20,18,21,23,29</sub> | 6.6<br><sub>2,4,6,7,14</sub> | 5.5 · 5.5<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>6,1,5,5,7</sub> | 4.5<br><sub>o 54% · u 46%</sub> | 1.5<br><sub>2,0,0,2,3</sub> | 1.5<br><sub>o 44% · u 56%</sub> | 0.7<br><sub>0,0,0,1,1</sub> | 0.5<br><sub>o 55% · u 45%</sub> | 0.8 | 0.4 | 0.7 | 13.0 |
| Oso Ighodaro | 99% | 22.5<br><sub>25,23,27,29,18</sub> | 5.5<br><sub>6,4,4,4,4</sub> | 5.5 · 5.5<br><sub>o 49% · u 51%</sub> | 4.9<br><sub>7,9,4,1,3</sub> | 4.5<br><sub>o 52% · u 48%</sub> | 2.4<br><sub>2,3,3,2,1</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.7 | 1.1 | 12.8 |
| Jordan Goodwin | 99% | 22.2<br><sub>20,24,24,26,23</sub> | 8.6<br><sub>12,9,6,16,1</sub> | 8.5 · 8.5<br><sub>o 48% · u 52%</sub> | 4.6<br><sub>2,6,3,3,5</sub> | 4.5<br><sub>o 50% · u 50%</sub> | 2.4<br><sub>2,2,2,2,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.4<br><sub>4,2,2,3,0</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.0 | 0.2 | 0.8 | 15.5 |
| Khaman Maluach | 99% | 22.2<br><sub>22,23,17,18,29</sub> | 7.6<br><sub>4,2,4,10,2</sub> | 8.5 · 8.5<br><sub>o 45% · u 55%</sub> | 7.5<br><sub>6,7,4,6,9</sub> | 7.5<br><sub>o 47% · u 53%</sub> | 0.8<br><sub>1,1,0,0,2</sub> | 1.5<br><sub>o 31% · u 69%</sub> | 0.1<br><sub>0,0,0,0,0</sub> |  | 0.3 | 1.2 | 1.2 | 15.9 |
| Luke Kennard | 99% | 15.9<br><sub>14,18,13,15,15</sub> | 5.9<br><sub>2,12,0,2,2</sub> |  | 1.8<br><sub>2,2,1,2,1</sub> |  | 1.4<br><sub>0,2,1,0,2</sub> |  | 0.8<br><sub>0,2,0,0,0</sub> |  | 0.4 | 0.1 | 0.6 | 9.1 |
| Jamaree Bouyea | 72% | 9.2<br><sub>16,15,31,-,2</sub> | 3.7<br><sub>5,6,11,-,0</sub> |  | 1.2<br><sub>0,1,4,-,0</sub> |  | 1.4<br><sub>0,4,2,-,0</sub> |  | 0.2<br><sub>1,0,1,-,0</sub> |  | 0.3 | 0.2 | 0.5 | 6.3 |
| Rasheer Fleming | 91% | 8.8<br><sub>14,13,22,4,5</sub> | 3.1<br><sub>5,1,7,0,0</sub> |  | 1.8<br><sub>4,5,5,1,1</sub> |  | 0.3<br><sub>0,0,1,0,0</sub> |  | 0.3<br><sub>1,0,1,0,0</sub> |  | 0.3 | 0.2 | 0.4 | 5.1 |
| Pat Spencer | 52% | 6.4<br><sub>-,-,9,-,-</sub> | 2.7<br><sub>-,-,7,-,-</sub> |  | 1.0<br><sub>-,-,1,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.1 | 0.5 | 4.7 |
| Drew Timme | 80% | 6.1<br><sub>-,-,-,-,-</sub> | 2.4<br><sub>-,-,-,-,-</sub> |  | 1.1<br><sub>-,-,-,-,-</sub> |  | 0.5<br><sub>-,-,-,-,-</sub> |  | 0.1<br><sub>-,-,-,-,-</sub> |  | 0.1 | 0.1 | 0.3 | 4.0 |

</details>


### NYK @ UTA
Out: Josh Green (UTA), Jaxson Hayes (UTA), Jusuf Nurkic (UTA), Darryn Peterson (UTA), Mohamed Diawara (NYK), Miles McBride (NYK)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Karl-Anthony Towns PTS under 20.5 | NYK @ UTA | draftkings | 1.97 | 1.90 | 1.63 | 61.4% | 49.5% | 52.5% | +3.5% | +21.0% | 0.9% |
| OG Anunoby PTS under 15.5 | NYK @ UTA | draftkings | 1.99 | 1.93 | 1.69 | 59.2% | 49.3% | 51.8% | +3.1% | +17.9% | 0.8% |
| Karl-Anthony Towns PRA under 38.5 | NYK @ UTA | draftkings | 1.84 | 1.84 | 1.55 | 64.7% | 50.8% | 54.3% | +0.0% | +19.0% | 0.0% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 117.5–110.1 | NYK 70% | 1.43 / 3.31 | UTA +7.5 | 227.5 | UTA +5.5 covers 44%; o224.5 56% |
| Expected (weighted by chance each plays) | 117.3–110.2 | NYK 69% | 1.44 / 3.25 | UTA +7.5 | 227.5 | UTA +5.5 covers 45%; o224.5 56% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tyler Nickel (NYK) | Day-To-Day | 70% | 5.6 | 2.5 | 0.2 | 0.4 | 0.2 | 0.2 | 0.1 | 0.3 | 3.1 | small |

<details><summary>NYK players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Jalen Brunson | 99% | 33.9<br><sub>37,-,38,38,36</sub> | 27.3<br><sub>28,-,29,32,27</sub> | 27.5 · 27.5<br><sub>o 48% · u 52%</sub> | 3.0<br><sub>1,-,2,7,3</sub> | 2.5<br><sub>o 58% · u 42%</sub> | 6.2<br><sub>4,-,7,5,7</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>2,-,2,1,1</sub> | 2.5<br><sub>o 41% · u 59%</sub> | 1.1 | 0.2 | 2.2 | 36.5 |
| Mikal Bridges | 99% | 31.9<br><sub>35,36,40,38,36</sub> | 15.2<br><sub>18,14,27,0,27</sub> | 14.5 · 14.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>5,6,1,6,0</sub> | 3.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>4,5,4,5,2</sub> | 2.5<br><sub>o 61% · u 39%</sub> | 2.1<br><sub>4,2,7,0,3</sub> | 2.5<br><sub>o 39% · u 61%</sub> | 1.3 | 0.6 | 1.1 | 22.2 |
| Karl-Anthony Towns | 99% | 30.9<br><sub>33,36,38,35,35</sub> | 19.5<br><sub>23,22,22,15,24</sub> | 20.5 · 20.5<br><sub>o 48% · u 52%</sub> | 12.1<br><sub>15,19,15,11,13</sub> | 12.5<br><sub>o 51% · u 49%</sub> | 4.0<br><sub>4,6,3,2,4</sub> | 3.5<br><sub>o 53% · u 47%</sub> | 1.4<br><sub>2,2,0,1,2</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 1.1 | 0.7 | 2.4 | 35.6 |
| Josh Hart | 99% | 30.6<br><sub>32,35,41,33,35</sub> | 9.9<br><sub>5,9,11,17,3</sub> | 8.5 · 8.5<br><sub>o 52% · u 48%</sub> | 6.9<br><sub>7,8,7,10,11</sub> | 7.5<br><sub>o 44% · u 56%</sub> | 4.8<br><sub>8,4,9,3,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 1.3<br><sub>1,2,1,3,1</sub> | 1.5<br><sub>o 42% · u 58%</sub> | 1.3 | 0.3 | 1.4 | 21.7 |
| OG Anunoby | 99% | 29.9<br><sub>33,34,31,36,26</sub> | 15.0<br><sub>10,15,12,8,14</sub> | 15.5 · 15.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>2,5,4,6,2</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>2,3,3,3,1</sub> | 1.5<br><sub>o 60% · u 40%</sub> | 2.0<br><sub>1,3,2,0,2</sub> | 2.5<br><sub>o 37% · u 63%</sub> | 1.4 | 0.8 | 1.3 | 21.8 |
| Landry Shamet | 84% | 25.6<br><sub>-,-,-,-,23</sub> | 10.1<br><sub>-,-,-,-,6</sub> | 9.5 · 9.5<br><sub>o 48% · u 52%</sub> | 2.2<br><sub>-,-,-,-,3</sub> | 2.5<br><sub>o 40% · u 60%</sub> | 1.6<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>-,-,-,-,2</sub> | 1.5<br><sub>o 58% · u 42%</sub> | 0.9 | 0.2 | 0.7 | 13.9 |
| Jose Alvarado | 91% | 15.8<br><sub>17,29,16,24,16</sub> | 6.3<br><sub>8,10,6,9,7</sub> | 5.5 · –<br><sub>o 49% · u 51%</sub> | 1.8<br><sub>1,3,1,3,2</sub> |  | 2.2<br><sub>1,5,0,1,4</sub> |  | 0.9<br><sub>2,2,2,1,1</sub> |  | 0.7 | 0.1 | 0.8 | 10.3 |
| Jordan Clarkson | 86% | 13.4<br><sub>-,-,-,15,14</sub> | 6.5<br><sub>-,-,-,4,3</sub> |  | 1.9<br><sub>-,-,-,2,2</sub> |  | 1.0<br><sub>-,-,-,0,2</sub> |  | 0.5<br><sub>-,-,-,0,1</sub> |  | 0.4 | 0.1 | 0.7 | 9.3 |
| James Wiseman | 91% | 11.7<br><sub>15,12,8,10,13</sub> | 3.9<br><sub>4,2,5,2,2</sub> |  | 3.8<br><sub>8,2,2,2,5</sub> |  | 0.5<br><sub>1,0,0,0,0</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.2 | 0.5 | 0.7 | 8.2 |
| Pacome Dadiet | 80% | 9.1<br><sub>4,14,17,10,6</sub> | 3.7<br><sub>0,12,2,4,2</sub> |  | 1.2<br><sub>0,0,1,1,1</sub> |  | 0.6<br><sub>0,1,1,0,0</sub> |  | 0.4<br><sub>0,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.3 | 5.5 |
| Tyler Kolek | 91% | 8.9<br><sub>17,20,10,2,1</sub> | 3.5<br><sub>6,13,0,0,0</sub> |  | 1.2<br><sub>2,1,2,1,0</sub> |  | 2.2<br><sub>4,2,2,1,0</sub> |  | 0.3<br><sub>2,3,0,0,0</sub> |  | 0.3 | 0.1 | 0.5 | 6.8 |
| Andre Drummond | 48% | 8.2<br><sub>-,-,2,-,-</sub> | 2.4<br><sub>-,-,0,-,-</sub> |  | 3.5<br><sub>-,-,0,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.3 | 0.3 | 0.4 | 6.4 |
| Dalton Knecht | 58% | 7.4<br><sub>17,17,-,-,1</sub> | 3.1<br><sub>3,3,-,-,0</sub> |  | 1.2<br><sub>3,3,-,-,0</sub> |  | 0.4<br><sub>0,0,-,-,0</sub> |  | 0.3<br><sub>1,1,-,-,0</sub> |  | 0.2 | 0.1 | 0.3 | 4.7 |
| Jaden Akins | 38% | 5.7<br><sub>-,6,-,-,-</sub> | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.2<br><sub>-,0,-,-,-</sub> |  | 0.4<br><sub>-,0,-,-,-</sub> |  | 0.0<br><sub>-,0,-,-,-</sub> |  | 0.2 | 0.1 | 0.3 | 0.8 |

</details>

<details><summary>UTA players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Keyonte George | 99% | 35.9<br><sub>27,36,37,35,38</sub> | 19.6<br><sub>9,21,17,17,21</sub> | 18.5 · 18.5<br><sub>o 48% · u 52%</sub> | 3.7<br><sub>1,6,6,3,1</sub> | 3.5<br><sub>o 52% · u 48%</sub> | 8.3<br><sub>5,12,17,8,14</sub> | 8.5<br><sub>o 48% · u 52%</sub> | 2.3<br><sub>0,2,1,2,1</sub> | 2.5<br><sub>o 43% · u 57%</sub> | 1.0 | 0.2 | 3.3 | 31.5 |
| Lauri Markkanen | 99% | 35.6<br><sub>27,35,40,37,38</sub> | 20.3<br><sub>13,20,30,19,25</sub> | 19.5 · 19.5<br><sub>o 50% · u 50%</sub> | 6.8<br><sub>4,9,5,8,4</sub> | 6.5<br><sub>o 53% · u 47%</sub> | 2.0<br><sub>3,2,1,2,3</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 3.0<br><sub>3,3,7,3,6</sub> | 3.5<br><sub>o 40% · u 60%</sub> | 0.8 | 0.6 | 1.6 | 29.1 |
| Ace Bailey | 99% | 32.6<br><sub>30,34,31,33,32</sub> | 15.3<br><sub>18,24,22,13,19</sub> | 13.5 · 13.5<br><sub>o 52% · u 48%</sub> | 5.0<br><sub>3,4,3,9,6</sub> | 5.5<br><sub>o 42% · u 58%</sub> | 2.0<br><sub>5,0,1,2,0</sub> | 1.5<br><sub>o 52% · u 48%</sub> | 2.1<br><sub>3,5,2,1,3</sub> | 1.5<br><sub>o 57% · u 43%</sub> | 1.0 | 0.7 | 1.5 | 22.3 |
| Jaren Jackson Jr. | 98% | 25.3<br><sub>17,21,19,22,21</sub> | 14.5<br><sub>17,10,8,15,7</sub> | 12.5 · 12.5<br><sub>o 52% · u 48%</sub> | 5.1<br><sub>2,7,5,4,7</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.1<br><sub>0,2,1,1,5</sub> |  | 1.3<br><sub>1,0,0,2,1</sub> | 0.5<br><sub>o 67% · u 33%</sub> | 0.9 | 1.1 | 1.9 | 21.7 |
| Svi Mykhailiuk | 91% | 24.7<br><sub>18,22,22,21,28</sub> | 8.1<br><sub>6,3,6,6,10</sub> | 7.5 · 7.5<br><sub>o 50% · u 50%</sub> | 2.5<br><sub>0,3,1,0,3</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 2.0<br><sub>0,3,3,0,1</sub> |  | 1.6<br><sub>2,1,2,2,2</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 0.5 | 0.2 | 0.8 | 12.6 |
| Brice Sensabaugh | 99% | 21.8<br><sub>21,19,24,21,10</sub> | 11.2<br><sub>20,9,8,7,0</sub> | 7.5 · 7.5<br><sub>o 57% · u 43%</sub> | 3.4<br><sub>1,2,2,1,2</sub> |  | 1.6<br><sub>3,0,0,3,0</sub> |  | 1.8<br><sub>3,1,2,1,0</sub> | 1.5<br><sub>o 47% · u 53%</sub> | 0.6 | 0.2 | 1.2 | 16.2 |
| Cam Thomas | 98% | 21.1<br><sub>23,12,13,24,24</sub> | 11.7<br><sub>19,5,16,18,18</sub> | 11.5 · 11.5<br><sub>o 49% · u 51%</sub> | 2.2<br><sub>4,1,4,2,2</sub> |  | 3.5<br><sub>5,0,1,5,4</sub> | 2.5<br><sub>o 56% · u 44%</sub> | 1.2<br><sub>3,1,2,2,0</sub> | 1.5<br><sub>o 38% · u 62%</sub> | 0.5 | 0.2 | 1.4 | 17.4 |
| Josh Okogie | 99% | 15.7<br><sub>13,14,17,15,10</sub> | 3.9<br><sub>9,0,3,3,5</sub> |  | 2.7<br><sub>4,4,3,5,4</sub> |  | 0.9<br><sub>0,0,1,1,1</sub> |  | 0.4<br><sub>1,0,1,1,1</sub> |  | 0.8 | 0.3 | 0.6 | 7.5 |
| Mo Bamba | 36% | 15.5<br><sub>-,-,-,-,-</sub> | 4.8<br><sub>-,-,-,-,-</sub> |  | 5.0<br><sub>-,-,-,-,-</sub> |  | 0.8<br><sub>-,-,-,-,-</sub> |  | 0.3<br><sub>-,-,-,-,-</sub> |  | 0.3 | 0.9 | 0.6 | 10.6 |
| Isaiah Collier | 63% | 14.8<br><sub>21,-,-,6,10</sub> | 5.8<br><sub>8,-,-,4,7</sub> |  | 2.0<br><sub>2,-,-,1,2</sub> |  | 3.7<br><sub>1,-,-,1,4</sub> |  | 0.3<br><sub>2,-,-,0,0</sub> |  | 0.5 | 0.2 | 1.1 | 11.4 |
| Kyle Filipowski | 52% | 13.2<br><sub>-,-,-,-,4</sub> | 6.3<br><sub>-,-,-,-,0</sub> |  | 4.1<br><sub>-,-,-,-,1</sub> |  | 1.3<br><sub>-,-,-,-,0</sub> |  | 0.6<br><sub>-,-,-,-,0</sub> |  | 0.5 | 0.3 | 0.7 | 11.8 |

</details>


### HOU @ GSW
Out: Jimmy Butler III (GSW), Stephen Curry (GSW), Anthony Davis (GSW), De'Anthony Melton (GSW), Gary Payton II (GSW), Kevin Durant (HOU), Fred VanVleet (HOU)

**Best player props (main lines)**

| Bet | Game | Book | Odds | Min odds | Fair (model) | Model | No-vig mkt | Blend | EV | EV model only | Stake |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Gui Santos RA over 7.5 (8+) | HOU @ GSW | draftkings | 2.02 | 2.01 | 1.68 | 59.5% | 46.3% | 49.7% | +0.4% | +20.3% | 0.1% |
| Charles Bassey PTS under 11.5 | HOU @ GSW | draftkings | 1.81 | 1.80 | 1.51 | 66.2% | 51.7% | 55.5% | +0.2% | +19.7% | 0.1% |

| Scenario | Score | Away win | Fair H2H a/h | Fair line | Fair total | vs market |
|---|--:|--:|--:|--:|--:|--:|
| Confirmed players only | 108.3–110.9 | HOU 43% | 2.33 / 1.75 | GSW -2.5 | 219.5 | GSW +4.5 covers 69%; o220.5 47% |
| Expected (weighted by chance each plays) | 109.8–108.9 | HOU 52% | 1.91 / 2.10 | GSW +1.5 | 218.5 | GSW +4.5 covers 60%; o220.5 45% |
| if Tari Eason plays | 109.2–109.4 | HOU 50% | 2.02 / 1.98 | GSW +0.5 | 218.5 | GSW +4.5 covers 63%; o220.5 46% |
| if Alperen Sengun plays | 109.6–108.3 | HOU 54% | 1.86 / 2.17 | GSW +1.5 | 217.5 | GSW +4.5 covers 58%; o220.5 44% |

**Questionable players: chance to play, and their projection if they do**

| Player | Status | Chance | Min | PTS | REB | AST | 3PM | STL | BLK | TOV | PRA | Effect on others |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Tari Eason (HOU) | Questionable | 55% | 30.2 | 16.0 | 7.2 | 2.7 | 1.5 | 1.6 | 1.0 | 2.4 | 25.8 | full tables below |
| Alperen Sengun (HOU) | Questionable | 55% | 35.5 | 25.1 | 9.6 | 7.9 | 0.8 | 1.2 | 0.8 | 3.7 | 42.5 | full tables below |

<details><summary>HOU players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Amen Thompson | 98% | 34.3<br><sub>32,31,30,32,37</sub> | 20.4<br><sub>16,4,20,11,15</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 7.5<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.4<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 33.3 |
| Jabari Smith Jr. | 99% | 32.7<br><sub>29,12,-,29,33</sub> | 19.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.7 | 1.7 | 28.6 |
| Marcus Smart | 98% | 29.9<br><sub>23,21,29,16,16</sub> | 12.7<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.3<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 5.0<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.9<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.7 | 20.9 |
| Reed Sheppard | 99% | 29.8<br><sub>21,20,17,16,23</sub> | 16.7<br><sub>12,6,3,4,23</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 3.1<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 3.0<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9 | 0.6 | 2.1 | 24.3 |
| Steven Adams | 67% | 25.1<br><sub>-,-,13,6,13</sub> | 8.0<br><sub>-,-,2,1,2</sub> |  | 9.6<br><sub>-,-,4,2,3</sub> |  | 1.8<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.7 | 1.6 | 19.4 |
| Isaiah Crawford | 76% | 23.8<br><sub>3,-,5,1,11</sub> | 7.4<br><sub>0,-,0,0,0</sub> |  | 4.5<br><sub>2,-,2,1,0</sub> |  | 1.4<br><sub>0,-,0,0,0</sub> |  | 0.8<br><sub>0,-,0,0,0</sub> |  | 0.7 | 0.5 | 1.0 | 13.3 |
| Bogdan Bogdanovic | 63% | 23.5<br><sub>-,6,13,5,-</sub> | 10.1<br><sub>-,0,3,0,-</sub> |  | 2.7<br><sub>-,0,3,0,-</sub> |  | 2.9<br><sub>-,0,3,1,-</sub> |  | 1.6<br><sub>-,0,1,0,-</sub> |  | 0.8 | 0.2 | 1.4 | 15.8 |
| Jae'Sean Tate | 83% | 23.0<br><sub>3,6,5,1,4</sub> | 9.2<br><sub>1,0,4,0,2</sub> |  | 5.8<br><sub>2,5,1,0,3</sub> |  | 2.3<br><sub>1,1,0,0,2</sub> |  | 0.4<br><sub>0,0,0,0,0</sub> |  | 0.9 | 0.3 | 1.4 | 17.3 |
| Clint Capela | 58% | 21.8<br><sub>14,10,-,-,4</sub> | 6.5<br><sub>2,4,-,-,0</sub> |  | 8.7<br><sub>5,9,-,-,2</sub> |  | 1.7<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.8 | 1.2 | 1.3 | 16.9 |
| Bruce Thornton | 63% | 19.7<br><sub>-,-,5,-,-</sub> | 9.5<br><sub>-,-,3,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.9<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.8 | 0.3 | 1.1 | 12.0 |
| Quadir Copeland | 80% | 19.3<br><sub>-,-,5,-,-</sub> | 7.2<br><sub>-,-,3,-,-</sub> |  | 0.6<br><sub>-,-,0,-,-</sub> |  | 1.9<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.8 | 0.3 | 1.7 | 9.7 |
| Oscar Tshiebwe | 52% | 19.0<br><sub>-,-,-,1,-</sub> | 7.0<br><sub>-,-,-,0,-</sub> |  | 7.9<br><sub>-,-,-,0,-</sub> |  | 1.6<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.8 | 0.5 | 1.0 | 16.5 |

</details>

<details><summary>GSW players (confirmed only)</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski | 99% | 34.7<br><sub>33,37,34,36,31</sub> | 20.1<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.5<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 3.0<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.2 | 2.3 | 29.5 |
| Yaxel Lendeborg | 99% | 34.2<br><sub>33,34,36,34,32</sub> | 19.7<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.6<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.2 | 32.2 |
| Gui Santos | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.7<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.9 | 21.2 |
| Brandon Williams | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.7<br><sub>4,17,9,7,34</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.1<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.4 | 1.9 | 23.8 |
| Charles Bassey | 99% | 23.1<br><sub>30,16,5,6,30</sub> | 10.1<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.5 |
| Georges Niang | 99% | 22.2<br><sub>15,16,12,11,24</sub> | 9.0<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.4 | 0.2 | 1.2 | 13.6 |
| Will Richard | 91% | 21.5<br><sub>25,11,14,12,15</sub> | 6.8<br><sub>15,0,0,0,4</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.8 |
| Al Horford | 99% | 20.4<br><sub>-,13,24,17,-</sub> | 6.7<br><sub>-,0,12,3,-</sub> |  | 4.1<br><sub>-,1,7,2,-</sub> |  | 2.2<br><sub>-,0,2,1,-</sub> |  | 1.1<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.0 |
| LJ Cryer | 52% | 17.3<br><sub>15,-,-,-,6</sub> | 8.2<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.9<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.4 |
| Malevy Leons | 48% | 16.8<br><sub>14,-,-,-,21</sub> | 3.9<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.1<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 8.0 |
| Graham Ike | 63% | 16.8<br><sub>18,-,-,-,16</sub> | 6.3<br><sub>4,-,-,-,4</sub> |  | 3.6<br><sub>2,-,-,-,5</sub> |  | 2.4<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 12.3 |

</details>

<details><summary>if Alperen Sengun plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>33,37,34,36,31</sub> | 19.8<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.2 | 2.3 | 29.2 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>33,34,36,34,32</sub> | 19.5<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.9<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.2 | 32.0 |
| Gui Santos (GSW) | 99% | 29.3<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.9 | 21.1 |
| Brandon Williams (GSW) | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.6<br><sub>4,17,9,7,34</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.3 | 1.9 | 23.7 |
| Charles Bassey (GSW) | 99% | 23.0<br><sub>30,16,5,6,30</sub> | 9.9<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.6<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.6 | 1.1 | 1.2 | 19.3 |
| Georges Niang (GSW) | 99% | 22.2<br><sub>15,16,12,11,24</sub> | 8.8<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.2 | 13.4 |
| Will Richard (GSW) | 91% | 21.5<br><sub>25,11,14,12,15</sub> | 6.7<br><sub>15,0,0,0,4</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.7 |
| Al Horford (GSW) | 99% | 20.4<br><sub>-,13,24,17,-</sub> | 6.6<br><sub>-,0,12,3,-</sub> |  | 4.1<br><sub>-,1,7,2,-</sub> |  | 2.2<br><sub>-,0,2,1,-</sub> |  | 1.1<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.0 |
| LJ Cryer (GSW) | 52% | 17.4<br><sub>15,-,-,-,6</sub> | 8.2<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.9<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.5 |
| Malevy Leons (GSW) | 48% | 16.8<br><sub>14,-,-,-,21</sub> | 3.8<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 8.0 |
| Graham Ike (GSW) | 63% | 16.7<br><sub>18,-,-,-,16</sub> | 6.2<br><sub>4,-,-,-,4</sub> |  | 3.6<br><sub>2,-,-,-,5</sub> |  | 2.3<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 12.0 |
| Alperen Sengun (HOU) | 100% | 35.5<br><sub>34,36,32,40,38</sub> | 25.1<br><sub>25,26,27,36,28</sub> | 22.5 · – | 9.6<br><sub>5,10,11,18,8</sub> | 9.5 | 7.9<br><sub>7,7,7,4,6</sub> | 7.5 | 0.8<br><sub>1,2,1,1,1</sub> |  | 1.2 | 0.8 | 3.7 | 42.5 |
| Amen Thompson (HOU) | 98% | 35.5<br><sub>32,31,30,32,37</sub> | 19.6<br><sub>16,4,20,11,15</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.3 | 31.7 |
| Jabari Smith Jr. (HOU) | 99% | 34.0<br><sub>29,12,-,29,33</sub> | 17.9<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.6<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.2<br><sub>1,1,-,1,0</sub> |  | 2.4<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.7 | 1.4 | 26.7 |
| Marcus Smart (HOU) | 98% | 29.2<br><sub>23,21,29,16,16</sub> | 10.8<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.1<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.1<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.7<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.3 | 0.5 | 2.1 | 17.9 |
| Reed Sheppard (HOU) | 99% | 28.9<br><sub>21,20,17,16,23</sub> | 14.4<br><sub>12,6,3,4,23</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.6<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 3.5<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.7<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9 | 0.5 | 1.5 | 20.6 |
| Steven Adams (HOU) | 67% | 19.4<br><sub>-,-,13,6,13</sub> | 5.2<br><sub>-,-,2,1,2</sub> |  | 7.1<br><sub>-,-,4,2,3</sub> |  | 1.2<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.6 | 0.5 | 0.9 | 13.5 |
| Bogdan Bogdanovic (HOU) | 63% | 18.3<br><sub>-,6,13,5,-</sub> | 6.7<br><sub>-,0,3,0,-</sub> |  | 2.1<br><sub>-,0,3,0,-</sub> |  | 1.8<br><sub>-,0,3,1,-</sub> |  | 1.1<br><sub>-,0,1,0,-</sub> |  | 0.6 | 0.1 | 0.8 | 10.7 |
| Isaiah Crawford (HOU) | 76% | 18.0<br><sub>3,-,5,1,11</sub> | 4.8<br><sub>0,-,0,0,0</sub> |  | 3.3<br><sub>2,-,2,1,0</sub> |  | 1.0<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.4 | 0.6 | 9.0 |
| Jae'Sean Tate (HOU) | 83% | 17.3<br><sub>3,6,5,1,4</sub> | 5.6<br><sub>1,0,4,0,2</sub> |  | 4.0<br><sub>2,5,1,0,3</sub> |  | 1.5<br><sub>1,1,0,0,2</sub> |  | 0.2<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.8 | 11.1 |
| Clint Capela (HOU) | 58% | 16.4<br><sub>14,10,-,-,4</sub> | 4.2<br><sub>2,4,-,-,0</sub> |  | 6.1<br><sub>5,9,-,-,2</sub> |  | 1.1<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.6 | 0.9 | 0.7 | 11.4 |
| Quadir Copeland (HOU) | 80% | 14.0<br><sub>-,-,5,-,-</sub> | 4.6<br><sub>-,-,3,-,-</sub> |  | 0.4<br><sub>-,-,0,-,-</sub> |  | 1.4<br><sub>-,-,1,-,-</sub> |  | 0.1<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.1 | 6.5 |
| Bruce Thornton (HOU) | 63% | 14.0<br><sub>-,-,5,-,-</sub> | 5.7<br><sub>-,-,3,-,-</sub> |  | 1.1<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.8<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.6 | 7.4 |
| Oscar Tshiebwe (HOU) | 52% | 12.7<br><sub>-,-,-,1,-</sub> | 4.0<br><sub>-,-,-,0,-</sub> |  | 5.1<br><sub>-,-,-,0,-</sub> |  | 1.0<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.6 | 0.3 | 0.6 | 10.1 |

</details>

<details><summary>if Tari Eason plays: both teams</summary>

| Player | Plays | Min | PTS | PTS line DK · SB | REB | REB line DK | AST | AST line DK | 3PM | 3PM line DK | STL | BLK | TOV | PRA |
|---|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|--:|
| Brandin Podziemski (GSW) | 99% | 34.7<br><sub>33,37,34,36,31</sub> | 19.9<br><sub>29,24,16,12,15</sub> | 16.5 · –<br><sub>o 54% · u 46%</sub> | 4.6<br><sub>4,5,5,3,0</sub> | 4.5<br><sub>o 48% · u 52%</sub> | 4.8<br><sub>11,1,3,4,1</sub> | 4.5<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>7,5,3,2,3</sub> | 2.5<br><sub>o 52% · u 48%</sub> | 1.2 | 0.2 | 2.3 | 29.3 |
| Yaxel Lendeborg (GSW) | 99% | 34.1<br><sub>33,34,36,34,32</sub> | 19.5<br><sub>13,9,15,28,16</sub> | 18.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>4,10,7,11,4</sub> | 6.5<br><sub>o 50% · u 50%</sub> | 5.7<br><sub>6,8,8,4,4</sub> | 5.5<br><sub>o 44% · u 56%</sub> | 1.7<br><sub>1,1,1,4,1</sub> | 1.5<br><sub>o 50% · u 50%</sub> | 1.0 | 0.6 | 3.2 | 32.0 |
| Gui Santos (GSW) | 99% | 29.4<br><sub>27,23,30,30,28</sub> | 12.5<br><sub>18,2,17,14,5</sub> | 10.5 · –<br><sub>o 53% · u 47%</sub> | 4.9<br><sub>3,1,6,10,3</sub> | 4.5<br><sub>o 47% · u 53%</sub> | 3.8<br><sub>3,2,3,2,8</sub> | 2.5<br><sub>o 60% · u 40%</sub> | 1.4<br><sub>4,0,1,4,0</sub> | 1.5<br><sub>o 40% · u 60%</sub> | 1.0 | 0.4 | 1.9 | 21.1 |
| Brandon Williams (GSW) | 98% | 24.4<br><sub>16,16,20,16,22</sub> | 16.6<br><sub>4,17,9,7,34</sub> | 13.5 · –<br><sub>o 53% · u 47%</sub> | 3.0<br><sub>1,1,4,3,5</sub> | 2.5<br><sub>o 50% · u 50%</sub> | 4.0<br><sub>3,2,3,3,5</sub> | 2.5<br><sub>o 62% · u 38%</sub> | 1.2<br><sub>0,2,0,0,3</sub> | 0.5<br><sub>o 64% · u 36%</sub> | 1.0 | 0.4 | 1.9 | 23.7 |
| Charles Bassey (GSW) | 99% | 22.9<br><sub>30,16,5,6,30</sub> | 10.0<br><sub>13,12,2,2,6</sub> | 11.5 · –<br><sub>o 44% · u 56%</sub> | 7.8<br><sub>13,5,2,2,12</sub> | 8.5<br><sub>o 46% · u 54%</sub> | 1.5<br><sub>2,0,0,0,3</sub> |  | 0.0<br><sub>0,0,0,0,0</sub> |  | 0.5 | 1.1 | 1.2 | 19.3 |
| Georges Niang (GSW) | 99% | 22.2<br><sub>15,16,12,11,24</sub> | 8.9<br><sub>11,5,7,4,17</sub> | 7.5 · –<br><sub>o 49% · u 51%</sub> | 2.9<br><sub>2,4,0,1,5</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.7<br><sub>3,2,2,0,0</sub> |  | 1.4<br><sub>1,1,1,0,3</sub> | 1.5<br><sub>o 39% · u 61%</sub> | 0.5 | 0.2 | 1.2 | 13.5 |
| Will Richard (GSW) | 91% | 21.5<br><sub>25,11,14,12,15</sub> | 6.7<br><sub>15,0,0,0,4</sub> | 6.5 · –<br><sub>o 49% · u 51%</sub> | 2.6<br><sub>2,0,2,2,2</sub> | 2.5<br><sub>o 48% · u 52%</sub> | 1.5<br><sub>1,0,2,3,1</sub> | 1.5<br><sub>o 45% · u 55%</sub> | 0.8<br><sub>1,0,0,0,0</sub> | 0.5<br><sub>o 62% · u 38%</sub> | 1.0 | 0.2 | 0.8 | 10.8 |
| Al Horford (GSW) | 99% | 20.5<br><sub>-,13,24,17,-</sub> | 6.7<br><sub>-,0,12,3,-</sub> |  | 4.1<br><sub>-,1,7,2,-</sub> |  | 2.2<br><sub>-,0,2,1,-</sub> |  | 1.1<br><sub>-,0,2,1,-</sub> |  | 0.6 | 0.8 | 0.6 | 13.0 |
| LJ Cryer (GSW) | 52% | 17.4<br><sub>15,-,-,-,6</sub> | 8.2<br><sub>5,-,-,-,0</sub> |  | 1.4<br><sub>2,-,-,-,1</sub> |  | 1.9<br><sub>1,-,-,-,2</sub> |  | 1.5<br><sub>1,-,-,-,0</sub> |  | 0.4 | 0.1 | 0.8 | 11.6 |
| Graham Ike (GSW) | 63% | 16.8<br><sub>18,-,-,-,16</sub> | 6.2<br><sub>4,-,-,-,4</sub> |  | 3.6<br><sub>2,-,-,-,5</sub> |  | 2.4<br><sub>4,-,-,-,3</sub> |  | 0.3<br><sub>0,-,-,-,0</sub> |  | 0.7 | 0.5 | 0.7 | 12.2 |
| Malevy Leons (GSW) | 48% | 16.7<br><sub>14,-,-,-,21</sub> | 3.8<br><sub>2,-,-,-,0</sub> |  | 3.1<br><sub>3,-,-,-,4</sub> |  | 1.0<br><sub>0,-,-,-,0</sub> |  | 0.2<br><sub>0,-,-,-,0</sub> |  | 0.8 | 0.6 | 0.7 | 7.9 |
| Amen Thompson (HOU) | 98% | 34.5<br><sub>32,31,30,32,37</sub> | 19.8<br><sub>16,4,20,11,15</sub> | 17.5 · –<br><sub>o 52% · u 48%</sub> | 7.4<br><sub>5,8,4,10,8</sub> | 7.5<br><sub>o 48% · u 52%</sub> | 5.3<br><sub>4,1,3,2,8</sub> | 4.5<br><sub>o 53% · u 47%</sub> | 0.8<br><sub>1,1,2,0,0</sub> |  | 1.3 | 0.6 | 2.5 | 32.5 |
| Jabari Smith Jr. (HOU) | 99% | 32.8<br><sub>29,12,-,29,33</sub> | 18.4<br><sub>13,6,-,13,13</sub> | 16.5 · –<br><sub>o 49% · u 51%</sub> | 6.8<br><sub>6,4,-,3,5</sub> | 6.5<br><sub>o 47% · u 53%</sub> | 2.4<br><sub>1,1,-,1,0</sub> |  | 2.3<br><sub>1,0,-,2,3</sub> | 1.5<br><sub>o 64% · u 36%</sub> | 0.7 | 0.7 | 1.7 | 27.6 |
| Tari Eason (HOU) | 100% | 30.2<br><sub>26,28,28,25,-</sub> | 16.0<br><sub>15,13,12,11,-</sub> | 12.5 · – | 7.2<br><sub>7,3,7,7,-</sub> | 6.5 | 2.7<br><sub>2,2,1,1,-</sub> |  | 1.5<br><sub>3,3,3,0,-</sub> | 1.5 | 1.6 | 1.0 | 2.4 | 25.8 |
| Marcus Smart (HOU) | 98% | 29.5<br><sub>23,21,29,16,16</sub> | 11.6<br><sub>22,4,16,0,6</sub> | 10.5 · –<br><sub>o 48% · u 52%</sub> | 3.2<br><sub>0,6,5,1,0</sub> | 2.5<br><sub>o 54% · u 46%</sub> | 4.7<br><sub>3,2,3,2,2</sub> | 4.5<br><sub>o 43% · u 57%</sub> | 1.8<br><sub>4,0,4,0,2</sub> | 1.5<br><sub>o 54% · u 46%</sub> | 1.4 | 0.5 | 2.5 | 19.4 |
| Reed Sheppard (HOU) | 99% | 29.4<br><sub>21,20,17,16,23</sub> | 15.3<br><sub>12,6,3,4,23</sub> | 12.5 · –<br><sub>o 50% · u 50%</sub> | 2.8<br><sub>1,2,2,1,1</sub> | 2.5<br><sub>o 49% · u 51%</sub> | 4.3<br><sub>1,3,3,0,1</sub> | 3.5<br><sub>o 45% · u 55%</sub> | 2.9<br><sub>1,2,1,0,7</sub> | 2.5<br><sub>o 47% · u 53%</sub> | 1.9 | 0.5 | 1.9 | 22.5 |
| Steven Adams (HOU) | 67% | 23.0<br><sub>-,-,13,6,13</sub> | 7.0<br><sub>-,-,2,1,2</sub> |  | 8.7<br><sub>-,-,4,2,3</sub> |  | 1.6<br><sub>-,-,0,0,0</sub> |  | 0.0<br><sub>-,-,0,0,0</sub> |  | 0.7 | 0.6 | 1.3 | 17.3 |
| Bogdan Bogdanovic (HOU) | 63% | 20.1<br><sub>-,6,13,5,-</sub> | 8.0<br><sub>-,0,3,0,-</sub> |  | 2.3<br><sub>-,0,3,0,-</sub> |  | 2.3<br><sub>-,0,3,1,-</sub> |  | 1.3<br><sub>-,0,1,0,-</sub> |  | 0.7 | 0.2 | 1.1 | 12.7 |
| Clint Capela (HOU) | 58% | 18.7<br><sub>14,10,-,-,4</sub> | 5.1<br><sub>2,4,-,-,0</sub> |  | 7.3<br><sub>5,9,-,-,2</sub> |  | 1.4<br><sub>0,0,-,-,0</sub> |  | 0.0<br><sub>0,0,-,-,0</sub> |  | 0.7 | 1.1 | 0.9 | 13.9 |
| Isaiah Crawford (HOU) | 76% | 18.1<br><sub>3,-,5,1,11</sub> | 5.4<br><sub>0,-,0,0,0</sub> |  | 3.4<br><sub>2,-,2,1,0</sub> |  | 1.1<br><sub>0,-,0,0,0</sub> |  | 0.5<br><sub>0,-,0,0,0</sub> |  | 0.6 | 0.3 | 0.7 | 9.9 |
| Jae'Sean Tate (HOU) | 83% | 17.2<br><sub>3,6,5,1,4</sub> | 6.5<br><sub>1,0,4,0,2</sub> |  | 4.4<br><sub>2,5,1,0,3</sub> |  | 1.7<br><sub>1,1,0,0,2</sub> |  | 0.3<br><sub>0,0,0,0,0</sub> |  | 0.7 | 0.2 | 0.9 | 12.5 |
| Oscar Tshiebwe (HOU) | 52% | 16.5<br><sub>-,-,-,1,-</sub> | 5.6<br><sub>-,-,-,0,-</sub> |  | 6.7<br><sub>-,-,-,0,-</sub> |  | 1.4<br><sub>-,-,-,0,-</sub> |  | 0.0<br><sub>-,-,-,0,-</sub> |  | 0.7 | 0.4 | 0.8 | 13.7 |
| Quadir Copeland (HOU) | 80% | 15.4<br><sub>-,-,5,-,-</sub> | 5.2<br><sub>-,-,3,-,-</sub> |  | 0.5<br><sub>-,-,0,-,-</sub> |  | 1.6<br><sub>-,-,1,-,-</sub> |  | 0.2<br><sub>-,-,0,-,-</sub> |  | 0.6 | 0.3 | 1.3 | 7.3 |
| Bruce Thornton (HOU) | 63% | 15.3<br><sub>-,-,5,-,-</sub> | 7.0<br><sub>-,-,3,-,-</sub> |  | 1.2<br><sub>-,-,1,-,-</sub> |  | 0.7<br><sub>-,-,0,-,-</sub> |  | 0.9<br><sub>-,-,1,-,-</sub> |  | 0.6 | 0.2 | 0.7 | 9.0 |

</details>


---
_Model projections, not advice. Edges are against the best price found at run time. Full data: `output/2026-12-30/`._
